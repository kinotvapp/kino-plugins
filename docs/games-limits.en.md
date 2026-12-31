# Limits, the network wall, rooms and publishing { #games-limits }

!!! note "Available with Kino 1.1.0"
    Everything on this page is apiVersion 41 (Kino 1.1.0), except `devices`, which is apiVersion 42 (also Kino 1.1.0).
    The other Kino Games pages: [Kino Games: what it is](games-start.md), [Your first game and the manifest](games.md),
    [The canvas and the game kit](games-canvas.md) and [Tools and MCP servers](games-tools.md).

## Every number { #limits }

The values come from `contract.json` (`manifest.screen.web` and `kinoWeb`); the kit reads them from there.

| What | Limit |
| --- | --- |
| Files per game | 200 |
| One file | 64,000,000 bytes |
| All files together | 128,000,000 bytes |
| The files index (`kino-files.json`) | 2,000,000 bytes |
| The manifest | 16 KB (that is why the index exists) |
| A path | 200 characters |
| Chapters (`packs`) | 32 per game, 64,000,000 bytes each, 512,000,000 bytes in all; under 32,000,000 in total also download on mobile data; a network error is retried 5 times |
| `screen.label` | 20 characters |
| Android System WebView | 124 or newer |
| `kino.app.ready()` | the loading screen hides by itself after 10 s |
| `kino.storage` | 256 KiB for the plugin, shared with its JavaScript, synced; `ttlMs` 1 to 2,592,000,000 |
| `kino.app.prompt` | `title` and `hint` 80 characters, the text 1 to 200 characters, one at a time |
| The person's press | 2 s; one press is good for one `go`, one `pick`, one room `open`/`join` or one `kino.script.call` as an action |
| `kino.image` | 8,000,000 bytes and 4096 px a side per picture, a quarter of Kino's memory (at most 48 MB) per session, 16 loads waiting, 30 loads every 10 s |
| `kino.plugins` | 64 KB argument, 30 calls per door every 10 s, 10 s per call, 4 at once per page (`rate_limited`, never queued) |
| `kino.script.call` | 20 s per call, 10 calls a second, 4 at once; a name of 1 to 32 characters; an error of at most 200 characters |
| `kino.web.post` | 32 posts (8 MiB) waiting for the page |
| Requests waiting | 64 requests or 16 MiB of them still waiting for Kino's answer: the next one rejects `rate_limited` at once |
| Haptics | pulse at most 500 ms, pattern at most 20 entries and 5,000 ms, at most 10 calls a second |
| `kino.motion` | 60 Hz (`"game"`) or 15 Hz (`"ui"`) |
| A sprite sheet | refused at load past the device's texture size (4096 px by default) |
| Room message | at most 8,192 bytes and 4 levels ([Rooms](rooms.md#room-limits)) |
| A game's room code | 8 to 12 digits |

### Extensions and paths { #files }

| Rule | Value |
| --- | --- |
| Extensions | `html htm js mjs css json txt png webp jpg jpeg gif svg ogg mp3 wav m4a woff2 woff ttf otf fnt xml tmj tsj mp4 webm wasm glb gltf bin ktx2 hdr data wad pck` |
| Paths | relative, at most 200 characters, segments of letters, digits, `.`, `_` and `-`, no `.` or `..` segment, no absolute path, no backslash, unique ignoring case (game files and every chapter file together), never starting with `_kino/` (any case: Kino's own addresses, such as `/_kino/img/`) and never with a `packs/` first segment (any case: that folder is the chapters') |
| A file | not empty |

Any other extension refuses the install with a clear author error; `npm run build` says it too, before you publish. A
`.md` next to the game is skipped, not refused. Ship a Tiled map as JSON, `.tmj` or `.json`
(with its tilesets in `.tsj` or inside the map); the kit does not read the XML `.tmx`/`.tsx`.

## Rules for the page { #page-rules }

A game page reaches no network. Kino enforces that with a strict policy, and a few ordinary web habits don't work there.
`node sdk/validate.mjs .` refuses what Kino refuses and warns about what Kino blocks while the game runs.

- **No `<link>` elements at all**, whatever their `rel`: Kino answers 403 for any `.html`, `.htm`, `.svg` or `.xml` file
  that has one. Put CSS in `<style>` or load it with `@import url(style.css)`, and fonts with `@font-face`.
- The same 403 applies to markup with a frame tag, `srcdoc`, an XML `<!ENTITY>` or `<!ATTLIST>`, `<?xml-stylesheet?>`,
  `x-dns-prefetch-control`, speculation rules, or a NUL/ESC byte. Save files as UTF-8.
- **No inline handlers** (`onclick="..."`, `onload="..."`): they never run. Use `addEventListener`.
- **No `javascript:` URLs**, in links, `location` or `iframe.src`: they never run.
- **No `document.write` or `writeln`**: they throw. Build the DOM with `createElement`, or with `innerHTML` (an HTML
  string that names a link, `srcdoc` or an XML entity throws there too).
- **No `XMLHttpRequest` documents**: `responseType = "document"` throws and `responseXML` is `null`. Use `DOMParser` on
  the text.
- **No frames, objects or embeds** (`<iframe>`, `<frame>`, `<object>`, `<embed>`): the page is one document. Kino answers
  403 for markup with one of those tags, and `createElement("iframe")` (or `frame`, `object`, `embed`, in any namespace,
  or a custom element extending one) throws. Use canvas or DOM layers, and separate scenes to keep parts of the game
  apart.
- **Pasted or dropped HTML is ignored**: a drop that carries HTML is cancelled, and an HTML paste reaches the game as
  plain text inserted by Kino: your own paste handler doesn't run for it. Plain-text pastes and drops are untouched.
- **Inline `<script>` in your `.html` is fine**: Kino adds a fresh nonce to each one when it serves the page. A script you
  create at run time needs that nonce too: `s.nonce = document.currentScript.nonce` (read it while your inline script
  runs), or load it from a file (`s.src = "level2.js"`).
- **Engine exports** (Godot, Unity, Construct, Emscripten shells) usually ship a `<link rel="icon">` or stylesheet link
  and `onload=`/`onclick=` attributes. Remove the links (move the CSS into `<style>`) and turn the attributes into
  `addEventListener` calls before you build the file list.

## The network wall { #network-wall }

**The page has no network. Not even to the plugin's declared hosts.** This is by design: Kino has no server of its own
and a fixed list of hosts, and a web page can do far more than the plugin engine.

| What the page tries | What happens |
| --- | --- |
| `fetch` or `XMLHttpRequest` of **your own declared files** | Works (the kit loads JSON that way). |
| Dynamic `import()` of your `.js` / `.mjs` files | Works. |
| Web Workers (also from `blob:` URLs) and WebAssembly | Work, behind the same wall: a worker can fetch your files and nothing else. |
| `fetch`, `XMLHttpRequest` or `WebSocket` to any other address | Fails. |
| `RTCPeerConnection` | Fails. |
| An `https://` image, script or stylesheet from another site, or remote CSS through `@import` | Fails. A remote picture comes through [`kino.image.load`](games-canvas.md#kino-image): Kino fetches it, the page never does. |
| Service workers | Fail. |
| `fetch` or `WebSocket` inside a Worker | Fail, as in the page. |
| Frames, `<object>` / `<embed>`, an XHR document, `document.write` | Refused ([rules for the page](#page-rules)). |
| Pop-ups, navigating off the page, downloads | None. |
| Camera, microphone, location | None. |
| Cookies | None: save in [`kino.storage`](games-canvas.md#kino-storage) (or `localStorage`, which is backed by it and syncs). |

- The page is served from a private origin (`https://<hash>.game.kino.invalid/`) and only the **exact paths you
  declared** are answered; everything else is a 403 or a 404.
- Bundle every library, font and sound into your files: there is no CDN.
- What needs the Internet is done by your `plugin.js`, which runs in the plugin engine with its hosts and approved
  capabilities, and the page asks it through [`kino.script`](games-canvas.md#kino-script). Anything friends share goes
  through [`kino.room`](#rooms).
- The wall was measured on **Android System WebView 124**: on an older WebView, or one whose version Kino can't read, the
  game never opens and Kino tells the person to update "Android System WebView".
- The **Network** and **Network 2** tiles of the [engine check](games.md#engine-check) try each of these paths on your
  device (and more: network hints from JavaScript, sockets in `window.open`, top-level `data:` and `blob:`,
  `setHTMLUnsafe`, a three-argument `document.open`...) and show each one as blocked or reached.

## Rooms and multiplayer { #rooms }

`kino.room` is the [plugin's own `kino.room`](rooms.md#room) exposed to the page, with the same rules, limits and error
codes: a short-lived mailbox **hosted on one person's device**, polled about once a second. That is good for scores and a
two-person challenge ("see the other's live score"), not for real-time play. There is no lasting leaderboard; outside a
challenge only the personal record (synced) remains.

A room needs the `room` capability in the manifest, with its red consent line the person approves
([consent](rooms.md#consent)); and since it is a capability beside `screen`, the game declares `hosts` again. Until the
person approves it, the calls reject `permission_denied`: handle that rejection and let the game work without a room.

```js
// Host: open a room and show the words and the code to the friend.
const { words, code, expiresAtMs } = await kino.room.open({ ttlMin: 30, max: 2, name: "Ana", codeDigits: 8 });

// Guest, on another device: pass the host's words. Kino asks the person for the code in its own dialog.
const joined = await kino.room.join({ words, name: "Luis" });   // keep joined.handle

// Either side: send your score (an object, at most 8,192 bytes).
await kino.room.send({ score: 120 });
await kino.room.send({ score: 120 }, { to: "all", session: joined.handle });

// Poll about once a second; pass the last answer's `last` as `since`.
let since = 0;
const timer = setInterval(async () => {
  const box = await kino.room.inbox({ since });
  since = box.last;
  for (const ev of box.events) if (ev.kind === "msg") showRivalScore(ev.payload.score);
}, 1000);

const people = await kino.room.members();      // [{ memberId, name, host }]
const st = await kino.room.state();            // { role: "host" | "guest" | "none", joined, hosted }
await kino.room.close();                       // end it (the host) or leave it (a guest)
```

| Call | Notes |
| --- | --- |
| `open(options?)` | `{ ttlMin?, max?, name?, codeDigits? }` → `{ code, words, expiresAtMs }`. Only from the person's press, and one press opens once. `codeDigits` 8 to 12 in a game. |
| `join({ words, name? })` | → `{ handle, memberId, host: { name }, expiresAtMs }`. Only from the person's press; **no `code`** ([below](#room-code)). |
| `send(payload, { to?, session? })` | A JSON object of at most 8,192 bytes and 4 levels. No press needed. |
| `inbox({ since?, limit?, session? })` | → `{ events, last, more, reachable }`. No press needed. |
| `members({ session? })` | → `[{ memberId, name, host }]`, never an address. No press needed. |
| `close({ session? })` | Ends the room (the host) or leaves it (a guest). No press needed. |
| `state()` | → `{ role, joined, hosted }`. No press needed. |

The functions, the events (`msg`, `join`, `leave`, `closed`), the limits and the error codes (`room_denied`,
`room_closed`, `room_full`, `room_unreachable`, `room_busy`, `rate_limited`, `permission_denied`, `bad_request`) are all
in [Rooms over the Internet](rooms.md#room).

### The three rules of a game's rooms { #room-code }

A game's rooms may meet people the person doesn't know, so they have three rules other plugins' rooms don't. They hold for
the whole plugin, not only its page: the plugin's own script (`web_<name>`, `screenEvent`...) gets the same code length,
and its `kino.room.join` is refused with `permission_denied` (only the page's join, through Kino's dialog, joins).

1. **The code comes from the person, never from the page.** `join` takes `{ words, name? }` only (a `code` is refused with
   `bad_request`). The press opens Kino's own dialog, headed "«your plugin» quiere unirte a una sala", where the person
   types the code the host showed them; the join runs with that. The page gets the join's answer, or an error:
   `cancelled` when the person backed out, or the room's own code (`room_denied` for a wrong code, and so on). It never
   sees the code.
2. **Codes have 8 digits or more** (contract `kinoRoom.codeDigits.webMin`): `open({ codeDigits })` takes 8 to 12, and a
   game joins only with a code of 8 or more.
3. **Kino shows who is in the room.** While the game holds a room, a small chip ("Sala · 3 personas") shows for a few
   seconds each time the head count changes. Kino's pause overlay (Back) lists the members with the names the games
   chose, has *Salir de la sala* (this device leaves; a hosted room closes) and, for the host, *Expulsar* next to each
   guest. A kicked guest gets `leave` in everyone's inbox, and its own session ends (`closed`) on its next poll. A kick is
   not a ban: whoever still has the words and the code can join again. To keep someone out for good, leave and open a new
   room (new words, new code).

Treat every payload you receive as untrusted data: check its type, its exact fields and sizes, bound the texts and never
run it or draw it as markup. The room closes on `close`, at its time to live, or if Kino stays in the background for long.

### Other ways to play with others { #multiplayer }

- **Turn-based or by score**: a room is enough, polling `inbox` once a second.
- **With what another plugin offers**: a provider's [doors](games-canvas.md#kino-plugins) (for example a character's
  lines) arrive through `kino.plugins`, without the game declaring hosts.
- **With a service of your own**: your `plugin.js` can talk to your hosts (or open `kino.ws` when it declares `socket`),
  and the page asks it through [`kino.script`](games-canvas.md#kino-script); every capability you add shows on the
  install sheet.
- What happens between the same person's devices (saves, records, achievements) already syncs through `kino.storage`.

## Publishing { #publish }

A game is published like any plugin ([Publishing your plugin](publish.md)): a public GitHub repository with
`kino-plugin.json` at its root, the entry, `kino-files.json`, the `game/` folder and, if you have them, `packs/`. People
install it by typing `user/repository` and find it in the store when you meet [the steps to get listed](listed.md).

- **Raise `version` on every update** (a strictly higher `MAJOR.MINOR.PATCH`). Kino downloads the declared files again and
  checks every size and hash again. Run `npm run build` (or `npm run sign`) before every commit that touches `game/` or
  `packs/`: a stale list refuses the install.
- **Games in the store**: a plugin with `screen.web` is always filed under **games**, and the store shows it in the
  **Juegos** list. With [`devices`](games.md#devices) you decide whether it appears on the TV, the phone or both.
- **Name**: `screen.label` (at most 20 characters) is what the menu reads; `name` and `description` are what the store
  reads.
- **GitHub takes a while**: raw files are cached for about five minutes, so a change you just pushed can take that long to
  show.

### Review { #review }

Nobody approves community plugins by hand: the built-in store, Kino Plugins, builds its list every 10 minutes from the repositories that meet the rules, and the owner keeps a block list ([Get listed in Kino](listed.md)). What Kino does check,
always and on each person's device:

- the manifest, with the same rules as `node sdk/validate.mjs .`;
- every game file, its size and its sha256, at install and at every update (and every chapter, when it downloads);
- the v2 signature, when the plugin is signed;
- the network wall, while the game runs.

The install sheet shows the line "Trae un juego o página propia (sin internet), N MB" and, apart from it, every capability
you declare beside `screen`, in Kino's own words. What each author builds with their game is their own responsibility, as
with every plugin.

**Before you publish, check that:**

- `npm run build` (or `npm run sign`) ran after the last change, and `node sdk/validate.mjs .` shows no problems;
- the page has no `<link>`, inline `on*`, `javascript:`, `document.write`, frames or anything from another host;
- every visible text goes through `t({ es, en })`;
- the game plays with the arrows and OK on a TV (or declares `"devices": ["phone"]`) and with a finger on a phone (or
  declares `"devices": ["tv"]`);
- the game pauses on `onPause` (the kit's `loop()` does) and looks right in portrait and landscape (or locks the
  orientation);
- you tried it on a real device with `npm run push` ([developer mode](games.md#developer-mode)), including a TV box if
  the TV is among your platforms;
- you did not declare `storageLarge`, and `"hosts": []` when the capabilities are just `["screen"]`.
