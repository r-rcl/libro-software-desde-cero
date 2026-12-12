# Capítulo 7: Cómo elegir tu stack y leer herramientas sin perderte

Cuando empiezas a buscar opciones para construir un proyecto, es fácil abrumarse con decenas de lenguajes, frameworks, bases de datos y plataformas que prometen ser "lo mejor". La palabra **stack** simplemente significa **el conjunto de herramientas que eliges usar juntas** para levantar y mantener tu software.

## 1. Elegir por necesidad, no por moda

Un buen stack no es el más complejo ni el más popular en redes; es el que encaja con tu problema real, con lo que sabes mantener y con el ritmo al que necesitas avanzar:
- **Si estás validando una idea o prototipo:** Prioriza simplicidad, rapidez para probar pantallas y datos, y facilidad para cambiar de rumbo si descubres algo nuevo.
- **Si ya tiene uso real o datos delicados:** Prioriza estabilidad, respaldo de datos, permisos claros en el servidor y facilidad para revisar errores.

Cambiar una pieza más adelante es normal; lo que frena al inicio es sobreconstruir antes de tener claro qué necesita la persona que usará el sistema.

## 2. Leer documentación y herramientas sin perderte

Cada vez que veas una herramienta nueva en tutoriales o sugerida por una IA, hazte cuatro preguntas prácticas antes de adoptarla:
1. **¿Qué problema resuelve exactamente?** (Pantalla, base de datos, autenticación, pagos, despliegue, etc.).
2. **¿Dónde corre?** (En el navegador/dispositivo del usuario, en un servidor o en tu propia máquina).
3. **¿Cómo se guarda o mueve la información?** (Archivos, tablas, API, variables de entorno).
4. **¿Qué pasa si falla o quiero cambiarla después?** (Dependencias, costos o bloqueos difíciles de sacar).

## 3. De este libro a tu propio proyecto

Ya recorriste las piezas clave de un sistema:
- **Pantalla y eventos:** Qué ve la persona y qué cambia cuando actúa.
- **Datos:** Cómo se estructuran y guardan sin perderse.
- **Comunicación:** Cómo viajan pedidos y respuestas.
- **Reglas y permisos:** Qué se valida y quién puede hacer qué.
- **Pruebas y cambios:** Cómo revisar fallos y avanzar sin romper lo ya hecho.
- **Agentes de IA:** Cómo pedir con límites claros y auditar lo entregado.

## Regla de oro: empieza simple, entiende cada capa y suma herramientas solo cuando el problema lo pida

No necesitas dominar todo el mapa de golpe; basta con entender qué hace cada pieza que pongas en tu proyecto.

## Ejercicio práctico
Elige una idea concreta que quieras construir o mejorar y anota:
1. **Qué piezas mínimas** necesitas hoy (pantalla, guardado de datos, conexión externa, reglas básicas).
2. **Una herramienta** que ya conozcas o quieras probar y **por qué** encaja con tu etapa actual.
