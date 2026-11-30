# ANLX Custom Patch LT V0.4.7 · Community


Parcheador **no oficial** para **Valeton GP-200LT con firmware V1.8.0**. Es un único archivo HTML que se abre localmente en el navegador. El HTML **no contiene el firmware oficial** y **no se conecta a la pedalera**: recibe un BIN que tú seleccionas y genera un ZIP con un nuevo BIN y `manifest.json`.

> [!WARNING]
>  Antes de instalar, respalda presets y conserva el firmware oficial para restauración.
> Nam consume el %50 de CPU si el Medidor DSP marca el %50 o mas y cargas un Nam el pedal quedara congelado. No es un bug así que Evita sobrecargar el sistema.


### Reporte de Errores (Bug Reporting)
Si detectas cualquier otro fallo o comportamiento inesperado, por favor repórtalo detallando los pasos exactos para reproducirlo. Esto permitirá aislar el problema e incluir su corrección en el próximo parche.


## 0.5 ## Guía rápida de uso

### 🎛️ Scenes

Permite almacenar cuatro escenas (A, B, C y D) dentro de un mismo preset, además de su estado original (BASE).

#### Configuración de footswitches

| Footswitch | Tap | Hold |
|---|---|---|
| A | Scene A | Capture A |
| B | Scene B | Capture B |
| C | Scene C | Capture C |
| D | Scene D | Capture D |

nesecitas apagar y encender el pedal vol para que se guarde el cambio de lo contrario al apagar una escena, apagara el pedal vol.
La personalizacion de vista scenes se reestablece en cada reinicio asi que la asignacion capture se borra en cada reinicio, si camturas constantemente puedes usar la pagina user para añadir escenas y capture A/B/C/D
esto se solucionara en proximas actualizaciones.

#### Cómo grabar una escena

1. Configura los efectos que deseas utilizar.
2. Mantén presionado el footswitch correspondiente para capturar la escena.
3. Repite el procedimiento para las demás escenas.
4. Regresa a BASE (desactiva todas las escenas) y guarda el preset con SAVE.
**si cambias de preset antes de guardar el preset, los cambios no se guardaran**
**siempre regresa a base para guardar el preset, de lo contrario la escena activa pasara a ser la base** 

Para activar una escena, presiona su footswitch. Presiona nuevamente la escena activa para regresar a BASE.

> [!WARNING]
> Evita realizar cambios de escena rápidos o repetidos. Espera 1.5segundos a que termine cada transición para reducir el riesgo de lag o congelamiento de los footswitches.

### 🔌 TRS Advanced

Amplía las funciones de dos footswitches externos adicionales conectados a la entrada EXP/FS2 mediante un cable TRS.

- En GENERAL > EXP/Footswitch, configura la entrada como FS Doble.
- Asigna funciones Tap y Hold independientes.
- Utiliza los pulsadores externos para alternar entre los modos Patch, Stomp, User y Scenes.
- Configura las funciones Hold desde la tercera página del menú EXP/Footswitch.

### ⚡ CTRL Momentary

Permite activar temporalmente los efectos asignados a CTRL1–4 mientras se mantiene presionado un footswitch. Al soltarlo, los efectos recuperan su estado anterior.

#### Ejemplo de configuración

- Asigna un efecto Delay a CTRL1.
- Configura Hold como CTRL1 Mom.
- Configura Tap como None para obtener una respuesta más rápida.

Si existe una función asignada a Tap, el umbral de activación de Momentary tiene un objetivo de 220 ms para evitar conflictos entre ambas funciones.

### Configuración recomendada de los Wah

Para los nuevos GCB95, 535Q y JB95 Mono:

| Parámetro | Valor |
|---|---:|
| Range | 100 |
| Q | 100 |
| Volume | 30 |

Estos valores son un punto de partida. Puedes ajustarlos según tu guitarra y preferencias de sonido.


## 1. Mods incluidos

Se instalan automáticamente, excepto WAH es opcional :

| Mod | Detalle |
| --- | --- |
| **Universal Blocks** | Selección de familias de efectos/NONE en los bloques.**NONE BLOQUES LIBRES** |
| **Fast patch change** (**parche de tntexplosivesltd**) | Reduce la transición al cambiar presets,mod de TNT. |
| **DSP Usage Meter** | Indicador de carga de procesamiento DSP. |
| **Imagen De Arranque Personalizado** | Incluido | Imagen a resolución 480 × 272, preparada como GIF estático. Se puede sustituir en la interfaz. |
| **Scenes** | Cuatro escenas por preset y retorno a BASE. |
| **Trails** | Conserva colas de Delay y Reverb entre presets compatibles. |
| **EXP Routing** | Enrutamiento de expresión WAH/VOL según la posición de los bloques. |
| **TRS Advanced + CTRL Momentary** | Funciones para dos footswitches externos adicionales (FS2), Tap/Hold independientes, cambios de modo y activación momentánea de efectos. |
| **GCB95 Mono** | Wah de respuesta clásica (C-Wah). |
| **535Q Mono** | Wah resonante con Range y Q (B-Wah). |
| **JB95 Mono** | Wah de carácter vocal (V-Wah). |


Los mods de TNT **Strobe tuner and footswitch LED indicators, Carry-over tap tempo, Global output balance, Footswitch labels, Unlock all display languages y Portuguese (Brazil) display language** no se ofrecen como nuevas instalaciones desde ANLX. Deben seleccionarse en el proyecto original de TNT. Los ya presentes se conservan únicamente cuando su combinación es reconocida y compatible.

## 2. Instalación desde TNT y ANLX

### Requisitos

- Una **Valeton GP-200LT**, no una GP-200, GP-200JR ni otra variante.
- Firmware oficial **GP-200LT V1.8.0** correspondiente a tu pedalera.
- Editor/software oficial Valeton compatible con V1.8.0, cable USB confiable y alimentación estable.
- Copia de seguridad de presets y del firmware original.
- Archivos: `GP-200-patcher.html` de TNT y `ANLX-CUSTOM-PATCH-LT-v0.4.X-COMMUNITY.html` de este repositorio.

Enlaces: [firmware oficial GP-200LT V1.8.0](https://www.valeton.net/wpfd_file/gp-200lt-firmware-v1-8-0-zip%EF%BC%88compatible-software-v1-8-0%EF%BC%89/), [TNT GP-200 Patcher, releases](https://github.com/tntexplosivesltd/gp200-patcher/releases), [Valeton GP-200LT](https://www.valeton.net/product/gp-200lt/).

### Ruta A: instalar primero parches de TNT

1. Descarga el **HTML de TNT v1.0** de su página de lanzamientos. Ábrelo en un navegador; funciona sin conexión.
2. Carga en TNT el **BIN oficial GP-200LT V1.8.0**. Selecciona allí los mods TNT que desees. **No es obligatorio seleccionar ninguno** si prefieres usar directamente ANLX desde el firmware original.
3. Genera la salida TNT. **Extrae el archivo `.bin` del ZIP** que produce TNT. Conserva el `manifest.json`, que documenta los cambios y sus huellas SHA-256.
4. Abre el HTML de **ANLX Community V0.4.X**. Carga el **BIN producido por TNT**, no el ZIP. Si se reconoce la combinación, el parcheador mostrará los mods ya presentes y preparará la lista Community automáticamente.
5. Si ANLX rechaza el BIN, **no cambies el nombre, la firma, los offsets ni el checksum para forzarlo**. Comienza desde el BIN oficial o reporta el SHA-256 y el manifiesto sin compartir datos privados.
6. Pulsa **Generar y descargar ZIP**. Descomprímelo y conserva los archivos `.bin` y `manifest.json` que generó ANLX.
7. Abre el **editor oficial de Valeton**, conecta la GP-200LT por USB y utiliza la opción de **actualización de firmware** del editor para cargar el `.bin` extraído. **No cargues el ZIP en el actualizador.** Sigue las indicaciones del editor hasta finalizar y no desconectes el cable ni la alimentación durante el proceso.
8. Al volver a encender, comprueba el arranque, los bloques, tus presets y el comportamiento de cambios de preset antes de utilizar el equipo en directo.

### Ruta B: instalación sin mods TNT adicionales

1. Abre el HTML ANLX.
2. Carga directamente el **BIN oficial GP-200LT V1.8.0**.
3. Genera el ZIP de ANLX, extrae el BIN e instálalo desde el editor oficial como se explicó arriba.


## 3. Problema conocido: Ninguno

**Si el pedal se congela por sobrecarga de dsp:**  apaga y vuelve a encender de forma normal. No repitas el preset o secuencia que causó el fallo. Si no arranca o queda en modo de actualización, utiliza el procedimiento de recuperación de firmware documentado por Valeton/TNT o solicita soporte. **No interrumpas la alimentación durante una actualización.**

Para reportar: especifica modelo, versión de boot, versión de editor, BIN de entrada, nombres de mods, pasos para reproducir. Adjunta `manifest.json` y el SHA-256 del BIN, no necesariamente el BIN completo.

## 4. Registro de cambios

### V0.4.7 scenes fix (30 de noviembre de 2026)
- **Reescrito el motor de seleccion de escenas** Esta mejora desaparece el congelamiento del cambio rápido entre escenas.

### V0.4.7 R16 (27 de noviembre de 2026)

- **Mejora de optimizacion de escenas**

### V0.4.7 (27 de noviembre de 2026)

- **Scenes:** cuatro escenas A/B/C/D por preset, con retorno a BASE, acciones asignables y captura directa. Las escenas pueden activarse desde la pantalla principal y la cadena de efectos.
- **Control de escenas:** mejoras en la gestión de eventos, restauración de BASE, feedback de LED.
- **TRS Advanced:** funciones para dos footswitches externos adicionales conectados a EXP/FS2 (FS Doble), con acciones Tap y Hold independientes y acceso a los modos Patch, Stomp, User y Scenes. Nueva página de configuración EXP/Footswitch para Hold.
- **CTRL Momentary:** activa temporalmente los bloques asignados a CTRL mientras se mantiene pulsado el footswitch y restaura el estado al soltar.
- **Trails:** mantiene las colas de Delay y Reverb durante cambios de preset compatibles, cuando coinciden orden, modelo y parámetros de los bloques correspondientes.
- **EXP Routing:** adapta la conmutación EXP1 A/B a las familias WAH/VOL en su posición real dentro de Universal Blocks.
- **Tres Wah mono nuevos:** GCB95 (C-Wah), 535Q (B-Wah) y JB95 (V-Wah). Sustituyen las recreaciones anteriores.
- **DSP Load:** indicador de tiempo de procesamiento; conserva las mejoras de visualización en escenas.

### V0.4.6 (17 de noviembre de 2026)

- **NAM A2 Lite**. Integracion completada (ya no hay congelamientos por falta del parche complementario) **obligatorio cargar un NAM para habilitar Exportar zip Custom Firmware, pronto sera opcional**

### V0.4.4 (15 de noviembre de 2026)

- **Universal Blocks standalone** activado automáticamente, sin registrar la familia NAM todavía.
- **NAM A2 Lite**. Integración NAM + UB identificada como pendiente.
- implementación de Cry Baby GCB95 sobrescribe C-wah.
- **Fast Patch Change** unico patch que se agrega de TNT, medidor DSP y arranque ANLX incluidos automáticamente.
- Importación de BIN oficial V1.8.0, **TNT v1.0 reconocido** verificada. Las rutas no comprobadas se rechazan.
- Nueva imagen de arranque 


## 5. Seguridad, créditos y licencias

- **tntexplosivesltd (TNT):** parches originales y referencia de instalación. [Repositorio](https://github.com/tntexplosivesltd/gp200-patcher).
- **Goaltoday:** trabajo original del motor NAM. Y parches originales de GP200  [Repositorio](https://github.com/Goaltoday/GP-200-FIRMWARE-MODS)
- **Valeton:** fabricante y propietario del firmware oficial. Este repositorio **no distribuye** el firmware original.

**Licencia:** las contribuciones originales de ANLX de las que tenemos derecho a disponer se publican bajo GPL-3.0; consulta `LICENSE`. Los componentes de terceros retienen sus respectivos derechos y licencias. La presencia de un componente en el HTML no significa que ANLX sea titular de su código. **Es necesario revisar las licencias y los permisos de redistribución de las partes de TNT y otros componentes antes de una publicación definitiva.** El parcheador es un experimento independiente, sin afiliación, garantía ni soporte oficial de Valeton.
