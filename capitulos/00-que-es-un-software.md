# Capítulo 0: Anatomía de un Sistema de Software, Modelado de Dominio e Invariantes

Cuando alguien dice *"quiero hacer una aplicación"*, suele imaginar pantallas: un formulario de inicio de sesión, una tabla con registros, un botón para exportar. Sin embargo, en ingeniería de software, las pantallas son apenas la superficie de contacto. Un sistema real es un **motor de reglas y estado** que transforma entradas inciertas en hechos consistentes, auditables y recuperables.

Este capítulo establece los cimientos arquitectónicos del libro: cómo descomponer un problema del mundo real en un modelo de software riguroso antes de escribir una sola línea de código o delegar trabajo a un agente de inteligencia artificial.

---

## 1. El software como máquina de transformación de estado

Todo sistema de información —desde un punto de venta de barrio hasta un sistema bancario o una plataforma educativa— puede reducirse a tres responsabilidades fundamentales:

1. **Capturar intenciones externas:** Recibir acciones de usuarios, sensores u otros sistemas (por ejemplo, *"registrar una venta"*, *"inscribir un alumno"*, *"marcar un pedido como entregado"*).
2. **Aplicar reglas e invariantes:** Decidir si esa intención es válida según el estado actual del mundo y las normas del negocio.
3. **Persistir hechos:** Guardar el resultado de manera durable para que cualquier consulta futura refleje la realidad sin ambigüedades.

Cuando un proyecto fracasa o se vuelve inmantenible a las pocas semanas, casi siempre ocurre porque se confundió la **representación visual** (cómo se dibuja un dato en pantalla) con el **modelo de dominio** (qué significa ese dato y qué reglas gobiernan su ciclo de vida).

---

## 2. Modelado del dominio: Entidades, Eventos e Invariantes

Antes de elegir un lenguaje, un framework o una base de datos, un ingeniero define el **dominio** del problema. Para hacerlo con rigor, identifica tres elementos:

### A. Entidades y Objetos de Valor
* **Entidad:** Todo aquello que tiene identidad propia a lo largo del tiempo, incluso si sus atributos cambian. Un cliente sigue siendo el mismo cliente aunque cambie su número de teléfono o su dirección. Por eso necesita un identificador inmutable (`id`).
* **Objeto de Valor (Value Object):** Un dato definido únicamente por sus atributos, sin identidad propia. Un monto monetario (`150.00 BOB`), un rango de fechas o una dirección postal son objetos de valor: si cambian, representan otro valor distinto.

### B. Eventos de Dominio (Hechos ocurridos)
Un evento de dominio es algo que ya sucedió en el pasado y no puede deshacerse, aunque pueda compensarse con un evento posterior:
* `PedidoCreado`
* `PagoConfirmado`
* `StockDescontado`
* `FacturaAnulada`

Observa la diferencia crítica: si un cliente paga y luego pide devolución, en un sistema serio **no se borra el pago original**; se registra un evento nuevo (`ReembolsoEmitido`) que preserva la trazabilidad completa.

### C. Invariantes (Las leyes físicas del sistema)
Un **invariante** es una condición que debe cumplirse **siempre**, sin excepción, antes y después de cualquier operación:
* *"El saldo disponible de una cuenta nunca puede ser negativo."*
* *"La suma de los ítems de una factura debe coincidir exactamente con el total cobrado."*
* *"Un asiento de avión no puede asignarse a dos pasajeros distintos en el mismo vuelo."*

Si el código permite que un invariante se rompa aunque sea durante unos milisegundos o bajo carga concurrente, el sistema tiene un defecto estructural grave.

---

## 3. Fuente Única de Verdad (Single Source of Truth)

Uno de los errores más costosos en el desarrollo inicial es duplicar el mismo dato calculado en múltiples lugares sin definir quién manda.

Supongamos que tienes una tabla de `ventas` y una tabla de `productos` con una columna `stock_actual`.
* Si guardas `stock_actual` como un número suelto que cualquiera edita directamente, tarde o temprano el stock dirá `12` mientras que la suma de entradas menos salidas dirá `9`.
* **Diseño correcto:** O bien la tabla de movimientos de inventario (`entradas` y `salidas`) es la fuente única de verdad y el stock se calcula a partir de ella, o bien cada actualización de `stock_actual` ocurre dentro de una **transacción atómica** junto con el registro del movimiento.

> **Principio de diseño:** Nunca confíes en datos derivados guardados en la interfaz del usuario (como un total calculado en el navegador) como fuente de verdad. El servidor debe recalcular y verificar todo contra los registros autoritativos.

---

## 4. El ciclo de vida de un dato: Estados y Transiciones

Muchos sistemas modelan el estado de un proceso con texto libre o banderas booleanas dispersas (`pagado: true`, `enviado: true`, `cancelado: false`). Ese enfoque explota cuando aparecen combinaciones imposibles, como `pagado: true, enviado: true, cancelado: true`.

La solución profesional es modelar una **Máquina de Estados Finitos (FSM)**: defines estados explícitos y las únicas transiciones permitidas entre ellos.

    [BORRADOR] ---> [CONFIRMADO] ---> [EN_PREPARACION] ---> [ENTREGADO]
         |                |
         +-------> [CANCELADO] <-------+

Observa qué impide este diagrama:
* No se puede pasar directamente de `BORRADOR` a `ENTREGADO` sin confirmar.
* No se puede pasar de `ENTREGADO` a `CANCELADO` (requeriría un flujo distinto de `DEVOLUCION`).
* Cada transición tiene precondiciones claras (por ejemplo, para pasar a `CONFIRMADO`, debe haber al menos un ítem y stock suficiente).

---

## 5. Complejidad esencial vs. Complejidad accidental

En su clásico ensayo *No Silver Bullet*, Fred Brooks distinguió dos tipos de dificultad al construir software:

1. **Complejidad esencial:** La dificultad inherente al problema del negocio (calcular impuestos con múltiples excepciones legales, sincronizar inventario entre varias sucursales sin internet estable, gestionar permisos jerárquicos). Esta complejidad **no se elimina**; solo se modela con claridad.
2. **Complejidad accidental:** La dificultad que nosotros mismos añadimos al elegir herramientas innecesariamente complejas, mezclar capas, duplicar lógica o escribir código opaco.

Cuando uses agentes de IA para construir rápido, el mayor peligro es generar toneladas de **complejidad accidental**: archivos gigantes, dependencias redundantes y flujos que funcionan en apariencia pero nadie puede explicar ni depurar.

---

## 6. Arquitectura en capas: Separación de responsabilidades

Para que un sistema sobreviva al crecimiento y a los cambios constantes, se organiza en capas con fronteras claras:

1. **Capa de Presentación (UI / Frontend):** Renderiza el estado actual, captura eventos del usuario y realiza validaciones tempranas de usabilidad. No contiene reglas críticas del negocio.
2. **Capa de Aplicación / Casos de Uso:** Orquesta las acciones del sistema (por ejemplo, `RegistrarVenta`). Coordina la lectura de datos, la llamada a las reglas de dominio y el guardado.
3. **Capa de Dominio:** Contiene las entidades, máquinas de estado e invariantes puros. No sabe si los datos vienen de una web, una app móvil o una terminal.
4. **Capa de Infraestructura / Persistencia:** Implementa los detalles técnicos: consultas SQL, llamadas a APIs externas, envío de correos o almacenamiento de archivos.

---

## Caso de estudio aplicado: De la idea vaga a la especificación técnica

Imagina que alguien te pide: *"Hazme un sistema para controlar préstamos de herramientas en un taller."*

**Enfoque superficial (propenso a fallos):**
* Crear una pantalla con campos: `Persona`, `Herramienta`, `Fecha`, `Devuelto (sí/no)`.

**Enfoque de ingeniería (sólido):**
* **Entidades:** `Herramienta` (`id`, `codigo_inventario`, `estado_fisico`), `Usuario` (`id`, `rol`), `Prestamo` (`id`, `herramienta_id`, `usuario_id`, `fecha_salida`, `fecha_limite`, `fecha_devolucion_real`, `estado`).
* **Invariantes:**
  1. Una herramienta en estado `PRESTADA` o `EN_MANTENIMIENTO` no puede volver a prestarse.
  2. Solo un usuario con rol `ENCARGADO` puede registrar una salida o recepción.
  3. Al registrar la devolución, si el estado físico reportado es `DAÑADA`, la herramienta pasa automáticamente a `EN_MANTENIMIENTO` y bloquea futuros préstamos.
* **Máquina de estados del préstamo:** `ACTIVO -> DEVUELTO_A_TIEMPO`, `ACTIVO -> DEVUELTO_CON_RETRASO`, `ACTIVO -> EXTRAVIADO`.

---

## Laboratorio de diseño (Ejercicios del Capítulo 0)

Antes de avanzar al Capítulo 1, toma un proyecto real tuyo (actual o futuro) y redacta su **Documento de Dominio** respondiendo con precisión:

1. **Entidades vs. Valores:** Lista 3 entidades principales con sus identificadores y 2 objetos de valor.
2. **Tres Invariantes Irrompibles:** Escribe 3 reglas que, si llegaran a violarse en la base de datos, corromperían el negocio.
3. **Máquina de Estados:** Dibuja (usando flechas de texto) los estados posibles de tu entidad principal y especifica qué condición exige cada transición.
4. **Detección de Fuentes de Verdad:** Identifica un dato calculado (ej. saldo, promedio, stock, puntaje) y define exactamente cómo evitarás que se desincronice respecto a los registros base.
