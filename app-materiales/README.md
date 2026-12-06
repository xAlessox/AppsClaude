# 📋 Lista de materiales

Lista de lo que hay que comprar para la obra. Tocas un material cuando lo
compras y queda marcado, con la fecha. La marca **no se borra al recargar**.

Link: https://xalessox.github.io/AppsClaude/app-materiales/

## Cómo usarla

- **Marcar:** toca cualquier parte de la fila. Tócala otra vez para desmarcar.
- **Ver solo lo que falta:** botones *Todo / Falta / Comprado*.
- **Agregar un material:** al final, para lo que aparezca sobre la marcha.
- **Enviar mi avance:** arma un enlace con todo lo marcado, para abrirlo en
  otro teléfono o mandarlo por WhatsApp.

En el celular conviene agregarla a la pantalla de inicio (Compartir → "Añadir a
pantalla de inicio").

## Dónde se guarda el avance

En el navegador, con `localStorage`: una libreta pequeña que cada navegador le
da a cada página y que sigue ahí aunque recargues o cierres. Tres cosas a tener
en cuenta:

- Es **por teléfono y por navegador**. Lo marcado en Chrome de un teléfono no
  aparece solo en otro; para eso sirve *Enviar mi avance*.
- Se pierde si borras los datos del navegador, y **no se guarda en modo
  privado** (la app avisa cuando pasa).
- En iPhone, Safari vacía esa libreta cuando pasan siete días de uso de Safari
  sin abrir la página. Agregada a la pantalla de inicio, la app lleva su propia
  cuenta de días y solo cuenta los días en que se usa.

No hay servidor ni cuenta: nada de lo que marcas sale del teléfono, salvo el
enlace que tú decidas enviar.

## Guardado en la nube (enlace privado)

Si la lista se abre con su enlace privado (termina en `#lista=CÓDIGO`), cada
marca se guarda además en una base de datos de Firebase (Realtime Database) y
se ve igual en cualquier navegador o teléfono que abra ese mismo enlace. Sin
ese enlace, la lista funciona solo en el navegador, como se explica arriba.

- El código es la llave: quien lo tenga puede ver y marcar. No está escrito en
  este repositorio.
- Las reglas de la base solo abren la ruta `listas/CÓDIGO`; todo lo demás queda
  cerrado.
- Sin señal, la marca se guarda en el teléfono y se sube sola al volver la
  conexión. El indicador de arriba dice si ya quedó guardada.
- La primera vez que un navegador abre el enlace, lo que ya tenía marcado se
  sube a la base en vez de perderse.

## Dónde comprar

Al tocar el nombre de un material se abre un apartado con hasta 3 opciones de
compra, de la más barata a la más cara: enlace (Link 1, Link 2, Link 3), tienda,
precio y el total para la cantidad pedida. La casilla de la derecha es la que
marca el material como comprado.

Los datos están en `index.html`, en el arreglo `PRECIOS`, y la fecha en que se
vieron en `PRECIOS_FECHA`. Son precios de lista publicados en línea por Freund,
Vidrí, EPA, Didelco, Almacenes Bou y Walmart; cambian seguido, así que conviene
confirmarlos antes de ir.

Cada opción lleva una etiqueta según el campo `v`:

- **Confirmado** (`v: 1`): el precio se leyó ese día en la página de la tienda.
- **Sin confirmar** (`v: 0`): la página no se pudo abrir (pasa siempre con Vidrí
  y EPA) y el precio viene de lo que muestra el buscador, que puede estar viejo.

Las opciones sin enlace van al final, aunque sean más baratas.

## Cómo cambiar la lista

Todo está en `index.html`, cerca del inicio del `<script>`:

- `MATERIALES`: lo que se compra. Cada renglón tiene `c` (cantidad), `u`
  (unidad), `n` (nombre), `nota` y `conf` (lo que falta confirmar, sale en rojo).
- `NO_SE_COMPRA`: lo descartado.

Se pueden cambiar cantidades, nombres y notas con libertad. **El `id` no se
cambia**: es con lo que el navegador recuerda qué está marcado. Si cambias un
`id`, ese material aparece otra vez como no comprado.

## De dónde sale la lista

De la hoja `Materiales.xlsx` (comparativo Don Cande / Losetas, columna "Tipo
FINAL"). La regla: lo que quedó como *Pendiente* no se compra; todo lo demás sí.
Donde las dos listas no coincidían se tomó la cantidad de Losetas, con los
ajustes de la columna "Comentario FINAL".

La tipografía (Nunito, licencia SIL OFL 1.1) va
incrustada dentro del mismo archivo para que la app no dependa de internet.
