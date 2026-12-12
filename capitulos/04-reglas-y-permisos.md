# Capítulo 4: Seguridad Aplicada, Control de Acceso, Secretos y Defensa en Profundidad

En el Capítulo 3 vimos cómo viajan las peticiones por una red imperfecta y cómo exigir contratos, timeouts e idempotencia. Ahora abordamos una dimensión que no se añade "al final cuando ya está listo", sino que atraviesa cada capa del sistema: **la seguridad**.

En ingeniería de software, seguridad no significa paranoia ni añadir cerrojos al azar. Significa **reducir la superficie de ataque, verificar la identidad y los permisos en cada frontera crítica, proteger los datos y secretos, y asumir que toda entrada externa puede ser maliciosa o estar corrupta**.

---

## 1. Autenticación vs. Autorización: dos preguntas distintas

Es muy común mezclar ambos conceptos, pero responden a preguntas completamente diferentes:

* **Autenticación (*Authentication*):** Responde a *"¿Quién eres tú?"*. Verifica una identidad mediante credenciales, tokens, sesiones o proveedores externos (por ejemplo, contraseña verificada con hash seguro, token de sesión o identidad federada).
* **Autorización (*Authorization*):** Responde a *"¿Qué tienes permitido hacer sobre este recurso específico en este estado?"*. Una vez que sabes quién llama, compruebas si su rol, propiedad del recurso o política le permite leer, crear, editar, aprobar o borrar ese registro.

Un usuario puede estar **perfectamente autenticado** (inició sesión con éxito) y aun así **no estar autorizado** (por ejemplo, un usuario estándar intentando acceder a un panel administrativo o leer el expediente de otra persona).

---

## 2. El peligro de confiar en el cliente o en identificadores manipulables

Todo lo que ocurre en el navegador, en una aplicación móvil o en una petición HTTP enviada por un usuario puede ser inspeccionado, modificado o forjado. Esconder un botón en la interfaz o deshabilitar un campo en el formulario **solo mejora la experiencia visual**, nunca impide una petición directa al servidor o a la base de datos.

### Control de Acceso Roto y IDOR (*Insecure Direct Object Reference*)
Imagina un endpoint como `GET /api/ordenes/4082` o `DELETE /api/notas/19`.
* Si el servidor busca la nota `19` en la base de datos y la devuelve o borra **sin verificar si `nota.propietario_id == usuario_autenticado.id`**, cualquier usuario autenticado podría cambiar `19` por `20`, `21` o `22` y leer o borrar datos ajenos.
* Peor aún es recibir `usuario_id` dentro del cuerpo de la petición (`{ "usuario_id": "admin_1", "monto": 0 }`) y confiar en ese valor en lugar de tomar la identidad verificada desde la sesión o token firmado del lado del servidor.

> **Regla de autorización:** Toda lectura, escritura o borrado de un recurso debe verificar la autorización en el servidor (y, cuando aplique, en políticas a nivel de base de datos) usando la identidad verificada del llamador, **nunca** un `user_id` enviado libremente en el cuerpo o query string.

---

## 3. Validación estricta, inyección y saneamiento en cada frontera

Muchas vulnerabilidades nacen cuando el texto enviado por un usuario se concatena directamente dentro de una consulta de base de datos, un comando del sistema, una plantilla HTML o un prompt/instrucción.

* **Consultas parametrizadas:** Al consultar una base de datos, separa siempre la estructura de la consulta de los valores de entrada mediante parámetros enlazados (`WHERE email = $1`), nunca concatenando strings (`"WHERE email = '" + input + "'"`). Eso neutraliza la inyección SQL de raíz.
* **Listas permitidas (*Allowlists*) frente a listas negras:** Si un parámetro debe ser un estado o un campo de ordenamiento (`"asc"` o `"desc"`, `"abierto"` o `"cerrado"`), compáralo contra un conjunto explícito de valores permitidos.
* **Salida contextualizada:** Al renderizar texto ingresado por usuarios en una página web, escapa o trata el contenido como texto literal para evitar ejecución de scripts no autorizados (*Cross-Site Scripting*, XSS).

---

## 4. Secretos, credenciales y variables de entorno

Claves de API, contraseñas de base de datos, llaves de firma de sesiones o tokens de servicios externos **nunca** deben escribirse directamente en el código fuente ni subirse a un repositorio Git (ni siquiera en repositorios que hoy consideres privados, porque los secretos filtrados en el historial dejan rastros difíciles de limpiar).

### Buenas prácticas básicas de gestión de secretos
1. **Variables de entorno (`.env` local no versionado / gestor de secretos en despliegue):** Inyecta los secretos en tiempo de ejecución desde el entorno del servidor o plataforma, y asegúrate de que `.env` y archivos de credenciales estén excluidos en `.gitignore`.
2. **Principio de mínimo privilegio:** Si un servicio solo necesita leer y escribir en una base de datos específica, no le des credenciales de superadministrador del servidor completo.
3. **Rotación y revocación:** Si sospechas que una clave o token pudo quedar expuesto, revócalo y rota el secreto de inmediato; no te limites a borrar la línea de código.

---

## 5. Manejo de errores seguros y observabilidad sin fugas

Cuando ocurre un fallo interno (por ejemplo, una consulta falla, falta una variable de entorno o cae un servicio externo):
* **Hacia el cliente / usuario:** Devuelve un mensaje claro, amable y seguro, acompañado de un código HTTP coherente y, si es útil para soporte, un **identificador de correlación o traza (`request_id`)**. Nunca expongas trazas de pila (*stack traces*), consultas SQL internas, rutas del servidor ni detalles de infraestructura al usuario final.
* **Hacia los logs internos del servidor:** Registra el detalle técnico completo (causa, timestamp, `request_id`, contexto de operación) en los logs protegidos del servidor, cuidando de **no registrar contraseñas, tokens, claves privadas ni datos sensibles innecesarios**.

---

## 6. Defensa en profundidad (Defense in Depth)

La **defensa en profundidad** consiste en no depender de una sola barrera. Si una capa falla o tiene un bug, las capas siguientes siguen conteniendo el daño:

    [Cliente / Red] -> TLS/HTTPS + Rate Limiting
           |
           v
    [Frontera API]  -> Autenticacion + Validacion de esquema + Autorizacion
           |
           v
    [Dominio/App]   -> Invariantes + Reglas de negocio + Idempotencia
           |
           v
    [Persistencia]  -> Constraints (PK/FK/CHECK) + Consultas parametrizadas + Backups

---

## Laboratorio de diseño (Ejercicios del Capítulo 4)

Aplica defensa en profundidad a un flujo real de un proyecto tuyo:

1. **Autenticación vs. Autorización:** Elige una acción de tu sistema (por ejemplo, editar o eliminar un registro) y escribe exactamente qué comprueba la autenticación y qué comprueba la autorización antes de ejecutarla.
2. **Caza de IDOR / manipulación de parámetros:** Describe cómo un usuario malintencionado podría intentar manipular un identificador o parámetro de una petición en tu flujo y qué validación en el servidor lo detendrá.
3. **Mapa de secretos y fronteras:** Lista 2 secretos o credenciales que necesitaría tu sistema, dónde vivirían en desarrollo y producción, y qué verificarías antes de hacer `git commit`.
4. **Respuesta de error segura:** Redacta qué mensaje vería el usuario ante un fallo inesperado del servidor y qué información interna registrarías en los logs para depurarlo sin exponer datos sensibles.
