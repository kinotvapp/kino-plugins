# Immersive screen, `insets`, `caps` and focus details { #screen-immersive }

!!! note "Kino 0.9.94, apiVersion 35, additive"
    Everything on this page is additive: a screen that does not use it stays as it is, and an older Kino ignores it. Before
    using it, ask `caps` what the Kino running your plugin draws and, if it is missing, draw the usual layout.

## `insets` and `caps` in the context { #insets-caps }

`screen` and `screenEvent` get two new fields:

- **`insets`**: `{ top, bottom, left, right }` in dp, the safe area (status bar, notch, gesture bar) that an edge-to-edge screen
  must keep its controls clear of. Always 0 on a TV, and `left` and `right` are always 0 in 0.9.94. They count only while your
  root is immersive. Kino calls `screen` again when they change.
- **`caps`**: the list of what this Kino draws, in this order, any of `"immersive"`, `"focusDetails"`, `"searchHere"`,
  `"focusLogo"`, `"steadyTimers"` (Kino 0.9.97), `"stream"`, `"lifecycle"`, `"doorStream"` (Kino 0.9.99) and `"adultUnlock"`
  (Kino 1.0.0); a plugin of apiVersion 44 also gets `"drawing"` ([Drawing](screen-reference.md#drawing)) and `"fonts"`
  ([your own font](screen-reference.md#own-font)), from Kino 1.1.3. Feature-detect with `caps?.includes("immersive")`; on an older Kino the field is missing.
- **`adultsUnlocked`** (Kino 1.0.0): whether Kino's own 18+ lock is open for the profile now. Read it as
  `adultsUnlocked === true` and ask for the code with [`go.adultUnlock`](screen-forms.md#go-adult-unlock).

In the kit, `insets` is all 0 and `caps` is `[]` until you pass `--context '{"caps":["immersive"],"insets":{"top":37,"bottom":24,"left":0,"right":0}}'`.

## Immersive screen (`Scaffold.immersive`) { #immersive }

```json
{ "type": "Scaffold", "immersive": true, "body": { "type": "Column", "padding": 16, "children": [ ... ] } }
```

Only on the root `Scaffold` (elsewhere it is ignored, logged). Kino draws no title bar and your tree runs edge to edge:

- On a phone it sits under the status bar and the gesture bar: keep your controls clear of `insets`.
- Kino **always** draws its own floating Close (40 dp, translucent, top end): draw none yourself and leave that corner free (about
  56 dp on a phone, about 64 dp from the right edge on a TV). On a TV it is the last stop of the D-pad.
- Kino forces light status-bar icons: keep the top band dark.
- The screen's notices bell is hidden, `AppBar.mergeWithKinoBar` is ignored and Back closes as always.

If `caps` lacks it, draw an `AppBar` with `mergeWithKinoBar` ([one compact bar](screen-components.en.md#one-compact-bar)).

## Focus details on the TV (`focusData` and `focusSlot`) { #focus-details }

With `caps` including `"focusDetails"`, on a TV the screen follows the D-pad **with no call to you**. Give each node that takes
focus a `focusData` and mark the nodes that show it with `focusSlot`:

```json
{ "type": "Column", "children": [
  { "type": "Image", "focusSlot": "backdrop", "fit": "cover" },
  { "type": "Image", "focusSlot": "logo" },
  { "type": "Text", "focusSlot": "title" },
  { "type": "Text", "focusSlot": "subtitle" },
  { "type": "ElevatedButton", "labelText": "Ver", "labelTextEn": "Watch", "focusSlot": "play" },
  { "type": "Row", "children": [
    { "type": "titleCard", "key": "a", "ref": "movie/1", "kind": "movie", "title": "Uno",
      "focusData": { "backdrop": "https://img.example.org/1.jpg", "logo": "https://img.example.org/1-logo.png",
                     "title": "Uno", "subtitle": "2024", "ref": "movie/1", "kind": "movie", "id": "m1" } } ] }
] }
```

- `focusData`: `{ backdrop?, logo?, title?, titleEn?, subtitle?, subtitleEn?, ref?, kind?, id?, adult? }`. Title up to 200 and
  subtitle up to 300 characters.
- `focusSlot`: an `Image` `"backdrop"` or `"logo"`, a `Text` `"title"` or `"subtitle"`, and a `"play"` button that sends
  `go.play` with the focused node's `ref`, `kind` and `id` (drawn off without `ref` and `kind`, and it **replaces** its `onTap`).
- The new backdrop loads first and cross-fades in over 250 ms; if it fails the last good one stays. A field you leave out keeps
  what the slot showed; a node without `focusData` changes nothing. The slots start with the first `focusData` in tree order,
  and that is all a touch phone shows.
- **Logo** (additive, `caps` with `"focusLogo"`): with `focusData.logo` the `"title"` text is not drawn; without a logo the slot
  takes no space and the text shows.
- `adult: true` is refused while the 18+ code is locked. Items of a `titleRail` or `titleGrid` carry no `focusData`: build TV
  rows of `titleCard` nodes.

Without `caps`, draw the first title's backdrop and text fixed, with no `focusData`.
