# Schnusky Shader Dock for OBS

*A browser dock for OBS that finds your shader filters and gives each one play / start / end controls.*

Dock para **OBS Studio** que encuentra los filtros de shader de mis repos (schnusky-loving-spies, schnusky-retro-tv, schnusky-kr36, schnusky-liquid-glass, schnusky-modern-tv, schnusky-notch, schnusky-depth) y los de mis plugins en todas tus escenas y fuentes (o solo en la escena en vivo), y te da controles para cada uno sin abrir las propiedades del filtro.

> **¿Prefieres un plugin?** [Shader Dock](https://github.com/hjmeneses/shader-dock) es la versión nativa de este dock: se instala como plugin, no necesita WebSocket ni contraseña, toma los colores del tema de OBS y además controla [3D Effect 2](https://github.com/hjmeneses/obs-3d-effect), BFX 3D Rotation y [Light Trace](https://github.com/hjmeneses/light-trace). Este dock de navegador sigue funcionando y lee la misma lista de shaders.

*[English below](#english)*

<img src="images/dock.png" alt="El dock de navegador en la pestaña Geometría, con los pads de Perspectiva y de 3D Effect" width="380">

<sub>La pestaña Geometría con los pads de Perspectiva y de 3D Effect. / The Geometry tab with the Perspective and 3D Effect pads.</sub>

## Qué hace

Dos pestañas: **Efectos** (secuencias y efectos continuos) y **Geometría** (3D Effect y Perspectiva). Cada una muestra cuántos filtros tiene y el dock recuerda la última que abriste.

- **Secuencias** (cañón, sangre, túnel, dimensión, teletransportador, títulos voladores, trazo de luz, hongo):
  - ▶ **Iniciar**: apaga el bucle y corre la secuencia una vez, en la duración del filtro. El mismo botón la detiene.
  - ⏮ **Al principio** y ⏭ **Al final**: llevan el Progreso a 0 o a 100.
  - Una barra para mover el Progreso a mano, y la casilla **Bucle**.
- **Efectos continuos** (liquid glass, glitch, Gargantúa, lluvia digital, lluvia con profundidad, caja de voz, títulos con siluetas): interruptor para encender y apagar.
- **Plugins**: también salen, con su interruptor, los filtros de [Schnusky FX](https://github.com/hjmeneses/schnusky-fx) (cada uno con el nombre de su efecto), la profundidad automática de [Schnusky Depth Engine](https://github.com/hjmeneses/schnusky-depth-engine), [Live Glass](https://github.com/hjmeneses/live-glass) y [Schnusky Loupe](https://github.com/hjmeneses/schnusky-loupe). [JJAnamorphic Lens](https://github.com/hjmeneses/jjanamorphic-lens) y Light Trace salen como secuencias.
- **Notch / isla** ([schnusky-notch](https://github.com/hjmeneses/schnusky-notch)): aquí solo se enciende y se apaga. Los estados, los resortes y los atajos están en el plugin Shader Dock.
- **Transiciones** (emblema, y las transiciones de sangre y de hongo): no aparecen, porque son stingers y no filtros.
- **3D Effect** (el filtro [3D Effect](https://github.com/exeldro/obs-3d-effect) de Exeldro): un pad para girarlo con el mouse. El pad muestra la imagen de la fuente tal como sale al aire, ya girada, y se actualiza mientras arrastras; la tarjeta chica de la esquina indica la orientación.
  - Arrastrar gira en X/Y; con **Shift** gira en Z; con **Ctrl** lo mueve; la rueda lo acerca o aleja (posición Z).
  - Doble clic o el botón ↺ lo regresan a 0. Con el pad enfocado, las flechas giran de 5° en 5°.
  - Si mueves los sliders del filtro en OBS, el pad se pone al día.
- **Perspectiva** (`shaders/perspectiva.shader`, o `shaders/en/perspective.shader`): pone cada esquina de la imagen donde quieras, como Distorsionar y Perspectiva en Photoshop. El dock muestra la imagen de la fuente con cuatro anclas:
  - Arrastrar una esquina la mueve libre.
  - **Shift** + arrastrar: perspectiva. La esquina se mueve sobre un eje y la vecina del mismo lado se mueve en espejo.
  - Arrastrar adentro (o con **Alt**) mueve todo; doble clic o ↺ la regresan a su lugar.
  - La imagen se actualiza al soltar. Lo que salga del recuadro de la fuente se corta, porque el filtro dibuja en el tamaño de la fuente.
- La lista se actualiza sola cuando agregas, quitas o renombras filtros, fuentes o escenas. Si cambias el archivo `.shader` de un filtro, usa el botón de actualizar.
- **Mostrar otros shaders** incluye los filtros *User-defined shader* que no son de estos repos.
- **Solo escena en vivo** muestra solo los filtros de la escena al aire: los de la escena, sus fuentes, sus grupos y las escenas anidadas dentro de ella, a cualquier profundidad (las fuentes ocultas cuentan). En modo estudio incluye también la escena de vista previa. Si la escena no tiene filtros en esa pestaña, se muestran todos. La lista cambia sola al cambiar de escena.
- Con ese interruptor apagado, las fuentes de la escena en vivo van primero y marcadas en rojo (**En vivo**); las de la vista previa, en azul.
- **Idioma**: español o inglés con el selector ES/EN (la primera vez toma el idioma del sistema). Reconoce tanto los shaders en español como sus versiones en inglés de la carpeta `en/` de cada repo.

## Instalación

1. En OBS: **Herramientas → Ajustes del servidor WebSocket**. Activa el servidor y copia el puerto y la contraseña.
2. Descarga o clona este repo.
3. **Ver → Docks → Docks de navegador personalizados**. Ponle un nombre y en la URL pega la ruta del `index.html`:
   ```
   file:///C:/Users/tu-usuario/schnusky-shader-dock/index.html
   ```
4. La primera vez pide host, puerto y contraseña. Con **Recordar** marcado se guardan en el dock y la siguiente vez conecta solo. El engrane permite cambiarlos u olvidarlos.

No necesita servidor web ni internet: es un archivo local sin dependencias.

### Opcional: datos en la URL

`index.html?port=4455&password=...` conecta con esos datos sin preguntar. Útil si prefieres guardarlos en la configuración del dock de OBS en lugar del almacenamiento del navegador.

## Seguridad

- Con **Recordar**, la contraseña queda en texto plano en el almacenamiento local del navegador de OBS, dentro de tu perfil de usuario. Para un servidor WebSocket que solo escucha en tu PC es razonable; si no te convence, desmarca **Recordar** y la pedirá en cada arranque.
- El dock solo habla con el OBS del host que configures; no hace peticiones a ningún otro sitio.

## Agregar un shader nuevo

El catálogo vive en [shader-dock](https://github.com/hjmeneses/shader-dock): agrega el shader en su `data/shaders.json` (nombre del archivo, etiqueta, tipo `sequence`, `continuous`, `stinger` o `corners` y, para secuencias, la duración por defecto). **No edites `shaders.js` aquí:** se genera desde esa lista.

- El workflow **Catalog Sync** regenera `shaders.js` y lo sube: a diario, a mano desde *Actions* o al momento si shader-dock tiene el secreto `CATALOG_DISPATCH_TOKEN`. En local: `node ../shader-dock/tools/shaders-js.mjs ../shader-dock/data/shaders.json shaders.js`.
- Cada pack de shaders (y este repo, por su shader de perspectiva) corre el workflow **Catalog**, que falla si tiene un `.shader` que no está en la lista. Los que no deben salir en el dock van en `.catalog-ignore` del pack. Agrega primero la entrada en el catálogo y después sube el shader al pack.

## Archivos

| Archivo | Qué es |
|---|---|
| `index.html` | El dock: estilos y estructura |
| `dock.js` | Búsqueda de filtros, controles y conexión |
| `obsws.js` | Cliente mínimo de obs-websocket 5 (sin dependencias) |
| `i18n.js` | Textos en español e inglés |
| `shaders.js` | Lista de shaders reconocidos, generada desde `shader-dock/data/shaders.json` |

Requiere OBS 28 o posterior (obs-websocket 5 integrado) y el plugin [obs-shaderfilter](https://github.com/exeldro/obs-shaderfilter).

## macOS y Linux

En macOS y Linux, OBS dibuja con OpenGL en lugar de Direct3D, y obs-shaderfilter traduce cada shader a GLSL al cargarlo. Algunas cosas que Direct3D acepta fallan en esa traducción, por ejemplo conversiones al estilo de C como `(float)x` o `pow` de un vector con un exponente que no es vector.

Por eso cada shader de este repo se revisó sin abrir OBS por los dos caminos: con el mismo analizador de efectos de libobs y la misma traducción a GLSL que hace OBS, compilando el resultado con glslang (el compilador de referencia de OpenGL), y con el compilador de Direct3D de Microsoft. Todos compilan en los dos. Además se cargaron en OBS 33 real, sin abrir su ventana: un programa pequeño usa la misma libobs que OBS, carga obs-shaderfilter y crea el filtro con cada shader. Se probó en OpenGL y en Direct3D en Windows (tarjeta NVIDIA) y en OpenGL con Mesa en Ubuntu 26.04 (WSL). Todos cargan sin errores en los tres. Como control, versiones con los errores de arriba (`(float)x`, `pow` de vector) fallan en los tres, así que la revisión sin OBS da el mismo resultado que OBS.

Falta probarlos en una Mac; si algo se ve distinto ahí, abre un issue.

---

## English

A dock for **OBS Studio** that finds the shader filters from my repos (schnusky-loving-spies, schnusky-retro-tv, schnusky-kr36, schnusky-liquid-glass, schnusky-modern-tv, schnusky-notch, schnusky-depth) and those of my plugins in all your scenes and sources (or only in the live scene), and gives you controls for each one without opening the filter's properties.

> **Prefer a plugin?** [Shader Dock](https://github.com/hjmeneses/shader-dock) is the native version of this dock: it installs as a plugin, needs no WebSocket or password, takes its colours from the OBS theme and also drives [3D Effect 2](https://github.com/hjmeneses/obs-3d-effect), BFX 3D Rotation and [Light Trace](https://github.com/hjmeneses/light-trace). This browser dock keeps working and reads the same shader list.

### What it does

Two tabs: **Effects** (sequences and continuous effects) and **Geometry** (3D Effect and Perspective). Each one shows how many filters it has, and the dock remembers the last one you opened.

- **Sequences** (gun barrel, blood, tunnel, dimension, teleporter, flying titles, light trace, fungus):
  - ▶ **Play**: turns the loop off and runs the sequence once, over the filter's duration. The same button stops it.
  - ⏮ **Go to start** and ⏭ **Go to end**: take the Progress to 0 or 100.
  - A bar to move the Progress by hand, and the **Loop** box.
- **Continuous effects** (liquid glass, glitch, Gargantua, digital rain, depth rain, voice box, silhouette titles): a switch to turn them on and off.
- **Plugins**: the filters of [Schnusky FX](https://github.com/hjmeneses/schnusky-fx) (each one with the name of its effect), the automatic depth of [Schnusky Depth Engine](https://github.com/hjmeneses/schnusky-depth-engine), [Live Glass](https://github.com/hjmeneses/live-glass) and [Schnusky Loupe](https://github.com/hjmeneses/schnusky-loupe) are listed too, with their switch. [JJAnamorphic Lens](https://github.com/hjmeneses/jjanamorphic-lens) and Light Trace are listed as sequences.
- **Notch / island** ([schnusky-notch](https://github.com/hjmeneses/schnusky-notch)): here it only turns on and off. The states, springs and hotkeys are in the Shader Dock plugin.
- **Transitions** (emblem, blood and fungus transitions): not listed, because they are stingers, not filters.
- **3D Effect** (Exeldro's [3D Effect](https://github.com/exeldro/obs-3d-effect) filter): a pad to rotate it with the mouse. The pad shows the source image as it goes on air, already rotated, and updates while you drag; the small card in the corner shows the orientation.
  - Dragging rotates on X/Y; with **Shift** it rotates on Z; with **Ctrl** it moves; the wheel brings it closer or farther (Z position).
  - Double-click or the ↺ button resets it to 0. With the pad focused, the arrow keys rotate in 5° steps.
  - If you move the filter's sliders in OBS, the pad catches up.
- **Perspective** (`shaders/en/perspective.shader`, or `shaders/perspectiva.shader` in Spanish): puts each corner of the image wherever you want, like Distort and Perspective in Photoshop. The dock shows the source image with four anchors:
  - Dragging a corner moves it freely.
  - **Shift** + drag: perspective. The corner moves along one axis and its neighbour on the same side moves in mirror.
  - Dragging inside (or with **Alt**) moves everything; double-click or ↺ puts it back in place.
  - The image updates when you let go. Whatever goes past the source bounds is clipped, because the filter draws at the size of the source.
- The list refreshes by itself when you add, remove or rename filters, sources or scenes. If you change the `.shader` file of a filter, use the refresh button.
- **Show other shaders** includes *User-defined shader* filters that are not from these repos.
- **Live scene only** shows only the filters of the scene on air: those of the scene, its sources, its groups and the nested scenes inside it, at any depth (hidden sources count). In Studio Mode it also includes the preview scene. If the scene has no filters in that tab, all of them are shown. The list changes by itself when you switch scenes.
- With that switch off, the sources of the live scene come first, marked in red (**Live**); those of the preview, in blue.
- **Language**: Spanish or English with the ES/EN selector (the first time it follows the system language). It recognizes both the Spanish shaders and their English versions from each repo's `en/` folder.

### Installation

1. In OBS: **Tools → WebSocket Server Settings**. Turn the server on and copy the port and the password.
2. Download or clone this repo.
3. **View → Docks → Custom Browser Docks**. Give it a name and paste the path to `index.html` as the URL:
   ```
   file:///C:/Users/your-user/schnusky-shader-dock/index.html
   ```
4. The first time it asks for host, port and password. With **Remember in this dock** checked they are saved in the dock and next time it connects by itself. The gear lets you change or forget them.

It needs no web server or internet: it is a local file with no dependencies.

#### Optional: data in the URL

`index.html?port=4455&password=...` connects with those details without asking. Useful if you prefer to keep them in OBS's dock settings instead of the browser storage.

### Security

- With **Remember**, the password is stored in plain text in the local storage of OBS's browser, inside your user profile. For a WebSocket server that only listens on your PC that is reasonable; if you are not comfortable with it, uncheck **Remember** and it will ask on every start.
- The dock only talks to the OBS on the host you configure; it makes no requests to any other site.

### Adding a new shader

The catalog lives in [shader-dock](https://github.com/hjmeneses/shader-dock): add the shader to its `data/shaders.json` (file name, label, type `sequence`, `continuous`, `stinger` or `corners` and, for sequences, the default duration). **Do not edit `shaders.js` here:** it is generated from that list.

- The **Catalog Sync** workflow regenerates `shaders.js` and pushes it: daily, by hand from *Actions*, or right away if shader-dock has the `CATALOG_DISPATCH_TOKEN` secret. Locally: `node ../shader-dock/tools/shaders-js.mjs ../shader-dock/data/shaders.json shaders.js`.
- Every shader pack (and this repo, for its perspective shader) runs the **Catalog** workflow, which fails if it has a `.shader` that is not on the list. Those that should not show up in the dock go in the pack's `.catalog-ignore`. Add the entry to the catalog first, then push the shader to the pack.

### Files

| File | What it is |
|---|---|
| `index.html` | The dock: styles and structure |
| `dock.js` | Filter search, controls and connection |
| `obsws.js` | Minimal obs-websocket 5 client (no dependencies) |
| `i18n.js` | Spanish and English text |
| `shaders.js` | List of known shaders, generated from `shader-dock/data/shaders.json` |

Requires OBS 28 or later (built-in obs-websocket 5) and the [obs-shaderfilter](https://github.com/exeldro/obs-shaderfilter) plugin.

### macOS and Linux

On macOS and Linux, OBS draws with OpenGL instead of Direct3D, and obs-shaderfilter translates each shader to GLSL when it loads it. Some things Direct3D accepts fail in that translation, such as C-style casts like `(float)x` or `pow` of a vector with a non-vector exponent.

So every shader in this repo was checked without opening OBS, both ways: with the same libobs effect parser and the same GLSL translation OBS performs, compiling the result with glslang (the OpenGL reference compiler), and with Microsoft's Direct3D compiler. They all compile on both. They were also loaded in real OBS 33 without opening its window: a small program uses the same libobs as OBS, loads obs-shaderfilter and creates the filter with each shader. This ran on OpenGL and Direct3D on Windows (NVIDIA card) and on OpenGL with Mesa on Ubuntu 26.04 (WSL). All of them load without errors on all three. As a control, versions with the mistakes above (`(float)x`, vector `pow`) fail on all three, so the check without OBS gives the same result as OBS.

They still need a try on a Mac; if something looks different there, please open an issue.

## License

MIT
