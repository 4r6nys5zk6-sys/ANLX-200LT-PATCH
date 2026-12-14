# ANLX Custom Patch LT · Community

Genera tu firmware ANLX para la **Valeton GP-200LT** directamente en el navegador:

**https://4r6nys5zk6-sys.github.io/ANLX-200LT-PATCH/**

Eliges la versión, cargas tu BIN y la página genera un ZIP con el BIN modificado
y su `manifest.json`. Todo se procesa en tu navegador: tu BIN nunca sale de tu
equipo y nada se sube a internet.

## Versiones en la página

- **0.4.8 Community Estable (recomendada)** — la base completa ANLX con
  Universal Blocks, Scenes, TRS Advanced, NAM A2 Lite, imagen de arranque
  480×272 reemplazable y solo **5 efectos nuevos**: wahs Vintage, Q y Multi-Q, el
  Pitch Pedal y **Nano Cab** (cabina optimizada que gasta menos DSP manteniendo la
  calidad). El resto queda como viene de fábrica.
- **0.4.8 Community Completa (BETA)** — la misma base con **43 efectos**
  hechos a estilo de los originales, con niveles parejos a nivel de guitarra.
  Defecto conocido: el Sync de las modulaciones no sigue las subdivisiones.
  La lista de efectos de cada edición va en `EFECTOS-INCLUIDOS.txt` dentro
  del ZIP.
- **0.4.7 SCENES-FIX (respaldo)** — la versión pública anterior, con el motor de
  Scenes corregido.
- **0.4.6 Community (histórica)** — la primera Community: Universal Blocks,
  NAM A2 Lite, medidor DSP e imagen de arranque. Para generar pide cargar al
  menos un perfil NAM.

Cada versión lleva sus mods precompilados y se aplica sobre tu propio BIN en
tu navegador. Esta página no distribuye el firmware oficial ni BIN ya
parcheados.

## Qué BIN acepta la 0.4.8

- El BIN oficial GP-200LT V1.8.0.
- Un BIN de TNT v1.0: los parches TNT reconocidos (tap tempo, balance de salida,
  idiomas) se conservan.
- Un BIN ANLX anterior (0.3.0 a 0.4.8): tus perfiles NAM y tu imagen de arranque
  se conservan.

El reconocimiento es por firmas de parche, nunca por el nombre del archivo.
Un BIN que no se reconoce se rechaza con un mensaje claro y no genera nada.
La 0.4.7 y la 0.4.6 se generan desde el BIN oficial.

## Antes de flashear

- La 0.4.8 es una **BETA**: pruébala en casa, no en directo.
- Haz respaldo de tus presets antes de actualizar.
- **Defecto conocido (0.4.8):** el Sync de las modulaciones todavía no sigue las
  subdivisiones del BPM en el pedal. Está en corrección.
- Flashear se hace con el editor oficial de Valeton en la computadora.
- Si algo no arranca: mantén los footswitches **2 y 3 + PARA** al encender,
  entra en modo update y flashea el BIN oficial V1.8.0. El bootloader no se toca.
- Si la actualización se atasca en 0% en Windows 11, es el problema conocido del
  driver MIDI: usa Mac o Windows 10.

## Créditos y licencia

ANLX se apoya en el trabajo de TNT y de Goaltoday, a quienes agradecemos la base.
Proyecto independiente, sin afiliación con Valeton.

Licencia: GPL-3.0.
