# Capítulo 2: Persistencia, Integridad Relacional, Transacciones ACID e Índices

En los capítulos anteriores vimos cómo modelar el dominio e impedir estados imposibles en la interfaz. Sin embargo, la memoria RAM de un servidor o navegador es volátil: si el proceso se reinicia, se corta la energía o expira la sesión, todo desaparece. La capa de persistencia es el cimiento donde los hechos del sistema adquieren **durabilidad, consistencia e identidad**.

Diseñar mal el almacenamiento tiene una consecuencia brutal: **el código de la aplicación puede reescribirse en días, pero migrar millones de registros corruptos o mal modelados en producción puede paralizar un sistema durante meses.**

---

## 1. Estructuras de intercambio (JSON) vs. Modelo Relacional

Cuando los datos viajan por la red o se inspeccionan en memoria, suelen serializarse en **JSON** (JavaScript Object Notation), un formato jerárquico de pares clave-valor:

    {
      "venta_id": "v_9041",
      "cliente": {
        "id": "c_102",
        "nombre": "Lucía Mamani",
        "telefono": "70011223"
      },
      "items": [
        { "producto_id": "p_11", "cantidad": 2, "precio_unitario": 45.00 }
      ]
    }

JSON es excelente para **transportar** datos de una pantalla o petición específica, pero usarlo como único esquema de almacenamiento sin disciplina introduce **redundancia y anomalías de actualización**:
* Si el teléfono de `"Lucía Mamani"` se guarda repetido dentro de 800 documentos JSON de ventas, cambiar su teléfono obliga a buscar y reescribir 800 documentos. Si el proceso falla a la mitad, la base de datos queda dividida entre el teléfono viejo y el nuevo.

### Normalización: eliminar la duplicación estructural
En un motor relacional (como PostgreSQL o SQLite), cada entidad ocupa su propia tabla y las relaciones se expresan mediante referencias explícitas:

1. **Primera Forma Normal (1FN):** Cada celda contiene un valor atómico (no listas incrustadas dentro de una columna de texto) y cada fila es identificable mediante una **Clave Primaria (`PRIMARY KEY`)**.
2. **Segunda y Tercera Forma Normal (2FN / 3FN):** Cada atributo no clave depende **únicamente de la clave primaria completa** y de nada más. El teléfono del cliente pertenece a la tabla `clientes`, nunca a la tabla `ventas`.

* **Clave Primaria (`PK`):** Identificador único e inmutable de la fila (`cliente_id`).
* **Clave Foránea (`FK`):** Referencia que obliga a que un valor exista en otra tabla (`ventas.cliente_id -> clientes.id`). Si intentas insertar una venta con un `cliente_id` inexistente, **el propio motor de base de datos rechaza la operación**, protegiendo el invariante incluso si alguien comete un error en el código de la aplicación.

### Restricciones declarativas (Constraints)
Un esquema profesional traslada los invariantes del Capítulo 0 directamente a la definición de las tablas:
* `NOT NULL`: Impide valores ausentes donde el dominio exige presencia.
* `UNIQUE`: Garantiza unicidad real (por ejemplo, `email` o `codigo_factura`) a nivel de motor, incluso bajo peticiones simultáneas.
* `CHECK (cantidad > 0)`: Impide valores físicamente imposibles antes de escribirse en disco.

---

## 2. Transacciones ACID: Todo o nada bajo concurrencia

Considera una operación de venta:
1. Insertar el registro en `ventas`.
2. Insertar el detalle en `venta_items`.
3. Restar la cantidad vendida en `productos.stock`.

¿Qué ocurre si el servidor se queda sin memoria o pierde conexión con la base de datos justo después del paso 2, antes de descontar el stock? Sin protección, tendrás una venta registrada pero el inventario seguirá intacto.

Una **transacción** agrupa múltiples operaciones de lectura y escritura en una única unidad lógica indivisible regida por cuatro propiedades (**ACID**):

* **Atomicidad (Atomicity):** O se ejecutan **todas** las operaciones (`COMMIT`), o no se aplica **ninguna** (`ROLLBACK`). No existen estados intermedios visibles.
* **Consistencia (Consistency):** La transacción lleva la base de datos de un estado válido (donde se cumplen todas las claves foráneas y restricciones `CHECK`) a otro estado válido.
* **Aislamiento (Isolation):** Cuando dos transacciones ocurren al mismo tiempo, el aislamiento controla qué cambios intermedios puede ver una respecto a la otra.
* **Durabilidad (Durability):** Una vez confirmado el `COMMIT`, los cambios quedan escritos en almacenamiento no volátil (mediante registros de escritura anticipada o *Write-Ahead Logging*, WAL) y sobreviven a caídas de energía o reinicios.

---

## 3. Concurrencia y condiciones de carrera en la base de datos

Imagina que queda **1 última unidad** de un producto (`stock = 1`), y dos cajeros cobran ese mismo producto en el mismo milisegundo:

    Transaccion A: LEE stock -> obtiene 1
    Transaccion B: LEE stock -> obtiene 1
    Transaccion A: CALCULA 1 - 1 = 0 -> ESCRIBE stock = 0
    Transaccion B: CALCULA 1 - 1 = 0 -> ESCRIBE stock = 0

Ambas ventas se confirman, se entregaron 2 unidades cuando solo había 1 y el stock terminó en `0` en lugar de detectar la falta de inventario. Este fenómeno se conoce como **Actualización Perdida (Lost Update)**.

### Niveles de aislamiento y estrategias de bloqueo
1. **Bloqueo Pesimista (`SELECT ... FOR UPDATE`):** La Transacción A bloquea la fila del producto mientras la lee; la Transacción B queda en espera hasta que A termine su `COMMIT`, leyendo entonces `stock = 0` y rechazando la segunda venta.
2. **Control de Concurrencia Optimista (Versionado):** La tabla incluye una columna `version` (o se verifica la condición en la escritura):
   `UPDATE productos SET stock = stock - 1 WHERE id = 'p_11' AND stock >= 1;`
   Si la consulta afecta `0` filas, la aplicación sabe que otro proceso consumió la última unidad un instante antes y aborta la venta limpiamente.

---

## 4. Cómo funciona un índice por dentro (y cuándo empeora el sistema)

Cuando una tabla tiene 50 filas, buscar por `email` recorriendo toda la tabla (*Sequential Scan* o *Full Table Scan*) tarda microsegundos. Cuando tiene 5 millones de filas, recorrer toda la tabla en cada petición satura el disco y la CPU.

### Árboles B+ (B-Tree)
La mayoría de los índices relacionales se construyen como **árboles balanceados (B-Tree)** ordenados por el valor de la columna indexada, donde las hojas apuntan a la ubicación física de la fila en la tabla.
* Sin índice, encontrar un registro entre $N$ filas requiere revisar hasta $O(N)$ elementos.
* Con un índice B-Tree, la búsqueda baja a complejidad logarítmica $O(\log N)$: en una tabla de 10 millones de filas, el motor llega al registro en apenas 3 o 4 saltos de nodos.

### El costo oculto de los índices
Los índices **no son gratuitos**:
1. **Aceleran las lecturas (`SELECT`), pero frenan las escrituras (`INSERT`, `UPDATE`, `DELETE`):** Cada vez que insertas o modificas una fila, la base de datos debe actualizar la tabla principal **y reordenar cada índice** asociado.
2. **Índices compuestos y orden de columnas:** Un índice en `(empresa_id, fecha_creacion)` acelera búsquedas por `empresa_id` solo o por `empresa_id + fecha_creacion`, pero **no** acelera búsquedas que filtren únicamente por `fecha_creacion` (principio del prefijo izquierdo).

---

## 5. El problema de consultas N+1

Uno de los errores de rendimiento más comunes al usar ORMs o asistentes de IA ocurre al listar registros relacionados:
1. Ejecutas **1 consulta** para traer 100 pedidos (`SELECT * FROM pedidos LIMIT 100`).
2. Luego, dentro de un bucle por cada pedido, ejecutas **1 consulta extra** para traer los datos del cliente (`SELECT * FROM clientes WHERE id = ?`).

Para mostrar una sola pantalla, tu aplicación acaba de disparar **101 viajes de red** a la base de datos. Con 1,000 pedidos serán 1,001 viajes.

**Solución:** Resolver la relación en una sola operación mediante `JOIN` o carga agrupada (`WHERE id IN (...)`), reduciendo 101 viajes de red a 1 o 2 consultas eficientes.

---

## 6. Caché e invalidación: velocidad vs. frescura de datos

Una **caché** almacena resultados precalculados o consultados con frecuencia en memoria rápida (como Redis o memoria del proceso) para evitar repetir consultas costosas.

El desafío real no es guardar en caché, sino saber **cuándo borrar o actualizar ese dato** (*invalidación de caché*):
* **TTL (Time-To-Live):** El dato expira automáticamente tras $X$ segundos (por ejemplo, un catálogo público puede tolerar 60 segundos de retraso).
* **Invalidación explícita por evento:** Cuando se actualiza el precio de un producto en la base de datos, el servicio borra inmediatamente la clave correspondiente en caché.
* **Cuándo NO usar caché:** Nunca uses caché con TTL largo como fuente autoritativa para saldos financieros, stock crítico o permisos recién revocados, donde leer un dato viejo de hace 10 segundos rompe un invariante del negocio.

---

## Laboratorio de diseño (Ejercicios del Capítulo 2)

Toma el modelo de dominio que definiste en el Capítulo 0 y llévalo a un diseño físico de datos:

1. **Esquema relacional y restricciones:** Define 3 tablas relacionadas con sus columnas, claves primarias (`PK`), claves foráneas (`FK`) y al menos 2 restricciones `CHECK` o `UNIQUE` que protejan invariantes reales.
2. **Diseño de transacción:** Describe una operación de tu sistema que modifique al menos 2 tablas distintas y explica qué pasaría si fallara a mitad de camino sin una transacción ACID.
3. **Prevención de actualización perdida:** Explica cómo evitarías que dos usuarios simultáneos consuman el último cupo, asiento o unidad disponible de tu sistema.
4. **Estrategia de índices:** Elige las 2 consultas más frecuentes de tu aplicación y especifica qué índices (simples o compuestos, respetando el orden de columnas) crearías para evitar escaneos completos de tabla.
