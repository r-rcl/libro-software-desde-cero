# Capítulo 1: Interfaces Reactivas, Ciclo de Vida del Estado y Condiciones de Carrera

En el Capítulo 0 vimos que un sistema de software transforma intenciones en hechos consistentes bajo invariantes claros. La **interfaz de usuario (UI)** —sea una aplicación web en el navegador, una app móvil nativa o una vista de escritorio— es el lugar donde la intención humana nace y donde se proyecta una **vista parcial y temporal** del estado del sistema.

Entender cómo funciona una interfaz por dentro evita dos errores extremos: tratarla como si fuera un simple dibujo estático o, por el contrario, cargarla con lógica de negocio, cálculos críticos y permisos que no le pertenecen.

---

## 1. El bucle fundamental de una interfaz: Evento -> Transición -> Renderizado

Una interfaz moderna no es un conjunto de piezas sueltas que se mueven al azar; opera como un bucle continuo de retroalimentación:

1. **Captura de eventos (Input / Signals):** El usuario o el sistema emite un evento discretizable: `ClickGuardar`, `CambioInputBusqueda`, `SeleccionFila`, `MontajeVista`, `RespuestaRedOk` o `TimeoutRed`.
2. **Evaluación y transición de estado:** El manejador de estado recibe el evento actual, lee el estado vigente y calcula el **siguiente estado** (o dispara una operación asíncrona hacia el backend).
3. **Renderizado (Proyección visual):** La capa visual lee el nuevo estado y actualiza únicamente los elementos necesarios para reflejarlo.

La clave de este modelo es **unidireccionalidad**: la vista muestra el estado y despacha eventos; no muta arbitrariamente estructuras internas desde diez lugares distintos sin control.

---

## 2. Anatomía del estado: Estado base, estado derivado y estado de servidor

Uno de los mayores focos de bugs en interfaces es mezclar tres tipos de estado que tienen ciclos de vida y reglas distintas:

### A. Estado base (fuente local de interacción)
Es lo que el usuario está manipulando en este instante antes de confirmarlo o enviarlo: el texto escrito en un campo de búsqueda, la pestaña activa, el filtro seleccionado o un borrador de formulario.

### B. Estado derivado (valores calculados)
Es cualquier dato que puede obtenerse aplicando una función pura sobre otro estado ya existente. Por ejemplo:
* Si tienes `items` en un carrito o lista de tareas, el `totalRegistros` o `hayPendientes` es **derivado**, no un estado independiente que debas actualizar a mano en cinco sitios.
* Guardar estado derivado como si fuera estado independiente provoca **desincronización**: el contador dice `4` ítems pero la lista muestra `3`.

> **Regla de ingeniería:** Si un valor puede calcularse de forma determinista a partir de otro estado, calcúlalo; no lo dupliques como estado mutable separado.

### C. Estado de servidor (caché / instantánea remota)
Los datos que vienen de una base de datos o servicio remoto (por ejemplo, la lista de clientes o el saldo de una cuenta) **no pertenecen realmente al navegador**: la UI solo posee una **copia en caché** con una marca de tiempo o versión, sujeta a quedar obsoleta en cualquier milisegundo porque otro usuario o proceso pudo haberla modificado.

---

## 3. Máquinas de estado en la UI: eliminar los "estados imposibles"

Cuando una operación asíncrona se modela con variables booleanas sueltas (`isLoading`, `isError`, `isSuccess`, `data`), es fácil caer en combinaciones contradictorias, como `isLoading = true` y `isError = true` al mismo tiempo, o mostrar un mensaje de éxito de una petición anterior mientras falla la actual.

Modelar una **máquina de estados explícita** para el ciclo de una operación acota qué puede ocurrir en cada fase:

    [IDLE] --(submit)--> [SUBMITTING] --(ok)--> [SUCCESS]
                             |
                             +--(error)--> [ERROR] --(retry)--> [SUBMITTING]

En `[SUBMITTING]`:
* El botón principal se deshabilita o muestra indicador de progreso para evitar envíos duplicados accidentales.
* Se bloquean ediciones conflictivas sobre el mismo registro mientras viaja la petición.
* Si ocurre `error`, se conserva lo que el usuario escribió para que no pierda su trabajo y pueda reintentar o corregir.

---

## 4. Condiciones de carrera (Race Conditions) y asincronía real

En redes reales, **las peticiones no siempre llegan en el mismo orden en que fueron enviadas**. Este es uno de los fallos más sutiles y frecuentes en interfaces interactivas.

### Escenario clásico: búsqueda o carga rápida
1. El usuario escribe `"Mar"` -> se lanza `Peticion_1` (tarda 600 ms por congestión).
2. 120 ms después, el usuario escribe `"Maria"` -> se lanza `Peticion_2` (responde en 90 ms).
3. La UI muestra los resultados de `"Maria"`.
4. 390 ms después llega tardíamente `Peticion_1` (`"Mar"`) y **sobrescribe** en pantalla los resultados más recientes de `"Maria"`.

El usuario ve datos que corresponden a un texto anterior al que está viendo en la caja de búsqueda.

### Estrategias de defensa
* **Cancelación de peticiones obsoletas:** Cancelar la petición anterior (`AbortController` en entornos web o token de cancelación equivalente) cuando llega una nueva intención que la reemplaza.
* **Identificador de secuencia / generación (`requestId`):** Asignar un número incremental a cada petición y descartar en la UI cualquier respuesta cuyo `requestId` sea menor que el último solicitado (`latestRequestId`).

---

## 5. Sincronización pesimista vs. optimista

Cuando el usuario ejecuta una acción que debe persistirse, existen dos estrategias principales para actualizar la UI:

### Actualización pesimista
La interfaz espera la confirmación del servidor antes de dar por completada la acción:
* **Ventaja:** Alta fidelidad con el estado real del servidor; ideal para operaciones críticas, cobros, cambios de permisos o reglas complejas que pueden ser rechazadas.
* **Desventaja:** Si la red tiene latencia alta (por ejemplo, conexiones móviles inestables), la respuesta visual se siente más lenta.

### Actualización optimista
La interfaz aplica el cambio visual de inmediato asumiendo que el servidor responderá bien, y hace **rollback** (revierte el cambio y notifica el error) si el servidor rechaza la operación o falla la red:
* **Ventaja:** Sensación de respuesta instantánea (por ejemplo, marcar/desmarcar un ítem o reordenar una prioridad).
* **Desventaja:** Exige tener claro cómo revertir el estado anterior de forma limpia y qué hacer si el usuario sigue interactuando mientras la petición falla.

---

## 6. Doble envío, idempotencia y fronteras de responsabilidad

Un usuario impaciente tocando dos veces *"Guardar"*, una reconexión automática o un toque accidental en pantalla táctil pueden disparar el mismo evento dos veces en cuestión de milisegundos.

* **En la UI:** Deshabilitar el disparador durante la ejecución activa y evitar que el estado visual dispare efectos duplicados al re-renderizarse.
* **En el sistema completo:** La UI puede prevenir clics accidentales, pero **la idempotencia real** (garantizar que repetir la misma operación produzca el mismo efecto final sin duplicar registros ni cargos) debe respaldarse también en el backend/persistencia mediante claves o reglas consistentes.

Asimismo, recuerda la frontera estricta del Capítulo 0:
* **La UI decide:** presentación, foco, filtros visuales, mensajes claros, validaciones tempranas de formato/campos obligatorios para guiar al usuario.
* **La UI NO decide:** si un usuario tiene permiso real para ver/editar/borrar, precios o reglas de negocio definitivas, ni integridad de datos.

---

## Laboratorio de diseño (Ejercicios del Capítulo 1)

Aplica estos conceptos a una pantalla concreta de un proyecto tuyo:

1. **Separación de estados:** Lista para esa pantalla al menos 2 piezas de *estado base*, 2 de *estado derivado* y 1 de *estado de servidor*. Explica qué bug ocurriría si convirtieras uno de los derivados en estado base editable.
2. **Máquina de estados de una acción:** Dibuja los estados de un formulario de envío (`idle`, `submitting`, `error`, `success`) y anota qué debe estar habilitado o bloqueado en cada estado.
3. **Condición de carrera:** Describe un flujo de tu pantalla donde dos peticiones asíncronas puedan llegar desordenadas y explica cómo evitarías que una respuesta vieja pise a una nueva.
4. **Pesimista vs. optimista:** Elige dos acciones distintas de tu aplicación (una apta para actualización optimista y otra que exija actualización pesimista) y justifica tu elección según el riesgo de error y la latencia.
