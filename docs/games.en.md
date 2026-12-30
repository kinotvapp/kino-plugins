# Kino Games: your first game and the manifest (`screen.web`, apiVersion 41) { #games }

!!! note "Available with Kino 1.1.0"
    `screen.web` is apiVersion 41 and shipped with Kino 1.1.0, as did `devices` (apiVersion 42, choosing which platforms
    a plugin appears on). An older Kino refuses the plugin with "Este plugin necesita una versión más nueva de Kino".

With **Kino Games**, a plugin can ship a **local HTML page** (a `<canvas>`, JavaScript, CSS, sprites, sounds, fonts) and Kino opens it **full
screen, offline, on the TV and on the phone**, drawing at the display's frame rate. The page talks to Kino through a small
`kino` object (input, lifecycle, saving, haptics, rooms) and has **no network at all, by design**.

Kino Games has five pages:

| Page | What is there |
| --- | --- |
| [Kino Games: what it is](games-start.md) | The way in: what you can and cannot do, and the recommended path from zero to a published game. |
| **This one** | What a game plugin is, when to use it, a first game, the manifest, how Kino loads the page, downloadable chapters, signing, testing on a device and the engine check. |
| [The canvas and the game kit](games-canvas.md) | The page's `kino` bridge with every call and its types, input (remote, touch, motion), sound, saving, and every module of the game kit with short examples; also 3D and WebAssembly engines. |
| [Limits, network, rooms and publishing](games-limits.md) | Every number, the rules for the page, the network wall (what a page may and may not do), rooms and multiplayer, and publishing. |
| [Tools and MCP servers](games-tools.md) | What to make sprites, levels and 3D models with, how each file gets into the kit, and the MCP servers that give them to your AI assistant. |

## What a game plugin is { #what }

It is an ordinary plugin (a `kino-plugin.json`, an entry `.js` file) whose `screen` block has a `web` property. That
screen **is** the web canvas: instead of describing a screen with nodes, the plugin brings its own page and Kino shows it
as it is, in a WebView of the device itself.

- The page and everything it loads (scripts, pictures, sounds, fonts, 3D models, a WebAssembly engine) are **the plugin's
  files**, declared with their size and sha256. Kino downloads them at install and checks them one by one.
- The page **reaches no host**, not even the ones the plugin declares. Whatever it needs from the Internet it asks through
  Kino ([`kino.image`](games-canvas.md#kino-image)) or through the plugin's own `plugin.js`
  ([`kino.script`](games-canvas.md#kino-script)).
- Kino provides the frame: the loading screen, the pause overlay with *Seguir* / *Salir* (Back is always Kino's), the
  orientation, sound, vibration and the card that shows who is in a room.
- It is for games and for any interactive page that should run inside Kino: a platformer, a puzzle, a 3D scene, the web
  port of an engine (Godot, a Doom compiled with Emscripten...).

## `screen.web` or the usual screen { #web-or-screen }

Kino has two ways for a plugin to fill the whole screen. Pick by what you are making:

| | [Screen](screens.md) (`screen`, apiVersion 14) | Web canvas (`screen.web`, apiVersion 41) |
| --- | --- | --- |
| Who draws | Kino, with its own components, from the node tree your JavaScript returns | Your page: a `<canvas>`, the DOM, WebGL |
| Where your code runs | `plugin.js` in Kino's plugin engine, one call per event (`screen`, `screenEvent`) | The page, in a WebView, the whole time it is open, at the display's frame rate |
| Exports | `screen` and `screenEvent` | None for the page; `web_<name>` if the page asks `plugin.js` for something |
| Network | `kino.fetch` to your hosts | None in the page; your `plugin.js` does, to your hosts |
| Input | Kino's focus and widgets | Every key, tap, swipe, wheel and move, raw |
| Offline | Up to your code | Always: it is a local file (`offline: true` offers it from the offline notice) |
| Look | The app's theme | Yours (the kit ships Kino's look as a preset, never forced) |
| Good for | Lists, forms, settings, a catalogue, a chat, a watch-together room | Action games, animation, 3D, a ported engine, anything drawn at 60 frames a second |

A screen with `web` exports no `screen` / `screenEvent` (Kino never calls them for it). The other fields of the `screen`
block keep their meaning: `label`, `labelEn`, `icon`, `opensFrom`, the 18+ lock...

## A first game in five minutes { #first-game }

With the Node kit ([where to get `sdk/`](first-plugin.md#get-the-sdk)):

```
node sdk/init.mjs my-game --kind game --id my-game --name "My game"
cd my-game
# once: copy sdk/ (without sdk/test/) and contract.json into this folder
npm run build          # lists game/ (and packs/<id>/) into kino-files.json, the files index: paths, sizes, sha256
node sdk/validate.mjs .
npm run sign           # build + sign (v2); needs kino-author-key.pem (node sdk/seal.mjs --keygen) and your repo in package.json
npm run push           # install it on a device in plugin developer mode (adb)
```

`--name "Space Run"` also becomes the menu label (`screen.label` and `labelEn`, cut to 20 characters). The scaffold is a
working game: a title menu (Play / Options / Exit) and a box that jumps over boxes.

- `--with rigid` adds the opt-in rigid-body module (and the vendored planck.js with its license), `--with raycast` the
  first-person one, and `--with rigid,raycast` both. A game takes no other `--with`.
- `--devices tv` (or `phone`, `tv,phone`...) writes [`devices`](#devices) into the manifest.

| File | What it is |
| --- | --- |
| `kino-plugin.json` | The manifest, with `screen.web` already filled in: its `index` points at `kino-files.json`. |
| `kino-files.json` | The files index `npm run build` writes: every file of `game/` (and of each `packs/<id>/`) with its size and sha256. |
| `plugin.js` | The plugin's script. Kino requires a JavaScript `entry`; this one has `web_hello`, an example of what the page can ask with [`kino.script`](games-canvas.md#kino-script). A game that needs nothing from it can keep just `export {};`. |
| `game/index.html` | The page: one `<canvas id="game">` and `<script type="module" src="main.js">`. |
| `game/main.js` | The game. Replace it. |
| `game/kit/` | A copy of the [game kit](games-canvas.md#kit). It is copied in because the page has no network and no CDN. |
| `game/sprites/` | Your art ([Your own sprites](games-canvas.md#sprites)). `box.png` and `player.png` are plain coloured squares. |
| `package.json` | The `build`, `sign`, `validate` and `push` scripts. Needs Node 20 or later. |

`npm run build` is the only thing that writes sizes and hashes: never write them by hand, and run it again after **any**
change to a file under `game/` (a README next to the game, `.md`, is skipped, not refused). Run `npm run sign` instead
when your plugin is signed, because the signature covers the file list.

A minimal page without the kit, to see what the bridge gives you:

```html
<canvas id="c"></canvas>
<script>
  const c = document.getElementById("c"), ctx = c.getContext("2d");
  c.width = kino.device.width; c.height = kino.device.height;
  kino.input.on((e) => { if (e.type === "down" && e.key === "ok") kino.haptics.vibrate(30); });
  ctx.fillStyle = "#4da3ff"; ctx.fillRect(20, 20, 100, 100);
  kino.app.ready();
</script>
```

## The manifest: `screen.web` { #manifest }

`web` is a property of the `screen` block ([the manifest](manifest.md), [screens](screens.md#manifest)):

```json
{
  "id": "my-game",
  "name": "My game",
  "version": "0.1.0",
  "apiVersion": 41,
  "entry": "plugin.js",
  "hosts": [],
  "capabilities": ["screen"],
  "categories": ["games"],
  "screen": {
    "label": "Mi juego",
    "labelEn": "My game",
    "icon": "play",
    "web": {
      "entry": "game/index.html",
      "orientation": "any",
      "offline": true,
      "index": { "path": "kino-files.json", "bytes": 5120, "sha256": "..." },
      "packs": [
        { "id": "world-2", "title": { "es": "Mundo 2", "en": "World 2" }, "prefetch": "wifi" }
      ]
    }
  }
}
```

`kino-files.json`, next to `kino-plugin.json`, holds the lists:

```json
{
  "files": [
    { "path": "game/index.html", "bytes": 214, "sha256": "..." },
    { "path": "game/main.js", "bytes": 3120, "sha256": "..." },
    { "path": "game/sprites/player.png", "bytes": 94, "sha256": "..." }
  ],
  "packs": {
    "world-2": [{ "path": "map.json", "bytes": 8000, "sha256": "..." }, { "path": "tiles.png", "bytes": 40000, "sha256": "..." }]
  }
}
```

A small game may list its files inline instead (`npm run build -- --inline`): `"files": [{ "path", "bytes", "sha256" },
...]` in `screen.web` and, for a chapter, its own `"files"`. Use one form, never both.

| Field | Meaning |
| --- | --- |
| `web.entry` | Required. The page Kino opens. It must be one of the game files, exactly (case included). |
| `web.orientation` | `any` (default: the phone turns freely and the game adapts), `landscape` or `portrait` (a game that only works one way locks it while open). Phone only: the TV is always landscape. To change it while the game runs, see [Orientation](games-canvas.md#orientation). |
| `web.offline` | `true` (default `false`): the game never needs the network nor the plugin's JavaScript, so Kino offers it [from its offline notice](#offline-play). |
| `web.index` | `{ path, bytes, sha256 }` of the files index: a `.json` file next to `kino-plugin.json` (a name of letters, digits, `_`, `-` and `.`), at most 2,000,000 bytes. Kino downloads it first and checks its size and sha256 **before** reading it. It holds `files` (every game file) and `packs` (each declared chapter's files, by id: every declared chapter has an entry, and no entry names an undeclared one). This is what `npm run build` writes: the manifest itself is capped at 16 KB. |
| `web.files` | Instead of `index`: every file the page may load, each `{ path, bytes, sha256 }`, at least one. |
| `web.packs` | Optional, up to 32: [downloadable chapters](#packs) `{ id, title: { es, en }, prefetch?, files? }`. `id` is 1 to 40 of `a-z`, `0-9` and `-`. With an index a chapter carries no `files` of its own. |

- `apiVersion` must be `41` or more (declare `41`). A Kino older than that refuses the plugin with the usual "needs a
  newer Kino".
- The manifest keeps requiring its `entry` `.js` (a stub is fine: `export {};`).
- `hosts` is `[]`: the page reaches **no** host. That holds only when `capabilities` is exactly `["screen"]`. Any other
  capability (for example `room` for [rooms](games-limits.md#rooms), or `ai` for `plugin.js`) brings back `hosts` as for
  any plugin.
- `screen.label` is at most 20 characters, as for any screen; `screen.icon` is one of Kino's icons (`contract.json`,
  `panel.icons`; the scaffold uses `play`).
- Kino's store always files a plugin with `screen.web` under **games** (`categories`), beside whatever else it declares.
- **Do not declare `storageLarge` in a game**: it turns the page's `kino.storage` (and its `localStorage`) into the
  device-only store, so saves and records **stop syncing** and are not in backups. `validate.mjs` warns about it.

## Choosing platforms: `devices` (apiVersion 42) { #devices }

A game built for the remote can say so: `"devices": ["tv"]` keeps it off phones, so you design for the D-pad and OK only.
A touch game says `"devices": ["phone"]` and never meets a remote. Leave the key out and the game must play with both
([Input](games-canvas.md#input)).

- The values are `"phone"`, `"tv"` and `"desktop"`, any combination without repeats. An empty list or an unknown value
  refuses the manifest.
- On a platform the list leaves out, Kino hides the plugin from every store list (Recomendados, De la comunidad, Juegos)
  and from the store's search, refuses a first install ("Este plugin es solo para TV"), skips it as somebody else's
  `bundles` and, when it arrives synced from another device, shows it as "No disponible en este aparato" without
  installing it.
- Changing `devices` asks for no new consent.
- `devices` needs apiVersion 42. A game that stays on 41 puts it in `"enhancements": { "42": { "devices": [...] } }`
  ([enhancements](enhancements.md)): a Kino before 42 ignores it and shows the game everywhere.
  `node sdk/init.mjs my-game --kind game --devices tv` writes it for you, and `validate.mjs` warns when `devices` sits at
  the top level of a manifest below apiVersion 42.

## How Kino loads the page, offline { #loading }

**At install and at each update**, Kino downloads every declared file from the same place the `kino-plugin.json` came
from, and checks the exact `bytes` and `sha256`. Anything missing or different refuses the install (a game with a missing
file is broken, so there is no "install without it"). Files live in the plugin's own folder; an update replaces them and removing the plugin deletes them. A game that is open while its update lands keeps reading the version it opened with until it closes; the next open is the new one (Kino 1.1.2). Kino streams every file to storage as it downloads, so a big file costs disk, not
memory. Chapters are not part of the install: they download later ([below](#packs)).

The install sheet shows one neutral line ("Trae un juego o página propia (sin internet), N MB"). A page reaches nothing,
so there is **no approval** and no red line for it.

**When the game opens:**

1. Kino needs **Android System WebView 124 or newer** (the contract calls it `manifest.screen.web.minWebView`): the only
   version the network wall was measured on. On an older WebView, or one whose version Kino can't read, the game never
   opens and Kino's card tells the person to update "Android System WebView". Phones and TVs with Play update it on their
   own.
2. Kino opens the WebView full screen (system bars hidden, the screen stays on while the game is open), with its loading
   screen on top. The game fades in from Kino.
3. The page is served from a private origin (`https://<hash>.game.kino.invalid/`), and only the **exact paths you
   declared** are answered; everything else is a 403 or a 404. Relative paths work as on any web page:
   `fetch("sprites/hero.json")` from `game/main.js` reads `game/sprites/hero.json`.
4. Kino injects the `kino` object before your scripts run, only on the plugin's own page. The object is frozen.
5. Kino serves each file with the content type of its extension. `.xml` (a BMFont descriptor, for example) is served as
   `text/plain`, so read it with `fetch(...).then((r) => r.text())`. `.data`, `.wad` and `.pck` are served as opaque
   bytes (`application/octet-stream`, never sniffed): read them with `fetch(...).then((r) => r.arrayBuffer())`. The 3D
   data types are in [3D](games-canvas.md#three-d).
6. Once your assets loaded, call `kino.app.ready()` and Kino hides its loading screen. If you don't, it hides by itself
   after 10 s. The kit's `loadAssets` calls it for you.

**While it plays:** Back never reaches the page: it opens Kino's own pause overlay (*Seguir* / *Salir*), so nobody can get
stuck in a game, whatever the page does. Kino also pauses the game when the app goes to the background or the window
loses focus. Page errors and `console` errors go to the plugin's log with its id. Leaving the screen destroys the WebView:
nothing runs in the background. The details are in [Lifecycle](games-canvas.md#lifecycle).

### Play while offline { #offline-play }

A plugin with `screen.web.offline: true` is offered from Kino's offline notice ("Play while you're offline"), on the TV
and on the phone: one game opens directly, several show a small themed picker. For that to be honest, an offline game
must not need anything from the network or from the plugin's JavaScript: keep every asset in its files and every record
in `kino.storage` (it syncs when the connection returns). When the connection comes back during play nothing interrupts
the game; a small toast tells the person.

## Downloadable chapters (`packs`) { #packs }

A chapter (a pack) is a set of files the game does not need at install (a world, a chapter, a music album): Kino
downloads it when the page asks, or right after install when the author says so, and serves it to the page at
`/packs/<id>/<path>` only once the **whole** chapter is downloaded and verified (`bytes` and `sha256` of every file).

- On the repository a chapter's files live under `packs/<id>/` next to `kino-plugin.json`. `npm run build` turns every
  folder `packs/<id>/` into a chapter (keeping the `id`, `title` and `prefetch` you wrote in the manifest; a new folder
  gets `{ "es": id, "en": id }` and `"none"`). They download from the plugin's address at its current head (or at the ref
  the person installed it from, when they pinned one), like an update.
- Limits: 32 chapters, 64,000,000 bytes per chapter, 512,000,000 bytes in all; each file with the same extensions and the
  same 64,000,000 bytes as a game file; a chapter has at least one file.
- `prefetch`: `none` (default: only when the page asks), `wifi` (Kino queues it right after install or update, and that
  prefetch runs only on an unmetered network, whatever the chapter's size) or `always` (queued right after install or
  update, under the network rule below).
- **The network rule**, counted per game: when the declared bytes of all its chapters add up to under 32,000,000, they
  download on Wi-Fi or mobile data without asking. At 32,000,000 or more, every chapter of the game waits for Wi-Fi while
  the plugin's **Solo con Wi-Fi** switch is on (its default); the switch shows in the plugin's settings for any game whose
  chapters total 32,000,000 bytes or more, and turning it off lets them use mobile data.
- A network error is retried up to 5 times; a missing, changed or oversize file fails the chapter (`failed`, and the page
  may ask again). Removing the plugin deletes its chapters.
- The page drives them with [`kino.packs`](games-canvas.md#kino-packs); the kit's `awaitPack`, `packProgress` and
  `loadPackAssets` wrap it.

## Signing (v2) { #signing }

A [signed plugin](signed.md) that declares `screen.web` signs `kino-signed-entry:v2`: the usual text plus one digest
(sha256) over the resolved file list sorted by `path` (each as `path\nbytes\nsha256\n`): the game files, plus every
chapter file as `packs/<id>/<path>`, taken from the manifest or from the index alike (with an index, the digest covers the
list it holds, exactly as an inline list). Kino accepts only v2 for such a plugin (a v1 signature is refused) and only v1
for the rest.

- The digest covers the file list (paths, sizes, hashes), not `entry`, `orientation` or `offline`, just as v1 does not
  cover the rest of the manifest.
- Sign again after changing any web or chapter file, the script or the version: `npm run sign` (the scaffold's script,
  which is `node sdk/game/build-files.mjs . --sign kino-author-key.pem --repo your-user/your-repo`; change
  `your-user/your-repo` in `package.json` to your repository).
- Make the key with `node sdk/seal.mjs --keygen`. Everything else about signing is in [Signed plugins](signed.md).
  Unsigned plugins stay unsigned, exactly as their JavaScript is.

## Plugin file, backup and restore { #plugin-file }

A game installs from its address like any plugin. A [plugin file](plugin-files.md) (`.kinoplugin`, the file Kino exports
a plugin to and installs it from) carries the game's files (up to 128,000,000 bytes beyond the file's usual cap) but
**not its chapters**: a game installed from a file has no address to download them from, so its chapters report
`failed`. A backup does not carry the game's files: restoring one reinstalls the game from its address (its
`kino.storage` follows the backup's usual rules, as for any plugin).

## Testing on a device: developer mode { #developer-mode }

The kit runs your `plugin.js` under Node, but a web page is tested in Kino itself. Since Kino 1.1.0 you push it from your
computer over adb, without publishing a release or opening a file by hand, and it works with the normal (release) Kino.
The usual way to test a plugin is in [Test locally](test-locally.md).

1. **Turn on adb debugging** on the device: Android's developer options ▸ *USB debugging* (and plug it in), or *Wireless
   debugging* (`adb pair` then `adb connect <ip>:<port>`). `adb devices` must list it. On a TV box: developer options ▸
   *Network debugging*, then `adb connect <ip>:5555`.
2. **Turn on the switch in Kino**: Ajustes ▸ *Ajustes de todos los perfiles* ▸ Plugins ▸ **Modo desarrollador de
   plugins** (*Plugin developer mode*). It is off by default, it is this device's only (never synced nor restored from a
   backup), and while it is on, Kino shows a small **DEV** chip on every screen.
3. **Push**, from the plugin's folder (with `sdk/` copied in, as always):

    ```
    npm run push                   # the game and bundle templates have it; otherwise: node sdk/dev.mjs push
    npm run push -- --watch        # pushes again every time you save (npm needs the -- before the kit's options)
    node sdk/dev.mjs push my-game --device R58M123 --watch
    ```

    | Option | What it does |
    | --- | --- |
    | `--device <serial>` | The device of `adb devices` to push to (needed when more than one is connected). |
    | `--watch` | Watches the folder (not `node_modules/`, `.git/` or `packs/`) and pushes again 0.4 s after the last save that changed a file's content (Node 20 or later). |
    | `--package <id>` / `--play` | The Kino to push to: the community APK by default, `--play` for the Play Store build. |
    | `--dest app` / `--dest download` | Where the file goes: Kino's own folder (`/sdcard/Android/data/<package>/files/kino-dev/`, the default, readable with no permission) or `/sdcard/Download/kino-dev/` (Kino reads it only where Android lets it: "All files access" on Android 11 and later). |
    | `--build "<command>"` | Runs a command first, every push. |
    | `--adb <path>` | The adb to use (or the `ADB` variable); `adb` from the `PATH` otherwise. |

    The kit packs the plugin into a `.kinoplugin` with exactly the files Kino's own export holds (the manifest, its entry,
    its icons and, for a game, `kino-files.json` and every file under `game/`; never `packs/`), after refreshing the file
    list as `npm run build` does. It copies it to the device with `adb push`, asks Kino to install it (sending the file's
    sha256 along), and prints Kino's answer:

    | Answer | What it means |
    | --- | --- |
    | `installed: <id> <version>` | Installed. If the plugin's game is open, it reloads in place: it starts over with the new files and keeps its `localStorage` and `kino.storage`. |
    | `needs consent on the device: <id> <version>` | Kino opened Plugins with the normal consent sheet: tap **Instalar** on the device. Nothing was installed yet. |
    | `refused: <why>` | The same refusals as opening a `.kinoplugin` (an invalid manifest, a file the manifest does not name, an id that belongs to someone else...), a file outside the two folders above, or a file whose sha256 is not the one sent. |
    | `devmode off` | The switch is off on the device: nothing was read. |

    On `refused` and `devmode off` the kit deletes the copy it pushed, so nothing is left in the folder.

4. **Read your logs** while it runs: `adb logcat -s KinoPlugin/<id> KinoDev` (your `kino.log` lines, which a pushed
   plugin always writes under its own tag, a pushed game's page errors with their message, cut at 300 characters, and the
   pushes' answers).

**When Kino asks.** The first push of a plugin id always shows the consent sheet on the device, as does a push over a
plugin with that id that developer mode did not install (one from a store, a repository or a file you opened). After that,
a push that asks for nothing new installs without asking, like an approved update; one that asks for anything new (a host,
a permission, a capability...) shows the sheet again. A plugin installed this way is a **local plugin** marked **DEV** in
Plugins: it has no address, never checks for updates and stays on this device only. Signatures are not checked on a push:
publish and install from your repository to test signing.

**Security.** Kino's receiver is protected by Android's `DUMP` permission, so a push can come only from adb. Even then, the
switch must be on, the first push of an id and anything new ask on the device, and Kino installs only a file from the two
folders above whose sha256 is the one the kit sent with the push (the file is deleted once read). Turn it off when you are
done.

## The engine check (`sdk/game/check`) { #engine-check }

The kit ships a developer plugin that **exercises every feature of the web canvas and the game kit** on a real device:
`sdk/game/check` (id `kino-dev-enginecheck`, "Prueba del motor" / "Engine check"; not for the store). It is the quickest
way to see how your TV or phone behaves before you write your game:

```
cd sdk/game/check
# once: copy sdk/ (without sdk/test/) and contract.json into this folder
node make-model.mjs    # writes game/assets/model.glb for the 3D tile (no third-party asset)
npm run build          # lists game/ with sizes and hashes
node sdk/validate.mjs .
node sdk/dev.mjs push  # install it on the device in plugin developer mode
```

It opens a grid of tiles, each one a check: Input, Sprites, Perspective, Isometric, World, Touch, Menu, Motion, Scaling,
Sound, Records, Room, Haptics, **Network** and **Network 2**, plus tiles for the rest of the kit and **3D (three.js)**.

- **Network** and **Network 2** try to leave the page by every known path (`fetch`, `XMLHttpRequest`, `WebSocket`,
  `RTCPeerConnection`, a remote image, a service worker, remote CSS, `fetch` and `WebSocket` inside a Worker, frames,
  `<object>` / `<embed>`, an XHR document, `document.write`, speculation rules...). Each line says **blocked** in green or
  **REACHED** in red; on a sound device everything is blocked. See [the network wall](games-limits.md#network-wall).
- `game/probe/` holds markup Kino must refuse with 403 (link tags, frames, `srcdoc`, XML entities, `xml-stylesheet`, an
  ESC byte); the Network 2 tile fetches each file. `node sdk/validate.mjs .` lists exactly those 13 files and nothing
  else: any other ✗ line is a real problem. A real game has none of them.
- **3D (three.js)**: three.js r185 vendored in `game/lib/` (MIT, with its `LICENSE.txt`), loaded through an import map in
  `game/index.html`, showing a glTF model made by `make-model.mjs`.
- The Script tile uses its `plugin.js`'s `web_hello`, which answers and also posts a message back with `kino.web.post`.

The check's manifest declares `"capabilities": ["screen", "room"]` (the Room tile opens real rooms), so it also declares
`hosts`.

## The kit's tests { #kit-tests }

The game kit has its own Node tests, from the folder that holds `sdk/`:

```
node --test sdk/test/game-*.test.mjs
```

The rest of the kit's run with `node --test sdk/test/kit.test.mjs` ([Test locally](test-locally.md)).

## Next { #next }

- [The canvas and the game kit](games-canvas.md): the whole `kino` bridge and every kit module.
- [Limits, network, rooms and publishing](games-limits.md): the numbers, the network wall, rooms and how to publish.
- [Tools and MCP servers](games-tools.md): editors, how each file gets into the kit and the MCP servers for making games with AI.
