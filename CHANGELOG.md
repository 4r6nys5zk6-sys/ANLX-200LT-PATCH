# Registro de cambios — ANLX Custom Patch LT · Community

## v0.4.8 Community — 28 Dic 2026

Novedades y correcciones frente a la 0.4.7:

- Escenas con color personalizable por escena y parpadeo (Blink, idea de
  Vall Santos).
- SnapTone optimizado (idea de zxmarcos, waveod).
- Vúmetro IN/OUT nuevo y EQ global con espectro.
- Efectos incluidos: Wah Blues Signature, Wah Clásico 95, Wah Multi-Q 535,
  Pitch Wham 5, Echo Carbón y Nano Cab (basados en Dunlop JB95/GCB95/535Q,
  DigiTech Whammy V y MXR Carbon Copy).
- Características simplificadas: efectos y mods ya van incluidos; solo
  personalizas el blink y los colores de escena, eliges 4 mods de TNT
  (tap tempo, balance de salida, desbloquear idiomas y portugués) y tu
  imagen de arranque. Crédito a TNT (tntexplosivesltd).
- Universal Blocks, NAM A2 Lite, medidor DSP, Scenes, Trails y expresión
  wah de Goaltoday.
- Colores Stomp en pantalla, nombres de escenas, Trails y expresión por
  bloque.
- Imagen de arranque ANLX V0.4.8, sin animación.
- Pantalla de información: «GP200LT ANLX V0.4.8 V1.8.0» y
  «IG: @anlex.505, Custom Hecho en Mexico». Crédito con Instagram
  (@anlex.505) en la página.
- Correcciones: escenas, selección de efectos y medidores revisados.
- La 0.4.8 acepta el BIN oficial V1.8.0, un BIN de TNT y BIN de versiones
  anteriores de ANLX (0.4.7 y 0.4.6), conservando tus perfiles NAM y tu
  imagen de arranque personalizada. La 0.4.7 y la 0.4.6 siguen disponibles
  en la página.

## Página

### 21 Dic 2026
- La página se mudó de GitHub Pages a su nuevo sitio:
  https://muse.ai/s/anlx-community-qxe6xaxjxiwrxrxla/PaBfTAepwTPQsc7DgdTfuXyP-wKQDUq6Frkpbqtm_7w
- La dirección anterior de GitHub Pages redirige al nuevo sitio.
- Corrección móvil en el nuevo sitio: la barra superior ya no desborda ni
  recorta el botón PT en pantallas estrechas; el anuncio ya no menciona GitHub.
- Crédito en la página y en este repo: mod hecho por
  [@anlex.505](https://www.instagram.com/anlex.505/) en Instagram; la página
  enlaza a este repositorio. Los enlaces a GitHub e Instagram quedaron arriba,
  en el encabezado de la página y al inicio de este repo, y se quitó la
  mención de versiones precompiladas.
- Arreglo: la sección de carga de perfiles NAM quedaba recortada en la 0.4.7
  (la altura de la zona de imagen y NAM no incluía la sección NAM); ahora se
  ve completa y carga perfiles.
- La página entrega ahora el puro BIN al generar, sin ZIP ni manifest y sin
  botón extra de descarga: «GENERAR MI ANLX» genera y entrega el archivo
  .bin listo para el editor de Valeton.
- La página volvió también a GitHub Pages
  (https://4r6nys5zk6-sys.github.io/ANLX-200LT-PATCH/), porque el alojamiento
  de Muse bloquea la entrega del archivo generado en Safari y otros
  navegadores; el sitio de Muse queda como espejo.

### 19–20 Dic 2026
- Página reactivada con anuncio de la v0.4.7.
- Flujo en una sola página: eliges versión, cargas tu BIN, imagen de arranque
  y perfiles NAM, y generas.
- Idiomas: español, inglés y portugués.
- Apartado de carga de perfiles NAM visible también en la 0.4.7.
- Enlace al parcheador de TNT.
- `manifest.json` reducido a huellas SHA-256 y versión.
- Reconocimiento verificado: BIN oficial, BIN de TNT y BIN de versiones
  anteriores de ANLX; BIN corrupto o incompatible rechazado con mensaje claro.

### 14 Dic 2026
- Primera publicación de la página; desactivada el mismo día porque no
  aceptaba algunas versiones anteriores de ANLX.
- Arreglo de reconocimiento (15 Dic): la página acepta oficial, TNT y
  versiones anteriores legítimas de ANLX.

## Firmware

### 0.4.7 SCENES-FIX
- Scenes BASE + A–D corregidas: vuelven a la base con un toque, sin perder tu
  acomodo.
- Universal Blocks y NAM A2 Lite con 32 posiciones para perfiles NAM.
- Wahs mono JB95, GCB95 y 535Q hechos a estilo de los originales.
- Imagen de arranque 480×272 reemplazable.
- Acepta BIN oficial, de TNT y de versiones anteriores de ANLX.

### 0.4.6 Community
- Primera edición Community: Universal Blocks, NAM A2 Lite y medidor de uso
  DSP.
- Imagen de arranque reemplazable.
- Necesita al menos un perfil NAM cargado para generar.
