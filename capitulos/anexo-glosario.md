# Anexo: Glosario Esencial desde Cero

Este glosario reúne en lenguaje claro los términos técnicos que aparecen a lo largo del libro para que puedas consultarlos rápido sin perder el hilo.

## Arquitectura y entornos
* **Cliente:** El programa o interfaz que inicia una solicitud o muestra información al usuario (por ejemplo, el navegador web, una app móvil o una herramienta de línea de comandos).
* **Servidor:** Un programa o máquina remota que escucha peticiones, aplica reglas, consulta o guarda datos y devuelve respuestas.
* **Entorno (Desarrollo, Pruebas, Producción):** Los distintos contextos donde corre el software. *Desarrollo* es donde construyes y pruebas cambios; *producción* es donde opera el sistema real con datos y usuarios reales.
* **Despliegue (*Deploy*):** El proceso de publicar o actualizar una versión del software en un entorno para que pueda ejecutarse o usarse.
* **Dependencia:** Una librería, paquete, base de datos o servicio externo del que tu código depende para funcionar.

## Datos y persistencia
* **Persistencia:** Guardar información en un medio durable (como disco o base de datos) para que sobreviva al cierre del programa o reinicio del equipo.
* **Base de datos relacional y SQL:** Sistema que organiza datos en tablas relacionadas mediante claves y suele consultarse o definirse con **SQL** (*Structured Query Language*).
* **ORM (*Object-Relational Mapping*):** Herramienta o librería que permite trabajar con tablas y filas de una base de datos usando objetos o estructuras del lenguaje de programación.
* **Migración:** Un cambio controlado y versionado sobre la estructura de la base de datos (por ejemplo, crear una tabla, añadir una columna o crear un índice).
* **TTL (*Time-To-Live*):** Tiempo de vida máximo de un dato (por ejemplo, en caché o en un token) antes de considerarse vencido o expirado.

## Red, APIs y asincronía
* **API (*Application Programming Interface*):** Contrato que define cómo un software solicita datos o acciones a otro componente, librería o servicio remoto.
* **Endpoint:** Una dirección o ruta específica de una API (por ejemplo, `/api/clientes`) combinada con una operación o método donde se envía o pide algo.
* **Payload:** El paquete de datos (a menudo en formato JSON) que viaja dentro de una petición o respuesta.
* **Asincronía:** Ejecutar una tarea (como una consulta de red o lectura de archivo) sin congelar todo el programa mientras espera a que termine.
* **Latencia:** El tiempo que tarda en completarse un viaje o medición (por ejemplo, desde que se envía una petición hasta que llega la respuesta).
* **Webhook:** Una notificación automática (normalmente una petición HTTP) que un servicio envía a una URL de tu sistema cuando ocurre un evento.

## Seguridad, pruebas y trabajo con código
* **Sesión y Token:** Mecanismos para mantener y verificar la identidad autenticada de un usuario o cliente entre peticiones sin pedir contraseña en cada paso.
* **Hash:** Transformación unidireccional de un dato en una huella de longitud fija; se usa, entre otras cosas, para verificar integridad o contraseñas sin guardar la contraseña en texto plano.
* **Prueba automatizada:** Código que ejecuta una función, endpoint o flujo de forma repetible y comprueba automáticamente si el resultado coincide con lo esperado.
* **Diff:** La vista de diferencias entre dos versiones de un archivo o código, mostrando exactamente qué líneas se añadieron, borraron o modificaron.
* **Rollback:** Revertir un cambio o despliegue a un estado anterior conocido como válido cuando algo falla.
