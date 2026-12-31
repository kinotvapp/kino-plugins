# AGENTS.md: building a Kino plugin with an AI assistant

You are helping a person write a **Kino plugin**: a public GitHub repository with one JSON manifest
(`kino-plugin.json`) and one JavaScript ES module (`plugin.js`) that Kino, an Android app for phones
and TVs, runs inside a QuickJS sandbox. The plugin turns one source into search results, Home rows,
episodes and playable streams (video, live TV, music, podcasts); or it is a catalog that plays nothing, a screen of its own,
the transport of the person's Kino sync, a look for the whole app, or a provider of data to other plugins.

Your job: produce a plugin that **Kino accepts and that actually plays** (or does what it promises), verified with the Node
kit before anyone installs it. Kino is strict: every rule below is enforced by the app, not a style
suggestion. When this file and your prior knowledge disagree, this file and the guide win.

## Contents

This file is long (read it in parts: the line numbers say where each part starts). For a provider or a consumer of the
plugin protocol, the one-page summary is <https://kinotvapp.github.io/kino-plugins/en/protocol-quick/>.

| Line | Section |
| --- | --- |
| 122 | [0. The plugin's UI: screens first (one compact bar)](#0-the-plugins-ui-screens-first) |
| 155 | [1. Read first, in this order](#1-read-first-in-this-order) |
| 255 | [2. Before writing code, settle these with the person](#2-before-writing-code-settle-these-with-the-person) |
| 380 | [3. Workflow (scaffolds, copying the kit, testing)](#3-workflow) |
| 499 | [4. Hard rules (with the exact numbers)](#4-hard-rules-with-the-exact-numbers) |
| 501 | &nbsp;&nbsp;[Network: hosts, https, redirects](#network) |
| 568 | &nbsp;&nbsp;[Limits (from contract.json)](#limits) |
| 742 | &nbsp;&nbsp;[apiVersion 14: screens, panels, rooms, jobs, AI](#api14) |
| 779 | &nbsp;&nbsp;[The screen UI in one place (widgets, styles, answers, go, a search box)](#screen-ui) |
| 930 | &nbsp;&nbsp;[apiVersion 13: sockets, bytes, catalog, images, QR](#api13) |
| 993 | &nbsp;&nbsp;[Errors a plugin throws](#errors) |
| 1218 | &nbsp;&nbsp;[apiVersion 15: identity, notifications, stores](#api15) |
| 1337 | &nbsp;&nbsp;[apiVersion 18: app themes](#api18) |
| 1448 | &nbsp;&nbsp;[apiVersion 20: the plugin protocol (provider, consumer, hosts: a screen-only consumer declares none, open, recipes, kit)](#protocol) |
| 1628 | &nbsp;&nbsp;[A minimal consumer screen that draws clean, and its three traps](#minimal-consumer) |
| 1723 | &nbsp;&nbsp;[Sharing: Kino Social's wall door, and share cards (go.plugin, openFrom, ctx.caller, kino.image.thumbnail)](#share) |
| 1778 | &nbsp;&nbsp;[apiVersion 20: a browser window the person drives (visualBrowser)](#visual-browser) |
| 1813 | &nbsp;&nbsp;[apiVersion 21: files on the device (files)](#files) |
| 1838 | &nbsp;&nbsp;[apiVersion 22: where the person is (progress)](#progress) |
| 1891 | &nbsp;&nbsp;[apiVersion 23: the player slot (playerSlot)](#player-slot) |
| 1957 | &nbsp;&nbsp;[apiVersion 27: live by clock (clockLive), a lower base with enhancements["27"], kino.pluginApiVersion](#clock-live) |
| 2005 | &nbsp;&nbsp;[Getting a title ready ahead (resolveAhead, prepare)](#resolve-ahead) |
| 2050 | &nbsp;&nbsp;[The player panel (apiVersion 9)](#player-panel) |
| 2105 | [Kino Games (apiVersion 41): a game inside Kino](#kino-games) |
| 2229 | [5. Checklist before publishing](#5-checklist-before-publishing) |
| 2370 | [6. Being discovered ("De la comunidad")](#6-being-discovered-de-la-comunidad) |
| 2423 | [7. Common mistakes](#7-common-mistakes) |


**Start here, in this order:**

1. Settle with the person what the plugin does and the lowest `apiVersion` that works (section 2).
2. Start from a template or a kit scaffold, never from a blank file (section 3, step 1). `node sdk/init.mjs --help` lists the
   scaffolds: a source plugin (`--host`), a provider or a consumer of the plugin protocol (`--kind provider|consumer`), a
   store (`--store local|live`), a Kino Games game (`--kind game`, section "Kino Games"). Copy `sdk/` into the plugin **without `sdk/test/`**.
3. Write it following the hard rules (section 4), and check it with the kit before anyone installs it:
   `node sdk/validate.mjs .` (no `✗` line, and read every `!`) and `node sdk/run.mjs . <function>` (no `dropped` line on
   stderr; the exit code stays 0 even when nodes are dropped).
4. Go through the checklist (section 5) and the common mistakes (section 7) before publishing.

**A plugin of the plugin protocol (a provider or a consumer)?** Read the one-page summary first:
<https://kinotvapp.github.io/kino-plugins/en/protocol-quick/> (manifest shapes, exports, a minimal checked consumer screen, the
test commands and the five traps, under 110 lines), then the protocol part of section 4 (see the contents above).

**apiVersions at a glance.** apiVersion 8 (Kino 0.9.54) adds music and podcasts; `"catalogOnly": true` (Kino 0.9.54, any
apiVersion) makes a catalog that plays nothing (lists, ratings); the `syncProvider` capability (apiVersion 12, Kino 0.9.74)
carries the person's own Kino sync between their devices. apiVersion 13 (Kino 0.9.74) adds
sockets, streams and images the plugin serves itself, a SQLite catalog, a larger storage and QR codes. apiVersion 14
(with Kino 0.9.74 as well) adds **screens**: a full-screen canvas the plugin
describes as a JSON tree that Kino draws on the phone and the TV, plus player-panel tabs on any title, rooms over the
Internet, background jobs, small results shared between the person's devices and Kino's text AI. apiVersion 15 (Kino 0.9.77) adds `identity` (who the person is, without a sign-up),
`notifications` (notices in the Home bell) and `pluginStore`: a plugin that is a **store**, a source of plugins for
Kino's own store. apiVersion 16 (Kino 0.9.78) adds `coins` (`kino.coins`: the person's Kino coin balance, and giving a
coin), and Kino 0.9.78 adds `kino.sync.setActive` for a sync provider. apiVersion 17 (Kino 0.9.81)
adds `kino.library.stats`, `perProfile` jobs, `kino.tmdb` in jobs, the `pages` widget and `hero` style,
the `share` and `enableJob` answers and `go.search` with `"scope": "all"`. apiVersion 18 (Kino 0.9.81
as well) adds **app themes**: `appThemes` in the manifest
(whole-app looks as data, optionally sold for kinos), and the `go.useTheme` and `go.setExperience` screen actions with
`activeTheme` (section 4, "apiVersion 18: app themes"). apiVersion 19 (Kino 0.9.81 too) adds the `lyrics` capability and
`go.installPlugin`; apiVersion 20 (Kino 0.9.81) adds the **plugin
protocol**: a plugin opens named doors in `provides` and another uses them through Kino with `consumes` and
`kino.plugins.call` (section 4, "apiVersion 20: the plugin protocol"), and `kino.visualBrowser`, **a web window the person
drives** to sign in or finish a step (manifest `"visualBrowser": true`; section 4, "apiVersion 20: a browser window the person
drives"). apiVersion 21 (Kino 0.9.82) adds the `files` capability: **files on the
person's device**, picked by the person (`kino.files`; section 4, "apiVersion 21: files on the device"). apiVersion 22 (Kino
0.9.83) adds the `progress` capability: **where the person is** in a chapter or a book, kept by Kino for the plugin to read
back (`kino.progress`; section 4, "apiVersion 22: progress"). apiVersion 23 (Kino 0.9.83 too) adds the `playerSlot`
capability: **up to three small elements in the top-right corner of the TV player** (a clock, a score, a logo, a button;
section 4, "apiVersion 23: the player slot"). Kino 0.9.83 also adds, with no new apiVersion, an `Image`'s `headers`
(`Referer`, `User-Agent`) for sites that need their own Referer. Kino 0.9.84 adds, with no new apiVersion, **share cards**:
`go.plugin` (open another plugin's screen or search), the manifest's `openFrom.routes` (which of your screen routes other
plugins' cards may open), `ctx.caller` for protocol providers and `kino.image.thumbnail` (section 4, "Sharing"), and the
`fullscreen` ui operation for an immersive screen. apiVersion 24 (Kino 0.9.85) lets a stream's `drm` be a list and adds
ClearKey; apiVersion 25 (Kino 0.9.86) lets a stream subtitle carry its own decrypted `text`; apiVersion 26 (Kino 0.9.87) lets
an **app theme paint**: `surfaces`, `style.gloss`, `layout`, `assets`, `background.image`, `typography.fontFamily` (section
4, "apiVersion 18: app themes", level 2), and Kino 0.9.87 lets `kino.visualBrowser` read the page's `localStorage`
(`collect.localStorage`, `doneWhen.localStorage`; section 4, "a browser window the person drives"). apiVersion 27 (Kino 0.9.88) adds `clockLive`: **a live stream Kino builds itself from a CDN's media clock** (section 4,
"apiVersion 27: live by clock"). Kino reads it from the plugin's **feature apiVersion**, so a plugin keeps its base, adds
`"enhancements": { "27": {} }` and checks `kino.pluginApiVersion` (Kino 0.9.88) at run time. Kino 0.9.88 also adds, with no
new apiVersion, `"resolveAhead": true` and the optional `prepare(ref)` export (**a title made ready while the person reads
its page**; section 4, "Getting a title ready ahead"), http pictures on screens (`kino.screen.httpImages`), a compact 40 dp
plugin button on the TV, and gives the identity token only to the author keys in `kinoIdentity.tokenAuthors`. **Valid `apiVersion` values run from 1 to 44 (43, Kino 1.1.1, adds the `layout` of a store's `storeSync` answer; 44, needs Kino 1.2.0 or later, adds drawing properties and your own fonts on screens, the `aiProvider` capability and `homeSections` for the phone's Home).** Kino 1.2.0 also adds, with no new apiVersion, `trailerByIds` (your `trailer` also answers for other plugins' titles), `size.width`/`height` in dp (apiVersion 44), numbers in a `stream`'s `pick`, `metaMany` (many titles in one `meta` call, `{width}` in its `poster`/`backdrop`), `from` in `trailer`'s answer, and an order where `meta` plugins come before TMDB. With no new apiVersion, Kino 1.1.2 adds `kino.haptics`, `screen.orientation`, `startAtMs` in the screen `video` node (`kino.screen.videoStartAtMs`) and a shorter install sheet; **Kino 1.2.0 or later** is needed for `kino.pluginVersion` / `kino.pluginRepo`, `go.installPlugin` updating an installed plugin, `go.updateResolver`, `alternatives` and `reading` on byte streams and downloading them. apiVersion 40 (Kino 1.0.0) adds the `trailer` capability (a trailer for the title's page, also in `enhancements["40"]`); apiVersion 41 (Kino 1.1.0) adds `screen.web` (**Kino Games**: a local HTML page, canvas or WebGL, that the screen runs full screen and offline, with its own page-side `kino` bridge and the `web_<name>` exports of `plugin.js`; read the section "Kino Games" below and <https://kinotvapp.github.io/kino-plugins/en/games-start/>); apiVersion 42 (Kino 1.1.0) adds the manifest's `devices` (the platforms a plugin appears on: `phone`, `tv`, `desktop`; also in `enhancements["42"]`). Kino 1.0.0 also adds, with no new apiVersion, `kino.visualBrowser.open`'s `hide` and `collect.cookiePaths`, plugin image references in screen pictures, and `adultsUnlocked` / `go.adultUnlock`. Kino 1.1.0 also adds **plugin developer mode** (`npm run push -- --watch` installs the plugin on a device over adb and reloads it on every save: <https://kinotvapp.github.io/kino-plugins/en/dev-mode/>), the kit's **MCP server** (`sdk/mcp/server.mjs`: <https://kinotvapp.github.io/kino-plugins/en/mcp/>), Telegram linking on demand (Kino asks to link Telegram only for a plugin with `identity` or `vault`) and switches Kino coins off (`kino.coins` answers `disabled`; every theme is free). apiVersion 28 (Kino 0.9.90) adds the
`vault` capability (`kino.vault.get()`, needs `identity`). apiVersion 29 and 30 (Kino 0.9.91) add `go.searchScreen`,
`go.relinkTelegram` and `kino.plugins.setup` / `setupStatus`. apiVersion 31 (Kino 0.9.93) adds federation (`consumes` by
`author`, `kino.plugins.callAll` / `providers`, a card's `origin`), the `manage` capability, bundles, `go.uninstallPlugin` and
the `success` colour role; 32 adds the music queue (`queue`, `kino.player.queue`, `upNext`); 33 adds `go.applyImageTheme`; 34
adds the `resolver` role and `embed` in `resolve()`. apiVersion 35 (Kino 0.9.94) adds `job.plugins`, `go.episode`,
`go.addShortcut`, the `homeWidget` capability (`widget()` export), `go.searchHere`, `screen.insets` / `screen.caps`,
`scaffold.immersive`, `focusDetails` with `focusData.id` / `logo` and `focusSlot` `"logo"`; `manifest.shareCatalog`,
`manifest.catalogLarge` (a catalog of 1,000,000 items in 512 MiB) and `gunzip` up to 15 MB need no new apiVersion. apiVersion 36
(Kino 0.9.95) adds the `video` screen node (a plugin plays a channel or an item inline in its own screen, at most 1 per screen); with no
new apiVersion Kino 0.9.95 adds `kino.crypto.xor` and the `"sha256-ctr"` algorithm, the `connectTo` option of `kino.fetch`
(`kino.fetchConnectTo`), `kino.catalog` in background jobs with bigger caps for `catalogLarge`, and `ass`/`ssa` subtitles. apiVersion 37
(Kino 0.9.96) adds `kino.theme.applyFromUrl` / `applyFromImage` (an image as the person's theme, behind Kino's own sheet, from a press)
and `startAtMs` on a live channel's `resolve` answer; with no new apiVersion Kino 0.9.96 adds per-word lyrics timing (`endMs`, `words`)
and lets the visual browser reach any public https host under an approved `"fetchHosts": "any"`. apiVersion 38 (Kino 0.9.99) adds `slot.surfaces` (`tv`, `phone`, `music`: the player slot on the phone's video and music players), `surface` in the slot context and `play` in a slot press's answer. apiVersion 39 (Kino 0.9.99) adds the `codec` capability and its manifest `codec` block: a companion codec app decodes audio or video Kino cannot (https://kinotvapp.github.io/kino-plugins/en/codec/). With no new apiVersion Kino 0.9.99 also adds text streaming in screens (`stream`, `stream.door`, `caps` "stream"/"doorStream"), the screen `lifecycle` (ready/show/hide/close), `borderRadius`/`border`/`background` on `TextField`/`TextArea`, `kino.ai.ask` with `messages`/`tools`/`toolCalls` (also after a press and through a protocol door), `bundles` from any author with `bundleVersions`, a vault validated at install with a 24 h copy, and `ass`/`ssa` subtitles that keep their typesetting; Kino 0.9.97 adds `kino.catalog.importFile` and the `steady` screen timer. Each is
summarised in the section "apiVersion 28 to 44 at a glance" before the checklist; the pages are listed in
[What's new](https://kinotvapp.github.io/kino-plugins/en/changelog/). Kino 0.9.82 also adds,
with no new apiVersion, `onSwipeLeft`/`onSwipeRight`, `data:` images, `divider: false` on `AppBar`/`TabBar`, `logo`/`h` on
`heroCard` and optional borders in app themes. See
[What's new](https://kinotvapp.github.io/kino-plugins/en/changelog/).

## 0. The plugin's UI: screens first

For any plugin that needs its own screen, configuration, onboarding, dashboard or panel, build it with **Kino's screens
UI**: apiVersion 14, the `screen` capability with the `screen()` and `screenEvent()` exports, Flutter-style components
(`Scaffold`, `AppBar`, `TabBar`, `ListTile`, `Card`, `Form`, `TextField`, the `settings` node...), per-size values,
the phone and the TV drawn from the same tree. Keep the old settings form and the legacy panel format only for
compatibility. apiVersion 14 arrives with Kino 0.9.74: to stay installable on older Kinos, keep your
`apiVersion` and offer the screen through [`enhancements`](https://kinotvapp.github.io/kino-plugins/en/enhancements/). Put the code in `src/` and bundle it to
`plugin.js` with esbuild (generated, committed, checked with `check:built`:
[Structure a bigger plugin](https://kinotvapp.github.io/kino-plugins/en/structure/)). Validate with `node sdk/validate.mjs .` and `node sdk/run.mjs . screen`
(also `--device tv`). Follow the component catalogue ([layout, content and actions](https://kinotvapp.github.io/kino-plugins/en/screen-components/),
[forms, overlays and navigation](https://kinotvapp.github.io/kino-plugins/en/screen-forms/), [state, style and recipes](https://kinotvapp.github.io/kino-plugins/en/screen-reference/)) and the
[TV focus rules](https://kinotvapp.github.io/kino-plugins/en/screens/#tv-focus): Kino draws its focus ring only on nodes the person can press; a node the remote
must stop on just to read it gets `"canRequestFocus": true`. Section 4, "The screen UI in one place", summarises every
widget, style token, answer field, `go` shape and limit, so you can write a correct tree from this file alone.

**Every screen of a plugin uses one compact bar.** Out of the box a screen has two bars (Kino's title bar with the plugin's
name and Close, and your `AppBar` under it: about 150 dp of header on a phone). Root every screen in a `Scaffold` whose
`AppBar` sets `mergeWithKinoBar: true` (one bar: your `leading` where Close was, your `title` where the name was) and
`dense: true` (on a phone, 4 dp above and below the row instead of 16), and give the `leading` a real exit: `{ close: true }`
on the front page, a back to the previous view everywhere else. Both are plain booleans on every screen, not only one. The
TV ignores `dense`; a player panel ignores both. The unnamed route is `main` (your front page). A Home row item that opens a
screen is `open: { screen: { args } }` (no route) and the detail is pushed from the `open` answer, so Back returns to the
front page. A reader (manga, comics, long text) uses `Image` `fit: "width"`, a scroll with `zoom` and `onScroll`, and `pages`
with `reverse` and `progress`. While data loads draw a `Skeleton`, not a spinner; for many filters use a bottom sheet with a
search field, not a long row of chips. A screen has a 600-node budget: count it. See
[one compact bar](https://kinotvapp.github.io/kino-plugins/en/screen-components/#one-compact-bar) and the
[recipes](https://kinotvapp.github.io/kino-plugins/en/screen-reference/#recipes).

A plugin that wants to change **how the whole app looks** (colours, corners, type sizes, player controls, the menu logo) does
not draw anything: it declares `appThemes` (apiVersion 18) as data, and may add a small presentation screen whose button
turns the theme on with `go.useTheme`. See section 4, "apiVersion 18: app themes".

## 1. Read first, in this order

1. This file, whole.
2. The complete guide as one text file: <https://kinotvapp.github.io/kino-plugins/llms-full.txt>
   (English; the same pages in Spanish live at <https://kinotvapp.github.io/kino-plugins/>). It weighs
   about 3 MB, more than most context windows: **do not read it whole**. Use it as a reference and
   search it for the features the plugin uses (with the kit's MCP server, `kino_docs_search` and
   `kino_docs_read`). Read at least these pages, in order:
   [The contract](https://kinotvapp.github.io/kino-plugins/en/contract/),
   [The manifest](https://kinotvapp.github.io/kino-plugins/en/manifest/),
   [The `kino` API](https://kinotvapp.github.io/kino-plugins/en/kino-api/),
   [Limits and engine quirks](https://kinotvapp.github.io/kino-plugins/en/engine-limits/),
   [Test it locally](https://kinotvapp.github.io/kino-plugins/en/test-locally/),
   [Publishing](https://kinotvapp.github.io/kino-plugins/en/publish/),
   [Signed plugins](https://kinotvapp.github.io/kino-plugins/en/signed/),
   [What's new](https://kinotvapp.github.io/kino-plugins/en/changelog/), and for live TV
   [Live channels](https://kinotvapp.github.io/kino-plugins/en/live-channels/), and, when the plugin hands its titles to
   another installed app to turn them into a playable stream (apiVersion 11, Kino 0.9.66; the
   `externalResolve` capability),
   [External resolver apps](https://kinotvapp.github.io/kino-plugins/en/resolver/), and, when the plugin
   carries the person's Kino sync between their devices (apiVersion 12, Kino 0.9.74; the `syncProvider`
   capability), [Sync providers](https://kinotvapp.github.io/kino-plugins/en/sync-providers/), and, when the
   plugin needs sockets, bytes or images it serves, a catalog or QR codes (apiVersion 13, Kino 0.9.74),
   [Sockets and plugin-served bytes](https://kinotvapp.github.io/kino-plugins/en/bytes/),
   [Catalog and large storage](https://kinotvapp.github.io/kino-plugins/en/catalog/),
   [Images from the plugin](https://kinotvapp.github.io/kino-plugins/en/images/) and
   [QR codes](https://kinotvapp.github.io/kino-plugins/en/qr/), and, for a plugin with its own screen, a player-panel tab,
   rooms, background jobs or the text AI (apiVersion 14, Kino 0.9.74):
   [Screens](https://kinotvapp.github.io/kino-plugins/en/screens/), the component catalogue ([1](https://kinotvapp.github.io/kino-plugins/en/screen-components/), [2](https://kinotvapp.github.io/kino-plugins/en/screen-forms/),
   [3](https://kinotvapp.github.io/kino-plugins/en/screen-reference/)), [Rooms, the library and player control](https://kinotvapp.github.io/kino-plugins/en/rooms/),
   [Background jobs, shared results and AI](https://kinotvapp.github.io/kino-plugins/en/jobs-and-shared/), [The player panel](https://kinotvapp.github.io/kino-plugins/en/player-panel/#screen-kit),
   [Screens without raising your apiVersion](https://kinotvapp.github.io/kino-plugins/en/enhancements/) and [Structure a bigger plugin](https://kinotvapp.github.io/kino-plugins/en/structure/),
   and, when the plugin uses another plugin's data or offers its own to other plugins (apiVersion 20, Kino 0.9.81),
   [The plugin protocol](https://kinotvapp.github.io/kino-plugins/en/protocol/).
   For a plugin that is a store of plugins, or that uses the person's identity or the Home bell (apiVersion 15, Kino
   0.9.77): [Plugin stores](https://kinotvapp.github.io/kino-plugins/en/plugin-stores/),
   [Example stores](https://kinotvapp.github.io/kino-plugins/en/store-examples/),
   [Identity](https://kinotvapp.github.io/kino-plugins/en/identity/) and
   [Notices in the bell](https://kinotvapp.github.io/kino-plugins/en/notifications/). For Kino coins (apiVersion 16) and a
   month's habits (apiVersion 17): [`kino.coins`](https://kinotvapp.github.io/kino-plugins/en/kino-api/#coins) and
   [`kino.library.stats`](https://kinotvapp.github.io/kino-plugins/en/kino-api/#library-stats). For **app themes**
   (apiVersion 18, Kino 0.9.81): [App themes](https://kinotvapp.github.io/kino-plugins/en/themes/),
   then [`go.useTheme`](https://kinotvapp.github.io/kino-plugins/en/screen-forms/#go-use-theme) and
   [`go.setExperience`](https://kinotvapp.github.io/kino-plugins/en/screen-forms/#go-set-experience). For apiVersion 6
   features, the page of each one (and, for an overview of everything a plugin can change in how Kino
   shows it, [Customize your plugin](https://kinotvapp.github.io/kino-plugins/en/customize/)):
   [The settings form](https://kinotvapp.github.io/kino-plugins/en/settings-form/),
   [Signing every request](https://kinotvapp.github.io/kino-plugins/en/signed-streams/),
   [Moving saved titles](https://kinotvapp.github.io/kino-plugins/en/migrate/),
   [Section, categories and colors](https://kinotvapp.github.io/kino-plugins/en/section-theme/),
   [Logs and telemetry](https://kinotvapp.github.io/kino-plugins/en/diagnostics/),
   [Hidden browser](https://kinotvapp.github.io/kino-plugins/en/browser/). For a plugin that finds its links through Nuvio scrapers (apiVersion 11, Kino 0.9.71):
   [Plugins that use Nuvio scrapers](https://kinotvapp.github.io/kino-plugins/en/nuvio-plugins/) -- the manifest, the four `kino.nuvio` calls, the limits and a complete example plugin to copy.
   For a **Kino Games** game or any local HTML page (apiVersion 41, Kino 1.1.0), read the section "Kino Games" of this
   file, then [Kino Games](https://kinotvapp.github.io/kino-plugins/en/games-start/),
   [Your first game and the manifest](https://kinotvapp.github.io/kino-plugins/en/games/),
   [Canvas and the game kit](https://kinotvapp.github.io/kino-plugins/en/games-canvas/),
   [Limits, the network wall and rooms](https://kinotvapp.github.io/kino-plugins/en/games-limits/) and
   [Tools and MCP servers](https://kinotvapp.github.io/kino-plugins/en/games-tools/) (sprites, levels, 3D models and the
   MCP servers that make them). For a **title trailer**
   (apiVersion 40, Kino 1.0.0): [Title trailer](https://kinotvapp.github.io/kino-plugins/en/trailer/). To choose the
   **platforms** a plugin appears on (apiVersion 42, Kino 1.1.0):
   [`devices`](https://kinotvapp.github.io/kino-plugins/en/manifest/#devices). To **try it on a real device** while you
   write it: [Plugin developer mode](https://kinotvapp.github.io/kino-plugins/en/dev-mode/). If your client speaks MCP, the
   kit's [MCP server](https://kinotvapp.github.io/kino-plugins/en/mcp/) gives you these docs, the contract and the kit as
   9 tools (including `kino_push`, which installs the plugin on a device in developer mode).
3. The machine-readable contract: `contract.json` (every number and rule) and `kino.d.ts` (every
   shape and the whole `kino` API), at <https://kinotvapp.github.io/kino-plugins/reference/contract.json>
   and <https://kinotvapp.github.io/kino-plugins/reference/kino.d.ts>, and also in the template.
4. The complete reference: `plugin.js` and `kino-plugin.json` in
   [kinotvapp/kino-plugin-own-server](https://github.com/kinotvapp/kino-plugin-own-server) -- raw at
   <https://raw.githubusercontent.com/kinotvapp/kino-plugin-own-server/main/plugin.js> and
   <https://raw.githubusercontent.com/kinotvapp/kino-plugin-own-server/main/kino-plugin.json> -- use
   nearly every feature up to apiVersion 7 a plugin can have ("Tu servidor" 1.5.0): every setting type
   and the settings form, a session, `kino.storage`, downloads, copies, request signing, `live` items
   and `channels` in every shape, a section, `migrate`, `meta`, `subtitles`, `tracking` and
   `segments`. Study it whenever the plugin needs settings, auth,
   downloads or live channels. For a plain plugin with no settings or login, read
   `plugin.js` in [kinotvapp/kino-plugin-archive](https://github.com/kinotvapp/kino-plugin-archive)
   instead, the simpler reference for the five basic capabilities. For **music or podcasts**, read
   [Music and podcasts](https://kinotvapp.github.io/kino-plugins/en/contract/#music-podcasts) in the
   contract (apiVersion 8, Kino 0.9.54) and `plugin.js` in
   [kinotvapp/kino-plugin-archive-audio](https://github.com/kinotvapp/kino-plugin-archive-audio), the
   reference audio plugin (`music` and `podcast` items, `episodes` for every audio ref). For a **sync
   provider** (apiVersion 12, Kino 0.9.74), the references are three public repositories:
   **Sync-Gram** (`kinotvapp/kino-plugin-sync-gram`, id `sync-gram`, a Telegram bot of the
   person's own: `"hosts": ["api.telegram.org"]`, a multipart upload through `kino.fetch` without decoding
   the blob, `action.link` + `setSettings` to link the chat, `help` + `link` settings, `keySecret`) for a
   provider on a third-party service, and **Sync Servidor** (`kinotvapp/kino-plugin-sync-server`, not listed, installed as
   `kinotvapp/kino-plugin-sync-server/plugin`; id `sync-server`, a
   single-file Node server with `GET`/`PUT /blob`, `If-Match` and 409, `"fetchHosts": "any"`) for a
   provider on a server the person runs, and **Sync-Gram Cuenta** (`kinotvapp/kino-plugin-sync-gram-account`, not
   listed, installed by pasting `kinotvapp/kino-plugin-sync-gram-account`; id `sync-gram-account`, apiVersion 13: the
   person's own Telegram account over MTProto on `kino.ws`, `["syncProvider", "socket", "storageLarge"]`,
   `sync.generateKey`, a one-shot `"sync": false` two-step password in `provision`, a `"sync": false` phone `text`,
   `settingsStatus` `hide` by sign-in stage, a TV-only `qr` login) for a provider on the person's own account. All
   three have tests that run offline against a local imitation of the service.

Do not rely on memory of other plugin systems (Kodi, Stremio, Cloudstream…): the contract is different.

## 2. Before writing code, settle these with the person

- **The source**: the site or API, and whether it needs a login, an API key or a server address the
  person types. Credentials always come from `settings` (type `password` for secrets), never from
  the code.
- **The hosts**: every host your code calls **and** every host the video, subtitles, audio tracks,
  HLS/DASH segments and keys, and redirects land on. Look at real responses (`curl -sIL`) to find
  redirect targets and CDNs.
- **What it offers**: movies, series (with `episodes`), Home rows (`home`, and `browse` for "Ver más"),
  live channels (`live` items at apiVersion 2, or the En vivo tab with `channels` at apiVersion 3), music
  and podcasts (`kind: "music"` / `"podcast"` items, apiVersion 8). A catalog with **no video of its own**
  (a TMDB list, ratings) declares `"catalogOnly": true` (Kino 0.9.54, any apiVersion; older Kino ignores
  it), and still declares and exports a `resolve` that throws `kino.error("not_found", …, { userMessage })`
  plus `search` or `home`, so Kino 0.9.53 and older keep installing it.
- **The lowest `apiVersion` that works**: `1` unless you need `download`, `drm`, `insecureHttp`,
  `"hosts": []`, or `live` items (`2`), `channels`/`liveStreamHosts` (`3`), or a `list` setting,
  `"streamHosts": "any"` or sealed `secrets` (`4`), or an author `signature` (`5`, Kino 0.9.45+), or
  anything in "apiVersion 6" in section 4 (`6`, **Kino 0.9.50+**; Kino 0.9.49 and older refuse the
  whole plugin with "Este plugin necesita una versión más nueva de Kino"). `apiVersion` 6 = Kino
  0.9.50: never declare 6 "just in case". `7` only for `tracking` or `segments` (Kino 0.9.51+); `8` only
  for `music`/`podcast` items or the optional `details(ref)` export (a movie's own details for its title
  page; Kino 0.9.54+; Kino 0.9.53 and older refuse an apiVersion 8 plugin). From
  apiVersion 8 `details` is a reserved export name: never export a helper called `details`. `9` for the
  player panel, `settingsLayout`, the `labelEn`/`hintEn`/`confirmEn` texts or a hand-written
  `"fetchHosts": "any"` (Kino 0.9.55+); `10` only for `playlists` (Kino 0.9.65+); `11` only for
  `externalResolve` / `externalResolver` (Kino 0.9.66+) or the `nuvio` capability (`kino.nuvio`, Kino 0.9.71+;
  older Kino refuses an apiVersion 11 plugin); `12` only for `syncProvider`, the manifest's
  `sync` block or a `link`/`help` setting (**Kino 0.9.74+**; Kino 0.9.73 and older refuse an apiVersion 12
  plugin). An action's `setSettings` and `link` answers need no new apiVersion (Kino 0.9.74; older Kino
  ignores them). `13` only for `socket`, `byteSource`, `storageLarge`, `catalog`, `qrScan`, `imageSource` or a
  `qr` setting, `syncProvider` next to `socket`/`storageLarge`/`catalog`/`qrScan` without `resolve`/`search`/`home`,
  `setSettings` on a `password`, `sync.generateKey`, a `"sync": false` password in `sync.provision`, `settingsStatus`
  `hide` or `"sync": false` on a `password`/`text`: **Kino 0.9.74** (every Kino before 0.9.74 refuses an apiVersion
  13 plugin, as it refuses 12). `14` only for
  `screen`, `library`, `playerPanelTab`, `playerControl`, `room`, `schedule` (with `jobs`), `ai`, `shared`, a setting's
  `unlockWith` or `kino.fetch`'s `maxBytes`/`stopAt` (Kino 0.9.74; to stay installable on older Kino offer the first eight
  through `enhancements` instead); `15` only for `identity`, `notifications` or `pluginStore` (Kino 0.9.77); `16` only for
  `coins` (Kino 0.9.78); `17` only for `kino.library.stats`, a `perProfile` job, `kino.tmdb` inside a job, the bigger AI job
  budget, the `pages` widget, the `hero` text style, the `share`/`enableJob` answers or `go.search` with `"scope": "all"` (Kino
  0.9.81); `18` only for `appThemes`, `go.useTheme`, `go.setExperience`, `activeTheme` or
  `"hosts": []` in a themes-only plugin (Kino 0.9.81); `19` only for `lyrics` or
  `go.installPlugin`; `20` only for a top-level `provides`/`consumes` (the plugin protocol) or a plugin that only provides
  (both Kino 0.9.81); `21` only for `files` (Kino 0.9.82); `22` only for `progress` (Kino 0.9.83;
  a plugin that already has users puts it in `enhancements["22"]`); `23` only for `playerSlot` and its `slot` block (Kino
  0.9.83; or `enhancements["23"]` with both); `24` only for a stream's `drm` as a list or `type:
  "clearkey"` (Kino 0.9.85); `25` only for a stream subtitle's own `text` (Kino 0.9.86); `26` only for the level-2 keys of an app theme
  (`surfaces`, `style`, `layout`, `assets`, `background.image`, `typography.fontFamily`; Kino 0.9.87); `27` only for
  `clockLive` (Kino 0.9.88), and even then keep a lower base with `"enhancements": { "27": {} }` (Kino reads `clockLive` from the
  feature apiVersion). A provider that already has users keeps its `apiVersion` and puts `provides` in `enhancements["20"]`
  instead. `resolveAhead`, `prepare`, `kino.pluginApiVersion` and `kino.screen.httpImages` (Kino 0.9.88) need no apiVersion. **17 to 20 need Kino 0.9.81**: every older Kino refuses the whole plugin, so use them only when the
  plugin needs them. `kino.crypto`'s byte
  operations (`aesIge`, `aesIgeVerify`, `modPow`, `gunzip`, `convert`) are gated on the Kino version, not on the
  manifest (Kino 0.9.74 has all five, an older Kino none): feature-detect each one with
  `typeof kino.crypto.convert === "function"` and keep a fallback.
- **Whether it builds on another plugin** (apiVersion 20, Kino 0.9.81): if the data it needs already comes from an
  installed plugin that opens a door (for example TMDB 1.3.0 and later, door `movies`), the plugin can be a **consumer**
  of that door instead of fetching the data itself; if the person wants other plugins to reuse what theirs knows, it can
  be a **provider**. Read the provider's `provides` (its manifest is the door's documentation) before writing a line, and
  follow "apiVersion 20: the plugin protocol" in section 4.
- **A "Compartir" (Share) action: offer one in every plugin.** The owner of Kino asks that every plugin let the person share
  what they are watching to Kino Social: a button in the plugin's screen (on a title page with the title, and/or in the bar,
  text only) that sends a text, plus the title when there is one, to Kino Social's `wall` door. It needs a screen (apiVersion
  14 or `enhancements["14"]`) and the plugin protocol (apiVersion 20 or `enhancements["20"]`, Kino 0.9.81); Kino Social only
  keeps a draft the person reviews and posts. Propose it to the person; follow "Sharing" in section 4. From Kino 0.9.84 the
  plugin can also declare `openFrom.routes`, so share cards can open its content.
- **Whether to sign it** (optional, `apiVersion` 5): ask whether the person wants people to know every
  update comes from them. If yes, follow "Signing" in section 4. Never sign without telling them
  what it is and that the key must be kept and backed up.
- Whether the person has the right to use the source. Do not help circumvent DRM: the only DRM path
  is a Widevine license the source itself hands out (the `drm` capability).
- **Offline downloads**: declare `download` (apiVersion 2) when the source allows saving titles.
  Kino (phones only) saves a movie or episode that is a progressive file (`mp4`, `mkv`, `webm`,
  `ts`…) or an HLS VOD stream (AES-128 keys fine; discontinuities kept unless the video/audio codecs
  change at one, which is refused); a live stream, DASH, SAMPLE-AES or any DRM never downloads; a video your plugin serves (`byteSource`) downloads from Kino 1.2.0, encrypted and playable only on that device. A
  download never asks about a host: a refused server ends it for good (the person plays the title
  once to approve a server playback would ask about, then downloads again).
- **Whether plain `kino.fetch` is enough** (it almost always is): fetch the real pages with `curl` and
  look for the video address in the HTML, JSON or a script. Only if a server's embed builds the address
  by running its own scripts does the plugin need the hidden browser (`"browser": true`,
  `kino.browser.capture`, apiVersion 6, a red consent line): see "The hidden browser" in section 4. If
  the site shows a captcha or "verify you are human", tell the person Kino cannot use that source that
  way: **never** try to get around it.
- **Several servers or languages per title?** Plan labelled lazy copies (apiVersion 6): resolve one,
  list the rest as `{ label, ref }` (section 4).
- **Does a `resolve` cost the person something?** (Kino 0.9.88.) Ask whether the source counts a play, spends a quota (a set
  number of calls an hour per account), a trial or a free play, or opens a hidden page each time `resolve` runs. If it does,
  never declare `"resolveAhead": true`: export `prepare(ref)` to warm a session or a token while the person reads the title
  page (it must spend nothing). If it does not, and the plugin has a `"fetchHosts": "any"` and a `"streamHosts": "any"` the
  person approves, `"resolveAhead": true` starts the video sooner. See "Getting a title ready ahead" in section 4.
- **Live from a CDN whose segments a clock names?** (apiVersion 27, Kino 0.9.88.) When a channel's segment URLs end in a
  growing number (the media clock, in ms) on an open CDN (no DRM, no per-request signature), the plugin may hand Kino the
  clock (`clockLive`) instead of a playlist. Ask for a real segment URL, the duration pattern (the playlist's `#EXTINF`s) and
  one instant with the segment that began then. Keep the base `apiVersion` and add `"enhancements": { "27": {} }`. See
  "apiVersion 27: live by clock" in section 4.
- **Optional apiVersion 6 extras to offer only when they fit**: a settings form with a status line and
  action buttons (an account to link and a "Cerrar sesión"), a section of its own and Categorías
  tiles, colors, `adult` marks for 18+ content, `telemetry` so its errors reach Kino's error tracker,
  `migrate` when the plugin replaces an older one. Each has a cost (approval prompts, more code): ask.
- **A sync provider?** Only when the person wants their Kino data (library, history, progress,
  settings, plugins) to travel between their devices through a service instead of the local network:
  a bot, a storage API, a server they run. Settle with them: the service, the **long random token** it
  gives each person (it becomes the required `sync.keySecret`: the plugin and its service CAN read the
  data, shown in red; a service without such a token cannot be a provider), what a second device needs
  (`sync.provision`), and the hosts. It is not a way to add content.
  See "Sync providers" in section 4.
- **A look for the whole app?** (apiVersion 18, Kino 0.9.81.) Settle the colours (a dark background, readable
  text: section 4 lists the pairs Kino checks), what the person may adjust (offer swatches: a TV remote cannot type a colour
  comfortably), whether the theme is free or costs kinos (then the author's 64-hex coins account for `payTo`), whether it
  looks best with the light or the full experience, and whether it needs its own logo or a presentation screen. A theme
  plugin needs no hosts, no capabilities and no code.
- If the person wants a **Nuvio scraper**, stop: Kino installs Nuvio repositories directly
  ([Nuvio scrapers](https://kinotvapp.github.io/kino-plugins/en/nuvio/)); no plugin needs writing.
- If the person wants a **CloudStream plugin** in Kino, stop too: from Kino 0.9.54 Kino installs the plugins of a
  CloudStream repository directly, through its CloudStream complement
  ([CloudStream plugins](https://kinotvapp.github.io/kino-plugins/en/cloudstream/)); `kino.cloudstream` exists only in
  those generated plugins, never in one you write.
- If the person wants a **Stremio addon** in Kino, stop too: Kino installs it from its `manifest.json`
  URL ([Stremio addons](https://kinotvapp.github.io/kino-plugins/en/stremio/)). Write a Kino plugin only
  for what an addon cannot do there (torrents and P2P are refused either way).

**The person may not program.** Explain each step in plain Spanish, run the commands yourself (say
which and why first), ask before anything irreversible (deleting files, pushing, publishing), and
give exact clicks for what they must do on GitHub or in Kino. Ask for the full terminal output or the
exact message Kino shows, never a summary.

## 3. Workflow

1. **Start from the template, not a fork** (Kino's community search leaves forks out). Use
   `kinotvapp/kino-plugin-archive` for a plain plugin (no settings, no login); use
   `kinotvapp/kino-plugin-own-server` instead when the plugin needs settings, auth, downloads or
   live channels; for music or podcasts, follow `kinotvapp/kino-plugin-archive-audio` (the reference
   audio plugin):
    - `gh repo create my-plugin --public --template kinotvapp/kino-plugin-archive --clone` (swap the
      template name for `kinotvapp/kino-plugin-own-server` when that fits better), or
    - `git clone https://github.com/kinotvapp/kino-plugin-archive` (or `-own-server`) somewhere
      else, then `node kino-plugin-archive/sdk/init.mjs my-plugin --host example.com` and copy its
      `sdk/` and `contract.json` into `my-plugin/` (the kit looks for `contract.json` next to
      `sdk/`). `init.mjs` never overwrites a file; `node sdk/init.mjs --help` lists its options.
    - **A plugin of the plugin protocol** (apiVersion 20) starts from the kit's scaffolds, the recommended starting point:
      `node kino-plugin-archive/sdk/init.mjs my-provider --kind provider --door <door> --call <call>` (provides-only: one
      door with a call and a stream, `"hosts": []`, a test that runs `proto`) or `node kino-plugin-archive/sdk/init.mjs
      my-consumer --kind consumer --repo <provider owner/name> --door <the real door> --call <a real call>` (a screen-only
      consumer with `"hosts": []`; `--host` only for a host its own `kino.fetch` really reaches: the install gate, one compact bar with a close leading, a detail route with
      a back, an error per code with a default, a stream switch and TV focus, tested against `test/provider`). `--door`,
      `--call` and `--stream` (default `quotes`, `byId`, `latest`) take the real door's names. **`test/provider` is a
      STAND-IN** (its README says so): replace it with a copy of the real provider (same door, call and stream names and
      types), then adapt the argument, the fields read and the test. Replace every placeholder they leave
      (`your-user/kino-plugin-quotes`, the `TODO:` Spanish `description`; check `screen.labelEn`). Then copy
      `sdk/` and `contract.json` in (both required; `kino.d.ts` is optional, only editor typings: the kit never reads it).
    - **Leave the kit's own tests out of the plugin.** `sdk/test/` (more than 60 files) is the kit's suite, not needed by a
      plugin. Copy `sdk/` without it, or delete it after copying (also in a repository made from a template):
      `rm -rf sdk/test` (PowerShell: `Remove-Item -Recurse -Force sdk\test`). Nothing in `sdk/` reads it when it runs.
2. **Write `kino-plugin.json`**: a new `id` (`^[a-z0-9][a-z0-9-]{1,39}$`, never a reserved one, never
   changed after release), `name`, `version` `0.1.0`, the lowest `apiVersion`, `entry`, `hosts`,
   `capabilities`, `settings` if needed, `description` in Spanish.
3. **Implement one named `export async function` per declared capability** (`search`, `home`,
   `browse`, `episodes`, `resolve`; `liveCategories` + `liveChannels` (+ optional `guide`, and optional `liveSearch` for a
   catalog too big to list whole: `liveSearch({ query })` returns channels like a `liveChannels`
   page, with the same `id`s; export it only if the source can really search) for `channels`; `migrate`
   for `migrate`; `meta` for `meta`; `subtitles` for `subtitles`). `download`, `drm` and `scopedSearch` are declarative: nothing to export. Other
   exports are required by a manifest field, not a capability: `section` (by `"section"`),
   `settingsStatus` (by a `status` setting), `action` (by an `action` setting), `sign` (by any stream
   with `signing: "request"`), `panel` (by `"panel"`, apiVersion 9; `panelAction` and `playerEvent` are optional); `categories` (needs `browse`) and `validateSettings` are optional.
   `syncProvider` (apiVersion 12) requires `syncPull` and `syncPush` (`syncStatus` optional), each taking one
   object argument (`null` for `syncStatus`). `byteSource` (apiVersion 13) requires `read` and `imageSource`
   (apiVersion 13) requires `image`; `socket`, `storageLarge`, `catalog`, `qrScan`, `files` (apiVersion 21) and `progress` (apiVersion 22) are declarative.
   `playerSlot` (apiVersion 23) requires both `playerSlot` and `playerSlotAction` (even with no button) and the `slot` block.
   Return plain JSON only.
   Kino loads exactly one file (`entry`), with no `require` and no module resolver, so do not split
   source across files that `plugin.js` imports at runtime. If the plugin is big enough to want more
   than one file for its own sake, write it split (e.g. `src/plugin.js` importing from
   `src/animeav1.js`) and bundle it to a single `plugin.js` before validating or publishing:
   `npx esbuild src/plugin.js --bundle --format=esm --outfile=plugin.js`. `plugin.js` is always the
   finished, single-file output — never hand-edit it if a `src/` exists.
4. **Validate the manifest and exports**: `node sdk/validate.mjs .` must exit 0.
5. **Run every function against the real source** and read what Kino would drop (stderr):

    ```
    node sdk/run.mjs . search "algo"
    node sdk/run.mjs . home
    node sdk/run.mjs . browse <row-ref>
    node sdk/run.mjs . episodes '<series-ref>'
    node sdk/run.mjs . resolve '<ref>'
    node sdk/validate.mjs . --run search "algo"
    ```

    For live channels: `node sdk/run.mjs . live categories`, `node sdk/run.mjs . live channels <categoryId>`,
    `node sdk/run.mjs . live guide <id,id>`, `node sdk/run.mjs . live search <query>` (for `liveSearch`), `node sdk/run.mjs live playlist <url|file> [--epg <url|file>]`,
    and `resolve <ref> --live` for a channel's ref. Settings: `--config key=value` (repeatable) or
    `sdk/config.json` (never committed). apiVersion 6: `node sdk/run.mjs . section [tab]`,
    `. categories`, `. theme`, `. settingsStatus`, apiVersion 9: `. panel <ref> [tab]`, `. panelAction <ref> <key> <press|change|submit>`, `. playerEvent <ref> <type>`, `. action <key>`, `. validateSettings '<json>'`,
    `./plugin.js migrate '{"kind":"title","ref":"…"}'`, `--within '<ref>' ./plugin.js search "…"`,
    `./plugin.js sign '{"url":…,"kind":"segment","ref":…,"context":…}'`,
    `--retry conflict:1 ./plugin.js resolve '<ref>'`, and `node sdk/validate.mjs . --run liveSearch <q>`
    for the 18+ marks. Lines marked `[dropped by Kino]` are what the app would drop. Screens (apiVersion 14+):
    `node sdk/run.mjs . screen` (and `--device tv`), `--state '<json>' . screenEvent <name> [arg] ['<value json>'] --trigger
    tap|change|submit`, `--lang en . screen` (the English texts; without it `run.mjs` draws the Spanish ones),
    `--context '{"activeTheme":"<id>"}' . screen` (apiVersion 18). Plugin protocol (apiVersion 20): a provider alone with
    `node sdk/run.mjs . proto <door>.<call> '<arg json>'` and `. proto <door>.<stream> ['<cursor json>']`; a consumer with
    `--context '{"installed":{"<owner/name>":true}}' --provider <provider folder> . screen` (and `screenEvent <name>`,
    `screenEvent protocol <alias>.<stream>`, `--cursor '<json>'`): see section 4. Themes (apiVersion 18):
    `node sdk/validate.mjs .` prints every theme's dropped tokens for the phone and the TV. Coins: `KINO_COINS_BALANCE=<n>`
    (default 5), `KINO_COINS_DISABLED=1`, `KINO_COINS_REVOKED=1`.
6. **Record fixtures and test offline**: `node sdk/run.mjs --record test/fixtures.json . search "algo"`,
   then `node --test test/plugin.test.mjs` (the scaffold's test: it validates the manifest and
   replays the fixtures offline). Name the file explicitly: a bare `node --test test/` does not work
   on every Node version, and a bare `node --test` would also run the kit's own suite if `sdk/test/` is still there
   (delete it: step 1). The kit's tests are only for someone changing the kit (you should not).
7. **Check what Node hides** (the kit is more permissive than Kino): grep `plugin.js` for the
   missing globals (section 4) and for any `throw` before the first `await` of an async function.
   Then, if the person has a phone or TV with Kino 1.1.0 or later at hand, **try it inside Kino**: they switch on Ajustes ▸
   Ajustes de todos los perfiles ▸ Plugins ▸ Modo desarrollador de plugins and adb debugging, and you run
   `node sdk/dev.mjs push --watch` (or `npm run push -- --watch`): the first push asks for consent on the device, later ones
   install by themselves and reload the open screen or game (an assistant with the MCP server can call `kino_push` for a single push while `--watch` runs in a terminal); read the logs with `adb logcat -s KinoPlugin/<id> KinoDev`.
   Signatures are not checked on a push. <https://kinotvapp.github.io/kino-plugins/en/dev-mode/>
8. **Publish**: public repository, `kino-plugin.json` and `plugin.js` at the root, `.gitignore` with
   `.kino-storage.json`, `.kino-cookies.json`, `.kino-secrets.json`, `sdk/config.json`; tag a release (`v1.0.0`);
   add the topic and a one-line GitHub description:
   `gh repo edit owner/repo --add-topic kino-plugin --description "…"` (or, on the repo page,
   About → ⚙ → Description + Topics → Save changes). Write a good Spanish `name` and `description` (and, from Kino 1.3.0, optionally up to 8 `screenshots`) in
   the manifest: that is what Kino's cards show (see section 6). The person installs it from Kino (on
   a phone: menu ☰ → Plugins → the + button; on a TV: Ajustes → Plugins → Agregar), typing
   `owner/repo` → Agregar → Instalar, and must try it in the app (search, episodes, play, and download
   if declared). The same field ("Escribe usuario/repositorio de GitHub o pega la URL del manifest
   (kino-plugin.json)") also takes the URL of the `kino-plugin.json` (GitHub `blob`/`raw`,
   raw.githubusercontent.com or `cdn.jsdelivr.net/gh/owner/repo@<exact ref>/…`, which all become
   `owner/repo`; jsDelivr needs an exact ref such as `@main` or `@v1.0.0`, `@latest` is the default
   branch, a range like `@1` is refused). From the Kino version after 0.9.49 a plugin can also live
   **outside GitHub**, shared as the `https` URL of its `kino-plugin.json` on any public server (the
   file must be named exactly that; `entry`/`icon` are read next to it; no IPs, `localhost` or local
   names). Such a `url:` install cannot use sealed `secrets` (refused), always counts as unsigned,
   updates from that same URL, and is never listed in "De la comunidad" (discovery only finds GitHub
   repositories with the topic). Recommend GitHub + topic unless the person has a reason not to.
9. **Updates**: raise `version` every time (an equal or lower version never reaches anyone). Adding
   hosts, `permissions`, `download`, `drm`, `channels`, `migrate`, `telemetry` (or `true` → `"verbose"`),
   `liveStreamHosts`, `streamHosts`, `browser` (or `true` → `"pages"`), an `insecureHttp` host, or `secrets` to a plugin that had none
   makes the update wait for the person's approval; so does adding `syncProvider` or `sync.keySecret`
   (never approved on its own), and adding any of `tracking`, `nuvio`, `library`, `playerPanelTab`, `playerControl`, `room`,
   `schedule`, `ai`, `identity`, `notifications`, `coins` or `pluginStore` (`contract.json` `capabilities.needsApproval`), a
   job's `perProfile`, or raising a `library` plugin to apiVersion 17 (its consent line grew). `shared` shows a plain line and
   waits for nothing; `appThemes` asks nothing at all. From Kino 0.9.50 updates are also checked at app
   start (at most every 12 h), a badge counts the waiting ones, and a failed call of a plugin whose
   update waits says "Hay una versión nueva de <name>: actualízala en Ajustes ▸ Plugins".

## 4. Hard rules (with the exact numbers)

<a id="network"></a>
**Network**

- `kino.fetch` reaches only the manifest's `hosts` (and servers the person typed in a `url`
  setting), over `https`, checked on **every redirect hop**. `*.example.com` does **not** cover
  `example.com`: list both. No IPs, no `localhost`, no `.local`/`.lan`/`.internal`/`.localhost`/`.home.arpa`,
  no bare `*`, no scheme/port/path in `hosts`. At least 1 entry (`[]` only from apiVersion 2 with a
  `url` setting, from apiVersion 18 in a themes-only plugin, from apiVersion 20 in a provides-only plugin or a screen-only
  consumer: [the consumer's hosts](#consumer-hosts)) and **no maximum from Kino 0.9.45**; Kino 0.9.44 and older refuse more than 20 (the
  kit warns "Más de 20 hosts: ..."), so with more than 20 hosts tell the person it needs 0.9.45+. During `resolve` and `episodes` only, a fetch to an undeclared `https` host asks the
  person (the call's clock stops meanwhile) -- at most 3 hosts per call, and none after the person
  rejects one; everywhere else it just fails as `host_not_allowed`. Declared names that resolve into
  the home network (including IPv6 prefixes embedding such an address) are refused, and plugin
  traffic never goes through a device proxy.
  Likewise, when the person opens a title, an undeclared `https` host of the returned `Stream` (video,
  subtitle, audio track, license) or one the player meets mid-playback is asked about once; a
  download or anything in the background is never asked. Never design around those questions:
  declare every host.
- Kino strips `Accept-Encoding` (and `Host`, `Content-Length`, `Transfer-Encoding`, `Connection`,
  `Cookie2`) from your headers and always hands you decompressed bodies.
- The `Stream` URL, subtitles, `audioTracks`, every HLS variant/segment/key, DASH `BaseURL`, and the
  `drm` `licenseUrl` must be on those same hosts. Images (`poster`, `backdrop`, `still`, `logo`) are
  the only exception: any `http` or `https` URL (a public IPv4 is fine), never a private address or local name. A screen's
  pictures follow that rule from Kino 0.9.88 (`kino.screen.httpImages`); before, they are https only.
- Plain `http` only for a server the person typed, or a host declared
  `{ "host": "…", "insecureHttp": true }` (apiVersion 2, no wildcard; shown in red to the person).
- **`"entry"` and `"icon"` never start with `./`.** Write `"plugin.js"`, not `"./plugin.js"`: Kino
  0.9.45 and older refuse the `./` (`El campo "entry" debe ser una ruta relativa a un archivo .js`)
  and the plugin does not install (an AI-generated plugin did exactly this and failed for about 35
  installs). Kino 0.9.46 and later tolerate it, but never rely on that. The kit's `validate.mjs` refuses it.
- `"liveStreamHosts": "any"` (apiVersion 3 + `channels`) frees only live channel streams, never
  `kino.fetch`, playlists, subtitles, licenses, movies or images.
- `"streamHosts": "any"` (apiVersion 4) lets what the plugin plays be on any public host: for a movie
  or episode the video, its manifest, redirects, `subtitles` and `audioTracks` (and its download);
  for a channel the `liveStreamHosts` rule. Never `kino.fetch`, images or DRM licenses, never the
  home network. Shown in red; prefer listing real domains. The person can grant the same rule
  themselves ("Permitir video de cualquier servidor", the broad video permission).
- `"fetchHosts": "any"` (Kino converts Nuvio scrapers with it; a hand-written plugin may use it from
  apiVersion 9, Kino 0.9.55) lets `kino.fetch` reach hosts you did not declare, without a question per host.
  The person approves it with a red consent line ("Puede conectarse a cualquier servidor público de internet
  (solo https, nunca tu red local)"). Only `https` on port 443, to a dotted public name or a public IPv4
  address; never the home network; a request budget (60 a minute per site, 600 every 10 minutes per plugin,
  else `rate_limited`). Declared `hosts` keep their own rules and spend no budget, so declare the primary
  sites and use it only for hosts that rotate. Check `kino.fetchAnyHost === true`. Below apiVersion 9 it is
  ignored in a hand-written plugin (`sdk/validate.mjs` says so). From apiVersion 4 any value but `"any"` is refused.
- `kino.device` (Kino 0.9.55, every apiVersion) is `"tv"` or `"phone"`, the UI Kino shows on this device; `undefined` on an
  older Kino, so treat anything but `"tv"` as the phone. Use it for what really differs on a TV box (fewer items per
  request, wording that says "en el control" instead of "toca"). The kit says `"phone"` unless `run.mjs --device tv`.
- `kino.seed(session)` (Kino 0.9.55, every apiVersion) is ONLY for a source that hands anonymous guest sessions to anyone
  and blocks regions from logging in: share ONE brand-new guest session you just created and proved works, never the
  person's own, at most once every few hours per device (keep the time in `kino.storage`), behind a setting the person can
  turn off, and mention it in the plugin's description. Feature-detect `typeof kino.seed === "function"`. Kino keeps only
  `sn`, `userId`, `userToken`, `jwtToken`, `mintedAt`, `customer`, `activeTime`, `availableTime` (the first three required),
  and sends them to its own error board only with the person's telemetry consent. Never add it to a plugin that does not
  need it. Reference: [kino.seed](https://kinotvapp.github.io/kino-plugins/en/kino-api/#seed).

**The engine is QuickJS, not Node, not a browser.** Missing: `setTimeout`, `setInterval`,
`setImmediate`, `queueMicrotask`, `Buffer`, `process`, `require`, `fetch`, `AbortController`,
`structuredClone`, `performance`, `crypto`, `WeakRef`, `Intl`. Present: `URL` (no punycode),
`URLSearchParams`, `atob`, `btoa`, `TextEncoder`, `TextDecoder` (UTF-8), `console` (`URL` has the
usual setters: `url.hostname = …` works). The extra globals Nuvio-converted scrapers get
(`setTimeout`, `AbortController`, `crypto.subtle`, `require`…) are **not** available to your plugin. Use
`kino.fetch`, `kino.sleep`, `kino.crypto`, `kino.storage`, `kino.html.select` (only in the app; the
Node kit's version throws). No `import`: one file; bundle anything else into it. `localeCompare`
and `toLocaleString` do not localize. No network calls at the module's top level (install loads it
offline). Never write a synchronous infinite loop: it cannot be interrupted.

<a id="limits"></a>
**Limits** (from `contract.json`)

| What | Limit |
| --- | --- |
| Manifest / entry file / icon | 16 KB / 1 MB / 128 KB |
| Memory / stack | 64 MB / 1 MB |
| Time per call | `syncPull` and `syncPush` 60 s, `syncStatus` 15 s (apiVersion 12); `search` 15 s; `home`, `browse`, `episodes`, `resolve` 20 s; `details` 20 s (apiVersion 8) (`resolve` 75 s for an approved `"browser": true` or `"pages"` plugin, and for one Kino generates from a Nuvio scraper or a Stremio addon); `liveCategories`, `liveChannels`, `guide` 20 s; `liveSearch` 15 s; `subtitles` 10 s; `track` 10 s and `segments` 8 s (apiVersion 7); apiVersion 6: `section`, `categories`, `validateSettings` 20 s, `settingsStatus` 10 s, `action` 30 s, `migrate` 10 s, `sign` 1.5 s; `meta` 6 s per plugin (no answer after that); `prepare` 15 s (any apiVersion, Kino 0.9.88, in the background, its answer ignored); all fetches and sleeps count (not the time the person spends answering a host question) |
| Module top level | 10 s |
| Idle sandbox | closed after 5 minutes |
| Timeouts | 3 in a row disable the plugin ("No responde") |
| `kino.fetch` | 15 s default, 30 s max; body 5 MB; request 1,048,576 characters (a `{ base64 }` body counted as its base64 text; inside `syncPull`/`syncPush` only, request, body and the answer up to ceil(`sync.maxBlobBytes` × 4/3) + 65,536); 60 requests per call (every redirect hop counts, refused ones too); 6 in flight at once; 3 host questions per call; 10 redirects |
| Cookies | 50 per domain, 64 KB total |
| `kino.storage` | 256 KB; `ttlMs` 1..2,592,000,000 (30 days) |
| `kino.sleep` | 0..5,000 ms |
| `kino.meta` (Kino 0.9.53) | 30 calls a minute per plugin; 8 s at most, inside your call's own limit; answers cached 30 minutes |
| `kino.tmdb` (Kino 0.9.53) | 40 calls per 10 s per plugin; 15 s per call; body 2 MB; not counted in `kino.fetch`'s 60 requests |
| `kino.crypto` | 5 MB data; PBKDF2 100,000 iterations, 64-byte keys; `randomBytes` 1,024; `modPow` 4,096 bits (Kino 0.9.74) |
| `kino.ws` (apiVersion 13, Kino 0.9.74) | `wss://` to a declared host, port 443; 4 sockets; 8 MiB queued unread per socket; 786,000 bytes per frame sent (decoded); `recv` ≤ 60 s |
| `byteSource` (apiVersion 13, Kino 0.9.74) | `read` 20 s, one at a time, ≤ 1 MiB at an offset multiple of 4,096; `handle` 1..512 chars; 3 streams open on the device (2 before Kino 1.2.0; +2 served to TVs, +1 read by a download); `reading` `chunkBytes` 262144/524288/1048576, `ahead` 0..8, `keep` 1..23 (Kino 1.2.0); 3 timed-out reads in a row stop the stream |
| `kino.catalog` (apiVersion 13, Kino 0.9.74) | 100,000 items and a 64 MiB file; `id` 1..128, `title` 300, `data` 4,096 bytes of JSON; 500 per `upsert`/`get`/`remove`; `search` `limit` ≤ 100, `offset` ≤ 1,000,000, `q` ≤ 256 |
| `storageLarge` (apiVersion 13, Kino 0.9.74) | 16 MB total, 2 MB per value, 1,000 keys of ≤ 256 chars; device-only, never synced, not in backups |
| `kino.qr.scan` / `qr` setting (apiVersion 13, Kino 0.9.74) | only from a settings `action` or `panelAction`, phone only; 120 s; `title` ≤ 80; scanned text ≤ 4,096; a `qr` setting's text ≤ 512, `refreshMs` 2,000..60,000 |
| `kino.files` (apiVersion 21, Kino 0.9.82) | `pick`/`pickFolder` only from a settings `action`, `panelAction` or a `screenEvent` that follows a tap or submit (else `not_allowed`); 180 s; `read`/`readText` ≤ 2,000,000 bytes a call; 500 handles, 20 folders, 5,000 files read from a folder, 50 in one pick; `copy: true` ≤ 64 MB a file and 1 GB in all |
| `image` (`imageSource`, apiVersion 13, Kino 0.9.74) | 10 s; base64 JPEG/PNG/WebP ≤ 262,144 bytes decoded; `handle` 1..512; one call at a time per plugin, never while a byte stream of yours plays |
| Log message | 2,000 characters; for a plugin with `"telemetry"` (apiVersion 6; no other plugin sends lines), a failed call's last 30 lines (300 chars each, scrubbed, 2 KB) go with the error report: log steps and statuses, never what the person typed, a secret or a setting value |
| Return value | 2,000,000 characters of JSON |
| Results | `search` 100; `home` 20 rows × 60; `browse` 100/page; `episodes` 5,000 (+50 `seasons`); `ref` 4,096 chars; `next` 2,048 chars; `id` `^[A-Za-z0-9._~-]{1,128}$` |
| Live (apiVersion 3) | 200 categories; 500 channels/page, 10 pages at first then 5 more per scroll, up to 10,000 channels (200 pages)/category; `liveSearch` keeps 100 channels, asked from 2 characters; `guide` 50 channels, 24 h, 100 entries/channel; `number` 1..9999 |
| Settings | 12 with a value, plus 16 `section`/`status`/`action`/`link`/`help` (apiVersion 6; `link`/`help` apiVersion 12, 4 of each, link `url` 2,048, help `title` 60 and `body` 2,000); `text` 500, `url` 2,048, `password` 500 characters; a `list` holds up to `max` entries (1..50, default 20), each of 1..4 `text`/`url` fields; `status` text 200, action `message` 300, `confirm` 120, `clearSettings` 12 keys |
| `secrets` (apiVersion 4) | 16; names `^[A-Za-z][A-Za-z0-9_]{0,31}$`; values 1..4,096 bytes (1..8,192 at apiVersion 6); typed cipher keys 16/24/32 bytes (apiVersion 6) |
| Stream (apiVersion 6) | `alternatives` 8 (any apiVersion; lazy and concrete together); `label` 48 chars; lazy `ref` 512 chars; `alternateHosts` 6; `signContext` 4,096 chars; 3 `resolve` retries |
| Hidden browser (apiVersion 6) | one page at a time in the whole app; `capture` `timeoutMs` ≤ 25,000 (default 18,000), ≤ 8 media, 10 subtitles; `page` `timeoutMs` ≤ 25,000 (default 15,000; Kino cuts it to the call's remaining time minus 1.5 s; pass ~12,000 in `search`), never from `categories`, top document on your hosts, 20 reads a minute; automatic fallback waits ≤ 20 s per lazy copy |
| Player panel (apiVersion 9) | `panel`/`panelAction` 20 s, `playerEvent` 5 s; 40 top-level elements, 120 nodes, depth 4, 6 per row; title 60, button/input label 40, text 1,000; 6 tabs; values 50 keys per scope, 500 characters; `message` 160 |
| `kino.nuvio` (apiVersion 11, Kino 0.9.71) | 20 calls a minute per plugin; 1 to 4 `nuvioRepos`; up to 12 scrapers per `use`/`streams` call (`streams` asks 4 at a time); 60 s per scraper (`timeoutMs` 2,000 to 60,000); installs 45 s each; `available` up to 200 scrapers; scraper filter up to 64 ids; query 4,096 characters; `resolve` 75 s |
| Section / categories (apiVersion 6) | label 20; 8 tabs × 24 chars; hero text 300; 24 category tiles, titles 40 |
| Error text | `kino.error` detail 200 characters; `userMessage` 160 (apiVersion 6) |
| Sync provider (apiVersion 12) | blob ≤ `sync.maxBlobBytes` ≤ 4,194,304 bytes decoded; `pullEveryMs` ≥ 30 s, `pushDebounceMs` ≥ 5 s; 60 rounds an hour; `provision` 8 keys; `kino.sync.remoteChanged()` once per 30 s; action `setSettings` 8 keys, link `candidate` 64 characters; `kino.sync.setActive` (Kino 0.9.78) waits up to 120 s for the person's answer |
| Manifest texts | `name` 40, `description` 300, `author` 60, `homepage` 200 characters; `version` `MAJOR.MINOR.PATCH` (each ≤ 6 digits, no leading zeros); `color` `#RRGGBB`; `entry`/`icon` paths ≤ 200 characters; setting `key` `^[a-z][a-zA-Z0-9_]{0,31}$`, `label` 40, `hint` 80 (a `section` hint 300), `select` 20 options of ≤ 40 characters |
| Signing lane (apiVersion 6) | `sign` 1.5 s per call, 3 s in all for one request |
| Screen (`screen`, apiVersion 14) | `screen`/`screenEvent` 20 s each; tree depth 10, 600 nodes, 500 items per list, 1,000 titles per tree (60 drawn at once in a rail or grid); state 64 KB; a text 2,000 characters; events 100 ms apart, 8 waiting; 1 pop-up open, 3 dialog buttons, 8 menu items; 8 `ui` operations per action; `config` 32 keys; 3 timers of 1 s..24 h (3 failures switch one off); toasts 2,000..8,000 ms (default 3,500); `go.screen` `route` 64 characters, `args` 4 KB; `go.search` `q` 200; `go.url` `href` 2,048 (10 a minute), `go.copy` 500 characters / 6 lines (20 a minute); one page-opening `go` per 500 ms; manifest `screen.label` 1..20, `settingsButton.label` 1..40, `iconFile` 96×96 PNG ≤ 24 KB |
| Player panel tab (`playerPanelTab`, apiVersion 14) and `playerControl` | contributed tab label 24 characters; controlled player actions: 30 a minute, one seek or pause per second per plugin, never while Kino is in the background, a Kino dialog is up or the person seeks; only `pause` on live |
| `kino.library` (apiVersion 14) | `limit` default 50, at most 100; 30 calls a minute (with `stats`); times rounded down to the day, `progress` to 0.01; never 18+; only from `screen`, `screenEvent`, `home`, `section`, `search` (and jobs) |
| `kino.library.stats` (apiVersion 17) | `month` `yyyy-mm` (the current one by default); `top` ≤ 20 titles; nothing finer than the month |
| `kino.room` (apiVersion 14) | payload 8,192 bytes, 4 levels deep; 5 messages a second, 100 and 256 KB a minute per member; 2..8 members (default 6); TTL 10..240 min (default 120); code 4..12 digits (default 12); mailbox 200 events / 15 min, `inbox` `limit` ≤ 50; 2 joined + 1 hosted per device, 2 per plugin; 5 wrong codes lock joins 60 s (doubling to 30 min), 30 in its life close the room; a member silent 120 s leaves; closed after 30 min in the background |
| Jobs (`schedule`, apiVersion 14) | 1..3 jobs; `id` `^[a-z0-9-]{1,24}$`; `label.es` 1..40; `everyOptions` 1..6 values of 15..1440 min; per run 20 s, 10 requests, 2 MB of bodies, 256 KB written to `kino.storage` (apiVersion 17 with `ai` approved: 60 s and 20 requests); 96 runs a day per plugin; 3 failures in a row pause the job (backoff 15 min doubling to 360); waits up to 30 s for your own screen or panel call; `perProfile` turns share a 9-minute window; each job starts off, Wi-Fi only by default |
| `kino.ai.ask` (apiVersion 14) | prompt 8,192 UTF-8 bytes, `system` 2,048; reply `maxChars` ≤ 4,096 (default 2,048); 30 asks in any 60 s, 500 a day, 2 at a time, 20 s each; for all plugins of the device 1500 a day and 3 at once; answered by whichever AI Kino has (its own, or an approved `aiProvider` plugin) |
| `aiAnswer` (apiVersion 44, Kino 1.2.0) | one call 45 s; one `request` 45 s (8 s when a plugin asks), at most 4 an ask; text ≤ 20,000 chars; first text 20 s in Kinobot, 45 s for Kino's other asks, 12 s for a plugin's; a failure rests the provider 5 min (at most 1 h with `retryAfterMs`; 10 min when all 4 requests of one ask answered 429) |
| `kino.shared` (apiVersion 14) | 4 keys per profile, key `^[A-Za-z0-9_.-]{1,40}$`, a value 64 KB and 16 levels of strict JSON, 128 KB in all; 30 writes a minute; a key travels at most once a minute, 4 keys a minute; 8 removals kept 30 days; secret-like keys refused |
| `kino.identity.telegram` (apiVersion 15) | 10 calls a minute; `challenge` 16..128 of `A-Za-z0-9_-`; only from `screen`, `screenEvent`, `panelAction`; the `token` only for the author keys in `kinoIdentity.tokenAuthors` (any other author gets `id` and the attestation from Kino 0.9.88, `permission_denied` before) |
| `kino.notifications` (apiVersion 15) | `id` `^[A-Za-z0-9._-]{1,64}$`; `title` 1..80, `text` ≤ 160; 20 posts an hour, 30 kept, 30 days; not synced |
| `kino.coins` (apiVersion 16) | 30 calls a minute (both functions); `give` `to` 1..128, `postId` 1..64 characters; `give` only from `screen`, `screenEvent`, `panelAction`; `balance` also from a timer tick and a job |
| Plugin store (`pluginStore`, apiVersion 15) | `storeSync` 60 s, 40 requests, 8 MB downloaded; ≤ 5,000 entries and 4 MB of JSON per answer; `state` 16 KB; live store 5 s a call, 20 calls a minute, 50 entries a page, cached 30 min; entry `name` 60, `description` 300, `longDescription` 4,000, 10 `tags` of 30, 8 `screenshots`, `version` 40, `author` 60; from Kino 1.3.0 `"pluginStore": { "github": true }` adds `reason: "github"` (`full: false`, `more: { done, total }`, at most 30 calls in a row, throw on failure) and any answer may carry `asOf` |
| `clockLive` (apiVersion 27, Kino 0.9.88) | `template` ≤ 2,048 with `{seg}`; `mediaCode` 1..128 of `A-Za-z0-9._~-`; `grid` 1..16 steps of 200..60,000 ms; `rate` 500..2,000 (1,000); `window.count` 2..20 (6), `window.behind` 0..20 (3); `reanchor.everySec` 60..21,600 (1,200), `reanchor.probeSpan` 0..12 (4); `segWidth` 0..12 |
| `resolveAhead` / `prepare` (Kino 0.9.88, any apiVersion) | after about 0.3 s on a title page; a resolved answer kept ≤ 20 minutes (or until 60 s before its `expiresInSeconds`); `prepare` 15 s, once per `ref` every 5 minutes; 6 calls ahead a minute per plugin |
| App themes (`appThemes`, apiVersion 18) | 1..8 themes; `id` `^[a-z0-9][a-z0-9-]{1,39}$`; `name` 40; 39 tokens (ranges in section 4); `adjustable` ≤ 40 tokens; gradient 2..8 colours; `price.kinos` 1..1000, `payTo` 64 lowercase hex; `logo` 1..8 paths of ≤ 2,000 characters on a canvas ≤ 1,000 × 1,000, ≤ 8 times wider than tall |

**Home categories** (the optional "Home por categorías"; the full vocabulary and aliases are at
<https://kinotvapp.github.io/kino-plugins/en/categories/>): preferably group the plugin's content in
Kino's categories. Put `genre` on each `home()` row (a type id sets the item's type; a genre id or a new category makes every item of the row belong to that genre row and each item's `kind` sets its type; the Home is one flat list of category rows, no tabs; types: `peliculas`, `series`, `anime`, `doramas`,
`infantil`, `documentales`, `clasicos`, `deportes`, `noticias`, `entretenimiento`, `otros`; audio: `radio`,
`podcasts`, `audiolibros`, `conciertos`, `musica`) and `genres` on each item (genre ids such as `accion`,
`comedia`, `drama`, `terror`, `suspenso`, `ciencia-ficcion`, `romance`; or the source's own names, which Kino
maps when they are known aliases). Invent a new category only when nothing fits: a Home
row's `genre` accepts any category, canonicalised (a known id or alias maps to the base id; anything else is a
slug, lowercase ASCII `[a-z0-9-]`, at most 40 characters, appended after the known ones merged with another plugin's row only when the spelling matches). Live categories and playlists keep the closed ten-id `genre`. Send `ids.tmdb` and `year` so one title
is one card across sources (identity: TMDB id, else normalised title + year, else title); genre rows mix every type; thematic types (`anime`, `doramas`, `infantil`, `documentales`, `clasicos`, `deportes`,
`noticias`) also have a full row of their own; `peliculas`, `series`, `entretenimiento` and `otros` get a row only for
titles with no genre (there is no "Más títulos" row); audio goes in its own square-cover rows at the end; the row order
is fixed (see the categories page).

**Data rules that silently drop things**: an item `id` outside `^[A-Za-z0-9._~-]{1,128}$` (derive a
slug); a repeated `id`; `adult: true` below apiVersion 6 (from 6 it is kept behind the person's 18+
code); a `series` without the `episodes` capability; a `live` item at apiVersion 1, or in a `home` row
below apiVersion 6; a `music` or `podcast` item below apiVersion 8; an episode `number` 0; images that are not `http`/`https` or point at a local
address; in `search`, a `live` item whose name shares too few words with the query (so never
answer a search with your whole channel list). `id` must be stable across calls (library
and progress hang off it); `ref` may change but must keep working later (put a stable id in it and
look fresh links up inside `resolve`). A `Stream` is all or nothing; `mime` must look like
`video/mp4` or be omitted.

**Audio items (apiVersion 8, Kino 0.9.54)**: `kind: "music"` is an album, a playlist or a single
track; `kind: "podcast"` a show, an audiobook or a radio program; optional `artist` (`music` and
`podcast` only, ≤ 200 characters) is the artist, or the host or author. They need no capability. With
`episodes` declared, `episodes(ref)` must answer for **every** `music` and `podcast` ref, even a lone
track (one entry); without it, the item's own `ref` goes to `resolve`. Full rules:
[Music and podcasts](https://kinotvapp.github.io/kino-plugins/en/contract/#music-podcasts).

**Playlists (apiVersion 10, Kino 0.9.65)**: a contract only -- no installed or announced plugin uses
it, and Kino itself doesn't call any of these six exports anywhere on screen yet; do not present it as
something already live in the app. The `playlists` capability lets a plugin expose the
person's own playlists on its own service -- not the pre-existing `KinoPlaylist` M3U/IPTV list the
person pastes under En vivo, and not `sign`'s `kind: "playlist"` (an HLS playlist request to sign);
all three are unrelated despite the name. Six exports, every one independently optional and needing
no approval prompt (unlike `channels`, which requires two and does need one): `playlists()`,
`playlistItems(arg)`, `playlistCreate(arg)`, `playlistAddItem(arg)`, `playlistRemoveItem(arg)`,
`playlistReorder(arg)`; declare the capability and export only the ones your service actually
supports. `playlistItems` answers the same `Page` shape as `browse`. Full rules:
[Playlists](https://kinotvapp.github.io/kino-plugins/en/contract/#playlists).

**Another app resolving what you found (`externalResolve`, apiVersion 11, Kino 0.9.66)**: for the one
case where a plugin can identify what it found but cannot produce a playable URL itself and a separate,
independently-installed resolver app can. Declare the declarative `externalResolve` capability (nothing to
export) and, to name the app, the manifest's `externalResolver` (`{ package, apk?: { url, sha256, label? }, fdroid?: true, downloader?: { code } }`,
the `apk` a GitHub release asset, `fdroid` meaning the same package is in F-Droid, `downloader.code` 3 to 10 digits for TV sideloading); then `resolve()` (or one entry of `alternatives`) answers
`{ external: { protocol, ref, resolver? } }` instead of `{ url }`. `protocol` is a string you choose (1 to 64 of
`a-z 0-9 . _ -`; Kino never interprets it), `ref` is opaque (1 to 2048 characters, no control characters), and
the plugin never learns which app handled it or how. Kino asks the person once per app, shows the app's live
progress, validates its answer like a plugin's own (DRM and a second `external` refused) and plays it. The
answer may carry an advisory `media` and a `portable` universal HLS copy for casting. Nothing guarantees an app is
installed: do not present it as always available, and give the title a fallback when you can. If you do not
need it, do not use it. Full rules, what the person sees and the cast caveats (Chromecast and DLNA each tried on one real receiver, with an HLS answer):
[External resolver apps](https://kinotvapp.github.io/kino-plugins/en/resolver/).

**Sync providers (`syncProvider`, apiVersion 12, Kino 0.9.74)**: only when the person wants their Kino
sync to travel through a service (a bot, a storage API, a server they run) instead of the local network.
Kino keeps all the logic (what syncs, merging, scheduling), compresses and encrypts the snapshot
(AES-256-GCM) and hands the plugin an opaque blob; the plugin moves bytes. Full rules:
[Sync providers](https://kinotvapp.github.io/kino-plugins/en/sync-providers/).

- **Exports**, each with ONE object argument: `syncPull({ maxBlobBytes })` → `{ blob, version }` or `null`
  when nothing is stored; `syncPush({ maxBlobBytes, blob, expectedVersion })` → `{ version }`; optional
  `syncStatus(null)` → `{ ready, message? }`. `blob` is standard base64 (RFC 4648, padded, no line breaks)
  both ways: store it and return it **byte for byte**, never decode or re-encode it. `version` is a
  non-blank string of yours; `expectedVersion` is the one Kino last pulled (`null` if none).
- **Conflict**: when the service can tell the remote changed since `expectedVersion`, throw
  `kino.error("conflict", "…")`; Kino pulls, merges and pushes again (it stops after a few retries). Without
  compare-and-set, ignore `expectedVersion` (last write wins). Throw `auth_required` when settings are
  missing or refused: the person reads "al proveedor le falta configuración, revísala en Configurar".
- **`syncStatus`**: one cheap request, never the blob. Kino asks it before every round: `ready: false`
  skips the round quietly (asked again a pull period later, or when settings are saved); its `message`
  (scrubbed) is the provider row's line. During a failed round the person reads Kino's own reason, not your
  error text, so put guidance in the `message`.
- **The manifest's `sync` block** (needs the capability): `mode` `"poll"` (default) or `"realtime"`;
  `pullEveryMs` (default 600000, floor 30 s); `pushDebounceMs` (default 300000, floor 5 s); `maxBlobBytes`
  (default and maximum 4194304 = 4 MiB, decoded); `keySecret` and `provision`, both **required** (a
  `syncProvider` without them is refused: `The "syncProvider" capability needs a "sync" field whose
  "keySecret" is the key of one of the plugin's own "password" settings`). Kino runs at most 60 rounds an
  hour, pushes after the last change of a burst, and the playback position only when playback stops.
- **`keySecret`** = the `key` of one of the plugin's own `password` settings, with no `default`, holding a
  **long random token** (bot token, API key, a token the server prints), never a password a person picks
  (offline guessing). Kino derives the key from it on each device (HKDF-SHA256), so a second device needs
  only the same settings and **the key never travels**; but the plugin and its service CAN then read the
  data, and the consent line says so in red ("Sincronizará tus datos a través de su servicio: el plugin y
  su servicio podrán leerlos"), the only consent line a provider has (on the install sheet and the switch-on
  confirmation, not on the provider's card). With `"generateKey": true` (apiVersion 13) Kino writes 32 random bytes
  as hex into the empty `keySecret` setting itself (when the provider is switched on and when "Enviar configuración"
  is pressed), for a service with no shared secret of its own; the key still comes from that setting.
  Changing the token changes the key ("El token no coincide o los datos guardados no son de Kino"): the
  person fixes the token or taps "Restablecer sincronización" (this device's copy replaces the stored one;
  other devices keep syncing if they use the same token, else they must receive the new one with "Enviar
  configuración" or have it typed).
- **`provision`** = at most 8 of the plugin's own valued settings that "Enviar configuración" ("Send settings";
  the other device shows "Recibir configuración") hands to a
  second device (QR or typed address and a 6-digit code, over the local network or a Cloudflare quick
  tunnel whose words are public, so the code, 5 attempts, single use, 3 minutes and the person's
  "Recibido para <plugin>: ¿aplicar?" are the gate); it must include `keySecret`. Fill what you
  find yourself (a chat id) with `setSettings` so the person types nothing.
- **Size**: inside `syncPull`/`syncPush` only, `kino.fetch` requests (JSON, base64 body included),
  response bodies and the call's answer may reach ceil(`maxBlobBytes` × 4/3) + 64 KB; every other call
  keeps 1 MB / 5 MB / 2,000,000. A 4 MiB blob needs 25-30 MB of the 64 MB engine memory: never make extra
  copies of it (build a multipart body around its base64, as Sync-Gram does). `syncPull`/`syncPush` 60 s,
  `syncStatus` 15 s.
- **`kino.sync.remoteChanged()`** (Kino 0.9.74, only with `mode: "realtime"`, else `not_allowed`): tell Kino
  the remote moved so it pulls now; at most one signal per 30 s, dropped during a pull; call it from
  `syncStatus`, never from `syncPull`. Feature-detect `typeof kino.sync === "object"`.
- **Hosts and secrets**: declare the service's hosts. A server the person runs at an unknown address needs a
  `url` setting or `"fetchHosts": "any"` (public https only, never the home network: a server at home needs
  a public tunnel). Never put the token in an error, a status line or a log; scrub the service's own error
  texts. Kino logs only the host of each plugin request.
- **Testing**: `node sdk/validate.mjs .` checks the `sync` block and prints the consent line; `run.mjs` has no
  sync command: write `node --test` tests like the examples (`loadPlugin` from `sdk/sandbox.mjs`,
  `createKino` from `sdk/kino-shim.mjs`, `checkSyncAnswer` from `sdk/contract.mjs`) against a local imitation
  of the service, with a 4 MiB blob both ways and a conflict.

<a id="api14"></a>
**apiVersion 14 (Kino 0.9.74; every older Kino refuses it, so offer these through `enhancements`
when the plugin must keep installing there)**. Each has its own page, read it whole before using it:

- `screen` → exports `screen(ctx)` (answers a tree of nodes) and `screenEvent(ev)` (answers `{ state, toast, go, ui,
  config, ... }` or `null`), and the manifest's `screen` block (`label` 1..20, `icon`/`iconFile`, `menuOpens`,
  `opensFrom`, `settingsIn`...). May be the plugin's only capability; no consent line. Kino keeps the state (your runtime
  closes when idle): never keep it in a variable. Limits: depth 10, 600 nodes, 500 items per list, state 64 KB, a text
  2,000 characters, 20 s per call. <https://kinotvapp.github.io/kino-plugins/en/screens/>
- `playerPanelTab` → `"panel": { "contributes": true }` and the `panel` export: a tab in the player panel of any
  plugin's title (`"kinds": ["live"]` for live channels), red consent line. <https://kinotvapp.github.io/kino-plugins/en/player-panel/#contributed-tab>
- `library`, `playerControl`, `room` → read what the person watched and saved, pause/seek the video from a panel,
  rooms over the Internet hosted on the person's device; each a red consent line the person can switch off; `room` and
  `playerControl` never stand alone. Room messages are untrusted and low-sensitivity only. <https://kinotvapp.github.io/kino-plugins/en/rooms/>
- `homeSections` (apiVersion 44, Kino 1.2.0; phone only; may be the only capability; needs the manifest's
  `homeSections` list of 1..8 `{ id, title, tabs, kind?, icon?, header?, theme? }`) → `homeSection({ id, tab, state, lang, light,
  size, device })` answers `{ root, ttlMinutes }` or `null`; optional `homeSectionEvent`. Screen nodes, 150 of them, 8 levels,
  8 s; no `video`, `settings`, text fields, declared pop-ups, `Scaffold`, FAB or own font; side margins are yours
  (`padding: { x: 16 }`); prefer a `go` for a tap; nothing about the person arrives. No consent line. Try
  `node sdk/run.mjs . homeSection <id> --tab movies`. https://kinotvapp.github.io/kino-plugins/en/home-sections/
- `meta` may also export `metaMany({ titles, lang })` (Kino 1.2.0): 1..25 titles, one `meta` answer or `null` each, 10 s; write
  `{width}` in a `poster`/`backdrop` URL to let Kino pick 160..1920. `trailer` may answer `from` (≤ 24 characters, Kino 1.2.0).
  https://kinotvapp.github.io/kino-plugins/en/contract/#meta-many
- `aiProvider` (apiVersion 44, Kino 1.2.0; may be the only capability) → `aiAnswer(req)`: the plugin is
  Kino's AI. Answer `{ request: { url, method?, headers?, body? }, format: "sse", pick, model? }` when you can (Kino runs it
  under your `hosts` and shows the text live), else `{ text, toolCalls? }`, `{ retryAfterMs }` or `null` (not something you
  do). Red consent line. https://kinotvapp.github.io/kino-plugins/en/jobs-and-shared/#ai-provider
- `schedule` (manifest `jobs`, export `job(ctx)`), `shared` (`kino.shared`), `ai` (`kino.ai.ask`) → background runs
  (20 s, 10 requests, 2 MB, 96 a day), up to 4 small JSON values synced between the person's devices (never a secret;
  what `get` answers is untrusted), and one short ask to Kino's text AI (never throws; the reply is untrusted: validate
  every field, never execute it). <https://kinotvapp.github.io/kino-plugins/en/jobs-and-shared/>
- `kino.fetch` `maxBytes` / `stopAt` read only the head of a page (`r.truncated`). A toggle's or select's
  `"unlockWith": "adultCode"` asks the 18+ code before moving it away from its default. <https://kinotvapp.github.io/kino-plugins/en/kino-api/#fetch>
- Test with the kit: `node sdk/run.mjs . screen`, `--device tv`, `--state '{...}' . screenEvent <name>`,
  `. panel <ref>`, `--foreign <id>:<Name> . panel <ref>`, `--device phone . job <id> manual`, `. shared`;
  `KINO_AI_REPLY` / `KINO_AI_ERROR` / `KINO_AI_REVOKED=1`. <https://kinotvapp.github.io/kino-plugins/en/test-locally/#api14>
- **Jobs in detail**: the manifest's `jobs` is 1..3 `{ id, label: { es, en? }, everyMin, everyOptions, runOn?, enabledBy?,
  perProfile? }`; `job(ctx)` gets `{ id, reason: "scheduled" | "manual", lastRunMs, attempt }` and its answer is ignored (write to
  `kino.storage` or `kino.shared`; the screen reads it when it opens). A job may use only `kino.fetch`, `storage`, `log`,
  `library`, `config`, `cookies`, `crypto`, `sleep`, `html`, `secret`, `error`, `rank`, `ai`, `shared`, `seed`, `notifications`,
  `coins` and (apiVersion 17) `tmdb`; everything else (`room`, `qr`, `browser`, `ws`, `meta`, `nuvio`, `catalog`, `sync`,
  `identity`, `jobOn`) answers `not_allowed`, and no UI can come out of it. `runOn: "preferPhone"` runs it on ONE linked device,
  a phone first. `enabledBy: "<toggle setting key>"` lets one of your toggles switch it. Kino draws the job's rows in your
  Ajustes tab (switch, frequency, «Solo con Wi-Fi», last run, «Ejecutar ahora»); you draw nothing.
- **Other `kino` members a screen plugin meets**: `kino.screen.names` / `.widgets` / `.version` (what this Kino draws:
  feature-detect a newer widget with `kino.screen.names.includes("DataTable")`), `kino.screen.httpImages` (Kino 0.9.88: `true`
  when screens draw http pictures), `kino.pluginApiVersion` (Kino 0.9.88: your feature apiVersion), `kino.apiVersion`, `kino.appVersion`,
  `kino.lang`, `kino.device`, `kino.cookies`, and `kino.rank.shortQuery` / `sortBySimilarity` / `filterRelevant` (title
  matching helpers for a search backend).

<a id="screen-ui"></a>
**The screen UI in one place (apiVersion 14 to 18).** The rich UI is the tree `screen()` returns, not the old settings form
or the legacy panel. Everything below is checked by Kino and by `node sdk/run.mjs . screen`; what fails is dropped and
logged, never drawn wrong. Full catalogue: [layout, content and actions](https://kinotvapp.github.io/kino-plugins/en/screen-components/),
[forms, overlays and navigation](https://kinotvapp.github.io/kino-plugins/en/screen-forms/),
[state, style and recipes](https://kinotvapp.github.io/kino-plugins/en/screen-reference/).

- **The exports.** `screen({ state, route, device, size, lang, activeTheme, installed })` is a pure view: no network, return
  what `state` holds (a `Skeleton` while it loads). `screenEvent({ name, arg, value, state, route, device, lang, activeTheme,
  installed })` reacts; the first call is the reserved event `open` (load data there and answer a `state` patch; no node may
  use the name `open`). `device` is `"phone"`, `"tv"` or `"desktop"`; `size` `{ widthClass, heightClass, orientation }`
  (`compact` < 600 dp, `medium` 600..839, `expanded` ≥ 840; a TV is `expanded`); `lang` `"es"` or `"en"`; `activeTheme`
  (apiVersion 18) the id of your active app theme or `null`; `installed` (Kino 0.9.81, any apiVersion) `{ "<owner/name>":
  true | false }`, one key per entry of your manifest's `recommends`, written as you wrote it (`{}` without `recommends`):
  whether a plugin from that repository is installed now; a change calls `screen` again. A plugin protocol consumer's
  install gate reads it. `route` is `{ name, params, args? }` (`"main"` at the root).
- **One compact bar on every screen** (additive: a Kino that does not know the booleans draws two bars at the normal height).
  The `AppBar` of every screen's root `Scaffold` sets `"mergeWithKinoBar": true` (apiVersion 19; only the boolean `true`, only
  the root's bar, needs a `leading` `IconButton`, else it is ignored and both bars show) and `"dense": true`. Phone: one bar
  (your `leading` where Close was, your title, your actions, then Kino's own buttons) with 4 dp above and below the row (56 dp
  in all). TV: the same one bar, `leading` first in D-pad order; `dense` ignored. Player panel: both ignored. The `leading`
  is the person's way out besides the system Back, so it is a real exit: `{ close: true }` on the front page, a back to the
  previous view elsewhere. Back that must undo something first (a search) is `Scaffold` `onBack`, declared only while there is
  something to undo (never a `go`; a failed call closes the screen).
- **Routes and Home.** `route.name` is `"main"` when the screen opened without a route (from Kino's Home, a card, the menu): that
  is the front page. A `home()` row item that opens a screen carries `open: { screen: { args: { ... } } }` with `args` and no
  route; load the detail in `screenEvent` and answer `route: { push: "detail", params }` so the front page stays below and Back
  returns to it. Check `route.args` yourself; give a catalogue-only plugin's items `kind: "movie"`.
- **Readers, loading, filters.** Pages: `Image` `fit: "width"` (the `aspect` only holds the place), the strip a
  `SingleChildScrollView` with `zoom: true` and `onScroll` (the settled position 0..1, 0.3 s after stopping; save it in
  `kino.storage`), the paged mode `pages` with `reverse` (manga), `progress: "bar"` and up to 250 pages, each page a zoomable
  scroll. A carousel is `PageView` with `viewportFraction` < 1 (6 to 8 pages: a page of ~9 nodes costs 9 of the 600). Searching
  inside the field uses `trailingIcon`/`onTrailingTap` and a hidden `Skeleton` grid shown at once with a local `ui` op and hidden
  in the answer; prefer skeletons to a spinner. Many options (genres) go in a `BottomSheet` with a search field, not in a row
  of chips (chips for 3 to 5 short options). Recipes: <https://kinotvapp.github.io/kino-plugins/en/screen-reference/#recipes>.
  To remember the page across restarts and devices use `kino.progress` (apiVersion 22, see "apiVersion 22: progress" below),
  not `kino.storage`.
- **Pictures that need a Referer** (`Image` `headers`; additive, no new apiVersion, Kino 0.9.83; an older Kino asks
  without them). For a site (a manga reader) that answers 403 to a picture not asked from its own page:
  `{ type: "Image", url, headers: { Referer: "https://site.example/", "User-Agent": "Mozilla/5.0 ..." } }`. Only `Referer` (an
  https address) and `User-Agent`, each 1 to 512 characters, no control character; anything else is dropped and logged. They
  are sent **only when the picture's host is in the manifest's `hosts`** (a `*.` pattern counts), and the `Referer` only when
  its own host is declared too (otherwise the `Referer` alone is left out): so declare the site's picture hosts. An https `url`
  only (a `data:` or an http picture takes none); not per size; without a `User-Agent` Kino sends `Kino/<version>`. Kino still
  downloads the picture itself (cached, four at a time), not your code. `titleCard`, `titleRail`, `titleGrid` and `heroCard`
  take the same `headers` for every https picture of the node
  (<https://kinotvapp.github.io/kino-plugins/en/screen-components/#image-headers>).
- **http pictures** (Kino 0.9.88, additive, no new apiVersion): every picture of a screen (an `Image`'s `url`, a `heroCard`'s
  `image` and `logo`, a `CircleAvatar`'s `image`, the `poster`/`backdrop` of `titleCard`/`titleRail`/`titleGrid` items) may be
  http on a public host, by a Home poster's rule (never the home network, a private IP, `localhost`, a local name or, over http,
  a name without a dot), so IPTV channel logos show. `headers` still go only with https and `go.url` stays https-only. Kino
  0.9.87 and older drop an http picture (the fallback, the initials or the placeholder draws), so check first:
  `const logo = c.logo.startsWith("https://") || kino.screen.httpImages === true ? c.logo : undefined;`
  (<https://kinotvapp.github.io/kino-plugins/en/screen-components/#http-pictures>).
- **A search box** in three lines: `{ type: "TextField", key: "q", kind: "search", labelText: "Buscar", labelTextEn: "Search",
  onSubmitted: "search" }`; `screenEvent({ name: "search", value })` gets the typed text in `value`; in the kit
  `node sdk/run.mjs . screenEvent search "" '"tomate"' --trigger submit` (the value is JSON).
- **Swipe** (Kino 0.9.82, no new apiVersion; an older Kino ignores it): any node takes `onSwipeLeft` (the next page) and
  `onSwipeRight` (the previous one), one action each, like `onTap`; at least 64 dp of drag. On a TV they answer Right and Left only
  once focus has nowhere further to go that way, so keep buttons for the same step (<https://kinotvapp.github.io/kino-plugins/en/screen-components/#swipe-actions>).
- **State lives in Kino**, not in your variables (the runtime closes when idle): an answer's `state` patch merges key by key
  (`null` removes), then `screen()` runs again. `state.inputs.<key>` holds every input's value; answer
  `{ state: { inputs: { key: value } } }` to set a field (no event fires). 64 KB, this opening only: keep what must survive in
  `kino.storage`.
- **Widgets** (Flutter-style names are the documented spelling; the older lowercase names in brackets are still accepted):
  layout `Column` (col), `Row` (row; `wrap: true` makes a 12-column row with `span`/`offset`), `Stack` (box; children may be
  `positioned`), `Card`, `Spacer`/`SizedBox`, `Divider`, `SingleChildScrollView` (scroll; `zoom: true` and `onScroll` for a reader), `GridView` (grid, ≤ 8 `columns`),
  `ListView` (list), `TabBar` (tabs; `divider: false` drops the line under them), `ExpansionTile` (accordion), `steps` (≤ 12 steps), `Scaffold` (`appBar`, `body`,
  `floatingActionButton`, `bottomNavigationBar`, `onBack` (apiVersion 19: Back is sent to you instead of leaving); ≤ 4 app-bar
  actions, 2..5 nav items), `AppBar` (`mergeWithKinoBar: true` + `dense: true` on every screen, see the next bullet; `divider: false` drops the hairline at its lower edge), `NavigationBar` (each destination keeps its scroll, Kino 0.9.88), `PageView`
  (pageView, ≤ 24 pages, a carousel with dots, `autoPlayMs` 3,000..60,000), `pages` (apiVersion 17: 2..8 full-screen pages under
  Kino's progress bar, `key` required, the index in `state.inputs.<key>`; `reverse: true` for right to left, `progress`
  `segments`/`bar`/`none`, up to 250 pages with `bar` or `none`), `ListTile` (listTile); content `Text` (styles
  `hero` (apiVersion 17, 72 sp), `h1`..`h5`, `p`, `caption`, `label`; `time` + `timeFormat` `relative`/`clock`/`countdown`),
  `Image` (`aspect` `16:9`/`2:3`/`1:1`/`banner` or any `w:h`; `fit` `cover`/`contain`/`width`; `focus` `top`/`center`/`bottom`; the `url` is https on a public host, http there too where `kino.screen.httpImages` (Kino 0.9.88), or `data:image/png|jpeg|webp|gif;base64,…` of ≤ 200,000 characters, never svg, an older Kino draws the `fallback`; `headers` `{ Referer?, User-Agent? }` for a site that needs its own Referer, sent only to declared hosts), `Icon` (50 names: `info`, `tune`, `settings`, `star`, `play`, `search`, `share`...), `Badge`, `CircleAvatar` (avatar,
  radius 12..64), `MaterialBanner` (banner), `LinearProgressIndicator` (progress), `CircularProgressIndicator` (loading),
  `Skeleton` (`line`, `block`, `circle`, `card`; ≤ 6 lines), `QrImage` (qr, ≤ 1,000 characters), `DataTable` (table, `TableRow`
  /`TableCell`: ≤ 20 columns, 200 rows, `colSpan` ≤ 8), `emptyState`, `errorState`; Kino's own title cards `titleCard`,
  `titleRail`, `titleGrid`, `heroCard` (≤ 2 buttons; `logo` a picture drawn where the title is, https or, where `kino.screen.httpImages`, http; `h` its height); actions `ElevatedButton`/`TextButton`/`IconButton`/`Button`,
  `FloatingActionButton` (fab, 1 per screen), `Chips`; forms `Form`, `TextField` (textInput; `multiline`/`maxLines` > 1 makes a
  textArea; `obscureText` for a secret; `kind` `text`/`number`/`email`/`url`/`search`), `DropdownButton`, `RadioGroup`,
  `Checkbox`, `Switch`, `Slider`, `NumberStepper` (≤ 6 decimals), and the `settings` node (your manifest settings drawn and
  saved by Kino, `bind`/`config`, `onSaved`); overlays `AlertDialog`/`BottomSheet`/`PopupMenuButton` (popup `kind` `dialog`,
  `sheet`, `menu`; declared in the tree and opened with `ui`, or sent in an answer). An unknown type is dropped, logged. Not
  available: date pickers, rich text, charts, pull-to-refresh, segmented buttons, autocomplete, file inputs.
- **Style comes from scales** (an off-scale value is dropped; the exception is the apiVersion 44, Kino 1.2.0 or later, drawing properties below): spacing `padding`/`margin`/`gap` 0, 4, 8, 12,
  16, 24, 32, 48 (or per side); sizes `width`/`height`/`minHeight`/`minWidth`/`maxWidth`/`maxHeight` 16, 24, 32, 40, 48, 64, 80,
  96, 120, 160, 200, 240, 320, 400, 480, 560, 640; `borderRadius` `none`/`small`/`medium`/`large`/`full` (or per corner);
  colour roles `primary`, `secondary`, `surface`, `muted`, `warning`, `error`, `onPrimary`, `primaryContainer`,
  `surfaceVariant` (for `color`, `background`, `border.color`); `flex` 1..12; `crossAxisAlignment`/`alignSelf` `start`,
  `center`, `end`, `stretch`; `mainAxisAlignment` adds `spaceBetween`, `spaceAround`; `textAlign`; `maxWidthFraction` 0.25..1
  by 0.05; `border` width 0..8; `elevation` 0..24 (a `Card` or `Stack`); `opacity` 0..1 (below 0.38 it takes no press);
  `animate { duration 100..600 ms, curve standard|ease|decelerate }` (≤ 24 animating nodes); banner and toast `role` `info`,
  `warning`, `error`, `success`. Your screen is painted in the active app theme's colours.
- **Drawing and fonts (apiVersion 44, needs Kino 1.2.0 or later).** Colours, italic and a shipped font are the author's;
  readability, focus and the person's font scale are Kino's. Check `caps.includes("drawing")` / `"fonts"` and keep a look
  made of roles. Properties (per size; a bad value drops only that property): hex `#RRGGBB`/`#RRGGBBAA` on a box's
  `background` and `border.color` and on `Text`/`Icon` `color`; `background: { type: "gradient", colors (2..8 hex), angle?
  (default 180), stops? (rising, 0..1), center?, radius? (0..2, round) }`; `polygon` (3..16 `[x,y]` of 0..1, box or `Image`;
  clips the drawing and the focus ring, a press on a cut corner still counts); `rotate` (-180..180, any node, reserves no
  room); `italic` on `Text`. Not possible: outlined text, letter spacing, textures, rounded polygon corners, elliptical
  glow. Own font: manifest `screen.fonts: [{ id, path, sha256, bytes }]` (≤ 2 `.ttf`/`.otf`, ≤ 300,000 bytes each; `id`
  2..40 of a-z 0-9 -; not covered by the signature), then `font` and `size` (10..96, only with `font`) on a `Text`; missing
  file = Kino's letter at `style`'s size. Trim with `pyftsubset`; ship only fonts whose licence allows redistribution.
  Player panels draw neither; on the web client a border does not follow a polygon.
  With `maxLines: 1` a text that only the font scale widens shrinks (never below its size at scale 1); with `size` a line is
  1.15 times it. On a box you painted, what Kino writes (labels, tabs, states) is black or white; give text on a see-through
  fill its own colour. From apiVersion 44, Kino 1.2.0 or later, `size` also has `width`/`height` in dp (`size.width ?? 360`). Use these instead of small pictures of
  signs, labels, bars and gradients. Kit example `screen-drawing`.
  https://kinotvapp.github.io/kino-plugins/en/screen-reference/#drawing
- **Per-size values**: any style or layout property may be `{ compact?, medium?, expanded? }` (a missing class takes the next
  smaller one); an invalid value in any class drops the whole node. `devices: ["tv"]` and `sizes: ["expanded"]` draw a node only
  there.
- **Common properties**: `key` (unique; required on inputs, pop-ups, `ExpansionTile`, a dismissible banner, `pages`), `onTap`
  (`onPressed` on a button), `onLongPress`, `arg` (≤ 4,096), `enabled`, `hidden`, `visible`, `autofocus`, `selected`, `badge`
  (`"dot"` or `{ text ≤ 12, color }`), `tooltip` (≤ 80), `enabledAt` (epoch ms), `loading`, `testKey` (≤ 64),
  `canRequestFocus` (a TV read stop). Texts take an English twin: `text`/`textEn`, `labelText`/`labelTextEn`,
  `hintText`/`hintTextEn`. An action is an event name, or `{ event, arg, ui, go, timeoutMs }` (`timeoutMs` 1,000..30,000 ms, on a
  press only: that call's own budget instead of 20 s; past 400 ms Kino draws the pressed node busy by itself).
- **Answers** (`screenEvent`, a timer, a pop-up's `onClose`, a panel's `panelAction`) may carry `state`, `dialog` (≤ 3
  buttons), `sheet`, `menu` (1..8 items), `toast` (a string or `{ text, textEn, role, action, ms }`), `toastEn`, `go`, `route`
  (`{ push, params }` or `{ pop: true }`), `close`, `focus` (a key), `config` (≤ 32 of your settings), `ui` (≤ 8 local
  operations: `show`, `hide`, `toggle`, `enable`, `disable`, `focus`, `set`, `clear`, `open`, `close`, and `fullscreen`, Kino
  0.9.84: `{ fullscreen: true }` hides Kino's bar and the phone's bars, `false` brings them back; draw your own way out, the
  phone's Back still closes the screen), `share` (apiVersion 17:
  `{ key }` draws that node as a 1080×1350 PNG and opens the system share sheet; phone only, never 18+ titles) and `enableJob`
  (apiVersion 17: a job id; turns on Kino's own row of that job). A timer's answer keeps only `state`, `toast`, `close`,
  `config`; an `onClose` answer drops pop-ups, `go`, `route`, `share`, `enableJob`; `open`'s answer drops `go` except
  `go.screen`. `share`, `enableJob` and the person-only `go` shapes need the answer to come within 5 s of the person's tap.
- **`go`: seventeen shapes, always into your own content or one of Kino's pages** (nothing else: no intent, no app):

  | `go` | Opens | From |
  | --- | --- | --- |
  | `title`, `play` | your title page / plays your title (`ref`, `kind` of `movie`, `series`, `episode`, `live`, `music`, `podcast`; `id`, `title`, `adult` for one not on the canvas) | a tap or an event's answer |
  | `search` | Kino's search with `q` (≤ 200), only your plugin as the source (needs `search`); `"scope": "all"` (apiVersion 17) every source, needs nothing | a tap or an event's answer (`scope: "all"` only a tap) |
  | `browse`, `section`, `categories`, `close` | your «Ver más» list, your section, Kino's Categorías with your group first, closes the screen | a tap or an event's answer |
  | `screen` | your own screen at `route` (≤ 64) with `args` (≤ 4 KB) | a tap or any answer, `open`'s included |
  | `titleByIds` | Kino's own title page for `tmdb`/`imdb` ids, every source the person has | the person's press or submit only |
  | `url` | an https link, after Kino's own sheet (a QR on a TV) | the person's press or submit only |
  | `copy` | copies `text` (≤ 500, 6 lines), Kino's «Copiado» toast; not on a TV | the person's press or submit only |
  | `liveChannel` | tunes to an En vivo provider's channel (a tab with `"kinds": ["live"]` only) | the person's press or submit only |
  | `syncProvider` | Kino's sync-provider settings (only with `syncProvider`) | the person's press or submit only |
  | `useTheme` | `{ theme }`: turns on one of your `appThemes` (or `null`: back to Kino's) | the person's press or submit on your screen, apiVersion 18, never a panel |
  | `setExperience` | `"light"` or `"full"`: asks for that whole-app experience; Kino asks first | the person's press or submit on your screen, apiVersion 18, never a panel |
  | `installPlugin` | `{ repo: "<owner/name>" }`: Kino's normal install sheet for that plugin (already installed: from Kino 1.2.0 it checks for its update; before, only a toast) | the person's press or submit on your screen, apiVersion 19, one repository per button |
  | `updateResolver` | `true` (Kino 1.2.0, `caps` `"updateResolver"`): Kino's verified install sheet for the app your manifest's `externalResolver` declares | the person's press or submit on your screen |
  | `plugin` | `{ repo, route?, args?, query? }` (Kino 0.9.84): **another** plugin's screen at a `route` it lists in its `openFrom.routes`, with `args`; else its search for `query`, else its section; offers to install it first (see "Sharing" below) | the person's press or submit on your screen, apiVersion 20 |

  The 18+ gate holds everywhere; one page-opening `go` per 500 ms; Back returns to your screen with its state.
- **Timers**: the root's (or the manifest's `screen.every`) `{ ms, event }` (1 s..24 h, ≤ 3) fires only while the screen is open
  and in front; a tick is nobody's press.
- **Events**: one at a time per screen, 100 ms apart, ≤ 8 waiting; a timeout or three failures show Kino's error state with
  «Reintentar»; a screen never makes the plugin "No responde".
- **TV**: Kino draws its focus ring only on nodes that can be pressed; a node the remote must stop on to read gets
  `canRequestFocus: true`; use `autofocus` for the one way forward; test with `--device tv`. **Button size**: a plugin's button
  on the TV is 40 dp tall with 14 dp on each side (Kino 0.9.88; 52 dp and 22 dp before), on the phone Material's own size; the
  button's own `padding` replaces that room and `height`/`minHeight` set its height, so ask for a bigger button with those
  (Kino adds none). The TV `TabBar` keeps its own `padding`.
- **Scroll memory** (phone and TV, nothing to declare): a `Scroll`, a `ListView` or a title grid or rail with a `key` of yours
  under the screen's first `TabBar` keeps its place per tab; from Kino 0.9.88 the same per destination of a `Scaffold`'s
  `NavigationBar` (in its `body`, or stacked in a `Column` of it) for the screen's session. A key you change on purpose opens at
  the top.
- **The manifest's `screen` block**: `label` 1..20 (`labelEn`), `icon` (one of the 50 names) or `iconFile` (96×96 PNG ≤ 24 KB),
  `menuOpens` `section`/`screen`/`both`, `opensFrom` `["menu"]` (default) and/or `"settings"` (a button on your settings page,
  named by `settingsButton.label` 1..40), `settingsIn` `settings`/`screen`/`both`, `replaces: ["categories"]` (needs `browse`
  and `categories`), `every`, `adult`. Kino keeps a remote switch (`screensEnabled`) that hides every plugin screen and stops
  rooms and jobs.

<a id="api13"></a>
**apiVersion 13 (Kino 0.9.74; every older Kino refuses it)**: use these only when the
person needs them. Each has its own page, read it whole
before using it:

- `socket` → `kino.ws.open("wss://host/path")` to a host in `hosts` (port 443, never an IP or the LAN), at most 4 sockets.
  Ask for frames as strings, `recv(ms, { encoding: "hex" })` / `send(hexOrB64, { encoding })`: a JavaScript loop over
  1 MiB of bytes costs about a second on a phone. Close what you open. Keep sessions in sealed secrets or `kino.storage`.
  <https://kinotvapp.github.io/kino-plugins/en/bytes/>
- `byteSource` → `resolve()` answers `{ source: "plugin", handle, size, mime }` (no `url`); export
  `read({ handle, offset, length })` answering `{ bytes: <base64> }` of exactly that range (fewer only at the end), in
  under 20 s. Build the base64 with `kino.crypto.convert(hex, "hex", "base64")` or a `kino.crypto` step's
  `outputEncoding: "base64"`, never in a JavaScript loop. With `download` declared a video one can be saved (Kino 1.2.0 or later; encrypted, played only in Kino on that device). It may carry `alternatives` (other byte copies, URLs or lazy `{ ref, label }`) and `reading: { chunkBytes, ahead, keep }` (Kino 1.2.0 or later). Check it with
  `node sdk/run.mjs . resolve <ref>` (it accepts the byte-stream shape with the app's rules) and
  `node sdk/run.mjs --size <total bytes> . read <handle> <offset> <length>`, and write a Node test with `askRead` or a
  fake `globalThis.WebSocket`, as the page's example does. `node sdk/init.mjs … --with byteSource,images,catalog,socket`
  scaffolds an apiVersion 13 plugin with an example of each.
- `catalog` → `kino.catalog.upsert/search/get/remove/clear/count` for thousands of records: index from `home()` a few
  pages per call, answer `search()` from the catalog only, keep `data` small, rebuild when `count()` is 0 (it is never
  synced or backed up). <https://kinotvapp.github.io/kino-plugins/en/catalog/>
- `storageLarge` → `kino.storage` at 16 MB but **device-only and out of backups, and it moves the existing keys there**:
  credentials go in sealed secrets or settings.
- `"sync": false` on a `password` setting → its value stays on the device where it was typed (a two-step
  verification password sent once and then cleared with `clearSettings`); `sync.provision` may name it as a one-shot
  secret (sent once, only while it holds a value), never as `keySecret`. On a `text` (a phone number shown as typed)
  too, but never in `sync.provision`; on no other type; only a boolean.
  <https://kinotvapp.github.io/kino-plugins/en/settings-form/#sync-false>
- `settingsStatus` may answer `hide: [setting keys]` (≤ 32, the plugin's own) → the form does not draw them while that
  answer is current (values kept, rules unchanged); a `qr` with no text draws nothing.
  <https://kinotvapp.github.io/kino-plugins/en/settings-form/#status-hide>
- `qrScan` → `kino.qr.scan({ title })` only from an `action` or `panelAction`; `unavailable` on a TV; handle `null`,
  `timeout`, `permission_denied`, `busy`. A `qr` setting (no capability) shows a code from `settingsStatus()`, refreshed
  every `refreshMs`. <https://kinotvapp.github.io/kino-plugins/en/qr/>
- `imageSource` → `poster`/`backdrop`/`still`/hero `image` may be `{ source: "plugin", handle }` only when no public URL
  exists; export `image({ handle })` answering `{ bytes: <base64>, mime }` (JPEG, PNG or WebP, ≤ 256 KB); try it with
  `node sdk/run.mjs --out poster.jpg . image <handle>`. Never put a secret in a handle: it is saved and synced like a
  poster URL. <https://kinotvapp.github.io/kino-plugins/en/images/>

**Configuration aids and action answers (Kino 0.9.74)**: a `"type": "link"` setting (`label`, `url`
`https://` only, no user info, ≤ 2,048; a button that opens it through the system only on the person's tap;
on a TV, the address and a QR; Kino makes no request to it) and a `"type": "help"` setting (optional
`label`, `title` ≤ 60, `body` ≤ 2,000 plain text, `titleEn`/`bodyEn`; a modal titled with the plugin's
name), at most 4 of each, no value, apiVersion 12. Keep a help short: what the plugin needs and where to get
it; link to a full guide. An `action` may answer `setSettings: { key: "value" }` (≤ 8 of the plugin's own
`text`/`select` settings, and from apiVersion 13 a `password` (sealed, never logged, scrubbed from the answer), never
`url`, `toggle`, `list`; saved and synced like typed values,
without `validateSettings`; any bad entry refuses the whole field) and `link: { candidate, confirm }` (Kino
asks "¿Eres tú, <candidate>?" in its own words; `candidate` 1 to 64 plain characters; `confirm` is
**another** `action` key without its own `confirm` question; only "Sí, soy yo" runs it, once). Both are
ignored by older Kino: also say in `message` what to do. Mark that confirm action `"linkOnly": true`
(apiVersion 12) so it is never drawn and the person sees one button. Any settings item may carry
`"devices": ["phone"]` or `["tv"]` (apiVersion 12): it is drawn only there, but its value is still stored,
synced, provisioned and read through `kino.config`; a sync provider draws its setup on the phone only,
because the TV receives it with "Recibir configuración". Kino itself puts a "Sincronización ▸
Proveedor" button at the top of every provider's page and a per-device "Sincronizar cada" on its card
(`pullEveryMs` is only the default).
[The settings form](https://kinotvapp.github.io/kino-plugins/en/settings-form/#aids).

**Feature-detect what older Kino lacks**: `kino.meta` and `kino.tmdb` (Kino 0.9.53, no new apiVersion)
only behind `typeof kino.meta === "function"` / `typeof kino.tmdb === "function"`; the hidden
browser's `captureAll`, `alsoMatch`, `waitForCookie` and `returnCookiesOnTimeout` options (Kino 0.9.54) only when
`kino.browser.captureAll === true`. TMDB goes through `kino.tmdb`: never put a TMDB key in the code.

<a id="errors"></a>
**Errors**: `throw kino.error(code, detail)` with one of these codes; the person reads Kino's Spanish
sentence, your detail (cut at 200 characters) goes to the log.

| Code | The person sees |
| --- | --- |
| `auth_required` | "Configura {plugin} en Ajustes ▸ Plugins" (from Kino 0.9.50 "… Ajustes ▸ {plugin}" when it has settings: its own tab), with a button to Configurar |
| `not_found` | "No se encontró en {plugin}" |
| `geo_blocked` | "Este contenido no está disponible en tu región" |
| `rate_limited` | "{plugin} está limitando las peticiones; intenta en unos minutos" |
| `unavailable` | "{plugin} no está disponible ahora" |

**`userMessage` (apiVersion 6)**: `throw kino.error("not_found", "E100006", { userMessage: "Este capítulo
ya no está disponible." })` shows "Mensaje de <plugin name>: <sentence>" **instead of** Kino's line,
only for the five codes above and only if the sentence passes every safety rule; otherwise Kino's line
shows and the sentence is dropped silently. The rules, in short: 1 to 160 characters of Spanish/Latin-1
letters, digits and plain punctuation (no emoji, `@`, other scripts or invisible characters); at least
two words; no URL, domain, `www` or "punto com"; fewer than 6 digits in all, no digit glued to a
letter; never spells "Kino"; never asks for money, credentials, codes or contact (`pag…`, `recarg…`,
`transfer…`, `contraseñ…`, `clave…`, `token…`, `tarjeta`, `PIN`, Nequi, Daviplata, WhatsApp, Telegram,
SMS/verification codes); never contains a password the person typed or a sealed value. The plugin
name itself must be plain (no `:`, no digit glued to a letter). **A plugin that uses `userMessage` to
ask for money, credentials or contact outside Kino breaks the rules for plugins.** Each author is responsible
for their own plugin; Kino only lists community plugins (no recommendation or promotion), and removes one
that breaks the rules (asking for money, passwords or contact data, malware, rights claims) from the
community index through [`community-blocklist.json`](https://github.com/kinotvapp/kino-plugins/blob/main/community-blocklist.json); anyone can report it with the
["Reclamo / retiro de plugin"](https://github.com/kinotvapp/kino-plugins/issues/new?template=reclamo-retiro-plugin.yml) issue template. An installed copy stays installed, shows
"Retirado del índice de la comunidad." and gets no more updates; a fork needs its own report. Build it where you
throw, write it in Spanish, and never echo what the person typed. Full rules:
[Your own sentence](https://kinotvapp.github.io/kino-plugins/en/contract/#user-message).

`kino.fetch` does not throw on non-2xx (check `r.ok`); it throws with `e.code` one of
`host_not_allowed`, `timeout`, `network`, `too_large`, `invalid_request`. `kino.crypto` errors carry
`code: "crypto_error"`.

**The unhandled-rejection trap**: in Kino 0.9.49 and older a `throw` inside an `async` function
**before its first `await`** aborts the whole call even if the caller wraps it in `try`/`catch` (also
`return Promise.reject(e)` and a `new Promise` rejected at once). Kino 0.9.50 catches it like Node; only a
rejection nobody ever handles still fails the call. The Node kit does not show the old behaviour.
Since people update late, keep `await`ing first (a fetch, or `await null;`) and validate after.

**Language**: everything the person sees (the manifest's `name` and `description`, settings `label`
and `hint`, Home row titles, error details, badges) is **Spanish from Bogotá, with tuteo** ("Configura",
"Escribe tu usuario"), **never voseo** ("Configurá", "Escribí" are wrong). From Kino 0.9.54 the app may
speak English, and `kino.lang` is then `"en-US"` (before, always `"es-CO"`): texts your code builds
at run time (row titles, a `userMessage`) follow `kino.lang`'s language. Code, identifiers and
comments may be English.

**Secrets**: never hardcode a password, token, API key or cookie in `plugin.js` or the repository;
ask for it in a `settings` entry of type `password`, keep derived tokens in `kino.storage` keyed by
user and server, and never log a setting. A `url` setting cannot have a `default` (use `hint`).
A fixed key that belongs to the plugin's author (not the person) can be **sealed** instead:
`node sdk/seal.mjs --repo owner/repo --name apiKey` prints `kino-sealed:v1:…` for the manifest's
`"secrets"` (apiVersion 4); the code uses `kino.secret("apiKey")` (fine at module top level too),
a marker Kino swaps for the
value only inside `kino.fetch`, toward the manifest's `hosts` over https, and redacts from everything
the code reads back. It is obfuscation, not secrecy; seals only open when the plugin is installed
from its default branch (no `@ref`); the Node kit reads plain values from `.kino-secrets.json`
(never commit it). Full rules: [Sealed secrets](https://kinotvapp.github.io/kino-plugins/en/manifest/#secrets).

**Downloads are declarative.** `"download"` in `capabilities` (apiVersion 2) is a flag the app acts
on: export nothing extra, there is no separate "resolve for download" call (Kino calls your
`resolve(ref)` when the queued download actually runs). Progressive files and non-live HLS save;
DASH, live, SAMPLE-AES and DRM never do. Phones only.

**Signing (apiVersion 5, Kino 0.9.45+, optional).** The author signs `plugin.js` with their own
Ed25519 key; the manifest carries `"signature": { "authorKey": <64 hex>, "value": <128 hex> }`;
Kino checks it at install and at every update (never at runtime), pins the key at the first install
(trust on first use) and refuses an update signed with another key or no longer signed. People see
"Firmado por su autor" and a "Firmado" badge. It does not hide the code. Full page:
[Signed plugins](https://kinotvapp.github.io/kino-plugins/en/signed/). When the person wants it:

1. Explain it in plain Spanish first. Then `node sdk/seal.mjs --keygen` **once** (writes
   `kino-author-key.pem`; refuses to overwrite). Add `*.pem` to `.gitignore` **before any commit**
   (the scaffold's `.gitignore` does not have it). Tell them to back the key up and never share it:
   there is no recovery, and a new key makes every existing install refuse the update (they must
   uninstall and reinstall). **Never put the key in the repository, the chat or a log.**
2. Set `"apiVersion": 5`, then `node sdk/seal.mjs --sign --repo owner/repo[/folder]` **after the last
   change** to `plugin.js` or `version`, and **again after every later change** (the signature covers
   the exact entry file, repo, `id` and `version`).
3. `node sdk/validate.mjs . --repo owner/repo` verifies it and fails if a `.pem` is tracked.
4. If it says "La firma del autor no es válida…", the code, `id`, `version` or repo changed after
   signing: sign again. If a person reports "firmada con otra clave de autor", the key changed.

**apiVersion 6 (Kino 0.9.50+): every widening, when to use it, its limits.** Declare `"apiVersion": 6`
only when you use one of these.

- **Typed / larger sealed secrets.** Values up to 8,192 bytes; a key for `kino.crypto` can be sealed as
  `{ "seal": "kino-sealed:v1:…", "use": "cipher-key", "encoding": "hex"|"base64" }`
  (`seal.mjs --use cipher-key --encoding hex`), 16/24/32 bytes, usable as the whole key of any cipher
  (DES-EDE3 too) and **nothing else**: never HMAC/PBKDF2 input, never in `kino.fetch`. Use it when a
  site's own player ships a fixed cipher key.
- **`migrate`** (capability + export, needs approval): Kino asks it about saved library titles,
  chapters and live favorites it can no longer open; answer what `search()` would return today, or
  `null`. 10 s each; avoid fetching; never return a `plg1:` ref. Use it only when the plugin replaces
  an older source or changes its ref format.
- **Request-signed streams** (`signing: "request"` + export `sign`): only for an HLS origin that wants a
  fresh signature on every playlist/segment request. `sign()` runs in a separate **signing lane**: only
  `kino.crypto`, `kino.secret`, `kino.config`, `kino.html`, `kino.log`; no network, no storage, no
  cookies, no sleep, no memory shared with the main runtime; 1.5 s per call; three failures stop the
  video. Everything it needs travels in `signContext` (a string ≤ 4,096 chars, never a `kino.secret`
  marker: call `kino.secret()` inside `sign`). No `drm`, no `audioTracks`, not downloadable, not for an
  inline channel stream. `resolve(ref, { retry: { reason: "conflict"|"expired", attempt, status } })`
  is called again on 409 or repeated 401/403 (3 tries). `alternateHosts` (≤ 6, same host rules as `url`)
  are other hosts serving the same stream. Casting works through the phone, which must stay on the
  same Wi-Fi. [Signing every request](https://kinotvapp.github.io/kino-plugins/en/signed-streams/).
- **Settings form**: `section` (heading), `status` (needs export `settingsStatus()` → `{ key: text }`,
  10 s) and `action` (needs export `action(key)` → `{ message?, refresh?, clearSettings? }`, 30 s,
  optional `confirm`) hold no value; at most 16 on top of the 12 valued settings. `clearSettings`
  empties up to 12 of the plugin's own optional valued settings (never `required` ones); use it for
  "Cerrar sesión". Optional `validateSettings(values)` (20 s) returns `null` to accept, a text, or
  `{ key: "message" }` to refuse. Every plugin with settings gets its own Ajustes tab; settings sync
  between paired devices and arrive **without** `validateSettings`, so key any `kino.storage` session
  by account and never store a device identity in a setting. A `toggle` without `default` reads
  `false`, a `select` without one its first option, a `list` an array of `{ [field key]: string }`;
  `confirm` only on `action`, `fields`/`max` only on `list`, `options` only on `select`. There are no
  conditional fields: group with a `section` and check combinations in `validateSettings`. Every type
  and attribute: [The settings form](https://kinotvapp.github.io/kino-plugins/en/settings-form/#types).
- **`debug: true`**: on-screen error panels and a "Registro" page (last 200 events); logcat tag
  `KinoPlugin/<id>` (and `KinoPlay` for playback metrics). Development only: **remove before
  publishing** (`validate.mjs` warns).
- **`telemetry: true | "verbose"`**: asks the person (consent line, and an update that adds it waits
  for approval) to share the failed call's scrubbed `kino.log` lines with Kino's error tracker; only
  plugins that declare it ever send lines (recommended or not). From Kino 0.9.54 each such plugin's
  Ajustes tab has an "Enviar registros de errores y de reproducción" switch, on by default and synced
  across the person's devices; older Kino always sends. `"verbose"` adds playback metrics of a sample of good plays and
  edge cases (60 events per run). `kino.log.report("myplugin:area", "code", "count=2")` flags a
  degraded-but-working result (area: lowercase namespaced word with `_` or `:`, ≤ 24 chars; 1/hour per
  area, 3 per run). Log codes and counts, never values from a response, never what the person typed.
  [Logs and telemetry](https://kinotvapp.github.io/kino-plugins/en/diagnostics/).
- **`section`** (`"section": { "label": "…" }` ≤ 20 chars + export `section({ tab })` →
  `{ tabs?, tab, hero?, rows }`, 20 s): a section of its own (TV sidebar, max 3 plugins; phone chip strip,
  max 8). **`categories()`** (needs `browse`, 20 s): up to 24 tiles in Categorías, each opening
  `browse(ref, null)`. **`theme`**: up to five `#RRGGBB` colors (`accent`, `onAccent`, `background`,
  `surface`, `highlight`); dark backgrounds only, contrast 3:1 / 4.5:1, nothing close to Kino's red
  `#E50914`; a failing color falls back to Kino's (accent+onAccent as a pair); errors are always Kino's
  red. Preview with `node sdk/run.mjs . theme`.
- **`scopedSearch`** (capability, needs `search`): your `search` gets `query.within` (the browse `ref`
  of a "Ver más" page) and answers inside that category; `null` means "let Kino filter". Kino gives up
  on you after 6 s. Without it Kino filters the loaded titles itself.
- **`adult: true`** on items, Categorías tiles, live categories and channels: kept and shown only while
  the person's 18+ code is unlocked (Ajustes ▸ Adultos). Below apiVersion 6 they are dropped. With an
  18+ live category, mark **every** `liveSearch` hit with `adult` or its `categoryId` (unmarked hits
  count as 18+). Never try to detect or bypass the lock: always send the mark.
- **Live channels in Home rows**: `kind: "live"` items now stay in `home` rows (a country's channels,
  for example); below 6 they are dropped from Home.
- **`kino.crypto` key pairs**: `generateKeyPair` (`ec` P-256/P-384, `ed25519`, `x25519`), `sign`,
  `verify`, `importKey`, `deriveSharedSecret`; private keys are handles that live only in the sandbox
  that made them (not in `sign()`'s lane), at most 64. For a player that proves itself by signing a
  challenge. Map Node/WebCrypto calls with the table in
  [The kino API](https://kinotvapp.github.io/kino-plugins/en/kino-api/#key-pairs).
- **`Stream.label` and labelled lazy copies**: `label` (≤ 48 chars, e.g. `"Latino · Servidor 1"`) names
  a copy in the player's **Servidor** menu; an alternative may be `{ label, ref }` (ref ≤ 512 chars) that
  Kino passes to `resolve(ref)` only when needed: the person picks it (whole `resolve` limit; if it fails
  they keep watching the copy they had), the automatic fallback reaches it (≤ 20 s, then the next copy),
  or a download's copy choice probes it (inside its 30 s budget). From that answer only `url`,
  `headers`, `mime`, `subtitles`, `expiresInSeconds` and `skip` are used; its own `alternatives` are
  ignored. Use it for **every** source with several servers or languages: never resolve all of them up
  front. [Labelled and lazy copies](https://kinotvapp.github.io/kino-plugins/en/contract/#lazy-copies).
- **`"browser": true`** (`kino.browser.capture`) or **`"browser": "pages"`** (capture plus `kino.browser.page`): see "The hidden browser"
  below.
- **`meta`** (capability + export `meta(query)`, no consent line, 6 s): fill a title's info page when
  TMDB/AniList have nothing (e.g. `kitsu:` anime); return `null` for titles you do not know.
- **Kino 0.9.53, no new apiVersion, always behind `typeof kino.<name> === "function"`**: `kino.meta(query)` asks Kino
  what it knows about a title (its own TMDB lookup, AniList, the person's other `meta` plugins; 30/min; `null` when
  unknown). `kino.tmdb(path, params)` is read-only TMDB v3 with **no key in your code**: Kino's own key first (behind its
  cache and limits: 20/10 s per plugin, 60/10 s for all), the person's key (Ajustes, or a Stremio addon's key they agreed
  to share) only when Kino's fails: never put a TMDB key in the code, and for a TMDB-based catalog prefer it
  over a `tmdbKey` setting (keep the setting only as the fallback for older Kino). Catch `no_tmdb_key` where an empty
  answer is better than an error (Home rows); uncaught, the person reads Kino's own sentence telling them where to add
  the key. [The `kino` API](https://kinotvapp.github.io/kino-plugins/en/kino-api/#tmdb).
- **Kino 0.9.54, no new apiVersion**: `kino.browser.capture` takes `captureAll`, `alsoMatch`,
  `waitForCookie` and `returnCookiesOnTimeout`, only behind `if (kino.browser.captureAll)` (older Kino ignores them).
  `kino.lang` follows the app's language (`"es-CO"` or `"en-US"`; before 0.9.54 always `"es-CO"`): word your
  `userMessage` and send `Accept-Language` from it. Kino's own error messages become English and may change: match on
  `e.code`, never on the text. [What's new](https://kinotvapp.github.io/kino-plugins/en/changelog/#v0954).
- **Any apiVersion**: `Stream.alternatives` (≤ 8 `{ url, mime?, headers? }`, other copies of the same
  video **in the same language** (never a dub next to the original: offer another language as another stream), best
  first; name the resolution in a `label` ("720p", "4K") so Kino 0.9.54 can move to a lighter copy after stalls; Kino switches when one cannot decode or is gone; ignored with `drm`, `signing` and
  for live). `Stream.skip` (`{ openingStartMs?, openingEndMs?, endingStartMs? }` for this exact file:
  "Saltar intro"/"Saltar outro"; wins over AniSkip, a hand correction wins over it). The `subtitles`
  export (10 s, background): tracks for any title Kino knows by IMDb/TMDB id, alongside your videos or
  as a pure subtitle provider (`"capabilities": ["subtitles"]` alone). The manifest's `categories`
  field (`movies`, `series`, `anime`, `live`, `radio`, `subtitles`, `utilities`, `adult`) only tags the
  plugin in the marketplace; it is not the `categories()` export. `settingsStatus()` is asked again after
  every `action` (no need for `refresh: true`).

**The hidden browser (`"browser": true` or `"pages"`, apiVersion 6, Kino 0.9.50+).** Rules, in order:

1. **Prefer `kino.fetch`.** Use the browser only for a server whose embed builds the video address by
   running its own scripts, after you checked the HTML, JSON and scripts with `curl`. It costs the
   person a red consent line ("Puede abrir páginas web ocultas para encontrar el video"), 5-25 s per page,
   and it never runs in the Node kit (`browser_unavailable` there): keep a `kino.fetch` path wherever one
   exists.
2. **`kino.browser.capture(url, { timeoutMs, headers, match, autoplay })` only inside `resolve`**, and
   only a `resolve` the person started (play or a download); anywhere else `not_allowed`. The start
   `url` must be on your `hosts`, https, public. It returns `{ media: [{ url, mime?, headers }],
   subtitles, finalUrl }`: return `media[0].url` with **its `headers`** (Referer, User-Agent, cookies…)
   as the Stream's `headers`. Add `"streamHosts": "any"` because the video lives on hosts you cannot list.
   An approved plugin's `resolve` gets 75 s: plan for two or three servers, not all of them.
3. **`kino.browser.page(url, { waitFor, timeoutMs })`**, only with `"browser": "pages"` (its own red line,
   "Puede abrir páginas web ocultas para mostrar contenido y encontrar el video"; `true` is capture-only and
   gets `not_allowed`; an update from `true` to `"pages"` asks the person again), returns `{ html, finalUrl, status, truncated }` for
   a site whose plain fetch only gets its automatic check page ("Just a moment…"): only from `search`,
   `home`, `browse`, `episodes`, `section` or `resolve` while the person is using the app (never
   background calls; **never from `categories`**, which is always Kino's own call), 20 reads a minute,
   Kino never touches the page. The top document must stay on your hosts: every redirect or navigation
   hop is checked, and the first one off your hosts ends the read with `blocked` (no HTML). Kino cuts
   `timeoutMs` to the call's remaining time minus 1.5 s; still pass ~12000 in `search`. Try `kino.fetch`
   first and cache with `kino.storage`.
4. **Never try to defeat a captcha or bot protection.** Kino never solves, clicks or ticks a CAPTCHA,
   Turnstile, hCaptcha, reCAPTCHA or "verify you are human": the call ends with `blocked`. Do not add
   solver services, fingerprint spoofing, stealth tricks, or retry loops; on `blocked`, `timeout` or
   `busy` move to the next server or return nothing. The author is responsible for their own plugin;
   Kino only lists community plugins (community search), it does not recommend or promote them (see
   "Community takedowns" for what happens to a plugin that breaks the rules).
5. **One page at a time in the whole app** (`busy`); a device without WebView gets
   `browser_unavailable`. Each page starts with no cookies and is wiped after; it never reaches the
   home network.
6. **Combine it with labelled lazy copies**: capture the first server in `resolve`, list the other
   servers/languages as `{ label, ref }`, and capture each only when its `ref` comes back. (Maratón,
   a signed community plugin, works this way; "Tu servidor" stays the complete
   reference for everything else.) Full page:
   [Hidden browser](https://kinotvapp.github.io/kino-plugins/en/browser/).

<a id="api15"></a>
**apiVersion 15 (Kino 0.9.77; every older Kino refuses it and none of these is offered
through `enhancements`)**. Each has its own page, read it whole before using it:

- `pluginStore` → a **store**: the plugin is a source of plugins for Kino's store. Kino keeps one local index of every
  store's entries, paints the store from it (cards, search, categories, sort, pagination, a "de <store>" badge and a store
  filter), applies its own blocklist and the 18+ code, and installs through its own consent sheet: **a store only hands over
  addresses and never installs anything**. Authors answer for the plugins they list; Kino only lists them. The store view
  has three tabs: "De Kino" (EN "From Kino"), Kino Plugins' default list; "De la comunidad" (EN "Community"), everything
  else from every store **without Kino's list**, with the "Populares"/"Recientes" sort, the store filter and the live
  stores; and "Instalados" (EN "Installed"). A reload icon syncs every store and ends with a toast, "Se actualizaron N
  plugins" or "Tus plugins están al día". Manifest:
  `"capabilities": ["pluginStore"]` (may stand alone: no `resolve`, no `search`) and an optional
  `"pluginStore": { "mode": "local" | "live", "name": 1..60 chars }` (the block without the capability is refused).
  - `storeSync({ reason: "schedule" | "reload", since?, state? })` → `{ full, entries, removed?, state?, layout? }` (`layout`: tabs of sections, apiVersion 43, Kino 1.1.1): `full: true`
    is the whole list (Kino replaces the store's rows), `full: false` is upserts plus `removed` addresses (an empty change
    means nothing changed); `state` (<= 16 KB of JSON) comes back on the next call. It runs only in the background (every
    2 h by default, Wi-Fi only) and on reload: at most 60 s, 40 `kino.fetch` requests and 8 MB downloaded. At most 5,000
    entries and 4 MB of JSON per answer. **`since` (and `state`) may be absent at any time, not only the first time:** when
    Kino loses a store's rows (a restore, a rebuilt database) it syncs that store from scratch, with no `since` and no
    `state`, and the store must then answer its whole list (`full: true`). Never rely on a stored cursor.
  - A **live** store (`"mode": "live"`) must export all three: `storeSync` (a base list), `storeList({ category?, sort:
    "popular" | "recent", cursor? })` and `storeSearch({ q, category?, cursor? })`, each answering `{ entries, next? }`, at
    most 5 s per call and 20 calls a minute per store, cached 30 minutes. Kino paints local entries first and appends live
    ones at the end as they arrive (nothing on screen moves, repeats of an address are skipped); a live store picked in the
    filter shows only its live answers. The person reads an extra red line (what they search reaches its servers).
  - `StoreEntry`: `address` (`owner/repo`, `owner/repo/path`, `owner/repo@ref` or `url:https://.../kino-plugin.json`; required
    unless `stremio`), `id` (`^[a-z0-9][a-z0-9-]{1,39}$`), `name` (1..60), `description` (<= 300), `longDescription`
    (<= 4000), `categories` (`movies`, `series`, `anime`, `live`, `radio`, `subtitles`, `utilities`, `adult`), `tags`,
    `icon` and `screenshots` (https), `version`, `author`, `popularity` (number), `updatedAt` (ms), `stremio`, `requires`,
    `needsSetup`, and the hints `signed`/`authorKey` (Kino re-checks at install). `recommended` is honoured only from
    Kino's own store (Kino Plugins). Invalid entries are dropped, long texts cut.
  - **One plugin per `id` across all stores.** If two repositories claim an id, the one in Kino Plugins' list wins; if none is
    there, one is kept deterministically and the rest are dropped. No store may list the id `kino-plugins` (Kino's own store).
    "De la comunidad" leaves out what "De Kino" shows. Leaving a store never uninstalls anything. 18+ entries stay hidden
    while the person's 18+ code is locked.
  - Consent lines: a store shows «Agrega plugins de sus servidores a tu tienda» and, if live, also in red «Lo que busques en la
    tienda llegará a sus servidores». The owner's blocklist is applied by Kino to every entry and refreshed with every store
    sync; Kino Plugins' daily index already leaves blocked repositories out. Kino Plugins ships inside Kino (version 1.0.2),
    signed with Kino's author key.
  - Kit: `node sdk/init.mjs my-store --host store.example.org --store local|live` scaffolds one;
    `node sdk/run.mjs . storeSync [--since <ms>] [--state '<json>']`, `storeList [popular|recent] [category]` and
    `storeSearch "<q>" [category]` print the answer as Kino's index keeps it and report what it drops. Copyable examples
    with offline tests: <https://kinotvapp.github.io/kino-plugins/en/store-examples/> (a local store over a static JSON file, a live
    store over its own API). <https://kinotvapp.github.io/kino-plugins/en/plugin-stores/>
- `identity` → declarative, never alone: `await kino.identity.telegram({ challenge? })` answers `{ id, token? }` (`id` a
  per-plugin pseudonym of the person, `token` Kino's bot's signed token: a credential, **never log or show it**); with a
  `challenge` (16..128 of `A-Z a-z 0-9 _ -`, a nonce from the plugin's server) also `deviceKey`, `signature`, `author` and
  `codeHash`, so the server can bind a session to this device and require its own author fingerprint. **The `token` goes
  only to plugins signed with one of `contract.json` `kinoIdentity.tokenAuthors`** (`07DA-B67F-2ACF-B4D3`, Kino's own, and
  from Kino 0.9.88 `E04E-EA25-1A34-290E`, a second key Kino trusts like its own). From Kino 0.9.88 any other author gets the
  `id` and, with a challenge, the attestation, without `token` (Kino 0.9.87 and older answer it `permission_denied`): its
  server cannot check the `id` against the bot, only the attestation, so a community plugin never relies on the token. Only inside a call the person started (`screen`, `screenEvent`, `panelAction`), 10 a minute. Red consent line
  ("Podrá saber tu usuario de Telegram y enviarlo a sus servicios"), switchable in Ajustes. Kit: `KINO_IDENTITY_TG`,
  `KINO_IDENTITY_TOKEN`, `KINO_IDENTITY_AUTHOR`, `KINO_IDENTITY_REVOKED=1`. <https://kinotvapp.github.io/kino-plugins/en/identity/>
  **Kino 1.1.0: Telegram is linked on demand.** Kino no longer asks for Telegram when it opens: installing a plugin that
  declares `identity` or `vault` (or bundles one) first asks the person to join the Kino group on Telegram (the sheet offers
  "Install without <name>" for a bundled one), and an installed plugin whose `kino.identity` / `kino.vault` call (started by
  the person, from the screen) finds no identity still gets `not_available` while Kino shows its link sheet over that plugin's
  open screen (never over the player) and reloads the screen after linking. Keep handling `not_available`.
  <https://kinotvapp.github.io/kino-plugins/en/identity/#linking>
- **Secrets vault** (a hosted Kino service, not a `kino.*` capability; built on `identity`) → store one JSON secret
  per repo from a web panel (<https://secrets.kinoverse.app>) and read it at runtime gated by Kino group membership, so a
  value your plugin needs (an API key, a config recipe) never lives in the public repo. Read with a challenge, then `POST
  secrets.kinoverse.app/secrets/<owner>/<repo>` with `id`/`deviceKey`/`signature`/`author`/`codeHash` and, for a trusted
  author (so membership is checked live for any real member), `token: who.token`. Moderate secrets only; rotate instead
  of trusting it like a critical key. <https://kinotvapp.github.io/kino-plugins/en/secrets-vault/>
- `notifications` → declarative, never alone: `await kino.notifications.post({ id, title, titleEn?, text?, textEn?, go? })`
  and `clear(id?)` leave short notices in the Home bell. `id` is 1..64 of `A-Z a-z 0-9 . _ -` and replaces an earlier notice
  with the same id (group news under one id); `title` 1..80, `text` <= 160, plain one-line text; `go` is `{ screen: {
  route?, args? } }` (the plugin's own screen). From `screen`, `screenEvent` or the plugin's `job`; 20 posts an hour, 30
  kept, 30 days. Not synced between devices. Plain consent line ("Podrá mostrarte avisos en la campanita"), switchable in
  Ajustes. Kit: `node sdk/run.mjs . notifications` (it keeps `.kino-notices.json`), `KINO_NOTIFICATIONS_REVOKED=1`.
  <https://kinotvapp.github.io/kino-plugins/en/notifications/>
- Plugin push notices (Kino 1.0.0, not a capability): send from the panel (<https://secrets.kinoverse.app/admin>, tab "Avisos") or
  `POST https://secrets.kinoverse.app/push/plugin` with `Authorization: Bearer kpn_...` and `{ es?:{title,body}, en?:{title,body}, dest? }`
  (title <= 65, body <= 240, dest `"home"` or <= 200 chars; 1 notice per 24 h and 3 per 7x24 h). A tap opens the plugin's
  start screen with `route.args = { dest }` (none for `home`); route it in `screen`/`open`. Kit example `notice-dest`.
  <https://kinotvapp.github.io/kino-plugins/en/push-notices/>
- `kino.library.watched()` also carries `season` and `episode` (the latest chapter played) on a watched series, never on a
  movie.

**apiVersion 16 (Kino 0.9.78) and the Kino 0.9.78 sync switch.** `coins` is not offered through `enhancements`:

- `coins` → declarative, never alone, red consent line («Podrá ver tu saldo de kinos y regalar tus kinos»), no switch of its
  own (the person revokes it by disabling or removing the plugin). `await kino.coins.balance()` → `{ balance, earnedToday,
  capToday }`; `await kino.coins.give({ to, postId })` gives ONE coin to the coins account `to` (1..128 characters, which your
  own server hands you) for the post `postId` (1..64) → `{ balance, postTotal }`. Kinos are Kino's free coin: 1 every 10
  minutes watched, at most 20 a UTC day. `give` only from `screen`, `screenEvent` or `panelAction` after the person's action;
  `balance` also from a timer tick and a job. 30 calls a minute. Errors: `permission_denied`, `not_available` (service down or
  this device never validated: keep working without coins), `rate_limited`, `bad_request`, `disabled` (the person switched
  Kinos off: show nothing about kinos at all), and `no_balance`, `self_gift`, `unknown_account`. Feature-detect
  `typeof kino.coins === "object"`. Your plugin never learns the service's address or session.
  **From Kino 1.1.0 coins are switched off for now**: both calls always reject with `disabled`, Kino shows nothing about
  coins and every app theme is free (a `price` charges nothing). Handle `disabled` and build nothing that needs coins.
  <https://kinotvapp.github.io/kino-plugins/en/kino-api/#coins>
- `kino.sync.active()` and `kino.sync.setActive(on)` (Kino 0.9.78, no apiVersion, `syncProvider` only): read or change whether
  this plugin is the device's sync provider; `true` asks the person in Kino's own dialog (a decline answers `false`), `false`
  asks nothing. Changes only from a tap (`action`, `panelAction`, `screenEvent`), never a job; up to 120 s; errors `busy`,
  `timeout`, `unavailable`, `invalid_request`, `not_allowed`. Feature-detect `typeof kino.sync.setActive === "function"`.

**apiVersion 17 (Kino 0.9.81).**

- `kino.library.stats({ month? })` (with `library`; only a plugin declaring 17 has the function, and an update that raises a
  `library` plugin to 17 asks the person again): one month's aggregates of the active profile, every device summed:
  `{ month, estimated, seconds, secondsByKind: { movie, series, live }, secondsByBand: { morning, afternoon, night, lateNight }
  | null, titles, episodes, activeDays, longestStreakDays, top: [{ title, year?, kind, ids, poster?, genres?, seconds }] }`.
  `month` `yyyy-mm` (the current one by default); `top` ≤ 20; never 18+; live channels counted, never named; nothing finer
  than the month. Shares the 30 calls a minute of `watched`/`saved`. Feature-detect `typeof kino.library.stats === "function"`.
- Jobs: `perProfile: true` (with `runOn: "any"`, never with `enabledBy`) runs `job(ctx)` once per profile of the device that has
  your plugin on, each its own run with that profile's storage, library, shared values and config (ctx gives no profile id);
  `kino.notifications`, `kino.coins`, `kino.seed` and `kino.progress` answer `not_allowed` there. Its consent is Kino's own job row (off by
  default, each profile may leave itself out), with a longer red line. `kino.tmdb` is allowed in any job (each call one of
  the run's requests). A plugin with `ai` approved gets 60 s and 20 requests per run.
- Screens: `kino.jobOn("<jobId>")` (only in `screen`/`screenEvent`) says whether a job's row is on, and the answer
  `enableJob: "<jobId>"` turns it on after the person's tap (never off; a row the person switched off stays off). The `pages`
  widget, the `hero` text style, the `share` answer and `go.search` with `"scope": "all"` (see "The screen UI in one place"). A
  lower apiVersion gets each of these dropped, logged.

<a id="api18"></a>
**apiVersion 18: app themes (Kino 0.9.81; not offered
through `enhancements`).** A plugin may restyle the **whole app** on the phone and the TV, as data in the manifest: no code,
no network, no capability, no consent line (turning a theme on is the person's consent). Full page:
<https://kinotvapp.github.io/kino-plugins/en/themes/>.

- **The plugin.** `"appThemes": [ … ]` (1..8 themes). A plugin whose only content is themes may leave `capabilities` out (or
  declare only `screen` for a presentation page), may have `"hosts": []` (its card says it does not connect), should declare
  `"categories": ["themes"]` (Kino's store lists it under Temas; `themes` is the ninth marketplace value) and ships an entry
  file that does nothing (`export {};`). It plays nothing, so it does not get the person past Kino's first source picker. Any
  other plugin may carry `appThemes` too. Below apiVersion 18 the field is ignored.
- **A theme** is `{ id, name, colors?, background?, shape?, typography?, elevation?, motion?, player?, tv?, phone?,
  adjustable?, pluginColors?, price?, experience?, logo? }`. `id` `^[a-z0-9][a-z0-9-]{1,39}$`, unique, never changed after
  release; `name` `{ es, en }` (one missing takes the other) or one string, ≤ 40 characters. Every token is optional: what is
  missing stays Kino's. A format error (an unknown field or token, a wrong type, a bad or repeated id, more than 8 themes,
  `background.image`) **refuses the manifest**; a value out of range **only drops that token**, with a warning.
- **Tokens (45)** and ranges (`contract.json` `manifest.appThemes`):
  `colors.` `accent` (Kino's `#E50914`), `onAccent` (`#FFFFFF`), `background` (`#0E0E0E`), `surface` (`#181818`),
  `surfaceHigh` (`#242424`), `textPrimary` (`#F5F5F5`), `textSecondary` (`#B3B3B3`), `focus` (`#FFFFFF`), `onFocus`
  (`#000000`), `outline`, `railPanel`, `placeholderTop`, `placeholderBottom`, `success`, `warning`, `error`, `favorite`,
  `scrim` and (Kino 0.9.82) `border`, all `#RRGGBB`; `shape.` `cardRadius`, `channelRadius`, `buttonRadius`, `chipRadius`, `dialogRadius`, `inputRadius`
  0..32; (Kino 0.9.82) `dialogBorder`, `menuBorder`, `headerBorder`, `cardBorder`, `panelBorder` 0..4 dp, drawn in `colors.border`
  (`outline` when absent; Kino has no borders by default: dialogs and sheets, menus, headers' lower edge, cards, panels); `typography.` `scale`, `titleScale`, `bodyScale` 0.85..1.3; `elevation.` `cardShadow` 0..1, `heroScrim` 0.3..1,
  `dialogShadow` 0..1; `motion.` `focusZoom` 1..1.15, `crossfadeMs` 0..800, `heroDrift` `"on"`/`"off"`; `player.` `buttonScale`
  0.8..1.4, `playButtonScale` 0.8..1.6, `seekBarScale` 0.8..2, `labelScale` 0.85..1.3, `buttonShape`
  `"circle"`/`"rounded"`/`"square"`. `background` is `{ type: "solid", colors: [one] }` or `{ type: "gradient", colors: [2..8],
  angle }` (whole degrees, default 180); an image arrives in a later Kino. `tv` and `phone` take the same groups and
  `background` and override the theme on that form.
- **Resolution, low to high**: Kino's value < the theme < its `tv`/`phone` block < the person's adjustments (only tokens in
  `adjustable`, clamped to it and to the ranges) < **the device** (reduced effects make `motion` do nothing; the person's
  "Esquinas redondeadas" switch decides whether TV cards are rounded at all). A player button may look smaller on the phone but
  its touch target stays ≥ 48 dp; the TV focus treatment stays, only recoloured.
- **Legibility guardrails** (the apiVersion 6 `theme` numbers, on the effective colours): the background (every gradient stop)
  must be dark, relative luminance ≤ 0.05 (light themes come later); `accent` ≥ 3:1 on the background and `onAccent` ≥ 4.5:1 on
  `accent` (else both fall back, as a pair); Kino's accent must stand out 3:1 on your background (else your background falls
  back); `textPrimary`/`textSecondary` ≥ 4.5:1 on the background, `surface` and (`textPrimary`) `surfaceHigh`; `focus` ≥ 3:1 on
  the background and `onFocus` ≥ 4.5:1 on `focus`. A failing pair falls back on the side your theme set. There is no
  "far from Kino's red" rule for `appThemes`.
- **`adjustable`** (≤ 40 entries, keyed by token path, `background` included): `true`, `{ "swatches": ["#RRGGBB", …] }`
  (colours only) or `{ "min", "max" }` (numbers only). Ajustes ▸ Apariencia ▸ Personalizar shows only these (swatches work with
  a remote; a hex field and a stepper too) and «Volver a los valores del tema».
- **`pluginColors`**: `"respect"` (default: other plugins keep their own apiVersion 6 `theme` colours on their pages and player
  accent) or `"override"` (the theme's colours win everywhere). The person always has a «Colores de los plugins» switch.
- **`price`** `{ "kinos": 1..1000, "payTo": "<the author's coins account: 64 lowercase hex>" }`; no `price` = free. Before a
  priced theme turns on (from Apariencia, the plugin's manage sheet or `go.useTheme`) Kino shows **its own** sheet: the price,
  the person's balance, «Comprar por N kinos» enabled only when the balance covers it («Te faltan N kinos…» otherwise). Bought
  once per theme and account, valid on all their devices; the kinos go to `payTo`; a failed purchase charges nothing. The
  plugin never sees the purchase and **needs no `coins` capability** to sell. The price lives in a public manifest: it is what
  Kino charges and pays, not DRM over your files.
  `payTo` is the 64-hex coins account of whoever is paid: the same id Kino Social calls the author's `user_key` (derived from
  their Telegram identity; the Telegram id is never stored; from Kino 0.9.81 the author reads
  and copies it in Ajustes ▸ App ▸ Tu cuenta de kinos, which needs the Kinos switch on and a Telegram sign-in). Buyer and `payTo` being the same account is refused
  (`self_purchase`, nothing charged), so test the flow with a second account or the kit mocks. There are **no refunds**: a
  purchase is final; a failed one charges nothing and buying the same theme twice charges once.
- **`experience`** `"light"` (no shadows, no effects, square corners) or `"full"` (every effect, rounded corners): when the
  theme is turned on Kino asks («Este tema se ve mejor con la experiencia completa. ¿La usamos también?») and changes nothing
  without a yes, nor asks when the app already has it.
- **`logo`** `{ wordmark?, mark? }` (at least one): each `{ size: [w, h], paths: [{ d, fill }] }`, `w`/`h` whole 1..1000 and
  at most 8 times wider than tall, 1..8 paths, `d` ≤ 2,000 characters of SVG path data (`MmLlHhVvCcSsQqTtAaZz`, digits, `e`,
  `.`, `,`, spaces, signs), `fill` `accent`/`onAccent`/`textPrimary`/`textSecondary` or `#RRGGBB`. The wordmark replaces Kino's
  in the phone's menu and header and the TV's open rail; the mark in the TV's collapsed rail. Vector only: no image, no network.
- **What a theme never restyles**: Ajustes ▸ Apariencia itself and its preview, the purchase and experience questions, the
  install and update consent sheets, the 18+ code and setting locks, the `go.url` sheet, the lock screen and every other
  screen that asks the person for a decision keep Kino's own look; the splash, the gate and those screens keep Kino's logo; QR
  codes stay black on white; what is drawn over video or artwork keeps its colours.
- **On your own screen**: `screen` and `screenEvent` receive `activeTheme` (your active theme's id or `null`; Kino calls
  `screen` again after any change, Apariencia's too). A button `{ go: { useTheme: { theme: "<your id>" | null } } }` turns
  your theme on (`null`: back to Kino's, only while one of yours is active), exactly as Apariencia does, with Kino's toast
  «Tema aplicado» / «Volviste al tema de Kino»; refused, logged, for an id Apariencia does not list as yours (another
  plugin's, yours switched off in this profile, 18+ while locked). `{ go: { setExperience: "light" | "full" } }` asks for that
  experience with Kino's own question («Tu plugin» pide la experiencia completa. ¿La usamos?). Both only from the person's own
  press or submit on your screen (never `open`, a timer, a change, a load-more, an `onClose`, a panel or a notice); below
  apiVersion 18 dropped. A presentation screen usually opens from the settings page only: `"screen": { "label": …,
  "opensFrom": ["settings"], "settingsButton": { "label": "Ver presentación", "labelEn": "See presentation" } }`.
- **The person's side**: one theme active per profile, picked in Ajustes ▸ Apariencia (Tema de Kino, a built-in theme plugin,
  is always first; a preview shows a Home row, a dialog and the player controls before «Usar este tema»); choice and
  adjustments sync both ways between linked devices; disabling or removing the plugin returns to Kino's theme (the choice
  comes back on reinstall); an update re-resolves the theme and drops adjustments no longer `adjustable`; any failure gives
  Kino's look, never a crash.
- **Kit**: `node sdk/validate.mjs .` checks the format with the app's parser and prints each theme's dropped tokens for the
  phone and the TV, word for word as the app logs them (`appThemes neon (tv): shape.cardRadius: 40.0 is outside 0.0..32.0;
  Kino's is used`); `node sdk/run.mjs --context '{"activeTheme":"<id>"}' . screen` and `. screenEvent <name> --trigger tap`
  check the screen and say what Kino does with `go.useTheme` / `go.setExperience`. The kit draws no colours: look at the theme in
  Kino's preview.
- **Level 2, painted themes (`apiVersion` 26, Kino 0.9.87).** A theme that declares 26 may add the
  keys below; a Kino that does not know 26 refuses the manifest as a whole (never put these keys in a theme that declares a lower
  apiVersion: an older Kino refuses an unknown field):
  - `surfaces`: keys `button`, `buttonGhost`, `navItem`, `navActive`, `rail`, `iconButton`, `card`, `cardFocus`, `focus`, `hero`,
    `progress`; each `{ fill?, stroke?, glow? }`. `fill` is `{ type: "solid", color }` or `{ type: "gradient", colors: [2..8],
    angle? }`; `stroke` is `{ width: 0..4, color }` **or** `{ width, gradient: { type: "gradient", … } }` (exactly one); `glow` is
    `{ color, radius: 0..24, alpha: 0..1 }`. `focus` has a stroke and a glow, never a fill; a `card` has no fill (the picture is
    the fill). `tv` and `phone` blocks may carry their own `surfaces` and `layout`.
  - `style.gloss` (0 to 1): an element with no explicit `fill` gets a lighter-top, darker-bottom gradient from its base colour,
    and `button`, `navActive`, `cardFocus` a glow from the accent; explicit values win.
  - `layout`: `hero` `"fullBleed"` | `"framed"` and `rail` `"strip"` | `"floating"`, TV only (the phone ignores them); with
    `shape.heroRadius` (0 to 32) and `shape.railItemRadius` (0 to 24).
  - `assets` (at most 16 `{ id, path, sha256, bytes }`, files of the plugin's own repository, fetched and hash-checked at
    install: a picture at most 2,000,000 bytes and 3,840 x 2,160, a font at most 1,000,000, 6,000,000 in all; a file that fails
    is left out and the theme still installs, so every effect needs a fallback) with `background.image` `{ asset, fit: "cover" |
    "top", dim: 0.3..1 }` (`colors.background` stays required as the fallback; contrast is measured on it darkened by `dim`) and
    `typography.fontFamily` `{ regular, bold? }` (asset ids of TTF or OTF files). `.kinoplugin` files and packaged plugins do not
    carry theme assets yet.
  - Guardrails (each drops **that value** with a warning, never the manifest): text on a fill keeps 4.5:1 on every gradient stop;
    a `focus` or `cardFocus` stroke too close to the page colour is dropped (focus is never invisible); ranges are clamped or
    dropped. The kit's `validate.mjs` checks the format of these keys; replay of the contrast and range warnings for them is not in the
    kit yet, so check them in Kino.
  - The person can turn each of seven effects off on its own (Ajustes ▸ Experiencia visual ▸ Personalizar uno por uno, or the
    Rendimiento tile of the TV's plugins panel): glows, gradient fills, gradient strokes, the background picture, the framed hero,
    the floating rail, the theme font. The device wins, so design every effect as an addition. A complete example:
    <https://github.com/kinotvapp/kino-plugin-theme-crimson>.

<a id="protocol"></a>
**apiVersion 20: the plugin protocol (Kino 0.9.81; `provides`/`consumes` also work inside
`enhancements["20"]`).** One plugin (the **provider**) opens named **doors**; another (the **consumer**) uses them. Kino is
the only middleman: plugins never call each other, share memory or see each other's storage, settings or secrets. Full
page: <https://kinotvapp.github.io/kino-plugins/en/protocol/>. Reference pair: the provider TMDB
(`kinotvapp/kino-plugin-tmdb`, TMDB 1.3.0 and later, door `movies` in `enhancements["20"]`) and the consumer Cine Trivia
(`kinotvapp/kino-plugin-cine-trivia`, `apiVersion` 20, a `screen` game).

- **Neither block is a capability.** A provider or a consumer keeps the capabilities of the kind of plugin it is (a catalog
  keeps `search`/`home`/`resolve`, a game keeps `screen`). Never add a capability called `provides`, `consumes` or
  `protocol`: there is none.
- **Where to declare them.** `"apiVersion": 20` with `provides`/`consumes` at the top level, or a lower `apiVersion` with
  `"enhancements": { "20": { "provides": { … }, "consumes": { … } } }` (the block replaces the manifest's and is checked as
  apiVersion 20; an older Kino ignores it and keeps the plugin working). A top-level block below apiVersion 20 refuses the
  manifest (`The "provides" block needs apiVersion 20`). A provider with existing users uses `enhancements["20"]`.
- **Names.** Door, call, stream and alias names match `^[A-Za-z][A-Za-z0-9]{0,31}$` (no `_`, no `-`); type names
  `^[A-Z][A-Za-z0-9]{0,31}$`, local to their door; a call and a stream of one door never share a name.
- **The provider's manifest** (at most 4 doors; each at most 16 calls and 8 streams):

  ```json
  "provides": { "movies": {
    "summary": "Movie records from TMDB",
    "calls": {
      "byId":   { "in": { "id": "number" }, "out": "Movie" },
      "random": { "in": { "fromYear": "number?", "toYear": "number?" }, "out": "Movie" },
      "search": { "in": { "q": "string" }, "out": "Movie[]" }
    },
    "streams": { "trending": { "out": "Movie", "everySeconds": 60 } },
    "types": { "Movie": { "id": "number", "title": "string", "year": "number", "director": "string?", "overview": "string?", "posterUrl": "string?" } }
  } }
  ```

  `summary` (optional, ≤ 120 characters, one text for both languages, no `summaryEn`) is what the person reads in the
  consumer's consent line. `out` is required for every call and stream; `in` may be left out (no argument). A stream's `out`
  is the type of ONE item. `everySeconds` is clamped to 30..86,400 (60 when omitted).
- **The provider's exports, exact names**: `proto_<door>_<call>(arg)` for each call, `proto_<door>_<stream>(cursor)` for
  each stream, spelled exactly as in the manifest, case included (`proto_movies_byId`, `proto_movies_trending`). A call
  returns JSON matching `out` (or a promise of it); a stream returns `{ items: [...], cursor }`, where `items` are the new
  ones since `cursor` (`null` the first time) and `cursor` is any small JSON you want back next poll (a number, a date
  string, a list of the last ids: all fine). The cursor travels **inside** that answer, so items and cursor together must fit
  in 64 KB; keep the cursor to a few KB at most and never put the items in it. To fail, `throw`: the
  consumer gets `provider_failed` and never your message (put nothing private in it). A missing export is also
  `provider_failed`. Map your rows to the declared type yourself; Kino only drops extra fields as a safety net.
- **The type language** (closed): `string`, `number` (finite), `boolean`, `T?` (absent or null), `T[]`, a door type name,
  or an inline object `{ "field": "type" }`. Suffixes combine (`"string[]?"`). No `any`, union, enum or map. Requests are
  checked **strictly** (an extra field, a missing required one or a wrong type is `bad_input`; nothing is coerced:
  `"1990"` is not a number; no argument reads as `{}` only when every `in` field is optional). Answers are checked
  **loosely** (undeclared fields dropped; a missing required field or a wrong type is `bad_output`). JSON, ≤ 64 KB
  (65,536 UTF-8 bytes) each way.
- **The consumer's manifest** (at most 8 entries; each lists at most 16 calls and 8 streams):

  ```json
  "consumes": { "tmdb": { "repo": "kinotvapp/kino-plugin-tmdb", "door": "movies", "calls": ["random", "byId"], "streams": ["trending"] } },
  "recommends": ["kinotvapp/kino-plugin-tmdb"]
  ```

  The key (`tmdb`) is a local alias. `repo` is the provider's plain GitHub `owner/name` (no URL, sub-path or `@ref`; a fork
  does not stand in). List only the calls and streams the code really uses: an unlisted one answers `not_declared`.
  **Always put the same repository in `recommends`**: that is what gives `screen`/`screenEvent` the `installed` map
  (`recommends` does nothing else: Kino shows the person no list for it).
- <a id="consumer-hosts"></a>**The consumer's `hosts`: a screen-only consumer declares none.** Data from a door needs no host.
  A **screen-only consumer** (`"apiVersion": 20` or later, a non-empty `consumes`, `capabilities` exactly `["screen"]`;
  `contract.json` `protocol.screenOnlyConsumer`) declares **`"hosts": []`**, as Cine Trivia does. With no host its own
  `kino.fetch` is refused unless it declares `"fetchHosts": "any"` or has a `url` setting (alone or in a `list`). An `Image`
  needs **no** host declaration (any public https address, and from Kino 0.9.88 a public http one where
  `kino.screen.httpImages`,
  [Image](https://kinotvapp.github.io/kino-plugins/en/screen-components/#image)): TMDB's `posterUrl` draws without
  `image.tmdb.org`. With `"hosts": []` and **no setting at all** its card says it does not connect to the internet; any setting
  rules that out. If the screen does fetch something itself, declare that real host (it stays screen-only). Any other
  capability (`tracking`, a catalog, `playerPanelTab`...), an empty `consumes` or apiVersion 19 (`consumes` only in
  `enhancements["20"]`) bring back the ordinary rule: at least one host unless a `url` setting exists
  (`The "hosts" field can only be empty if the plugin has a setting of type "url"`). Never a placeholder: `validate.mjs` warns
  (`!`) on `example.com`, `*.example.com`, `example.org`, `example.net` and anything under `.test`, `.invalid`, `.example`, and
  tells a screen-only consumer `a screen-only consumer needs no host: declare none ("hosts": [])`; any other plugin is told
  `declare a host the plugin really loads from`. Full text:
  <https://kinotvapp.github.io/kino-plugins/en/protocol/#consumer-hosts>.
- <a id="text-only-consumer"></a>**A consumer that shows only text** (or public pictures) and loads nothing of its own is a
  screen-only consumer: `"hosts": []`, nothing to invent or replace. Never a made-up host (`images.my-recipes.test`, a domain
  nobody runs) and no `.invalid` name. Full text: <https://kinotvapp.github.io/kino-plugins/en/protocol/#text-only-consumer>.
- **The call**: `await kino.plugins.call(alias, call, arg?)` resolves to the checked answer or rejects with an `Error`
  whose `code` is exactly one of `provider_missing` (not installed, off, needs setup, or 18+ while the consumer is not),
  `not_declared`, `bad_input`, `bad_output` (also: the answer held one of the provider's sealed secrets), `rate_limited`
  (more than 30 calls in any 10 s to one provider door, whatever alias), `timeout` (10 s) or `provider_failed`; in a
  background `job` it rejects with `not_allowed`. Usable in `screen`, `screenEvent` and the other exports that use Kino's
  services; **never in `job` or `sign()`**. Feature-detect with `typeof kino.plugins === "object"` when the consumer is
  below apiVersion 20. Always `try`/`catch` it and show a Spanish + English sentence per case; never retry in a loop;
  never cache answers in module variables (keep them in `state`, `kino.storage` or `kino.shared`).
- **The install gate (mandatory for a consumer that cannot work without its provider)**: Kino never installs anything on
  its own. While `installed["<owner/name>"] !== true`, `screen` returns **only** an install view with one primary,
  `autofocus` button whose action is `{ go: { installPlugin: { repo: "<owner/name>" } } }`, and `screenEvent` does nothing.
  Kino opens its normal install sheet over the screen; when the person taps Instalar, `installed` flips and Kino calls
  `screen` again, so the real UI appears in place. `go.installPlugin` is honoured from apiVersion 19, only from the person's
  own press or submit (never `open`, a timer, a change, an `onClose`, a panel or a notice), one repository per button; its
  only field is `repo`. **What `installed` means**: `true` while a plugin from that repository is installed, **even when the
  person switched it off or it needs its settings**; `false` only when none is installed (never installed, or removed). So also
  handle `provider_missing` at call time: with `installed` `true` it means the provider is off, needs setup or is 18+ while
  your plugin is not; keep the code in `state` and draw a sentence ("TMDB está apagado o le falta configurarse: revísalo en
  Plugins") with a retry button, not the install button. Keep a **default sentence** for any other code (a newer Kino may add
  one); a missing case must never throw out of `screenEvent`.
- **The reserved `open` event in a gated consumer**: answer `null` while `installed[repo] !== true` (an `open` answer cannot
  carry `go.installPlugin`, and `open` drops every `go` but `go.screen`). With the provider installed, `open` may load the first
  data or answer `null`. After the install Kino calls `screen` again with the new `installed` and sends **no** new `open`, so
  the main view must work with an empty `state` (a button, or a `Skeleton` and a load on the first press).
- **Consumer recipes** (<https://kinotvapp.github.io/kino-plugins/en/protocol/#consumer-recipes>): a **search box** is
  `{ type: "TextField", key: "q", kind: "search", labelText: "Buscar", labelTextEn: "Search", onSubmitted: "search" }`; the
  `search` event gets the typed text as its `value` (not `arg`). A **detail** is `route: { push: "detail", params }` from the
  press, `screen` then gets `route.name === "detail"`, and its `AppBar` `leading` is a back whose event answers
  `{ route: { pop: true } }`. An answer's `focus` on a key inside a `ListView` item is **not guaranteed**: Kino moves focus only
  to a focusable node drawn at that moment, and a `ListView` draws its items lazily (an off-screen item is not drawn; the
  request is then ignored with no log; the kit accepts any key).
- **Streams**: switch one on from a `screenEvent` answer with the state flag
  `{ state: { protocol: { "<alias>": { "<stream>": true } } } }` (`false` switches it off; the `protocol` key is replaced
  whole, so send every flag together). While that screen is open, shown and Kino in front, Kino polls the provider every
  `everySeconds` and sends the new, checked items to `screenEvent` as the event **`protocol`** with
  `arg = { alias, stream, items }` (an object, not a string). Its answer keeps only `state`, `toast`, `close` and `config`.
  At most 4 live subscriptions per plugin and 16 flags read; polls are 8 in any 10 s per door (separate from the 30 calls);
  three failures in a row switch it off for that opening; leaving the screen or Kino leaving the front ends it; after a
  return the cursor restarts from `null`, so **items may repeat**: make the handler idempotent. Not for player-panel sessions.
- **Provides-only plugin**: `"apiVersion": 20`, a non-empty `provides`, no `capabilities` at all (the field may be left out),
  no settings. Kino derives this from the manifest: **there is no `providesOnly` field** (validate warns if you write one).
  It may declare `"hosts": []`; then it plays nothing, is no source, and reaches the world only through Kino's services such
  as `kino.tmdb`. A provider that later needs `kino.fetch` adds those hosts to `hosts` and **stays** provides-only (no
  `resolve`/`search`/`home` to write); its consent sheet then lists the hosts. Any capability or setting brings the ordinary
  rules back (`resolve`, `search`/`home`, at least one host). The consumer side has the same freedom: a screen-only consumer
  may declare `"hosts": []` too ([above](#consumer-hosts)).
- **Security and privacy rules you must follow**: every argument reaches the provider, which may send it to its own hosts
  (or any host with `"fetchHosts": "any"`): never pass tokens, passwords, the person's private input or anything from a
  `password` setting. An 18+ provider answers only an 18+ consumer (`provider_missing` otherwise). An answer holding a
  sealed secret (or a marker) is `bad_output`: never return `kino.secret()` values or anything derived from them. A plugin
  cannot call its own door (`not_declared`); two plugins must not call each other back from inside an answer (it waits
  until `timeout`). Receiving data never widens the consumer's own `hosts`.
- **What the person sees**: one plain line per door on the consumer's install sheet, «Usa datos de <provider name>
  (<door summary>)» («Usa datos de kinotvapp/kino-plugin-tmdb» while the provider is not installed), marked new on an
  update that adds it; no prompt per call; removing the provider leaves the consumer installed and its calls answer
  `provider_missing`. The protocol stores nothing, so nothing new is synced.
- **Evolving a door**: Kino re-reads the provider's door at every call. Only add (new calls, optional fields). Removing or
  renaming a call breaks every consumer with `not_declared`; a new required `in` field breaks old consumers with
  `bad_input`. For a breaking change open a new door (`movies2`) and keep the old one.
- **Kit** (full page: <https://kinotvapp.github.io/kino-plugins/en/protocol/#kit>):
  - **Scaffolds**: `node sdk/init.mjs my-provider --kind provider --door <door> --call <call>`, `node sdk/init.mjs
    my-consumer --kind consumer --repo <owner/name> --door <door> --call <call>` (section 3, step 1; the consumer gets
    `"hosts": []`, `--host` adds a real one). Each comes with a test that passes as written (the consumer's shows `todo 0`),
    and the consumer's `test/provider` is a STAND-IN to replace with a copy of the real provider.
  - **A provider on its own**: `node sdk/run.mjs <provider folder> proto <door>.<call> '<arg json>'` (a call) and
    `node sdk/run.mjs <provider folder> proto <door>.<stream> ['<cursor json>']` (one poll; it prints `{ items, cursor }` and the
    command for the next poll). Same checks and codes as the app. Exit 0 with the answer on stdout; 1 with `✗ <code>: <message>`
    when Kino would reject the call (your thrown message follows on a `·` line; the consumer never sees it); 2 for a wrong
    command (unknown door or call, which it lists; bad JSON; a folder without `provides`).
  - **A consumer with its provider**: `node sdk/run.mjs --context '{"installed":{"<owner/name>":true}}' --provider <provider
    folder> <consumer folder> screen` draws past the gate (without `--context` every `recommends` entry is `false`: that draws
    the gate); pass the same `--context` to `screenEvent <name>` too, or a gated consumer answers nothing. `--provider` is
    repeatable; without it every call is `provider_missing`. `screenEvent protocol <alias>.<stream>` (with `--state
    '{"protocol":{"<alias>":{"<stream>":true}}}'`) polls a stream once and sends the `protocol` event; `--cursor '<json>'`
    polls from a cursor the provider already returned, to try repeated items. `--lang en` draws the English texts and
    `--device tv` the TV. A clean run prints no `dropped` line on stderr (the exit code is 0 either way).
  - **A detail route**: `--context '{"installed":{"<owner/name>":true},"route":{"name":"detail","params":{"id":1}}}'` (with
    `--state` for what the route shows) draws it. **A typed value**: `screenEvent search "" '"tomate"' --trigger submit`: the
    value is the **third** word after `screenEvent` (`<name> [arg] [value]`, `""` for no arg) and must be JSON (`'"tomate"'`,
    never `tomate`: `the value must be JSON`).
  - **Error codes**: the kit can provoke only `provider_missing` (run without `--provider`) and `provider_failed` (the provider
    throws, e.g. an id it lacks; `proto` also shows `bad_input`). `not_declared`, `bad_output`, `rate_limited`, `timeout` (and
    your default) are tested by **drawing** them: `--state '{"error":"rate_limited"}' . screen`, no `dropped` line.
  - **Was a prop accepted?** The printed tree is the checked one and does not echo every flag (an `AppBar`'s `dense: true` is
    not printed). A wrong value prints `· dropped: screen: appBar dense "yes" is not true or false, ignored`, so no `dropped`
    line means accepted; `--raw` prints the tree as your plugin returned it. Kino draws `dense` on a phone (4 dp above and below
    the bar's row) and ignores it on a TV and in a player panel.
  - **validate**: `node sdk/validate.mjs .` checks both blocks (top level and `enhancements`) like the app. It **fails** (`✗`,
    exit 1) when a declared call or stream has no `proto_<door>_<name>` export (Kino would install it, but every call to it
    answers `provider_failed`). It **warns** (`!`, exit 0) when a consumed repo is missing from `recommends`, when
    `everySeconds` is outside 30..86,400 (it says the value Kino uses), when the manifest has a `providesOnly` field and when a
    `hosts` entry is a placeholder (`example.com`, `.test`, `.invalid`...; a screen-only consumer is told to declare none).
  - **What the kit does not check**: it has no repositories, so it serves an entry with the **first provider that has the
    door and ignores `repo`**: check by hand that `repo` is the provider's exact GitHub `owner/name`, the same string in
    `recommends` and in your `installed[...]` key. It does **not** apply the 18+ rule, the sealed-secret check or the
    self-call refusal: test those in Kino 0.9.81+, with the provider installed, switched off and removed.
  - The provider's own services need their usual kit setup (`KINO_TMDB_KEY` or `KINO_TMDB_FIXTURE` for `kino.tmdb`).
    `--provider` needs a kit with `sdk/protocol.mjs`, and `proto`, `--cursor`, `--lang` and `init.mjs --kind` a recent copy:
    if `run.mjs`/`validate.mjs`/`init.mjs` do not know them, tell the person their copy of `sdk/`, `contract.json` and
    `kino.d.ts` is old (get it again from kinotvapp/kino-plugin-sdk); never delete the blocks to silence it.

<a id="minimal-consumer"></a>
**A minimal consumer screen that draws clean (apiVersion 20).** Start a consumer from this shape (or from `init.mjs --kind
consumer`). It is checked: with the kit's example provider (`fixtures/protocol/provider` in kinotvapp/kino-plugin-sdk),
`node sdk/run.mjs --context '{"installed":{"kinotvapp/kino-plugin-tmdb":true}}' --provider <provider folder> . screen` prints
no `dropped` line, with `installed` `true` and `false`, with `--lang en` and with `--device tv`.

```json
{
  "id": "mini-trivia",
  "name": "Mini Trivia",
  "version": "0.1.0",
  "apiVersion": 20,
  "entry": "plugin.js",
  "description": "Una pregunta de cine con las películas del plugin TMDB",
  "hosts": [],
  "capabilities": ["screen"],
  "screen": { "label": "Trivia", "labelEn": "Trivia" },
  "recommends": ["kinotvapp/kino-plugin-tmdb"],
  "consumes": { "tmdb": { "repo": "kinotvapp/kino-plugin-tmdb", "door": "movies", "calls": ["random"], "streams": ["trending"] } }
}
```

```js
const TMDB = "kinotvapp/kino-plugin-tmdb"; // exactly as written in "recommends"

const ERRORS = {
  provider_missing: ["TMDB está apagado o le falta configurarse: revísalo en Plugins.", "TMDB is off or needs setting up: check it in Plugins."],
  rate_limited: ["Demasiadas preguntas seguidas. Espera un momento.", "Too many questions in a row. Wait a moment."],
};
const OTHER = ["No se pudo traer la película. Intenta otra vez.", "Could not get the movie. Try again."];

const text = (es, en, more = {}) => ({ type: "Text", text: es, textEn: en, ...more });
const page = (children) => ({
  type: "Scaffold",
  appBar: {
    type: "AppBar", title: "Mini Trivia", titleEn: "Mini Trivia", mergeWithKinoBar: true, dense: true,
    leading: { type: "IconButton", icon: "close", labelText: "Cerrar", labelTextEn: "Close", onPressed: { close: true } },
  },
  body: { type: "SingleChildScrollView", children: [{ type: "Column", padding: 16, gap: 12, children }] },
});

export async function screen({ state = {}, installed = {} }) {
  if (installed[TMDB] !== true) {
    return page([
      text("Para jugar necesitas el plugin TMDB.", "To play you need the TMDB plugin."),
      { type: "ElevatedButton", key: "install", labelText: "Instalar TMDB", labelTextEn: "Install TMDB",
        onPressed: { go: { installPlugin: { repo: TMDB } } }, autofocus: true },
    ]);
  }
  const kids = [];
  if (state.movie) {
    if (state.movie.poster) kids.push({ type: "Image", url: state.movie.poster, aspect: "2:3", width: 160 }); // image.tmdb.org
    kids.push(text(`¿De qué año es ${state.movie.title}?`, `What year is ${state.movie.title} from?`, { style: "h3" }));
  }
  if (state.error) kids.push(text(...(ERRORS[state.error] || OTHER), { color: "error" }));
  kids.push({ type: "ElevatedButton", key: "play", labelText: "Otra película", labelTextEn: "Another movie", onPressed: "play", autofocus: true });
  kids.push({ type: "Switch", key: "live", labelText: "Tendencias en vivo", labelTextEn: "Live trending",
    value: state.protocol?.tmdb?.trending === true, onChanged: "live" });
  if (state.trending) kids.push(text(state.trending, state.trending, { style: "caption" }));
  return page(kids);
}

export async function screenEvent({ name, value, arg, state = {}, installed = {} }) {
  if (installed[TMDB] !== true) return null; // the gate: nothing works until the provider is installed
  if (name === "play") {
    try {
      const m = await kino.plugins.call("tmdb", "random", {});
      return { state: { movie: { title: m.title, year: m.year, poster: m.posterUrl ?? null }, error: null } };
    } catch (e) {
      return { state: { error: e.code || "provider_failed" } }; // provider_missing, rate_limited, timeout...
    }
  }
  if (name === "live") return { state: { protocol: { tmdb: { trending: value === true } } } };
  if (name === "protocol" && Array.isArray(arg?.items)) {
    return { state: { trending: arg.items.map((m) => m.title).slice(0, 5).join(", ") } };
  }
  return null;
}
```

Three silent traps (a Flutter habit writes them; the kit and Kino do not draw them):

- `SingleChildScrollView` takes **`children`** (a list), never `child`: with `child` the scroll is **empty and no `dropped`
  line warns you**.
- A `Scaffold`'s `appBar` must be an **`AppBar` node**, `{ "type": "AppBar", "title": …, "titleEn": … }`: without `type` the
  whole bar is dropped (`scaffold appBar must be AppBar`).
- There is **no `FilledButton`** (`unknown widget "FilledButton"`, dropped): use `ElevatedButton` or `TextButton` with
  `labelText` + `labelTextEn` and `onPressed`. Also, a `Text` with `text: ""` is dropped (`text is empty`).

What Kino 0.9.50 does for every plugin, with no field: plays a plugin title on the paired TV through
the TV's own copy of the plugin (keep `id` and refs identical across devices), checks followed series
for new chapters through `episodes(ref)` (keep series refs stable), saves "Para ti" picks by `ref`,
and treats a **signed** plugin installed from two repos with the same `id` and author key as one
plugin across devices.

<a id="share"></a>
**Sharing: Kino Social's `wall` door (Kino 0.9.81, Kino Social 0.9.7) and share cards (Kino 0.9.84).** Recommend a
**Compartir** action in **every** plugin. Full page: <https://kinotvapp.github.io/kino-plugins/en/share/>. Published example:
Megaplay (the `kino-plugin-megaplay` repository, its `src/browse/share.js` and `test/share.test.mjs`).

- **Manifest** (top level with `"apiVersion": 20`, or `consumes` inside `enhancements["20"]` at a lower apiVersion, the feature
  behind `typeof kino.plugins === "object"`; the plugin needs a screen):

  ```json
  "consumes": { "social": { "repo": "kinotvapp/kino-social", "door": "wall", "calls": ["share"] } },
  "recommends": ["kinotvapp/kino-social"]
  ```

  No host is needed for it.
- **The call**: `await kino.plugins.call("social", "share", { text?, title?, link?, from? })` from the person's press or submit
  (never `open`, a timer or a `job`). `text` ≤ 500 characters (longer is cut); `title` is `{ kind: "movie" | "series", tmdb:
  <positive whole TMDB id>, season?, episode? }` (season and episode only on a series); `link` https only (≤ 500); `from` your
  plugin's name (≤ 40), shown in the bell notice. At least one of `text`, `title`, `link`; **text only is fine** (no `title`).
  Any other field is `bad_input`; an empty proposal, a bad `kind` or a non-https link is `provider_failed`. Answer:
  `{ status: "draft", draftId, pending }`.
- **What happens**: Kino Social **publishes nothing**. It keeps a draft (at most 5, the oldest goes; the same proposal twice
  keeps one; 14 days), rings the bell («<from> quiere publicar en tu muro») and shows it at the top of its wall with Revisar /
  Descartar; the person posts it. **Never publish on the person's behalf, and never say it was posted**: say it waits in Kino
  Social.
- **The UI**: a share `IconButton` in the bar (text only) and/or a «Compartir» button on a title page (with the title); the
  press opens a declared `BottomSheet` (from the answer: `ui: [{ open }]`) with a `Form`: a `TextField` (prefilled «Estoy viendo
  «…»», editable, `maxLength` 500), a `Switch` «Adjuntar el título» when there is a title, a caption saying it arrives as a
  draft, and a submit button; the form's values come as the event's `value` (merge `state.inputs` too). ES + EN texts.
- **Errors**: no `kino.plugins` (Kino before 0.9.81) → a toast «Actualiza Kino…», do not call; `provider_missing` with
  `installed["kinotvapp/kino-social"] !== true` → answer `{ go: { installPlugin: { repo: "kinotvapp/kino-social" } } }` (Kino's
  install sheet; the person decides); `provider_missing` while installed → «Kino Social está apagado o le falta configurarse»;
  `not_declared` → Kino Social older than 0.9.7 (or your `consumes` lacks `share`): ask to update Kino Social; anything else →
  «No se pudo enviar a Kino Social. Inténtalo de nuevo.» (a default sentence for unknown codes). Never retry in a loop. Nothing
  private in the arguments.
- **Share cards (Kino 0.9.84; no new apiVersion).** Kino Social will show cards in a later version; until
  then senders use `share`. The pieces:
  - `go.plugin` `{ repo, route?, args?, query? }` (apiVersion 20, the person's press or submit only): `repo` a GitHub
    `owner/name[/path]` ≤ 200 (a URL or `@ref` drops it), `route` a `go.screen` route, `args` ≤ 4 KB JSON, `query` ≤ 200. Kino,
    in order: not installed → its install sheet, then continues; 18+ and locked → nothing opens, Kino's toast; off → «¿Activar?»;
    `route` in the target's `openFrom.routes` → that screen with `args`; else with a `query` and a search → Kino's search scoped
    to that plugin; else its section or screen default page; else a toast. An unlisted route never opens.
  - `"openFrom": { "routes": ["detail"] }` in the target's manifest (apiVersion 20 at the top level, or `enhancements["20"]`;
    needs `screen`; 1 to 16 names `^[A-Za-z0-9._~-]{1,64}$`; a bad list refuses the manifest). It says what may be opened, not
    how. The target's `screen({ route })` gets `route.name` and `route.args`, and the `open` event comes with the same `route`:
    load there, and **check the `args`** (they come from another plugin).
  - `ctx.caller` `{ id, repo, name, adult }`: the second argument of every `proto_` export (Kino sets it; an older Kino sends
    none, so read `ctx && ctx.caller`). `repo` is `owner/name[/path][@ref]` or `null`; **cut the `@ref` off** before using it in
    `go.plugin`. Kit: `node sdk/run.mjs --repo me/my-game <provider folder> proto <door>.<call>`.
  - `kino.image.thumbnail(url, { maxWidth?, maxBytes? })` → `"data:image/jpeg;base64,…"`: https only, under the plugin's own
    `kino.fetch` rules (hosts, budget, never the home network), download ≤ 5 MB, `maxWidth` 32..400 (200), `maxBytes`
    2,048..32,768 (16,384), 20 a minute; errors `bad_request`, `host_not_allowed`, `not_found`, `network`, `timeout`,
    `too_large`, `not_image`, `rate_limited`, `not_allowed` (from `sign()`). Feature-detect `typeof kino.image === "object"`;
    show the card without a picture on any error. The kit has no codec (`kit_unsupported` unless the bytes are already a small
    JPEG/PNG; `KINO_THUMBNAIL_FIXTURE=<file>` answers a file).

<a id="visual-browser"></a>
**apiVersion 20: a browser window the person drives (`visualBrowser`, Kino 0.9.81).** When the
person has to sign in, solve a challenge or accept a site's terms, the hidden `kino.browser` cannot help: with
`"apiVersion": 20` and `"visualBrowser": true` (also `"enhancements": { "20": { "visualBrowser": true } }` at an older
`apiVersion`) the plugin calls `kino.visualBrowser.open({ url, title?, doneWhen?, collect?, userAgent?, timeoutMs? })` and
gets `{ status: "done" | "closed" | "timeout", finalUrl?, cookies?, html?, stored?, storedNames?, userAgent? }`. Full page and
the "Vincular cuenta" recipe: <https://kinotvapp.github.io/kino-plugins/en/visual-browser/>.

- **Check first**: `kino.visualBrowser?.available` (undefined on an older Kino; false on the desktop and on a device without
  a WebView). Keep another way in (a `password` setting the person pastes the cookies into). Phone and tablet; Android TV is
  experimental.
- **Only from the person's own press**: a settings `action`, a `panelAction` or a `screenEvent` after a tap or submit; anything
  else throws `forbidden`. Other errors: `bad_args`, `unavailable`, `busy` (one window in the whole app), `store_failed`.
- **Your `hosts` only**: the first `url` and every page the window goes to must be https on the default port on a declared host.
  Kino asks the person in its own sheet at every open (the sites, the cookie names, the user agent); the manifest carries one
  plain consent line.
- **Cookies**: `collect.cookies` (at most 32 names; 64 cookies and 16,384 characters back, only with `done`), `collect.html`
  (2,000,000 characters), `collect.finalUrl`. `collect.storeAs: { setting, format: "header" | "json", spill?, thenEvent? }` makes Kino write
  the cookies into your declared `password` setting (500 characters) after your call ends; you get `stored` and `storedNames`,
  never a value; `thenEvent` names a `screenEvent` Kino sends your open screen once they are written. `spill` (1 to 3 more
  declared, distinct `password` settings) takes a longer text: Kino cuts it at 500 characters over `setting` then each `spill`
  setting in order, in one save, all or nothing (`store_failed` if it does not fit); read it back with
  `[kino.config.cookieA, kino.config.cookieB, ...].join("")`, no separator, never trimming a piece.
- **localStorage** (additive inside apiVersion 20, Kino 0.9.87; an older Kino ignores it and answers no
  `localStorage`, so check the answer): `collect.localStorage` (at most 32 keys of 1 to 256 characters, no control character) returns
  `localStorage: { key: value }` for the keys the page's own `localStorage` holds, read from the page the window ends on (a declared
  host), only with `done`, at most 65,536 characters of keys and values together; a missing key is absent. Kino's sheet lists the keys.
  `storeAs` covers only cookies, so these values reach your script: keep them in `kino.storage`, never log them.
  `doneWhen.localStorage` closes the window once every named key exists.
- **`doneWhen`** `{ cookies?, localStorage?, urlMatches? }` closes the window by itself; `timeoutMs` 5,000 to 600,000; `userAgent` is `"browser"`
  or your own string (1 to 300 printable ASCII characters). The window's own `timeoutMs` is its only time bound: the opening
  call's time bound does not run while it is up, and the call has at least 10 seconds after `open` resolves. The window starts with a clean cookie jar.
- **Test**: the Node kit has no window; `validate.mjs` checks the key and prints a note, and `kino.visualBrowser.open` answers
  `unavailable` unless a test of yours gives `createKino` a `visualBrowser` option (answer `{ status: "done", localStorage: { … } }` to test `collect.localStorage`). Try the real window on a phone or a TV.

<a id="files"></a>
**apiVersion 21: files on the device (`files`, Kino 0.9.82).** A plugin that reads books, plays music or shows videos the
person already keeps on the device declares `"apiVersion": 21` and `"capabilities": [..., "files"]` (declarative: nothing to
export; a plain consent line; it may stand alone, and an enhancement may add it). The person picks a file or a folder with the
system picker; the plugin gets an opaque **handle** (`{ id, name, size, mime, kind, copied, addedAt, folder? }`), never an
address. Nothing is uploaded or sent by this capability. Full page: <https://kinotvapp.github.io/kino-plugins/en/files/>.

- **Calls.** `kino.files.pick({ kinds?, multiple?, copy? })` (handles, `[]` on cancel; `kinds` from `video`, `audio`, `book`,
  `image`, `subtitle`, `other`), `pickFolder({ kinds? })`, `list({ folder?, kinds? })`, `folders()`, `info(id)`,
  `read(id, { start?, end? })` (a `Uint8Array`, ≤ 2,000,000 bytes a call: read a big file by parts), `readText(id, range)`,
  `forget(id)` and `url(id)`, which returns `kino-file:<id>` for a stream's or an audio track's `url` (the player plays the file;
  the host rules do not apply; it cannot be cast to a Chromecast or DLNA by address).
- **A press.** `pick` and `pickFolder` only run from a settings `action`, a `panelAction` or a `screenEvent` that follows the
  person's own tap or submit (the rule of `kino.qr.scan`); anywhere else (`open`, a timer, Home, `playerEvent`) they reject with
  `not_allowed`. Everything else needs no press.
- **`copy: true`** copies the bytes into the plugin's own store (≤ 64 MB a file, 1 GB in all); the default keeps a reference that
  stops working when the person moves or deletes the file.
- **Errors** (`err.code`): `unavailable`, `not_allowed`, `busy`, `timeout` (the picker closes at 3 minutes), `invalid_request`,
  `gone` (moved, deleted or the grant lost: say so in a line and offer to pick again, no error screen), `too_large`, `denied`
  (not your handle), `quota`. Limits: 500 handles, 20 folders, 5,000 files from a folder, 50 in one pick.
- **Not synced.** A handle means nothing on another device: sync what you save *about* a file (reading place, play position)
  under its name and size, not under the handle. To draw a cover, read the bytes and give an `Image` a `data:image/png;base64,…`.
- **Kit.** `kino.files` in `sdk/run.mjs` answers from the folder named by `KINO_FILES_DIR` (default `./.kino-files`): `pick`
  hands out the files that are there, in name order.

<a id="progress"></a>
**apiVersion 22: where the person is (`progress`, Kino 0.9.83).** A plugin whose items are not videos
(a manga reader, a book reader, a podcast it plays itself) declares `"apiVersion": 22` and `"capabilities": [..., "progress"]`
(declarative: nothing to export; **no consent line, no approval**; it may stand alone, beside `screen` (`["screen", "progress"]`
is valid) or beside any capability, and the plugin stays that kind; an enhancement may add it: `enhancements["22"]`). Full page:
<https://kinotvapp.github.io/kino-plugins/en/progress/>.

- **Calls.** `kino.progress.set({ id, fraction, title?, poster?, label?, labelEn?, resume?, done?, doneAt? })` (`id` matches
  `^[A-Za-z0-9._~-]{1,128}$`, yours: a chapter, a book, a manga; `fraction` 0 to 1; resolves when Kino has taken it),
  `get(id)` (the entry, or **`null`** when there is none: always handle it), `list({ limit?, sinceMs? })` (most recently set
  first; `limit` 1..100, default 50; `sinceMs` a finite number >= 0; finished ones included with `done: true`) and `clear(id)`.
  An entry is `{ id, fraction, title?, poster?, label?, labelEn?, resume?, done, updatedAtMs }`: **every `list` entry carries its
  `id`**.
- **Kino draws nothing.** No Home row, no card, no "Continuar viendo": the plugin builds its own "keep reading" shelf from
  `list` (in `home()` or on its screen). It is kept apart from the library, the watch time, `kino.library` and `tracking`.
- **`resume` is opaque.** Any JSON value (string, number, boolean, object, array) of ≤ 1024 bytes once serialized (else
  `too_large`); Kino stores, syncs and hands it back unchanged and **never reads it**. Put the exact place there
  (`{ cap: 87, pag: 12 }`, or a screen route and its args); `fraction` is only an approximation. Keep a margin below 1024: Kino
  counts U+2028/U+2029 as 6 bytes where `JSON.stringify` writes them raw. Validate its shape when you read it back (another
  device, maybe another version of the plugin, wrote it).
- **Texts.** `title` ≤ 200 characters; `label` and `labelEn` ≤ 80 each ("Cap. 87 · hoja 12 de 40"); `poster` an https address
  under the screen `Image` rule or a `KinoImageRef` of `imageSource` (a bad poster costs only the poster). A `set` that leaves
  `title`/`poster` out keeps what was there.
- **Finished** at `done: true` or when `fraction >= doneAt` (default 0.9); it stays in `list`; a later `set` with a lower
  fraction reopens it; an identical `set` changes nothing.
- **Call it on every page turn if you like**: Kino keeps the latest per element in memory and writes at most every 2 s (and
  when the screen closes or the app goes to the background); more than 20 calls a second are coalesced, never an error. 500
  elements per plugin (the oldest by last activity dropped).
- **Per profile, synced, backed up.** Each element is the plugin's and the profile's (another plugin or profile never sees it);
  it syncs per profile between the person's linked devices both ways (the latest `set` wins) and travels in backups.
- **Jobs.** A scheduled job may call it, but **not a job that runs for a profile other than the active one** (`perProfile`):
  there it rejects with `not_allowed`, like `kino.notifications`, `kino.coins` and `kino.seed`.
- **Errors** (`err.code`): `bad_request` (a bad `id`, `fraction`, `done`, `doneAt`, text or option), `too_large` (`resume` over
  1024 bytes), `not_allowed` (capability not declared, a job for another profile, or Kino could not keep it right now).
- **Feature-detect** with `typeof kino.progress === "object"`.
- **A `home()` built from it** returns an **array of rows**, each with its own `id`, and every item needs an `id` (plus `ref`,
  `title`, `kind`):

```js
async function home() {
  const rows = [];
  if (typeof kino.progress === "object") {
    const reading = (await kino.progress.list({ limit: 15 })).filter((e) => !e.done);
    if (reading.length) rows.push({ id: "keep-reading", title: "Seguir leyendo",
      items: reading.map((e) => ({ id: e.id, ref: e.id, title: e.title || e.id, kind: "series", poster: e.poster })) });
  }
  return rows; // a KinoRow[], never a single row object
}
```

- **Kit.** `kino.progress` in the Node kit keeps the elements in memory for the run, with Kino's checks and error codes
  (`node --test sdk/test/progress.test.mjs`).

<a id="player-slot"></a>
**apiVersion 23: the player slot (`playerSlot`, Kino 0.9.83).** Up to three
small elements in the **top-right corner of the TV player** (never on a phone), on movies, series and En vivo channels; three
on screen in all across every plugin (`fixed` first, then the person's plugin order). Declare `"apiVersion": 23`,
`"capabilities": [..., "playerSlot"]` and a `slot` block (each needs the other; `playerSlot` may be the plugin's only
capability: it plays nothing, so no `resolve`/`search`; an older Kino gets it through `enhancements["23"]` with both). No new
host: an `image` is loaded by Kino from any public https address. Full page:
<https://kinotvapp.github.io/kino-plugins/en/player-slot/>.

- **`slot.elements`**: 1 to 3 `{ id, kind, mode }`; `id` matches `^[a-z][a-z0-9_-]{0,23}$`, unique; `kind` `text` | `icon` |
  `image` | `button`; `mode` `overlay` (shows with the controls; on a channel, with the channel card) or `fixed` (always
  there). The count, kinds and modes are fixed in the manifest: answers change content only.
- **`playerSlot(context)`** answers `{ items: [{ id, text } | { id, icon } | { id, image } | { id, label?, icon? }], refreshMs? }`.
  `text`: at most 2 lines (newlines split), 2,000 characters; `icon`: one of Kino's 50 icon names; `image`: https on a public
  host (no IP, `localhost` or local name); `button`: `label` ≤ 40 characters and/or `icon`. Nothing is repaired: an undeclared
  id, a wrong kind, an unknown icon or a bad image drops that item; a repeated id keeps the first valid one; items come out in
  declared order; an answer without an `items` list keeps the last good frame. `refreshMs` is clamped to 2,000..60,000 and
  counted from the end of the last call; absent = never called again.
- **Look and place (no new apiVersion).** A `text` item may carry `size` (`small`, `normal`, `large`, `xlarge`: 12, 14, 18, 24 sp),
  `weight` (`extralight`, `light`, `normal`, `medium`, `semibold`, `bold`: Inter 200..700, every line), `color` and `background`
  (`#RRGGBB` or `#RRGGBBAA`; alpha 0 on `background` draws no pill); any item may carry `left` and `top` (whole dp, clamped to
  -400..200 and -40..300). An invalid field is ignored on its own; the letters are never under half opacity, a `color` under 2:1
  contrast on an opaque pill (or on Kino's dark one) is dropped, white letters turn black on a light opaque pill. Offer them as
  ordinary `select` settings read with `kino.config.get`; a time zone is a fixed UTC offset (no daylight saving), the device's own
  by default (the player-clock example, `docs/slot-examples/player-clock`; <https://kinotvapp.github.io/kino-plugins/en/player-slot/#dress>).
- **Timing.** 5 s a call, one at a time per plugin; until the first good answer a failed call is retried every 5 s, 4 more
  times; calls never count toward "No responde" (a press does); no call while Kino is in the background.
- **`playerSlotAction({ id, context })`** runs on OK on a declared button on screen; answer `null`/`{}` or
  `{ openPanel?: true, player?: KinoPlayerAction }`. `openPanel` opens your player panel (needs a `panel` or a contributed tab;
  ignored and logged otherwise). `player` follows a panel press's rules: the plugin of the title playing keeps its fields, any
  other plugin only `seekToMs` (with approved `playerControl`: also `pause` and `speed`), through Kino's gate. A slot-only
  plugin cannot declare `playerControl` (it needs a `panel`).
- **`context`** = the panel's context plus `live`: full for your own title; the contributed one (`foreign: true`, opaque
  `ref`, `source`) for another plugin's; the **bare** one (`live`, `foreign`, `device`, `lang`, `features`, **no `kind`**)
  for an 18+ title, one no plugin owns or one Kino cannot confirm, and for an unconfirmed channel; the live panel's
  (`kind: "live"`, `channel`) for a confirmed channel. Read `live` and `lang`; treat the rest as possibly missing.
- **Live.** Up/Down still zap, so the **Menu** key reaches the buttons (a remote without Menu cannot: never make a live-only
  function depend on a button). `seekToMs`, `seekStepMs`, `speed`, `skip`, `markers`, `autoNext` are dropped; only `pause`
  survives, and only with approved `playerControl`. On a movie, Up from the progress bar reaches the first button.
- **Consent.** Only a `fixed` element asks: a red line ("Mostrará algo suyo de forma permanente en el reproductor mientras ves
  un video"), asked again by an update that adds one, never auto-approved, approved again on each device (never carried by
  sync or a backup). Overlay-only asks nothing. The person's switch "Dejar que muestre algo en el reproductor" stops the calls.
- **Look.** Kino draws everything (no `padding`, `color`, `style`, `ring`): a text on a translucent dark pill, white with a
  shadow, the first line Medium and the second Regular, tabular figures; buttons round (icon) or a pill (label). Kino's own
  type gets lighter in this release; plugin screens keep their old scale (headings still bold).
- **Kit.** `node sdk/run.mjs <folder> playerSlot [ref]`, `node sdk/run.mjs <folder> playerSlotAction <ref> <button id>`,
  with `--context '<json>'`, `--foreign <id>[:<name>]`, `--live-channel <provider>:<code>[:<name>]` and `--bare` (ref `-`
  with the last two); `node sdk/validate.mjs <folder>` checks the block and both exports and prints the red line
  (`--run playerSlot` calls it). A minimal clock (one `fixed` text, no network):

```json
{ "id": "player-clock", "name": "Reloj del reproductor", "version": "1.0.0", "apiVersion": 23, "entry": "plugin.js",
  "hosts": ["kinotvapp.github.io"], "capabilities": ["playerSlot"],
  "slot": { "elements": [{ "id": "clock", "kind": "text", "mode": "fixed" }] } }
```

```js
export async function playerSlot(context) {
  const now = new Date();
  const pad = (n) => String(n).padStart(2, "0");
  return { items: [{ id: "clock", text: pad(now.getHours()) + ":" + pad(now.getMinutes()) + "\n" + now.toDateString() }],
    refreshMs: 60000 };
}
export async function playerSlotAction() { return null; } // no button, but the capability requires the export
```

<a id="clock-live"></a>
**apiVersion 27: live by clock (`clockLive`, Kino 0.9.88).** For a live CDN that names its segments by a **media clock**
(`.../{code}/{code}_<n>.ts`, `<n>` the segment's start on the media clock in ms, growing by a repeating pattern of
durations) and is open (no DRM, no per-request signature), a `live` stream (what `resolve` returns for a channel or a `live`
item, or a channel's inline `stream`) may carry `clockLive` instead of a playlist: Kino builds the sliding HLS window itself
on its local proxy, with no plugin call while it plays and no playlist fetched from the CDN, and the player pulls each segment
straight from the CDN. Full page: <https://kinotvapp.github.io/kino-plugins/en/live-channels/#clock-live>.

- **Keep the base apiVersion.** Kino reads `clockLive` only when the plugin's **feature apiVersion** (its `apiVersion`, or the
  highest `enhancements` key that Kino applied) is 27. Never raise the base to 27 for it (every Kino before 0.9.88 would refuse
  the whole plugin): add `"enhancements": { "27": {} }` (an empty block is valid) and send a real `url` beside `clockLive` for
  an older Kino, or send `clockLive` only when `typeof kino.pluginApiVersion === "number" && kino.pluginApiVersion >= 27`
  (Kino 0.9.88; `undefined` before). **Never gate on `kino.apiVersion`**: it is 27 on Kino 0.9.88 for every plugin, and a
  plugin without the block that sends `url: ""` is refused.
- **Fields** (`KinoClockLive` in `kino.d.ts`, ranges in `contract.json` `output.clockLive`): `template` (required, ≤ 2,048
  characters, `{seg}` required, `{mc}` optional, any other `{…}` refuses), `mediaCode` (required with `{mc}`,
  `^[A-Za-z0-9._~-]{1,128}$`), `grid` (required: 1..16 whole ms of 200..60,000, e.g. `[4004, 6006]`), `anchor`
  `{ t, s, firstStep? }` (required: at epoch ms `t` the segment numbered `s` begins, at position `firstStep` of `grid`),
  `rate` (ms of media per 1,000 ms, default 1,000, 500..2,000), `window` `{ count, behind }` (2..20, default 6; 0..20, default
  3), `reanchor` `{ everySec, probeSpan }` (60..21,600, default 1,200; 0..12, default 4), `segWidth` 0..12. A wrong template,
  mediaCode, grid, anchor or host refuses the stream; the tuning knobs are clamped silently, never refusing.
- **Hosts**: every concrete segment URL is checked like a channel's `url` (a declared host, `liveStreamHosts: "any"` with
  `channels`, or `streamHosts: "any"`; never the home network).
- **Beside it**: `url` is ignored, and so are `alternatives`, `audioTracks`, `durationMs`, `skip` and `expiresInSeconds`; a
  `drm`, `signing` or `external` beside `clockLive` **refuses** the stream; `headers` and `subtitles` still apply. On a stream
  that is not live Kino ignores the field (and refuses an empty `url`). `resolve` returns the Stream itself, never
  `{ streams: [...] }`.
- **What Kino does**: before it plays, it asks the CDN for a few real segments around the clock's edge (none answers: the
  person reads that the channel is not available); it pins the edge again every `reanchor.everySec` (every 20 minutes by
  default, also without `reanchor`); it may list more segments than `window.count` so the player starts safely. The kit does
  not model `clockLive` yet (`run.mjs resolve` checks the plain `url`): keep a real `url` beside it while testing.

```js
// kino-plugin.json: "apiVersion": 6, "capabilities": ["home", "resolve", "channels"], "enhancements": { "27": {} }
export async function resolve(ref) {
  const ch = await channelInfo(ref);              // your own lookup: the code, the clock's anchor, a fallback playlist
  const clock = typeof kino.pluginApiVersion === "number" && kino.pluginApiVersion >= 27;
  if (!clock) return { url: ch.playlistUrl, mime: "application/vnd.apple.mpegurl" };
  return {
    url: "", mime: "application/vnd.apple.mpegurl",
    clockLive: {
      template: "https://cdn.example.com/live/{mc}/{mc}_{seg}.ts", mediaCode: ch.code,
      grid: [4004, 6006], anchor: { t: ch.anchorTimeMs, s: ch.anchorSegment },
    },
  };
}
```

<a id="resolve-ahead"></a>
**Getting a title ready ahead (`resolveAhead` and `prepare`, Kino 0.9.88, any apiVersion).** While the person reads one of
the plugin's title pages (after about 0.3 s there; a "Continuar viendo" card opens that page too), Kino can get what the
play button would start ready, in the background. Pick ONE of the two from the answer to section 2's question (does your
`resolve` cost the person something?). Full pages: <https://kinotvapp.github.io/kino-plugins/en/contract/#resolve-ahead> and
<https://kinotvapp.github.io/kino-plugins/en/contract/#prepare>.

- **`"resolveAhead": true`** (manifest; a hint, never a refusal: a value that is not a boolean is ignored and logged): Kino
  calls `resolve` for the movie or the episode ahead and plays that answer if the person presses play within 20 minutes (or
  until 60 s before its `expiresInSeconds`). **Only for a plugin whose `resolve` can ask the person nothing**: the person
  approved its `"fetchHosts": "any"`, its video may come from any server (an approved `"streamHosts": "any"` or the broad
  video permission), and it declares no `externalResolve` and no `browser`. Any other plugin gets nothing from the field (and
  its `prepare` is not called either). Declare it only if a `resolve` nobody plays changes nothing for the person: no play
  counted, no quota, trial or free play spent, no hidden page. Ignored beside `catalogOnly` and `browser`.
- **`export async function prepare(ref)`** (optional; Kino ignores the answer): for a plugin whose `resolve` must never run
  for titles nobody plays (a quota per account, plays counted, a trial). Kino calls it with the very `ref` `resolve` gets (a
  movie, an episode or a lone track; never a series or a channel) so it warms what `resolve` will need: sign in, refresh a
  token, open a session, keep an authorization in `kino.storage`. 15 s, in the background (never "No responde"; a fetch that
  would ask the person about a host fails instead), at most once per `ref` every 5 minutes and 6 a minute per plugin. It must
  not start or count a play, nor spend anything of the person's. Never called beside `"resolveAhead": true`, `catalogOnly` or
  `browser`, nor without the `resolve` capability.
- Neither runs for a live channel, an 18+ plugin while the 18+ code is locked, a downloaded title, or a plugin that is off or
  waiting for its settings. Kino readies the next episode near the end of the current one anyway.
- Kit: `node sdk/run.mjs . prepare <ref>` runs it and says what Kino does with it (or why it never calls it);
  `node sdk/validate.mjs .` warns about a bad `resolveAhead` and notes what both mean (it does not check the approvals).

```js
export async function prepare(ref) { await sessionToken(); }             // warm only: never count a play here
export async function resolve(ref) {
  const token = await sessionToken();                                      // already there when prepare ran
  const r = await kino.fetch("https://api.example.com/play/" + encodeURIComponent(ref), { headers: { Authorization: "Bearer " + token } });
  if (!r.ok) throw kino.error("unavailable", "play " + r.status);
  return { url: r.json().url };
}
async function sessionToken() {
  const kept = kino.storage.get("session");
  if (kept) return kept;
  const r = await kino.fetch("https://api.example.com/session", { method: "POST" });
  if (!r.ok) throw kino.error("unavailable", "session " + r.status);
  const token = r.json().token;
  kino.storage.set("session", token, { ttlMs: 20 * 60 * 1000 });
  return token;
}
```

<a id="player-panel"></a>
**The player panel (apiVersion 9, Kino 0.9.55).** `"panel": { "label", "labelEn?", "icon" | "iconFile" }` adds a
button in the player, only while a title of the plugin plays, and requires exporting `panel(context)`; optional
`panelAction(event, context)` answers presses, changes and submits, and `playerEvent(event, context)` hears
started/paused/resumed/ended/failed/copyChanged. `settingsLayout` arranges the settings form in rows, columns and
cards. Playback must never depend on any of it (older Kino refuses apiVersion 9). Full reference:
<https://kinotvapp.github.io/kino-plugins/en/player-panel/>.

**Nuvio scrapers as a link source (apiVersion 11, Kino 0.9.71, experiment).** Many Nuvio repositories hold dozens of working scrapers; a plugin can use them instead of writing its own scraper per site. Declare `"nuvio"` in `capabilities` and `"nuvioRepos": ["owner/repo"]` (1 to 4 GitHub `owner/repo` or https addresses of a Nuvio `manifest.json`; each requires the other; `kino.nuvio` refuses any repository not listed with `not_allowed`), plus `"streamHosts": "any"` because the videos come from each scraper's own hosts. Inside your functions (never at module load) call `kino.nuvio.available({ repo })` (what is offered: `id`, `name`, `types`, `languages`, `compatible`, `installed`), `kino.nuvio.use({ repo, scrapers })` (installs up to 12, 45 s each; `{ ready, failed }`), `kino.nuvio.scrapers({ repo })` (the installed ones) and `kino.nuvio.streams({ repo, type, tmdbId, season?, episode?, scrapers?, timeoutMs? })`, which answers `{ results, truncated }` with ONE entry per scraper (`{ scraper, ok: true, stream }` or `{ scraper, ok: false, code, message }`; a failing or slow scraper is never a throw). You turn those into one `Stream` (main copy + `alternatives`) in your `resolve`, deciding order, labels and what to drop. Limits: 20 calls a minute per plugin, up to 12 scrapers per call (`streams` asks 4 at a time), 60 s per scraper (`timeoutMs` 2000 to 60000), `resolve` gets 75 s. Torrent-only scrapers are never installed. The scrapers you install belong to your plugin: not listed in Instalados, removed with it. Always check `typeof kino.nuvio === "object"` first. The Node kit (`kino-plugin-sdk`, current version) knows `nuvio`: `validate.mjs` checks `nuvioRepos`, and `run.mjs` answers `kino.nuvio` from a fixture you write (`KINO_NUVIO_FIXTURE`, sample at <https://github.com/kinotvapp/kino-plugin-sdk/blob/main/fixtures/nuvio.json>), with the app's checks and limits, so you can test your own logic offline. If the person's copy of the kit says `Unknown capability: "nuvio"`, it is old: have them copy `sdk/`, `contract.json` and `kino.d.ts` again from that repository; never remove the capability to silence it. The kit has no scrapers, so tell the person the real ones are only tested by installing the plugin in Kino 0.9.71 or newer. The catalogue still comes from you (for example `kino.tmdb` and `kino.meta`). Copy the shape of the example in <https://kinotvapp.github.io/kino-plugins/en/nuvio-plugins/#example>. This is NOT the person-side Nuvio import (<https://kinotvapp.github.io/kino-plugins/en/nuvio/>): that needs no plugin at all.

**Community takedowns**: each author is responsible for their own plugin; Kino only lists community
plugins (no recommendation or promotion). A plugin that breaks the rules for plugins (a `userMessage`
asking for money, passwords or contact data, malware, a rights claim) is removed from the community
index through `community-blocklist.json` at the root of `kinotvapp/kino-plugins` (reasons `claim`,
`malware`, `broken`, `rules`, `author_request`); anyone can report one with the "Reclamo / retiro de
plugin" issue template. Installed copies stay installed, show "Retirado del índice de la comunidad."
and stop updating; a fork needs its own report. Do not build anything that infringes rights or harms
people. See
[Claims and plugin takedowns](https://kinotvapp.github.io/kino-plugins/en/claims/).

**Sending to the TV** needs nothing from the plugin; it casts best with a correct `mime` and no
`headers` (see [What people see](https://kinotvapp.github.io/kino-plugins/en/what-people-see/#cast)).

<a id="api28-36"></a>
## apiVersion 28 to 44 at a glance

Read the linked page before you use one; declare the lowest `apiVersion` you need (or use `enhancements["N"]`), because an
older Kino refuses a higher number.

| apiVersion (Kino) | What it adds | Read |
| --- | --- | --- |
| 44 (1.2.0) | needs Kino 1.2.0 or later: on screen nodes, hex colours (`background`, `border.color`; `color` on `Text`/`Icon`), gradient backgrounds, `polygon`, `rotate`, `italic` (`caps` `"drawing"`) and `screen.fonts` with `font`/`size` on `Text` (`caps` `"fonts"`); the `aiProvider` capability and its `aiAnswer(req)` export (be Kino's AI: `{ request, format: "sse", pick }`, `{ text }`, `{ retryAfterMs }` or `null`; red consent); also `enhancements["44"]` | https://kinotvapp.github.io/kino-plugins/en/screen-reference/#drawing and https://kinotvapp.github.io/kino-plugins/en/jobs-and-shared/#ai-provider |
| 44 (1.2.0) | needs Kino 1.2.0 or later: the `homeSections` capability, the manifest's `homeSections` and the `homeSection` / `homeSectionEvent` exports (phone Home only) | https://kinotvapp.github.io/kino-plugins/en/home-sections/ |
| none (1.2.0) | `metaMany` beside `meta` (`{width}` in its pictures); `from` in `trailer`'s answer; a plugin that only completes titles has no icon | https://kinotvapp.github.io/kino-plugins/en/contract/#meta-many |
| none (1.2.0) | manifest `trailerByIds: ["imdb","tmdb"]` (needs `trailer`): `trailer` also gets `{ type, ids }` for titles other plugins listed, 8 s for all asked | https://kinotvapp.github.io/kino-plugins/en/trailer/#by-ids |
| 43 (1.1.1) | a store's `storeSync` answer may carry `layout: { tabs: [{ id, title, sections: [{ id, title, items }] }] }` (6 tabs, 30 sections a tab, 50 items a section; items are entry addresses, or `stremio:` + the manifest URL) | https://kinotvapp.github.io/kino-plugins/en/plugin-stores/#layout |
| none (1.2.0) | needs Kino 1.2.0 or later: `kino.pluginVersion` / `kino.pluginRepo` (feature-detect `typeof kino.pluginVersion === "string"`); `go.installPlugin` on an installed plugin checks for its update; `go: { updateResolver: true }` (`caps` `"updateResolver"`); byte streams take `alternatives` and `reading { chunkBytes, ahead, keep }`, 3 sessions, and download (encrypted, that device only) with `download` | https://kinotvapp.github.io/kino-plugins/en/changelog/#v120 |
| none (1.1.2) | `kino.haptics.vibrate(pattern, { strength }?)` / `available`; `screen.orientation`; the `video` node honours `startAtMs` (`kino.screen.videoStartAtMs`) | https://kinotvapp.github.io/kino-plugins/en/changelog/#v112 |
| 42 (1.1.0) | the manifest's `devices`: `["phone"]`, `["tv"]`, `["desktop"]` or any mix without repeats (absent = everywhere; empty or unknown refuses the manifest); also in `enhancements["42"]`, which an older Kino ignores. On a platform left out Kino hides the plugin from the store, refuses a first install, skips it as a bundle and keeps an installed copy hidden. `node sdk/init.mjs <folder> --devices tv,phone` writes it | https://kinotvapp.github.io/kino-plugins/en/manifest/#devices |
| 41 (1.1.0) | `screen.web`: a local HTML page (canvas, WebGL, a game) the screen runs full screen and offline, no `screen` export; the page's `kino` bridge, the `web_<name>` exports, packs, rooms; 64 MB a file, 128 MB in all, WebView 124+; signs with `kino-signed-entry:v2`; always filed under the `games` category | https://kinotvapp.github.io/kino-plugins/en/games-start/, https://kinotvapp.github.io/kino-plugins/en/games/, https://kinotvapp.github.io/kino-plugins/en/games-canvas/, https://kinotvapp.github.io/kino-plugins/en/games-limits/, https://kinotvapp.github.io/kino-plugins/en/games-tools/, https://kinotvapp.github.io/kino-plugins/en/signed/#v2 |
| 40 (1.0.0) | the `trailer` capability and its `trailer(ref)` export → `{ sources: [{ url, mime?, height? }] (1 to 8), headers?, thumbnail?, durationMs?, expiresInSeconds?, title? }`; 10 s on its own lane; a failure is no button, never an error; also in `enhancements["40"]` | https://kinotvapp.github.io/kino-plugins/en/trailer/ |
| none (1.1.0) | plugin developer mode (`node sdk/dev.mjs push [--watch]`, `npm run push`); the SDK MCP server (`sdk/mcp/server.mjs`); Telegram linking on demand for `identity`/`vault` plugins (install sheet + a sheet over the plugin's open screen); Kino coins off (`kino.coins` → `disabled`, every theme free) | https://kinotvapp.github.io/kino-plugins/en/dev-mode/, https://kinotvapp.github.io/kino-plugins/en/mcp/, https://kinotvapp.github.io/kino-plugins/en/identity/#linking, https://kinotvapp.github.io/kino-plugins/en/kino-api/#coins |
| none (1.0.0) | `kino.visualBrowser.open({ hide: [css selectors] })` (≤ 32, ≤ 200 chars each), `collect.cookiePaths` (≤ 8); plugin image references (`{ source: "plugin", handle }`) in `titleCard`/`titleRail`/`titleGrid` posters, `heroCard` `image`/`logo` and `Image` `url` (give an `Image` a `fallback`); `adultsUnlocked` in the screen context and `go: { adultUnlock: true }` (`caps` `"adultUnlock"`); plugin push notices (`route.args.dest`); a pressed node shows its busy look after 150 ms and stays busy until the redrawn screen shows | https://kinotvapp.github.io/kino-plugins/en/visual-browser/#hide, https://kinotvapp.github.io/kino-plugins/en/images/#screens, https://kinotvapp.github.io/kino-plugins/en/screen-forms/#go-adult-unlock, https://kinotvapp.github.io/kino-plugins/en/push-notices/ |
| 28 (0.9.90) | `vault` (needs `identity`): `await kino.vault.get()` reads the plugin's own secret | https://kinotvapp.github.io/kino-plugins/en/vault/ |
| 29 (0.9.91) | `go.searchScreen`, `go.relinkTelegram` | https://kinotvapp.github.io/kino-plugins/en/screen-forms/#go-search-screen |
| 30 (0.9.91) | `kino.plugins.setup(repo, inputs?)`, `kino.plugins.setupStatus(repo)` (never from a job) | https://kinotvapp.github.io/kino-plugins/en/protocol/ |
| 31 (0.9.93) | federation: `consumes` with `author`, `kino.plugins.callAll` / `providers`, card `origin`; `manage` capability and bundles; `go.uninstallPlugin`; colour role `success` | https://kinotvapp.github.io/kino-plugins/en/protocol/, https://kinotvapp.github.io/kino-plugins/en/screen-forms/#go-uninstall-plugin |
| 32 (0.9.93) | `queue` capability: `kino.player.queue` (writes only from a press) and the optional `upNext` export | https://kinotvapp.github.io/kino-plugins/en/music/#queue |
| 33 (0.9.93) | `go.applyImageTheme` (the person's own yes) | https://kinotvapp.github.io/kino-plugins/en/screen-forms/#go-apply-image-theme |
| 34 (0.9.93) | `role: "resolver"` in `consumes`, `embed` in a `resolve()` answer | https://kinotvapp.github.io/kino-plugins/en/resolver/ |
| 35 (0.9.94) | `job.plugins`, `go.episode`, `go.addShortcut`, `homeWidget` + `widget()`, `go.searchHere` (`go.search` with an empty `q`), `screen.insets`, `screen.caps`, `scaffold.immersive`, `focusDetails`, `focusData.id` / `logo`, `focusSlot` `"logo"` | https://kinotvapp.github.io/kino-plugins/en/home-widget/, https://kinotvapp.github.io/kino-plugins/en/screen-immersive/, https://kinotvapp.github.io/kino-plugins/en/screen-forms/#go-episode, https://kinotvapp.github.io/kino-plugins/en/jobs-and-shared/ |
| 39 (0.9.99) | the `codec` capability and the manifest `codec` block `{ package, mimeTypes, apk?, fdroid?, downloader?, signer? }` (a companion codec app decodes audio or video Kino cannot; never alone with `desktop`) | https://kinotvapp.github.io/kino-plugins/en/codec/ |
| 38 (0.9.99) | `slot.surfaces` (`tv`, `phone`, `music`: the player slot on the phone's video and music players, every element as `overlay` there), `surface` in the slot context, `play { ref, kind, id, title, adult?, positionMs? }` in a slot press's answer | https://kinotvapp.github.io/kino-plugins/en/player-slot/#phone |
| none (0.9.99) | `stream` and `stream.door` in a screen answer (`caps` `"stream"`/`"doorStream"`), root `lifecycle` (`ready`/`show`/`hide`/`close`), `kino.ai.ask({ messages, tools, toolChoice })` with `toolCalls` (also after a press and through a door), `bundles` from any author and `bundleVersions`, the vault validated at install (24 h copy), ASS/SSA subtitles with their typesetting | https://kinotvapp.github.io/kino-plugins/en/screens/#stream, https://kinotvapp.github.io/kino-plugins/en/jobs-and-shared/#ai-tools, https://kinotvapp.github.io/kino-plugins/en/manifest/#bundles |
| none (0.9.97) | `kino.catalog.importFile` / `importStatus`, `steady: true` on a screen timer (`caps` `"steadyTimers"`) | https://kinotvapp.github.io/kino-plugins/en/catalog/#import-file, https://kinotvapp.github.io/kino-plugins/en/screens/#timers |
| 37 (0.9.96) | `kino.theme.applyFromUrl({ url, name, colors?, fit?, dim? })` / `applyFromImage({ base64, mime?, name, ... })` resolve `{ applied }` or `{ applied: false, error }` (only from a press; never in a job; feature-detect `typeof kino.theme?.applyFromUrl === "function"`) | https://kinotvapp.github.io/kino-plugins/en/screen-forms/#kino-theme |
| 37 (0.9.96) | `startAtMs` (1 to 86,400,000) in a live channel's `resolve` answer: a VOD-as-channel starts there | https://kinotvapp.github.io/kino-plugins/en/live-channels/#start-at-ms |
| none (0.9.96) | synced lyrics lines may carry `endMs` and `words: [{ ms, endMs?, text }]` (at most 120, their texts spell the line); the visual browser under an approved `"fetchHosts": "any"` reaches any public https host | https://kinotvapp.github.io/kino-plugins/en/contract/#lyrics-words, https://kinotvapp.github.io/kino-plugins/en/visual-browser/#rules |
| 36 (0.9.95) | the `video` screen node: `{ type: "video", key, source?: { channel } or { ref }, aspect? }`, at most 1 per screen, Play/Pause + Fullscreen, DRM / 18+ / `clockLive` go to the full player | https://kinotvapp.github.io/kino-plugins/en/screen-components/#video |
| none (0.9.95) | `kino.crypto.xor(data, key, opts)` and the `"sha256-ctr"` algorithm (feature-detect `typeof kino.crypto.xor === "function"`), `kino.fetch` option `connectTo` (public IPv4, https only; `kino.fetchConnectTo === true`), `kino.catalog` in a background job (older Kino: `not_allowed`) and bigger job caps for `catalogLarge` (60 s, 20 requests, 8 MB, 4 MB written), Stream subtitle `format` `ass` / `ssa` | https://kinotvapp.github.io/kino-plugins/en/kino-api/#crypto, https://kinotvapp.github.io/kino-plugins/en/kino-api/#fetch, https://kinotvapp.github.io/kino-plugins/en/jobs-and-shared/#jobs-caps |
| none (0.9.94) | `manifest.shareCatalog`, `manifest.catalogLarge` (1,000,000 items, 512 MiB), `kino.crypto` `gunzip` up to 15 MB, `timeoutsMs.upNext` | https://kinotvapp.github.io/kino-plugins/en/manifest/, https://kinotvapp.github.io/kino-plugins/en/catalog/, https://kinotvapp.github.io/kino-plugins/en/engine-limits/ |

<a id="kino-games"></a>
## Kino Games (apiVersion 41): a game inside Kino

**Kino Games** is the product name for a plugin whose `screen` has a `web` property (apiVersion 41, Kino 1.1.0): the plugin
ships a **local HTML page** (a `<canvas>`, WebGL, WebAssembly, its sprites and sounds) that Kino opens full screen and
**offline**, on the TV and on the phone. Call it "Kino Games" ("Kino Juegos" in Spanish) when you talk to the person, not
"web games". Pages: [Kino Games](https://kinotvapp.github.io/kino-plugins/en/games-start/) (can and cannot, the path),
[Your first game and the manifest](https://kinotvapp.github.io/kino-plugins/en/games/),
[Canvas and the game kit](https://kinotvapp.github.io/kino-plugins/en/games-canvas/),
[Limits, the network wall and rooms](https://kinotvapp.github.io/kino-plugins/en/games-limits/) and
[Tools and MCP servers](https://kinotvapp.github.io/kino-plugins/en/games-tools/).

**A game or a normal plugin?** Build a Kino Games game for anything drawn at the display's frame rate: action, animation,
3D, a ported engine. A list, a form, a catalog, a chat or a watch-together room is an ordinary
[screen](https://kinotvapp.github.io/kino-plugins/en/screens/) (apiVersion 14, Kino draws it with its own theme and focus).
A screen with `web` exports no `screen`/`screenEvent`.

**Scaffold it, never write it from a blank file:**

```
node sdk/init.mjs my-game --kind game --id my-game --name "My game"   # --with rigid | raycast | rigid,raycast; --devices tv | phone
cd my-game
# once: copy sdk/ (without sdk/test/) and contract.json into this folder
npm run build            # writes kino-files.json: every file of game/ (and packs/<id>/) with bytes and sha256
node sdk/validate.mjs .
```

Through the kit's MCP server: the `new-game` prompt (`idea` required, `genre` and `dimension` `2D`/`3D` optional) walks
you from the idea to `kino_push`; `kino_create_plugin` with `kind: "game"` (and `with` for the opt-in modules) scaffolds
it; `kino_contract` with `topic: "games"` (alias `screen.web`) returns `manifest.screen.web` and `kinoWeb` (every cap and
the allowed extensions). The template is
already a game (a title menu and a box that jumps): replace `game/main.js`.

**The manifest essentials** (`kino-plugin.json`):

- `"apiVersion": 41` (or more), an `entry` `.js` (it may be `export {};`), `"capabilities": ["screen"]` and `"hosts": []`.
  `"hosts": []` is allowed only while `capabilities` is exactly `["screen"]`; any other capability (`room` for rooms, `ai`
  for `plugin.js`) brings the ordinary `hosts` rules back.
- `screen.web`: `entry` (the page, e.g. `game/index.html`, an exact declared path), `orientation` (`any` | `landscape` |
  `portrait`, phones only), `offline` (`true` puts it in Kino's no-connection notice), and **either** `index`
  (`{ path: "kino-files.json", bytes, sha256 }`, written by `npm run build`) **or** inline `files`, never both; `packs`
  (downloadable chapters) is optional.
- `screen.label` at most 20 characters (also `labelEn`), `screen.icon` one of Kino's icons. The store always files it
  under `games`.
- `devices` (`["tv"]`, `["phone"]`...) needs apiVersion 42, or goes in `enhancements["42"]` for a game that stays at 41.
- **Never declare `storageLarge`** in a game: saves stop syncing.
- Run `npm run build` (or `npm run sign`, which signs `kino-signed-entry:v2` over the file list) after **any** change in
  `game/` or `packs/`. Never write sizes or hashes by hand.

**The kit** (`sdk/game/`, copied into `game/kit/`; ES modules, no dependencies, MIT; import from `./kit/index.mjs`):

| Module | What it gives |
| --- | --- |
| `sprites` | `Sheet` (`fromAtlas`, `fromGrid`, `fromFrames`, `fromImage`), `AnimPlayer`, `parseAtlas`, `gridFrames`, `imageUrl` |
| `engine` | `loop`, `fitScreen`, `input`, `overlaps`, `camera`, `parallax`, `sound`, `records`, `loadAssets` |
| `world` / `physics` | `world`, `box`, `circle`, `fromHitbox`, `tiles`; `physics`, `controller` (arcade physics) |
| `perspective` | `camera3d`, `billboards`, `groundPlane`, `iso`, `depthSort` |
| `motion` / `scenes` / `fx` | `tweens`, `timers`, `easings`; `scenes`; `cameraFx`, `particles` |
| `text` / `ui` / `dialogue` / `skin` | `bitmapFont`, `drawText`, `measure`, `t`, `kinoTheme`; `menu`, `button`, `toggle`, `slider`, `choice`, `textField`, `label`, `image`, `bar`, `counter`, `panel`, `dialog`, `widget`, `boxFill`; `dialogue`; `nineSlice`, `skin`, `drawable` |
| `touch` / `motion-input` | `pointers`, `joystick`, `touchButton`; `tilt`, `shake` |
| `audio` / `cutscene` | `audio` (streamed music, crossfade, volumes); `cutscene` (an `mp4`/`webm` video) |
| `packs` / `tiled` / `path` | `awaitPack`, `packProgress`, `loadPackAssets`; `loadTiled` (orthogonal `.tmj`/`.json` maps, `.tsj` tilesets; no `.tmx`); `grid`, `astar`, `smooth`, `flowField` |
| `achievements` / `debug` | `achievements`, `achievementToast`, `achievementsMenu`; `fpsMeter`, `debugOverlay` |
| opt-in, not in `index.mjs` | `./kit/rigid.mjs` (`rigidWorld`, planck.js; `--with rigid`), `./kit/postfx.mjs` (`postfx`, WebGL effects), `./kit/raycast.mjs` (`raycast`, `fromTiled`; `--with raycast`) |

The page talks to Kino through its own frozen `kino` object (`kino.device`, `kino.app`, `kino.input`, `kino.storage`,
`kino.haptics`, `kino.motion`, `kino.image`, `kino.packs`, `kino.plugins`, `kino.script`, `kino.room`); its types are
`namespace KinoWebPage` in `kino.d.ts`. Anything that needs the internet is done by `plugin.js` in a `web_<name>` export,
which the page calls with `kino.script.call(name, arg)`.

**Hard rules: what you must never generate for the page** (Kino refuses or blocks it; `node sdk/validate.mjs .` reports
most of it):

- **No network from the page**, not even to the plugin's declared hosts: no `fetch`/`XMLHttpRequest`/`WebSocket` to any
  address other than the game's own declared files, no `RTCPeerConnection`, no service workers, no remote `<img>`,
  `<script>` or CSS `@import`. **No CDN `<script>` tags**: copy every library (three.js, Phaser...) into `game/` and load
  it with relative imports or an import map. Remote pictures go through `kino.image.load`; data, through `plugin.js` and
  `kino.script`.
- **No frames, objects or embeds**: no `<iframe>`, `<frame>`, `<object>`, `<embed>` (markup with them gets a 403 and
  `createElement` of them throws), no `srcdoc`.
- **No `<link>` elements** of any `rel` (403): CSS in `<style>` or `@import url(style.css)`, fonts with `@font-face`.
- **No inline handlers** (`onclick="..."`), **no `javascript:` URLs**, **no `document.write`/`writeln`**, **no XHR
  documents** (`responseType = "document"`): use `addEventListener`, `createElement` and `DOMParser`. Clean an engine's
  exported HTML of all of these.
- **No WebAssembly threads** (`-pthread`, `SharedArrayBuffer`): build without them.
- **Back belongs to Kino** (its pause menu); stop the loop and sound on `kino.app.onPause` (the kit's `loop()` and
  `sound()` do). No Gamepad API (use `kino.input`), no `requestPointerLock` (use `kino.input.capturePointer`).
- **Rooms: never join without the person typing the code.** `kino.room.join({ words, name? })` takes no `code` (a `code`
  is refused): Kino asks the person for it in its own dialog and the page never sees it. Game room codes are 8 to 12
  digits (`open({ codeDigits })`). Rooms need the `room` capability (and so `hosts`); handle `permission_denied`.
- Every visible text through `t({ es, en })`; playable with the arrows and OK on a TV (or `"devices": ["phone"]`) and by
  touch on a phone (or `"devices": ["tv"]`).

**Caps** (`contract.json` → `manifest.screen.web`): 200 files, **64,000,000 bytes a file**, **128,000,000 bytes in all**,
paths of at most 200 characters, `kino-files.json` at most 2,000,000 bytes, the manifest at most 16 KB; packs: 32, 64 MB
each, 512 MB in all; **Android System WebView 124 or newer**; `kino.storage` 256 KiB shared with `plugin.js`, synced.
Allowed extensions: `html htm js mjs css json txt png webp jpg jpeg gif svg ogg mp3 wav m4a woff2 woff ttf otf fnt xml tmj
tsj mp4 webm wasm glb gltf bin ktx2 hdr data wad pck`.

**The engine check** (a developer plugin that exercises every canvas and kit feature on a real device, including the
network wall, which must show every line blocked):

```
cd sdk/game/check
# once: copy sdk/ (without sdk/test/) and contract.json into this folder
node make-model.mjs && npm run build && node sdk/validate.mjs . && node sdk/dev.mjs push
```

The kit's own tests: `node --test sdk/test/game-*.test.mjs`.

**Try it on the device** (Kino 1.1.0+, Ajustes ▸ Ajustes de todos los perfiles ▸ Plugins ▸ Modo desarrollador de plugins,
adb debugging): the person keeps `npm run push -- --watch` (or `node sdk/dev.mjs push --watch`) running in a terminal in
the game's folder, and the game reloads on every save; through MCP, `kino_push` does one push (no `--watch` in a tool call).
The first push of an id asks for consent on the device. Logs: `adb logcat -s KinoPlugin/<id> KinoDev`. Step by step:
<https://kinotvapp.github.io/kino-plugins/en/dev-mode/#step-by-step>.

**Art, levels and 3D models.** Kino ships no art. For sprites use Aseprite/TexturePacker atlases (`Sheet.fromAtlas`) or
grid PNGs from Piskel/LibreSprite (`Sheet.fromGrid`); for levels, Tiled maps saved as orthogonal `.tmj`; for 3D, glTF
(`.glb`) loaded with three.js's `GLTFLoader` copied into `game/lib/`. The recommended MCP servers (Piskel MCP's
`export_atlas`, TiledMCP or the lite `tiled-mcp`, a three.js docs server and a Sketchfab model search), how to install them
and how their output plugs into the kit are on
[Tools and MCP servers](https://kinotvapp.github.io/kino-plugins/en/games-tools/). Check every third-party asset's licence
before it ships inside the game and credit it in a `CREDITS.md`.

## 5. Checklist before publishing

- [ ] `node sdk/validate.mjs .` exits 0, and `node sdk/validate.mjs . --run <fn> …` passes for every
      declared capability.
- [ ] `node --test test/plugin.test.mjs` passes offline from recorded fixtures.
- [ ] Every host the code, the stream, its segments, subtitles and redirects touch is in `hosts`,
      with the bare domain next to its `*.` form.
- [ ] No missing global (`setTimeout`, `fetch`, `Buffer`, `process`, `require`, `crypto`, `Intl`…)
      in `plugin.js`; no `import`.
- [ ] No `throw` before the first `await` in any async function.
- [ ] Every declared capability is an exported async function (except `download`/`drm`); nothing
      exported that the manifest does not declare is ever called.
- [ ] `id`s are stable and match the pattern; `ref`s keep working when replayed later.
- [ ] User-facing text in Spanish (Bogotá, tuteo), and texts built at run time in `kino.lang`'s
      language (it may be `"en-US"` from Kino 0.9.54); no secrets in the repository.
- [ ] `version` raised; `apiVersion` is the lowest that works (6 only for an apiVersion 6 feature:
      it needs Kino 0.9.50+; 7 only for `tracking` or `segments`: it needs Kino 0.9.51+; 8 only for
      `music`/`podcast` items or `details`: it needs Kino 0.9.54+; 10 only for the `playlists`
      capability: it needs Kino 0.9.65+; 11 only for the `externalResolve` capability (Kino 0.9.66+) or the `nuvio` capability (Kino 0.9.71+);
      12 only for `syncProvider`, the `sync` block or a `link`/`help` setting: it needs Kino 0.9.74+;
      13 only for `socket`, `byteSource`, `storageLarge`, `catalog`, `qrScan`, `imageSource` or a `qr` setting:
      Kino 0.9.74+; 14 only for screens and their capabilities (Kino 0.9.74+); 15 only for `identity`, `notifications`
      or `pluginStore` (Kino 0.9.77+); 16 only for `coins` (Kino 0.9.78+); 17 and 18 only for what section 2 lists for them:
      Kino 0.9.81+; 21 only for `files`: Kino 0.9.82+; 22 only for `progress`: Kino 0.9.83+, or `enhancements["22"]`;
      23 only for `playerSlot`: Kino 0.9.83+, or `enhancements["23"]`; 24 to 26: Kino 0.9.85, 0.9.86 and 0.9.87; 27 only for
      `clockLive`: Kino 0.9.88+, better through `enhancements["27"]`).
      A plugin that uses `kino.nuvio` declares `nuvioRepos`, `"streamHosts": "any"` and checks
      `typeof kino.nuvio === "object"`.
- [ ] A plugin with no video of its own declares `"catalogOnly": true` and still exports a `resolve`
      that throws `not_found` (for Kino 0.9.53 and older).
- [ ] Audio: every audio item has `kind` `"music"` or `"podcast"` and `"apiVersion": 8`; with
      `episodes` declared, `episodes(ref)` answers every audio ref, even a single track.
- [ ] Playlists: if you export any of `playlists`, `playlistItems`, `playlistCreate`,
      `playlistAddItem`, `playlistRemoveItem` or `playlistReorder`, declare the `playlists`
      capability and `"apiVersion": 10`; export only the functions your service actually supports --
      none is required.
- [ ] External resolver: a plugin that hands a title to another app declares `"apiVersion": 11` and the
      `externalResolve` capability (nothing to export), optionally `externalResolver` (`{ package, apk?, fdroid?, downloader? }`) in the
      manifest, and `resolve()` (or one `alternatives` entry) answers `{ external: { protocol, ref, resolver? } }` with no
      `url`; the plugin does not promise an app is installed, keeps a fallback copy when it can, and never uses `external`
      when it can produce the URL itself. Its `hosts` list only what the plugin's own code fetches, not what the resolver
      app reaches.
- [ ] Sync provider: `"apiVersion": 12`, `syncProvider` declared, `syncPull` and `syncPush` exported with one
      object argument, the blob stored and returned byte for byte, `conflict` thrown when the remote moved,
      `sync.maxBlobBytes` ≤ 4194304, `keySecret` (required) a long random token in a `password` setting with no
      `default`, `provision` lists what a second device needs, no token in any error/status/log, offline tests
      with a 4 MiB blob both ways, and the person was told in plain Spanish who can read the data.
- [ ] apiVersion 13 (Kino 0.9.74): `byteSource` exports `read` and answers exactly the range asked as base64,
      with no JavaScript loop over the bytes; `imageSource` exports `image` and puts no secret in a handle;
      `kino.ws` only to declared hosts, every socket closed; `kino.qr.scan` only from an `action`/`panelAction`;
      `storageLarge` and `kino.catalog` hold nothing that must survive a restore; a `"sync": false` password is a
      one-device value (in `sync.provision` only as a one-shot secret the plugin clears once used, never as
      `keySecret`) and a `"sync": false` text is not in `sync.provision`; `run.mjs . read` and a Node test
      (`askRead`) cover `read`, `run.mjs . image` covers `image`; every `kino.crypto` byte operation you use is
      feature-detected (they depend on the Kino version, not on the manifest).
- [ ] apiVersion 14 / screens: `node sdk/run.mjs . screen` and `node sdk/run.mjs --device tv . screen` print the tree
      with nothing dropped; every screen's `AppBar` has `mergeWithKinoBar: true` and `dense: true` and a `leading` that is a real
      exit (`{ close: true }` on the front page); every event name the tree uses is handled in `screenEvent`; no state kept in module
      variables; a node the TV must stop on to read has `canRequestFocus`; below apiVersion 14 the screen and its
      capabilities come through `enhancements` and `validate.mjs` reports no dropped block; nothing secret in
      `kino.shared`, a room message or an AI prompt; the AI reply and `kino.shared.get` values are validated.
- [ ] apiVersion 15 / a store: `node sdk/validate.mjs .` shows the consent lines and no problem; `node sdk/run.mjs . storeSync`
      prints entries with nothing reported as `[dropped by Kino]` (every entry has a valid `address`, `id` and `name`);
      a live store exports `storeSync`, `storeList` and `storeSearch`; the list is complete (`full: true`) or the change is
      right (`removed`); `state` is small; no secret in an entry; the store never claims to install or approve anything.
- [ ] apiVersion 15 / `identity`, `notifications`: the plugin works with them switched off or refused (`permission_denied`); no
      token logged or shown; a notice's `id` groups events, its `go` points to the plugin's own screen.
- [ ] apiVersion 16 / `coins`: feature-detected (`typeof kino.coins === "object"`); on `disabled` nothing about kinos shows
      (from Kino 1.1.0 coins are off and every call answers `disabled`);
      `give` only after the person's tap; the screen works when the call answers `not_available`.
- [ ] apiVersion 17: `kino.library.stats`, `perProfile`, `pages`, `hero`, `share`, `enableJob` and `go.search` `scope` used
      only with `"apiVersion": 17` or more; `share` hidden on a TV; a `perProfile` job has `runOn: "any"` and no `enabledBy`, and
      catches `not_allowed` from `kino.notifications`/`kino.coins`/`kino.seed`.
- [ ] apiVersion 18 / `appThemes`: `node sdk/validate.mjs .` prints no theme warning you did not expect (phone and TV); the
      background is dark and every text, accent and focus pair reads; ids are final; `name` has `es` and `en`; `adjustable`
      offers swatches; a `price` carries the author's real `payTo` and the plugin does not declare `coins` just to sell; a
      themes-only plugin has `"categories": ["themes"]`, no capabilities (or only `screen`) and `"hosts": []`; a screen that
      turns the theme on reads `activeTheme` and sends `go.useTheme` only from a tap.
- [ ] apiVersion 20 / provider: `provides` at the top level with `"apiVersion": 20` or in `enhancements["20"]`; one export
      `proto_<door>_<name>` per call and stream, spelled exactly (`node sdk/validate.mjs .` fails a missing one); every answer
      matches `out` (a stream answers `{ items, cursor }`, the cursor small JSON); nothing private in answers or thrown
      messages; a short `summary`; the door documented in the README; a published door only grows (new calls, optional
      fields); each call tried with `node sdk/run.mjs . proto <door>.<call> '<json>'` (and a bad argument), each stream with
      `proto <door>.<stream>` and again from the cursor it printed. Provides-only: no capability, no setting, no
      `providesOnly` field, `everySeconds` within 30..86,400.
- [ ] apiVersion 20 / consumer: `consumes` with the provider's exact `repo` and `door` and only the names used (checked by
      hand: the kit ignores `repo`); the same repo in `recommends` (no `!` from validate about it); `hosts` `[]` for a
      screen-only consumer (or only real hosts its own `kino.fetch` reaches), never `example.com` (no `!` about a placeholder host); `test/provider` replaced by a copy of the
      real provider; an install view with `go.installPlugin` while `installed[repo] !== true`, and a
      sentence for `provider_missing` while it is `true`; every `kino.plugins.call` in `try`/`catch` with ES + EN messages; no
      call from a `job`; a `protocol` handler that tolerates repeated items (tried with `--cursor`); the screen drawn with
      `installed` `true` and `false`, `--lang en` and `--device tv` with no `dropped` line; tried with
      `node sdk/run.mjs --provider …` and in Kino 0.9.81+ with the provider installed, switched off and removed.
- [ ] Sharing (every plugin, recommended): a «Compartir» button in the plugin's screen (a title page with the title and/or the
      bar, text only) that opens a sheet with an editable text and an «Adjuntar el título» switch and calls
      `kino.plugins.call("social", "share", …)`; `consumes` `social` → `kinotvapp/kino-social` door `wall` call `share` and the
      same repo in `recommends`; `provider_missing` answered with `go.installPlugin` (or a sentence when it is installed but
      off); no `kino.plugins` → a toast; the person told the post waits in Kino Social as a draft (nothing published on their
      behalf); ES + EN texts. From Kino 0.9.84, `openFrom.routes` declared for the routes a card may open, and each such route
      checks its `route.args`.
- [ ] apiVersion 22 / `progress`: `"apiVersion": 22` or `enhancements["22"]`; `typeof kino.progress === "object"` checked;
      the exact place in `resume` (well under 1024 bytes); `get` answering `null` handled; the plugin's own "keep reading" row
      built from `list()` (Kino draws none) inside a `home()` that returns an array of rows with `id`s and items with `id`s;
      every call in `try`/`catch`. `Image` `headers` only on pictures whose hosts (and the Referer's) are in `hosts`.
- [ ] apiVersion 23 / `playerSlot`: the capability and the `slot` block together; both `playerSlot` and `playerSlotAction`
      exported; answers use declared ids and their kinds; `refreshMs` 2,000..60,000 (60,000 for a clock in minutes); code copes
      with a context without `kind`; no live-only function behind a button; `node sdk/run.mjs . playerSlot` and
      `node sdk/validate.mjs .` pass.
- [ ] Kino 0.9.88 / `resolveAhead` and `prepare`: the section 2 question answered. A `resolve` that counts a play or spends a
      quota, a trial or a free play has no `resolveAhead` (it exports `prepare`, which spends nothing); `resolveAhead` only on a
      plugin with `"fetchHosts": "any"` and `"streamHosts": "any"`; `node sdk/run.mjs . prepare <ref>` prints no warning; neither
      beside `catalogOnly` or `browser`.
- [ ] apiVersion 27 / `clockLive`: the base `apiVersion` kept with `"enhancements": { "27": {} }`; a real `url` sent where
      `kino.pluginApiVersion` is not ≥ 27; no `drm`, `signing` or `external` beside it; the template's host declared (or
      `liveStreamHosts: "any"`); tried in Kino 0.9.88 (the kit does not model it).
- [ ] Screen pictures over http only behind `kino.screen.httpImages === true` (an https one, or none, otherwise), and no
      `headers` expected on them.
- [ ] `sdk/test/` is not in the plugin's repository (the kit's own suite).
- [ ] No helper exported under the name `details` unless it is the real `details` export (reserved
      from apiVersion 8).
- [ ] `kino.meta`, `kino.tmdb` and the `captureAll` options are used only behind their feature checks
      (`typeof kino.meta === "function"`, `typeof kino.tmdb === "function"`,
      `kino.browser.captureAll === true`); no TMDB key in the code.
- [ ] No `"debug": true` in the manifest unless the person asked for it (every plugin has a
      "Modo debug" switch in Kino's Ajustes; `true` only turns it on by default for everyone). If `telemetry` is declared, the person agreed and
      the logs hold codes and counts only.
- [ ] Every `userMessage` passes the rules (Spanish, ≤ 160, no URL/digits/money/credentials/contact)
      and `run.mjs` shows it; 18+ content carries `adult: true`.
- [ ] `"entry"` and `"icon"` have **no leading `./`** (`"plugin.js"`).
- [ ] If `"browser": true`: every server that works with `kino.fetch` uses it; `kino.browser.capture`
      is only called from `resolve`; nothing tries to solve, click or bypass a captcha or bot check;
      `blocked`/`timeout`/`busy`/`browser_unavailable` move on to the next server or end cleanly; the
      captured `headers` are returned with the Stream; several servers are labelled lazy copies.
- [ ] If signed: `"apiVersion": 5`, `signature` present, `node sdk/validate.mjs . --repo owner/repo`
      verified it after the last edit, `*.pem` in `.gitignore`, no `.pem` tracked, the person knows to
      back the key up.
- [ ] Public repository, manifest at the root, topic `kino-plugin` on THAT repository (mandatory: without it the
      app never finds the plugin), not a fork. Manifest `description` written (the card shows it);
      the GitHub About description is optional and not read by the app.
- [ ] The person installed it in Kino and it searched, listed episodes or tracks and played.

## 6. Being discovered ("De la comunidad")

**From Kino 0.9.77 (apiVersion 15)** the app no longer searches GitHub by itself: the community
list comes from the built-in store, Kino Plugins (a `pluginStore` plugin), which reads an index built every day from the
repositories with the `kino-plugin` topic plus what changed since. The rules below are still what gets a plugin into that list.
People see it in the store view's "De la comunidad" tab (the old "Buscar en GitHub" tab is gone), beside "De Kino" and
"Instalados". There is one plugin per `id` across stores.
Anyone can also publish a store of their own (see apiVersion 15 above).

Kino lists community plugins itself; nobody approves them. The step-by-step for the person, with
exact clicks and how to check it, is [Get listed in Kino](https://kinotvapp.github.io/kino-plugins/en/listed/).
Every rule, as the app applies it (full detail:
[Publishing › Get found](https://kinotvapp.github.io/kino-plugins/en/publish/#get-found)):

1. Public GitHub repository at `https://github.com/<owner>/<repo>` (owner `^[A-Za-z0-9][A-Za-z0-9-]{0,38}$`,
   repo `^[A-Za-z0-9._-]{1,100}$`), **not a fork** (use the template's "Use this template").
2. Topic exactly `kino-plugin`, **mandatory**, on the repository that holds `kino-plugin.json`
   (`gh repo edit owner/repo --add-topic kino-plugin`). Verify:
   `curl -s https://api.github.com/repos/owner/repo | tr -d ' \n' | grep -o '"topics":\[[^]]*\]'` must list it. The card shows the
   manifest `description`; the GitHub About description is optional and does not affect discovery.
3. `kino-plugin.json` at the repository **root on the default branch**
   (`https://raw.githubusercontent.com/<owner>/<repo>/HEAD/kino-plugin.json`), at most 16 KB, valid
   by the installer's rules, `apiVersion` not above the person's Kino (17 to 20 from Kino 0.9.81;
   16 from Kino 0.9.78; 15 on 0.9.77; 14 on 0.9.74 to 0.9.76, 11 on 0.9.66 to 0.9.73, 10 on 0.9.65, 9 on 0.9.55 to 0.9.64, 8 on 0.9.54, 7 on 0.9.51 to 0.9.53, 6 on 0.9.50, 5 on 0.9.45 to 0.9.49; a signed plugin needs Kino 0.9.45+), and not
   `"discoverable": false`.
4. An `id` of your own: never a recommended plugin's id from another repo (today `internet-archive`,
   `own-server`), never the template's `archive-org`; the same id installed from
   another repo hides it on that device.
5. Order and reach. **From Kino 0.9.54** the app reads one page of 100 results at a time
   (`https://api.github.com/search/repositories?q=topic:kino-plugin+fork:false&sort=stars&order=desc&per_page=100`,
   or `sort=updated`), in the order the person picks ("Populares", most stars, the default; or
   "Recientes", most recently updated); "Cargar más" reads the next 100 (up to GitHub's 1,000), and
   "Buscar en GitHub" adds the typed words matched against the repository's name and description
   (`in:name,description`), so a plugin with no stars is found too. **Kino 0.9.53 and older** make one
   request with `per_page=50` sorted by stars, keep the first 30 well-formed results, then drop the
   ones whose manifest fails (they still used a slot): below the top 30 a plugin is not listed there.
6. Timing: each device searches when its plugins screen opens and its copy is older than 12 hours,
   or on "Actualizar" (never twice within 60 s); 403/429 means waiting `Retry-After` /
   `X-RateLimit-Reset` / 15 min (1 min to 24 h). GitHub indexes new topics on its own schedule;
   raw files are cached about 5 minutes.
7. If GitHub cannot answer, a backup list published by the Kino team is used; it is rebuilt from the
   same search, so nothing needs requesting. A repository in `community-blocklist.json` (a claim was
   upheld) never shows, in either list. From Kino 0.9.77 the list is refreshed with every store sync.
8. Nothing installs by itself: the person always sees the consent sheet ("Es de la comunidad…").
9. Where to look in the app (before Kino 0.9.77, apiVersion 15): Plugins (phone: menu ☰ → Plugins; TV: Ajustes → Plugins), the "De la
   comunidad" tab, beside "Recomendados" ("Plugins de la comunidad — Kino no los revisa ni responde por
   su contenido.") with its "Actualizar" button (from Kino 0.9.54 also "Populares"/"Recientes",
   "Cargar más" and "Buscar en GitHub"); also the first-run "Elige tus fuentes", which has the same
   tabs. On the web: <https://github.com/topics/kino-plugin>.

To debug "it does not appear": open the search URL in a browser and find the repo in `items`; open
the raw manifest URL; run `node sdk/validate.mjs .`; check the id; tap "Actualizar" after 60 s.

## 7. Common mistakes

- A screen with two bars (no `mergeWithKinoBar: true` + `dense: true` on its `AppBar`), the booleans on only some screens, or a
  merged bar whose `leading` is not a real exit (`{ close: true }` on the front page, a back elsewhere).
- Treating a screen opened from Kino's Home as if it always had a route: `route.name` is `"main"` there, your front page; and
  giving a Home row item a route instead of `open: { screen: { args } }`, so Back has no front page to return to (push the
  detail from the `open` answer).
- A reader that measures bytes or sizes pictures by hand instead of `Image` `fit: "width"`, a scroll with `zoom` and `onScroll`, and
  `pages` with `reverse`/`progress`; a spinner where a `Skeleton` keeps the layout; thirty chips where a bottom sheet with a
  search field fits; a screen that goes past its 600 nodes.
- `kino.progress`: waiting for Kino to show a "keep reading" row (it draws none: build it from `list()`); reading
  `here.resume` without checking that `get` did not answer `null`; putting the page's content in `resume` (≤ 1024 bytes, else
  `too_large`); expecting it to work in a `perProfile` job run for another profile (`not_allowed`); a `home()` that returns one
  row object instead of an array, a row or an item without `id`.
- `playerSlot`: a `slot` block without the capability (or the reverse); leaving out `playerSlotAction` because there is no
  button; answering an id that is not declared, or a kind other than the element's (dropped, never repaired); a fourth
  element; reading `context.kind` without checking it (the bare context has none); a `refreshMs` below 2,000 expecting faster
  updates; expecting it on a phone; relying on a live button reachable only with Menu; expecting `seekToMs` to work on a
  channel.
- `Image` `headers` on a picture whose host is not in `hosts` (they are not sent, the site answers 403), a `Referer` on an
  undeclared host (left out), other header names (dropped), or `headers` on an http picture (never sent).
- An http picture on a screen without checking `kino.screen.httpImages` (Kino 0.9.87 and older drop it: no logo).
- `clockLive`: declaring `"apiVersion": 27` for it (every older Kino refuses the plugin: use `enhancements["27"]`); gating on
  `kino.apiVersion` instead of `kino.pluginApiVersion` (an `"apiVersion": 6` plugin without the block sends `url: ""` and is
  refused); a `drm`, `signing` or `external` beside it (refused); returning `{ streams: [...] }` from `resolve` (return the
  Stream itself); expecting the kit to play it.
- `resolveAhead` on a plugin whose `resolve` counts a play or spends a quota (every title page the person opens spends it);
  expecting it to do anything without an approved `"fetchHosts": "any"` and video from any server (Kino resolves nothing
  ahead, and does not call `prepare` either); a `prepare` that starts or counts a play, or does the whole `resolve` (its answer
  is ignored).

- Declaring `*.site.com` only, then failing on `site.com` (or the reverse after a redirect).
- A CDN, a subtitle host or a license server missing from `hosts`: playback stops with an error.
- Using `fetch`, `setTimeout` or `Buffer` because the Node kit ran fine.
- Writing `plugin.js` with an `import`/`require` of a second local file: Kino only loads `entry`,
  there is nothing for it to resolve on-device. Bundle to one file first (section 3, step 3).
- Validating arguments with `throw` before the first `await` in a helper wrapped in `try`/`catch`.
- Returning ids with `/`, `:` or spaces (dropped), or ids that change between calls (the library
  loses the title).
- Returning `next` or a row `ref` without declaring and exporting `browse` (they are dropped).
- Putting expiring links in `ref` instead of resolving them fresh in `resolve`.
- Network calls at the top level of the module (install fails).
- Forgetting to raise `version`, so the fix never reaches anyone.
- Writing `"entry": "./plugin.js"` (or `"icon": "./icon.png"`): refused by Kino 0.9.45 and older.
- Signing, then editing `plugin.js` or `version` without signing again; committing the `.pem`; making
  a new key for an already published plugin (everyone must reinstall).
- Declaring `apiVersion` 2 or 3 without needing it (older Kino builds cannot install it); declaring
  6 for nothing (Kino 0.9.49 and older refuse it).
- Publishing with `"debug": true` without being asked (it turns error panels on by default for everyone).
- Calling `kino.fetch`, `kino.storage` or a private-key handle from `sign()`, or putting a
  `kino.secret()` marker in `signContext`.
- A `userMessage` with a URL, a phone number, "WhatsApp", "paga"/"recarga" or the person's own input:
  dropped silently at best, the plugin removed at worst.
- A `status` or `action` setting without exporting `settingsStatus` / `action`; `"section"` without
  exporting `section` (install fails).
- `kino.html.select` "failing" under Node: it only exists in the app; test that part in Kino.
- Forking the template: forks never appear in "De la comunidad".
- Keeping the template's `"id": "archive-org"`: install refused ("Ya hay un plugin con ese id") and
  hidden from the community list wherever the Internet Archive plugin is installed.
- English or voseo in what the person reads.
- Copying a browser's `Accept-Encoding` or `Host` header and expecting it to be sent.
- Pasting a secret into `kino-plugin.json` or `plugin.js` instead of sealing it (author keys) or
  asking for it in a `password` setting (the person's credentials); committing `.kino-secrets.json`.
- A sync provider that decodes, re-encodes or trims the blob, keeps extra copies of it (memory), puts the
  token in an error or status text, uses a password a person picks as `keySecret`, or promises the plugin
  "cannot read" the data (with `keySecret`, always required, it can).
- `setSettings` on a `url` setting (or a `password` below apiVersion 13), or a `link` whose `confirm` is the answering action or an
  action with its own `confirm` question: refused whole.
- Keeping screen state in a module variable (it is gone when the runtime closes), fetching inside `screen()` instead of the
  `open` event, or naming a node's event `open`.
- Free values in a screen tree (`"padding": 10`, `"color": "#FF0000"`, `"width": 300`): off-scale values are dropped; use the
  spacing and size scales and the colour roles. A node invalid in one size class is dropped whole.
- Sending a person-only `go` (`url`, `copy`, `titleByIds`, `liveChannel`, `syncProvider`, `useTheme`, `setExperience`, `installPlugin`) or
  `share`/`enableJob` from `open`, a timer, a change or an `onClose`, or more than 5 s after the tap: dropped.
- A TV screen where a status card cannot be reached with the remote (no `canRequestFocus`), or a `share` button shown on a TV.
- A theme with a light background, grey text on a grey surface or an accent that does not stand out: Kino drops those tokens
  and the theme looks like Kino's. Run `validate.mjs` and read its warnings for the phone and the TV.
- `background.image`, an unknown token (`colors.primary`), a number given as a string, or a theme `id` with capitals: the whole
  manifest is refused.
- Declaring `coins` to sell a theme (not needed: Kino sells it), a `price` without `payTo` or with someone else's account, or
  promising the person a theme "unlocks" anything beyond the look.
- Changing the light/full experience or the theme without the person's tap (`go.useTheme` from `open`), or expecting
  `go.useTheme` to turn on another plugin's theme: refused.
- Confusing the apiVersion 6 `theme` (your own pages' colours) with `appThemes` (the whole app).
- Plugin protocol: calling another plugin's exports, `import`ing its code or fetching its hosts instead of using
  `kino.plugins.call` through a declared `consumes` entry; declaring `provides`/`consumes` as capabilities; naming exports
  `proto_movies_by_id` or `movies_byId` instead of exactly `proto_<door>_<name>`; an alias, door or call name with `_` or
  `-`; a `repo` given as a URL or with `@ref`; forgetting `recommends`, so `installed` never arrives and the install gate
  cannot work; drawing the game (or anything interactive) while the provider is missing, or sending `go.installPlugin` from
  `open` or a timer; one button that "installs everything"; sending a number as a string (`"1990"`: `bad_input`, never
  coerced); calling `kino.plugins.call` from a `job`; retrying `rate_limited` in a loop; assuming stream items never repeat;
  passing a token or the person's private input as an argument; a provider that returns a sealed secret or throws messages
  with private data; a top-level `provides` below apiVersion 20 (refused: use `enhancements["20"]`); removing or renaming a
  published call.
- Plugin protocol, kit and manifest: a screen-only consumer with a placeholder (`example.com`, a `.invalid` name) or an
  invented host instead of `"hosts": []` (a lie on the consent sheet); `"hosts": []` in a consumer that also declares another
  capability (refused: it needs a real host); declaring `image.tmdb.org` only to draw posters (not needed); trusting the scaffold's stand-in `test/provider`
  as if it were the real provider; writing `"providesOnly": true` (no such field: it is derived); a declared call whose
  `proto_` export is missing or misspelled (validate fails it; Kino would answer `provider_failed`); `everySeconds` below 30
  (clamped); a cursor that carries the items (the answer passes 64 KB: `bad_output`); running `screenEvent` in the kit
  without `--context '{"installed":{…:true}}'`, so the gated consumer answers nothing and looks broken; trusting the kit to
  check `repo` (it serves the first provider with the door); treating `installed === true` as "the provider works" (it is
  also `true` when the provider is off).
- Screen trees that look right and draw nothing: `SingleChildScrollView` with `child` instead of `children` (an empty
  scroll, no warning); `appBar: { title }` without `"type": "AppBar"` (the bar is dropped); `FilledButton` (unknown: use
  `ElevatedButton`/`TextButton` with `labelText`/`labelTextEn` and `onPressed`); a `Text` with `text: ""`. Read stderr: a
  `dropped` line never changes the exit code.
- Copying `sdk/test/` into the plugin (more than 60 files nobody needs) and then running a bare `node --test`.
