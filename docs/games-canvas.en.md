# The web canvas and the game kit { #games-canvas }

!!! note "Available with Kino 1.1.0"
    Everything on this page is apiVersion 41 (Kino 1.1.0). Start with [Kino Games](games-start.md) if you have no game
    yet; the numbers and what the page can't do are in [Limits, network, rooms and publishing](games-limits.md).

This page has two parts: **the bridge**, the `kino` object Kino puts inside your page, with every call and its types; and
**the game kit**, an optional library of ES modules for the usual work (the loop, input, sprites, the screen, physics,
menus, sound...).

## The bridge: `kino` inside the page { #bridge }

Kino injects a `kino` object before your scripts run, only on the plugin's own page. Every call that can fail or wait
returns a **Promise**; the object is frozen. Every **listener registration returns an unsubscribe function**:

```js
const off = kino.input.on((e) => console.log(e));   // off() stops it
```

| Part | What for |
| --- | --- |
| [`kino.device`](#kino-device) | TV or phone, size, density, safe area, language, reduced motion, theme colours. |
| [`kino.app`](#kino-app) | Ready, pause and resume, audio focus, exit, orientation, open one of Kino's pages, ask for text. |
| [`kino.input`](#input) | Keys, taps, swipes, mouse, wheel; cursor and pointer capture. |
| [`kino.storage`](#kino-storage) | Saving, synced between the person's devices. |
| [`kino.haptics`](#haptics) | The phone's or the controller's vibration. |
| [`kino.motion`](#kino-motion) | Gyroscope, accelerometer and tilt. |
| [`kino.image`](#kino-image) | A picture from the Internet that Kino fetches, or a photo the person picks. |
| [`kino.packs`](#kino-packs) | Downloadable chapters. |
| [`kino.plugins`](#kino-plugins) | Other plugins' doors (the [plugin protocol](protocol.md)). |
| [`kino.script`](#kino-script) | Ask your plugin's own `plugin.js` for anything else. |
| [`kino.room`](games-limits.md#rooms) | Rooms over the Internet between friends. |

### TypeScript types { #types }

The kit's `kino.d.ts` declares the page's `kino` in `namespace KinoWebPage` (the plugin engine's is a different object).
In the page's script:

```js
/** @type {KinoWebPage.Kino} */ const kino = window.kino;
```

or, in TypeScript, `declare const kino: KinoWebPage.Kino;`. Do not load both declarations in one project.

### Errors { #errors }

A call rejects with an `Error` whose `.code` is one of: `bad_args`, `bad_request` (a malformed or too deeply nested
request, or bad room options), `invalid_request` (a bad storage key or `ttlMs`), `unknown_op`, `unsupported`,
`rate_limited`, `too_large`, `busy`, `needs_press` (a call that only runs right after the person's own press),
`unknown_pack`, `internal` (a fault on Kino's side), `not_found`, `timeout`, `failed` (the last three from
[`kino.script`](#kino-script)), the picture codes of [`kino.image`](#kino-image), a door code
([`kino.plugins`](#kino-plugins)) or a room code ([rooms](games-limits.md#rooms)).

Any call rejects `rate_limited` at once while 64 requests (or 16 MiB of them) still wait for Kino's answer.

### The person's press { #press }

A few calls act for the person, so they run only **within 2 s of the person's own input on the page** (a key, a tap, a
click; never a move) and **one press is good for one of them**: `kino.app.go`, `kino.image.pick`, `kino.room.open` and
`join`, and a `kino.script.call` that runs as the person's action. Doors (`kino.plugins`) count as the person's action in
that window too but do not use the press up. Outside the window those calls reject `needs_press`.

## `kino.device` { #kino-device }

A plain object, refreshed in place when it changes (turning the phone, resizing, the safe area):

```js
kino.device.kind;           // "tv" | "phone"
kino.device.orientation;    // "landscape" | "portrait"
kino.device.width;          // CSS px
kino.device.height;
kino.device.dpr;            // device pixels per CSS px
kino.device.safeArea;       // { top, right, bottom, left } in CSS px: notch, rounded corners, gesture bar
kino.device.lang;           // "es" | "en"
kino.device.reducedMotion;  // true when the person asked for less motion
kino.device.theme;          // Kino's theme tokens as "#AARRGGBB" strings: accent, onAccent, surface, textPrimary, outline, focus, onFocus ...
const off = kino.device.onChange((d) => { /* rotation or resize: draw again */ });
```

Kino does **not** pause or restart the game when the phone turns: the same page stays alive and gets the change.

## `kino.app` { #kino-app }

```js
await kino.app.ready();                 // hide Kino's loading screen; call it once your assets loaded (automatic after 10 s)
const offPause = kino.app.onPause(() => {});    // Kino paused the game: stop your loop and your sounds
const offResume = kino.app.onResume(() => {});
const offFocus = kino.app.onAudioFocus((e) => {});  // e.focus is "loss" | "transient" | "duck" | "gain"
await kino.app.exit();                  // leave the game, back to where it opened from
const ok = await kino.app.setOrientation("landscape");  // "any" | "landscape" | "portrait"; true on a phone, false on a TV
await kino.app.go({ titleByIds: { tmdb: 10378, kind: "movie" } }); // one of Kino's pages, right after the person's press
const name = await kino.app.prompt({ title: "Your name", maxLength: 12 }); // Kino's own keyboard dialog: the text, or null
```

| Call | Resolves with | Notes |
| --- | --- | --- |
| `ready()` | `Promise<void>` | Hides Kino's loading screen (by itself after 10 s). |
| `exit()` | `Promise<void>` | Leaves the game, back to where it opened from. |
| `setOrientation(value)` | `Promise<boolean>` | `"any"`, `"landscape"` or `"portrait"`. `true` on a phone, `false` on a TV. An unknown value rejects `bad_args`. |
| `go(shape)` | `Promise<true>` | One of Kino's pages ([below](#app-go)). |
| `prompt(options?)` | `Promise<string \| null>` | Kino's text dialog ([below](#app-prompt)). |
| `onPause(cb)`, `onResume(cb)` | an unsubscribe function | [Lifecycle](#lifecycle). |
| `onAudioFocus(cb)` | an unsubscribe function | `e.focus`: `"loss"`, `"transient"`, `"duck"` or `"gain"` ([sound](#audio)). |

### `kino.app.go`: open one of Kino's pages { #app-go }

`go(shape)` takes exactly one of the screen protocol's go shapes, read by the same rules as a
[screen's `go`](screens.md#go): `titleByIds` (Kino's title page), `episode` (a chapter of another plugin's series),
`plugin` (another plugin's screen or search: `{ repo, route?, args?, query? }`), `search` (`{ q?, scope? }`, no other
key), `url` and `installPlugin` (Kino's own install sheet for a plugin, for example the provider of a door the game uses).

- It runs only within 2 s of the person's own press (`needs_press` otherwise), and **one press opens one page**: the next
  `go` needs a new press.
- A bad shape, an unknown key or a `plugin` that names this game's own plugin rejects with `bad_args`.
- It resolves `true` when Kino **accepted** the request. Kino may still refuse it afterwards (the 18+ lock, a plugin that
  is not installed, an address Kino will not open) and then tells the person with its own message; the page is not told
  why.
- The game pauses (`onPause`) while the person is on that page, and when they come back Kino shows its pause overlay: the
  game resumes on *Seguir*.

```js
kino.input.on((e) => {
  if (e.type === "down" && e.key === "start" && missingChat)
    kino.app.go({ installPlugin: { repo: "owner/kino-plugin-chat" } }).catch(() => {});   // needs_press, bad_args...
});
```

### `kino.app.prompt`: text from Kino's keyboard { #app-prompt }

`prompt({ title?, hint?, initial?, maxLength?, kind? })` shows Kino's own text dialog (the TV's keyboard, the phone's, or
a physical one) while the game pauses, and resolves with the text (cut to `maxLength`) or `null` when the person cancels.

- `title` and `hint`: at most 80 characters each; `maxLength`: 1 to 200 (default 200); `initial`: at most `maxLength`;
  `kind`: `"text"` (default), `"number"` or `"code"`. Anything else rejects with `bad_args`.
- One at a time: a second `prompt` while one shows rejects with `busy`.
- **After a cancel, the next `prompt` needs a fresh press** (`needs_press` until the person presses something on the
  page), so a game that asks again on `null` can never keep Back from reaching Kino's pause overlay.
- The kit's [`textField`](#ui) widget opens it on OK or a tap.

## Saving: `kino.storage` and `localStorage` { #kino-storage }

The same store, limits and semantics as the plugin engine's [`kino.storage`](kino-api.md#storage) (256 KiB per plugin,
**synced** between the person's devices). The plugin's own JavaScript and the page share the records.

```js
await kino.storage.set("best", "42");
await kino.storage.set("daily", "seen", { ttlMs: 24 * 60 * 60 * 1000 }); // expires; 1 to 2,592,000,000 ms
const best = await kino.storage.get("best");   // string | null
await kino.storage.remove("daily");
const keys = await kino.storage.keys();        // string[]
```

- Over the cap the call rejects with `code: "too_large"`. Values are strings: use `JSON.stringify` for objects. `get`
  answers `null` for a missing or expired key.
- `localStorage` and `sessionStorage` also work, because many HTML5 games call them unguarded: `sessionStorage` lives in
  memory, and `localStorage` is backed by `kino.storage` (under a prefix), so it persists and **syncs** like any record.
  Over the cap a `localStorage` write only shows as a `console.warn`; `kino.storage` is the call that tells you. Prefer
  `kino.storage` in new code.
- The page has no cookies.
- The kit keeps its own things there: records ([`records`](#sound)), achievements ([`achievements`](#achievements)),
  the sound's volumes and mute.
- With `storageLarge` the store becomes device-only and **stops syncing**: do not declare it in a game
  ([the manifest](games.md#manifest)).

## `kino.image` { #kino-image }

The page still has **no network**: Kino fetches the picture for it, or the person picks one, and serves it on the page's
own origin, so the answer's `url` works in `<img>`, `drawImage` and the kit's `Sheet`.

```js
const img = await kino.image.load("https://cdn.example.com/art/hero.png", { maxBytes: 2_000_000 });
// { id: "3f9c0a1b2c3d4e5f", url: "/_kino/img/3f9c0a1b2c3d4e5f", width: 512, height: 512 }
const pic = await kino.image.pick();     // the system photo picker; only right after the person's own press
```

- `load(url, { maxBytes? })`: **https** only, through the plugin's own `kino.fetch` rules (the hosts it declares and the
  person approved, never the home network, every redirect checked; a game with `"hosts": []` can reach none) plus Kino's
  TMDB images (`image.tmdb.org`). `maxBytes` 1 to 8,000,000 (the default).
- `pick()`: Android's photo picker, no permission, one picture. It only opens right after the person's own press
  (`needs_press` otherwise, and one press opens one picker); a TV box without a picker answers `unsupported`. The picture
  never leaves the device: Kino decodes it (HEIC too, from Android 9), turns it upright, shrinks it to 4096 px on its
  longest side and writes it again as a JPEG (PNG when it has transparency), so it reaches the page **without its
  metadata** (no GPS, no camera, no date).
- Every picture: PNG, JPEG, WebP or GIF by its first bytes (an SVG or a page is `not_image`), at most 8,000,000 bytes and
  4096 px on each side (`too_large`). It stays in memory for this session only (a quarter of Kino's memory, at most 48 MB;
  least recently used out) under an unguessable id (16 hex characters), and is gone when the game closes.
- At most 16 loads waiting or running (`busy`) and 30 every 10 s (`rate_limited`): load your art once, never in `draw()`.
- Codes: `bad_args`, `needs_press`, `not_allowed` (not https, or a host the plugin may not reach), `too_large`,
  `not_image`, `failed`, `cancelled` (the person closed the picker, or the game paused), `unsupported`, `busy`,
  `rate_limited`.

| Type | Fields |
| --- | --- |
| `KinoImage` | `id` (16 lowercase hex characters), `url` (`"/_kino/img/<id>"`), `width`, `height` |

## `kino.motion` { #kino-motion }

The device's gyroscope, accelerometer and tilt, read natively (Android's WebView has no reliable motion events) and
already turned to the screen's rotation: x right, y up.

```js
kino.motion.available;                                   // { gyro, accel, tilt }: which sensors this device has
const kinds = await kino.motion.start({ rate: "game", kinds: ["tilt", "accel"] });   // the kinds actually started
const off = kino.motion.on((e) => {
  // e = { type: "motion", t, gyro?: { x, y, z } (rad/s), accel?: { x, y, z } (m/s², gravity included),
  //       tilt?: { pitch, roll, yaw } (degrees; roll > 0: right edge down, pitch > 0: top edge down) }
});
await kino.motion.stop();
```

- `start({ rate?, kinds? })`: `rate` `"game"` (60 Hz, the default) or `"ui"` (15 Hz); `kinds` any of `gyro`, `accel`,
  `tilt` (default all). A new `start` replaces the last one. It resolves with the kinds this device could start (`[]` on a
  device without those sensors); an unknown rate or kind rejects with `bad_args`.
- `on(fn)` gets at most one push per rate interval with the latest reading of each kind, and a last one when the device
  comes to rest. `t` is Kino's clock in ms.
- The sensors run only while the game plays: Kino stops them on pause, background and close, and starts them again on
  resume.
- The kit has [`tilt()` and `shake()`](#motion-input) on top of it.

## `kino.packs`: downloadable chapters { #kino-packs }

The page's side of [downloadable chapters](games.md#packs). A chapter's files answer at `/packs/<id>/<path>` only once its
state is `ready`.

```js
const all = await kino.packs.list();      // [{ id, title: { es, en }, bytes, state, progress }]
await kino.packs.download("world-2");     // queued now, the game waiting for it; { background: true }: no hurry
const off = kino.packs.on((e) => { /* { id, state, progress } on every change */ });
await kino.packs.cancel("world-2");       // stop a queued or running download
await kino.packs.remove("world-2");       // free the space; state back to "absent"
```

- `state`: `absent`, `queued`, `downloading`, `ready` or `failed`; `progress` 0 to 1; `bytes`, the declared total.
- A download follows the [network rule](games.md#packs): a game whose chapters total 32,000,000 bytes or more waits
  (`queued`) for Wi-Fi while the plugin's *Solo con Wi-Fi* switch is on.
- An id that is not shaped like a chapter id rejects with `bad_args`, an undeclared one with `unknown_pack`; a Kino
  without chapters answers `unsupported`.
- The kit: `awaitPack(id, { onProgress, download })` resolves once the chapter is ready (and asks for it when it is absent
  or failed; with `download: false` it only waits for a download someone else started); `packProgress({ id })` is a
  ready-made label and bar; `loadPackAssets({ pack, images, sheets, sounds })` is `loadAssets` with names relative to the
  chapter.

```js
import { awaitPack, packProgress, loadPackAssets } from "./kit/index.mjs";

const bar = packProgress({ id: "world-2" });               // a ui panel: draw it while you wait; bar.dispose() after
await awaitPack("world-2", { onProgress: (p) => {} });
const world2 = await loadPackAssets({ pack: "world-2", images: { tiles: "tiles.png" } });
```

## `kino.plugins`: other plugins' doors, and a dialogue box { #kino-plugins }

A game uses other plugins' **doors** exactly as any consumer of the [plugin protocol](protocol.md#consumer): it declares
`consumes` in its manifest (the person sees the line "Usa datos de &lt;provider&gt;" on its install sheet; the game keeps
`"hosts": []`), and Kino is the only middleman.

- `kino.plugins.call(alias, call, arg)`, `callAll(alias, call, arg, { only })` and `providers(alias)` take and answer
  what the plugin engine's do, with the same validation, limits (64 KB argument, 30 calls per door in any 10 s, 10 s per
  call) and error codes (`provider_missing`, `not_declared`, `bad_input`, `bad_output`, `rate_limited`, `timeout`,
  `provider_failed`; also `internal` for a bridge failure).
- A call made **within 2 s of the person's own input** is the person's action, so a provider may answer it with
  `kino.ai` (on the provider's quota); a later call still runs, as a non-action call. A door call does not use the press
  up (unlike `kino.app.go`).
- At most 4 door calls run at once per page: the next one rejects `rate_limited` (never queued). A reply that comes after
  the game closed or reloaded is dropped.
- To bring the provider along, list it in `bundles` (it installs on the same sheet, "También instala…"); to invite
  installing it later, send the person to Kino's own install sheet with
  `kino.app.go({ installPlugin: { repo: "owner/name" } })` right after their press.

A minimal game whose guard speaks with the lines of a `chat` door:

```json
{
  "id": "guard-chat-example",
  "name": "Guard chat (example web game)",
  "version": "1.0.0",
  "apiVersion": 41,
  "entry": "plugin.js",
  "hosts": [],
  "capabilities": ["screen"],
  "screen": {
    "label": "Guardia",
    "labelEn": "Guard",
    "web": { "entry": "game/index.html", "files": [{ "path": "game/index.html", "bytes": 1484, "sha256": "..." }] }
  },
  "consumes": { "chat": { "repo": "owner/kino-plugin-chat", "door": "chat", "calls": ["say"] } }
}
```

```js
// game/index.html (inline script)
kino.input.on((e) => {
  if (e.type !== "down" || e.key !== "ok") return;
  // Called right after the press: Kino tells the provider it is the person's action.
  kino.plugins.call("chat", "say", { character: "guard", text: "hello", lang: kino.device.lang })
    .then((r) => { line.textContent = r.text; })
    .catch((err) => {
      if (err.code === "provider_missing")
        kino.app.go({ installPlugin: { repo: "owner/kino-plugin-chat" } }).catch(() => {});   // the press still counts
    });
});
```

### The kit's dialogue box: `dialogue()` { #dialogue }

`dialogue()` is a classic RPG speech box: a typewriter reveal (characters per second, with a per-character sound hook),
OK / tap / click to finish the page and then turn it, word wrap and pages, the speaker's name, a blinking "more" mark,
choices inside the box (the [menu](#ui)'s focus, styles, skins, cursor sprite and sounds), bitmap fonts drawn
pixel-crisp, and `ask()`, which shows a thinking state while a door call is pending. It has no words of its own.

```js
import { dialogue, input, sound, t } from "./kit/index.mjs";

const sfx = sound({ blip: "sounds/blip.ogg" });
const box = dialogue({ speed: 40, lines: 3, style: { font, background: "rgba(0,0,0,0.85)" }, onChar: () => sfx.play("blip") });
// The box gets each event first; only what it does not take reaches the game's input state.
const keys = input({ auto: false });
kino.input.on((e) => { if (!box.handle(e)) keys.feed(e); });
// In your loop: box.update(dt); box.draw(ctx, viewW, viewH); and move the player only while !box.open.

async function talkToGuard() {           // call it from the person's press (OK next to the guard)
  const i = await box.choose(t({ es: "Guardia", en: "Guard" }), t({ es: "¿Qué quieres?", en: "What do you want?" }),
    [t({ es: "Pasar", en: "Go through" }), t({ es: "Nada", en: "Nothing" })], { cancel: true });
  if (i !== 0) return;
  try {
    // The guard's answer comes from the provider's door; "..." shows while it thinks.
    await box.ask(t({ es: "Guardia", en: "Guard" }), () =>
      kino.plugins.call("chat", "say", { character: "guard", text: "let me through", lang: kino.device.lang }));
  } catch (e) {
    if (e.code === "provider_missing") await box.say("", t({ es: "El guardia no dice nada.", en: "The guard says nothing." }));
  }
}
```

- `say(speaker, text)` resolves when the person dismisses the last page (`text` may be a list of pages).
- `choose(speaker, text, options, { cancel })` resolves with the chosen index (1 to 6 options; D-pad, tap, mouse hover and
  click, wheel; `b` gives `-1` only with `cancel: true`; Back is always Kino's).
- `ask(speaker, fn)` resolves with the answer's text (`fn` returns a string or `{ text }`) or rejects with `fn`'s error.
- A newer line replaces the one showing (its promise resolves `undefined`, `-1` or `null`). `box.open` says whether it is
  on screen: gate the game with it (`if (!box.open && keys.pressed("ok")) talkToGuard();`), or a press that turns the
  box's last page would also start the talk again.

## `kino.script`: everything else, through your own `plugin.js` { #kino-script }

The page has no network and no other API, but your plugin's entry script does: `plugin.js` runs in Kino's plugin engine
with **every capability the plugin declared and the person approved** (`kino.fetch` on your hosts, `kino.ai`,
`kino.identity`, `kino.notifications`, `kino.catalog`, doors to other plugins, `kino.tmdb`, jobs...), except
`kino.browser.page`: hidden pages are read only from `search`, `home`, `browse`, `episodes`, `details`, `section`,
`resolve` and `lyrics`, so a `web_` export gets `not_allowed`. The page asks it:

```js
// game/main.js (the page)
const r = await kino.script.call("talk", { npc: "Mago" });   // runs web_talk(arg, ctx) in plugin.js
const off = kino.script.on((msg) => showToast(msg.line));     // what plugin.js sends with kino.web.post
```

```js
// plugin.js (the script)
export async function web_talk(arg, ctx) {
  // ctx.action: the person pressed something on the page in the last 2 s. Only then may kino.ai ask.
  if (!ctx.action) return { text: null };
  const r = await kino.ai.ask({ prompt: `One short line, in Spanish, said by ${arg.npc}, a wizard in a pixel game.`, maxChars: 200 });
  return { text: r.ok ? r.text : null };
}

export async function web_scores() {
  // kino.fetch reaches only the hosts in your manifest.
  const res = await kino.fetch("https://scores.example.org/top.json");
  await kino.web.post({ line: "Scores updated" });   // to the open page; false when no page is open
  return res.json();
}
```

- `name` is 1 to 32 letters, digits or `_`; the export is `web_<name>` (the `web_` prefix is reserved for this). `arg`
  and the answer are JSON within the bridge's caps (an answer past them rejects `failed`).
- `ctx.action` is `true` only within 2,000 ms of the person's real input on the page (a key, a tap, a click; never a
  move), and one press makes one such call: the next call needs a new press (as `kino.app.go`). Then the call counts as
  the person's action, exactly like a `screenEvent` after a tap: `kino.ai`, opening or joining a room, `kino.identity`
  and the other APIs that need the person's own press work. Otherwise the call runs as a screen's timer tick, and they
  refuse.
- 20 s per call, at most 10 calls a second and 4 at once per page (`rate_limited`, never queued). The call rejects with
  `bad_args` (a bad name), `not_found` (no such export, or the page has no script), `timeout`, `rate_limited` or `failed`
  (the first line of what your script threw, at most 200 characters). An answer to a page that closed or reloaded
  meanwhile is dropped.
- `kino.web.post(message)` exists only for a plugin with a `screen.web` page, never in a scheduled job; it resolves `true`
  when the page took the message and `false` when no page of the plugin is open, or when 32 posts (8 MiB) still wait to
  reach it. It rejects `too_large` past the bridge's caps.
- Nothing changes in consent: the install sheet shows every capability you declare, and any capability beside `screen`
  needs `hosts` like any plugin (`"hosts": []` stays only for a game whose capabilities are exactly `["screen"]`).

## Input { #input }

One event shape for every source: TV remote, physical keyboard, Bluetooth gamepad, touch and mouse.

```js
const off = kino.input.on((e) => {
  if (e.type === "down" && e.key === "ok") jump();
  if (e.type === "tap") shoot(e.x, e.y);
});
```

| Event | Fields | Notes |
| --- | --- | --- |
| `{ type: "down" \| "up", key, source }` | `key`: `up down left right ok a b x y start select l r`; `source`: `remote`, `keyboard`, `gamepad` | |
| `{ type: "tap" \| "hold" \| "release", x, y, source }` | `x`, `y` in CSS px; `source`: `touch` or `mouse` | `tap` under 300 ms and 16 dp of travel; `hold` after 300 ms without moving; `release` ends a hold. A slow press that ends where it began arrives as `hold` then `release`, no `tap`. |
| `{ type: "swipe", dir, source }` | `dir`: `up down left right` | At least 48 dp, on the dominant axis. |
| `{ type: "move", x, y, pressed, source: "mouse" }` | the pointer position | Hover and drag: `pressed` is true while the left button is held. |
| `{ type: "move", dx, dy, captured: true, source: "mouse" }` | relative motion in CSS px | Only while [the pointer is captured](#cursor). |
| `{ type: "wheel", dy, source: "mouse" }` | `dy` in CSS px, positive = down | |

**Key mapping.** Kino maps Android keys natively and forwards them, because Android's WebView has no Gamepad API and D-pad
focus handling varies by box:

| Physical | `key` |
| --- | --- |
| D-pad, arrows, `W A S D` | `up` `down` `left` `right` |
| Center, Enter, numpad Enter, Space | `ok` |
| Gamepad `A` `B` `X` `Y` | `a` `b` `x` `y` |
| Gamepad Select, remote **Menu** | `select` |
| Gamepad Start, remote **Play/Pause** and Play | `start` |
| Gamepad L1, remote **Rewind**, **Channel up**, **Page up** | `l` |
| Gamepad R1, remote **Fast-forward**, **Channel down**, **Page down** | `r` |

- The mouse's left button follows the touch rules (`tap`, `hold`, `release`, `swipe`). The right button is not mapped:
  Android often turns it into Back, which is Kino's.
- **Back is never delivered to the page** ([lifecycle](#lifecycle)).
- Native DOM keyboard and pointer events also reach the page; the bridge is the portable path. Raw per-finger tracking
  (multi-touch) is in [Touch and the virtual joystick](#touch).
- On a TV there is no pointer: everything must be doable with the arrows and OK. A TV-only or phone-only game says so with
  [`devices`](games.md#devices).

### Mouse cursor and pointer capture { #cursor }

```js
await kino.input.setCursor("none");        // "default" | "none" | "pointer" | "crosshair" | "grab" | "grabbing" | "text"
await kino.input.capturePointer(true);     // lock the mouse to the game: move events carry dx, dy, captured: true
await kino.input.capturePointer(false);
```

- `setCursor` is done natively (CSS `cursor` is uneven in Android's WebView). Use `"none"` when the game draws its own
  sprite cursor. An unknown name rejects with `bad_args`. Back to `"default"` on pause and on close.
- `capturePointer` is for aiming and cameras. It needs Android 8 or newer (older: rejects with `unsupported`). Kino always
  releases it on pause, Back, background and close, so the person is never trapped. For mouse look use this and its
  `dx`/`dy`, not `requestPointerLock`.

## Lifecycle: Back, pause and resume { #lifecycle }

- **Back is Kino's.** It never reaches the page as a key. Back opens Kino's own pause overlay (*Seguir* / *Salir*), so
  nobody can get stuck in a game, whatever the page does. The page gets `onPause`; *Seguir* gives `onResume`; *Salir*
  closes the game.
- Kino also pauses the game when the app goes to the background or the window loses focus (and pauses the WebView).
  Coming back shows the overlay: the game resumes only when the person chooses *Seguir*.
- On pause Kino releases the mouse capture, restores the default cursor and stops vibration.
- The screen stays on while the game is open. The system bars are hidden (immersive).
- Page errors and `console` errors go to the plugin's log with its id.
- Leaving the screen destroys the WebView: nothing runs in the background.

**What a paused page may still do.** While the game is paused (Back, the background, a `go` to another Kino page, a
prompt) its page is parked, not gone, and a late timer or promise may still run. It can no longer act on the person's
screen or hands: it **cannot vibrate, exit, go, prompt or pick** a picture (Kino refuses or ignores those). It **can**
still use `kino.storage`, room traffic (`inbox`, `send`...), its own timers, `kino.image.load`, doors and `kino.script`
calls that run as ticks, all with their usual rate limits. Save there; act on resume.

```js
kino.app.onPause(() => { loop.stop(); music.pause(); });
kino.app.onResume(() => { loop.start(); music.play(); });
```

The kit's `loop()` and `sound()` do this by themselves.

## Orientation { #orientation }

- **Manifest**: `screen.web.orientation` (`any` | `landscape` | `portrait`) is how the game starts on a phone.
- **At runtime**: `await kino.app.setOrientation("portrait")` locks or frees it while the game runs (for example a menu in
  portrait and the play field in landscape). It starts from the manifest's value and Kino restores it when the game
  closes. It resolves `true` on a phone and `false` on a TV (always landscape); an unknown value rejects with `bad_args`.
- **Rotating mid-game never restarts it.** The page gets a resize and a `kino.device.onChange`; the kit's `fitScreen`
  redraws for the new shape ([Fitting every screen](#fit-screen)).

## Haptics: `kino.haptics` { #haptics }

This is the page's object. `plugin.js` has its own [`kino.haptics`](kino-api.md#haptics), without `on`.

```js
const ok = await kino.haptics.vibrate(40);                          // one pulse of 40 ms
await kino.haptics.vibrate([0, 30, 60, 30]);                        // pattern: [on, off, on, ...] in ms
await kino.haptics.vibrate(80, { strength: 0.5 });                  // 0..1: amplitude where the hardware can, else on/off
await kino.haptics.vibrate(120, { on: "gamepad" });                 // "auto" (default) | "device" | "gamepad"
console.log(kino.haptics.available);                                // { device: true, gamepad: false }
```

- `on: "auto"` uses the gamepad when the last input came from a gamepad with a motor, else the phone's motor. `"device"`
  is the phone, `"gamepad"` a controller's rumble: TV players with a gamepad feel it too. A TV with only a remote has no
  motor.
- It resolves `true` when a motor was driven and `false` when there is none. It follows the system's vibration settings.
- Limits: each pulse at most 500 ms, a pattern at most 20 entries and 5,000 ms in total, at most 10 calls a second (over
  it rejects with `rate_limited`). Vibration stops on pause and close.

## Sound { #audio }

- Kino holds audio focus (game usage) while the game plays and tells the page when it loses or regains it (another app
  plays, a call) with `kino.app.onAudioFocus`: `"loss"`, `"transient"`, `"duck"` or `"gain"`. The last state is sent again
  to every new document.
- `mediaPlaybackRequiresUserGesture` is off in the WebView, so sounds can play right away, without waiting for a tap.
- Audio formats: `ogg`, `mp3`, `wav`, `m4a`. Video: `mp4` and `webm` (Kino serves them with range requests, so seeking
  works).
- For music and effects use the kit's [`sound()` and `audio()`](#sound): they pause and resume with the game and follow
  audio focus by themselves.

## The game kit { #kit }

The kit is a library, not SDK surface: **one set of ES modules, no dependencies, MIT**, in `sdk/game/` and copied into
`game/kit/` by `init --kind game`. Import what you use from `./kit/index.mjs`:

```js
import { fitScreen, input, loadAssets, loop, records, scenes, menu, button, t } from "./kit/index.mjs";
```

| Module | What it gives |
| --- | --- |
| `sprites` | `Sheet`, `AnimPlayer`, `parseAtlas`, `gridFrames`: sprites in every format; `imageUrl` turns `{ remote }` into a picture Kino fetched. |
| `engine` | `loop`, `fitScreen`, `input`, `overlaps`, `camera`, `parallax`, `sound`, `records`, `loadAssets`. |
| `world` | `world`, `box`, `circle`, `fromHitbox`, `tiles`: render layers and colliders. |
| `physics` | `physics`, `controller`: arcade physics over `world()`. |
| `perspective` | `camera3d`, `billboards`, `groundPlane`, `iso`, `depthSort`. |
| `motion` | `tweens`, `timers`, `easings`. |
| `scenes` | `scenes`: a scene manager with transitions. |
| `fx` | `cameraFx`, `particles`. |
| `text` | `bitmapFont`, `drawText`, `measure`, `t`, `kinoTheme`. |
| `ui` | `menu`, `button`, `toggle`, `slider`, `choice`, `textField` (Kino's keyboard through `kino.app.prompt`), `label`, `image`, `bar`, `counter`, `panel`, `dialog`, `widget`, `boxFill` (a widget's box, for a custom `draw`). |
| `dialogue` | `dialogue`: an RPG speech box with choices and a thinking state ([above](#dialogue)). |
| `skin` | `nineSlice`, `skin`, `drawable`. |
| `touch` | `pointers`, `joystick`, `touchButton`. |
| `audio` | `audio`: music streaming, crossfade, volumes. |
| `cutscene` | `cutscene`: a full-screen video of your own. |
| `motion-input` | `tilt`, `shake`: device tilt as a joystick, and a shake, over [`kino.motion`](#kino-motion). |
| `packs` | `awaitPack`, `packProgress`, `loadPackAssets`: [downloadable chapters](#kino-packs). |
| `tiled` | `loadTiled`: Tiled maps. |
| `path` | `grid`, `astar`, `smooth`, `flowField`: pathfinding. |
| `achievements` | `achievements`, `achievementToast`, `achievementsMenu`. |
| `debug` | `fpsMeter`, `debugOverlay`. |
| `rigid` (opt-in) | `rigidWorld`: rigid bodies and joints (planck.js). Not in `index.mjs`: import `./kit/rigid.mjs`. |
| `postfx` (opt-in) | `postfx`: WebGL effects and 2D lights. Not in `index.mjs`: import `./kit/postfx.mjs`. |
| `raycast` (opt-in) | `raycast`, `fromTiled`: first-person grid raycasting (walls, doors, sprites). Not in `index.mjs`: import `./kit/raycast.mjs`. |

`init --kind game` copies every module except `rigid` (add it with `--with rigid`, which also copies the vendored
planck.js and its license), `raycast` (`--with raycast`; both: `--with rigid,raycast`) and the `pack-atlas` tool (never
part of a game).

You can ignore the kit and use Phaser, PixiJS or your own code: the page is a normal web page. Bundle everything into
your files (there is no CDN). For 3D see [3D](#three-d); for a compiled engine, [WebAssembly](#wasm).

### The loop { #loop }

`loop({ update, draw })` runs a fixed 60 Hz update with an interpolated draw, and pauses itself on `onPause`:

```js
const game = loop({
  update: (dtMs) => { player.x += 100 * (dtMs / 1000); keys.endFrame(); },
  draw: (_ctx, alpha) => { /* draw the current state; alpha is 0..1 between updates */ },
});
// game.stop()
```

Options: `{ hz = 60, maxSteps = 5 }`.

### Loading { #load-assets }

`loadAssets` preloads with progress, then calls `kino.app.ready()`:

```js
const assets = await loadAssets({
  images: { bg: "sprites/bg.png" },
  sheets: { hero: { image: "sprites/hero.png", json: "sprites/hero.json" } },
  sounds: { jump: "sounds/jump.ogg" },
}, (done, total) => drawProgress(done / total));
assets.images.bg; assets.sheets.hero; assets.sound.play("jump");
```

### Input state { #input-state }

`input()` turns `kino.input` into the polling style games use:

```js
const keys = input();
// in update():
if (keys.pressed("ok")) jump();        // went down this frame (a tap anywhere also counts as "ok")
if (keys.held("left")) x -= 2;         // held until the matching up
if (keys.released("a")) {}
const t = keys.tapped();               // { x, y } | null
if (keys.swiped("up")) {}
const { dx, dy } = keys.joystick();    // D-pad/arrows plus any virtual stick, -1..1
keys.source;                           // last device used: "remote" | "keyboard" | "gamepad" | "touch" | "mouse"
keys.endFrame();                       // call once at the end of each update
```

- With `pointers` ([Touch](#touch)), a finger that a joystick, a touch button or the raycaster's `touchLook` claimed is
  theirs: Kino's own `tap` and `swipe` for it are dropped while it is down and for 400 ms after it lifts, so moving the
  stick never also presses `ok`.
- `input({ auto: false })` listens to nothing: pass each event yourself with `keys.feed(e)`, after a dialogue box or a
  menu had its turn (`kino.input.on((e) => { if (!box.handle(e)) keys.feed(e); })`). With the default, every event
  reaches `keys` even when a menu or the dialogue handled it: then gate the game with `!box.open` (or your menu's own
  state).

## Your own sprites { #sprites }

Kino ships no art. You bring sprites in the shape your tool exports and one `Sheet` API loads them all. Put the files in
`game/sprites/` (letters, digits, `.`, `_` and `-` in names; PNG, WebP, JPG, GIF or SVG; JSON for atlases), run
`npm run build` and load them. What to draw them with (Piskel, LibreSprite, Aseprite) and the MCP server that draws them
with your assistant: [Tools and MCP servers](games-tools.md#editors).

```js
import { Sheet, loadAssets } from "./kit/index.mjs";
```

### Aseprite { #aseprite }

*File > Export Sprite Sheet*. On the **Output** tab: enable **JSON Data**, choose **Array** or **Hash** (both work). On
the **Meta** tab enable **Tags** (your animations) and **Slices** (hitboxes). Keep the PNG next to the JSON.

```js
const hero = await Sheet.fromAtlas("sprites/hero.png", "sprites/hero.json");
const run = hero.anim("run", { fps: 12 });     // "run" is a tag; its direction (forward, reverse, ping-pong) is kept
```

- Tags become animations (`frameTags`); without `fps`, each frame's own `duration` is used.
- A slice named `hitbox` is the sprite's hitbox: `hero.hitbox(frameIndex)` returns it (a slice that changes per frame is
  followed).

### TexturePacker (and any generic JSON atlas) { #texturepacker }

Data format **JSON (Hash)** or **JSON (Array)**. Trimmed and rotated frames work (`spriteSourceSize`, `rotated`). A packer
has no tags, so you declare animations in code from frame indexes:

```js
const sheet = await Sheet.fromAtlas("sprites/atlas.png", "sprites/atlas.json");
sheet.define("walk", [0, 1, 2, 3], { fps: 10 });             // { fps, direction: "forward" | "reverse" | "pingpong", loop }
sheet.frames.map((f) => f.name);                              // the frame names from the file
```

### The Piskel MCP (`export_atlas`) { #piskel-mcp }

The atlas the Piskel MCP server writes (a PNG plus a JSON with top-level `tags` and per-frame `x`, `y`, `w`, `h` and
`durationMs`) loads the same way as Aseprite's with `Sheet.fromAtlas`: tags become animations, each frame keeps its own
duration. Use it to draw sprites with an AI that uses that MCP and take them straight into the game.

```js
const hero = await Sheet.fromAtlas("sprites/hero.png", "sprites/hero.json");
const run = hero.anim("run", { fps: 12 });
```

### LibreSprite, Piskel or any grid PNG { #grid-png }

Export one **PNG sprite sheet** where every frame has the same size, no JSON:

```js
const bat = await Sheet.fromGrid("sprites/bat.png", { frameW: 16, frameH: 16, margin: 0, spacing: 0 });
bat.define("fly", [0, 1, 2, 3], { fps: 8 });
```

Frames are numbered left to right, top to bottom. Use `margin` and `spacing` for a sheet that has them.

### Loose frames (`run_0.png`, `run_1.png`...) { #loose-frames }

```js
const coin = await Sheet.fromFrames(["sprites/coin_0.png", "sprites/coin_1.png", "sprites/coin_2.png"]);
coin.define("spin", [0, 1, 2], { fps: 10 });
```

### Single images { #single-images }

PNG, WebP, JPG, a static GIF or an SVG, as a one-frame sprite:

```js
const rock = await Sheet.fromImage("sprites/rock.png");
const poster = await Sheet.fromImage({ remote: "https://image.tmdb.org/t/p/w342/abc.jpg" });  // fetched by Kino (kino.image.load)
```

`{ remote: url, maxBytes? }` works wherever a single image does (`Sheet.fromImage`, `loadAssets` images and sheets); an
object without `remote` is a kit error.

### The same, with `loadAssets` { #sheets-load-assets }

```js
const assets = await loadAssets({
  sheets: {
    hero: { image: "sprites/hero.png", json: "sprites/hero.json" },     // Aseprite or TexturePacker
    bat:  { image: "sprites/bat.png", grid: { frameW: 16, frameH: 16 } },
    coin: { frames: ["sprites/coin_0.png", "sprites/coin_1.png"] },
    rock: "sprites/rock.png",                                              // a single image
    cover: { remote: "https://cdn.example.com/cover.png" },               // a picture Kino fetches
  },
  images: { avatar: { remote: "https://cdn.example.com/me.webp" } },     // a plain <img>, same rule
});
const { hero, bat } = assets.sheets;
```

### Animating and drawing { #animate }

```js
const run = hero.anim("run", { fps: 12, loop: true, onEnd: () => {} });   // loop: false plays once and calls onEnd
function update(dt) { run.update(dt); }                                     // dt in ms
function draw(ctx) {
  run.draw(ctx, x, y, { flipX: false, flipY: false, alpha: 1, originX: 0.5, originY: 1, scale: 1 });
}
```

`originX` / `originY` are 0..1 of the frame's original size (a trimmed frame is drawn where it belongs). A sheet larger
than the device's texture limit (4096 px by default) is refused at load with a clear error.

### Packing sprites into one sheet: `pack-atlas` { #pack-atlas }

`pack-atlas` is a Node tool (never part of the game) that packs loose PNGs into a sheet and a TexturePacker-style hash
JSON that `Sheet.fromAtlas` reads:

```
node sdk/game/pack-atlas.mjs game/sprites/frames --out game/sprites/sheet --padding 1 --pot --max 4096
```

It reads 8-bit PNGs (grayscale, gray+alpha, RGB, RGBA or palette; not interlaced) and says clearly when one is not.

## Fitting every screen { #fit-screen }

A game runs on the TV (landscape) and on the phone in portrait and in landscape, and the phone can turn mid-game.
`fitScreen` sizes the canvas to the screen and tells you the logical view to draw in:

```js
const canvas = document.getElementById("game");
const view = fitScreen(canvas, {
  landscape: { w: 320, h: 180 },     // the logical size per orientation
  portrait: { w: 180, h: 320 },
  mode: "integer",                   // "integer" (default): letterbox; "fill": extend the world to fill the screen
  pixelArt: true,                    // default true: integer scale, imageSmoothingEnabled = false, crisp on a 4K TV
});
// view = { scale, viewW, viewH, offsetX, offsetY }, updated in place on every device change
ctx.fillRect(0, 0, view.viewW, view.viewH);
```

The canvas context is already scaled, so you draw in logical units. For a non-pixel-art game pass `pixelArt: false`. To
turn a pointer position (CSS px) into logical units: `x = (clientX * kino.device.dpr - view.offsetX) / view.scale`. Keep
`kino.device.safeArea` (in CSS px) in mind for whatever sits near the edges of a phone.

## World, physics, maps and paths { #world }

### World: layers and colliders { #world-layers }

`world()` holds entities drawn by **named render layers** and tested for collisions. Coordinates are logical units, y
grows down, an entity's `x, y` is its top-left. Set `collider` **before** `add()` (the collider list is cached until the
next `add`/`remove`).

```js
import { world, box, circle, fromHitbox, tiles } from "./kit/index.mjs";

const w = world({
  layers: [
    { name: "far", order: 0, parallax: 0.3 },
    { name: "main", order: 1 },
    { name: "hud", order: 2, parallax: 0 },   // each layer: order, parallax (default 1), visible (true), alpha (1)
  ],
  cell: 64,          // broadphase grid cell
  skin: 0.5,         // pairs this close count as touching (contacts and `stay` persist while resting)
  ySort: "top",      // inside a layer: by z, then y ("bottom" sorts by feet, y + h)
});
w.addLayer({ name: "fx", order: 3 });
w.setLayer("far", { visible: false });

const hero = w.add({
  x: 40, y: 0, w: 16, h: 24, layer: "main", z: 0,
  sprite: run,                                  // anything with draw(ctx, x, y), or an image
  collider: fromHitbox(sheet, 0),               // or box({ w, h, offX, offY }), circle({ r, offX, offY })
  group: "player", collidesWith: ["enemy", "ground"],   // a pair collides only when each lists the other's group
  solid: true,                                  // solids push each other out; `trigger: true` only reports overlaps
  vx: 0, vy: 0,
});
w.add({ x: 0, y: 160, layer: "main", group: "ground", collidesWith: ["player"], solid: true,
  collider: tiles({ cols: 20, rows: 1, size: 16, solid: (c, r) => true }) });   // a tile grid of solid cells

w.onCollide((a, b, phase) => { /* phase: "enter" | "stay" | "exit" */ });
function update(dt) { hero.vy += 900 * (dt / 1000); w.step(dt); if (hero.contacts.ground) hero.vy = 0; }  // contacts: { ground, ceiling, left, right }
function draw(ctx) { w.draw(ctx, cam); }       // cam = { x, y }; each layer scrolls by cam * its parallax
```

Queries: `w.overlapping(entity)`, `w.at(x, y)`, `w.raycast(x, y, "right", maxDist, ["ground"], hero)` (direction
`up|down|left|right`, an optional list of groups to hit, and an entity or list of entities to exclude; the nearest solid as
`{ entity, dist }` or `null`), `w.remove(entity)`. A uniform-grid broadphase keeps hundreds of entities fast on a TV box.
`camera({ x, y })`, `parallax([{ sheetOrImage, factor }])` and `overlaps(a, b)` (plain AABB) cover scrolling backgrounds.
Add `oneWay: "up"` to a solid to make a platform you can jump through from below.

### Arcade physics { #physics }

`physics(world, options)` gives bodies gravity, friction and pushable boxes on top of `world()`. It is not a rigid-body
engine (no rotation or joints; see [below](#rigid) for that). Velocities are units/s, accelerations units/s², and
`step(dtMs)` takes milliseconds.

```js
import { world, box, tiles, physics, controller } from "./kit/index.mjs";

const sim = physics(w, { gravity: { x: 0, y: 980 }, substeps: "auto" });
const hero = w.add({ x: 40, y: 0, w: 16, h: 24, layer: "main", group: "player", collidesWith: ["ground", "crate"], solid: true,
  collider: box({ w: 16, h: 24 }),
  body: {
    type: "dynamic",            // "dynamic" (default) | "static" | "kinematic"
    mass: 1, pushable: false,   // a heavier body pushes a lighter `pushable` one
    bounce: 0,                  // 0..1 of the speed kept on impact
    friction: 1200,             // ground deceleration in units/s^2 (applies only while grounded)
    drag: 0,                    // air drag
    maxSpeed: { x: 140, y: 600 },
    gravityScale: 1, ax: 0, ay: 0,
  },
});
const pad = controller(hero, { jumpSpeed: 320, coyoteMs: 100, bufferMs: 120, runAccel: 900, runMax: 120 });

function update(dt) {
  pad.move(keys.held("right") ? 1 : keys.held("left") ? -1 : 0);   // sets body.ax = dir * runAccel until runMax
  if (keys.pressed("ok")) pad.jump();                              // buffered; jumps within the coyote time
  pad.update(dt);                                                  // before sim.step
  sim.step(dt);                                                    // replaces w.step for bodies; then read hero.contacts
  keys.endFrame();
}
```

- `substeps`: `"auto"` (each body takes enough sub-steps never to move more than `maxStep`, default half its smallest
  side; capped at 200) or a number. `restSpeed`: impacts slower than this do not bounce.
- **One-way platforms**: `oneWay: "up"` on a solid entity, with or without physics. Any other value is ignored.
- **Slopes** (floor-only): `tiles({ ..., slope: (c, r) => null | "/" | "\\" | { h0, h1 } })`. A slope cell is not solid
  to `world()`; `physics` walks bodies up and down it (`"/"` rises to the right; `h0`/`h1` are the heights, 0..1, of the
  left and right edges).
- **Kinematic platforms**: `body: { type: "kinematic" }` with `vx`/`vy` you set; they carry the bodies standing on them.
- Add or remove bodies between steps, not during one. Other collider shapes use their bounding box.

### Rigid bodies (opt-in) { #rigid }

For real rotation, stacking and joints, `rigid.mjs` wraps [planck.js](https://github.com/piqnote/planck.js) (a Box2D
port, MIT). Scaffold with `node sdk/init.mjs my-game --kind game --with rigid`, and import `./kit/rigid.mjs`. You work in
the kit's pixels (y down); it converts to metres with `pixelsPerMeter`. Lengths and positions are in px; angles in
**radians**; forces and torques stay in Box2D units. All positions are body **centres**.

```js
import { rigidWorld } from "./kit/rigid.mjs";

const rw = rigidWorld({ gravity: { x: 0, y: 10 }, pixelsPerMeter: 32 });
rw.edge(0, 170, 320, 170);                                              // static ground; also chain(points, loop)
const crate = rw.box(160, 20, 24, 24, { density: 1, friction: 0.3, restitution: 0.2 });   // circle(x, y, r), polygon(x, y, points)
const e = rw.attach(crate, { w: 24, h: 24 });                          // after every step: e.x, e.y (top-left), e.angle

rw.joint.revolute(a, b, { x: 100, y: 50 }, { enableLimit: true, lowerAngle: -0.5, upperAngle: 0.5 });
rw.joint.distance(a, b, anchorA, anchorB, { length: 40, frequencyHz: 4, dampingRatio: 0.5 });
rw.joint.rope(a, b, anchorA, anchorB, 80);
// also joint.prismatic(a, b, anchor, axis, opts), joint.weld(a, b, anchor, opts), joint.mouse(ground, body, target) -> j.moveTo(x, y)

rw.onBegin((a, b) => { /* entities (or bodies) that started touching */ });   // onEnd too
function update(dt) { rw.step(dt); }          // fixed 60 Hz from an accumulator
function draw(ctx) {
  rw.sync(rw.alpha);                          // smooth non-60 Hz displays
  ctx.save(); ctx.translate(e.x + e.w / 2, e.y + e.h / 2); ctx.rotate(e.angle);
  ctx.drawImage(crateImg, -e.w / 2, -e.h / 2, e.w, e.h); ctx.restore();
  rw.debugDraw(ctx);                          // outlines: static grey, awake green, asleep blue
}
```

Events run right **after** each fixed step: it is safe to spawn or remove bodies and joints in them (`rw.remove(body)`).
`rw.fromTiles(tilesCollider, { x, y })` makes a static body from a `tiles()` grid, and `rw.raycast(x1, y1, x2, y2)`
returns the nearest `{ body, entity, x, y, nx, ny, fraction }` or `null`.

### Tiled maps { #tiled }

`loadTiled` imports maps from the [Tiled](https://www.mapeditor.org/) editor into `world()` layers and colliders.
**Save or export the map as JSON** (`.tmj` or `.json`, with tilesets inside the map or in `.tsj`; the XML `.tmx`/`.tsx` is
not supported). Orthogonal maps only; the tilesets' images and
any external tileset JSON must be among your files.

```js
import { loadTiled } from "./kit/index.mjs";

const map = await loadTiled("maps/level1.json", {
  world: w,                                    // created when absent
  group: "solid", collidesWith: ["player", "enemy"],   // layer properties group / collidesWith override
  onObject: { coin: (type, obj) => ({ x: obj.x, y: obj.y, w: 8, h: 8, sprite: coinSprite, collider: box({ w: 8, h: 8 }), trigger: true, group: "pickup", collidesWith: ["player"] }) },
  rigid: undefined,                            // a rigidWorld(): solid tile colliders also become rigid static bodies
});
// per frame: map.update(dt) (animated tiles); map.draw(ctx, { x: cam.x, y: cam.y, w: view.viewW, h: view.viewH })
```

- **Supported**: tile layers (also infinite/chunked, base64 with zlib or gzip, CSV), object layers, image layers, groups,
  opacity, offsets and parallax (`parallaxx`), animated and flipped tiles, multiple tilesets (external ones too), per-tile
  collision shapes (boxes and circles; polygons become bounding boxes), and custom properties (`map.properties`,
  `obj.properties`).
- **Collision from properties**: `solid` on a layer or a tile; `oneWay`; `slope: "/"` or `"\\"` on a tile. An object
  without a tile and with `solid: true` becomes a solid box.
- **Not supported**: isometric/hex/staggered maps, `.tmx`, the `parallaxy` factor, polygon colliders (bounding boxes) and
  non-square tiles (a warning; colliders use the tile width).
- `map.tileAt(layer, col, row)`, `map.objects`, `map.layers`, `map.cols`, `map.rows`, `map.width`, `map.height`,
  `map.world`.
- To build the levels with your AI assistant (TiledMCP or the lite `tiled-mcp`), see
  [Tools and MCP servers](games-tools.md#tiledmcp).

### Paths { #path }

`path.mjs` is A* pathfinding on a grid, with no per-search allocation beyond the returned path.

```js
import { grid, astar, smooth, flowField } from "./kit/index.mjs";

const g = grid(40, 23, (c, r) => !wall(c, r), (c, r) => (mud(c, r) ? 3 : 1), { size: 16 });   // walkable(c,r), optional cost(c,r) >= 1
// or grid.fromTiles(tilesCollider, entity), or grid.fromTiled({ width, height, data }, (gid, props) => isSolid)
const from = g.cellAt(px, py), to = { c: 30, r: 5 };
const path = astar(g, from, to, { diagonal: true, cornerCut: false, maxNodes: 5000 });   // [{ c, r }, ...] or null
const steps = path && smooth(path, g);                    // drops waypoints with a clear straight line
const ff = flowField(g, to, { diagonal: false });         // { dx, dy, dist, index(c, r) }: one field, many agents
g.set(10, 4, false);                                       // change a cell later; g.center(c, r) -> { x, y }
```

## Perspective: 2.5D and first person { #perspective }

No 3D engine, but the classic pseudo-3D tools on plain canvas 2D. World axes: x right, y up, z forward.

```js
import { camera3d, billboards, groundPlane, iso, depthSort } from "./kit/index.mjs";

const cam = camera3d({ fov: 60, x: 0, y: 2, z: 0, yaw: 0, pitch: -0.1, viewW: view.viewW, viewH: view.viewH });
const p = cam.project(3, 0, 20);      // { sx, sy, scale, depth } or null (behind the camera / out of near..far)
cam.lookAt(0, 0, 50);

// A textured floor ("mode 7"), with a horizon and optional fog; the camera must be above y = 0.
groundPlane(ctx, cam, { image: assets.images.floor, tile: 4, rows: 90, fog: { start: 30, end: 120, color: "#9fb4d6" } });

// Billboard sprites, scaled by distance and drawn far to near.
billboards(ctx, cam, [{ x: 2, y: 0, z: 15, sprite: tree, w: 2, h: 4, anchor: "bottom" }]);

// Isometric tiles.
const map = iso({ tileW: 32, tileH: 16 });
const s = map.toScreen(col, row, height);          // { x, y }
const t = map.toWorld(x, y);                        // { col, row }
const ordered = map.sort(tileList);                 // back to front
```

`depthSort(items, key = "depth")` sorts any mix far to near.

### First person: `raycast` (opt-in) { #raycast }

`raycast.mjs` is a first-person view in the style of early 90s shooters: a grid map, textured walls, flat or textured
floor and ceiling, fog, sliding doors and billboard sprites hidden behind walls. Build the map in code (string rows with a
legend, or a numeric 2D array, so procedurally generated maps work the same); Tiled is optional. One map cell is 1 unit,
the map's y grows down, angles are in radians (0 = east) and `fov` in degrees. Scaffold with
`node sdk/init.mjs my-game --kind game --with raycast`.

```js
import { loop, input, pointers, joystick } from "./kit/index.mjs";
import { raycast, makeTexture, rgba } from "./kit/raycast.mjs";

const brick = makeTexture(32, 32, (x, y) => ((y % 8 === 0 || (x + (y >> 3) * 8) % 16 === 0) ? rgba(90, 90, 90) : rgba(150, 70, 50)));
const metal = makeTexture(32, 32, (x, y) => rgba(110, 120, 140 + (x % 4) * 10));
const orb = makeTexture(16, 16, (x, y) => ((x - 8) ** 2 + (y - 8) ** 2 < 40 ? rgba(240, 200, 60) : 0));   // alpha 0 = see-through

const rc = raycast({
  map: ["111111", "1....1", "1.o..1", "1111D1", "1....1", "111111"],
  legend: { 1: { wall: brick }, D: { door: metal }, o: { sprite: { tex: orb, radius: 0.3 } } },
  spawn: { x: 1.5, y: 1.5, angle: 0 },
  width: 320, height: 200, fov: 66,                          // internal resolution: the speed knob
  floor: "#3a3a3a", ceiling: "#1c1c24",                       // or textures
  fog: { color: "#000000", start: 2, end: 12 },               // black = light falloff
});
const P = pointers({ target: canvas, toLogical: (x, y) => ({ x: (x * kino.device.dpr - view.offsetX) / view.scale, y: (y * kino.device.dpr - view.offsetY) / view.scale }) });
const inp = input({ pointers: P });
joystick({ pointers: P, input: inp, side: "left", viewW: () => view.viewW });   // phones: walk with the left thumb...
rc.touchLook({ pointers: P, side: "right", sensitivity: 0.01, viewW: () => view.viewW });   // ...drag the right half to turn
await kino.input.capturePointer(true).catch(() => {});       // mouse look (captured move events); cleared on pause

loop({
  update(dt) {
    rc.control(inp, dt, { moveSpeed: 3, turnSpeed: 2.5 });   // stick walks and turns, l/r strafe, mouse and drags turn
    const p = rc.player;
    if (inp.pressed("ok")) rc.door(Math.floor(p.x + Math.cos(p.angle)), Math.floor(p.y + Math.sin(p.angle)))?.toggle();
    if (inp.pressed("a")) { const h = rc.hitScan(rc.player.angle); if (h.sprite) rc.removeSprite(h.sprite); }
    rc.update(dt);                                            // door animation
    inp.endFrame();
  },
  draw() { rc.draw(ctx, 0, 0, view.viewW, view.viewH); rc.minimap(ctx, 4, 4, 3); },
});
```

- **Textures** are pixel arrays: `makeTexture(w, h, fn)` for generated ones, `textureFrom(image)` for a loaded image and
  `sheetTextures(sheet)` for every frame of a kit `Sheet`. A wall id without a texture draws flat grey (handy for
  prototypes).
- **Doors**: `rc.door(x, y)` with `open()`, `close()`, `toggle()`, `state`, `isOpen`, `amount` (0..1) and `speed`. A
  closed (or half-open) door blocks rays and movement and never closes on the player.
- **Sprites**: `rc.addSprite({ x, y, tex })` (also `{ sheet, frame }` or `{ anim }`); the ones with a `radius` are what
  `hitScan` hits. `rc.lineOfSight(a, b)`: walls and closed doors block, sprites do not.
- **Collision**: the player is a circle of `radius` (0.25) that slides along walls; `moveCircle(rc, x, y, dx, dy, r)` does
  the same for enemies.
- **Speed**: everything is drawn into one `ImageData` at the internal resolution and scaled crisp. 320x200 with flat floor
  and ceiling is the light setting; textured floor and ceiling cost about five times more. On a weak TV box drop to
  `rc.resolution(240, 150)` or `160x100`.
- **Tiled** (optional): `fromTiled(json)` takes the tile layer `walls`, objects of type `door`, `spawn` and every other
  object as a sprite (tile data in CSV).

## Motion: tweens, timers, scenes, camera effects and particles { #motion }

Everything is driven by game time through `update(dtMs)`, so pausing the loop pauses all of it, and everything honours
`kino.device.reducedMotion` (shorter or no movement).

```js
import { tweens, timers, scenes, cameraFx, particles, camera } from "./kit/index.mjs";

const tw = tweens();
const box = { x: 0, scale: 1, color: "#ff0000" };
tw.to(box, { x: 100, scale: 2, color: "#00ff00" }, { duration: 400, ease: "backOut", delay: 0, repeat: 0, yoyo: false,
  onUpdate: (e) => {}, onComplete: () => {} }).finished.then(() => {});
tw.sequence([{ target: box, props: { x: 50 }, duration: 200 }, { wait: 100 }, { target: box, props: { x: 0 }, duration: 200 }]);
tw.parallel([{ target: a, props: { x: 10 } }, { target: b, props: { y: 10 } }]);
// each returns { finished, pause(), resume(), stop() }; tw.clear() stops all
const timer = timers();
timer.after(1000, () => spawn());   // returns { cancel() }
timer.every(500, () => tick());
// in update(dt): tw.update(dt); timer.update(dt);
```

Easings: `linear quadIn quadOut quadInOut cubicIn cubicOut cubicInOut sineIn sineOut sineInOut expoIn expoOut backIn
backOut elasticOut bounceOut` (or pass a function). A tween animates numbers and `#rrggbb` colours.

**Scenes** switch, push and pop with transitions (`fade`, `crossfade`, `slide`, `wipe`, `iris`, `pixelate`):

```js
const manager = scenes({ size: () => view });     // required: the logical view size (a size() callback) or { width, height }
manager.add("title", { enter(data) {}, exit() {}, update(dt) {}, draw(ctx) {}, input(e) {}, pause() {}, resume() {} });
manager.switch("play", { level: 1 }, { type: "fade", duration: 300, color: "#000" });
manager.push("options", null, { type: "slide", dir: "left" }, { overlay: true });  // overlay: the scene below stays drawn
manager.pop();
kino.input.on((e) => manager.input(e));
// in the loop: manager.update(dt); manager.draw(ctx);
```

`push(..., { overlay: true })` keeps the scene below drawn: the way to make your own pause menu.

**Camera effects** and **particles**:

```js
const cam = camera({ x: 0, y: 0 });
const fx = cameraFx(cam, { size: () => view });
fx.shake(6, 300); fx.flash("#ffffff", 120); fx.zoomTo(1.5, 400); fx.follow(hero, { lerp: 0.1, deadzone: { w: 40, h: 20 } });
// draw: ctx.save(); fx.apply(ctx); ...scene...; ctx.restore(); fx.drawOverlay(ctx); in update: fx.update(dt)

const dust = particles({ max: 500 });
dust.burst(x, y, { count: 12, speed: [40, 120], spread: Math.PI, angle: -Math.PI / 2, life: [300, 600], gravity: 200,
  size: [2, 4], colors: ["#fff", "#ccc"], shape: "circle", fade: true });
const trail = dust.stream(x, y, { rate: 30 });   // trail.stop(); fixed pool, no allocation per frame
// dust.update(dt); dust.draw(ctx)
```

## Menus and in-game UI, fully customisable { #ui }

Canvas widgets for title screens, pause and options menus, game-over screens and HUDs, with **D-pad / gamepad focus
navigation** like Kino's own TV UI (spatial, with wrap, OK activates, a focus ring and scale), and touch and mouse
hit-testing on the same widgets. Kino's look is a preset, never forced.

```js
import { menu, button, toggle, slider, choice, label, image, bar, counter, panel, dialog, widget, textField, kinoTheme, t } from "./kit/index.mjs";

const m = menu({ fit: view, style: kinoTheme(), onBack: () => kino.app.exit() });
m.add(label(t({ es: "Mi juego", en: "My game" }), { style: { font: "bold 48px sans-serif" } }));
m.add(button(t({ es: "Jugar", en: "Play" }), () => manager.switch("play")));
m.add(toggle(t({ es: "Sonido", en: "Sound" }), true, (on) => sfx.setMuted(!on)));
m.add(slider(t({ es: "Volumen", en: "Volume" }), { min: 0, max: 1, step: 0.1, value: 1 }, (v) => {}));
m.add(choice(t({ es: "Dificultad", en: "Difficulty" }), ["Easy", "Hard"], 0, (i, value) => {}));
m.add(panel([counter({ icon: coinImage, value: 0 }), bar({ value: 3, max: 10 })], { layout: "row", gap: 8, title: "HUD" }));
// every frame: m.update(dt); m.draw(ctx, view.viewW, view.viewH);  and  kino.input.on((e) => m.handle(e));
```

- **Layout**: `layout: "column"` (default) | `"row"` | `"grid"` (with `columns`) | `"absolute"` (widgets keep their own
  `{ x, y, w, h }`), `gap`, `anchor` (`"center"`, `"top"`, `"bottomright"`...; words combine), `padding`. A row wider than
  the view re-flows into fewer columns; a menu taller than the view scrolls and follows focus.
- **Dialogs**: `m.open(dialog("Quit?", [{ label: "Yes", onPress }, { label: "No" }]))` traps focus until a button or `b`.
- **Pointers**: pass `toLogical(x, y)` or `fit` (the `fitScreen` result) so taps map to logical units; pass `pointers`
  ([Touch](#touch)) so a drag on a slider follows the finger.
- **Text**: `textField` opens Kino's keyboard ([`kino.app.prompt`](#app-prompt)) on OK or a tap.

**Styles, per widget and per state.** A `style` object on the menu (the base) or on any widget (`{ style: {...} }`), with
sub-objects for the states `focused`, `pressed` and `disabled` that merge over it (the menu's first, then the widget's,
which is more specific):

```js
button("Play", go, { style: {
  font: "bold 28px 'MyFont', sans-serif", color: "#ffffff", background: "#20222c", accent: "#4da3ff",
  radius: 12, borderColor: "#ffffff55", borderWidth: 2,
  shadow: { color: "#000a", blur: 8, x: 0, y: 4 }, gradient: ["#3a3f5c", "#20222c", 90],   // [from, to, angleDeg]
  textShadow: { color: "#000", x: 2, y: 2 }, uppercase: true, align: "center",
  padding: 12, minWidth: 220, focusScale: 1.06, focusColor: "#2f7de1", onFocus: "#ffffff", focusWidth: 3, focusRing: true,
  disabledAlpha: 0.4,
  focused: { background: "#2f7de1", color: "#ffffff" },
  pressed: { background: "#1d5fb0" },
  disabled: { color: "#888" },
} });
```

Other keys: `width`, `height`, `maxWidth` (label wrap), `iconSize` (counter), `outline`, `onAccent`, `gap`. Order of
precedence, lowest to highest: the kit's defaults, the menu's `style`, the widget's `style`, then for each active state the
menu's sub-style and the widget's sub-style (the widget wins). `focusRing: false` turns the ring off; `reducedMotion`
turns the focus zoom off.

**Skins from your own sprites.** A **nine-slice** stretches without distorting the corners. A **skin** gives one image per
state. A source is an image, a `{ sheet, frame }` frame of a sprite sheet or an `AnimPlayer` (animated):

```js
import { nineSlice, skin } from "./kit/index.mjs";

const btnSkin = skin({
  normal: nineSlice({ sheet: ui, frame: 0 }, { left: 6, top: 6, right: 6, bottom: 6 }),
  focused: nineSlice({ sheet: ui, frame: 1 }, { left: 6, top: 6, right: 6, bottom: 6 }),
  pressed: { sheet: ui, frame: 2 },
  disabled: { sheet: ui, frame: 3 },       // a missing state falls back to `normal`
});
const m = menu({ fit: view, style: { skin: btnSkin } });
```

**Cursor sprite and sounds.**

```js
const m = menu({
  fit: view,
  cursor: { sprite: { sheet: ui, frame: 4 }, align: "left", offsetX: -4, offsetY: 0, slideMs: 120 },  // align: "left" | "right" | "over"
  sounds: { move: "tick", select: "ok", back: "back", error: "nope" },   // names in your `sound` bank
  audio: assets.sound,
});
```

**Custom widgets and a custom `draw`.** Any widget takes a `draw(ctx, w, state)` that replaces its drawing (`state` is
`{ focused, pressed, disabled, f, style }`). `widget()` builds a new type that takes part in focus, layout and hit-testing
like the built-in ones:

```js
const dial = widget({
  focusable: true,
  measure: (ctx, w) => ({ w: 120, h: 120 }),
  draw(ctx, w, st) { ctx.strokeStyle = st.focused ? "#fff" : "#888"; ctx.strokeRect(w.x, w.y, w.w, w.h); },
  handle(e) { if (e.type === "down" && e.key === "ok") { spin(); return true; } return false; },   // pointer events arrive in logical units
  onPress() { spin(); },
});
m.add(dial);
```

## Touch and the virtual joystick { #touch }

`kino.input` gives touch only `tap`, `hold`, `release` and `swipe`. For **multi-touch** the kit reads the WebView's raw DOM
pointer events, tracking every finger by id, and adds a **virtual joystick** and **on-screen buttons** that merge into
`input()`:

```js
import { pointers, input, joystick, touchButton } from "./kit/index.mjs";

const P = pointers({ target: canvas, toLogical: (x, y) => ({ x: (x * kino.device.dpr - view.offsetX) / view.scale, y: (y * kino.device.dpr - view.offsetY) / view.scale }) });
const keys = input({ pointers: P });

// Create touch buttons BEFORE floating joysticks: a button claims the pointer that lands on it.
const jump = touchButton({ x: 270, y: 140, r: 24, label: "A", key: "ok", input: keys, pointers: P });
const stick = joystick({ x: 50, y: 130, radius: 30, deadzone: 0.15, input: keys, pointers: P });   // fixed
// floating: appears where the thumb lands in the left half: joystick({ side: "left", viewW: () => view.viewW, input: keys, pointers: P })

// in update(): const { dx, dy } = keys.joystick();   // D-pad, arrows and the stick as one -1..1 pair
// in draw():   stick.draw(ctx); jump.draw(ctx);
// P.onDown((q) => ...) / onMove / onUp give every finger: { id, x, y, startX, startY, type: "touch" | "mouse", pressed }
```

The controls hide themselves, and ignore touches, once the last input came from a remote, keyboard or gamepad (`showOn:
"always"` keeps them). Buttons accept a `sprite` instead of a `label`; the stick takes `style: { color, alpha }`.
`stick.dx`, `dy`, `angle`, `strength` and `active` read it directly.

## Tilt and shake: `tilt` and `shake` { #motion-input }

On top of [`kino.motion`](#kino-motion). Every helper on one page shares the sensors, and the last helper to go stops
them.

```js
import { input, tilt, shake } from "./kit/index.mjs";

const keys = input();
const steer = tilt({ deadzone: 3, maxAngle: 30, input: keys });   // tilt as a stick, merged into keys.joystick()
steer.calibrate();                                                // the current pose is level
const stopShake = shake({ threshold: 15, cooldownMs: 1000 }, () => shuffle());
// later: steer.dispose(); stopShake();
```

- `tilt(o)`: `dx` (-1 left .. 1 right) from roll and `dy` (-1 up .. 1 down) from pitch, in degrees from the calibrated
  pose. `{ deadzone = 3, maxAngle = 30, input }`: with `input` it merges into `joystick()`.
- `shake(o, cb)`: calls `cb()` when the device is shaken (acceleration beyond gravity over `threshold` m/s², at most once
  per `cooldownMs`). Returns a function that stops it.

## Text: bitmap fonts and `t()` { #text }

Bring a **web font** (`woff2`, `woff`, `ttf`, `otf`; load it with a `@font-face` in your CSS) or a **bitmap font from
your own art**: AngelCode BMFont as text, XML or the JSON that common tools export (the first page image). Ship the
descriptor as `.fnt` (text), `.xml` or `.json`.

```js
import { bitmapFont, drawText, measure, t, kinoTheme } from "./kit/index.mjs";

const fnt = bitmapFont(await (await fetch("fonts/pixel.fnt")).text(), assets.images.pixelFont);
drawText(ctx, fnt, "Score 120", 8, 8);                                              // top-left at (x, y)
drawText(ctx, "24px MyFont", t({ es: "Fin del juego", en: "Game over" }), 160, 90, { align: "center", maxWidth: 200, color: "#fff" });
const size = measure(fnt, "Hello world", { maxWidth: 100 });                         // { width, height, lines }
```

- Both kinds support word wrap, alignment (`left`, `center`, `right`), `lineHeight` and kerning. A bitmap font keeps the
  colours of its own art (`color` applies to CSS fonts).
- `t({ es: "...", en: "..." })` returns the string for `kino.device.lang` (a subtag such as `es-419` matches `es`; falling
  back to `en`): wrap every visible text with it so the game shows in Spanish and English.
- `kinoTheme()` builds a style object from Kino's theme tokens (`kino.device.theme`) for `menu({ style })`, if you want
  the game to look like the app.

## Sound, music, records and video { #sound }

```js
import { sound, audio, records } from "./kit/index.mjs";

const sfx = sound({ jump: "sounds/jump.ogg", coin: "sounds/coin.ogg" });   // Web Audio effects; suspends on pause
await sfx.ready;
sfx.play("jump");
await sfx.setMuted(true);                                                   // the mute persists in kino.storage

// Music streams from an <audio> element (a 3-minute track is never decoded to memory), over the same audio graph.
const snd = audio(sfx, { music: { menu: "sounds/menu.ogg", level: "sounds/level.ogg" } });
await snd.ready;                                                            // loads the saved volumes
snd.music.play("menu", { loop: true, fadeMs: 400 });
snd.music.crossfade("level", 1000);                                         // fade out the current track, fade in the next
snd.music.stop(500);
await snd.setVolume("music", 0.6);                                          // "master" | "music" | "sfx", 0..1, saved in kino.storage (synced)

const best = records("my-game.records", 10);                                // top-N scores in kino.storage (synced)
const rank = await best.add(120);                                           // 1-based rank, 0 when it did not make the list
const top = await best.top();                                               // number[], best first
```

Music pauses on `onPause` and comes back on `onResume`. `audio()` listens to `kino.app.onAudioFocus` and pauses, ducks or
resumes the music by itself.

**Video cutscenes**: `mp4` or `webm` files of your own, full screen over the canvas, streamed by Kino with range requests:

```js
import { cutscene } from "./kit/index.mjs";

const scene = cutscene("video/intro.mp4", { skippable: true, volumes: snd.volumes, muted: sfx.muted, onEnd: (r) => {} });
const { skipped, failed } = await scene.done;   // OK, A, start or a tap skip it; scene.skip() does too
```

It pauses and resumes with the game, follows Kino's audio focus as `audio()`'s music does, plays at the kit's master volume
and stays silent when `muted`. A video that can't play ends with `failed: true`, so a bad file never traps the game. The
press that skips also reaches your own input listeners: ignore input until `done`.

## Achievements, debug tools and effects { #achievements }

**Achievements** are stored in `kino.storage` (so they sync), with an unlock toast and a ready-made list menu:

```js
import { achievements, achievementToast, achievementsMenu } from "./kit/index.mjs";

const ach = achievements({
  first: { title: { es: "Primer salto", en: "First jump" }, description: { es: "Salta una vez", en: "Jump once" } },
  coins: { title: "Collector", goal: 50, icon: coinImage, hidden: true },
});
await ach.ready;
await ach.unlock("first");               // true only the first time
await ach.progress("coins", 12);         // the ABSOLUTE value so far, not an increment
ach.onUnlock((a) => {});                 // returns an unsubscribe function
const toast = achievementToast(ach, { duration: 3000 });   // each frame: toast.update(dt); toast.draw(ctx, view.viewW)
const list = achievementsMenu(ach, { fit: view, onBack: () => manager.pop() });   // a menu(); call list.dispose() when done
```

**Debug tools** cost nothing while hidden:

```js
import { fpsMeter, debugOverlay } from "./kit/index.mjs";

const fps = fpsMeter({ size: 120 });                        // fps.frame(dt) each tick; fps.stats() -> { fps, p50, p95, max, drawMs }
const dbg = debugOverlay({ world: w, physics: sim, rigid: rw, pointers: P, camera: cam, key: "F3", fps });
window.addEventListener("keydown", (e) => dbg.onKey(e.code));   // F3 toggles; dbg.toggle() / dbg.visible work too
// draw last: dbg.draw(ctx) paints collider outlines, body velocities and contacts, rigid outlines, pointers, the camera, the layers, the fps meter
```

**Post-effects and 2D lights** (opt-in, WebGL 1; import `./kit/postfx.mjs`): your game keeps drawing on its 2D canvas and
`postfx` runs shader passes over it. Without WebGL (or after a shader failure) `available` is false and everything is a
no-op. Every `render()` uploads the whole canvas to the GPU, so on weak TV boxes keep the list short.

```js
import { postfx } from "./kit/postfx.mjs";

const fx = postfx(canvas, { effects: ["bloom", "lights", "crt"], layout: view, vignette: { strength: 0.5 } });
// effects: crt, scanlines, vignette, blur, bloom, grade, lights (run in the order listed)
fx.lights.add({ x: 100, y: 80, radius: 90, color: "#ffcc88", intensity: 1 });   // at most 8
fx.set("lights", { ambient: 0.2 });
// each frame, after drawing: fx.render();   fx.destroy() when done
```

## 3D: three.js, Babylon or PlayCanvas { #three-d }

A 3D library is ordinary JavaScript plus WebGL, and both work in the page. What changes is that the page is offline and
walled, so everything the library would fetch from a CDN must be among your own files.

- **Vendor the library in `game/`.** No CDN, no `npm` at run time: copy the built ES module (three.js:
  `build/three.module.min.js` and the `three.core.min.js` it imports; Babylon: `babylon.js` or the `@babylonjs/core` ES
  build; PlayCanvas: `playcanvas.mjs`) and the addons you use (three's `examples/jsm/...`) next to your game, keeping the
  library's license file with them.
- **Imports are relative** (`import * as THREE from "./lib/three.module.min.js"`) or go through an **import map**, which
  lets upstream addons keep their bare `from "three"`:

    ```html
    <script type="importmap">{ "imports": { "three": "./lib/three.module.min.js", "three/addons/": "./lib/addons/" } }</script>
    <script type="module" src="main.js"></script>
    ```

    The import map is an inline script: Kino gives it the page's nonce like any other. Dynamic `import()` works too, so a
    heavy library can load only when the 3D part starts.

- **Models and textures.** Besides `png`, `jpg`, `webp` and `json`, a game may ship:

    | Extension | What it is | Served as |
    | --- | --- | --- |
    | `glb` | binary glTF (everything in one file) | `model/gltf-binary` |
    | `gltf` | glTF as JSON | `model/gltf+json` |
    | `bin` | a `gltf`'s buffers | `application/octet-stream` |
    | `ktx2` | compressed textures | `image/ktx2` |
    | `hdr` | environment maps | `image/vnd.radiance` |

    They are data: served with that exact type and `nosniff`, read by the loaders with `fetch`, never parsed or shown as a
    page, and they count toward the same limits as any file (64,000,000 bytes each, 128,000,000 bytes in all; bigger
    levels can go in [downloadable chapters](games.md#packs)). Keep a `gltf` and its `bin` and textures in the same folder
    so their relative URIs resolve.

- **Decoders: Draco, KTX2/Basis, meshopt.** Ship the decoder files in your game and point the loader at them: three's
  `dracoLoader.setDecoderPath("lib/draco/")` (with `draco_decoder.js`, `draco_wasm_wrapper.js` and `draco_decoder.wasm`
  from `examples/jsm/libs/draco/gltf/`) and `ktx2Loader.setTranscoderPath("lib/basis/")` (with `basis_transcoder.js` and
  `basis_transcoder.wasm`); PlayCanvas's `WasmModule.setConfig(...)` and Babylon's Draco and KTX2 decoder URLs likewise,
  since their defaults point to a CDN. Decoders run in **Web Workers made from `blob:` URLs** and compile
  **WebAssembly**: both are allowed. A worker has the same wall as the page: it can `fetch` your own files and nothing
  else.
- **Input.** On a TV there is no pointer: drive the camera from `kino.input` keys (or the kit's `input()`), and add touch
  and mouse drag through the kit's `pointers()` or plain pointer events (they reach the page). For mouse look use
  [`kino.input.capturePointer(true)`](#cursor), not `requestPointerLock`.
- **Lifecycle.** A library's own render loop (`renderer.setAnimationLoop`, Babylon's `runRenderLoop`, PlayCanvas's
  `app.start`) does not pause by itself: stop it in `kino.app.onPause` and start it in `onResume`, or render from the
  kit's `loop()`, which does both.
- **Performance on TV boxes.** Many boxes have a small GPU and a 4K screen: render at 720p or below
  (`renderer.setPixelRatio(1)` and a capped size, or the engine's resolution scale), keep lights few and shadows off or
  small, prefer KTX2 textures and low-poly glTF, skip post-processing, and show a frame counter while you tune. three.js
  r163 and later need WebGL 2; Babylon.js still falls back to WebGL 1.
- **The page rules still apply**: no `<link>` elements (a library's sample `index.html` usually has a stylesheet link:
  move it into `<style>`), no inline `on*` handlers, no `document.write`, and nothing from another host
  ([rules for the page](games-limits.md#page-rules)).

To make models (Blender) or find them with your assistant, and to check their licence, see
[Tools and MCP servers](games-tools.md#threejs-models).

The [engine check](games.md#engine-check) has a "3D (three.js)" tile: three.js r185 vendored in `game/lib/`, loaded
through an import map, showing a glTF model made by its `make-model.mjs`.

## WebAssembly engines { #wasm }

An engine compiled to WebAssembly (Emscripten, Godot's web export, a Doom port...) fits: a `.wasm` file and its data file
(Emscripten's `.data`, a `.wad`, a Godot `.pck`) may each be up to 64,000,000 bytes, and Kino streams every file to
storage as it downloads, so a big file costs disk, not memory.

- **Build single-threaded.** A threaded build (`-pthread`, `SharedArrayBuffer`, Godot's default "threads" export) needs
  cross-origin isolation (`Cross-Origin-Opener-Policy` and `Cross-Origin-Embedder-Policy` headers), which the game's page
  does not get: build without threads (Emscripten without `-pthread`; Godot 4 with the "Thread Support" export option
  off).
- **Load from your own files.** The engine fetches its `.wasm` and data file from the page's own origin
  (`fetch("engine.wasm")` and the like), which works for every declared file. Read `.data`, `.wad` and `.pck` as
  `arrayBuffer()`.
- **Content the game can do without at first** (more levels, music) is a better fit for a [chapter](games.md#packs) than
  for the install.
- **Clean up the engine's exported page.** Godot, Unity, Construct and Emscripten shells usually ship a
  `<link rel="icon">` or stylesheet link and `onload=`/`onclick=` attributes. Remove the links (move the CSS into
  `<style>`) and turn the attributes into `addEventListener` calls before you build the file list
  ([rules for the page](games-limits.md#page-rules)).
