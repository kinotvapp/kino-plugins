# Herramientas y servidores MCP para Kino Juegos { #games-tools }

Kino no trae arte: tus sprites, tus mapas, tus modelos 3D y tus sonidos los haces tú (o los consigues con licencia). Esta
página dice **con qué hacerlos**, **cómo entra cada archivo al [kit de juegos](games-canvas.md#kit)** y qué **servidores
MCP** le dan esas herramientas a tu asistente de IA. Lo demás de Kino Juegos empieza en [Kino Juegos](games-start.md).

!!! note "Herramientas de terceros"
    Los editores y los servidores MCP de esta página son proyectos de otras personas: Kino no los hace, no los mantiene y
    ellos no tienen relación con Kino. El equipo de Kino los probó con el kit en sus versiones de diciembre de 2026. Cada
    uno tiene su propia licencia y sus propias reglas; revísalas antes de usarlos.

## Editores: qué usar para cada cosa { #editors }

| Herramienta | Para qué | Precio | Qué exportas | Cómo lo carga el kit |
| --- | --- | --- | --- | --- |
| [Piskel](https://www.piskelapp.com/) | Pixel art y animaciones cuadro a cuadro, en el navegador | Gratis | Una hoja PNG en cuadrícula (todos los cuadros del mismo tamaño) | `Sheet.fromGrid` ([PNG en cuadrícula](games-canvas.md#grid-png)) |
| [LibreSprite](https://libresprite.github.io/) | Pixel art y animación, de escritorio | Gratis | Una hoja PNG en cuadrícula | `Sheet.fromGrid` ([PNG en cuadrícula](games-canvas.md#grid-png)) |
| [Aseprite](https://www.aseprite.org/) | Pixel art y animación, con etiquetas (animaciones) y slices (cajas de colisión) | De pago | *Export Sprite Sheet*: PNG + JSON (**Array** o **Hash**, con **Tags** y **Slices**) | `Sheet.fromAtlas`: las etiquetas se vuelven animaciones y el slice `hitbox` la caja de colisión ([Aseprite](games-canvas.md#aseprite)) |
| TexturePacker, o cualquier empaquetador de atlas | Juntar muchas imágenes en una hoja | Varía | PNG + JSON (Hash) o JSON (Array) | `Sheet.fromAtlas` ([TexturePacker](games-canvas.md#texturepacker)) |
| `pack-atlas` del kit | Lo mismo, sin salir de Node: PNG sueltos a una hoja | Gratis, en el kit | PNG + JSON tipo hash | `Sheet.fromAtlas` ([`pack-atlas`](games-canvas.md#pack-atlas)) |
| [Tiled](https://www.mapeditor.org/) | Niveles con tiles, capas de objetos, colisiones por propiedades | Gratis | El mapa en **JSON** (`.tmj` o `.json`), ortogonal; los tilesets dentro del mapa o en `.tsj` | `loadTiled` ([Mapas de Tiled](games-canvas.md#tiled)); el raycaster también lee Tiled con `fromTiled` ([Primera persona](games-canvas.md#raycast)) |
| [Blender](https://www.blender.org/) | Modelos 3D, animaciones y materiales | Gratis | glTF 2.0: `.glb` (todo en uno) o `.gltf` + `.bin` + texturas | El `GLTFLoader` de three.js, copiado en `game/lib/` ([3D](games-canvas.md#three-d)) |

Lo que tienes que saber de cada formato:

- **Sprites**: PNG, WebP, JPG, GIF o SVG en `game/sprites/`, con nombres de letras, dígitos, `.`, `_` y `-`. Una hoja más
  grande que el tope de texturas del aparato (4096 px por defecto) se rechaza al cargarla. Por debajo, `Sheet` usa
  `parseAtlas` (un atlas JSON) y `gridFrames` (una cuadrícula), que también puedes llamar tú.
- **Tiled**: guarda o exporta el mapa en formato **JSON** (`.tmj`). El kit **no lee `.tmx` ni
  `.tsx`** (XML), ni mapas isométricos, hexagonales o escalonados: `loadTiled` lo dice con un error claro. Las imágenes de
  los tilesets y cada tileset externo tienen que estar entre los archivos del juego.
- **3D**: copia three.js (`build/three.module.min.js`, el `three.core.min.js` que importa y `examples/jsm/loaders/GLTFLoader.js`)
  en `game/lib/` con su licencia, y cárgalo con un import map. Un `gltf`, su `bin` y sus texturas van en la misma carpeta.
  Para una TV box: pocos polígonos, texturas KTX2, sin sombras grandes ([Rendimiento](games-canvas.md#three-d)).
- **Fuentes**: una fuente web (`woff2`, `woff`, `ttf`, `otf`) con `@font-face`, o una fuente de mapa de bits BMFont
  (`.fnt`, `.xml` o `.json` más su imagen) con `bitmapFont` ([Texto](games-canvas.md#text)).
- **Sonido y video**: `ogg`, `mp3`, `wav`, `m4a`; videos `mp4` y `webm` ([Sonido](games-canvas.md#audio)).
- **Después de agregar o cambiar cualquier archivo**: `npm run build` (o `npm run sign`), que escribe su tamaño y su
  sha256. Los topes: 64 MB por archivo, 128 MB entre todos, 200 archivos ([Límites](games-limits.md#limits)).

## Servidores MCP recomendados { #mcp }

Un servidor [MCP](https://modelcontextprotocol.io/) le da herramientas a tu asistente de IA (Claude Code, Claude Desktop,
Cursor, VS Code...). Con estos, el asistente puede **dibujar los sprites, armar los niveles, buscar modelos 3D y escribir el
juego** él mismo, y tú lo ves correr en tu TV.

| Servidor | Qué le da a tu asistente | Lo que produce para el kit |
| --- | --- | --- |
| [SDK de Kino](#kino-sdk) | Crear el juego, validarlo, ejecutar el plugin, firmarlo e instalarlo en tu aparato; esta documentación | La carpeta del juego, lista para `npm run push` |
| [Piskel MCP](#piskel-mcp) | Dibujar pixel art por código: capas, cuadros, paletas, revisión de colores | PNG + JSON de `export_atlas` → `Sheet.fromAtlas` |
| [TiledMCP](#tiledmcp) | Leer, crear y editar mapas de Tiled, con vista previa antes de cada cambio | Mapas `.tmj` → `loadTiled` |
| [tiled-mcp](#tiled-mcp-lite) (liviano) | Editar los tiles y las capas de un mapa `.tmj` que ya existe | Mapas `.tmj` → `loadTiled` |
| [Three.js docs MCP](#threejs-docs) | Consultar la API de three.js | Código three.js correcto |
| [Three.js models MCP](#threejs-models) | Buscar modelos 3D descargables en Sketchfab | Modelos glTF → `GLTFLoader` |

En cada instalación, reemplaza `/ruta/a/...` por la ruta absoluta de tu clon. El comando de Claude Code es
`claude mcp add <nombre> [-e VAR=valor] -- <comando> <argumentos>`; para Claude Desktop, Cursor y otros clientes va la
configuración JSON (`mcpServers`).

### El servidor MCP del SDK de Kino: el centro { #kino-sdk }

El que une a los demás. Viene en el kit (`sdk/mcp/server.mjs`, sin dependencias, Node 18 o más nuevo) y le da a tu
asistente esta documentación, el contrato y las herramientas del kit:

- El prompt **`new-game`** (`idea`, y si quieres `genre` y `dimension`, `2D` o `3D`) guía al asistente de la idea a
  `kino_push`, y le dice que use los servidores de arte de esta página si los tiene.
- `kino_contract` con `topic: "games"` da los topes de Kino Juegos (`manifest.screen.web` y `kinoWeb`).
- `kino_create_plugin` con `kind: "game"` crea el juego desde la plantilla (lo mismo que
  `node sdk/init.mjs <carpeta> --kind game`; `with: ["rigid"]`, `["raycast"]` o los dos agregan los módulos opcionales) y
  copia el kit dentro.
- `kino_validate` lo revisa como Kino; `kino_run` ejecuta las funciones de `plugin.js` (los `web_<nombre>`).
- `kino_push` lo instala **una vez** en tu teléfono o tu TV por el [modo desarrollador](dev-mode.md#step-by-step). Para que
  se recargue cada vez que se guarda un archivo, deja corriendo `npm run push -- --watch` en una terminal: así el
  asistente edita y tú lo ves en la TV.

```
claude mcp add kino -- node /ruta/a/kino-plugin-sdk/sdk/mcp/server.mjs
```

```json
{ "mcpServers": { "kino": { "command": "node", "args": ["/ruta/a/kino-plugin-sdk/sdk/mcp/server.mjs"] } } }
```

Todo lo demás (las 9 herramientas, los prompts, los secretos): [Servidor MCP del SDK](mcp.md).

### Piskel MCP: sprites { #piskel-mcp }

[github.com/yafeiaa/piskel-mcp-server](https://github.com/yafeiaa/piskel-mcp-server) (Apache-2.0; su README principal está
en chino y tiene una versión en inglés en `docs/README_en.md`).

**Qué le da a tu asistente.** Un editor de pixel art manejado por código, sin modelos de texto a imagen: proyectos con capas
y cuadros, dibujo (`draw_pixels`, `draw_rectangle`, `draw_ascii`, `execute_batch` con miles de instrucciones a la vez),
paletas (`create_palette`, `validate_asset` revisa que el arte use solo los colores de la paleta), vistas previas en PNG y
GIF que el asistente puede mirar, y exportaciones para juegos: `export_png`, `export_gif`, `export_sprite_sheet`,
`export_atlas` (la hoja con un JSON de etiquetas y duraciones) y `export_aseprite` / `export_piskel` para seguir editando a
mano.

**Instalar** (Node 18 o más nuevo):

```
git clone https://github.com/yafeiaa/piskel-mcp-server
cd piskel-mcp-server
npm install
npm run build
claude mcp add piskel -- node /ruta/a/piskel-mcp-server/dist/index.js
```

```json
{ "mcpServers": { "piskel": { "command": "node", "args": ["/ruta/a/piskel-mcp-server/dist/index.js"] } } }
```

Los proyectos se guardan en `.piskel-mcp/` dentro de la carpeta donde corre el servidor; la variable `PISKEL_DATA_DIR`
(en `env`, o `-e PISKEL_DATA_DIR=...` en Claude Code) los lleva a una carpeta fija. Las rutas que devuelven las
exportaciones son del computador donde corre el servidor.

**Cómo entra al kit.** Pídele `export_atlas` dentro de `game/sprites/` de tu juego: el PNG y su JSON se cargan con
`Sheet.fromAtlas`, las etiquetas se vuelven animaciones y cada cuadro conserva su duración
([El MCP de Piskel](games-canvas.md#piskel-mcp)).

```js
const hero = await Sheet.fromAtlas("sprites/hero.png", "sprites/hero.json");
const run = hero.anim("run", { fps: 12 });
```

### TiledMCP: niveles, completo { #tiledmcp }

[github.com/PengLx/TiledMCP](https://github.com/PengLx/TiledMCP) (README en chino).

**Qué le da a tu asistente.** Más de 50 herramientas sobre mapas de Tiled en JSON (`.tmj` / `.tsj`): resúmenes del mapa,
tilesets, regiones, objetos, validación, **vistas previas en PNG** de una capa de tiles (`tiled_render_preview`), y escritura:
`tiled_create_map` crea un mapa ortogonal nuevo (nunca sobrescribe uno existente) y los demás cambios van en dos pasos,
**primero una vista previa** (`tiled_preview_edits`, `tiled_preview_shape`, `tiled_preview_generate` para cuevas, mazmorras
o ruido con semilla...) y **después se aplican** con `tiled_apply_change_set`. Con Tiled instalado en el mismo computador
agrega unas herramientas opcionales de renderizado y exportación.

**Instalar** (Node 20.19 o más nuevo y pnpm):

```
git clone https://github.com/PengLx/TiledMCP
cd TiledMCP
pnpm install --frozen-lockfile
pnpm build
claude mcp add tiled -- node /ruta/a/TiledMCP/dist/index.js --project-dir /ruta/a/my-game/game
```

```json
{ "mcpServers": { "tiled": { "command": "node", "args": ["/ruta/a/TiledMCP/dist/index.js", "--project-dir", "/ruta/a/my-game/game"] } } }
```

`--project-dir` (o la variable `TILED_PROJECT_DIR`) es obligatorio: el servidor no lee ni escribe nada fuera de esa carpeta.
Apúntalo a la carpeta `game/` de tu juego.

!!! warning "Versión temprana, y en Windows puede fallar"
    TiledMCP está en una versión `0.0.x`: sus herramientas todavía pueden cambiar. En Windows vimos que sus escrituras
    pueden fallar con «Internal TiledMCP error» (al sincronizar una carpeta en el disco). Si te pasa, usa
    [tiled-mcp](#tiled-mcp-lite) para editar los mapas, o crea el mapa en el editor Tiled y deja que el asistente lo lea
    y lo edite.

**Cómo entra al kit.** Pídele un mapa **ortogonal** con tiles cuadrados, guardado en `game/maps/` como `.tmj`, con la
imagen del tileset dentro de `game/`. Marca las colisiones con propiedades (`solid`, `oneWay`, `slope`) en una capa o un
tile, y cárgalo con `loadTiled`. No le pidas mapas isométricos ni hexagonales: TiledMCP los maneja, el kit no.

```js
const map = await loadTiled("maps/level1.tmj", { world: w });
```

### tiled-mcp: el liviano { #tiled-mcp-lite }

El paquete [`tiled-mcp`](https://www.npmjs.com/package/tiled-mcp) de npm (MIT, Node 20 o más nuevo; probado en la versión
0.1.0). Es otro proyecto, más pequeño y distinto de TiledMCP: **edita mapas `.tmj` que ya existen** (leer el mapa y sus
capas, poner, rellenar, borrar y reemplazar tiles, crear y quitar capas de tiles, validar), y escribe cada cambio de forma
atómica. **No crea mapas** ni maneja objetos ni propiedades: crea el mapa primero en el editor Tiled o con TiledMCP.

```
claude mcp add tiled-lite -e TILED_PROJECT_DIR=/ruta/a/my-game/game -- npx -y tiled-mcp@0.1.0
```

```json
{ "mcpServers": { "tiled-lite": { "command": "npx", "args": ["-y", "tiled-mcp@0.1.0"], "env": { "TILED_PROJECT_DIR": "/ruta/a/my-game/game" } } } }
```

`TILED_PROJECT_DIR` es la carpeta con tus mapas; nada fuera de ella es alcanzable. Lo que produce se carga igual, con
`loadTiled`.

### Three.js docs MCP: la API de three.js { #threejs-docs }

[github.com/deya-0x/ThreeJSMCP](https://github.com/deya-0x/ThreeJSMCP) (MIT).

**Qué le da a tu asistente.** Buscar en la documentación de three.js (`search_threejs_docs`), la información de una clase
con su constructor y sus métodos (`get_threejs_class_info`: cámaras, geometrías, materiales, `WebGLRenderer`, `GLTFLoader`,
`TextureLoader`...), las categorías de la API y explicaciones de conceptos. Sirve para que el código 3D que escribe use la
API real.

```
git clone https://github.com/deya-0x/ThreeJSMCP
cd ThreeJSMCP
npm install
npm run build
claude mcp add threejs-docs -- node /ruta/a/ThreeJSMCP/dist/index.js
```

```json
{ "mcpServers": { "threejs-docs": { "command": "node", "args": ["/ruta/a/ThreeJSMCP/dist/index.js"] } } }
```

**Cómo entra al kit.** Recuérdale al asistente que en Kino three.js **no viene de un CDN ni de npm al correr**: va copiado
en `game/lib/` y se importa con un import map ([3D](games-canvas.md#three-d)). Un ejemplo que carga three.js desde otro
sitio no funciona en la página.

### Three.js models MCP: modelos 3D { #threejs-models }

[github.com/baryhuang/mcp-threejs](https://github.com/baryhuang/mcp-threejs) (MIT, en Python).

**Qué le da a tu asistente.** `threejs_search_models` busca en [Sketchfab](https://sketchfab.com/) modelos **descargables**
y devuelve, de cada uno, su nombre, su autor, su página y los formatos con su tamaño. `threejs_get_gltf_model_url` da la
dirección del archivo glTF de un modelo, y para eso necesita una **cuenta de Sketchfab** con credenciales OAuth2
(`SKETCHFAB_ACCESS_TOKEN`, `SKETCHFAB_REFRESH_TOKEN`, `SKETCHFAB_CLIENT_ID` y `SKETCHFAB_CLIENT_SECRET`; registras una app
en <https://sketchfab.com/developers/oauth>). Buscar no pide cuenta.

**Instalar** desde el código (Python 3):

```
git clone https://github.com/baryhuang/mcp-threejs
cd mcp-threejs
python -m venv .venv
.venv/bin/pip install -r requirements.txt        # Windows: .venv\Scripts\pip install -r requirements.txt
claude mcp add threejs-models -e PYTHONPATH=/ruta/a/mcp-threejs/src -- /ruta/a/mcp-threejs/.venv/bin/python -m mcp_server_threejs.server
```

```json
{
  "mcpServers": {
    "threejs-models": {
      "command": "/ruta/a/mcp-threejs/.venv/bin/python",
      "args": ["-m", "mcp_server_threejs.server"],
      "env": { "PYTHONPATH": "/ruta/a/mcp-threejs/src" }
    }
  }
}
```

En Windows, el Python del entorno es `.venv\Scripts\python.exe`. Su README también describe una imagen de Docker.

!!! warning "Revisa la licencia de cada modelo antes de meterlo en tu juego"
    La búsqueda no dice la licencia: ábrela en la página del modelo. Un modelo con licencia CC-BY te obliga a dar crédito a
    su autor; otros no permiten redistribuirlos, y un juego **redistribuye** cada archivo que trae. Y cuida el tamaño:
    cada archivo cuenta para los 64 MB por archivo y los 128 MB del juego, y una TV box necesita modelos de pocos
    polígonos ([Rendimiento en TV boxes](games-canvas.md#three-d)).

**Cómo entra al kit.** Descarga el modelo (`.glb`, o `.gltf` con su `.bin` y sus texturas en la misma carpeta) a
`game/models/`, corre `npm run build` y cárgalo con el `GLTFLoader` de three.js que copiaste en `game/lib/`. Cómo y con
qué condiciones se descarga de Sketchfab: <https://sketchfab.com/developers/download-api>.

## Un flujo con IA, de la idea a tu TV { #ai-workflow }

Con el servidor del SDK, Piskel MCP, un servidor de Tiled y los dos de three.js instalados, y el aparato listo para el
[modo desarrollador](dev-mode.md#step-by-step):

1. **Le cuentas el juego** al asistente: «un plataformas de pixel art, una gata que salta entre tejados, para la TV con el
   control remoto y para el celular».
2. **Crea el juego**: `kino_create_plugin` con `folder: "my-game"`, `kind: "game"`. La carpeta trae la plantilla, el kit y `sdk/`. Para un juego solo de TV o solo de
   celular, que agregue [`devices`](games.md#devices).
3. **Tú dejas corriendo** `npm run push -- --watch` en una terminal dentro de `my-game/`. El primer empuje pide permiso en
   el aparato: acéptalo. Desde ahí, cada archivo que el asistente guarda recarga el juego en tu TV.
4. **Dibuja los sprites** con Piskel MCP: un proyecto de 32 × 32 con una paleta fija, las animaciones `idle`, `run` y
   `jump` como etiquetas, `validate_asset` para revisar los colores, y `export_atlas` en `my-game/game/sprites/`.
5. **Arma el nivel** con TiledMCP: `tiled_create_map` (ortogonal, tiles de 16 px) en `my-game/game/maps/level1.tmj`, una
   capa de tiles con la propiedad `solid`, la vista previa y luego `tiled_apply_change_set`. Si las escrituras fallan, el
   mapa lo creas tú en Tiled y lo edita tiled-mcp.
6. **Busca un modelo 3D** si el juego lo usa: `threejs_search_models`, revisas la licencia en su página, lo descargas en
   `my-game/game/models/`, y el asistente consulta Three.js docs MCP para escribir la escena con `GLTFLoader`.
7. **Escribe el juego** en `game/main.js` con el kit: `loadAssets`, `Sheet.fromAtlas`, `loadTiled`, `physics`,
   `controller`, `fitScreen`, `menu` y `t({ es, en })` para cada texto.
8. **Revisa**: `npm run build`, después `kino_validate` (ningún ✗, y lee cada !).
9. **Lo prueba en tu aparato**: con `--watch` corriendo, ya está en tu TV; sin él, `kino_push`. Juega con el control
   remoto y con el dedo, y pídele los cambios.
10. **Publica** cuando esté listo: [Publicar](games-limits.md#publish).

## Licencias y recursos: la lista { #licenses }

Un juego publicado redistribuye cada archivo que trae. Antes de publicar:

- **Sprites y tilesets**: los hiciste tú, o tienen una licencia que permite redistribuirlos dentro de un juego.
- **Modelos 3D y texturas**: la licencia de cada uno revisada en su página de origen (CC-BY pide crédito; algunas
  licencias prohíben redistribuir el archivo).
- **Fuentes**: la licencia permite incrustarlas (muchas fuentes libres usan la SIL Open Font License); una fuente del
  sistema de tu computador no es tuya para redistribuir.
- **Música y efectos**: tuyos, o con una licencia que permite usarlos en un juego.
- **Bibliotecas**: three.js, planck.js y las demás van con su archivo de licencia junto a ellas (el kit ya pone
  la de planck.js con `--with rigid`).
- **Un archivo de créditos** en la raíz del repositorio (por ejemplo `CREDITS.md`) con
  cada recurso de terceros: qué es, quién lo hizo, su licencia y de dónde salió. Si una licencia pide crédito visible,
  muéstralo también dentro del juego (una pantalla de créditos en el menú).
- **Tamaño**: cada archivo debajo de 64 MB, todo el juego debajo de 128 MB, y lo pesado que no se usa al principio en
  [capítulos](games.md#packs).
