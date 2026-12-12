# Capítulo 2: Dónde se guardan los datos y cómo no perder información

En el capítulo anterior vimos qué pasa en la pantalla cuando alguien actúa. Ahora toca responder una pregunta igual de importante: **¿dónde se queda guardada la información cuando cierras la aplicación o apagas el equipo?**

Si los datos solo viven en la pantalla o en la memoria momentánea del programa, cuando recargas o cierras la pestaña, todo desaparece. Para que un software sirva de verdad, necesita **memoria permanente**.

## 1. De un formulario a un paquete de datos (JSON)

Cuando llenas un formulario —por ejemplo, registrar un cliente con su nombre, teléfono y estado—, en la pantalla ves cajas de texto. Para que distintas partes de un sistema se pasen esa información de forma ordenada, suele empaquetarse en un formato llamado **JSON**.

Mucha gente ve JSON y piensa que es un lenguaje de programación con lógica, pero **no lleva if, ni bucles, ni decisiones**. Es simplemente una forma ordenada de escribir datos en pares de *etiqueta y valor*:

    {
      "cliente": "Lucía Mamani",
      "telefono": "70011223",
      "estado": "en_revision",
      "urgente": false
    }

Piensa en un JSON como una ficha ordenada con etiquetas claras: sabes qué significa cada dato sin depender del orden visual de la pantalla.

## 2. Tablas y bases de datos: el archivador ordenado

Guardar todo en un solo archivo de texto o en una hoja suelta funciona al inicio, pero pronto da problemas: dos personas editan a la vez, se duplican nombres o cuesta cruzar información.

Por eso se usan **bases de datos**. En las bases de datos relacionales (como PostgreSQL o SQLite), la información se organiza en **tablas**, muy parecidas a hojas de cálculo con reglas:
- Cada **fila** es un registro concreto (por ejemplo, un cliente o un caso).
- Cada **columna** es un dato específico de ese registro (nombre, fecha, estado).
- Cada registro suele tener un **identificador único (id)** para no confundir a dos personas que se llamen igual.

## 3. Cómo escalar mentalmente una base de datos

No hace falta ser ingeniero de datos para imaginar qué pasa cuando tu software empieza a tener cientos o miles de registros:

- **Relaciones entre tablas:** En vez de repetir los datos del cliente en cada venta o caso nuevo, guardas al cliente en una tabla clientes y en la tabla casos apuntas a su cliente_id. Así, si cambia su teléfono, lo corriges en un solo lugar.
- **Índices:** Imagina buscar un apellido en un libro sin índice: tendrías que leer hoja por hoja. Un **índice** en la base de datos funciona como un índice de consulta rápida para encontrar registros por campos frecuentes (como correo, código o fecha) sin revisar toda la tabla.
- **Caché:** Si un dato se consulta muchísimas veces y cambia poco, guardarlo temporalmente en un acceso rápido evita ir una y otra vez a la base de datos principal.

## Regla de oro: piensa primero qué datos necesitas recordar mañana

Antes de pedirle a una IA que cree pantallas o botones, define:
1. **Qué cosas existen** en tu sistema (por ejemplo: clientes, casos, pagos, productos).
2. **Qué datos mínimos** describe cada una.
3. **Cómo se relacionan** entre sí.

## Ejercicio práctico
Elige la misma idea de los capítulos anteriores y responde:
1. Escribe un pequeño ejemplo en **JSON** de un registro de tu sistema (con 3 o 4 campos).
2. Nombra **dos tablas** que tendría tu base de datos y qué dato uniría a una con la otra.
