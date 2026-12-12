# Capítulo 6: Qué es un agente de IA, cómo pedirle bien y cómo auditarlo

En los capítulos anteriores viste cómo funciona una aplicación por dentro: pantallas, datos, comunicación, reglas y pruebas. Hoy es muy común construir o modificar software apoyándose en asistentes o **agentes de IA**, pero para no perder el control hace falta entender qué hacen bien y dónde pueden equivocarse.

## 1. Qué es un agente de IA en un proyecto de software

Un asistente básico responde preguntas sueltas; un **agente de IA** puede leer archivos del proyecto, proponer o escribir código, ejecutar comandos o revisar errores en cadena para cumplir un objetivo.

Eso acelera mucho el trabajo, pero **no reemplaza tu criterio**: el agente propone soluciones rápidas, mientras que tú decides qué problema se está resolviendo, qué reglas importan y si el resultado cumple lo que necesitas.

## 2. Cómo pedir cambios sin perder el control

Cuando pides algo ambiguo como *"mejora esto"* o *"haz que funcione todo"*, el agente suele cambiar más cosas de las necesarias. Ayuda mucho darle un encargo acotado:
- **Objetivo concreto:** Qué pantalla, flujo o archivo debe cambiar y qué resultado esperas.
- **Límites claros:** Qué partes NO debe tocar ni reescribir sin avisar.
- **Criterio de revisión:** Qué vas a comprobar tú (en pantalla, datos o terminal) para darlo por bueno.

## 3. Cómo auditar lo que la IA entrega

Revisar lo generado no requiere desconfiar de todo, sino hacer una auditoría básica antes de guardar o publicar:
- **Revisa el alcance:** ¿Tocó archivos o funciones que nada tenían que ver con lo pedido?
- **Revisa datos y permisos:** ¿Guarda lo que corresponde, valida entradas y protege las reglas sensibles en el servidor?
- **Revisa casos reales:** ¿Funciona con datos vacíos, errores o repeticiones, o solo cuando todo sale perfecto?

## Regla de oro: pide acotado, audita lo importante y avanza por pasos

Un cambio pequeño que entiendes y puedes probar vale mucho más que un bloque gigante que nadie sabe qué tocó.

## Ejercicio práctico
Elige una mejora pequeña para tu idea de software:
1. Escribe en 3 líneas **qué pedirías** a un agente de IA (incluyendo qué no debe cambiar).
2. Anota **2 cosas concretas** que revisarías antes de aceptar el cambio.
