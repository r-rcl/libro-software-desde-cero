# Software Desde Cero

**Arquitectura, sistemas distribuidos, persistencia, seguridad e ingeniería asistida por IA con rigor técnico.**

Este libro está diseñado como un manual de ingeniería de software orientado a construir sistemas reales, predecibles y mantenibles. En lugar de quedarse en tutoriales superficiales o recetas copiadas sin contexto, cada capítulo desmenuza los modelos mentales, las garantías técnicas, los casos borde y las decisiones de diseño que sostienen una aplicación desde el dominio hasta su operación.

---

## A quién va dirigido

* **Constructores y desarrolladores** que quieren entender qué ocurre realmente debajo de la interfaz, la red y la base de datos.
* **Personas que desarrollan apoyándose en agentes de IA** y necesitan criterio arquitectónico para especificar cambios con precisión, evitar complejidad accidental y auditar código generado antes de llevarlo a producción.

---

## Estructura del libro

### [Capítulo 0: Anatomía de un Sistema de Software, Modelado de Dominio e Invariantes](capitulos/00-que-es-un-software.md)
* El software como máquina de transformación de estado.
* Entidades, objetos de valor, eventos de dominio e invariantes irrompibles.
* Fuente única de verdad (*Single Source of Truth*), máquinas de estados finitos (FSM) y separación en capas.

### [Capítulo 1: Interfaces Reactivas, Ciclo de Vida del Estado y Condiciones de Carrera](capitulos/01-pantallas-y-acciones.md)
* El bucle unidireccional *Evento -> Transición -> Renderizado*.
* Estado base, estado derivado y estado de servidor (caché remota).
* Eliminación de estados imposibles mediante máquinas de estado en la UI, condiciones de carrera (*race conditions*), sincronización optimista vs. pesimista e idempotencia visual.

### [Capítulo 2: Persistencia, Integridad Relacional, Transacciones ACID e Índices](capitulos/02-datos-y-memoria.md)
* Formatos de transporte (JSON) frente a normalización relacional (`PK`, `FK`, `UNIQUE`, `CHECK`).
* Transacciones ACID, bloqueo pesimista, concurrencia optimista y prevención de actualizaciones perdidas (*Lost Updates*).
* Índices B-Tree, costo en escritura, índices compuestos, el problema de consultas N+1 y estrategias de invalidación de caché.

### [Capítulo 3: Comunicación en Red, Contratos de API, Idempotencia y Resiliencia](capitulos/03-comunicacion-y-apis.md)
* Fronteras de red, contratos explícitos y validación de entrada sin confianza.
* Semántica HTTP y códigos de estado con criterio.
* Presupuestos de latencia y *timeouts*, reintentos con *exponential backoff + jitter*, claves de idempotencia, *Circuit Breaker* y degradación elegante.

### [Capítulo 4: Seguridad Aplicada, Control de Acceso, Secretos y Defensa en Profundidad](capitulos/04-reglas-y-permisos.md)
* Diferencia estricta entre autenticación y autorización.
* Prevención de IDOR (*Insecure Direct Object Reference*) y manipulación de parámetros del cliente.
* Consultas parametrizadas, gestión de secretos, manejo seguro de errores sin fuga de información y defensa en profundidad.

### [Capítulo 5: Pruebas, Depuración Sistemática, Control de Versiones y Evolución Segura](capitulos/05-errores-y-pruebas.md)
* Depuración basada en evidencia: reproducción mínima, hipótesis y aislamiento de causa raíz.
* Estrategia de pruebas (unitarias, integración/contrato, E2E) y cobertura de casos borde.
* Commits atómicos en Git, migraciones versionadas, patrón *Expand and Contract* y gestión consciente de deuda técnica.

### [Capítulo 6: Ingeniería de Contexto, Agentes de IA y Auditoría Rigurosa](capitulos/06-agentes-ia-y-auditoria.md)
* Asistentes conversacionales frente a agentes con acceso a herramientas y repositorio.
* Ingeniería de contexto: estado actual, contratos, restricciones explícitas y criterios de verificación.
* Auditoría sistemática del `diff` (alcance, alucinaciones, invariantes, seguridad) y corte de bucles de error.

### [Capítulo 7: Selección de Stack, Acoplamiento, Reversibilidad y Operación Real](capitulos/07-elegir-stack-y-herramientas.md)
* Evaluación de herramientas por restricciones reales y costo total de propiedad.
* Acoplamiento, cohesión y reversibilidad de decisiones arquitectónicas.
* Lectura crítica de documentación y benchmarks, y checklist de madurez para pasar de prototipo a sistema mantenible.

---

- [Anexo: Glosario Esencial desde Cero](capitulos/anexo-glosario.md)

---

## Cómo usar este repositorio

1. **Lee en orden secuencial:** Cada capítulo apoya sus conceptos en los invariantes y fronteras definidos en los anteriores.
2. **Completa cada Laboratorio de Diseño:** Al final de cada capítulo encontrarás 4 ejercicios aplicados para aterrizar los conceptos sobre un sistema real propio antes de escribir o generar código.
3. **Usa los capítulos como referencia de auditoría:** Antes de aprobar un pull request o una edición de un agente de IA, contrasta los cambios contra las reglas de frontera, atomicidad, idempotencia y autorización descritas en el libro.

---

## Estructura de archivos

    libro-software-desde-cero/
    ├── README.md
    └── capitulos/
        ├── 00-que-es-un-software.md
        ├── 01-pantallas-y-acciones.md
        ├── 02-datos-y-memoria.md
        ├── 03-comunicacion-y-apis.md
        ├── 04-reglas-y-permisos.md
        ├── 05-errores-y-pruebas.md
        ├── 06-agentes-ia-y-auditoria.md
        └── 07-elegir-stack-y-herramientas.md

---

## Licencia y autoría

Autor: **Rubenal Rodrigo Canaviri Laura** ([r-rcl](https://github.com/r-rcl)).
