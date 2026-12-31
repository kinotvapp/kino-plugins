# Screens and newer features without raising your apiVersion { #enhancements-page }

!!! note "Available with Kino 0.9.74"
    Available from Kino 0.9.74. Only Kino 0.9.74 or later reads the
    `enhancements` block; an older Kino **ignores it**, like any key it does not know, and keeps installing and running
    your plugin as always: it never refuses it because of this block.

A plugin that raises its `apiVersion` to 14 is refused by every older Kino («Este plugin necesita una versión más nueva de
Kino»). To keep those people, leave your `apiVersion` as it is and offer [screens](screens.md) and the other apiVersion 14
features in an optional block only a newer Kino reads.

## The `enhancements` block { #enhancements }

```json
"apiVersion": 8,
"capabilities": ["search", "home", "resolve"],
"enhancements": { "14": { "capabilities": ["screen", "library"], "screen": { "label": "Inicio", "menuOpens": "both" } } }
```

An older Kino ignores the key and never calls `screen`/`screenEvent` (the JS stays one file); this Kino merges the block and
checks it with apiVersion 14's rules. A block that fails is dropped and logged, **never a refusal**.

Another example, with a background job:

```json
"apiVersion": 8,
"enhancements": { "14": {
  "capabilities": ["screen", "schedule", "shared"],
  "screen": { "label": "Mi plugin", "opensFrom": ["settings"] },
  "jobs": [{ "id": "refresh", "label": { "es": "Actualizar", "en": "Refresh" }, "everyMin": 180, "everyOptions": [60, 180, 360] }]
} }
```

### How Kino reads it { #merge }

- **The keys** are the `apiVersion` that brought the feature: `"14"` for screens, `"20"`, `"21"`, `"22"`, `"23"` and
  `"27"` for what is below. A Kino that knows the key merges its block over the manifest, keys in numeric order. A key
  above that Kino's apiVersion is ignored.
- **`capabilities` are added.** Only `screen`, `library`, `playerPanelTab`, `playerControl`, `room`, `schedule`, `shared`,
  `ai`, [`files`](files.md) (key `"21"`), [`progress`](progress.md) (key `"22"`), [`playerSlot`](player-slot.md) (key `"23"`, with its `slot` block, which replaces the manifest's), `queue` (key `"32"`), [`homeWidget`](home-widget.md) (key `"35"`), [`trailer`](trailer.md) (key `"40"`), [`aiProvider`](jobs-and-shared.md#ai-provider) and [`homeSections`](home-sections.md) (with its list, in the same block; key `"44"`) can be added this way.
- **`screen`, `settings` (the whole list), `panel`, `jobs` and `homeSections` replace** the manifest's. `playerPanelTab` and a `panel` with
  `"contributes": true` come together in one block, and so do `schedule` and its `jobs` (each needs the other). Only a
  block brings `jobs`: a top-level `jobs` below apiVersion 14 is never read.
- Then **everything is checked at that apiVersion**, with the very same rules as the plain fields:
  [`screen`](screens.md#manifest), [`jobs`](jobs-and-shared.md#jobs-manifest), [`panel`](player-panel.md#contributed-tab),
  the [capabilities](screens.md#consent).
- **Your `apiVersion` never moves**: what reads it stays as it was (Categorías, your sealed `secrets` limit, the rules of
  your other fields). What a block brings follows your **feature apiVersion** instead: your `apiVersion`, or the highest key
  this Kino applied. From Kino 0.9.88 your code reads it in [`kino.pluginApiVersion`](kino-api.md#plugin-api-version)
  (`undefined` before).
- **Key `"20"` (Kino 0.9.81): `provides` and `consumes`**, the [plugin protocol](protocol.md#versions). They replace the
  manifest's and are checked with apiVersion 20's rules: `"apiVersion": 7, "enhancements": { "20": { "provides": { … } } }`
  opens a door on Kino 0.9.81 and later while the plugin keeps installing as before on every older Kino (that is how TMDB
  1.3.0 and later opens its `movies` door).
- **Key `"20"`: `visualBrowser`** (`true`), the manifest key for [a browser window the person drives](visual-browser.md). It replaces
  the manifest's and is checked with apiVersion 20's rules, so a plugin that keeps an older `apiVersion` offers the window only
  to a Kino that has it: `"enhancements": { "20": { "visualBrowser": true } }`. Check `kino.visualBrowser?.available` before using it.
- **Key `"27"` (Kino 0.9.88), even empty: `clockLive`.** A stream field can follow the feature apiVersion too.
  `"enhancements": { "27": {} }` adds nothing to your manifest, but a Kino that applies it reads the
  [`clockLive`](live-channels.md#clock-live) field of your live streams; an older Kino ignores the key and plays the `url`
  you send beside it. Check `kino.pluginApiVersion >= 27` before you send an empty `url`
  ([Keep your apiVersion](live-channels.md#clock-live-older)).
- **Key `"40"` (Kino 1.0.0): `trailer`.** `"enhancements": { "40": { "capabilities": ["trailer"] } }` gives your titles a
  [trailer](trailer.md) on Kino 1.0.0 or later; your script must export `trailer` (otherwise the block is dropped).
- **Key `"41"` (Kino 1.1.0): a `screen` with `web`.** A block that carries a `screen` with [`web`](games.md) offers a local HTML
  page (a game) to Kino 1.1.0 or later; such a plugin signs with `v2` ([Signed plugins](signed.md)).
- **Key `"42"` (Kino 1.1.0): `devices`.** `"enhancements": { "42": { "devices": ["tv"] } }` limits the platforms your plugin
  appears on ([Choosing platforms](manifest.md#devices)); an older Kino ignores it and shows the plugin everywhere. `devices`
  in a block keyed below `42` drops that whole block.
- **Key `"44"` (Kino 1.2.0): drawing and your own fonts.** `"enhancements": { "44": {} }` turns on the
  [Drawing](screen-reference.md#drawing) properties and [`screen.fonts`](screen-reference.md#own-font) without raising your
  `apiVersion`; an older Kino ignores the key. Check `caps` before using them.

### When a block is dropped { #dropped }

Your plugin is **never refused** because of an `enhancements` block. The block is dropped (with a log line) and the plugin
runs as its own manifest says when:

- it fails those rules (a bad screen, a capability that cannot be added, any other field);
- its key is at or below your own `apiVersion` (declare each feature once);
- its `settings` change the type of a setting your manifest declares (keep the list a superset of yours: values sync by key
  with devices on an older Kino);
- its `screen.replaces` names Categorías and your own apiVersion lacks them (below 6);
- your script lacks an export the block newly needs (`screen`/`screenEvent`, `job`, or `settingsStatus`/`action` for such
  settings). Kino checks it at install and at every start;
- a job with [`enabledBy`](jobs-and-shared.md#enabled-by) does not name one of your `toggle` settings.

`node sdk/validate.mjs` reports every block Kino would drop as a problem.

### Consent { #consent }

It is a plain manifest's. The red lines of `library`, `playerPanelTab`, `playerControl`, `room`, `schedule` and `ai` are
asked at install and on the update that adds them (shown first and open, [below](#updates)), never approved by Kino on its
own, and unticked in a kit import; `shared` is a plain line.

Their features follow the block: your jobs run, and `kino.shared` and `kino.ai` exist, only on a Kino that read it.
`kino.library` exists on every apiVersion 14 Kino, but until the person approves the line its calls reject with
`permission_denied`: someone who installed your plugin on an older Kino and then updated Kino is asked only with **your
next version**. So `typeof kino.library === "object"` is not enough: catch the refusal and work without it.

On an older Kino none of it exists: keep the work your plugin does without background jobs where it already is.

### A `settings` list in a block { #settings-in-block }

A `settings` list inside a block is read at the block's apiVersion: its English texts (`labelEn`, `hintEn`, `confirmEn`),
`devices`, `linkOnly`, `help`, `link` and `qr` items, `"sync": false` and `unlockWith` all apply on a Kino that read the
block, and are ignored on an older one, which reads your base list. So:

- Keep every key of the base list with its type (else the block is dropped: `settingRetyped`) and its `sync`
  (`"settings" changes "sync" of the setting "<key>"`, also dropped: a value that syncs on one Kino and stays on the device
  on another would differ between the person's devices). A NEW key may say `"sync": false`.
- The two runtime features that depend on what the list may declare follow the list too: a `settingsStatus` answer's
  `hide` and an action's `setSettings` filling a `password` (both from apiVersion 13) are read at the block's apiVersion
  when the block replaced `settings`, and at your own apiVersion otherwise (a block that only adds a screen changes nothing
  for them).
- `setSettings` still fills only a `password` the list in effect declares, still refuses the whole field for an undeclared
  key or another type, never moves an `unlockWith` setting off its default, and the form saves the value as a typed one
  (sealed, never shown back, device-only with `"sync": false`).
- What else reads your own apiVersion stays so on purpose: the sealed `secrets` limit, the cipher key rules, Categorías,
  and every feature outside `settings`.

See also [the settings form](settings-form.md).

## Updates: new consents come first { #updates }

When an update of your plugin adds a red line (one of the capabilities above, `"fetchHosts": "any"`, `browser`,
`tracking`...) or a new host, Kino's update sheet shows it **first and open**, under «Nuevo en esta actualización»:

- By severity: any-host first, then the other capabilities, one grouped line for new insecure hosts, then the new hosts.
- Each line is a D-pad stop on the TV, with a «Hay más abajo» cue.
- What the person already approved stays behind «Ver detalles».

So one tap never approves something unseen. The update waits for the person; a plain line (`shared`) does not hold it back.
On a first install everything stays behind «Ver detalles», as before.

Describe in your release notes why you need the new reach. See also [What people see](what-people-see.md) and
[Publish](publish.md).
