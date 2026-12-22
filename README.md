# ANLX Custom Patch LT · Community

> **ANLX Custom Firmware · Valeton GP-200LT · v0.4.7 disponible.**
> Pronto nuevas actualizaciones. Este firmware custom es gratuito, sin fines de lucro.

**Página oficial para generar tu BIN:** https://4r6nys5zk6-sys.github.io/ANLX-200LT-PATCH/

Espejo en Muse: https://muse.ai/s/anlx-community-qxe6xaxjxiwrxrxla/PaBfTAepwTPQsc7DgdTfuXyP-wKQDUq6Frkpbqtm_7w

Mod hecho por [@anlex.505](https://www.instagram.com/anlex.505/) en Instagram.

Genera tu firmware ANLX para la **Valeton GP-200LT** directamente en la página.

Eliges la versión, cargas tu BIN y la página genera un ZIP con el BIN modificado
y su `manifest.json` (solo las huellas SHA-256 y la versión). Todo se procesa
en esta página.

## Versiones en la página

- **0.4.7 SCENES-FIX (disponible)** — la versión pública actual: Scenes
  BASE + A–D, Universal Blocks, NAM A2 Lite con carga de perfiles NAM e imagen
  de arranque 480×272 reemplazable. Genera tu BIN desde la página con tu
  firmware oficial.
- **0.4.6 Community (histórica)** — la primera Community: Universal Blocks,
  NAM A2 Lite, medidor DSP e imagen de arranque. Necesita al menos un perfil
  NAM cargado para generar.

Pronto nuevas actualizaciones. El historial de cambios está en
[CHANGELOG.md](CHANGELOG.md).

## Qué BIN acepta la página

La página acepta el BIN oficial GP-200LT V1.8.0, el BIN del parcheador de TNT
y los BIN de versiones anteriores de ANLX. Un BIN corrupto o incompatible se
rechaza con un mensaje claro, sin generar nada.

## Antes de flashear

- Prueba en casa antes de usarla en directo.
- Haz respaldo de tus presets antes de actualizar.
- Flashear se hace con el editor oficial de Valeton en la computadora.
- Si algo no arranca: mantén los footswitches **2 y 3 + PARA** al encender,
  entra en modo update y flashea el BIN oficial V1.8.0. El bootloader no se toca.
- Si la actualización se atasca en 0% en Windows 11, es el problema conocido del
  driver MIDI: usa Mac o Windows 10.

## Créditos y licencia

Mod hecho por [@anlex.505](https://www.instagram.com/anlex.505/) en Instagram.

ANLX se apoya en el trabajo de TNT y de Goaltoday, a quienes agradecemos la base.
El parcheador de TNT está en https://github.com/tntexplosivesltd/gp200-patcher.
Proyecto independiente, sin afiliación con Valeton.

Licencia: GPL-3.0.
