# Screen reference: data, style and recipes { #screen-reference }

!!! note "Available with Kino 0.9.74"
    Available from Kino 0.9.74. An older Kino refuses these plugins with
    «Este plugin necesita una versión más nueva de Kino»; to keep reaching people on an older version use
    `enhancements` (see [Screens without raising your apiVersion](enhancements.md)).

This is the third part of the component catalogue for plugin [screens](screens.md):

- [Layout, content and actions](screen-components.md): `Column`, `Row`, `Card`, `Text`, `Image`, buttons, `ListTile`,
  Kino's title cards and the local `ui` operations.
- [Forms, overlays and navigation](screen-forms.md): `Form`, the inputs, `bind` and `config`, pop-ups, banners and
  `go`.
- **This page**: how data and events flow (state, inputs, events, answers, timers), the per-size values, the
  Flutter-style names, every style property and token, the limits, and recipes to copy.

The guide, [Screens](screens.md), explains the manifest's `screen` block, the `screen()` and `screenEvent()` exports, TV
focus and how to test with the kit. The [gallery example](https://github.com/kinotvapp/kino-plugin-ui-gallery) runs
every component.

## Data and behavior { #data-and-behavior }

### State { #state }

**The state lives in Kino.** Your runtime closes after a while idle, so nothing you keep in a variable survives: Kino keeps
the screen's state, hands it to every call, and calls `screen()` again after every answer that carries a `state` patch. A
patch is merged key by key (`null` removes a key). At most 64 KB; it lives for this opening only (keep what must survive
in `kino.storage`). `screen()` is a pure view: no network work there.

```json
{ "state": { "count": 3, "selected": null } }
```

### Inputs (`state.inputs`) { #inputs }

`state.inputs` holds every input on screen by key: what the person or your code set, else the value the tree shows. To set
what a field shows, answer `{ state: { inputs: { <key>: value } } }`: it shows at once and fires no event.

| Input | Value in `state.inputs` | Form rules | `bind` holds |
| --- | --- | --- | --- |
| [`TextField`](screen-forms.md#text-field) | string | `required`, `minLength`, `maxLength`, `pattern`, `errorText` | `text` |
| [`TextField` (several lines)](screen-forms.md#text-area) | string | `required`, `minLength`, `maxLength`, `pattern`, `errorText` | `text` |
| [`DropdownButton`](screen-forms.md#dropdown) | the option's value or `null` | `required`, `errorText` | `select` or `text` |
| [`Switch`](screen-forms.md#switch) | boolean | `required`, `errorText` | `toggle` |
| [`Checkbox`](screen-forms.md#checkbox) | boolean | `required`, `errorText` | `toggle` |
| [`RadioGroup`](screen-forms.md#radio-group) | the option's value or `null` | `required`, `errorText` | `select` or `text` |
| [`Slider`](screen-forms.md#slider) | number | none | `text` |
| [`Chips`](screen-components.md#chips) | a value or `null` (a list with `multiple`) | `required`, `minLength`, `maxLength`, `errorText` | `select` or `text` |
| [`NumberStepper`](screen-forms.md#number-stepper) | its value as text (`"2.50"`) | `required`, `errorText` | no `bind` |

### Events { #events }

- One event at a time per screen; the next waits (at most 8 waiting), spaced 100 ms apart, never dropped for coming fast.
  A newer `onChanged` of the same field replaces an older one still waiting.
- The first call after the screen opens is the reserved `open`: load your data there and answer a `state` patch.
- A call has 20 s. A call that times out shows the screen's error state; three failures in a row too. A screen's timeout
  never counts toward the plugin's "No responde".

<a id="answer"></a>

### Answers { #answers }

What `screenEvent` (and a timer, a pop-up's `onClose`, a panel's `panelAction`) may answer. Every field is optional;
`null` means nothing to do. Some answers are not the person's, so they keep less: the answer to the reserved `open` drops
its `go` (except `go.screen`), a load-more's never changes the route.

| Field | What it does | In a timer's answer | In an `onClose` answer | In a panel in screen mode |
| --- | --- | --- | --- | --- |
| `state` | a patch merged key by key (`null` removes a key); then `screen()` runs again | kept | kept | kept |
| `dialog` | a pop-up dialog: `title`, `body` (text or nodes), at most 3 `buttons` | dropped | dropped | dropped |
| `sheet` | a bottom sheet on the phone, a side drawer on the TV: `title`, `body` | dropped | dropped | dropped |
| `menu` | a list of 1 to 8 actions: `items` of `{ label, icon?, onTap }` | dropped | dropped | dropped |
| `toast` | a short message: a string or `{ text, textEn?, role?, action?, ms? }` (`ms` 2,000 to 8,000, default 3,500) | kept | kept | kept |
| `toastEn` | the English twin of a string toast | kept | kept | kept |
| `go` | somewhere in Kino ([Navigation](screen-forms.md#navigation)) | dropped | dropped | kept |
| `route` | `{ push: name, params? }` or `{ pop: true }`: a screen of your own deeper in the canvas | dropped | dropped | dropped |
| `close` | `true` closes the screen | kept | kept | kept |
| `focus` | the key of the node that takes the focus | dropped | dropped | kept |
| `config` | your settings to write, at most 32 keys ([bind and config](screen-forms.md#bind-and-config)) | kept | kept | kept |
| `ui` | local operations (at most 8); an `open` waits for the tree the answer asks for | dropped | kept, without `open` and `focus` | kept |
| `share` | `{ key }`, apiVersion 17: that node as an image in the system share sheet ([Sharing an image](#share)); only the answer to the person's tap or submit | dropped | dropped | dropped |
| `stream` | text that arrives in pieces, Kino 0.9.99 (`caps` with `"stream"`): `{ key, request, format: "sse", pick, done, timeoutMs? }` ([Text streaming](screens.md#stream)); from Kino 0.9.99 it may carry `door: { alias, call, arg? }` instead of `request`/`format`/`pick` (`caps` with `"doorStream"`, [`stream.door`](screens.md#stream-door)); only the answer to the person's own tap or submit | dropped | dropped | dropped |
| `enableJob` | a job id, apiVersion 17: turns on Kino's own row of that job ([Kino's rows in Ajustes](jobs-and-shared.md#jobs-rows)), only after the person's tap; no answer turns it off | dropped | dropped | dropped |

### Sharing an image (`share`) { #share }

`share: { key }` in an answer draws one node of the screen as an image and opens the system share sheet: a card to send, not
a screenshot. It takes `apiVersion` 17; a lower plugin is refused and logged.

```js
screenEvent(event) {
  if (event.name === "share") return { share: { key: "card" } };
}
```

- **Only after the person's own tap or submit.** The answer to the reserved `open`, a timer, a load-more, a change or an
  `onClose` drops it, and so does a panel; so does an answer or a new tree that comes more than 5 s after the tap, and Back, a
  restart, a failure, a newer pop-up or a render that draws nothing in between. Each is logged.
- **The node** must be one the person can see now: in the current tree or an open pop-up's body; with `state` or `route` in the
  same answer, in the tree that answer asks for. A `hidden` node, one in a closed pop-up or accordion item, one on another page
  of [`pages`](screen-components.md#pages), a key naming a pop-up and an unknown key are dropped, logged.
- **A `pageView` is never shared whole.** Kino does not know which page the person swiped to, so a node that holds a `pageView`,
  its own key or an ancestor's, is refused, logged. Inside one, only its first page can be shared, and only when `initialPage`
  is 0.
- **18+ titles never go in an image,** even with the code unlocked: `TitleCard`, `TitleRail` and `TitleGrid` lose them. A node
  with nothing left is dropped, logged.
- **The image** is a PNG of 1080×1350 pixels, always drawn 360 dp wide and at font scale 1, so your layout does not move with
  the person's phone or font size. Your node gets the area above Kino's own line, clipped to it, in your screen's theme.
  Kino's line names your plugin (at most 24 characters), so a card never passes as Kino's own; nothing of yours can cover it.
- **Images** wait 3 s at most, then Kino's placeholder (or your `fallback`). Animations jump to their end. Buttons and fields
  draw, but do nothing; a `settings` node is not drawn.
- One at a time: a second tap while one is being made is dropped. If it fails, Kino says so in its own toast.
- The share sheet's title names your plugin; nothing is added to what the person writes. The file stays in Kino's private
  cache, read-only for the app the person picks, and goes at the next share. No capability and no permission line: the person
  taps and picks the app.
- **A TV has no share sheet:** it refuses `share`, logged, with no toast. Hide the button there (`kino.device`, `device: "tv"`).

<a id="every"></a>

### Lifecycle (`lifecycle`) { #lifecycle }

The tree's root may carry `lifecycle: { ready?, show?, hide?, close? }` (Kino 0.9.99, `caps` with `"lifecycle"`). The answer to
`ready` and `show` is filtered like a timer's; from `hide` only `state` applies; `close`'s (2,000 ms,
`lifecycleCloseBudgetMs`) is ignored. Details in [Screen lifecycle](screens.md#lifecycle).

### Timers (`every`) { #timers }

The root of a tree (or the manifest's `screen.every`) may carry `{ ms, event }` or a list of them: Kino sends that event
every `ms` while the screen is open, shown and Kino in front. A tick is nobody's press: its answer keeps only `state`,
`toast`, `close` and `config`; 3 failures in a row switch that timer off; ticks never count toward "No responde" and never
run while one of the person's events waits.

```json
{ "type": "Column", "every": { "ms": 30000, "event": "refresh" }, "children": [{ "type": "Text", "text": "Se actualiza cada 30 s", "textEn": "Refreshes every 30 s" }] }
```

<a id="responsive"></a>

### Per-size values { #per-size-values }

**Every style or layout property may be a per-size map** `{ compact?, medium?, expanded? }` (the Material window classes:
`compact` under 600 dp, `medium` 600 to 839, `expanded` 840 and up; a TV is `expanded`). A class missing from the map takes
the next smaller one present, else Kino's default. A node whose value is invalid **in any one class is dropped whole**, and
a map that mixes classes with other keys is dropped. `devices` and `sizes` draw a node only somewhere; `ctx.device` and
`ctx.size` let `screen()` return a different tree.

```json
{ "type": "GridView", "columns": { "compact": 1, "medium": 2, "expanded": 3 }, "gap": { "compact": 8, "expanded": 16 }, "padding": { "compact": 16, "expanded": 32 }, "children": [
  { "type": "Text", "text": "Solo en la TV", "textEn": "TV only", "devices": ["tv"] },
  { "type": "Text", "text": "Solo en ventanas anchas", "textEn": "Wide windows only", "sizes": ["expanded"] }
] }
```

<a id="aliases"></a>

### Flutter-style names { #flutter-style-names }

Authors who know Flutter find the same names. They are the documented spelling; the older lowercase names stay accepted
and both read to the same tree. Give one spelling: when a node has both, the Flutter-style one wins and the clash is
logged. Only nodes are renamed: the fields of an answer's `dialog`, `sheet` and `menu`, a dialog's `buttons`, a menu's
`items`, a banner's `action` and the entries of `options` and `tabs` keep `label` and `onTap`. Kino's own components
(`titleCard`, `titleRail`, `titleGrid`, `heroCard`, `emptyState`, `errorState`, `popup`, `settings`) keep their names.

| Flutter-style name | Older name | Implies |
| --- | --- | --- |
| `Column` | `col` |  |
| `Row` | `row` |  |
| `Stack` | `box` |  |
| `Card` | `card` |  |
| `Spacer` | `spacer` |  |
| `SizedBox` | `spacer` |  |
| `Divider` | `divider` |  |
| `SingleChildScrollView` | `scroll` |  |
| `GridView` | `grid` |  |
| `Text` | `text` |  |
| `Image` | `image` |  |
| `video` | `video` |  |
| `Icon` | `icon` |  |
| `Badge` | `badge` |  |
| `LinearProgressIndicator` | `progress` |  |
| `CircularProgressIndicator` | `loading` |  |
| `ListView` | `list` |  |
| `Button` | `button` |  |
| `ElevatedButton` | `button` | `variant: "primary"` |
| `TextButton` | `button` | `variant: "text"` |
| `IconButton` | `button` | `variant: "icon"` |
| `TextField` | `textInput` |  |
| `DropdownButton` | `dropdown` |  |
| `Switch` | `toggle` |  |
| `Checkbox` | `checkbox` |  |
| `RadioGroup` | `radioGroup` |  |
| `Slider` | `slider` |  |
| `Chips` | `chips` |  |
| `TabBar` | `tabs` |  |
| `AlertDialog` | `popup` | `kind: "dialog"` |
| `BottomSheet` | `popup` | `kind: "sheet"` |
| `PopupMenuButton` | `popup` | `kind: "menu"` |
| `Form` | `form` |  |
| `MaterialBanner` | `banner` |  |
| `ExpansionTile` | `accordion` |  |
| `Skeleton` | `skeleton` |  |
| `QrImage` | `qr` |  |
| `NumberStepper` | `stepper` |  |
| `DataTable` | `table` |  |
| `TableRow` | `tr` |  |
| `TableCell` | `td` |  |
| `FloatingActionButton` | `fab` |  |
| `ListTile` | `listTile` |  |
| `CircleAvatar` | `avatar` |  |
| `PageView` | `pageView` |  |
| `Scaffold` | `scaffold` |  |
| `AppBar` | `appBar` |  |
| `NavigationBar` | `navigationBar` |  |
| `TextField` with `multiline: true` or `maxLines` > 1 | `textArea` |  |

| Flutter-style property | Older name | Where |
| --- | --- | --- |
| `width` | `w` | any node |
| `height` | `h` | any node |
| `minHeight` | `minH` | any node |
| `mainAxisAlignment` | `justify` | any node |
| `crossAxisAlignment` | `align` | any node |
| `flex` | `weight` | any node |
| `borderRadius` | `radius` | any node |
| `onChanged` | `onChange` | any node |
| `onSubmitted` | `onSubmit` | any node |
| `hintText` | `hint` | any node |
| `hintTextEn` | `hintEn` | any node |
| `labelText` | `label` | any node |
| `labelTextEn` | `labelEn` | any node |
| `obscureText` | `secret` | any node |
| `onPressed` | `onTap` | a button only (elsewhere ignored, logged) |
| `flex` | `weight` | a `DataTable` column |

### Style { #style }

Style comes from fixed scales; a value off its scale is dropped, logged. The exception is the colours, shapes and tilt of
[Drawing](#drawing) (apiVersion 44, Kino 1.2.0 or later). Every node takes these.

| Property | Older name | Values | Per size |
| --- | --- | --- | --- |
| `padding` |  | 0, 4, 8, 12, 16, 24, 32, 48, or per side `{ x, y, top, end, bottom, start }` | yes |
| `margin` |  | 0, 4, 8, 12, 16, 24, 32, 48, or per side | yes |
| `gap` |  | 0, 4, 8, 12, 16, 24, 32, 48 | yes |
| `borderRadius` | `radius` | `none`, `small`, `medium`, `large`, `full`, or per corner `{ topStart, topEnd, bottomStart, bottomEnd }` (an omitted one `medium`) | yes |
| `width` | `w` | 16, 24, 32, 40, 48, 64, 80, 96, 120, 160, 200, 240, 320, 400, 480, 560, 640 | yes |
| `height` | `h` | 16, 24, 32, 40, 48, 64, 80, 96, 120, 160, 200, 240, 320, 400, 480, 560, 640 | yes |
| `minHeight` | `minH` | 16, 24, 32, 40, 48, 64, 80, 96, 120, 160, 200, 240, 320, 400, 480, 560, 640 | yes |
| `fill` |  | `true`: the parent's whole width | yes |
| `flex` | `weight` | 1 to 12: its share of a `Row` or `Column` | yes |
| `crossAxisAlignment` | `align` | `start`, `center`, `end`, `stretch`: across the main axis (on a `Text`, the paragraph) | yes |
| `mainAxisAlignment` | `justify` | `start`, `center`, `end`, `spaceBetween`, `spaceAround`: along the main axis | yes |
| `color` |  | `primary`, `secondary`, `surface`, `muted`, `warning`, `error`, `success`, `onPrimary`, `primaryContainer`, `surfaceVariant`; a `Text` or an `Icon` also a hex ([Drawing](#drawing)) | yes |
| `span` |  | 1 to 12 or `"auto"` (default), only in a `Row` with `wrap: true` | yes |
| `offset` |  | 0 to 11, only in a `Row` with `wrap: true` | yes |
| `maxWidthFraction` |  | 0.25 to 1 in steps of 0.05: at most that share of the parent's width (exactly, with `fill`) | yes |
| `alignSelf` |  | `start`, `center`, `end`, `stretch`: this child across its `Row` or `Column`, over the parent's `crossAxisAlignment` ([box and text properties](#box-and-text-properties)) | yes |
| `textAlign` |  | `start`, `center`, `end`, `justify`: the paragraph of a node that draws text (`Text`, `Button`, `Chips`, `TextField`, `TextField`, `ListTile`) | yes |
| `border` |  | `{ width?, color? }` on a box: width 0 to 8 dp (default 1), a colour role or a hex (default Kino's outline) | yes |
| `elevation` |  | 0 to 24 on a `Card` or a `Stack`: Kino's shadow (a card's tonal lift too) | yes |
| `background` |  | a colour role, a hex or a gradient: a box's fill (its content reads on it) ([Drawing](#drawing)) | yes |
| `minWidth` |  | 16, 24, 32, 40, 48, 64, 80, 96, 120, 160, 200, 240, 320, 400, 480, 560, 640 | yes |
| `maxWidth` |  | 16, 24, 32, 40, 48, 64, 80, 96, 120, 160, 200, 240, 320, 400, 480, 560, 640 | yes |
| `maxHeight` |  | 16, 24, 32, 40, 48, 64, 80, 96, 120, 160, 200, 240, 320, 400, 480, 560, 640 | yes |
| `positioned` |  | `{ top?, left?, right?, bottom?, width?, height? }` on a `Stack` child: dp or `"25%"` of the stack ([positioned stack](screen-components.md#positioned)) | yes |
| `opacity` |  | 0 to 1; below 0.38 the node takes no press and no focus ([animations](#animations)) | yes |
| `animate` |  | `{ duration?, curve? }` on a box or a positioned child: changes glide ([animations](#animations)) | yes |
| `polygon` |  | 3 to 16 points `[x, y]`, fractions of a box or an `Image`: its shape ([Drawing](#drawing)) | yes |
| `rotate` |  | -180 to 180 degrees around the centre, drawing only ([Drawing](#drawing)) | yes |
| `italic` |  | `true`: a `Text` in italic ([Drawing](#drawing)) | yes |

### Common properties { #common-properties }

Every node takes these besides its own and the style.

| Property | Type | Default | Per size | Notes |
| --- | --- | --- | --- | --- |
| `key` | string | `auto-<n>` | no | unique on the screen; required on inputs, pop-ups, an `ExpansionTile` and a dismissible banner; the `auto-` prefix is Kino's |
| `onTap` | action | none | no | a press (a button's is `onPressed`) |
| `onLongPress` | action | none | no | a long press; keep it for extras reachable another way |
| `onSwipeLeft`, `onSwipeRight` | action | none | no | additive, no new apiVersion: a sideways swipe (left = the next page); on the TV, Right / Left once focus has nowhere further ([Swipe](screen-components.en.md#swipe-actions)) |
| `arg` | string | none | no | the event's `arg` when the action is a bare event name (at most 4,096 characters) |
| `enabled` | boolean | `true` | no | `false` draws it off; `ui` `enable`/`disable` change it |
| `hidden` | boolean | `false` | no | `true` starts it hidden; `ui` `show`/`hide`/`toggle` change it |
| `devices` | `phone`, `tv`, `desktop` (a list) | everywhere | no | drawn only there; an unknown name drops the node |
| `sizes` | `compact`, `medium`, `expanded` (a list) | every size | no | drawn only at those width classes |
| `testKey` | string | none | no | 1 to 64 characters, for tests, never drawn |
| `autofocus` | boolean | `false` | no | a node that takes focus: where focus goes when a render left it nowhere ([shared properties](#shared-properties)) |
| `selected` | boolean | none | no | a button or a card with `onTap`: Kino's selected look; `ui` `set` and `toggle` (`prop: "selected"`) change it |
| `badge` | `"dot"` or `{ text, textEn?, color? }` | none | no | a button, a card with `onTap`, a tab: a count (at most 12 characters) or a dot on its top end corner |
| `visible` | boolean | `true` | no | `false` hides it as `hidden: true` does ([animations](#animations)) |
| `tooltip` | string | none | no | a node that does something: Kino's hint (`tooltipEn`), at most 80 characters; never essential information ([tooltip](screen-components.md#tooltip)) |
| `enabledAt` | epoch ms | none | no | a button, a `FloatingActionButton`, a card or a `ListTile` with `onTap`: off until that time on the device's clock, then on by itself, no call to you ([text with a time](screen-components.md#text-time)) |
| `canRequestFocus` | boolean | `false` | no | any node: on the TV a D-pad stop where the remote rests to read it (Kino's row look, no press); ignored where the node takes focus already and on the phone ([shared properties](#shared-properties)) |
| `loading` | boolean | `false` | no | a button, a `FloatingActionButton`, a card or a `ListTile` with `onTap`: Kino's busy look (a spinner, no press, read as busy); Kino also draws it on the node pressed while its call runs long ([busy and slow presses](screen-components.md#busy)) |

### Shared properties { #shared-properties }

Kino never adds a component per need: a family of nodes shares one property with one meaning everywhere.

- **`autofocus: true`** on a node that takes focus (a button, an input, a `TabBar`, a `titleCard`, or any node with `onTap` or
  `onLongPress`): on a render (a tick or an answer) that left focus nowhere, or on a node that is gone, focus goes to the first
  `autofocus` node in tree order. An answer's own `focus` wins and a node that still holds focus keeps it. This is mostly for
  the TV: a screen that changes on a timer (a download done, a live event over) puts the remote on its one way forward. On a
  phone a text field is never autofocused (no keyboard opens by itself). Elsewhere ignored, logged.
- **`canRequestFocus: true`** (Flutter's name) on any node that takes no focus of its own (a status `Card`, a `Text`, a
  `Row`, a `Column`, a `DataTable`, a `MaterialBanner` without an action): on the TV it becomes a D-pad stop where the remote
  rests to read it, in Kino's row look (a tonal tint and an accent underline, never the white ring), with no press (OK does
  nothing). It takes part in Up, Down, Left, Right and the `Scaffold` rules like any stop, and a screen reader reads its
  content. Ignored on a node that already takes focus and on the phone; never per size. Recipe, a status card as a TV read
  stop: `{ "type": "Card", "key": "status", "canRequestFocus": true, "children": [ ... ] }`. Without it the TV still shows the
  card: a scrolling body pages (80% of its height) before focus moves past a block that has not shown yet.
- **`selected: true | false`** on a button (any variant) or a card with `onTap`: Kino's selected look (filled-tonal; a card
  gets an outline in the primary colour), read as selected by a screen reader. It is state, not an action; `ui` `set` and
  `toggle` with `prop: "selected"` change it without a call ([Local ui operations](screen-components.md#ui-ops)). `Chips` and
  `TabBar` say which is selected with their `value`. On the TV focus is unchanged.
- **`badge`**: the `Badge` node's value, `"dot"` or `{ text, textEn?, color? }` (a count or a short word, at most 12
  characters; `color` a colour role, Kino's primary by default), on a button, a card with `onTap`, a `TabBar` tab (in its
  `tabs` entry) and a panel's drawer tab (in the panel result's `tabs`). It sits on the node's top end corner (beside a tab's
  label) and a screen reader reads it after the node's name («Chat, 3»; a dot reads «nuevo»). Set it on each render.

```json
{ "type": "Column", "children": [
  { "type": "TabBar", "key": "tabs", "value": "chat", "onChanged": "tab", "tabs": [
    { "value": "room", "label": "Sala", "labelEn": "Room" },
    { "value": "chat", "label": "Chat", "badge": { "text": "3" } }] },
  { "type": "Row", "gap": 8, "children": [
    { "type": "IconButton", "key": "mute", "icon": "close", "labelText": "Silencio", "labelTextEn": "Mute", "selected": true,
      "onPressed": { "ui": [{ "toggle": "mute", "prop": "selected" }], "event": "mute" } },
    { "type": "IconButton", "key": "downloads", "icon": "download", "labelText": "Descargas", "labelTextEn": "Downloads", "badge": "dot", "onPressed": "downloads" },
    { "type": "ElevatedButton", "key": "retry", "labelText": "Reintentar", "labelTextEn": "Try again", "autofocus": true, "onPressed": "retry" }] }
] }
```

`maxWidthFraction` (0.25 to 1 in steps of 0.05) and `borderRadius` per corner are [style](#style): every node takes the first,
every node that draws a box the second; the TV's focus ring follows the corners.

<a id="box-props"></a>

### Box and text properties { #box-and-text-properties }

Style properties, every one per size, each a token or a colour role (from apiVersion 44, Kino 1.2.0 or later, `border` and `background` also take
[Drawing](#drawing) values):

| Property | Taken by | What it does |
| --- | --- | --- |
| `alignSelf` | a child of a `Row`, `Column`, `Card`, `Form` or scroll | `start`, `center`, `end`, `stretch` across its parent, over the parent's `crossAxisAlignment`; in a row `stretch` draws as `start` (Kino measures no intrinsic heights); elsewhere, a wrapping row's cell too, ignored, logged |
| `textAlign` | `Text`, a button's label, `Chips`, `TextField`, `ListTile` | `start`, `center`, `end`, `justify`; on a `Text` it wins over the older paragraph reading of `crossAxisAlignment`. The TV draws its own field and action entries, sized to their text: there it shows on a `Text` |
| `border` | a box: `Column`, `Row`, `Stack`, `Card`, scroll, `GridView`, `Form`, `ListTile`, `PageView`, a `TextField` or `TextArea` (its box; with `borderRadius` and `background` too, Kino 0.9.99) | `{ width?, color? }`: 0 to 8 dp (default 1, out of range clamped), a colour role or, from apiVersion 44, Kino 1.2.0 or later, a hex (default Kino's outline); follows `borderRadius`; a selected card keeps Kino's primary outline |
| `elevation` | `Card`, `Stack` | 0 to 24 (clamped): Kino's shadow, following the shape; a plain card is also lifted tonally. No free shadows |
| `background` | a box | a colour role (or, from apiVersion 44, Kino 1.2.0 or later, a hex or a gradient, see [Drawing](#drawing)): the fill (over `color`, which a box still reads as its fill); text and icons inside read in the role's on-colour, and a `Text` or `Icon` coloured with a role that would not read on that fill is drawn in the fill's readable colour |
| `minWidth`, `maxWidth`, `maxHeight` | any node | the size scale, beside `minHeight`; a minimum above its maximum drops the maximum, logged |

```json
{ "type": "Column", "crossAxisAlignment": "start", "children": [
  { "type": "Card", "border": { "width": 2, "color": "primary" }, "elevation": 3, "maxWidth": 320, "alignSelf": "center",
    "children": [{ "type": "Text", "text": "Centrado", "textEn": "Centred", "textAlign": "center", "fill": true }] },
  { "type": "Stack", "background": "primaryContainer", "padding": 12, "children": [{ "type": "Text", "text": "Destacado", "textEn": "Highlighted" }] }
] }
```

### Drawing: free colours, shapes and italic (apiVersion 44) { #drawing }

Free colours, gradients, slanted shapes, tilted labels and italic text, as node properties. They need Kino 1.2.0 or later (not released yet),
`apiVersion` 44 (declared, or [`enhancements["44"]`](enhancements.md)) and `caps.includes("drawing")`: check it before relying
on them. Below 44 a hex or a gradient is no colour role (dropped) and `polygon`, `rotate` and `italic` are dropped, each with a
log line. Without `"drawing"` in `caps`, draw colour roles and straight boxes. All of them take per-size values. A malformed
value drops only that property, a number out of range is clamped, and a property on a node that does not take it is ignored;
all logged.

```js
export async function screen({ caps }) {
  const drawing = Array.isArray(caps) && caps.includes("drawing");
  return { type: "Column", padding: 16, ...(drawing ? { background: "#1d1b2e" } : { background: "surfaceVariant" }),
    children: [{ type: "Text", text: "El videoclub", textEn: "The video shop", style: "h3" }] };
}
```

| Property | On which nodes | Limits |
| --- | --- | --- |
| hex in `background` and `border.color` | a box: `Column`, `Row`, `Stack`, `Card`, scroll, `GridView`, `Form`, `ListTile`, `PageView`, `TextField`, `TextArea` | `"#RRGGBB"` or `"#RRGGBBAA"` |
| hex in `color` | `Text` and `Icon` (elsewhere `color` takes roles only) | the same |
| gradient in `background` | the same boxes | 2 to 8 `colors` |
| `polygon` | the same boxes and `Image` | 3 to 16 points `[x, y]` from 0 to 1 |
| `rotate` | any node | -180 to 180 degrees |
| `italic` | `Text` | `true` or `false` |

**Hex colours.** Alpha last.

```json
{ "type": "Column", "background": "#1d1b2e", "padding": 16, "border": { "width": 2, "color": "#ffd166" }, "children": [
  { "type": "Text", "text": "El videoclub", "color": "#ffd166" },
  { "type": "Icon", "name": "movie", "color": "#ef476f" }
] }
```

**Gradients**, only as a `background`: `{ "type": "gradient", "colors", "angle"?, "stops"?, "center"?, "radius"? }`. `angle`
is in degrees (default 180, top to bottom); `stops`, one per colour, go from 0 to 1 and never fall (two equal ones make a hard
edge; without `stops` they are spread evenly). With `radius` (0 to 2 times the box's longer side) it is round around `center`
(`[x, y]`, default `[0.5, 0.5]`) and `angle` is ignored. A malformed one drops the background.

```json
{ "type": "Column", "padding": 16, "background": { "type": "gradient", "colors": ["#2d0a4e", "#0b0b12"], "angle": 160 }, "children": [
  { "type": "Text", "text": "Noche de estreno" }
] }
```

**`polygon`** gives a box or an `Image` its shape, in place of `borderRadius`: clip, fill, border and focus ring follow it, and
the content is cut, never distorted. It cuts only what is drawn: a finger on a corner it cut still presses the box. TV focus
moves as with the straight box, and the ring draws the shape.

```json
{ "type": "Stack", "background": "#ef476f", "polygon": [[0, 0.15], [1, 0], [1, 0.85], [0, 1]], "children": [
  { "type": "Text", "text": "Hoy", "textAlign": "center" }
] }
```

**`rotate`** turns the node around its centre, its focus ring and press area too. **It reserves no room**: the layout keeps the
straight box, so leave a margin for what sticks out.

```json
{ "type": "Text", "text": "Nuevo", "rotate": -8 }
```

**`italic`** slants a `Text`.

```json
{ "type": "Text", "text": "Segunda parte", "italic": true }
```

**Readable text.** Kino's job. On a box filled with a hex or a gradient, a text or icon without a colour of its own is black
or white, whichever reads better. Your own hex on a known fill (the box's, or Kino's page behind it) is kept when its contrast
is at least 3:1; below that it becomes black or white. On a gradient it has to read on every one of its colours. Roles keep
the 4.5:1 rule. Over a picture or a fill with transparency your hex is drawn as written, and a text without a colour of its
own keeps the theme's: on a see-through fill, give it one. Focus and the person's font scale are Kino's too.

What Kino writes itself on that box (the labels and hints of its inputs, tabs, a `ListTile`, the headers of an `ExpansionTile`
and of `steps`, a progress or loading text, an empty or error state, the title of a `titleRail`) takes the same black or
white. What has a ground of its own keeps the theme's colours on it: a `Card`, a box with a role, a field, a banner, a striped
row of a `DataTable`. Three things keep the theme's colours on your paint too: the titles under title cards, the `settings`
form, and what the theme draws in its own accent (buttons, the picked tab). So a page you paint by hand should come with a
manifest [`theme`](section-theme.md) that matches it.

**What they do not do:** outlined text, letter spacing, textures, rounded polygon corners or an elliptical glow (a gradient
with `radius` is round). The light experience draws them the same.

**Where it differs.** A [player panel](player-panel.md#screen-mode) draws none of these properties, nor your font. On the TV a
`TextField` ignores `background` and `polygon`. In the web client a `border` does not follow a `polygon`, a radial gradient off
the centre of a wide box is approximate, a hex is judged only against your own paint (not against Kino's page or a role), and a
text over a picture inside a painted page takes the theme's colour.

### Your own font (`screen.fonts`, apiVersion 44) { #own-font }

A `Text` may be drawn in a font file your plugin ships. It needs Kino 1.2.0 or later (not released yet), `apiVersion` 44 (or
`enhancements["44"]`) and `caps.includes("fonts")`; below 44 the key is ignored. Declare it in the manifest's
[`screen`](screens.md#manifest) block:

```json
"screen": { "label": "Estrenos", "fonts": [
  { "id": "kanit", "path": "fonts/kanit.ttf", "sha256": "<64 hex>", "bytes": 24472 }
] }
```

- At most 2 files, each a `.ttf` or `.otf` of at most 300,000 bytes, next to `kino-plugin.json`. `id`: 2 to 40 characters out
  of `a-z`, `0-9` and `-`.
- A mistake in the list refuses the manifest. A file that is missing, too large or not of the declared `bytes` and `sha256` is
  only left out of the install (`node sdk/validate.mjs` fails on each of those). Your signature does not cover the fonts.
  A shared [plugin file](plugin-files.md) whose fonts are declared only in `enhancements["44"]` is refused by a Kino older
  than 1.2.0, which does not see them declared.
- On the `Text`: `font` is the `id` and `size` the size in sp, 10 to 96 (clamped), grown by 1.25 on the TV; the person's font
  scale still applies. `size` works only with `font`; with a `font` and no `size`, the size of `style` stays.
- With `maxLines: 1`, a text that only that font scale makes too wide is drawn smaller until it fits, never below its size at
  a scale of 1; if it does not fit even then, it ends in an ellipsis.
- With a `size`, each line is 1.15 times it with the letters centred on it, as CSS does; a font whose letters are taller than
  that draws past the line, never cut.

```json
{ "type": "Text", "text": "Estrenos", "font": "kanit", "size": 40, "italic": true, "maxLines": 1 }
```

The file is drawn at its own weight (`bold` does not thicken it). If it is missing, refused or unreadable, the text is drawn in
Kino's letter at the size of `style`, so `style` should still make sense. The light experience draws your font too (it drops only an app theme's). Player panels, [Home sections](home-sections.md) and shared images always use Kino's
letter.

Trim the file to the letters you use, for example with `pyftsubset` from [fonttools](https://github.com/fonttools/fonttools):

```sh
pyftsubset Kanit-BlackItalic.ttf --unicodes="U+0020-007E,U+00A0-00FF,U+2013-2014,U+2018-201D,U+2026" --output-file=kanit.ttf
```

Ship only fonts whose licence allows you to redistribute them.

<a id="animate"></a>

### Animations (`animate`, `opacity`, `visible`) { #animations }

Flutter's `AnimatedContainer`, `AnimatedOpacity` and `AnimatedSwitcher` folded into one style property: `animate: {
duration?, curve? }` on a box (or a `positioned` child): changes of its size, its `opacity`, its fill, its place in a stack and
its visibility between two renders glide over `duration` ms (100 to 600, default 250, clamped) along `curve` (`standard`,
`ease`, `decelerate`). `opacity` (0 to 1, any node) fades it; below 0.38 the node takes no press and no focus. `visible:
false` hides a node as `hidden: true` does (`ui` `show` and `hide` still work); with `animate` it fades and folds in and out,
and while it glides out it takes nothing. The device's "remove animations" (animator duration scale 0) makes every one a
jump; an animation never delays a press or focus; at most 24 animating nodes a screen (the rest drop `animate`, logged).

```json
{ "type": "Card", "key": "details", "animate": { "duration": 300, "curve": "decelerate" }, "visible": true,
  "background": "surfaceVariant", "children": [{ "type": "Text", "text": "Más información", "textEn": "More details" }] }
```

### Tokens { #tokens }

| Token | Values |
| --- | --- |
| Spacing (`padding`, `margin`, `gap`) | 0, 4, 8, 12, 16, 24, 32, 48 |
| Sizes (`width`, `height`, `minHeight`) | 16, 24, 32, 40, 48, 64, 80, 96, 120, 160, 200, 240, 320, 400, 480, 560, 640 |
| Corners (`borderRadius`) | `none`, `small`, `medium`, `large`, `full` (one for every corner, or a map per corner) |
| Colour roles (`color`) | `primary`, `secondary`, `surface`, `muted`, `warning`, `error`, `success`, `onPrimary`, `primaryContainer`, `surfaceVariant` |
| Roles (`MaterialBanner`, a toast) | `info`, `warning`, `error`, `success` |
| Text styles (`Text.style`) | `hero`, `h1`, `h2`, `h3`, `h4`, `h5`, `p`, `caption`, `label` |
| Card sizes (`titleCard`, `titleRail`, `QrImage`) | `small`, `medium`, `large` |
| Width classes (per-size maps, `sizes`) | `compact`, `medium`, `expanded` |
| Devices (`devices`, `ctx.device`) | `phone`, `tv`, `desktop` |
| Icons (`Icon.name`, a button's `icon`) | `info`, `tune`, `settings`, `star`, `bolt`, `language`, `subtitles`, `list`, `magic`, `heart`, `movie`, `tv`, `sports`, `music`, `bookmark`, `help`, `refresh`, `sync`, `add`, `remove`, `delete`, `edit`, `search`, `close`, `check`, `share`, `play`, `pause`, `download`, `upload`, `link`, `open_in_new`, `home`, `person`, `lock`, `notifications`, `warning`, `error`, `visibility`, `copy`, `arrow_back`, `arrow_forward`, `expand_more`, `expand_less`, `more_vert`, `filter_list`, `calendar`, `schedule`, `send`, `mood` |

Not in this version: pull-to-refresh, segmented buttons, autocomplete and combo boxes, date and time pickers, a range
slider, a rating, dismissible and reorderable list items, rich text, charts, continue-watching and channel cards and file
inputs. Feature-detect a widget a newer Kino adds with `kino.screen.names.includes("DataTable")`, and http pictures with
`kino.screen.httpImages === true` (Kino 0.9.88, [http pictures](screen-components.md#http-pictures)).

### Limits { #limits }

| Limit | Value | What |
| --- | --- | --- |
| `maxConfigKeys` | 32 | settings one `config` writes |
| `maxDepth` | 10 | depth of a tree |
| `maxNodes` | 600 | nodes in a tree |
| `maxListItems` | 500 | items in a list, rail, grid, accordion or a choice's options |
| `maxStateBytes` | 65,536 (64 KB) | bytes of state, as JSON |
| `maxTextChars` | 2,000 | characters of a text |
| `minEventIntervalMs` | 100 | ms between two events |
| `callTimeoutMs` | 20,000 | ms per `screen` or `screenEvent` call |
| `maxPopups` | 1 | pop-up open at a time |
| `maxRefChars` | 4,096 | characters of a `ref` or an `arg` |
| `maxSearchQueryChars` | 200 | characters of a `go.search` `q` |
| `eventQueue` | 8 | events waiting |
| `maxUiOps` | 8 | `ui` operations per action or answer |
| `maxDialogButtons` | 3 | buttons in a dialog |
| `maxWeight` | 12 | largest `flex` |
| `maxGridColumns` | 8 | largest `columns` |
| `maxTestKeyChars` | 64 | characters of a `testKey` |
| `maxTrailingLabelChars` | 40 | characters of a text field's `trailingLabel` |
| `maxHeroButtons` | 2 | buttons in a `heroCard` |
| `maxMenuItems` | 8 | items in a menu |
| `maxTitles` | 1,000 | titles in a whole tree |
| `maxFlatTitles` | 60 | titles in a rail or grid drawn all at once |
| `maxPatternChars` | 200 | characters of a `pattern` |
| `maxPatternRepeat` | 1,000 | largest count in a pattern |
| `maxPatternStates` | 500 | steps of a pattern once counts are expanded |
| `maxPatternFields` | 16 | patterns one submit runs |
| `maxPatternCompileWork` | 20,000 | units of work to read one pattern |
| `maxPatternMatchWork` | 4,000,000 | matcher steps one submit runs |
| `minTimerMs` | 1,000 | shortest timer, ms |
| `maxTimerMs` | 86,400,000 | longest timer, ms |
| `maxTimers` | 3 | timers per screen |
| `timerMaxFailures` | 3 | failures in a row that switch a timer off |
| `toastMinMs` | 2,000 | shortest toast, ms |
| `toastMaxMs` | 8,000 | longest toast, ms |
| `toastDefaultMs` | 3,500 | a toast's default, ms |
| `timerConfigWriteIntervalMs` | 60,000 | ms between two writes of one setting from a timer |
| `maxQrChars` | 1,000 | characters of a `QrImage` value |
| `maxStepperDecimals` | 6 | decimals of a `NumberStepper` |
| `maxStepperAbs` | 1,000,000,000,000,000 | largest `NumberStepper` number either way |
| `maxSkeletonLines` | 6 | lines of a `Skeleton` |
| `maxTableColumns` | 20 | columns of a `DataTable` |
| `maxTableRows` | 200 | rows of a `DataTable` |
| `maxColSpan` | 8 | largest `colSpan` |
| `gridColumns` | 12 | columns of the twelve-column row |
| `maxGoRouteChars` | 64 | characters of a `go.screen` `route` |
| `maxGoArgsBytes` | 4,096 (4 KB) | bytes of `go.screen` `args`, as JSON |
| [Drawing](#drawing) (apiVersion 44, Kino 1.2.0 or later) | 2 to 8 colours, 3 to 16 points, -180 to 180 degrees | gradient, `polygon`, `rotate` |
| [Your own fonts](#own-font) (apiVersion 44, Kino 1.2.0 or later) | 2 files of 300,000 bytes; `size` 10 to 96 | `screen.fonts` |
| `lifecycleCloseBudgetMs` | 2,000 | ms of the `close` call of [`lifecycle`](screens.md#lifecycle) |
| `streamMaxChars` | 20,000 | characters of a [`stream`](screens.md#stream)'s text (past it, `too_large`) |
| `streamPublishMs` | 80 | minimum ms between two paints of a `stream`'s text |
| `streamTimeoutMs` | 60,000 | default `timeoutMs` of a `stream` |
| `streamMinTimeoutMs` / `streamMaxTimeoutMs` | 5,000 / 120,000 | the range of a `stream`'s `timeoutMs` |

## Player panel { #player-panel }

The player panel can be built from the same nodes: `panel(context)` may return `{ format: "screen", root, ... }`, a
screen tree inside Kino's drawer. Everything about it lives in [The player panel](player-panel.md):

- [the panel in screen mode](player-panel.md#screen-mode): the result, the smaller TV text, which answer fields it keeps;
- [contributed tabs](player-panel.md#contributed-tab) (`playerPanelTab`): your tab in the panel of any plugin's title;
- [the pinned panel](player-panel.md#pinned): docked next to the video;
- [`layout: "fill"`](player-panel.md#layout-fill) and a `ListView` with `stickToBottom`: a chat tab whose input row stays
  at the bottom of the panel.

## Recipes { #recipes }

Copy, paste, adapt. Each is a whole `screen` (and its `screenEvent` when it has events); the
[gallery example](https://github.com/kinotvapp/kino-plugin-ui-gallery) runs most of them.

### Signs, labels, bars and gradients without pictures { #recipe-drawing }

If your screen pastes small pictures (inline `data:` or downloaded) for signs, labels, numbered circles, slanted bars or a
shade over a photo, draw them with [Drawing](#drawing) and, if needed, [your own font](#own-font): the tree weighs less and
the text is translated and grows with the person's font. A Home screen went from about 360 KB to about 200 KB after its pictures gave way
to properties. Keep pictures for photos, posters and art that shapes cannot make (textures, outlined text). Check
`caps.includes("drawing")` and keep a look made of colour roles. The [`screen-drawing`](examples.md) example shows each
piece.

### News card grid { #recipe-news-grid }

One card per line on a phone, two on a medium window, three on a TV; flush cards with a picture and a fallback; a tap
reads the story in a declared pop-up opened from the answer.

```js
const STORIES = [
  { id: "a", title: "Un estreno", source: "Kino", image: "https://peach.blender.org/wp-content/uploads/title_anouncement.jpg" },
  { id: "b", title: "Otra noticia", source: "Guía", image: "" },
];

export async function screen({ state }) {
  const reading = STORIES.find((s) => s.id === state.reading);
  const card = (s) => ({
    type: "Card", key: "story-" + s.id, flush: true, span: { compact: 12, medium: 6, expanded: 4 }, onTap: { event: "read", arg: s.id },
    children: [
      { type: "Image", ...(s.image ? { url: s.image } : {}), aspect: "16:9", alt: s.title, fallback: { type: "Stack", color: "surface", children: [{ type: "Text", text: s.source, style: "h3", padding: 12 }] } },
      { type: "Column", padding: 12, gap: 4, children: [{ type: "Text", text: s.title, style: "h4", maxLines: 3 }, { type: "Text", text: s.source, style: "caption", color: "muted" }] },
    ],
  });
  return { type: "Column", children: [
    { type: "SingleChildScrollView", flex: 1, children: [{ type: "Row", wrap: true, gap: 12, padding: 16, children: STORIES.map(card) }] },
    { type: "AlertDialog", key: "story", title: reading ? reading.title : "", onClose: "closed", children: [{ type: "Text", text: reading ? reading.source : "…" }] },
  ] };
}

export async function screenEvent({ name, arg }) {
  if (name === "read") return { state: { reading: arg }, ui: [{ open: "story" }] };
  if (name === "closed") return { state: { reading: null } };
  return null;
}
```

### Settings form with validation { #recipe-settings-form }

A form whose submit Kino checks first; the answer writes your settings with `config` (the manifest declares `greeting` as
a `text` setting and `density` as a `select`).

```js
export async function screen() {
  return { type: "SingleChildScrollView", children: [{ type: "Form", key: "prefs", onSubmitted: "save", gap: 12, padding: 16, children: [
    { type: "TextField", key: "greeting", labelText: "Saludo", labelTextEn: "Greeting", required: true, maxLength: 40, pattern: "^[A-Za-z ]+$", errorText: "Solo letras", errorTextEn: "Letters only" },
    { type: "RadioGroup", key: "density", labelText: "Densidad", value: "normal", options: [{ value: "compact", label: "Compacta" }, { value: "normal", label: "Normal" }, { value: "roomy", label: "Amplia" }] },
    { type: "ElevatedButton", labelText: "Guardar", labelTextEn: "Save", submit: true },
  ] }] };
}

export async function screenEvent({ name, value }) {
  if (name !== "save") return null;
  return { config: { greeting: value.greeting, density: value.density }, toast: "Guardado", toastEn: "Saved" };
}
```

### Confirmation pop-up { #recipe-confirm }

The quick way is a button's `confirm` (Kino asks, then runs the action); the custom way is a dialog from the answer.

```js
export async function screen({ state }) {
  return { type: "Column", gap: 12, padding: 16, children: [
    { type: "Text", text: state.deleted ? "Lista borrada" : "Tu lista" },
    { type: "TextButton", labelText: "Borrar (rápido)", confirm: "¿Borrar la lista?", confirmEn: "Delete the list?", onPressed: "delete" },
    { type: "Button", variant: "secondary", labelText: "Borrar (diálogo)", onPressed: "ask" },
  ] };
}

export async function screenEvent({ name }) {
  if (name === "ask") return { dialog: { title: "¿Borrar la lista?", body: "No se puede deshacer.", buttons: [{ label: "Borrar", event: "delete", variant: "primary" }, { label: "Cancelar", variant: "text" }] } };
  if (name === "delete") return { state: { deleted: true }, toast: { text: "Borrada", role: "success" } };
  return null;
}
```

### Tabs with chips { #recipe-tabs-chips }

A `TabBar` whose value you keep in your state, and `Chips` filtering the tab's list.

```js
const ALL = [{ t: "Big Buck Bunny", k: "movies" }, { t: "Sintel", k: "movies" }, { t: "Una serie", k: "series" }];

export async function screen({ state }) {
  const tab = state.tab === "saved" ? "saved" : "all";
  const filter = typeof state.inputs?.kind === "string" ? state.inputs.kind : "any";
  const list = ALL.filter((x) => filter === "any" || x.k === filter);
  return { type: "Column", children: [
    { type: "TabBar", key: "tabs", value: tab, onChanged: "tab", tabs: [{ value: "all", label: "Todo", labelEn: "All" }, { value: "saved", label: "Guardado", labelEn: "Saved" }] },
    { type: "Chips", key: "kind", value: filter, padding: 8, options: [{ value: "any", label: "Todo" }, { value: "movies", label: "Películas" }, { value: "series", label: "Series" }], onChanged: "filter" },
    { type: "ListView", key: "list", flex: 1, items: list.map((x, i) => ({ type: "Text", key: "x" + i, text: x.t, padding: 12 })), empty: { type: "emptyState", title: "Nada", titleEn: "Nothing" } },
  ] };
}

export async function screenEvent({ name, value }) {
  if (name === "tab") return { state: { tab: value } };
  if (name === "filter") return { state: {} }; // the chip's value is already in state.inputs: just draw again
  return null;
}
```

### Button matrix (calculator style) { #recipe-matrix }

Buttons in a twelve-column row, three columns each (four to a line), each with its own `key`, sized per class: the
D-pad walks it as a matrix on a TV. A whole calculator plugin is built the same way.

```js
const KEYS = ["7", "8", "9", "÷", "4", "5", "6", "×", "1", "2", "3", "−", "C", "0", ".", "+"];

export async function screen({ state }) {
  const shown = typeof state.shown === "string" ? state.shown : "0";
  return { type: "Column", gap: 12, padding: 16, children: [
    { type: "Card", variant: "filled", children: [{ type: "Text", text: shown, style: "h1", crossAxisAlignment: "end" }] },
    { type: "Row", wrap: true, gap: 8, children: KEYS.map((k, i) => ({
      type: "Button", key: "k" + i, variant: /\d|\./.test(k) ? "secondary" : "primary", labelText: k,
      onPressed: "key", arg: k, span: 3, fill: true, height: { compact: 80, medium: 64, expanded: 48 },
    })) },
  ] };
}

export async function screenEvent({ name, arg, state }) {
  if (name !== "key") return null;
  const now = typeof state.shown === "string" ? state.shown : "0";
  return { state: { shown: arg === "C" ? "0" : (now === "0" ? "" : now) + arg } };
}
```

### A screen with an app bar, tabs and a floating button { #recipe-scaffold }

A `Scaffold` root: the bar with a back button, a search action and two tabs; a lazy list in the body; a «Nueva» button above
a bottom bar of three sections. Your state keeps the tab and the section (neither is in `state.inputs`).

```js
export async function screen({ state }) {
  const tab = state.tab === "saved" ? "saved" : "all";
  const section = ["home", "lists", "me"].includes(state.section) ? state.section : "home";
  const rows = (tab === "saved" ? ["Guardado 1"] : ["Uno", "Dos", "Tres"]).map((t, i) => ({ type: "ListTile", key: "r" + i, title: t, onTap: "show", arg: String(i) }));
  return {
    type: "Scaffold",
    appBar: {
      type: "AppBar", title: "Mis listas", titleEn: "My lists",
      leading: { type: "IconButton", icon: "arrow_back", labelText: "Atrás", labelTextEn: "Back", onPressed: { close: true } },
      actions: [{ type: "IconButton", icon: "search", labelText: "Buscar", labelTextEn: "Search", onPressed: "search" }],
      bottom: { type: "TabBar", key: "tabs", value: tab, onChanged: "tab", tabs: [{ value: "all", label: "Todo", labelEn: "All" }, { value: "saved", label: "Guardado", labelEn: "Saved" }] },
    },
    body: { type: "ListView", key: "rows", items: rows },
    floatingActionButton: { type: "FloatingActionButton", icon: "add", labelText: "Nueva", labelTextEn: "New", onPressed: "newList" },
    bottomNavigationBar: { type: "NavigationBar", value: section, onChanged: "section", items: [
      { key: "home", icon: "home", label: "Inicio", labelEn: "Home" },
      { key: "lists", icon: "list", label: "Listas", labelEn: "Lists" },
      { key: "me", icon: "person", label: "Yo", labelEn: "Me" },
    ] },
  };
}

export async function screenEvent(e) {
  if (e.name === "tab") return { state: { tab: e.value } };
  if (e.name === "section") return { state: { section: e.value } };
  return null;
}
```

### Tabs in the app bar { #recipe-app-bar-tabs }

Kino's own title bar already names the screen, so the app bar can hold the tabs themselves: a `TabBar` as the `title`, beside
the actions, one row tall.

```js
export async function screen({ state }) {
  const tab = ["account", "connection", "help"].includes(state.tab) ? state.tab : "account";
  return {
    type: "Scaffold",
    appBar: {
      type: "AppBar",
      title: { type: "TabBar", key: "tabs", value: tab, onChanged: "tab", tabs: [
        { value: "account", label: "Cuenta", labelEn: "Account" },
        { value: "connection", label: "Conexión", labelEn: "Connection" },
        { value: "help", label: "Inicio y ayuda", labelEn: "Start and help" },
      ] },
      actions: [
        { type: "IconButton", icon: "refresh", labelText: "Actualizar", labelTextEn: "Refresh", onPressed: "refresh" },
        { type: "IconButton", icon: "help", labelText: "Ayuda", labelTextEn: "Help", onPressed: "help" },
      ],
    },
    body: { type: "SingleChildScrollView", children: [{ type: "Column", padding: 16, gap: 12, children: [{ type: "Text", text: "Pestaña: " + tab }] }] },
  };
}

export async function screenEvent(e) {
  return e.name === "tab" ? { state: { tab: e.value } } : null;
}
```

### A search view that Back closes first { #recipe-search-back }

One bar (`mergeWithKinoBar`: your `leading` where Close was, your title in place of the plugin's name) and a Back that first
leaves the search, then the screen: while `state.searching` is true the tree declares `onBack`, and its answer turns the flag
off, so the next Back closes the screen.

```js
export async function screen({ state }) {
  const searching = state.searching === true;
  return {
    type: "Scaffold",
    // Declared only while there is something for Back to undo.
    onBack: searching ? "close_search" : undefined,
    appBar: {
      type: "AppBar", mergeWithKinoBar: true,
      title: searching ? "Buscar" : "Mis listas", titleEn: searching ? "Search" : "My lists",
      leading: searching
        ? { type: "IconButton", icon: "arrow_back", labelText: "Cerrar la búsqueda", labelTextEn: "Close search", onPressed: "close_search" }
        : { type: "IconButton", icon: "close", labelText: "Cerrar", labelTextEn: "Close", onPressed: { close: true } },
      actions: searching ? [] : [{ type: "IconButton", icon: "search", labelText: "Buscar", labelTextEn: "Search", onPressed: "open_search" }],
    },
    body: { type: "Column", padding: 16, gap: 12, children: [
      searching
        ? { type: "TextField", key: "q", labelText: "Buscar", labelTextEn: "Search", autofocus: true }
        : { type: "Text", text: "Tus listas", textEn: "Your lists" },
    ] },
  };
}

export async function screenEvent(e) {
  if (e.name === "open_search") return { state: { searching: true } };
  if (e.name === "close_search") return { state: { searching: false } };
  return null;
}
```

### A reader: pages that fit the width, zoom and a place that is kept { #recipe-reader }

For manga, webtoons, comics and long documents. Four small pieces, each useful alone:

- `Image` with `fit: "width"`: the picture takes the width of its box and its own height, so a page is never cut (no byte
  measuring, no size table). The `aspect` (any `"w:h"`, like `"1.4:1"`) only holds the place until it loads.
- `zoom: true` on the vertical scroll: pinch, double tap and drag; the content is laid out wider, so the picture stays sharp.
- `onScroll`: where the person stopped, `0` (top) to `1` (end), 0.3 s after they stop. Save it in `kino.storage`.
- `pages` with `reverse: true` and `progress: "bar"`: one page at a time, swiped left to right, or right to left for manga,
  up to 250 pages, with one thin bar instead of a segment per page. A page that holds a zoomable scroll zooms; one finger on
  an unzoomed page still swipes.

```js
export async function screen({ state }) {
  const pages = state.pages ?? []; // [{ url }]
  if (state.mode === "paged") {
    return { type: "pages", key: "pgs", flex: 1, reverse: state.rtl === true, progress: "bar", onPageChanged: "page",
      children: pages.map((p, i) => ({ type: "SingleChildScrollView", key: "z" + i, zoom: true, children: [
        { type: "Image", url: p.url, fit: "width", aspect: "2:3", alt: "Página " + (i + 1), altEn: "Page " + (i + 1) } ] })) };
  }
  return { type: "SingleChildScrollView", key: "strip", flex: 1, zoom: true, onScroll: "scrolled",
    children: [{ type: "Column", crossAxisAlignment: "center",
      children: pages.map((p, i) => ({ type: "Image", key: "p" + i, url: p.url, fit: "width", aspect: "2:3" })) }] };
}

export async function screenEvent({ name, value }) {
  if (name === "scrolled" || name === "page") { kino.storage.set("at", String(value)); return null; } // the place to resume
  return null;
}
```

- A `pages` node needs a `key` of its own and 2 or more children; with `progress: "segments"` (the default) at most 8.
- `onScroll` is for a vertical scroll that scrolls itself (the strip); inside `pages`, the page the person reached comes from `onPageChanged`.
- Resume a page with a `ui` `set` on the `pages` key in the answer that opens the chapter: `ui: [{ set: { key: "pgs", value: 4 } }]`.
- The vertical strip cannot be told to scroll to a saved position: keep the place, show it, and let the person scroll.

### A carousel at the top of a front page { #recipe-carousel }

`PageView` with `viewportFraction` below 1: the next page peeks at the side, it turns by itself and Kino draws the dots.

```js
const page = (it, i) => ({ type: "Card", key: "car-" + i, variant: "filled", radius: "large", margin: 8,
  onTap: { event: "series", arg: it.url },
  children: [{ type: "Row", gap: 16, padding: 16, crossAxisAlignment: "center", children: [
    { type: "Card", flush: true, radius: "medium", elevation: 6, children: [
      { type: "Image", url: it.poster, width: 120, aspect: "2:3", alt: it.title } ] },
    { type: "Column", gap: 8, flex: 1, crossAxisAlignment: "start", children: [
      { type: "Badge", text: "#" + (i + 1), color: "primary" },
      { type: "Text", text: it.title, style: "h3", maxLines: 3 },
      { type: "ElevatedButton", icon: "play", radius: "full", labelText: "Ver", labelTextEn: "See", onPressed: { event: "series", arg: it.url } },
    ] } ] }] });

// placeholders until your data loads: a PageView with no pages draws nothing
const DEMO = [{ url: "/a", title: "Uno", poster: "https://example.com/a.jpg" }, { url: "/b", title: "Dos", poster: "https://example.com/b.jpg" }];

export async function screen({ state }) {
  return { type: "SingleChildScrollView", children: [
    { type: "Text", text: "Tendencias", textEn: "Trending", style: "h3", padding: 16 },
    { type: "PageView", key: "carousel", viewportFraction: { compact: 0.9, medium: 0.6, expanded: 0.42 }, padEnds: false,
      autoPlayMs: 5000, children: (state.trending ?? DEMO).slice(0, 6).map(page) } ] };
}
```

Every page counts toward the 600 nodes of a screen: a page like this one is about 9 nodes, so six pages cost 54. Keep the
carousel to 6 to 8 pages and trim the rails under it.

### A card in Kino's Home that opens your screen, with a front page to go back to { #recipe-home-opens-screen }

A `home()` row item carries `open: { screen }`: tapping it opens your screen instead of the title page, from Kino's Home rows
and from its category shelves. Give it **`args`, not a route**, so the screen opens on your front page (route `main`) and
you push the detail over it: Back then lands on your front page instead of doing nothing.

```js
export async function home() {
  return [{ id: "trending", title: "Mangas populares", items: titles.map((t) => ({
    id: t.slug, ref: t.url, title: t.title, kind: "movie", poster: t.poster,
    open: { screen: { args: { open: t.url } } },          // no route: the screen opens as "main"
  })) }];
}

export async function screenEvent({ name, route }) {
  if (name === "open" && typeof route?.args?.open === "string") {
    const detail = await loadSeries(route.args.open);       // your own loader
    return { state: { detail }, route: { push: "detail", params: { url: route.args.open } } }; // front page below, detail on top
  }
  return null;
}
```

- A plugin that plays nothing declares `"catalogOnly": true`; give its items `kind: "movie"` (a `series` item needs `episodes`).
- Check `route.args.open` yourself (a path you recognise): it comes from a saved row that an older plugin version wrote.
- Kino keeps `home()` rows 6 hours and drops them when the plugin's version changes.

### Search inside the field, with skeletons while it loads { #recipe-search-field }

A `TextField` can carry its own search icon (`trailingIcon`, `trailingLabel`, `onTrailingTap`), so no separate button or `Form`
is needed. Show a hidden skeleton grid **at once** with a local `ui` operation, and hide it in the answer: the screen never
sits frozen while your `screenEvent` fetches.

```js
const SEARCH = { ui: [{ show: "loading" }, { hide: "results" }], event: "search" };
const card = (r) => ({ type: "Card", key: "r-" + r.id, onTap: { event: "series", arg: r.id }, children: [{ type: "Text", text: r.title, padding: 8 }] });

export async function screen({ state }) {
  return { type: "SingleChildScrollView", children: [{ type: "Column", children: [
    { type: "TextField", key: "q", kind: "search", padding: 16, labelText: "Buscar", labelTextEn: "Search",
      trailingIcon: "search", trailingLabel: "Buscar", trailingLabelEn: "Search", onSubmitted: SEARCH, onTrailingTap: SEARCH },
    { type: "Column", key: "loading", hidden: true, padding: 12, children: [{ type: "GridView", columns: 3, gap: 12,
      children: [0, 1, 2, 3, 4, 5].map((i) => ({ type: "Column", key: "sk" + i, gap: 8, children: [
        { type: "Skeleton", shape: "block", height: 200 }, { type: "Skeleton", shape: "line", lines: 2 } ] })) }] },
    { type: "Column", key: "results", children: (state.results ?? []).map(card) },
  ] }] };
}

export async function screenEvent({ name, value }) {
  if (name !== "search") return null;
  const results = await find(String(value ?? "").trim());   // the field's text arrives as `value`
  return { state: { results }, ui: [{ hide: "loading" }, { show: "results" }] }; // also in the answer to a failure
}
```

Skeletons beat a spinner here: they keep the shape of the grid, so nothing jumps when the results arrive.

### Filters in a bottom sheet, with a search field { #recipe-filter-sheet }

Three or four filters as buttons (`Género: Todos ▾`) that open a `BottomSheet`; a long list (genres) gets a search field.
Picking a row closes the sheet and shows skeletons while the new page loads, all with local `ui` operations on the tap.

```js
const BUSY = [{ show: "skeleton" }, { hide: "grid" }];

const sheet = (key, title, options, current, event, q) => ({ type: "BottomSheet", key, title, children: [
  options.length > 8 ? { type: "TextField", key: "gq", kind: "search", value: q, padding: 8, labelText: "Buscar", onChanged: "gq" } : null,
  { type: "ListView", key: key + "-list", items: options.filter((o) => !q || o[1].toLowerCase().includes(q.toLowerCase())).map((o) => ({
    type: "ListTile", key: key + "-" + o[0], dense: true, title: o[1],
    trailing: o[0] === current ? { type: "Icon", name: "check" } : undefined,
    onTap: { ui: [{ close: key }].concat(BUSY), event, arg: o[0] } })) },
].filter(Boolean) });

// the button that opens it
const button = (sheetKey, label, value) => ({ type: value ? "ElevatedButton" : "TextButton", radius: "full", icon: "expand_more",
  labelText: label + ": " + (value || "Todos"), onPressed: { ui: [{ open: sheetKey }] } });
```

- `gq` is your own state: `screenEvent` answers `{ state: { gq: value } }` and the next render filters the list; the sheet stays open.
- A `Chips` row is fine for 3 to 5 short options; with more, scrolling sideways hides most of them. Use a sheet.
- An option with an empty value cannot be a chip's `value`: use a word like `"all"` and read it back as empty.
