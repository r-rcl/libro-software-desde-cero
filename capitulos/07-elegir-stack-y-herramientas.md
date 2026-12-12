# Capítulo 7: Selección de Stack, Acoplamiento, Reversibilidad y Operación Real

A lo largo de este libro recorrimos las piezas fundamentales de un sistema de software: modelado de dominio, interfaz y ciclo de estado, persistencia y transacciones, comunicación en red, seguridad, evolución controlada y colaboración con agentes de IA.

En el Capítulo 6 vimos cómo dirigir y auditar la implementación. Ahora cerramos el ciclo con una decisión estratégica que atraviesa todo proyecto: **cómo elegir herramientas, cómo evitar quedar atrapado en decisiones rígidas y cómo operar un sistema cuando deja de ser solo un experimento local**.

---

## 1. Elegir un stack: criterios de ingeniería frente a modas

En software, **stack** es el conjunto de lenguajes, frameworks, bases de datos, servicios y herramientas de despliegue que sostienen tu sistema. La industria cambia rápido y abundan las opiniones absolutas, pero una selección madura se guía por **restricciones concretas**:

1. **Etapa y riesgo del problema:** Un prototipo para validar un flujo no exige la misma inversión operativa que un sistema que maneja datos sensibles o transacciones financieras continuas.
2. **Conocimiento y capacidad de depuración del equipo:** Una herramienta "elegante" en teoría que nadie entiende cuando falla a las dos de la mañana es un pasivo, no una ventaja.
3. **Ecosistema, madurez y soporte:** Documentación clara, compatibilidad estable, herramientas de diagnóstico y comunidad activa reducen la fricción ante problemas reales.
4. **Costo total de propiedad (TCO):** Incluye no solo la factura mensual de alojamiento o suscripciones, sino el tiempo de configuración, mantenimiento, migraciones y depuración.

> **Regla de selección:** El mejor stack no es el que aparece en más titulares; es el **más simple y conocido que resuelve el problema real con márgenes seguros de corrección y mantenimiento**.

---

## 2. Acoplamiento y reversibilidad: el costo de cambiar de opinión

Toda decisión técnica tiene distinto grado de **reversibilidad** (qué tan difícil y costoso es deshacerla más adelante):

* **Decisiones fácilmente reversibles (bajo costo):** Elegir una librería de formato de fechas, un estilo visual o una estructura de carpetas interna. Puedes cambiarlas con relativa rapidez si el proyecto lo pide.
* **Decisiones costosas o de alta inercia:** El esquema central de la base de datos con millones de filas, el formato de identificadores públicos, la estrategia de autenticación o un acoplamiento profundo a un proveedor específico.

### Acoplamiento (Coupling) y cohesión
* **Alta cohesión:** Cada módulo o componente tiene una responsabilidad clara y bien definida.
* **Bajo acoplamiento:** Cambiar el funcionamiento interno de una pieza no obliga a reescribir media aplicación.

Cuando tu lógica de dominio está mezclada directamente con llamadas HTTP, consultas SQL dispersas o detalles específicos de un proveedor en cada archivo, **el acoplamiento es alto y la reversibilidad cae**. Aislar las fronteras (como vimos en las capas del Capítulo 0 y los contratos del Capítulo 3) protege tu capacidad de adaptarte cuando cambien los requisitos o los precios.

---

## 3. Leer documentación y benchmarks con escepticismo técnico

Al evaluar una herramienta, base de datos, framework o servicio en la nube, la información promocional suele mostrar el mejor escenario posible. Una lectura crítica revisa:

* **Supuestos del benchmark:** ¿Con qué tamaño de datos, concurrencia, hardware, región de red y tipo de consulta se midió? Un número impresionante en condiciones ideales puede comportarse distinto con tus consultas, índices y latencia real.
* **Límites, cuotas y casos borde:** ¿Qué ocurre cuando alcanzas el límite gratuito, el tamaño máximo de payload, un pico de concurrencia o un error parcial? ¿Dónde están las letras pequeñas?
* **Modelo de fallos y recuperación:** ¿Cómo se respaldan los datos? ¿Cómo se inspeccionan logs y métricas? ¿Qué pasa si el servicio se degrada?

---

## 4. De prototipo a sistema mantenible: checklist de madurez

Un **prototipo** sirve para probar que una idea funciona y resuelve un problema. Un **sistema mantenible** está preparado para seguir funcionando y cambiándose cuando ya hay uso real:

1. **Dominio e invariantes explícitos:** Las reglas críticas están claras y protegidas (en lógica de servidor y restricciones de base de datos), no escondidas en suposiciones de pantalla.
2. **Contratos y validaciones en frontera:** Entradas verificadas, errores coherentes y sin fugas de información interna ni secretos en el repositorio.
3. **Persistencia segura y respaldos:** Esquema claro, transacciones donde corresponde, índices justificados y mecanismos de respaldo/recuperación probados.
4. **Historial limpio y verificable:** Commits comprensibles, cambios acotados y pruebas o comprobaciones reproducibles antes de integrar.
5. **Observabilidad mínima:** Capacidad de saber qué falló, cuándo, por qué y en qué petición (`request_id`, logs útiles, estados de error claros).

---

## 5. Cierre: pensar como ingeniero, no como espectador

Construir software hoy es más accesible que nunca, pero la diferencia real no está en teclear más rápido ni en generar más código: está en **entender qué hace cada pieza, anticipar dónde puede romperse, verificar con evidencia y mantener el sistema comprensible a lo largo del tiempo**.

Cada vez que diseñas una entidad, revisas una transición de estado, proteges una consulta, auditas un `diff` o decides no añadir una complejidad innecesaria, estás practicando ingeniería de software real.

---

## Laboratorio de diseño (Ejercicios del Capítulo 7)

Cierra el libro aplicando una evaluación integral a un proyecto real tuyo:

1. **Matriz de stack y reversibilidad:** Lista 4 componentes de tu stack (por ejemplo: frontend, backend/API, base de datos, despliegue/autenticación) indicando qué problema resuelve cada uno y qué tan reversible sería cambiarlo más adelante.
2. **Detección de acoplamiento:** Identifica un punto de tu sistema donde dos responsabilidades estén demasiado mezcladas y explica cómo separarías sus fronteras.
3. **Lectura crítica de una herramienta:** Elige una herramienta o servicio que estés considerando o usando y anota 1 límite/riesgo operativo y 1 pregunta que comprobarías antes de depender de ella en producción.
4. **Plan de madurez:** Elige los 3 puntos del checklist de madurez que más te conviene reforzar hoy en tu proyecto y define una acción concreta para cada uno.
