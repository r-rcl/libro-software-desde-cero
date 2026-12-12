# Capítulo 5: Errores, pruebas y cómo pedir cambios sin romper lo que ya funciona

En todo proyecto de software —especialmente cuando construyes rápido o apoyándote en una IA— tarde o temprano algo falla: un botón no responde, un dato no se guarda o un cambio nuevo rompe algo que antes funcionaba bien.

Fallar no significa que el proyecto esté mal hecho; significa que estás probando el sistema contra la realidad.

## 1. Leer el error antes de adivinar

Cuando algo sale mal, la tentación más común es pedir "arréglalo" sin mirar qué pasó. Casi siempre conviene revisar primero tres pistas básicas:
1. **Qué hiciste justo antes:** ¿Qué pantalla abriste, qué datos ingresaste o qué archivo tocó el último cambio?
2. **Qué mensaje apareció:** Un texto de error en pantalla, en la consola del navegador o en la terminal suele decir exactamente dónde se detuvo el flujo.
3. **Dónde ocurrió el fallo:** ¿Fue en la pantalla (datos vacíos o mal formato), en la comunicación/servidor (sin conexión, permiso denegado, error interno) o en los datos guardados?

## 2. Probar lo básico y los casos raros

Probar no es solo "hacer clic y ver que cargue". Un chequeo mínimo incluye:
- **El camino feliz:** Completar un registro normal y comprobar que queda guardado y visible después de recargar.
- **Los casos límite o raros:** Dejar un campo obligatorio vacío, escribir texto donde va un número, repetir una acción dos veces o probar sin conexión.

Si compruebas estas situaciones antes de dar una función por cerrada, evitas sorpresas desagradables cuando otra persona use la aplicación.

## 3. Pedir cambios sin romper lo que ya funciona

Cuando pidas ayuda a una IA para agregar o modificar algo, un cambio vago o enorme suele tocar archivos de más y alterar cosas que ya estaban bien. Ayuda mucho ser concreto:
- **Delimita el alcance:** Di exactamente qué pantalla, flujo o archivo quieres cambiar y qué **no** debe alterarse.
- **Avanza por pasos pequeños:** Primero que funcione el guardado básico; luego mejoras visuales, filtros o detalles extra.
- **Guarda puntos de control:** Hacer commits claros y pequeños te permite ver qué cambió en cada paso y volver atrás si algo se tuerce.

## Regla de oro: un cambio acotado y comprobado vale más que diez cambios a ciegas

Antes de pedir el siguiente ajuste:
1. Confirma **qué sí funciona** hoy.
2. Describe **el cambio exacto** que quieres.
3. Indica **cómo comprobarás** que quedó bien.

## Ejercicio práctico
Piensa en una función de tu idea (por ejemplo, *crear un registro* o *filtrar una lista*):
1. Escribe **2 casos de prueba** (uno normal y uno de error o caso raro).
2. Redacta una **petición de cambio clara** para una IA indicando qué modificar, qué respetar y cómo verificar el resultado.
