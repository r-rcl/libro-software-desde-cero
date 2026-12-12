# Capítulo 4: Reglas de negocio, permisos y por qué no confiar solo en lo que se ve

En los capítulos anteriores vimos pantallas, datos guardados y comunicación entre cliente y servidor. Ahora toca un tema que separa a un juguete que "parece funcionar" de un software confiable: **las reglas de negocio, los permisos y la seguridad básica**.

## 1. ¿Qué son las reglas de negocio?

Las **reglas de negocio** son las condiciones y límites que definen cómo opera realmente tu sistema en el mundo real. No son gustos visuales; son normas de funcionamiento.

Algunos ejemplos cotidianos:
- "No se puede cerrar un pedido si no tiene al menos un producto registrado."
- "Un estudiante solo ve sus propias tareas o cursos, no los de otras personas."
- "Si un campo de cantidad es cero o negativo, no se acepta."
- "Una vez marcado como pagado, el monto base ya no se edita directamente sin registro."

Cuando pides ayuda a una IA para crear funciones, es muy común describir cómo se ve el botón pero olvidar estas reglas. Escribirlas explícitamente ahorra montones de errores absurdos.

## 2. Permisos: quién puede ver o hacer qué

Tener usuario o sesión no significa tener permiso para todo. En casi cualquier sistema conviene distinguir al menos:
- **Autenticación:** Verificar *quién* eres (por ejemplo, iniciar sesión).
- **Autorización / permisos:** Verificar *qué tienes permitido hacer* (ver, crear, editar, borrar, aprobar).

Aunque al principio sea una sola persona usando la herramienta, pensar en roles o límites desde temprano evita exponer datos que no corresponden.

## 3. Por qué no basta con validar o esconder cosas en la pantalla

Esconder un botón en la interfaz o poner "obligatorio" en un campo del navegador ayuda a guiar a la persona, **pero no es una barrera de seguridad real**.

Quien usa una aplicación web o un cliente puede enviar peticiones directas al servidor o alterar lo que ocurre en su propio dispositivo. Por eso:
- La **pantalla** ayuda a no equivocarse y da buena experiencia.
- El **servidor** (junto con las reglas de acceso a los datos) es quien debe comprobar si el pedido es válido y si esa persona tiene permiso real para ejecutarlo.

## Regla de oro: valida en la pantalla para ayudar, valida en el servidor para proteger

Cuando diseñes una acción importante (crear, editar, borrar, aprobar, cobrar):
1. Anota **qué regla** debe cumplirse.
2. Anota **quién** tiene permiso para hacerlo.
3. Asegúrate de que el servidor no confíe a ciegas en lo que llega desde afuera.

## Ejercicio práctico
Elige una acción delicada de tu idea (por ejemplo, *borrar un registro*, *cambiar un estado* o *registrar un movimiento*):
1. Escribe **2 reglas de negocio** que deban cumplirse antes de aceptar esa acción.
2. Indica **quién** debería poder hacerla y **qué debería pasar** si alguien sin permiso o con datos inválidos intenta ejecutarla.
