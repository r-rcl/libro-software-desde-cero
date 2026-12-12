# Capítulo 6: Ingeniería de Contexto, Agentes de IA y Auditoría Rigurosa

En los capítulos anteriores construimos las bases técnicas de un sistema confiable: modelado de dominio, interfaz y estado, persistencia y transacciones, comunicación en red, seguridad y evolución controlada. Hoy, gran parte de la velocidad al prototipar o modificar software proviene de trabajar junto a **asistentes o agentes de IA**.

Sin embargo, usar un agente de IA sin método es como poner a trabajar a un colaborador rapidísimo pero sin plano, sin reglas de seguridad ni criterios de aceptación: **puede escribir cientos de líneas en segundos, pero también inventar APIs inexistentes, alterar contratos que ya funcionaban o introducir vulnerabilidades sutiles**.

---

## 1. Asistente conversacional vs. Agente de software

Conviene distinguir dos modos de colaboración:
* **Consulta / diseño puntual:** Preguntas conceptuales, análisis de trade-offs, revisión de una idea o explicación de un error concreto, donde tú conservas el control total de cada edición.
* **Agente con acceso a herramientas / repositorio:** Un sistema capaz de leer archivos, buscar en el proyecto, proponer o aplicar ediciones en múltiples ficheros y ejecutar comandos o pruebas.

Cuanto mayor es la autonomía del agente (especialmente cuando edita varios archivos o corre comandos), **más importante es que tú definas las fronteras del problema y audites el resultado**.

---

## 2. Ingeniería de contexto: darle al agente la información justa y relevante

Un agente no "adivina" las reglas implícitas de tu proyecto ni el estado real de tu entorno si no están visibles o especificadas. La **ingeniería de contexto** consiste en entregar información precisa, acotada y verificable para la tarea en curso:

1. **Estado actual y punto de partida:** Qué existe hoy, qué funciona, qué está roto y cuál es el error o comportamiento exacto observado.
2. **Contrato y datos involucrados:** Qué entradas recibe el flujo, qué estructura tienen los datos/tablas/endpoints y qué salida se espera.
3. **Restricciones y no-objetivos explícitos:** Qué partes del sistema **no** deben tocarse, qué dependencias o patrones evitar y qué queda fuera de esta tarea.
4. **Criterio de verificación:** Qué comando, prueba o comprobación manual demostrará que la tarea quedó resuelta.

> **Principio de contexto:** Más texto de relleno o historias largas sin relación no mejoran la precisión; **contexto exacto, estructura clara y límites explícitos** reducen drásticamente los rodeos y los cambios destructivos.

---

## 3. Cómo pedir cambios sin perder el control

Los pedidos vagos (*"hazlo mejor"*, *"arregla todo el módulo"*, *"añade esta función y optimiza lo demás"*) disparan cambios amplios difíciles de revisar. En su lugar, estructura cada encargo como una **especificación breve de cambio**:

* **Objetivo único:** Una tarea clara por ciclo (por ejemplo, validar el estado antes de guardar y devolver `409` si ya está cerrado).
* **Alcance de archivos/módulos:** Indica qué zonas deben cambiar y qué módulos o flujos existentes deben permanecer intactos.
* **Comportamiento ante fallo:** Define qué debe pasar si falta un dato, no hay permiso o falla una dependencia.

Si una funcionalidad es grande, divídela en **pasos pequeños verificables** (por ejemplo: primero modelo y validación -> luego endpoint/persistencia -> luego interfaz y pruebas), haciendo commits limpios entre pasos.

---

## 4. Anatomía de una auditoría: qué revisar antes de aceptar un cambio

Aceptar código generado por IA sin revisarlo es delegar la responsabilidad de producción a una probabilidad estadística. Una **auditoría práctica** revisa cinco dimensiones:

### A. Alcance y `diff`
* ¿El cambio se limita a lo pedido o reescribió funciones, estilos o archivos que nadie pidió tocar?
* ¿Dejó código muerto, imports sin uso, `TODO` a medias o cambios accidentales en configuraciones?

### B. Alucinaciones y contratos reales
* ¿Inventó nombres de columnas, campos de respuesta, rutas, opciones o funciones que no existen en tu esquema o librería actual?
* ¿Respeta los tipos, valores nulos, códigos HTTP y formatos acordados entre capas?

### C. Invariantes, concurrencia y casos borde
* ¿Mantiene intactas las reglas de negocio y restricciones de la base de datos?
* ¿Qué pasa si llega vacío, duplicado, fuera de orden o con sesión/permisos insuficientes?

### D. Seguridad y secretos
* ¿Verifica autenticación y autorización en el servidor sobre el recurso concreto?
* ¿Usa consultas parametrizadas y validación en frontera? ¿Hay claves, tokens o datos sensibles expuestos en código o logs?

### E. Legibilidad y mantenibilidad
* ¿La solución es comprensible y directa, o introdujo capas y abstracciones innecesarias que nadie podrá depurar en dos semanas?

---

## 5. Cuando el agente se atasca o entra en bucle

A veces un agente intenta arreglar un error cambiando repetidamente de enfoque sin resolver la causa raíz. Señales de alerta:
* Lleva varios intentos editando el mismo archivo y el error cambia de forma pero no desaparece.
* Empieza a suprimir validaciones, silenciar errores o añadir parches temporales (*workarounds*) para "hacer que pase".

En ese momento conviene **detener el bucle**, revisar la evidencia real (mensaje completo del error, estado actual del archivo con `git diff`), volver a un estado limpio si hubo demasiados parches confusos y replantear el diagnóstico desde la causa raíz.

---

## Laboratorio de diseño (Ejercicios del Capítulo 6)

Aplica estos criterios a una tarea real o pendiente de un proyecto tuyo:

1. **Especificación acotada de tarea:** Redacta un encargo claro para un agente de IA sobre una mejora o corrección concreta, incluyendo objetivo, archivos/flujos involucrados, qué **no** debe modificar y cómo verificarás el resultado.
2. **Checklist de auditoría:** Escribe 5 preguntas concretas de revisión que comprobarías en el `diff` antes de aceptar un cambio en ese módulo.
3. **Detección de trampa común:** Describe un error sutil que un agente de IA podría introducir en tu sistema (por ejemplo, asumir un campo siempre presente, olvidar autorización por propietario o tocar lógica ajena) y cómo lo detectarías durante la revisión.
4. **Corte de bucle:** Explica qué harías si, tras dos intentos, un cambio sigue fallando y el agente empieza a acumular parches en lugar de aislar la causa raíz.
