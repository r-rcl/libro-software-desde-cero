# Capítulo 5: Pruebas, Depuración Sistemática, Control de Versiones y Evolución Segura

En los capítulos anteriores construimos las piezas fundamentales de un sistema: dominio, interfaz, persistencia, comunicación en red y seguridad. Ahora llega el momento de enfrentar una verdad inevitable de la ingeniería de software: **todo sistema cambia, y cada cambio introduce riesgo de regresión** (romper algo que antes funcionaba).

La diferencia entre avanzar con confianza o vivir apagando incendios reside en cómo **pruebas**, cómo **depuras** y cómo **versionas** cada modificación.

---

## 1. Depuración sistemática: del síntoma a la causa raíz

Cuando algo falla, el instinto de pedir *"arréglalo"* o cambiar líneas al azar suele empeorar el problema: oculta el síntoma original o crea bugs nuevos encima de otro bug.

Una depuración rigurosa sigue el **método científico** en ciclos cortos:

1. **Reproducir de forma mínima y consistente:** Identifica la secuencia exacta de entradas, estado previo y pasos que provocan el fallo. Si no puedes reproducirlo o entender bajo qué condición ocurre, difícilmente sabrás si realmente lo corregiste.
2. **Observar evidencia antes de suponer:** Revisa mensajes de error exactos, códigos de estado HTTP, payloads enviados/recibidos, logs del servidor y estado de los datos en la base de datos.
3. **Formular una hipótesis específica:** *"Creo que el campo `total` llega como cadena vacía y falla al convertirse a número cuando el usuario deja el descuento en blanco."*
4. **Probar y aislar:** Verifica esa hipótesis puntual (con una prueba, log o inspección) y aplica la corrección mínima necesaria en el lugar correcto.
5. **Confirmar regresión:** Vuelve a ejecutar el caso que fallaba y comprueba los flujos vecinos que dependen de esa misma pieza.

> **Regla de depuración:** No cambies dos cosas a la vez si puedes probarlas por separado; de lo contrario, no sabrás cuál de los dos cambios resolvió o empeoró el problema.

---

## 2. Estrategia de pruebas: qué verificar y por qué

Probar no es solo *"hacer clic en el camino feliz y ver que no explota"*. Un plan de pruebas útil cubre distintos niveles según el costo y la velocidad de retroalimentación:

* **Pruebas unitarias:** Verifican funciones, cálculos, máquinas de estado o reglas de dominio aisladas de la red o de la base de datos real (por ejemplo, validar que una transición de estado prohibida sea rechazada o que un cálculo de totales respete bordes como `0`, negativos o decimales).
* **Pruebas de integración / contrato:** Verifican que distintas piezas trabajen juntas correctamente (por ejemplo, que un endpoint valide la entrada, aplique autorización, lea/escriba en la base de datos y devuelva el código HTTP y esquema esperado).
* **Pruebas end-to-end (E2E) / flujos críticos:** Simulan el recorrido real de un usuario a través de la interfaz y el sistema completo en los flujos de mayor valor o riesgo (iniciar sesión, crear un registro, recargar y verificar persistencia).

### Casos límite y casos borde (Edge Cases)
Gran parte de los fallos reales no ocurre con datos limpios y típicos, sino en los bordes:
* Campos vacíos, espacios en blanco, cadenas muy largas o caracteres especiales/UTF-8.
* Valores cero, negativos, límites máximos o duplicados.
* Pérdida de conexión, respuesta lenta, sesión expirada o doble envío rápido.

---

## 3. Control de versiones con Git: memoria de cambios y red de seguridad

**Git** no es solo un lugar para *"subir el código a GitHub"*; es un sistema de historial que registra instantáneas del proyecto y te permite **inspeccionar diferencias, experimentar sin miedo y revertir errores**.

### Principios para un historial limpio y útil
* **Commits atómicos y con propósito:** Agrupa en un commit los cambios que pertenecen a una misma unidad lógica (por ejemplo, corregir una validación o añadir una migración), en lugar de mezclar diez cosas no relacionadas en un commit gigante.
* **Mensajes descriptivos:** Explica *qué* y *por qué* se cambió (por ejemplo, `fix(api): reject negative quantity before updating stock`), no mensajes vagos como `arreglos` o `update`.
* **Ramas de trabajo (`branches`):** Aísla cambios experimentales o nuevas funcionalidades en una rama antes de integrarlas a la rama principal (`main`), manteniendo siempre una base estable de referencia.
* **Revisar el `diff` antes de confirmar:** Inspeccionar qué líneas cambiaron (`git diff` / `git status`) evita subir archivos temporales, secretos, cambios accidentales o código muerto dejado por un asistente.

---

## 4. Evolucionar el sistema sin romper lo existente

A medida que tu software crece, necesitarás cambiar nombres de campos, ajustar reglas de negocio o modificar tablas en la base de datos. Hacerlo bruscamente sobre datos vivos o clientes activos genera caídas o pérdida de datos.

### Migraciones y compatibilidad hacia atrás
* **Cambios de esquema versionados:** Los cambios en tablas, columnas o índices deben aplicarse mediante **migraciones** reproducibles y controladas en versión, nunca editando la estructura a mano a ciegas sin registro.
* **Transiciones graduales (Expand and Contract):** Cuando cambias un campo o contrato que ya está en uso, suele ser más seguro:
  1. **Expandir:** Añadir el nuevo campo o endpoint soportando temporalmente tanto el formato anterior como el nuevo.
  2. **Migrar:** Actualizar consumidores y backfill de datos existentes.
  3. **Contraer:** Retirar el campo o ruta antigua una vez que ya nada depende de ella.

---

## 5. Deuda técnica consciente vs. desorden accidental

No todo atajo es un pecado mortal si se toma con lucidez. En ingeniería se habla de **deuda técnica** cuando eliges una solución más simple o rápida hoy a sabiendas de que requerirá refactorización más adelante.

* **Deuda consciente y acotada:** *"Hoy guardamos reportes en lote de forma síncrona porque hay pocos registros; anotamos refactorizarlo a cola/trabajo asíncrono cuando superemos X volumen."*
* **Desorden no gestionado:** Acumular parches encima de parches, duplicar lógica sin criterio y dejar código muerto sin documentar hasta que nadie sabe qué rompe qué.

---

## Laboratorio de diseño (Ejercicios del Capítulo 5)

Aplica estos criterios a una funcionalidad o cambio reciente de un proyecto tuyo:

1. **Plan de pruebas de una función crítica:** Elige un flujo clave (crear, actualizar, cobrar o cambiar estado) y escribe 1 caso normal, 2 casos límite/error y qué nivel de prueba (unitaria, integración o E2E) los cubriría mejor.
2. **Bitácora de depuración:** Describe un bug real o plausible de tu sistema: qué síntoma se observa, qué hipótesis formularías y qué evidencias revisarías para confirmarla o descartarla.
3. **Estrategia de commits y ramas:** Define cómo organizarías las ramas y los commits para implementar una mejora nueva sin contaminar la rama principal si algo sale mal.
4. **Cambio compatible:** Explica cómo renombrarías o cambiarías el formato de un campo importante de datos sin romper registros antiguos ni clientes que aún envían el formato previo.
