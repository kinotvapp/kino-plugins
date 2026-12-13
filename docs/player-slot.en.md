# The player slot (`playerSlot`, apiVersion 23) { #player-slot }

!!! warning "What is new in apiVersion 38 needs Kino 0.9.97 or later (not released yet)"
    The phone surfaces (`surfaces`), `surface` in the context and `play` in a press's answer are apiVersion 38. That Kino is not
    released yet (the latest is 0.9.95): do not use them yet in a plugin you are going to publish. 0.9.97 is the number Kino's
    contract gives (`apiVersionFromApp["38"]`) and may change until it ships.

!!! note "Available from Kino 0.9.83"
    apiVersion 23 arrives with Kino 0.9.83. A Kino that does not
    have it refuses a manifest with the `playerSlot` capability or the `slot` block ("Este plugin necesita una versión más
    nueva de Kino"). To keep running on older Kinos, keep your `apiVersion` and add both as an [enhancement](enhancements.md)
    (`enhancements["23"]`: `"capabilities": ["playerSlot"], "slot": { ... }`).

A plugin can put up to **three small things in the top-right corner of the TV player**: a clock, a score, a logo, a button
that opens the plugin's [player panel](player-panel.md). Kino calls two functions of yours, `playerSlot(context)` to fill the
elements and `playerSlotAction({ id, context })` when the person presses a button, and draws what you answer with its own look.
Like a [screen](screens.md), you describe and Kino draws: no views, no colours, no pixels.

- **The TV only by default.** Without `surfaces` the phone's player is unchanged: no element, no call. From apiVersion 38 the
  block may also ask for the phone's video player and music player: see [Phone surfaces](#phone).
- **Movies, series and En vivo channels.** What changes on a channel is [below](#live).
- **Three elements on screen in all, across every plugin.** `fixed` ones first, then the ones that show with the controls;
  the person's plugin order (Ajustes, "Paneles del reproductor", the same list as the panel tabs) breaks ties and the rest are
  not drawn.
- **No new network destination.** The slot uses the hosts the plugin already declares; an `image` is loaded by Kino from any
  public https address.

The numbers on this page come from [`contract.json`](reference/contract.json) (`playerSlot`); the shapes are in
[`kino.d.ts`](reference/kino.d.ts) (`KinoManifestSlot`, `KinoSlotContext`, `KinoSlotAnswer`, `KinoSlotActionAnswer`).

## A first slot: a clock { #example }

The complete example is the **player clock** (version 1.2.0, apiVersion 38): the time and the date in Spanish or English, in one `overlay` text
element, with no network, on the TV and (with `surfaces`) on the phone's video and music players. **It needs Kino 0.9.97 or later (not released yet)**; for the TV only, drop `surfaces` and declare `"apiVersion": 23`. The person dresses it in the plugin's settings: time zone (the device's own by default), size, weight,
colour, background and position (see [Dressing a text](#dress)). Its modules live in `src/` and are bundled into `plugin.js` by
`scripts/build.mjs` (Kino loads one file).

Downloads: [`kino-plugin.json`](slot-examples/player-clock/kino-plugin.json) ·
[`plugin.js`](slot-examples/player-clock/plugin.js) · [`src/clock.js`](slot-examples/player-clock/src/clock.js) ·
[`src/index.js`](slot-examples/player-clock/src/index.js) · [`scripts/build.mjs`](slot-examples/player-clock/scripts/build.mjs)

**`kino-plugin.json`** (the essentials; the download has the full settings form, with its English texts and every option)

```json
{
  "id": "player-clock",
  "version": "1.2.0",
  "apiVersion": 38,
  "entry": "plugin.js",
  "hosts": ["kinotvapp.github.io"],
  "capabilities": ["playerSlot"],
  "slot": {
    "surfaces": ["tv", "phone", "music"],
    "elements": [{ "id": "clock", "kind": "text", "mode": "overlay" }]
  },
  "settings": [
    { "key": "timezone", "label": "Zona horaria", "labelEn": "Time zone", "type": "select", "default": "auto",
      "options": [{ "value": "auto", "label": "La del aparato (por defecto)", "labelEn": "This device's own (default)" },
                  { "value": "-5", "label": "UTC-5 · Colombia, Perú, Nueva York", "labelEn": "UTC-5 · Colombia, Peru, New York" }] },
    { "key": "size", "label": "Tamaño del texto", "labelEn": "Text size", "type": "select", "default": "normal", "options": [] },
    { "key": "weight", "label": "Grosor de la letra", "labelEn": "Letter weight", "type": "select", "default": "auto", "options": [] },
    { "key": "color", "label": "Color de la letra", "labelEn": "Letter colour", "type": "select", "default": "auto", "options": [] },
    { "key": "background", "label": "Fondo de la pastilla", "labelEn": "Pill background", "type": "select", "default": "default", "options": [] },
    { "key": "left", "label": "Horizontal", "labelEn": "Horizontal", "type": "select", "default": "0", "options": [] },
    { "key": "top", "label": "Vertical", "labelEn": "Vertical", "type": "select", "default": "0", "options": [] }
  ]
}
```

(`"options": []` stands for the list in the download: a `select` needs at least one option.)

**`src/index.js`** (the entry; `src/clock.js` turns a `Date` and `context.lang` into `"21:05\nWed Nov 4"`)

```js
--8<-- "slot-examples/player-clock/src/index.js"
```

- A plugin with only `playerSlot` and its `slot` block is complete: like `screen`, it plays nothing, so it needs neither
  `resolve` nor `search`.
- The manifest rules ask for at least one entry in `hosts`, so it names `kinotvapp.github.io`; the plugin never calls it.
- `playerSlotAction` is required by the capability even though the clock has no button (Kino never calls it here).
- `refreshMs: 60000` is the longest Kino allows: a clock that shows minutes asks once a minute.

```bash
node sdk/run.mjs player-clock playerSlot                              # the frame Kino would keep
node sdk/run.mjs --context '{"lang":"en-US"}' player-clock playerSlot  # in English
node sdk/validate.mjs player-clock                                     # an overlay-only slot shows no consent line
node sdk/run.mjs --config timezone=-5 player-clock playerSlot          # try a setting
```

## Phone surfaces: `surfaces` (apiVersion 38) { #phone }

!!! warning "Needs Kino 0.9.97 or later (not released yet)"

`surfaces` (optional, inside `slot`) lists where the slot is drawn: `"slot": { "surfaces": ["tv", "phone", "music"], "elements": [ ... ] }`.
Below apiVersion 38 Kino ignores it (the TV only), and an older Kino ignores the key.

| Surface | Where |
| --- | --- |
| `tv` | The TV player, video and music: exactly as before. |
| `phone` | The phone's video player (VOD only; a live channel on the phone has no slot for now): at the right end of the top bar, just left of Kino's own panel and cast buttons, only while the controls are visible (it fades with them). |
| `music` | The phone's music player: in the top row, right after the title and before Kino's own buttons, only while the controls are visible. |

- Absent or empty means `["tv"]`; an unknown value is ignored and duplicates collapse.
- On a phone surface **every element behaves as `overlay`**: a `fixed` element is drawn too, but only while the controls are
  visible, and never reserves screen space (its consent line is unchanged).
- The contract is the same everywhere: 1 to 3 elements, the same kinds, exports, refresh rules and timeouts, and three elements in
  all across plugins (fixed first).
- On the phone buttons are tapped (no D-pad focus) and a `text` shows one line at most. The whole row is capped so Kino's own
  buttons and the title keep room: at most 45 % of the screen width in portrait, 35 % in landscape. Kino draws no container
  around your content.
- The context carries `surface` (see [The context](#context)) so the plugin can adapt.

## The manifest's `slot` block { #manifest }

```json
{
  "apiVersion": 23,
  "capabilities": ["playerSlot"],
  "slot": { "elements": [
    { "id": "clock", "kind": "text", "mode": "fixed" },
    { "id": "open", "kind": "button", "mode": "overlay" }
  ] }
}
```

| Field | Rule |
| --- | --- |
| `elements` | 1 to 3 objects (a fourth is refused with `The "slot.elements" field must list 1 to 3 elements`). The count, the kinds and the modes are fixed here: your answers change content only. |
| `id` | Lowercase letters, digits, `-` or `_`, starting with a letter, 1 to 24 characters (`^[a-z][a-z0-9_-]{0,23}$`), unique in the block. Your answers use it as the key. |
| `kind` | `text`, `icon`, `image` or `button`. The answer for an element must be of its kind: a `text` element answered with an `icon` is dropped. |
| `mode` | `overlay`: floats over the video and shows **with the controls** (the controls of a movie or series; on a channel, the channel card). `fixed`: holds its place the whole time, paused or buffering too, and asks the person's approval ([consent](#consent)). |

- **The capability and the block need each other**: `The "slot" field needs the "playerSlot" capability`, `The "playerSlot"
  capability needs a "slot" block`. The capability exports `playerSlot` and `playerSlotAction`, both required (otherwise the
  install fails with "El plugin no carga: le falta ...").
- **`playerSlot` may be the plugin's only capability.** A slot-only plugin cannot declare `playerControl`: that one needs a
  `panel`.
- **When Kino draws nothing:** while a plugin panel is open, the audio and subtitles picker is open, a load error shows or the
  player is in picture-in-picture (an ordinary Kino dialog only dims the screen; the elements stay). An 18+ plugin draws only
  while the person's 18+ code is unlocked. `overlay` elements also wait for the controls: on a movie they hide with the
  controls, and while the screen is locked, a cast to a DLNA device is active or the person is marking a time.

## `playerSlot(context)`: what each element shows { #render }

```json
{ "items": [
    { "id": "clock", "text": "21:05\nmié 4 nov" },
    { "id": "mark", "icon": "star" },
    { "id": "logo", "image": "https://example.com/logo.png" },
    { "id": "open", "label": "Marcador", "icon": "tune" }
  ],
  "refreshMs": 30000 }
```

| `kind` | You answer | What Kino keeps and draws |
| --- | --- | --- |
| `text` | `text`: a string; newlines split lines | At most 2 lines (empty ones dropped, each trimmed), 2,000 characters before the split, control and direction characters removed. Never focusable. |
| `icon` | `icon`: one of Kino's [icon names](screen-components.md#icon-names) | The icon at 28 dp. An unknown name drops the item. Never focusable. |
| `image` | `image`: an https address on a public host (never an IP address, `localhost` or a local name) | Drawn small: about 40 dp high and at most 120 dp wide. Anything else drops the item. Never focusable. |
| `button` | `label` (at most 40 characters, control characters removed) and/or `icon` (a known name) | It needs at least one of the two valid. A round button (icon only) or a pill (with a label), focusable on the remote; icon-only reads "Botón del plugin" / "Plugin button" to a screen reader. |

- **`refreshMs`** is when Kino calls `playerSlot` again, counted from the end of the last call: below 2,000 it is raised to
  2,000, above 60,000 lowered to 60,000. Absent (or not a number) means it is never called again, which is fine for a button
  that does not change.
- **Nothing is repaired.** An id you did not declare, an item of the wrong kind, an unknown icon, a bad image and a button with
  nothing to show are dropped; a repeated id keeps the first valid one. If the answer is not an object with an `items` list,
  Kino keeps the last good frame (none the first time).
- **Items come out in declared order**, whatever order you answer in. An element you leave out is simply not drawn.

### Dressing a text and placing an element { #dress }

A `text` item may also say how it looks, and any item may say where it sits. The usual way is to offer them as ordinary
[settings](manifest.md) of your plugin, as the clock example does, and read them with `kino.config.get`.

| Field | On | Value | What Kino draws |
| --- | --- | --- | --- |
| `size` | `text` | `"small"`, `"normal"`, `"large"` or `"xlarge"` | 12, 14 (the default), 18 or 24 sp, on a line that grows with it; the pill grows with the letters |
| `weight` | `text` | `"extralight"`, `"light"`, `"normal"`, `"medium"`, `"semibold"` or `"bold"` | Inter's weight (200, 300, 400, 500, 600, 700) for every line. Absent: Kino's own, the first line Medium and the next Regular |
| `color` | `text` | `"#RRGGBB"` or `"#RRGGBBAA"` | The letters' colour. Never less than half opaque (a weaker alpha is raised to half) |
| `background` | `text` | `"#RRGGBB"` or `"#RRGGBBAA"` | The pill behind the text, instead of Kino's translucent black. `"#00000000"` (alpha 0) draws no pill |
| `left`, `top` | any item | whole numbers of dp | Nudges the element from its place in the row: `left` moves it right (negative: left), `top` moves it down (negative: up). Clamped to -400..200 and -40..300; anything that is not a number counts as 0 |

- **Each field is read on its own.** An invalid one (an unknown size or weight, `"red"`, `"#12345"`) is ignored: Kino draws
  its own for that field.
- **Kino keeps the text readable.** A `color` whose contrast against an opaque pill (or against Kino's dark one, when you give no
  `background`) is under 2:1 is dropped, and Kino's white letters turn black on a light opaque pill. A pill that is not opaque
  (alpha under 240) is never checked, because Kino cannot know what the video shows behind it.
- **A nudge keeps the space the element had**, so it can overlap its neighbour: nudge an element that sits alone.
- **The time zone is yours, not Kino's.** The clock example offers a "Time zone" setting whose default is the device's own
  clock; the others are fixed offsets from UTC (UTC-5, UTC+5:30...) that do not follow daylight saving time, because a plugin
  cannot rely on a time zone database in its sandbox.

### Timing, retries and the background { #timing }

- **Each call has 5 s.** Calls are serialized: never two at once for a plugin.
- **The first call can fail without losing the slot:** until Kino has one good answer it calls `playerSlot` again every 5 s, up
  to 4 more times, and then gives up for that playback. After the first answer, a failed or invalid call keeps the last frame
  and the `refreshMs` clock goes on.
- **Calls run unattended.** A `playerSlot` call (the first one included) never counts toward "No responde" (the strike of
  consecutive timeouts); a press does. So there is no breaker for refreshes either: a plugin whose `playerSlot` keeps timing out
  after its first frame is called again every `refreshMs` plus up to about 5 s, for as long as the playback lasts, keeping its
  last frame.
- **Not in the background.** Kino makes no `playerSlot` call while it is in the background (Home pressed, or a Kino page over the
  player) and calls again on return.

## `playerSlotAction({ id, context })`: a press { #action }

It runs when the person presses a button (OK on the remote, or a tap on a phone surface); `id` is the element's id. Kino calls it only for a declared button
that is on screen. Answer `null` or `{}` to do nothing, or:

```json
{ "openPanel": true, "player": { "pause": true } }
```

| Key | What Kino does |
| --- | --- |
| `openPanel` | `true` opens your plugin's player panel (the one your `panel` export draws: it needs a `panel` block, or a [contributed tab](player-panel.md#contributed-tab)). If the panel is already open it is not switched to your tab. Without a panel of yours in that player it is logged and ignored. |
| `play` (apiVersion 38; needs Kino 0.9.97 or later, not released yet) | `{ "ref", "kind", "id", "title", "adult"?, "positionMs"? }`: Kino replaces what is playing with that title **of your own plugin**, resolved through your normal `resolve` (the same host approvals and 18+ gate as opening it from a screen). Works on any surface, the TV too. `ref`, `kind` (`movie`, `music` or `podcast`: a series, an episode or a live channel is not a title to play), `id` (required), `title` (required) and `adult` are those of a screen's [`{ play }` go](screen-forms.md#go-play); `positionMs` (a whole number from 0; a start in the title's last stretch, by the resume policy's near-end rule, starts at 0 instead) starts it there, and without it the title starts where it would when opened normally. Only the person's press triggers it. With `play` and `player` in one answer, `play` wins and `player` is dropped (logged); a malformed `play` is dropped (logged) and nothing else changes; with `play` and `openPanel`, `openPanel` is dropped. A slot that draws on another plugin's title (or on a playback no plugin owns) may not `play`: it is dropped (logged). A `play` of the title already playing does nothing (its `positionMs` is not applied: use `player.seekToMs`). |
| `player` | An ordinary panel [`player` action](player-panel.md#player) (`seekToMs`, `pause`, `speed`, `resize`...), read by the panel's own reader and then by the same rules as a press in a panel: the plugin of the title playing keeps its fields, any other plugin only a seek (with the approved [`playerControl`](rooms.md#player-control) capability: a seek, `pause` and `speed`). Kino's gate applies (one seek or pause a second, nothing under a Kino dialog or while the person seeks, 30 controlled actions a minute), and a controlled action shows a notice naming your plugin. |

## The context { #context }

`context` is the player panel's context for the title playing (see [`panel(context)`](player-panel.md#context)) plus
`live: true | false` and, from apiVersion 38 (Kino 0.9.97 or later, not released yet), `surface: "tv" | "phone" | "music"`, the surface the slot is drawn on (so the plugin can adapt). Which one you get depends on what plays and who may know it:

| What plays | `context` |
| --- | --- |
| A title of **your own** plugin | The panel's full context: `kind`, `ref`, `title`, ids, position, your saved values... and `live: false`. |
| A title of **another** plugin (never 18+) | The contributed-panel context: an opaque `ref`, `foreign: true`, `source: { pluginId, name }`, and `live: false`. |
| A title that reaches no other plugin (18+, a title no plugin owns such as one of Kino's own sources, or a title Kino cannot confirm is the one playing) | The **bare** context: only `live`, `foreign: true`, `device`, `lang`, `features` and `surface`. **No `kind`**, not even movie or series: code that reads `context.kind` must cope with it missing. |
| An En vivo channel its provider confirmed | The live panel's context (`kind: "live"`, `live: true`, `channel`, `foreign`, `source`...), see [Your tab on a live channel](player-panel.md#live-kinds). |
| Any other En vivo channel | The bare context with `live: true`. |

Read `live` and `lang` (`es-CO`, `en-US`...: a clock writes its date in it) and treat everything else as possibly missing.

## On an En vivo channel { #live }

- **`fixed` elements always show; `overlay` ones show with the channel card** (the card that comes up on a zap and hides after
  about 3 seconds), and fade with it.
- **Reaching a button: the Menu key.** Up and Down keep zapping channels, so they cannot enter the row. Menu brings the card up
  and focuses the first button; Left and Right walk the buttons, Down or Back return to the video (Back does not close the
  player). While a button has focus the card stays up. **A remote without a Menu key, such as the Chromecast with Google TV's,
  cannot reach a live button**: do not make a live-only function depend on one.
- **A press on a channel can do very little.** On a channel a plugin always counts as another plugin, so Kino keeps only a seek
  (or with `playerControl` also `pause` and `speed`), and a channel has no timeline: `seekToMs`, `seekStepMs`, `speed`, `skip`,
  `markers` and `autoNext` are dropped with a log line, and `resize` is never kept for another plugin. What survives is **`pause`
  (true or false), and only with the approved `playerControl` capability**, which a slot-only plugin cannot hold. `openPanel`
  has an effect only when the channel's player offers plugin panel tabs; on a channel without them (an own M3U channel, for
  example) it is ignored and logged.

## On a movie or a series { #vod }

With the controls up, **Up from the progress bar** reaches the first button of the row; Left and Right move between buttons and
Down returns to the bar. With no button on screen (only texts, icons and images, or no slot plugin) Up does exactly what it did
before. Text, icon and image elements are never focusable.

## How it looks { #look }

Kino draws every element with its own look, so none of the screen kit's style properties (`padding`, `color`, `style`...)
applies, and there is no focus `ring` or `key` to set.

- **A text** sits on a translucent dark pill: the player's small label size, white with a shadow (readable over bare video, since
  a `fixed` element shows with the controls gone), the first line Medium and the second Regular, with tabular figures so a
  ticking clock never changes the pill's width; past the width it ends with an ellipsis. Your answer may change the size, weight,
  colour and pill, and nudge it: see [Dressing a text and placing an element](#dress).
- **A button** is a round button (icon only) or a pill (with a label), on the same translucent fill until it has focus.
- **Order:** elements keep the order you declared, `overlay` ones to the left of `fixed` ones, so a fixed element never moves
  when the overlay ones come and go.

Kino's own type changed in the same release (lighter weights in its own screens); the slot keeps the look described here, and
[plugin screens](screens.md) keep the type scale they always had: headings are still bold.

## Consent and the switch { #consent }

- **`fixed` is the one that asks.** A plugin with a `fixed` element shows a red line on its install sheet: "Mostrará algo suyo de
  forma permanente en el reproductor mientras ves un video" ("Will keep something of its own on screen in the player while you
  watch a video"). An update that adds a `fixed` element asks again, marked as new, and Kino never approves it on its own; a kit
  import starts it unticked. An overlay-only slot shows no line and needs no approval.
- **Per device.** A `fixed` slot's approval never carries over from a peer device or a backup: the person approves it again on
  each device.
- **The person's switch**, in your plugin's tab in Ajustes: "Dejar que muestre algo en el reproductor" ("Let it show something
  in the player"). It covers the whole device and syncs to the person's other devices; off, Kino stops calling you at once.
- **A press is the person's own action; a `playerSlot` call is not.** The context follows the same privacy rules as a panel's,
  and the bare one is all a title Kino cannot share gets.

## Testing it with the kit { #kit }

```bash
node sdk/run.mjs <folder> playerSlot [ref]                         # the frame: items in declared order, refreshMs clamped; drops on stderr
node sdk/run.mjs <folder> playerSlotAction <ref> <button id>       # the request: { openPanel, player, controlled, play }
node sdk/run.mjs --foreign <plugin id>[:<name>] <folder> playerSlot <ref>   # a title another plugin owns
node sdk/run.mjs --bare <folder> playerSlot                        # a private title's context (no kind)
node sdk/run.mjs --live-channel tdt:la1:La 1 <folder> playerSlot - # an En vivo channel's
node sdk/run.mjs --bare --live-channel tdt:la1:La 1 <folder> playerSlot -   # a channel Kino cannot confirm
node sdk/validate.mjs <folder>                                      # also prints the red consent line of a fixed element
```

- `--context '<json>'` merges your JSON over the kit's fake context (for example `{"lang":"en-US"}`). The ref is `-` with
  `--live-channel` or `--bare`.
- `validate` checks the `slot` block against the contract and that the entry exports `playerSlot` and `playerSlotAction`, and
  (with `--run playerSlot`) calls the export and reads its answer as Kino does.
- The kit cannot say how a frame looks on a TV: for that, install the plugin on a device with a remote.

See also [Test it locally](test-locally.md) and [The player panel](player-panel.md).
