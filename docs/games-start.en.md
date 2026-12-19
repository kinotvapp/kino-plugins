# Kino Games { #kino-juegos }

!!! note "Available with Kino 1.1.0"
    Under the hood, Kino Games is the manifest's `screen.web` property (apiVersion 41). A Kino older than 1.1.0 refuses the
    plugin with "Este plugin necesita una versión más nueva de Kino".

**Make a game people play inside Kino: on the TV with the remote and on the phone with a finger.** A Kino Games plugin
ships its own HTML page (a `<canvas>`, WebGL, an engine compiled to WebAssembly, its sprites and its sounds) and Kino opens
it **full screen and offline**. You bring the game; Kino brings the loading screen, the pause menu, saving synced across
the person's devices, sound, haptics and rooms to play with friends. The game kit, free and with no dependencies, solves
the usual parts: the loop, input, sprites, physics, maps, menus and sound.

<div class="grid cards" markdown>

-   :material-rocket-launch:{ .lg .middle } **Your first game**

    ---

    A template that is already a game, in five minutes: `node sdk/init.mjs my-game --kind game`. The manifest, how Kino
    loads the page and downloadable chapters.

    [:octicons-arrow-right-24: Your first game and the manifest](games.md#first-game)

-   :material-gamepad-variant:{ .lg .middle } **The canvas and the game kit**

    ---

    The page's `kino` object (input, saving, sound, haptics, motion) and every kit module: sprites, physics, Tiled maps,
    menus, particles, 3D and WebAssembly.

    [:octicons-arrow-right-24: Canvas and the game kit](games-canvas.md)

-   :material-palette-outline:{ .lg .middle } **Tools and MCP servers**

    ---

    What to draw sprites, build levels and make 3D models with, how each file gets into the kit, and the MCP servers that
    give those tools to your AI assistant.

    [:octicons-arrow-right-24: Tools and MCP servers](games-tools.md)

-   :material-shield-lock-outline:{ .lg .middle } **Limits and rules**

    ---

    Every number, the rules for the page, the network wall (the page has no internet) and rooms.

    [:octicons-arrow-right-24: Limits, the network wall and rooms](games-limits.md)

-   :material-cellphone-arrow-down:{ .lg .middle } **Test on your device**

    ---

    From installing Node to `npm run push -- --watch` running: every time you save, the game reloads on your TV or phone.

    [:octicons-arrow-right-24: Developer mode, step by step](dev-mode.md#step-by-step)

-   :material-upload-outline:{ .lg .middle } **Publish**

    ---

    A public GitHub repository, the review list before publishing and the store's **Juegos** list.

    [:octicons-arrow-right-24: Publishing a game](games-limits.md#publish)

</div>

## What you CAN do { #can }

| You can | How | Read |
| --- | --- | --- |
| Draw with a 2D `<canvas>`, the DOM, **WebGL** and **WebAssembly**, at the display's frame rate | It is an ordinary web page, in the device's WebView | [What a game plugin is](games.md#what) |
| Make **3D** with three.js, Babylon or PlayCanvas, and ship `glb` models, `gltf` + `bin`, `ktx2` textures and `hdr` environments | You copy the library into `game/` (no CDN) and load it with an import map | [3D](games-canvas.md#three-d) |
| Port a **compiled engine** (Emscripten, Godot's web export, a Doom) | A `.wasm` and its `.data` / `.wad` / `.pck` of up to 64 MB each, built **without threads** | [WebAssembly engines](games-canvas.md#wasm) |
| Play with the **remote**, a keyboard, a **Bluetooth gamepad**, **touch**, the mouse and the wheel | `kino.input`: one event shape for all of them; the kit adds a virtual joystick and on-screen buttons | [Input](games-canvas.md#input), [Touch](games-canvas.md#touch) |
| Use the **gyroscope**, the accelerometer and tilt | `kino.motion`, and the kit's `tilt()` / `shake()` | [`kino.motion`](games-canvas.md#kino-motion) |
| **Vibrate** the phone or the gamepad | `kino.haptics.vibrate` | [Haptics](games-canvas.md#haptics) |
| Play **music, effects and cutscene videos** | `ogg`, `mp3`, `wav`, `m4a`; `mp4` and `webm` videos; the kit's `sound()`, `audio()` and `cutscene()` | [Sound](games-canvas.md#audio), [Music and videos](games-canvas.md#sound) |
| **Save** games, high scores and achievements, **synced** across the person's devices | `kino.storage` (256 KiB per plugin); `localStorage` works too and syncs | [Saving](games-canvas.md#kino-storage) |
| Play **offline**, from Kino's no-connection notice | `screen.web.offline: true` | [Play while offline](games.md#offline-play) |
| Download **chapters** after installing (worlds, music) | `packs`: up to 32, 64 MB each, 512 MB in all | [Downloadable chapters](games.md#packs) |
| Play **with friends** for scores or in turns | Rooms: the host shows words and an 8 to 12 digit code the other person types | [Rooms and multiplayer](games-limits.md#rooms) |
| Bring **data from the internet** (your own leaderboard, an AI) | Your `plugin.js` fetches it from its approved hosts and the page asks it with `kino.script` | [`kino.script`](games-canvas.md#kino-script) |
| Show a **picture from the internet** or a photo the person picks | `kino.image.load` (Kino fetches it for the page) and `kino.image.pick` | [`kino.image`](games-canvas.md#kino-image) |
| Use **other plugins'** data and open Kino's pages | `kino.plugins` (the protocol's doors) and `kino.app.go` | [`kino.plugins`](games-canvas.md#kino-plugins), [`kino.app.go`](games-canvas.md#app-go) |
| Ask for **text** with Kino's keyboard | `kino.app.prompt` | [`kino.app.prompt`](games-canvas.md#app-prompt) |
| Lock the **orientation** on a phone, or leave it free | `screen.web.orientation` and `kino.app.setOrientation` | [Orientation](games-canvas.md#orientation) |
| Decide whether the game shows **only on the TV**, **only on phones** or on both | `devices` (apiVersion 42) | [Choosing platforms](games.md#devices) |
| **Sign** the game as its author | The v2 signature covers the file list | [Signing (v2)](games.md#signing) |
| Use the whole **game kit**, or ignore it and bring Phaser, PixiJS or your own code | Dependency-free ES modules, MIT, copied into `game/kit/` | [The game kit](games-canvas.md#kit) |

## What you CANNOT do, and why { #cannot }

| You cannot | Why | Do this instead |
| --- | --- | --- |
| Make network requests from the page (`fetch`, `XMLHttpRequest` or `WebSocket` to any other address, `RTCPeerConnection`, service workers), **not even to the hosts the plugin declares** | Kino has no server of its own and a fixed list of hosts; a web page can do far more than the plugin engine, so it lives behind a **network wall** | Ask your `plugin.js` with [`kino.script`](games-canvas.md#kino-script); pictures, with [`kino.image.load`](games-canvas.md#kino-image) |
| Load libraries, fonts or CSS from a **CDN** or another site | Same reason: anything from another host fails | Copy every file into `game/` and declare it with `npm run build` |
| Use frames, objects or embeds (`<iframe>`, `<frame>`, `<object>`, `<embed>`), `XMLHttpRequest` documents or `document.write` | The page is one document: Kino answers 403 to markup with those tags and those calls throw | The canvas, DOM layers and scenes; `DOMParser` over the text |
| Use `<link>` elements, inline handlers (`onclick="..."`) or `javascript:` URLs | The page's policy: a `<link>` gets a 403 and the rest never runs | `<style>` or `@import`, `addEventListener` ([page rules](games-limits.md#page-rules)) |
| Go over **64 MB a file**, **128 MB in all** or **200 files** | Those are the contract's caps; Kino downloads and checks every file at install | What the game does not need at first goes into [chapters](games.md#packs) |
| Open the game on an **Android System WebView older than 124** | That is the version the network wall was measured on | Kino asks the person to update "Android System WebView" |
| **Join a room without the person typing the code** | A game's rooms can bring strangers together: the code comes from the person, in Kino's dialog, and the page never sees it | `kino.room.join({ words })`: Kino asks for the code ([the three rules](games-limits.md#room-code)) |
| Play **in real time** over the internet, or keep a leaderboard that lasts | A room is a short-lived mailbox hosted on one person's device, polled about once a second | Scores, turn-based challenges, or a service of yours through `plugin.js` ([other ways](games-limits.md#multiplayer)) |
| Catch the **Back** button | Back always belongs to Kino: it opens its pause menu, so nobody gets stuck in a game | Pause on `kino.app.onPause` (the kit's `loop()` does it for you) |
| Use the camera, the microphone, location, cookies, pop-ups or downloads | The page has none of those doors | Save in `kino.storage` |
| Use WebAssembly threads (`SharedArrayBuffer`, `-pthread`) | They need cross-origin isolation, which the page does not have | Build without threads |
| Declare `storageLarge` in a game | It turns saving into a device-only store: saves **stop syncing** | Do not declare it (`validate.mjs` warns) |
| Use the browser's Gamepad API or `requestPointerLock` | Android's WebView has no Gamepad API; Kino does the mouse capture | `kino.input` and `kino.input.capturePointer` |
| Load XML Tiled maps (`.tmx`), isometric or hexagonal maps with the kit | `loadTiled` reads only orthogonal JSON maps | Export an orthogonal `.tmj` (or `.json`) ([Tiled maps](games-canvas.md#tiled)) |

## The recommended path: from zero to a published game { #path }

1. **Set up your computer and your device.** Node.js 20 or newer, adb, and **Plugin developer mode** switched on in Kino.
   Every step: [developer mode, step by step](dev-mode.md#step-by-step).
2. **Get the kit** ([where the `sdk/` comes from](first-plugin.md#get-the-sdk)) and **create the game from the
   template**, never from a blank file:

    ```
    node sdk/init.mjs my-game --kind game --id my-game --name "My game"
    cd my-game
    # once: copy sdk/ (without sdk/test/) and contract.json into this folder
    ```

    `--with rigid`, `--with raycast` or `--with rigid,raycast` add the opt-in modules, and `--devices tv` (or `phone`)
    picks the platforms ([Your first game](games.md#first-game)).

3. **Keep it running on your device** while you write, from the game's folder:

    ```
    npm run push -- --watch        # or: node sdk/dev.mjs push --watch
    ```

    The first push asks for consent on the device; after that, every save reloads the game right there.
4. **Try it on a real TV box**: run the [engine check](games.md#engine-check) (`sdk/game/check`) once; it exercises every
   feature of the canvas and the kit and shows the network wall in green.
5. **Write the game** with the [kit](games-canvas.md#kit): replace `game/main.js`, put your art in `game/sprites/` and
   your maps and models next to it. The tools and MCP servers that help are in [Tools and MCP servers](games-tools.md).
6. **Check before every commit**: `npm run build` (or `npm run sign` if you sign) after **any** change in `game/`, and
   `node sdk/validate.mjs .` with no problems.
7. **Publish**: a public GitHub repository, a higher `version` on every update, and the
   [before-publishing list](games-limits.md#review). To show in the store, [Get listed in Kino](listed.md).

!!! tip "With an AI assistant?"
    The [SDK MCP server](mcp.md) creates the game, validates it and installs it on your device (`kino_push`), and the MCP
    servers in [Tools and MCP servers](games-tools.md#mcp) draw sprites, build levels and find 3D models. There is a
    ready-to-copy prompt in [Build a plugin with AI](ai.md#game-prompt).

## Kino Games or an ordinary screen? { #or-screen }

If yours is a list, a form, a catalog or a chat, a [screen](screens.md) (apiVersion 14) is better: Kino draws it with its
theme and its focus. Kino Games is for what draws at 60 frames a second: action, animation, 3D, a ported engine. The full
comparison: [`screen.web` or the usual screen](games.md#web-or-screen).
