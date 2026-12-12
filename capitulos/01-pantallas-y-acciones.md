# Capítulo 1: Pantallas, botones y lo que ocurre cuando alguien actúa

Cuando abres una página web o una aplicación en el teléfono, ves texto, cajas para escribir, listas y botones. En el mundo del software, a toda esa capa visual con la que interactúa la persona se le suele llamar **interfaz** o **frontend**.

Lo importante no es solo cómo se ve por fuera, sino entender una idea clave: **una pantalla no hace nada sola hasta que ocurre una acción**.

## ¿Qué es un "evento"?

En casi cualquier proyecto de software vas a escuchar mucho la palabra **evento**. Su significado cotidiano es muy sencillo: **un evento es el aviso de que algo acaba de ocurrir**.

Ejemplos de eventos en una pantalla:
- Hacer clic o tocar un botón (*"Guardar"*, *"Buscar"*, *"Marcar como cerrado"*).
- Escribir dentro de una caja de texto o buscar un nombre.
- Elegir una opción de una lista desplegable.
- Enviar un formulario completo.
- Abrir o cargar la pantalla por primera vez.

La aplicación está "atenta" a esos eventos. Cuando alguien toca *"Guardar"*, ese evento dispara una secuencia de pasos: tomar lo que se escribió en los campos, revisar si falta algo obligatorio y enviar la orden para guardarlo.

## ¿Qué es el "estado" de la pantalla?

Otra palabra fundamental es **estado** (*state*). El estado es simplemente **la fotografía de lo que está pasando en la pantalla en este preciso momento**.

Imagina una pantalla para registrar casos o clientes. En un instante dado, su estado puede ser:
- El campo *Nombre* tiene escrito `"Lucía Mamani"`.
- El campo *Estado* está en `"En revisión"`.
- El botón *Guardar* está activo y no está cargando.
- No hay mensajes de error en pantalla.

Si la persona toca *Guardar*, ocurre un **evento**, cambia el **estado** a *"Guardando..."*, luego pasa a *"Guardado correctamente"* y el nuevo registro aparece en la lista. Muchos errores frustrantes en una app ocurren cuando el estado de la pantalla no se actualiza bien o muestra información vieja.

## Regla de oro: la pantalla muestra y avisa, no decide lo crítico

Cuando alguien crea un software —especialmente si pide ayuda a una IA— es fácil mezclar lo que se ve con reglas delicadas. Conviene separar bien:

- **Qué SÍ corresponde a la pantalla:** Mostrar campos claros, avisar rápido si dejaste un espacio obligatorio vacío, desactivar un botón mientras se está guardando para evitar doble clic o mostrar mensajes de éxito o error.
- **Qué NO debe depender solo de la pantalla:** Permisos reales sobre quién puede ver o borrar un registro, reglas sensibles de negocio o cálculos críticos, porque lo que ocurre en el navegador o teléfono del usuario puede manipularse.

## Cómo se ve el flujo en una acción

Usuario toca Guardar -> Ocurre un Evento -> Se revisan los campos -> Cambia el Estado (guardando / listo / error).

## Ejercicio práctico
Elige una pantalla de tu idea (por ejemplo, *"Registrar cliente"* o *"Lista de pendientes"*):
1. Anota **3 eventos** que puede provocar la persona que usa esa pantalla.
2. Escribe qué debería cambiar en la pantalla (**el estado**) justo después de cada uno.
