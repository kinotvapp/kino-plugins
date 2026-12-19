# Tools and MCP servers for Kino Games { #games-tools }

Kino ships no art: your sprites, maps, 3D models and sounds are yours to make (or to get under a licence). This page says
**what to make them with**, **how each file gets into the [game kit](games-canvas.md#kit)** and which **MCP servers** give
those tools to your AI assistant. The rest of Kino Games starts at [Kino Games](games-start.md).

!!! note "Third-party tools"
    The editors and MCP servers on this page are other people's projects: Kino does not make or maintain them, and they
    have no relationship with Kino. The Kino team tested them with the kit in their December 2026 versions. Each has its
    own licence and its own rules; read them before you use one.

## Editors: what to use for what { #editors }

| Tool | For | Price | What you export | How the kit loads it |
| --- | --- | --- | --- | --- |
| [Piskel](https://www.piskelapp.com/) | Pixel art and frame-by-frame animation, in the browser | Free | A PNG sheet on a grid (every frame the same size) | `Sheet.fromGrid` ([Grid PNG](games-canvas.md#grid-png)) |
| [LibreSprite](https://libresprite.github.io/) | Pixel art and animation, on the desktop | Free | A PNG sheet on a grid | `Sheet.fromGrid` ([Grid PNG](games-canvas.md#grid-png)) |
| [Aseprite](https://www.aseprite.org/) | Pixel art and animation, with tags (animations) and slices (hit boxes) | Paid | *Export Sprite Sheet*: PNG + JSON (**Array** or **Hash**, with **Tags** and **Slices**) | `Sheet.fromAtlas`: tags become animations and the `hitbox` slice the hit box ([Aseprite](games-canvas.md#aseprite)) |
| TexturePacker, or any atlas packer | Putting many images into one sheet | Varies | PNG + JSON (Hash) or JSON (Array) | `Sheet.fromAtlas` ([TexturePacker](games-canvas.md#texturepacker)) |
| The kit's `pack-atlas` | The same, without leaving Node: loose PNGs into one sheet | Free, in the kit | PNG + hash-style JSON | `Sheet.fromAtlas` ([`pack-atlas`](games-canvas.md#pack-atlas)) |
| [Tiled](https://www.mapeditor.org/) | Tile levels, object layers, collisions by properties | Free | The map as **JSON** (`.tmj` or `.json`), orthogonal; tilesets inside the map or in `.tsj` | `loadTiled` ([Tiled maps](games-canvas.md#tiled)); the raycaster reads Tiled too with `fromTiled` ([First person](games-canvas.md#raycast)) |
| [Blender](https://www.blender.org/) | 3D models, animations and materials | Free | glTF 2.0: `.glb` (all in one) or `.gltf` + `.bin` + textures | three.js's `GLTFLoader`, copied into `game/lib/` ([3D](games-canvas.md#three-d)) |

What to know about each format:

- **Sprites**: PNG, WebP, JPG, GIF or SVG in `game/sprites/`, named with letters, digits, `.`, `_` and `-`. A sheet larger
  than the device's texture cap (4096 px by default) is refused when it loads. Under the hood `Sheet` uses `parseAtlas`
  (a JSON atlas) and `gridFrames` (a grid), which you can call yourself too.
- **Tiled**: save or export the map as **JSON** (`.tmj`). The kit **does not read `.tmx` or `.tsx`** (XML), nor
  isometric, hexagonal or staggered maps: `loadTiled` says so with a clear error. The tilesets' images and every external
  tileset must be among the game's files.
- **3D**: copy three.js (`build/three.module.min.js`, the `three.core.min.js` it imports and
  `examples/jsm/loaders/GLTFLoader.js`) into `game/lib/` with its licence, and load it through an import map. A `gltf`, its
  `bin` and its textures go in the same folder. For a TV box: few polygons, KTX2 textures, no big shadows
  ([Performance](games-canvas.md#three-d)).
- **Fonts**: a web font (`woff2`, `woff`, `ttf`, `otf`) with `@font-face`, or a BMFont bitmap font (`.fnt`, `.xml` or
  `.json` plus its image) with `bitmapFont` ([Text](games-canvas.md#text)).
- **Sound and video**: `ogg`, `mp3`, `wav`, `m4a`; `mp4` and `webm` videos ([Sound](games-canvas.md#audio)).
- **After adding or changing any file**: `npm run build` (or `npm run sign`), which writes its size and sha256. The caps:
  64 MB a file, 128 MB in all, 200 files ([Limits](games-limits.md#limits)).

## Recommended MCP servers { #mcp }

An [MCP](https://modelcontextprotocol.io/) server gives tools to your AI assistant (Claude Code, Claude Desktop, Cursor,
VS Code...). With these, the assistant can **draw the sprites, build the levels, find 3D models and write the game**
itself, and you watch it run on your TV.

| Server | What it gives your assistant | What it produces for the kit |
| --- | --- | --- |
| [Kino SDK](#kino-sdk) | Create the game, validate it, run the plugin, sign it and install it on your device; these docs | The game folder, ready for `npm run push` |
| [Piskel MCP](#piskel-mcp) | Draw pixel art in code: layers, frames, palettes, colour checks | PNG + JSON from `export_atlas` → `Sheet.fromAtlas` |
| [TiledMCP](#tiledmcp) | Read, create and edit Tiled maps, with a preview before every change | `.tmj` maps → `loadTiled` |
| [tiled-mcp](#tiled-mcp-lite) (lite) | Edit the tiles and layers of a `.tmj` map that already exists | `.tmj` maps → `loadTiled` |
| [Three.js docs MCP](#threejs-docs) | Look up the three.js API | Correct three.js code |
| [Three.js models MCP](#threejs-models) | Find downloadable 3D models on Sketchfab | glTF models → `GLTFLoader` |

In every install, replace `/path/to/...` with the absolute path of your clone. The Claude Code command is
`claude mcp add <name> [-e VAR=value] -- <command> <arguments>`; Claude Desktop, Cursor and other clients take the JSON
configuration (`mcpServers`).

### The Kino SDK MCP server: the hub { #kino-sdk }

The one that ties the others together. It ships with the kit (`sdk/mcp/server.mjs`, no dependencies, Node 18 or newer) and
gives your assistant these docs, the contract and the kit's tools:

- The **`new-game`** prompt (`idea`, and optionally `genre` and `dimension`, `2D` or `3D`) guides the assistant from the
  idea to `kino_push`, and tells it to use this page's art servers if it has them.
- `kino_contract` with `topic: "games"` gives the Kino Games caps (`manifest.screen.web` and `kinoWeb`).
- `kino_create_plugin` with `kind: "game"` creates the game from the template (the same as
  `node sdk/init.mjs <folder> --kind game`; `with: ["rigid"]`, `["raycast"]` or both add the opt-in modules) and copies the
  kit into it.
- `kino_validate` checks it the way Kino does; `kino_run` runs `plugin.js` functions (the `web_<name>` ones).
- `kino_push` installs it **once** on your phone or TV through [developer mode](dev-mode.md#step-by-step). To reload it on
  every saved file, keep `npm run push -- --watch` running in a terminal: the assistant edits and you see it on the TV.

```
claude mcp add kino -- node /path/to/kino-plugin-sdk/sdk/mcp/server.mjs
```

```json
{ "mcpServers": { "kino": { "command": "node", "args": ["/path/to/kino-plugin-sdk/sdk/mcp/server.mjs"] } } }
```

Everything else (the 9 tools, the prompts, secrets): [The SDK MCP server](mcp.md).

### Piskel MCP: sprites { #piskel-mcp }

[github.com/yafeiaa/piskel-mcp-server](https://github.com/yafeiaa/piskel-mcp-server) (Apache-2.0; its main README is in
Chinese, with an English version in `docs/README_en.md`).

**What it gives your assistant.** A pixel-art editor driven by code, with no text-to-image model: projects with layers and
frames, drawing (`draw_pixels`, `draw_rectangle`, `draw_ascii`, `execute_batch` with thousands of instructions at once),
palettes (`create_palette`; `validate_asset` checks the art uses only the palette's colours), PNG and GIF previews the
assistant can look at, and game exports: `export_png`, `export_gif`, `export_sprite_sheet`, `export_atlas` (the sheet with
a JSON of tags and durations) and `export_aseprite` / `export_piskel` to keep editing by hand.

**Install** (Node 18 or newer):

```
git clone https://github.com/yafeiaa/piskel-mcp-server
cd piskel-mcp-server
npm install
npm run build
claude mcp add piskel -- node /path/to/piskel-mcp-server/dist/index.js
```

```json
{ "mcpServers": { "piskel": { "command": "node", "args": ["/path/to/piskel-mcp-server/dist/index.js"] } } }
```

Projects are saved in `.piskel-mcp/` inside the folder the server runs in; the `PISKEL_DATA_DIR` variable (in `env`, or
`-e PISKEL_DATA_DIR=...` in Claude Code) moves them to a fixed folder. The paths exports return are on the computer the
server runs on.

**How it gets into the kit.** Ask for `export_atlas` into your game's `game/sprites/`: the PNG and its JSON load with
`Sheet.fromAtlas`, tags become animations and every frame keeps its duration ([The Piskel MCP](games-canvas.md#piskel-mcp)).

```js
const hero = await Sheet.fromAtlas("sprites/hero.png", "sprites/hero.json");
const run = hero.anim("run", { fps: 12 });
```

### TiledMCP: levels, the full one { #tiledmcp }

[github.com/PengLx/TiledMCP](https://github.com/PengLx/TiledMCP) (README in Chinese).

**What it gives your assistant.** More than 50 tools over Tiled maps in JSON (`.tmj` / `.tsj`): map summaries, tilesets,
regions, objects, validation, **PNG previews** of a tile layer (`tiled_render_preview`), and writing: `tiled_create_map`
creates a new orthogonal map (it never overwrites an existing one) and every other change takes two steps, **first a
preview** (`tiled_preview_edits`, `tiled_preview_shape`, `tiled_preview_generate` for seeded caves, dungeons or noise...)
and **then it is applied** with `tiled_apply_change_set`. With Tiled installed on the same computer it adds a few optional
rendering and export tools.

**Install** (Node 20.19 or newer and pnpm):

```
git clone https://github.com/PengLx/TiledMCP
cd TiledMCP
pnpm install --frozen-lockfile
pnpm build
claude mcp add tiled -- node /path/to/TiledMCP/dist/index.js --project-dir /path/to/my-game/game
```

```json
{ "mcpServers": { "tiled": { "command": "node", "args": ["/path/to/TiledMCP/dist/index.js", "--project-dir", "/path/to/my-game/game"] } } }
```

`--project-dir` (or the `TILED_PROJECT_DIR` variable) is required: the server reads and writes nothing outside that
folder. Point it at your game's `game/` folder.

!!! warning "An early version, and it may fail on Windows"
    TiledMCP is at a `0.0.x` version: its tools can still change. On Windows we saw its writes fail with "Internal
    TiledMCP error" (while syncing a folder to disk). If that happens to you, use [tiled-mcp](#tiled-mcp-lite) to edit the
    maps, or create the map in the Tiled editor and let the assistant read and edit it.

**How it gets into the kit.** Ask for an **orthogonal** map with square tiles, saved in `game/maps/` as `.tmj`, with the
tileset image inside `game/`. Mark collisions with properties (`solid`, `oneWay`, `slope`) on a layer or a tile, and load
it with `loadTiled`. Do not ask for isometric or hexagonal maps: TiledMCP handles them, the kit does not.

```js
const map = await loadTiled("maps/level1.tmj", { world: w });
```

### tiled-mcp: the lite one { #tiled-mcp-lite }

The [`tiled-mcp`](https://www.npmjs.com/package/tiled-mcp) package on npm (MIT, Node 20 or newer; tested at version
0.1.0). It is another, smaller project, separate from TiledMCP: it **edits `.tmj` maps that already exist** (read the map
and its layers, place, fill, clear and replace tiles, create and remove tile layers, validate) and writes every change
atomically. It **does not create maps** and has no object or property tools: create the map first in the Tiled editor or
with TiledMCP.

```
claude mcp add tiled-lite -e TILED_PROJECT_DIR=/path/to/my-game/game -- npx -y tiled-mcp@0.1.0
```

```json
{ "mcpServers": { "tiled-lite": { "command": "npx", "args": ["-y", "tiled-mcp@0.1.0"], "env": { "TILED_PROJECT_DIR": "/path/to/my-game/game" } } } }
```

`TILED_PROJECT_DIR` is the folder with your maps; nothing outside it is reachable. What it produces loads the same way,
with `loadTiled`.

### Three.js docs MCP: the three.js API { #threejs-docs }

[github.com/deya-0x/ThreeJSMCP](https://github.com/deya-0x/ThreeJSMCP) (MIT).

**What it gives your assistant.** Searching the three.js documentation (`search_threejs_docs`), one class's constructor
and methods (`get_threejs_class_info`: cameras, geometries, materials, `WebGLRenderer`, `GLTFLoader`, `TextureLoader`...),
the API's categories and explanations of concepts. It keeps the 3D code it writes on the real API.

```
git clone https://github.com/deya-0x/ThreeJSMCP
cd ThreeJSMCP
npm install
npm run build
claude mcp add threejs-docs -- node /path/to/ThreeJSMCP/dist/index.js
```

```json
{ "mcpServers": { "threejs-docs": { "command": "node", "args": ["/path/to/ThreeJSMCP/dist/index.js"] } } }
```

**How it gets into the kit.** Remind the assistant that in Kino three.js **does not come from a CDN or from npm at run
time**: it is copied into `game/lib/` and imported through an import map ([3D](games-canvas.md#three-d)). An example that
loads three.js from another site does not work in the page.

### Three.js models MCP: 3D models { #threejs-models }

[github.com/baryhuang/mcp-threejs](https://github.com/baryhuang/mcp-threejs) (MIT, in Python).

**What it gives your assistant.** `threejs_search_models` searches [Sketchfab](https://sketchfab.com/) for
**downloadable** models and returns, for each, its name, its author, its page and its formats with their sizes.
`threejs_get_gltf_model_url` gives the address of a model's glTF file, and for that it needs a **Sketchfab account** with
OAuth2 credentials (`SKETCHFAB_ACCESS_TOKEN`, `SKETCHFAB_REFRESH_TOKEN`, `SKETCHFAB_CLIENT_ID` and
`SKETCHFAB_CLIENT_SECRET`; you register an app at <https://sketchfab.com/developers/oauth>). Searching needs no account.

**Install** from source (Python 3):

```
git clone https://github.com/baryhuang/mcp-threejs
cd mcp-threejs
python -m venv .venv
.venv/bin/pip install -r requirements.txt        # Windows: .venv\Scripts\pip install -r requirements.txt
claude mcp add threejs-models -e PYTHONPATH=/path/to/mcp-threejs/src -- /path/to/mcp-threejs/.venv/bin/python -m mcp_server_threejs.server
```

```json
{
  "mcpServers": {
    "threejs-models": {
      "command": "/path/to/mcp-threejs/.venv/bin/python",
      "args": ["-m", "mcp_server_threejs.server"],
      "env": { "PYTHONPATH": "/path/to/mcp-threejs/src" }
    }
  }
}
```

On Windows, the environment's Python is `.venv\Scripts\python.exe`. Its README also describes a Docker image.

!!! warning "Check each model's licence before it goes into your game"
    The search does not say the licence: open the model's page. A CC-BY model obliges you to credit its author; others do
    not allow redistribution, and a game **redistributes** every file it ships. Mind the size too: every file counts
    toward the 64 MB a file and 128 MB a game, and a TV box needs low-poly models
    ([Performance on TV boxes](games-canvas.md#three-d)).

**How it gets into the kit.** Download the model (`.glb`, or `.gltf` with its `.bin` and textures in the same folder) to
`game/models/`, run `npm run build` and load it with the three.js `GLTFLoader` you copied into `game/lib/`. How, and under
which terms, Sketchfab downloads work: <https://sketchfab.com/developers/download-api>.

## An AI workflow, from the idea to your TV { #ai-workflow }

With the SDK server, Piskel MCP, a Tiled server and both three.js servers installed, and the device ready for
[developer mode](dev-mode.md#step-by-step):

1. **Tell the assistant the game**: "a pixel-art platformer, a cat jumping between rooftops, for the TV with the remote and
   for phones".
2. **It creates the game**: `kino_create_plugin` with `folder: "my-game"`, `kind: "game"`. The folder has the template,
   the kit and `sdk/`. For a TV-only or phone-only game, have it add [`devices`](games.md#devices).
3. **You keep** `npm run push -- --watch` **running** in a terminal inside `my-game/`. The first push asks for consent on
   the device: accept it. From then on, every file the assistant saves reloads the game on your TV.
4. **It draws the sprites** with Piskel MCP: a 32 × 32 project with a fixed palette, the `idle`, `run` and `jump`
   animations as tags, `validate_asset` to check the colours, and `export_atlas` into `my-game/game/sprites/`.
5. **It builds the level** with TiledMCP: `tiled_create_map` (orthogonal, 16 px tiles) at `my-game/game/maps/level1.tmj`,
   a tile layer with the `solid` property, the preview and then `tiled_apply_change_set`. If writes fail, you create the
   map in Tiled and tiled-mcp edits it.
6. **It finds a 3D model** if the game uses one: `threejs_search_models`, you check the licence on its page, download it
   into `my-game/game/models/`, and the assistant asks Three.js docs MCP to write the scene with `GLTFLoader`.
7. **It writes the game** in `game/main.js` with the kit: `loadAssets`, `Sheet.fromAtlas`, `loadTiled`, `physics`,
   `controller`, `fitScreen`, `menu` and `t({ es, en })` for every text.
8. **It checks**: `npm run build`, then `kino_validate` (no ✗, and it reads every !).
9. **You try it on your device**: with `--watch` running it is already on your TV; without it, `kino_push`. Play with
   the remote and with a finger, and ask for changes.
10. **Publish** when it is ready: [Publishing](games-limits.md#publish).

## Licences and assets: the list { #licenses }

A published game redistributes every file it ships. Before publishing:

- **Sprites and tilesets**: you made them, or their licence allows redistributing them inside a game.
- **3D models and textures**: each one's licence checked on its source page (CC-BY asks for credit; some licences
  forbid redistributing the file).
- **Fonts**: the licence allows embedding them (many free fonts use the SIL Open Font License); a system font on your
  computer is not yours to redistribute.
- **Music and effects**: yours, or under a licence that allows using them in a game.
- **Libraries**: three.js, planck.js and the rest go with their licence file next to them (the kit already adds
  planck.js's with `--with rigid`).
- **A credits file** at the root of the repository (for example `CREDITS.md`) with every third-party asset: what it
  is, who made it, its licence and where it came from. If a licence asks for visible credit, show it inside the game too
  (a credits screen in the menu).
- **Size**: every file under 64 MB, the whole game under 128 MB, and the heavy parts not used at first in
  [chapters](games.md#packs).
