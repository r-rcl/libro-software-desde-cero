# Capítulo 3: Cómo se comunican las partes de una aplicación

Ya tienes dos piezas claras: la pantalla donde ocurre la acción (Capítulo 1) y el lugar donde se guardan los datos de forma permanente (Capítulo 2). Ahora falta entender **cómo viaja la información entre ambas partes** y cómo se conecta tu aplicación con servicios externos.

## 1. Cliente, servidor y API

En casi cualquier aplicación moderna vas a ver estos tres términos:
- **Cliente:** Quien pide algo o muestra la pantalla (por ejemplo, el navegador en tu computadora, una app en el celular o un script).
- **Servidor:** La computadora o programa que recibe el pedido, aplica las reglas, habla con la base de datos y devuelve una respuesta.
- **API (Interfaz de Programación de Aplicaciones):** El "mostrador" o contrato de comunicación entre ambos. Define qué pedidos se pueden hacer, a qué dirección van y qué formato tienen.

Piensa en una API como la ventanilla de atención: no entras tú directamente al archivo de atrás; pides algo siguiendo las reglas de la ventanilla y te entregan una respuesta.

## 2. Peticiones, respuestas y códigos de estado

Cuando el cliente habla con un servidor por la web, envía una **petición** (*request*) y el servidor devuelve una **respuesta** (*response*).

En una petición típica se suele indicar:
- **Qué acción quieres hacer:** leer datos, crear algo nuevo, actualizar un registro o borrarlo.
- **A qué recurso apuntas:** por ejemplo, una lista de clientes o un registro específico.
- **Qué datos envías:** muchas veces un paquete en formato JSON con los campos del formulario.

Al responder, el servidor incluye un **código de estado** para resumir qué pasó:
- **200 / 201:** Todo salió bien (se leyó o se creó correctamente).
- **400:** Faltó algún dato obligatorio o el pedido venia mal formado.
- **401 / 403:** No iniciaste sesión o no tienes permiso para esa acción.
- **404:** No se encontró lo que pediste.
- **500:** Ocurrió un error interno en el servidor.

## 3. Consumir servicios externos y manejar fallos

Tu aplicación no tiene por qué hacerlo todo desde cero. Muchas veces le pide datos o acciones a otro servicio (por ejemplo, enviar un correo, consultar un mapa, procesar un pago o pedir ayuda a un modelo de lenguaje).

El problema aparece cuando asumes que la red o el servicio externo **siempre** van a responder rápido y sin errores. En la vida real pasa esto:
- Se cae o se pone lento el internet.
- El servicio externo tarda demasiado o devuelve un error temporal.
- Llega una respuesta vacía o con un formato distinto al esperado.

Por eso, una buena aplicación muestra avisos claros cuando algo tarda o falla, evita quedarse "colgada" esperando para siempre y reintenta solo cuando tiene sentido.

## Regla de oro: diseña primero el ida y vuelta antes de escribir código

Antes de pedirle a una IA que conecte botones con una base de datos o un servicio externo, aclara:
1. **Qué envía** la pantalla cuando ocurre la acción.
2. **Qué debe revisar o hacer** el servidor antes de responder.
3. **Qué recibe** la pantalla si sale bien y **qué muestra** si falla.

## Ejercicio práctico
Toma una acción de tu sistema (por ejemplo, *"Guardar nuevo registro"* o *"Buscar por nombre"*):
1. Escribe qué **envía** el cliente y qué **responde** el servidor cuando todo sale bien.
2. Elige **dos códigos o situaciones de error** (por ejemplo, dato faltante o fallo de red) y anota qué debería ver la persona en pantalla.
