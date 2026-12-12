# Capítulo 3: Comunicación en Red, Contratos de API, Idempotencia y Resiliencia

En el Capítulo 2 vimos cómo estructurar y proteger los datos dentro de una base de datos. En cuanto separas la interfaz del servidor, o conectas tu aplicación con otro servicio o API externa, aparece un cambio fundamental de naturaleza: **la llamada ya no ocurre dentro de la misma memoria; cruza una red**.

En memoria local, una llamada a una función suele ser rápida y determinista: o devuelve un valor o lanza una excepción conocida. En red, **el emisor puede no saber si el mensaje llegó, si el servidor lo procesó o si la respuesta se perdió en el camino**. Este es el primer axioma de los sistemas distribuidos: **la red no es fiable**.

---

## 1. ¿Qué es realmente una API?

Una **API** (*Application Programming Interface*, o **Interfaz de Programación de Aplicaciones**) es un **contrato formal de comunicación** que define cómo un programa o sistema puede pedir datos o ejecutar acciones en otro componente o servicio sin necesitar conocer cómo está implementado por dentro.

Piensa en una API como el **mostrador o menú de un restaurante**:
* Tú no entras a la cocina, no sabes qué marca de sartén usan ni cómo está organizada la despensa (esa es la implementación interna).
* Miras el menú (qué platos existen y qué datos o variantes piden), haces un pedido siguiendo las reglas del mostrador y recibes una respuesta (el plato o un aviso de que algo agotó).

En software, el término **API** se usa en distintos niveles:
* **API web / HTTP (muy común en aplicaciones y servicios):** Expone operaciones sobre la red (por ejemplo, `POST /api/ordenes` o `GET /api/clientes/42`) usando URLs, métodos, cabeceras y cuerpos de datos (como JSON).
* **API de librería, módulo o sistema operativo:** Las funciones, clases o llamadas al sistema que un lenguaje o entorno te permite invocar dentro de tu propio código.

Una API web típica se describe por cuatro piezas concretas:
1. **Dirección y método:** Qué recurso o acción se invoca y con qué intención (leer, crear, actualizar, eliminar).
2. **Cabeceras (*Headers*):** Metadatos de la petición, como el formato del contenido (`Content-Type: application/json`), credenciales/tokens o claves de idempotencia.
3. **Cuerpo (*Body* / Payload) o parámetros:** Los datos enviados (por ejemplo, los campos de una nueva venta o filtros de búsqueda).
4. **Respuesta:** Un código de estado y un cuerpo estructurado (éxito con datos o error explicado).

---

## 2. Fronteras de red: Cliente, Servidor y Contratos de API

Cuando un cliente (navegador, app móvil, CLI o un servicio) habla con un servidor o API, ambos se acoplan mediante un **contrato** que define:
* **Dirección y método / operación:** Qué recurso se consulta o qué acción se solicita (`GET`, `POST`, `PUT`, `PATCH`, `DELETE`, o una operación RPC definida).
* **Esquema de entrada y salida:** Qué campos son obligatorios, de qué tipo son (`string`, `integer`, `boolean`, ISO-8601 date, etc.) y cómo se estructuran los errores.
* **Semántica de respuesta:** Qué significa cada código de estado y qué garantiza el servidor cuando responde.

Un error habitual al construir software con agentes de IA es dejar el contrato implícito (*"que devuelva lo que necesite la pantalla"*). Cuando el contrato es ambiguo, un pequeño cambio en el payload o en un campo `null` rompe silenciosamente al consumidor.

### Validación en la frontera (Boundary Validation)
Todo dato que entra desde el exterior (un formulario, un webhook, un parámetro de URL o una respuesta de un servicio tercero) llega **sin confianza**. La frontera del servidor debe:
1. Validar tipos, rangos, formatos y campos requeridos antes de tocar la base de datos o lógica crítica.
2. Rechazar entradas inválidas con respuestas claras (`400` o `422`) y mensajes útiles, sin filtrar trazas internas ni detalles sensibles del sistema.

---

## 2. Semántica HTTP y códigos de estado con criterio

En APIs web sobre HTTP, los códigos de estado no son decorativos; comunican el resultado exacto de la petición para que el cliente sepa qué hacer a continuación:

* **`200 OK` / `201 Created` / `204 No Content`:** La petición fue aceptada y procesada (`201` al crear un nuevo recurso, `204` cuando la operación tuvo éxito y no hay cuerpo que devolver).
* **`400 Bad Request` / `422 Unprocessable Entity`:** El problema está en la petición del cliente (JSON mal formado, tipo incorrecto, regla de validación incumplida). Reintentar exactamente la misma petición sin corregirla volverá a fallar.
* **`401 Unauthorized`:** No hay identidad verificada (falta o expiró la credencial/sesión).
* **`403 Forbidden`:** La identidad es conocida, pero no tiene permiso para ejecutar esa acción sobre ese recurso.
* **`404 Not Found`:** El recurso solicitado no existe (o no es visible bajo el contexto actual).
* **`409 Conflict`:** La petición choca con el estado actual del recurso (por ejemplo, intentar crear un código duplicado o avanzar un registro desde un estado incompatible).
* **`429 Too Many Requests`:** Se excedió el límite de peticiones permitido en una ventana de tiempo (*rate limiting*).
* **`500 Internal Server Error` / `502 Bad Gateway` / `503 Service Unavailable` / `504 Gateway Timeout`:** Fallos del lado del servidor o de intermediarios/dependencias. A diferencia de un `400`, aquí el fallo suele ser transitorio o interno y puede requerir diagnóstico del servidor o reintento controlado.

---

## 3. Latencia, Timeouts y el problema de la "petición colgada"

En un entorno local todo parece instantáneo; en producción aparecen colas de red, saturación de CPU, bloqueos en base de datos o caídas parciales de un proveedor externo.

Si una petición no tiene un **timeout** (límite máximo de espera), el hilo o conexión puede quedarse esperando indefinidamente. Si decenas o cientos de peticiones se quedan colgadas esperando a un servicio lento, el servidor agota sus conexiones o memoria y **cae completo** por culpa de una dependencia lenta.

### Regla de presupuestos de tiempo (Timeout Budgets)
* Define siempre **timeouts explícitos** de conexión y de lectura/respuesta en cada llamada saliente.
* Si tu endpoint público tiene un límite total de 5 segundos y llama a un servicio externo, el timeout de esa llamada externa debe ser **menor** que el presupuesto total (por ejemplo, 1.5 o 2 segundos), dejando margen para manejar el error y responder.

---

## 4. Reintentos, Exponential Backoff + Jitter e Idempotencia

Cuando ocurre un fallo transitorio (un `503`, un microcorte de red o un `429`), reintentar puede salvar la operación. Sin embargo, **reintentar sin cuidado empeora el problema**: si un servidor ya está saturado y todos los clientes reintentan cada 100 ms al mismo tiempo, generan un ataque de denegación de servicio sobre sí mismos (*retry storm*).

### Exponential Backoff con Jitter
1. **Backoff exponencial:** Esperar cada vez más entre reintentos (por ejemplo, `0.5s`, `1s`, `2s`, `4s`), hasta un máximo acotado y un número máximo de intentos.
2. **Jitter (aleatoriedad):** Añadir un pequeño factor aleatorio al tiempo de espera para que miles de clientes no reintenten sincronizados en el exacto mismo milisegundo.
3. **No reintentar lo que no tiene sentido:** Un `400`, `401`, `403` o `404` determinista no se arregla reintentando diez veces.

### Idempotencia: la red se duplica, el efecto no debe duplicarse
Imagina que el cliente envía `POST /pagos` para cobrar una orden. La petición llega al servidor, el cobro se registra, pero **la respuesta se pierde antes de volver al cliente** por un corte de red. El cliente sufre un timeout y reintenta `POST /pagos`.

Sin idempotencia, el cliente cobra **dos veces**.

Una operación es **idempotente** cuando ejecutarla una vez o múltiples veces con la misma identidad de operación produce **el mismo estado final** sin repetir el efecto colateral:
* Se envía una **Clave de Idempotencia** única por intención de negocio (por ejemplo, `Idempotency-Key: pay_98a7f6...`).
* El servidor registra el resultado asociado a esa clave de forma atómica: si llega una repetición con la misma clave, devuelve el resultado ya registrado en lugar de volver a ejecutar el cobro o crear un duplicado.

---

## 5. Fallos en cascada y Circuit Breaker

Cuando el Servicio A depende del Servicio B y el Servicio B empieza a fallar o tardar 10 segundos:
* Si A sigue martillando a B en cada petición entrante, desperdicia recursos y alarga la latencia de todo el sistema.

El patrón **Circuit Breaker (Interruptor)** funciona como un interruptor termomagnético:
* **CERRADO (`Closed`):** El tráfico fluye normal hacia la dependencia; se cuentan errores/timeouts.
* **ABIERTO (`Open`):** Si se supera el umbral de fallos, el interruptor se "abre" y **falla rápido** de inmediato sin esperar el timeout, protegiendo al sistema y permitiendo que la dependencia se recupere.
* **SEMIABIERTO (`Half-Open`):** Tras un tiempo de enfriamiento, deja pasar unas pocas peticiones de prueba: si responden bien, vuelve a `Closed`; si fallan, regresa a `Open`.

---

## 6. Errores parciales y degradación elegante

En la vida real, una pantalla o flujo puede depender de más de una fuente de datos (por ejemplo, cargar el perfil principal y además un widget de recomendaciones o estadísticas secundarias).

No todo error tiene la misma gravedad:
* Si falla una **dependencia crítica** (no se puede autenticar o no se puede guardar la orden), el flujo debe fallar de forma explícita y segura.
* Si falla una **dependencia secundaria o enriquecedora**, a menudo es preferible una **degradación elegante** (mostrar la información principal y un aviso discreto de que el bloque secundario no está disponible ahora) antes que tirar abajo toda la vista.

---

## Laboratorio de diseño (Ejercicios del Capítulo 3)

Diseña la frontera de red de una operación real de un proyecto tuyo:

1. **Contrato de petición y respuesta:** Define una operación (crear o actualizar un recurso) especificando método/ruta, campos de entrada con sus validaciones de frontera y qué códigos de estado devolverá ante éxito, error de validación, falta de permisos y conflicto.
2. **Idempotencia ante pérdida de respuesta:** Describe qué ocurre si el cliente envía una creación o pago, sufre un timeout al recibir la respuesta y reintenta. Explica cómo evitarías registros o cobros duplicados.
3. **Timeouts y reintentos seguros:** Indica qué timeout pondrías a una llamada externa, cuántos reintentos máximos permitirías con *backoff + jitter* y qué códigos de error **no** deberías reintentar.
4. **Degradación elegante:** Identifica una funcionalidad secundaria de tu sistema y explica cómo debería comportarse la aplicación si ese servicio externo responde lento o falla por completo.
