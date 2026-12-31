# The manifest

`kino-plugin.json`, at most 16 KB:

```json
{
  "id": "archive-org",
  "name": "Internet Archive",
  "version": "1.0.0",
  "apiVersion": 1,
  "entry": "plugin.js",
  "description": "Películas de dominio público y televisión clásica de archive.org",
  "author": "kinotvapp",
  "homepage": "https://github.com/kinotvapp/kino-plugin-archive",
  "hosts": ["archive.org", "*.archive.org"],
  "capabilities": ["search", "home", "browse", "episodes", "resolve"],
  "color": "#E0A030",
  "icon": "icon.png"
}
```

If a rule below is broken, Kino refuses to install the plugin and shows a message in Spanish that
names the field.

| Field | Rule |
| --- | --- |
| `id` | Required. `^[a-z0-9][a-z0-9-]{1,39}$` (2 to 40 lowercase letters, digits or hyphens, not starting with a hyphen). Not one of `live`, `local`, `unknown`, `plugin`, `own`, `subtitle-keys`, `subtitle-prefs`, `kino`, `kino-user` (Kino's own names; older versions reserve a few more: if one says "El id … está reservado por Kino", pick another). It is the plugin's identity: never change it once people have installed it. |
| `name` | Required. 1 to 40 characters. |
| `version` | Required. `MAJOR.MINOR.PATCH` and nothing else (no `-beta`, no `+build`), each number up to 6 digits and without leading zeros. |
| `apiVersion` | Required. `1` to `44` (`44` (Kino 1.2.0: an older Kino refuses it) adds the [`aiProvider`](jobs-and-shared.md#ai-provider) capability (a plugin that can be Kino's AI), the [`homeSections`](home-sections.md) capability (sections and covers on the phone's Home), the [Drawing](screen-reference.md#drawing) properties of plugin screens (hex and gradient colours, `polygon`, `rotate`, `italic`) and [`screen.fonts`](screen-reference.md#own-font) (also in `enhancements["44"]`); `43` (Kino 1.1.1) adds the `layout` of a store's `storeSync` answer (tabs and sections; no manifest change, see [Plugin stores](plugin-stores.md#layout)); `42` (Kino 1.1.0) adds [`devices`](#devices) (the platforms your plugin appears on; also in `enhancements["42"]`); `41` (Kino 1.1.0) adds `screen.web`, a local HTML page the screen runs full screen and offline, with no `screen` export ([Kino Games](games.md)); `40` (Kino 1.0.0) adds the [`trailer`](trailer.md) capability (a trailer for the title's page; also in `enhancements["40"]`); `39` (Kino 0.9.99) adds the [`codec`](codec.md) capability and its [manifest block](#codec) (a companion codec app and the MIME types it decodes); `38` (Kino 0.9.99) adds [`slot.surfaces`, `surface` in the slot context and `play` in a slot press's answer](player-slot.md#phone) (the player slot also on the phone's video and music players, and a press that plays a title of yours); `37` (Kino 0.9.96) adds [`kino.theme.applyFromUrl` and `applyFromImage`](screen-forms.md#kino-theme) (set an image as the person's Kino theme from a press, behind Kino's own sheet, and learn the answer) and [`startAtMs`](live-channels.md#start-at-ms) on a live channel's stream; `36` (Kino 0.9.95) adds the [`video` node](screen-components.md#video) (an embedded player for your own live channel or title: declare `36`); `35` (Kino 0.9.94) adds the [`homeWidget`](home-widget.md) capability (the plugin feeds Kino's home-screen widget on the phone with a few titles: declare `35` or use `enhancements["35"]`) and four additive things a plugin uses at any `apiVersion` (it need not declare `35`): [`go.addShortcut`](screen-forms.md#go-add-shortcut) (Android's launcher pins a shortcut to your own plugin, from the person's own tap), a `job` that calls the doors it consumes (`kino.plugins.call`, `callAll` and `providers`), [`shareCatalog`](#share-catalog) and the new screen fields ([`scaffold.immersive`, `insets`, `caps`](screen-immersive.md#immersive), [`focusData`](screen-immersive.md#focus-details), [`go.episode`](screen-forms.md#go-episode), [`go.searchHere`](screen-forms.md#go-search)); `34` (Kino 0.9.93) adds the [`resolver` role and `embed`](protocol.md#resolver); `33` adds [`go.applyImageTheme`](screen-forms.md#go-apply-image-theme); `32` adds the `queue` capability ([`kino.player.queue`](music.md#queue) and the optional `upNext` export); `31` (Kino 0.9.93) adds [`consumes` by `author`](protocol.md#author), `kino.plugins.callAll` and `providers`, a card's `origin`, the `manage` capability ([`kino.manage`](kino-api.md#manage)), [`bundles`](#bundles), `go.uninstallPlugin` and the `success` colour; `30` (Kino 0.9.91) adds the [`setup`](#setup) block and [`kino.plugins.setup`](protocol.md#setup); `29` adds `go.searchScreen` and `go.relinkTelegram`; `28` (Kino 0.9.90) adds the [`vault`](vault.md) capability; `27` adds the [`clockLive`](live-channels.md#clock-live) field of a live stream, Kino 0.9.88: Kino builds the live window from a CDN's media clock, and a plugin that keeps a lower `apiVersion` turns it on with an empty `enhancements["27"]`; `26` adds to `appThemes` the painted [surfaces, gloss, layouts, assets, background picture and font](themes.md#level2), Kino 0.9.87; `25` lets a stream subtitle carry its own decrypted `text` instead of a `url`, Kino 0.9.86; `24` lets a stream's `drm` be a list and adds the `clearkey` type, Kino 0.9.85; `23` adds the [`playerSlot`](player-slot.md) capability and the [`slot`](#slot) block, Kino 0.9.83; `22` adds the [`progress`](progress.md) capability, Kino 0.9.83; `21` adds the [`files`](files.md) capability, Kino 0.9.82): `12`, `13` and `14` arrive together in Kino 0.9.74. A higher number than Kino supports is refused with "Este plugin necesita una versión más nueva de Kino". Declare the lowest number that has what you use, so your plugin also runs on older Kino builds: `2` for `download`, `drm`, `insecureHttp`, `"hosts": []` or `live` items; `3` for `channels`/`liveStreamHosts`; `4` for a `list` setting, `streamHosts` or `secrets`; `5` only for a [signed plugin](signed.md) (Kino 0.9.45+); `6` (Kino 0.9.50+) for anything on the [apiVersion 6 list](changelog.md#v0950): typed or larger sealed secrets, `migrate`, `scopedSearch`, request-signed streams, the settings form's `section`/`status`/`action`, `debug`, `telemetry`, `section`, `categories`, `theme`, `userMessage`, `adult` entries, channels in Home rows, `kino.crypto`'s key-pair calls, the `meta` capability, [`"browser": true`](browser.md) with `kino.browser.capture` (and `"browser": "pages"` with `kino.browser.page` too), and [labelled and lazy copies](contract.md#lazy-copies); `7` (Kino 0.9.51+) for the [`tracking`](contract.md#tracking) and [`segments`](contract.md#segments) capabilities; `8` (Kino 0.9.54+) for [`music` and `podcast` items](contract.md#music-podcasts) and the [`details`](contract.md#details) export; `9` (Kino 0.9.55+) for `section.labelEn`, the [player panel](player-panel.md#manifest), `settingsLayout` and a hand-written plugin's `fetchHosts: "any"`; `10` (Kino 0.9.65+) for the [`playlists`](contract.md#playlists) capability (still just a contract -- no plugin uses it today); `11` (Kino 0.9.66+) for the [`externalResolve`](resolver.md) capability and the manifest's [`externalResolver`](#external-resolver); `12` (Kino 0.9.74+) for the [`syncProvider`](sync-providers.md) capability, the manifest's [`sync`](#sync) block and the settings form's [`link` and `help`](settings-form.md#aids) types; `13` (Kino 0.9.74+) for the `socket` and `byteSource` capabilities ([Sockets and plugin-served bytes](bytes.md)), `storageLarge` and `catalog` ([Catalog and large storage](catalog.md)), `qrScan` and the settings form's `qr` type ([QR codes](qr.md)), `imageSource` ([Images from the plugin](images.md)); `14` (Kino 0.9.74+) for the [`screen`](screens.md) capability with its [`screen`](#screen) block, the `library`, `room` and `playerControl` capabilities ([Rooms, the library and player control](rooms.md)), `playerPanelTab` ([The player panel](player-panel.md#contributed-tab)), `schedule` with [`jobs`](#jobs), `ai` and `shared` ([Background jobs, shared results and AI](jobs-and-shared.md)), a setting's [`unlockWith`](settings-form.md#unlock-with) and [`kino.fetch`](kino-api.md#fetch)'s `maxBytes` and `stopAt` options; `15` (Kino 0.9.77) for the [`identity`](identity.md), [`notifications`](notifications.md) and [`pluginStore`](plugin-stores.md) capabilities with their [`pluginStore`](#plugin-store) block, and for `season` and `episode` in `kino.library.watched()`; `16` (Kino 0.9.78) for the [`coins`](kino-api.md#coins) capability (`kino.coins`: the person's Kino coins balance, and giving one coin for a post) and for [`kino.sync.setActive`](kino-api.md#sync-active), which is not an `apiVersion`; `17` for [`kino.library.stats`](kino-api.md#library-stats) (a month's aggregates of what the person watched, for the `library` capability; Kino 0.9.81), a job's `"perProfile"` ([Background jobs](jobs-and-shared.md)), `kino.tmdb` inside a job and 60 s and 20 requests for a job with `ai`; `18` (Kino 0.9.81) for [`appThemes`](#app-themes) (whole-app themes), `go.useTheme`, `go.setExperience` and `activeTheme` ([App themes](themes.md)); `19` (Kino 0.9.81) for the [`lyrics`](contract.md#lyrics) capability and [`go.installPlugin`](screen-forms.md#go-install-plugin); `20` (Kino 0.9.81) for the [plugin protocol](protocol.md): [`provides`](#provides), [`consumes`](#consumes) and `kino.plugins.call` (both blocks also work inside `enhancements["20"]` without raising yours), and for [`visualBrowser`](#visual-browser) and `kino.visualBrowser.open` ([a browser window the person drives](visual-browser.md)); the [`enhancements`](#enhancements) block is read by Kino 0.9.74 at any `apiVersion` (`kino.crypto`'s byte operations come with the same Kino version at any `apiVersion`; a stream's advisory `media` and its `portable` copy are read at any `apiVersion`). |
| `entry` | Required. Relative path of the JavaScript file: letters, digits, `.`, `_`, `-` and `/` only, no `..`, at most 200 characters, ends in `.js`. The file is at most 1 MB. **Write `"plugin.js"`, never `"./plugin.js"`**: Kino 0.9.45 and older refuse a leading `./` (see the warning [below](#entry-dot-slash)). |
| `signature` | Optional, from apiVersion 5: `{ "authorKey": "<64 hex>", "value": "<128 hex>" }`, written by `node sdk/seal.mjs --sign`: your signature over the entry file. Needs Kino 0.9.45+. See [Signed plugins](signed.md). Below apiVersion 5 it is ignored. <a id="signature"></a> |
| `hosts` | Required. at least 1 entry, with no upper limit from Kino 0.9.45 (only the manifest's 16 KB bounds it). Kino 0.9.44 and older refuse more than 20, so with more than 20 hosts the kit warns "Más de 20 hosts: Kino 0.9.44 o anterior rechaza este plugin; necesita Kino 0.9.45 o superior". From apiVersion 2 it may be empty, `[]`, when the plugin has a `url` setting: see [The person's own servers](#own-servers)). From apiVersion 18 it may also be empty in a plugin that only ships [`appThemes`](themes.md): it reaches nothing, and its card says it doesn't connect to the internet. From apiVersion 20 it may also be empty in a plugin that only opens doors with [`provides`](protocol.md#provides-only), and in a [screen-only consumer](protocol.md#consumer-hosts): a non-empty `consumes` and `capabilities` exactly `["screen"]` (its own `kino.fetch` is then refused unless it declares `fetchHosts: "any"` or a `url` setting; pictures from public addresses (https, and http where `kino.screen.httpImages`) need no host; with no setting at all its card says it doesn't connect to the internet). Never a placeholder such as `example.com`: `sdk/validate.mjs` warns on one. Each a lowercase DNS name (`archive.org`), `*.` plus a DNS name (`*.archive.org`), or (apiVersion 2 only) an object `{ "host": "…", "insecureHttp": true }` (below). Host names only: no scheme, port or path. No bare `*`, no IP addresses, no `localhost`, nothing ending in `.local`, `.lan`, `.internal`, `.localhost` or `.home.arpa`, and at least one dot. **`*.x` covers subdomains only, not `x` itself**: if you need both, list both. The hosts a person approves later, one by one, while your plugin runs ([A host you forgot](contract.md#forgotten-host)) are not counted against the manifest. |
| `capabilities` | Required. A subset of `search`, `home`, `browse`, `episodes`, `resolve`, `download`, `drm`, `channels`, `migrate`, `scopedSearch`, `meta`, `subtitles`, `tracking`, `segments`, `lyrics`, `playlists`, `externalResolve`, `nuvio` (apiVersion 11, with `nuvioRepos`), `syncProvider`, from apiVersion 13 `socket`, `byteSource`, `storageLarge`, `catalog`, `qrScan`, `imageSource`, and from apiVersion 14 `screen`, `library`, `playerPanelTab`, `playerControl`, `room`, `schedule`, `ai` and `shared`, and from apiVersion 15 `identity`, `notifications` and `pluginStore`, and from apiVersion 16 `coins`, and from apiVersion 21 `files`, and from apiVersion 22 [`progress`](progress.md) (declarative, no consent line; it may stand alone or sit beside any other capability and the plugin stays that kind of plugin), and from apiVersion 28 [`vault`](vault.md) (declarative; **needs `identity`** and rides on its consent, no line of its own), and from apiVersion 31 `manage` (declarative, red consent line: [`kino.manage`](kino-api.md#manage)), and from apiVersion 32 `queue` (declarative, only beside `resolve`; consent line: «Podrá elegir qué suena después y añadir canciones a tu cola»; opens `kino.player.queue` and the optional `upNext` export), and from apiVersion 35 `homeWidget` (declarative, no consent line; the `widget()` export feeds the home-screen widget), and from apiVersion 39 [`codec`](codec.md) (declarative, may stand alone; names a companion codec app and the MIME types it decodes; a consent line says it lets Kino send audio to another app; Kino 0.9.99), and from apiVersion 23 [`playerSlot`](player-slot.md) (the exports `playerSlot` and `playerSlotAction` and the [`slot`](#slot) block; it may be the plugin's only capability; on the TV and, with apiVersion 38 and `slot.surfaces`, on the phone's players too (Kino 0.9.99); red consent line only with a `fixed` element), and from apiVersion 44 [`aiProvider`](jobs-and-shared.md#ai-provider) (the `aiAnswer` export; it may be the only capability; red consent line; Kino 1.2.0) and [`homeSections`](home-sections.md) (the `homeSection` export, with the [`homeSections`](home-sections.md#manifest) field; it may be the only capability; no consent line; Kino 1.2.0). Must include `resolve` and at least one of `search` or `home`, except in a [catalog-only plugin](contract.md#catalog-only) (`"catalogOnly": true`, Kino 0.9.54) and a plugin that declares only `subtitles`, `tracking`, `segments` and/or `syncProvider` (below); from apiVersion 13 such a plugin may also declare `socket`, `storageLarge`, `catalog` and `qrScan` and stay that kind of plugin (a sync provider that talks over `kino.ws`, `["syncProvider", "socket"]`), while those four alone, with none of the four above, still need `resolve` and `search` or `home`. `search`, `home`, `browse`, `episodes` and `resolve` must each be an exported function of the entry file, or the install fails with "El plugin no carga: le falta ...". `download` and `drm` need `apiVersion: 2` and are declarative flags instead — the app acts on them, not your code, so nothing extra to export; declaring one shows its consent line ("Puede descargar videos para verlos sin conexión" / "Reproduce video protegido (DRM)") and needs approval again on an update that adds it. `download` gives your titles offline downloads (see [Downloads](#downloads)); `drm` lets a `Stream` carry a Widevine license (see [A Widevine-protected stream](cookbook.md#widevine)). `channels` needs `apiVersion: 3` and the exports `liveCategories` and `liveChannels` (see [Channels in the En vivo tab](live-channels.md#en-vivo-tab)). `migrate` needs `apiVersion: 6` and the export `migrate`; declaring it shows "Revisar lo que tienes guardado (biblioteca, historial, favoritos) para pasarlo a este plugin" and needs approval again on an update that adds it (see [Moving saved titles](migrate.md)). `scopedSearch` needs `apiVersion: 6` and `search` (refused otherwise with "La capacidad \"scopedSearch\" necesita también \"search\""); it exports nothing of its own: your `search` gets `within` when the person searches inside a "Ver más" page (see [Searching inside a "Ver más" page](contract.md#scoped-search)). `meta` needs `apiVersion: 6` and the export `meta`, no consent line (see [Describing other titles](contract.md#meta)). `subtitles` needs the export `subtitles`; `["subtitles"]` alone is a subtitle provider; a plugin that declares only `subtitles`, `tracking` and/or `segments` (a subtitle provider, a tracker, a segment source or a mix of them) is also an exception to "`resolve` and `search` or `home`" (see [Subtitles for any title](contract.md#subtitles)). `tracking` needs `apiVersion: 7` and the export `track`; declaring it shows a red line naming your hosts ("Le contará a seenr.app qué ves y cuándo lo terminas") and needs approval again on an update that adds it, even when Kino approves other updates on its own (see [Telling a tracker what the person watches](contract.md#tracking)). `segments` needs `apiVersion: 7` and the export `segments`; declaring it shows "Agrega el botón para saltar la intro y los créditos", not in red and with no approval of its own (see [Where the intro and credits are](contract.md#segments)). `playlists` needs `apiVersion: 10`; unlike the others, none of its six exports (`playlists`, `playlistItems`, `playlistCreate`, `playlistAddItem`, `playlistRemoveItem`, `playlistReorder`) is required -- declare only the ones your service supports; no consent line of its own; still no installed or announced plugin uses it, and Kino doesn't wire it into any screen yet (see [Playlists](contract.md#playlists)). `externalResolve` needs `apiVersion: 11`, a declarative flag like `download` and `drm` (nothing to export): it lets a `resolve()` answer (or one of a Stream's `alternatives`) be `{ external: { protocol, ref } }` instead of a playable `url`, so Kino hands `ref` to an independently-installed resolver app; it adds no consent line to your install sheet (the only consent is per app, asked the first time one is needed; see [External resolver apps](resolver.md) and [the contract](contract.md#external-resolve)). `syncProvider` needs `apiVersion: 12` (Kino 0.9.74) and the exports `syncPull` and `syncPush` (`syncStatus` optional); it may be the plugin's only capability. The plugin becomes the transport of the person's cross-device sync: Kino encrypts the snapshot and hands the plugin an opaque base64 blob to store and give back byte for byte. It requires the manifest's [`sync`](#sync) block with `keySecret`. Declaring it shows one consent line, always in red, "Sincronizará tus datos a través de su servicio: el plugin y su servicio podrán leerlos", and needs approval again on an update that adds it (never approved on its own). See [Sync providers](sync-providers.md). The six of apiVersion 13 (Kino 0.9.74) show no consent line and need no approval of their own: `socket` is declarative and unlocks `kino.ws`, WebSockets to your declared hosts only; `byteSource` needs the export `read` and lets a stream be `{ source: "plugin", handle, size, mime }` ([Sockets and plugin-served bytes](bytes.md)); `storageLarge` is declarative and makes `kino.storage` 16 MB, device-only; `catalog` is declarative and unlocks `kino.catalog` ([Catalog and large storage](catalog.md)); `qrScan` is declarative and unlocks `kino.qr.scan` ([QR codes](qr.md)); `imageSource` needs the export `image` and lets a `poster`, `backdrop`, `still` or section hero `image` be `{ source: "plugin", handle }` ([Images from the plugin](images.md)). Each one below `"apiVersion": 13` is refused ("The \"catalog\" capability needs apiVersion 13"). The eight of apiVersion 14 (Kino 0.9.74): `screen` needs the exports `screen` and `screenEvent` and the [`screen`](#screen) block, may be the plugin's only capability and shows no consent line ([Screens](screens.md)); `library` (declarative, may stand alone) reads what the person watched and saved ([`kino.library`](rooms.md#library)); `playerPanelTab` needs the export `panel` and `"panel": { "contributes": true }`, may stand alone and adds a tab to the player panel of any plugin's title ([The player panel](player-panel.md#contributed-tab)); `playerControl` (declarative, never alone, needs a `panel`) lets your player actions pause and move the video on their own ([Player control](rooms.md#player-control)); `room` (declarative, never alone) unlocks [`kino.room`](rooms.md#room), rooms over the Internet hosted on the person's device; `schedule` needs the export `job` and the [`jobs`](#jobs) block, never alone ([Background jobs](jobs-and-shared.md#jobs)); `ai` (declarative, never alone) unlocks [`kino.ai.ask`](jobs-and-shared.md#ai); `shared` (declarative, never alone) unlocks [`kino.shared`](jobs-and-shared.md#shared). `library`, `playerPanelTab`, `playerControl`, `room`, `schedule` and `ai` each show a red consent line and need approval at install and on the update that adds them (never approved by Kino on its own), and the person can switch them off in your tab in Ajustes; `shared` shows a plain line, not red, and waits for no approval. A plugin that stays on a lower `apiVersion` can offer them through [`enhancements`](enhancements.md). The three of apiVersion 15 (Kino 0.9.77) are not offered through `enhancements`: `identity` (declarative, never alone) unlocks [`kino.identity.telegram`](identity.md), with a red consent line, and gives the signed token only to the author keys Kino trusts (`kinoIdentity.tokenAuthors`; any other author gets the pseudonym and the attestation from Kino 0.9.88); `notifications` (declarative, never alone) unlocks [`kino.notifications`](notifications.md), with a plain line; `pluginStore` needs the export `storeSync` (and `storeList` and `storeSearch` for a live store), may stand alone and makes your plugin a source of plugins for Kino's store, with a plain line and, for a live store, a red one ([Plugin stores](plugin-stores.md)). All three need approval at install and on the update that adds them, and the person can switch `identity` and `notifications` off in your tab in Ajustes. `coins` (apiVersion 16, Kino 0.9.78; declarative, never alone and not offered through `enhancements` either) unlocks [`kino.coins`](kino-api.md#coins), the person's Kino coins balance and giving one coin, with a red consent line («Podrá ver tu saldo de kinos y regalar tus kinos»); it needs approval the same way and has no switch of its own: the person revokes it by disabling or removing your plugin; from Kino 1.1.0 coins are switched off and `kino.coins` answers `disabled` ([`kino.coins`](kino-api.md#coins)). `trailer` needs `apiVersion: 40` (or `enhancements["40"]`) and the `trailer` export, with no consent line: a trailer for your titles' page, Kino 1.0.0 ([Title trailer](trailer.md)). From apiVersion 20 a plugin whose only purpose is a non-empty [`provides`](#provides) may declare no capability at all (the field may be left out): see [A plugin that only provides](protocol.md#provides-only). `provides` and `consumes` are not capabilities: a provider or a consumer keeps the capabilities of the kind of plugin it is. |
| `settings` | Optional. What the person fills in on your plugin's "Configurar" screen: see below. |
| `permissions` | Optional. A list of names from the closed list in `contract.json`. **The list is empty in this version**: any name is refused with "permiso desconocido: …". It exists so a later version can add permissions (each one shown on the consent screen) without a new `apiVersion`. |
| `color` | Optional `#RRGGBB`: the accent of your plugin's tab and chips. A neutral color by default. |
| `icon` | Optional relative path to a square `.png`, at most 128 KB. An icon that is missing or too big is skipped without failing the install. |
| `screenshots` | <a id="screenshots"></a>Optional, at every `apiVersion` (Kino 1.3.0; an older Kino ignores it): up to 8 pictures of your plugin for the store. Each is a path inside the repository or a public `https` address, `.png`, `.jpg` or `.webp`. It does not change the signature and needs no version bump. With none, the store shows posters of titles of the kind your plugin brings. It never refuses the plugin: the store leaves out what it cannot use. [How your plugin looks in the store](listed.md#store-page). |
| `discoverable` | Optional `true` or `false` (default `true`), at every `apiVersion`. `false` keeps the plugin out of Kino's community search (see [Get found](publish.md#get-found)); people can still install it by typing its address. Any other value is refused with "El campo \"discoverable\" debe ser true o false". |
| `categories` | Optional, at every `apiVersion`: what your plugin offers, for the categories of Kino's plugin store. A list without repeats of `movies`, `series`, `anime`, `live`, `radio`, `subtitles`, `utilities`, `codecs`, `themes`, `games`, `adult` (`themes`: a plugin that offers [app themes](themes.md), listed under Temas; `games`: games, Kino 1.1.0; a plugin with a [`screen.web`](games.md) page is always filed under `games` too, with or without `categories`), or of a **new type** of your own (`manga`, `audio-books`): 2 to 24 lowercase letters, digits and hyphens, starting with a letter. A new type needs no change in Kino: its chip (the id with hyphens as spaces and a capital first letter: "Manga", "Audio books") shows up by itself while some listed plugin carries it. Declare a new type in the **catalog entry** whenever you can: a Kino that predates new types refuses a manifest that names one, while it silently drops the id from a catalog entry. When present it replaces Kino's guess from your capabilities (`channels` is `live`, `episodes` is `series`, anything that lists and plays is `movies`); an `adult` plugin's chip only shows while the person's 18+ code is unlocked. Any other value is refused with "The \"categories\" field must be a list without repeats of: movies, series, anime, live, radio, subtitles, utilities, codecs, themes, games, adult, or a new type (2 to 24 lowercase letters, digits and hyphens, starting with a letter)". Not the same as the `categories()` export (tiles inside Kino's Categorías, see [Section, categories and colors](section-theme.md)). |
| `catalogOnly` | Optional `true` or `false` (default `false`), at every `apiVersion`, from Kino 0.9.54 (older Kino ignores it). `true` says the plugin lists and describes titles but plays none: `resolve` is no longer required, and Kino never calls it; its titles go to "Buscar dónde verlo". It needs one of `home`, `browse`, `search` or `meta`, and refuses `download`, `drm`, `channels`, `streamHosts` and `"browser": true`. To stay installable on Kino 0.9.53 and older, keep declaring and exporting `resolve` (failing with `not_found`) and `search` or `home`. See [Catalog-only plugins](contract.md#catalog-only). Any other value is refused with "El campo \"catalogOnly\" debe ser true o false". |
| `resolveAhead` | <a id="resolve-ahead"></a>Optional `true` or `false` (default `false`), at every `apiVersion` (no `apiVersion` of its own; first read by Kino 0.9.88, ignored by an older Kino). `true` lets Kino call your `resolve` for a movie or an episode before the person presses play, so the video starts sooner. Kino does it only when your `resolve` can ask the person nothing: an approved `"fetchHosts": "any"`, video from any server (an approved `"streamHosts": "any"` or the broad video permission), no `externalResolve` and no `browser`. Declare it only if a `resolve` nobody plays has no effect the person would notice; otherwise leave it out and export [`prepare`](contract.md#prepare) instead. It never refuses the plugin: any other value is ignored (logged, and `sdk/validate.mjs` warns), and so is `true` beside `catalogOnly` or `browser`. See [Getting a title ready ahead](contract.md#resolve-ahead). |
| `shareCatalog` | <a id="share-catalog"></a>Optional `true` or `false` (default `true`), at every `apiVersion` (no `apiVersion` of its own; first read by Kino 0.9.94, ignored by an older Kino). `false` opts your plugin out of the anonymous catalog data Kino shares for plugins that use the resolver: see [What Kino shares for the catalog](diagnostics.md#share-catalog). Any other value refuses the plugin ("The \"shareCatalog\" field must be true or false"). |
| `catalogLarge` | <a id="catalog-large"></a>Optional `true` or `false` (default `false`), only beside the `catalog` capability (so `apiVersion` 13 and up; no `apiVersion` of its own; first read by Kino 0.9.94, ignored by an older Kino). `true` raises `kino.catalog` to 1,000,000 items and 512 MiB, with a free-space guard: see [A large catalog](catalog.md#catalog-large). Without `catalog` it is refused with "The \"catalogLarge\" field needs the \"catalog\" capability"; any other value with "The \"catalogLarge\" field must be true or false". No consent line. |
| `bundles` | <a id="bundles"></a>Optional, `apiVersion` 31 (Kino 0.9.93): a list of at most 3 plain GitHub `owner/name` strings (up to 100 characters each), plugins installed together with this one on its same consent sheet ("Also installs <name>, by <owner>, with these permissions:", or "…, by the same author, …" when the owner is yours, followed by the servers it connects to and its own lines). Plugins from **any** GitHub owner, on a first install and on every update: each repository not installed yet is offered (one the person removed is offered again; never one they already have). An update Kino would have applied silently asks for consent with that sheet while a bundle is missing, and a bundle is never installed without the person seeing it; a bundle that cannot be read is left out and the main install goes on. Each is recorded and synced like the person's own install. A malformed list is refused with "The \"bundles\" field must be a list of at most 3 plain GitHub owner/name repositories", and below apiVersion 31 with "The \"bundles\" field needs apiVersion 31". |
| `bundleVersions` | <a id="bundleversions"></a>Optional, `apiVersion` 31, beside [`bundles`](#bundles): `{ "owner/name": "1.2.3" }`, the minimum `MAJOR.MINOR.PATCH` version of a bundled plugin. Each key must be in `bundles` (otherwise it is ignored). A bundle already installed below its minimum is updated on the same sheet ("Also updates <name> to version <v>"). A silent update of yours applies the bundle's update first when it asks for nothing, and when it does ask, your plugin asks for consent. A bundle whose published version is still below the minimum does not block your install. It is a separate field on purpose: an older Kino (before 0.9.99) ignores it instead of refusing the manifest. Example: `"bundles": ["kinotvapp/kino-plugin-resolver"], "bundleVersions": { "kinotvapp/kino-plugin-resolver": "1.2.0" }`. |
| `setup` | <a id="setup"></a>Optional, `apiVersion` 30 (Kino 0.9.91; also inside `enhancements["30"]`): `{ "route"?, "inputs"? }` for a plugin that needs a one-time job before it is useful (downloading a catalog, say). `route` (needs the `screen` capability) is the screen route that shows the setup; without it Kino shows its own setup sheet. `inputs` is a whitelist over your OWN settings that another plugin may set: each key must be an existing `select`, `toggle` or `text` setting (never a `password`), with its own `type` and, for a select, `options` that are a subset of the setting's. Declaring it requires the exports `setupStatus()` (answers `{ ready, label?, progress? }`, cheap, 10 s) and `setupRun({ inputs?, step })` (does one bounded chunk, 20 s, and answers `{ done, progress?, label? }`; Kino keeps calling with `step` 0, 1, 2... until `done`); keep your progress in `kino.storage`. Another plugin triggers it with [`kino.plugins.setup`](protocol.md#setup). |
| `recommends` | <a id="recommends"></a>Optional (Kino 0.9.81), at every `apiVersion` (an older Kino ignores it; it has no `apiVersion` of its own): a list of at most 8 plain GitHub `owner/name` strings, the plugins yours works better with (no URL, no sub-path, no `@ref`, at most 100 characters each; the case you write is kept, repeats ignoring case collapse). Anything else is refused: `The "recommends" field must be a list of at most 8 plain GitHub owner/name repositories`. Your `screen` and `screenEvent` get `installed`, `{ "<repo as written>": true \| false }` for these entries only, to offer a [`go.installPlugin`](screen-forms.md#go-install-plugin) button for each missing one: see [Recommended plugins and `installed`](screen-forms.md#recommends-installed). A protocol consumer names its provider here too ([the install gate](protocol.md#install-gate)). |
| `creator` | Optional, at every `apiVersion` (Kino never reads it; no `apiVersion` of its own). Your Kino Social handle (3 to 20 characters: letters, digits and `_`), e.g. `"lordmacu"`. It only rides along in the published `kino-plugin.json` so Kino Social's community-plugin index can attach the plugin to your profile there. Leave it out and the plugin simply appears on no Kino Social profile. A value that does not match that shape is ignored. |
| `provides` | <a id="provides"></a>Optional, `apiVersion` 20 (Kino 0.9.81; also inside `enhancements["20"]`, which keeps your `apiVersion`): the doors this plugin opens to other plugins, `{ "<door>": { "summary", "calls", "streams", "types" } }`: at most 4 doors, each with a `summary` of at most 120 characters, at most 16 calls and 8 streams, answered by your exports `proto_<door>_<call>(arg)` and `proto_<door>_<stream>(cursor)`. Kino checks every request and answer against the declared types. A malformed block refuses the manifest with a message naming the door and the field; a top-level block below `apiVersion` 20 is refused with `The "provides" block needs apiVersion 20`. A plugin with only `provides` needs no capability and may have `"hosts": []`. See [The plugin protocol](protocol.md#provides). |
| `consumes` | <a id="consumes"></a>Optional, `apiVersion` 20 (Kino 0.9.81; also inside `enhancements["20"]`): the doors of other plugins this one uses, `{ "<alias>": { "repo", "door", "calls", "streams" } }`: at most 8 entries; `repo` the provider's plain GitHub `owner/name` (a fork does not stand in), or `author` (apiVersion 31: every plugin of that owner) or `role: "resolver"` (apiVersion 34: the installed resolver; see [`author`](protocol.md#author) and [`resolver`](protocol.md#resolver)), `door` its door, `calls` (at most 16) and `streams` (at most 8) the names you use. Your code calls `await kino.plugins.call("<alias>", "<call>", arg)`; the consent sheet shows «Usa datos de &lt;provider&gt; (&lt;door summary&gt;)». Pair it with `recommends` and `go.installPlugin` to invite the person to install the provider. See [The plugin protocol](protocol.md#consumes). |
| `openFrom` | <a id="open-from"></a>Optional, `apiVersion` 20 (Kino 0.9.84; also inside `enhancements["20"]`): `{ "routes": ["detail", …] }`, the names of your own screen routes that other plugins' cards may open with [`go.plugin`](share.md#go-plugin). It needs the `screen` capability. 1 to 16 different names, each 1 to 64 letters, digits or `. _ ~ -` (the same names a `go.screen` `route` takes). It says what may be opened, not how: you decide later, in your screen, how each route reaches its content. A card whose route you do not list falls back to a search. A bad list refuses the manifest with a message naming `openFrom.routes`. See [Sharing](share.md#open-from). |
| `visualBrowser` | <a id="visual-browser"></a>Optional `true` or `false` (default `false`), `apiVersion` 20 (Kino 0.9.81; also inside `enhancements["20"]`, which keeps your `apiVersion`); below it the key is ignored and any other value is refused (`The "visualBrowser" field must be true or false`). `true` lets the plugin open `kino.visualBrowser.open`, a web window the person drives on the plugin's own `hosts` (or on any public https host when its `"fetchHosts": "any"` is approved, from Kino 0.9.96). Not a capability: nothing is approved at install except a plain consent line, and Kino asks in its own sheet at every open. See [A browser window the person drives](visual-browser.md). |
| `browser` | Optional `true`, `false` or `"pages"`, from `apiVersion` 6; ignored below. `true` lets the plugin open pages in a hidden web view on the device with `kino.browser.capture` (in `resolve`), shown in red as "Puede abrir páginas web ocultas para encontrar el video"; `"pages"` adds `kino.browser.page`, shown as "Puede abrir páginas web ocultas para mostrar contenido y encontrar el video". An update that adds it, or moves `true` to `"pages"`, waits for approval again; an approved plugin's `resolve` gets 75 s. See [Hidden browser](browser.md). Any other value is refused with "El campo \"browser\" debe ser true, false o \"pages\"". |
| `externalResolver` | <a id="external-resolver"></a>Optional, from `apiVersion` 11, and only with the `externalResolve` capability (otherwise the manifest is refused: `The "externalResolver" field needs the "externalResolve" capability`): `{ "package": "com.example.resolver", "apk"?: { "url": "https://github.com/<owner>/<repo>/releases/download/<tag>/<file>.apk", "sha256": "<64 hex characters>", "label"?: "..." }, "fdroid"?: true, "downloader"?: { "code": "<3 to 10 digits>" } }`. `package` is the one resolver app this plugin wants its `external` answers handed to; with it set, no other app is ever asked, whatever else declares the protocol (a stream's own `external.resolver` overrides it). `apk`, `fdroid` and `downloader` are optional and independent ways to get that app when it is not installed: `apk` is where Kino may offer to download it. Only a GitHub release asset (`https://github.com/<owner>/<repo>/releases/download/<tag>/<file>`) or an archive.org file (`https://archive.org/download/<item>/<file>`) is accepted (https, no query), at most 300 MB, and the downloaded file must have exactly that `sha256` or nothing is offered; `label` is the app's name for the person (at most 40 characters). `fdroid: true` says the same `package` is listed in F-Droid (Kino opens F-Droid for exactly that package; only `true` is accepted). `downloader.code` is a Downloader (TV sideloading app) code of 3 to 10 digits that Kino only shows. Anything malformed refuses the manifest (`The "externalResolver" field must be an object with a "package" (an Android package name) and, optionally, an "apk" with a GitHub release "url" ... and a 64-character hex "sha256"; "fdroid" may only be true and "downloader" an object with a "code" of 3 to 10 digits`). Older Kino ignores the field. See [External resolver apps](resolver.md). |
| `sync` | <a id="sync"></a>From `apiVersion` 12 (Kino 0.9.74), **required** with the `syncProvider` capability and only with it (otherwise the manifest is refused: `The "sync" field needs the "syncProvider" capability`; a provider without it or without `keySecret`: `The "syncProvider" capability needs a "sync" field whose "keySecret" is the key of one of the plugin's own "password" settings`): `{ "mode"?: "poll" \| "realtime", "pullEveryMs"?: 600000, "pushDebounceMs"?: 300000, "maxBlobBytes"?: 4194304, "keySecret": "<setting key>", "provision": ["<setting key>", ...] }`. `mode` defaults to `poll` (Kino pulls when it comes to the front and every `pullEveryMs`, and pushes `pushDebounceMs` after a change); `realtime` lets the provider call [`kino.sync.remoteChanged()`](kino-api.md#sync) when it learns the remote moved. The times are positive whole milliseconds that Kino clamps to its own floors. `maxBlobBytes` is the largest blob the provider accepts (default and maximum 4194304, 4 MiB); it also sets how big `syncPull`/`syncPush`'s `kino.fetch` requests, responses and answers may be (ceil(maxBlobBytes × 4/3) + 64 KB). `keySecret` names one of your own `password` settings (with no `default`): Kino derives the sync key from its value on each device, so the key never travels, and the plugin and its service **can** read the synced data (red consent line). `provision` lists at most 8 of your own valued settings (secret or not) that "Enviar configuración" ("Send settings") hands to a second device; it must include `keySecret`, and from apiVersion 13 it may name a `"sync": false` password as a one-shot secret (never as `keySecret`), never a `"sync": false` text. From apiVersion 13, `"generateKey": true` makes Kino create the `keySecret` value itself (32 random bytes as hex) while it is empty ([A key Kino makes](sync-providers.md#generate-key)); anything but a boolean is refused. Every rule, message and trade-off: [Sync providers](sync-providers.md#sync-block). Older Kino ignores the field. |
| `screen` | <a id="screen"></a>From `apiVersion` 14 (Kino 0.9.74), required with the `screen` capability: the menu entry and the options of the plugin's full-screen canvas, `{ "label": "Noticias", "labelEn": "News", "icon": "list", "menuOpens": "screen" }`. Every field and rule: [The manifest's `screen` block](screens.md#manifest). |
| `jobs` | <a id="jobs"></a>From `apiVersion` 14 (Kino 0.9.74), required with the `schedule` capability and refused without it: 1 to 3 background jobs, each `{ "id": "refresh", "label": { "es": "Actualizar noticias", "en": "Refresh news" }, "everyMin": 60, "everyOptions": [15, 30, 60, 180, 720, 1440] }`, with an optional `runOn` (`"any"` or `"preferPhone"`) and `perProfile` (apiVersion 17, `true` or `false`, always with `runOn: "any"`): one run per profile of the device with your plugin on. Every field and rule: [Background jobs](jobs-and-shared.md#jobs). |
| `slot` | <a id="slot"></a>From `apiVersion` 23 (Kino 0.9.83), with the `playerSlot` capability (each needs the other): `{ "elements": [ { "id", "kind", "mode" } ] }`, 1 to 3 elements; `id` matches `^[a-z][a-z0-9_-]{0,23}$` and is unique; `kind` is `text`, `icon`, `image` or `button`; `mode` is `overlay` (shows with the controls) or `fixed` (always there; a red consent line). Optional `"surfaces": ["tv", "phone", "music"]` (apiVersion 38, Kino 0.9.99): where it is drawn; without it, the TV only. Up to three small elements in the top-right corner of the TV player: see [The player slot](player-slot.md). |
| `codec` | <a id="codec"></a>`apiVersion` 39 (Kino 0.9.99), with the `codec` capability (each needs the other): `{ "package", "mimeTypes", "apk"?, "fdroid"?, "downloader"?, "signer"? }`, the companion app that decodes those MIME types. Not used with `desktop`. Every field, what the person sees and when Kino uses the app: [Codec plugins](codec.md). |
| `pluginStore` | <a id="plugin-store"></a>From `apiVersion` 15 (Kino 0.9.77), optional and only with the `pluginStore` capability (refused without it): `{ "mode"?: "local" \| "live", "name"?: 1 to 60 characters }`. `mode` is `"local"` by default; `name` is how the store shows in the filter and on its cards (default: the plugin's `name`). See [Plugin stores](plugin-stores.md#manifest). From Kino 1.3.0, `"github": true` says the store can [search GitHub directly](plugin-stores.md#github). |
| `devices` | Optional, `apiVersion` 42 (Kino 1.1.0; also inside `enhancements["42"]`; ignored below): the platforms your plugin is for, any of `"phone"`, `"tv"` and `"desktop"` without repeats, for example `["tv"]` or `["phone", "desktop"]`. Absent = every platform. An empty list or an unknown value refuses the manifest (`The "devices" field must be a list of different devices: "phone", "tv", "desktop"`). See [Choosing platforms](#devices). |
| `homeSections` | <a id="home-sections"></a>Optional, from `apiVersion` 44 or in `enhancements["44"]` (Kino 1.2.0; below it the field is ignored). It goes with the `homeSections` capability: each needs the other. 1 to 8 `{ "id", "title", "titleEn"?, "icon"?, "tabs", "kind"?, "header"?, "theme"? }`. No consent line. [Home sections and covers](home-sections.md#manifest). |
| `trailerByIds` | <a id="trailerbyids"></a>Optional, at any `apiVersion` (Kino 1.2.0; an older Kino ignores it): `"imdb"`, `"tmdb"` or both, the ids by which your `trailer` also answers for titles **other plugins** listed. It counts only with the `trailer` capability. No consent line. [Title trailer](trailer.md#by-ids). |
| `enhancements` | <a id="enhancements"></a>Optional, read by Kino 0.9.74 (apiVersion 14) at any `apiVersion`; an older Kino ignores it like any key it does not know. Features of a newer `apiVersion` **without raising yours**: `"apiVersion": 8, "enhancements": { "14": { "capabilities": ["screen", "library"], "screen": { "label": "Inicio" } } }`. A block that fails the rules is dropped and logged, never refusing your plugin. From Kino 0.9.81 a block may also carry `provides` and `consumes` (`"enhancements": { "20": { "provides": { … } } }`): the [plugin protocol](protocol.md#versions) on a plugin that keeps a lower `apiVersion`. From Kino 0.9.88 an empty `"27": {}` block raises your feature apiVersion to 27, which turns on [`clockLive`](live-channels.md#clock-live-older) for your live streams; your code reads that number in [`kino.pluginApiVersion`](kino-api.md#plugin-api-version). Everything: [Screens without raising your apiVersion](enhancements.md). |
| `debug` | Optional `true` or `false` (default `false`), from `apiVersion` 6; ignored below. From Kino 0.9.50 every installed plugin has a "Modo debug" switch in its Ajustes tab (errors on screen and a "Registro" the person can copy or share with you); this field only turns it **on by default**. Without it the switch starts off and each person turns it on when they want to send you a report. The person's own choice wins once they touch it (`validate.mjs` notes what `true` means). See [Logs and telemetry](diagnostics.md#debug). Any other value is refused with "El campo \"debug\" debe ser true o false". |
| `telemetry` | Optional `true`, `false` or `"verbose"` (default `false`), from `apiVersion` 6; ignored below. Asks to share your plugin's diagnostic lines with Kino's error tracker when a call fails, whatever repository the plugin comes from, and turns on `kino.log.report`. It shows on the consent sheet and an update that newly declares it waits for their approval. Up to Kino 0.9.53 the lines of every plugin that declares it are always sent, with no switch; from Kino 0.9.54 your plugin's tab in Ajustes has an "Enviar registros de errores y de reproducción" switch, on by default, and the consent line says "Comparte con Kino registros de errores y datos técnicos de algunas reproducciones para corregir fallas" (`true` also sends a small sample of good playbacks). See [Logs and telemetry](diagnostics.md#telemetry). Any other value is refused with "El campo \"telemetry\" debe ser true, false o \"verbose\"". |
| `section` | Optional `{ "label": "…" }` (1 to 20 characters), from `apiVersion` 6; ignored below. Gives your plugin its own section and requires the `section` export: see [Section, categories and colors](section-theme.md). From `apiVersion` 9 (Kino 0.9.55) it may also carry `"labelEn"` (1 to 20 characters): the section's name when the app is in English; `label` stays the Spanish text and the fallback. Below 9 it is ignored without being checked. An empty one, one over 20 or one that is not a text is refused with "El campo \"section.labelEn\" debe tener entre 1 y 20 caracteres". See [English texts](settings-form.md#english). |
| `theme` | Optional object, from `apiVersion` 6; ignored below. Up to five `#RRGGBB` colors: `accent`, `onAccent`, `background`, `surface`, `highlight`; any other key is refused with "El campo \"theme\" tiene un color desconocido". The manifest only checks the format; the readability guardrails run when Kino uses the colors ([Your colors](section-theme.md#theme)). |
| `appThemes` | <a id="app-themes"></a>Optional list, from `apiVersion` 18 (Kino 0.9.81); ignored below and not offered through `enhancements`. 1 to 8 whole-app themes declared as data (no code, no network, no capability), each `{ "id", "name": { "es", "en" }, "colors", "background", "shape", "typography", "elevation", "motion", "player", "tv", "phone", "adjustable", "pluginColors", "price", "experience", "logo" }`. A format error (an unknown field or token, a wrong type, a bad or repeated `id`) refuses the manifest; a value outside its range is dropped with a warning and Kino's stays. A plugin with only `appThemes` needs no capabilities and may have `"hosts": []`; give it `"categories": ["themes"]`. Every token, range and guardrail, the price in kinos, the suggested experience, the vector logo and `go.useTheme`: [App themes](themes.md). Not the same as `theme` above, which only colours your own pages. From `apiVersion` 26 a theme can also paint (`surfaces`, `style.gloss`, `layout`, `assets`, `background.image`, `typography.fontFamily`, `shape.heroRadius`, `shape.railItemRadius`): see [Painted surfaces, layouts and files](themes.md#level2). |
| `panel` | <span id="panel"></span>Optional, `{ "label", "labelEn?", "icon?" \| "iconFile?" }`, from `apiVersion` 9 (Kino 0.9.55); ignored below. A button in the player, next to the subtitles one, while a title from your plugin plays, that opens your own panel. `label` 1 to 24 characters; `icon` one of 16 names (`tune` by default) or `iconFile`, a 96×96 PNG with alpha of at most 24 KB, never both. Requires the `panel` export; `panelAction` and `playerEvent` are optional. See [The player panel](player-panel.md#manifest). |
| `settingsLayout` | Optional, a list of rows, columns and cards holding `{ "setting": "<key>" }`, from `apiVersion` 9; ignored below. Arranges the settings you already declared without removing any (those you do not name go at the end). See [`settingsLayout`](player-panel.md#settings-layout). |
| `fetchHosts` | Optional, only `"any"`. Lets your `kino.fetch` reach **any public host, over `https` on port 443 only**, for scrapers whose sites or extractor redirects rotate domains. On a plugin written by hand Kino honours it **from `apiVersion` 9 (Kino 0.9.55)**, after the person approves it in red ("Puede conectarse a cualquier servidor público de internet (solo https, nunca tu red local)"); `kino.fetchAnyHost` is `true` when it is active. With a request budget, and without touching your declared `hosts`. Below apiVersion 9 Kino honours it only on the manifests it makes when it converts a [Nuvio scraper](nuvio.md); on your plugin it is ignored (your `kino.fetch` stays on your `hosts`) and `sdk/validate.mjs` warns "fetchHosts only takes effect on plugins converted from Nuvio or, on one written by hand, from apiVersion 9 (Kino 0.9.55); in your plugin it is ignored". See [Reaching any server](#fetch-hosts). From `apiVersion: 4` its only value is `"any"`; any other is refused with `The "fetchHosts" field only takes "any"`. Below apiVersion 4 it is ignored. |
| `nuvioRepos` | <span id="nuvio-repos"></span>Optional, from `apiVersion` 11 (Kino 0.9.71); ignored below it. 1 to 4 Nuvio repositories, each a GitHub `owner/repo` or the https address of its `manifest.json`. It goes with the `nuvio` capability (each requires the other) and fixes the repositories `kino.nuvio` may use: any other is refused with `not_allowed`. The capability is declarative and the person approves it when installing. See [Plugins that use Nuvio scrapers](nuvio-plugins.md). |
| `description`, `author`, `homepage` | Optional strings. Trimmed and cut to 300, 60 and 200 characters. Kino shows the name, author, version and description when it asks the person to install. |
| `support` | Optional. The author's email, one single address (`name@example.com`). With it, the plugin's actions sheet offers **Report a problem**: it opens the person's own mail app with a message to that address, the plugin's cleaned log and the device facts in the body. The person reads and edits it before sending; Kino sends nothing and has no server. Phone only (a TV has no mail). An invalid address is ignored: the manifest stays valid and the plugin offers no **Report a problem**. Kino 0.9.58 or newer; older versions ignore the field. |

Other keys are ignored. `hosts` does three jobs: it is what the person approves, it is the only set
of sites `kino.fetch` can reach, and it is the set a `Stream`'s URLs must be on: the video, its
subtitles, its `audioTracks` and a `drm` block's `licenseUrl` (besides the person's own server).

One more field, `liveStreamHosts`, is read only with `"apiVersion": 3` and only for plugins with the
`channels` capability: see [Channels from any server](live-channels.md#live-stream-hosts). Live
items (apiVersion 2) and the En vivo tab (apiVersion 3) have their own page,
[Live channels](live-channels.md).

## Choosing platforms (`devices`, apiVersion 42) { #devices }

!!! note "Available from Kino 1.1.0"
    `devices` is `apiVersion` 42 and arrives with Kino 1.1.0. If your plugin keeps a lower `apiVersion`, put it in
    `"enhancements": { "42": { "devices": [...] } }`: a Kino before 42 ignores it and shows the plugin everywhere.

Any plugin (a source, a screen, a game, a store) may say which platforms it is for:

```json
"devices": ["tv"]
```

The values are `"phone"`, `"tv"` and `"desktop"`, any combination without repeats: the same names a screen node's `devices`
takes. `phone` and `tv` are the Android app's own split (what `kino.device` says), `desktop` the desktop build. Leave the key
out and the plugin is for every platform, as always. An empty list or an unknown value refuses the manifest.

On a platform the list leaves out, Kino:

- **hides the plugin from every store list** (Recommended by Kino, Popular, the categories) and from the store's search. A store's
  entry may carry the same `devices` hint; Kino Plugins copies it from your manifest ([Plugin stores](plugin-stores.md#entry));
- **refuses a first install** (by address, URL, `.kinoplugin` file or [`go.installPlugin`](screen-forms.md#go-install-plugin))
  with a message built from the list: "Este plugin es solo para TV", "Este plugin es solo para celular y computador";
- **skips it as somebody else's [`bundles`](#bundles)** (never an error: the sheet says it was not installed here);
- **keeps synced** a copy installed on the person's other devices as "No disponible en este aparato": never installs it here
  and never removes it from the other devices (backups follow the same rule);
- **keeps installed but hidden** a copy whose update narrowed `devices` away: no screen, Home row, player slot, panel, widget,
  job or notice, and its card in Plugins says "No disponible en este aparato". An update that widens the list shows it again.
  Changing `devices` asks for no new consent.

A plugin others depend on (a provider of [`provides`](#provides) doors, a resolver) takes its consumers' platforms into
account: narrowing its `devices` leaves every consumer with `provider_missing` on the platforms it left out.

### At a lower `apiVersion` { #devices-enhancements }

```json
{
  "id": "my-tv-channel",
  "name": "My TV channel",
  "version": "1.0.0",
  "apiVersion": 14,
  "entry": "plugin.js",
  "hosts": ["example.org"],
  "capabilities": ["home", "resolve", "channels"],
  "enhancements": { "42": { "devices": ["tv"] } }
}
```

`devices` inside an `enhancements` block keyed below `42` drops that whole block (a Kino of that key would ignore it).
`node sdk/validate.mjs` warns when `devices` sits at the top level of a manifest below apiVersion 42, and
`node sdk/init.mjs <folder> --devices tv,phone` writes it for you when you create a plugin.

## Paths in `entry` and `icon`: no leading `./` { #entry-dot-slash }

!!! danger "Write plugin.js, never ./plugin.js"
    `entry` and `icon` are paths relative to the manifest. **Kino 0.9.45 and older refuse a leading
    `./`**: the install fails with `El campo "entry" debe ser una ruta relativa a un archivo .js`
    (or the same for `"icon"`), and in the app it just looks like the plugin "does not install". An
    AI-generated plugin wrote `"./plugin.js"` and failed for about 35 installs. Kino 0.9.46 and later
    accept a leading `./` and drop it, but people on older versions still exist, so
    always write `"plugin.js"` and `"icon.png"`, with no `./` (a folder is fine: `"src/plugin.js"`).
    The kit's `validate.mjs` refuses it with: `Quita el "./" del campo "entry" (por ejemplo
    "plugin.js"): Kino 0.9.45 y anteriores no instalan el plugin con "./"`.

## Playing from any server (`streamHosts`, apiVersion 4) { #stream-hosts }

Some sources serve their video from CDNs whose domains you cannot list (they change, or sit on bare
TLDs, which a `*.xyz` entry can never cover). With `"apiVersion": 4` a plugin may add:

```json
"apiVersion": 4,
"streamHosts": "any"
```

`"any"` is the only value and no capability is needed; an older manifest ignores the field. It lets
**what the plugin plays** be on **any public host**, over `http` or `https`:

- a movie or an episode: exactly the rule of the
  [broad video permission](contract.md#broad-video) -- the same rule, asked for by you up front
  instead of granted by the person. In the player, the `url` `resolve` returns, everything its
  manifest names, every redirect hop, **and** the `subtitles` and `audioTracks` you return may be on
  any public host, and no video host is ever asked about. A [download](#downloads) of that movie or
  episode follows the same rule;
- a live channel: the rule of [`liveStreamHosts: "any"`](live-channels.md#live-stream-hosts) (the
  stream, its manifest and redirects; your `subtitles` and `audioTracks` stay on your `hosts`).

It changes nothing else: `kino.fetch` (and so every [sealed secret](#secrets)), images and DRM
license servers stay on your declared `hosts`, and local or private addresses (and public names that
resolve into the home network) are still refused. The consent screen shows it in red ("Puede
reproducir video desde cualquier servidor que indique"), and an update that adds it waits for the
person to approve again. Prefer listing the real domains when you can: people trust a narrow list
more.

## Reaching any server (`fetchHosts`, apiVersion 9) { #fetch-hosts }

Some scrapers cannot list their hosts: the site moves to a new domain every so often, or an extractor
redirects to a different CDN for each video. From **Kino 0.9.55** a plugin written by hand may ask for:

```json
"apiVersion": 9,
"fetchHosts": "any"
```

Then **your `kino.fetch`** (every redirect hop included, and its cookie jar) may reach hosts you did not
declare, without a question per host, under these rules (the [Nuvio scrapers](nuvio.md) Kino converts have had it
for longer):

- **The person approves it.** The consent screen shows it in red ("Puede conectarse a cualquier servidor
  público de internet (solo https, nunca tu red local)"), and an update that adds it waits for the person to
  approve again. Without that approval, `kino.fetch` stays on your `hosts`.
- **Only `https`, on port 443, and only to a dotted name or a public IPv4 address.** This applies to a host
  reached **only** through this grant (not in your `hosts`, not a server the person typed), on every redirect
  hop. An `http://` URL, another port or a single-label name (`router`, `nas`) fails with `host_not_allowed`
  (and `e.host` says which). From the Kino version after 0.9.72, a redirect that names `http://` on the
  default port is followed over `https://` instead: nothing is ever sent in the clear; any other port is
  refused.
- **A request budget.** Those requests (every hop that goes out) spend a budget Kino keeps per plugin for the
  whole app: at most **60 a minute to one site** (a domain and its subdomains count together) and **600 every 10
  minutes in all** (250 and 2,500 for a plugin converted from Nuvio), refilled continuously. Over it, the request
  fails at once with `rate_limited`. The 60 requests per call of [`kino.fetch`](kino-api.md#fetch) still apply.
- **Your declared `hosts` and the servers the person typed keep their own rules** (an `insecureHttp` host still
  takes `http`, a declared one any port) and **spend no budget**. **Declare your primary sites**: it is faster, it
  does not depend on the budget, and people trust a short list more.
- **Never the home network.** Local or private addresses (`localhost`, `192.168.x.x`, `10.x.x.x`,
  `.local`…) and public names that resolve into the home network stay refused with
  `host_not_allowed`, on a redirect hop too. An IPv6 address written as such (`[2001:db8::1]`) is
  always refused, local or public: use a name.
- **[Sealed secrets](#secrets) do not change**: a request carrying a sealed value only goes to the
  `hosts` you declared, over `https`, on every hop.
- **Hidden pages.** If you also declared [`"browser"`](browser.md), the start address of what
  `kino.browser.capture` and `kino.browser.page` open, and every later top-level navigation of the page (a
  redirect, a `location`), follow **one rule**: a host you declared or the person typed keeps its own, and one
  reached only through this grant must be `https`, port 443 and a dotted name or a public IPv4 address. The
  navigation may leave your hosts (embeds hop between hosts), and the first one that breaks the rule ends the
  capture or read with `blocked`. That is detection, not always prevention: when the device's WebView routes the page
  through Kino's proxy, a server redirect of the top page may contact its target once before the capture ends.
  What the page loads afterwards (frames, scripts, the video's CDN) stays free (any public host, never the home
  network) and spends no budget. What you play follows its own rules ([`streamHosts`](#stream-hosts)); images,
  DRM licenses and downloads do not change.
- **`kino.fetchAnyHost`** is `true` when the permission is active for this install (declared, at
  apiVersion 9, and approved), `false` otherwise, and `undefined` on an older Kino: use it to choose
  between going straight to the new host and keeping your own fallback. [The `kino` API](kino-api.md#fetch-any-host).

Below apiVersion 9 a plugin written by hand may declare the field (the manifest stays valid), but Kino
ignores it: the consent screen does not show it and `kino.fetch` stays on your `hosts`. And since Kino
0.9.54 and older refuse `"apiVersion": 9`, such a plugin needs Kino 0.9.55. If you can, list the real
domains: people trust a short list more.

## Sealed secrets (apiVersion 4) { #secrets }

A plugin that ships a fixed key (an API token baked into a site's own client, a per-tenant secret its
author owns) can seal it instead of writing it into the manifest as plain text:

```
node sdk/seal.mjs --repo owner/repo --name apiKey
```

(`owner/repo/path` for a plugin that lives in a subfolder.) `--repo` follows the same rules as the
address people install from: a trailing `/` and a `.git` are dropped, but a URL
(`https://github.com/...`) and an `@ref` are refused rather than guessed at. The value is read from a
hidden prompt or piped on stdin -- never as a command-line argument, which would land in shell
history. It must be 1 to 4,096 bytes (UTF-8) -- up to 8,192 with `"apiVersion": 6`; the tool prints one line, `kino-sealed:v1:...`, to paste
into the manifest:

```json
"apiVersion": 4,
"secrets": { "apiKey": "kino-sealed:v1:AbC123..." }
```

- Up to 16 secrets; each name matches `^[A-Za-z][A-Za-z0-9_]{0,31}$`. `secrets` needs
  `"apiVersion": 4`; below that the field is ignored (the plugin installs with no secrets, and
  `kino.secret` throws for every name), and a Kino too old for apiVersion 4 refuses the whole install
  with "Este plugin necesita una versión más nueva de Kino".
- A seal is bound to the repository (and subfolder) you passed `seal.mjs`, lowercased, **never to a
  ref**. At install and at every update Kino opens each seal once against the address the person is
  installing from, only to check it belongs there; each run of the plugin opens them again, in
  memory, for that run alone. A seal made for a different repository, path or name, or one that was
  corrupted, is refused with "Los datos sellados de este plugin no son para este repositorio o están
  dañados"; a build that cannot open seals at all refuses with "Este Kino no puede abrir datos
  sellados".
- **Only from the default branch, never an explicit `@ref`.** GitHub serves any commit reachable in a
  repository's fork network -- a fork's or a pull request's -- through the parent repository's own
  address, and not only for an obvious SHA: a short hex prefix or a git-describe ref resolves the same
  way. So `owner/repo@<anything>` can be someone else's manifest, with their own `hosts`, while the
  seal still reads `owner/repo`. A plugin with secrets installed or updated with any explicit `@ref`
  -- branch, tag, commit -- is refused with "Los datos sellados solo funcionan si instalas el plugin
  desde su rama principal, sin @rama", and a run at such an address gets no secrets.
- A seal trusts the repository's *name*: if its owner is renamed or deleted and someone else
  registers that name, their repository opens your seals. Seal again for the new name, and rotate the
  value if the old one was worth protecting.
- Declaring any secret adds "Usa datos sellados por su autor" to the consent sheet; an update that
  brings secrets to a plugin that had none asks again, exactly like a new host. Adding, changing or
  removing a secret in a plugin that already declared some does not.

### Typed cipher keys (apiVersion 6) { #typed-keys }

A sealed value used as the key of `kino.crypto.encrypt`/`decrypt` can be declared as a key, so Kino
reads its bytes with an encoding fixed in the manifest instead of whatever `keyEncoding` the code
passes. That is what lets a sealed key work for `des-ede3-*` too (an untyped sealed key stays AES-only):

    node sdk/seal.mjs --repo owner/repo --name portalKey --use cipher-key --encoding hex

prints one JSON line to paste as the secret's value:

```json
"apiVersion": 6,
"secrets": { "portalKey": { "seal": "kino-sealed:v1:...", "use": "cipher-key", "encoding": "hex" } }
```

- `use` must be `"cipher-key"`; `encoding` is `"hex"` or `"base64"`; no other field is allowed.
- The value must decode, under that encoding, to a 16, 24 or 32-byte key: `seal.mjs` refuses anything
  else, and Kino refuses the install with "El secreto "portalKey" debe ser una clave de 16, 24 o 32 bytes".
- `kino.secret("portalKey")` works as the **whole** `key` of any `encrypt`/`decrypt`; the `keyEncoding`
  you pass is ignored. It is refused, with "a sealed value can't be used here", as an HMAC key, a
  `pbkdf2` input, anywhere in `data`/`iv`/`aad`, and anywhere in a `kino.fetch` request (the URL,
  header names or values, a text, JSON or form body): a typed key is for `kino.crypto` only and never
  goes on the wire.
- Below apiVersion 6 an object here is not a seal: the manifest is refused.
- The SDK kit simulates all of this from the plain value in `.kino-secrets.json`; the key's bytes, in
  hex (either case) or base64, are also redacted from anything a server sends back.

**What this protects, and what it does not.** This is obfuscation, not secrecy: the private key that
opens a seal ships inside every copy of Kino. Sealing a value keeps it out of your manifest and your
repository's history; it does not stop someone from pulling Kino apart and opening the seal
themselves, any more than it stops the site you call from seeing the plain value on its own end.
Don't bother sealing a value that is already public (a key already sitting in that site's own player
JavaScript gains nothing from being sealed in yours), and never seal **the person's** credentials:
those belong in a `password` [setting](#settings).

**Using it.** [`kino.secret(name)`](kino-api.md#secret) answers a marker, not the value; Kino swaps
the marker for the real value only inside `kino.fetch`, toward your manifest's own `hosts` over
`https`, and redacts the value from everything that comes back to your code. The full rules
(where the marker is swapped, `kino.crypto`, redaction) are on [The `kino` API](kino-api.md#secret);
testing with the Node kit is on [Test it locally](test-locally.md#secrets).

## Settings { #settings }

`settings` is a list of at most 12 entries that hold a value (plus, from apiVersion 6, at most 16 that
only show or do something: see [The settings form](settings-form.md)). Each one becomes a field on the plugin's "Configurar"
screen (on the Plugins screen), and your code reads its value with `kino.config.get(key)`:

```json
"settings": [
  { "key": "server", "label": "Servidor", "type": "url", "required": true, "hint": "http://192.168.1.10:8096" },
  { "key": "user", "label": "Usuario", "type": "text", "required": true },
  { "key": "password", "label": "Contraseña", "type": "password", "required": true },
  { "key": "quality", "label": "Calidad", "type": "select", "default": "hd",
    "options": [{ "value": "hd", "label": "Alta" }, { "value": "sd", "label": "Normal" }] },
  { "key": "subs", "label": "Subtítulos", "type": "toggle", "default": true }
]
```

<!-- contract:settings:start -->
| type | value | can be `required` | can have a `default` | longest value |
| --- | --- | --- | --- | --- |
| `text` | text | yes | yes | 500 characters |
| `url` | text | yes | no (use `hint` for an example) | 2,048 characters |
| `password` | text | yes | yes | 500 characters |
| `toggle` | `true` / `false` | no (always has a value) | yes | — |
| `select` | one of the `options` values | no (always has a value) | yes | — |
| `list` | a list of entries, each an object of the list's `fields` | yes | no | — |
| `section` | none (apiVersion 6) | no (holds no value) | no | — |
| `status` | none (apiVersion 6) | no (holds no value) | no | — |
| `action` | none (apiVersion 6) | no (holds no value) | no | — |
| `qr` | none (apiVersion 13) | no (holds no value) | no | 512 characters |
| `link` | none (apiVersion 12) | no (holds no value) | no | — |
| `help` | none (apiVersion 12) | no (holds no value) | no | — |
<!-- contract:settings:end -->

**A value that stays on one device (`"sync": false`, apiVersion 13, Kino 0.9.74).** A `password` may say
`"sync": false` to stay on the device where the person typed it: for a value that only makes sense once, on one device,
such as a two-step verification password your plugin sends right away and then clears (`clearSettings`). It is never
sent to a paired device, a value another device sends never sets or clears it, and it is in no backup and no kit. A sync
provider's `sync.provision` may still name it as a [one-shot secret](sync-providers.md#one-shot), never as its
`keySecret`. A `text` may say `"sync": false` too (a phone number shown as typed, kept on the device), but never appears
in `sync.provision`. `sync` on any other type, or not a boolean, refuses the manifest; below apiVersion 13, and in a Kino without it, the key is ignored (the password
syncs as usual). [The settings form](settings-form.md#sync-false).

- `link` and `help` (apiVersion 12, Kino 0.9.74) are configuration aids: a button that opens an
  `https` address through the system and a button that opens your instructions in a modal. See
  [Configuration aids](settings-form.md#aids).
- `key` matches `^[a-z][a-zA-Z0-9_]{0,31}$` and is unique; `label` is 1 to 40 characters; `hint`
  (the example under the field) at most 80.
- `select` needs `options` (1 to 20, each a `value` and a `label` of at most 40 characters); its
  `default` must be one of the values. A `toggle` default is `true` or `false`.
- `list` (apiVersion 4) is a list the person builds with an "Agregar" button: each entry is a
  text line with an "Editar" button, and the dialog to add or edit one shows the list's `fields`
  (1 to 4, each with a `key`, `label`, a `type` of `text` or `url`, and optionally `hint` and
  `required`; no `default`). `max` (1 to 50, default 20) caps the entries. `kino.config.get(key)`
  returns an array of objects `{ [field.key]: string }`, trimmed, without all-blank entries; an
  empty list is `undefined`. A `required` list needs at least one entry. The `url` fields of the
  entries become hosts your plugin may reach, exactly like a `url` setting (so `hosts` may be `[]`).
  ```json
  { "key": "sources", "label": "Direcciones", "type": "list", "max": 30,
    "fields": [ { "key": "url", "label": "Dirección", "type": "url", "required": true },
                { "key": "category", "label": "Categoría", "type": "text" } ] }
  ```
- **A `url` setting has no `default`**: a server the person types becomes a host your plugin may
  reach, so only the person can choose it. A manifest with a `default` on a `url` setting is
  refused; put an example address in `hint` instead.
- **A `required` setting with no value** stops every call to your plugin before it runs: the plugin
  shows "Falta configurar", its Home rows are not asked for, and anything the person opens from it
  says "Configura &lt;name&gt; en Ajustes ▸ Plugins" (on a phone, "… en Mis plugins (botón Plugins) ▸ Agregar plugins") with a button to that screen.
- **Passwords** are stored encrypted on the device. Your code can read them (it has to send them),
  which is why the consent screen says "Este plugin usa tu usuario y contraseña". Kino never writes
  any setting to its log; do not do it yourself.
- **Changing any setting** closes your plugin's sandbox, deletes its cookies and its cached Home
  rows, so the next call starts a new session with the new values. `kino.storage` is **not** cleared:
  if you keep a token there, key it by the user and server it belongs to (the cookbook does).
- Uninstalling deletes the settings, passwords included.
- From apiVersion 6 the form can also show a status, run action buttons and check values before saving,
  and settings travel between the person's devices: see [The settings form](settings-form.md).

## The person's own servers { #own-servers }

A `url` setting is how a plugin talks to a server that is not on the internet: a media server at
home, for instance. **The server the person types becomes one more host your plugin may reach**,
exactly as typed: its scheme (`http` is allowed here, because home servers rarely have a
certificate), host and port. Nothing else on that machine or network is allowed, redirects from it
may only go to the same server or to your declared `hosts`, and your stream and image URLs may point
at it. The consent screen warns "Se conectará a los servidores que escribas en su configuración", and
Ajustes lists what each plugin reaches ("Se conectará a: …").

A plugin whose **only** reach is that server (it never calls a site of its own) declares
`"hosts": []` from `"apiVersion": 2`, as long as it has at least one `url` setting: the consent
screen then lists no host at all, only the line about the servers the person types, and Ajustes says
"Se conectará solo a los servidores que escribas en su configuración" until one is typed. An empty
`hosts` with no `url` setting is refused (`El campo "hosts" solo puede estar vacío si el plugin
tiene un ajuste de tipo "url"`), and on `"apiVersion": 1` it is refused as always. (Kino never lists
a host under the reserved `.invalid` domain either, the placeholder older manifests used.)

Only the scheme, host and port count: any path on that server is reachable, and
`kino.config.get` returns the value as typed. Kino refuses, with a message under the field, a value
that is not an `http`/`https` URL, or whose host is `localhost`, a loopback address (`127.0.0.1`,
`::1`), a link-local one (`169.254.x.x`, `fe80::`) or `0.0.0.0`. Addresses in the person's own network (`192.168.x.x`,
`10.x.x.x`, a `.local` name) are allowed: that is the point.

## Declaring an insecure host (apiVersion 2) { #insecure-host }

A `hosts` entry can also be an object, for a site of yours that has no certificate:

```json
"hosts": ["archive.org", { "host": "cdn.example.org", "insecureHttp": true }]
```

This needs `"apiVersion": 2`. `insecureHttp: true` is the only thing it can carry beyond `host`, and
it marks the only *declared* hosts (not the person's own server, above) allowed over plain `http`:
`kino.fetch`, a `Stream`'s `url`, its `subtitles`, its `audioTracks` and a `drm` block's `licenseUrl`
all accept `http://cdn.example.org/…` once it is declared this way, and every redirect hop is judged
by the same rule. Every other declared host stays https-only, `https` keeps working on the insecure
one, and the host is matched exactly: `sub.cdn.example.org` is not covered. The same rules as a plain
string still apply (public DNS name, no `*`, no IP, nothing private/LAN; a name that resolves into
the person's own network is still refused) plus one more: **no `*.` wildcard** — an insecure host is
named exactly. The consent screen shows it in red, "Conexión sin cifrar con cdn.example.org", and an
update that newly marks a host this way waits for approval like a brand new host would. See
[A site of yours without a certificate](cookbook.md#insecure-site).

## Downloads (apiVersion 2) { #downloads }

Declare `"download"` in `capabilities` (with `"apiVersion": 2`) and Kino offers your titles for
offline viewing: "Descargar" on the info page and "Guardar en el dispositivo" in the library, on
phones (Kino never downloads on a TV). Nothing extra to export. When the person saves a title, Kino
calls your `resolve(ref)` when the download actually runs, exactly as playing would, and saves the
`Stream` as **one file**, with your `headers` on every request, through the same host gate as the player
for that stream: https on your `hosts` or the person's own server -- or any public host when your
manifest has [`streamHosts: "any"`](#stream-hosts) or the person gave your plugin the
[broad video permission](contract.md#broad-video) -- every redirect hop checked, never the home
network. A download never asks about a host. A server the gate refuses ends the download for good
(no "Reintentar": it is not network trouble), with a sentence that names the server; when it is one
that playing would have asked about, the sentence says to play the title once to approve it, and
after that a new download works.
Your `subtitles` are saved next to it. `audioTracks` are **not** saved: the offline copy has
only the audio inside the video file, so a source that dubs through separate tracks is heard in its
main audio when offline.

What downloads, and what does not:

- A stream you serve yourself ([`byteSource`](bytes.md#byte-source), `{ source: "plugin" }`) downloads too, from Kino 1.2.0
  or later, when your plugin declares `download`: Kino reads the whole `size` from your `read`, in your
  [`reading.chunkBytes`](bytes.md#reading), one chunk ahead, from a session of its own that neither takes one of the
  playing streams nor holds back your pictures. What is saved is the stream `resolve` answered (not one of its
  `alternatives`), with its `subtitles` and `skip`. The file is **saved encrypted and plays only in Kino, on that device**:
  the row says so, it is never cast or sent to a TV, and copied elsewhere it opens nowhere. That is a lock on the file, not
  DRM. It is for video only: an `audio/*` stream, a playlist or manifest (by its `mime` or its first bytes) and a live
  channel are refused as not downloadable. A retry continues where it stopped while `size` is the same; another `size`
  starts over. A `read` that fails ends the download with your own sentence.
- A progressive file (`mp4`, `mkv`, `webm`, `ts`, …) downloads. The saved file takes its extension
  from your `mime` when you give one, else from the URL, else `mp4`; the player sniffs the bytes anyway.
- An HLS VOD stream (`.m3u8`, an `mpegurl` `mime`, or a response that turns out to be a playlist)
  downloads too, saved as one file: MPEG-TS segments become a `.ts`, fMP4 ones (`EXT-X-MAP`) an
  `.mp4`. From a master playlist Kino takes the highest variant up to 1080p whose audio is inside the
  video; AES-128 keys and byte ranges are handled, and your `headers` go on the playlists, the key
  and every segment. At an `EXT-X-DISCONTINUITY` the segments are kept as they are (the timestamps
  restart there and the player follows; seeking right at the splice may land a little off), unless
  the video or audio format changes at it (e.g. H.264 → HEVC, a track added or gone): that is
  refused like below. Metadata streams (ID3, SCTE-35, private data) don't count as a change, and the
  same formats arriving under other stream numbers (PIDs) after the splice are written back under the
  first segment's ones, so the saved `.ts` plays to the end. A retry resumes at the first missing
  segment when it gets the same content (same variant, same first bytes), even from another CDN;
  different content starts over.
- Audio (Kino 0.9.54, apiVersion 8 [`music` and `podcast` items](contract.md#music-podcasts)):
  progressive audio files and audio-only HLS download too, and a downloaded album plays offline in the
  audio player.
- What cannot be saved ends as "Este contenido no se puede descargar" ("Este video no se puede
  descargar" up to Kino 0.9.53), a final state with no
  "Reintentar" (it would refuse the same way) that the person can only remove, and the partial file
  is deleted: a DASH or Smooth manifest (`.mpd`, `application/dash+xml`, …), a live HLS playlist (no
  `EXT-X-ENDLIST`), SAMPLE-AES or any DRM key, a key that is not 16 bytes or does not decrypt, an
  empty segment (asked for 3 times first), a master whose every video variant needs a separate audio
  rendition (Kino does not save a silent video), a DRM-protected stream and a live channel (a live channel never even shows a download button, also in
  a plugin that declares both `channels` and `download`). Subtitle renditions inside the
  playlist are not saved (your `subtitles` are). There is no separate "resolve for download" call:
  if your source offers DASH and also a file or HLS, prefer those, or accept that those titles play
  but do not download.
- The queue downloads one title at a time, so a `ref` may wait a while before `resolve` is called:
  keep something stable in it and look the fresh link up inside `resolve` (as recommended in
  [The contract](contract.md#id-and-ref)). A retry resumes the partial file even when your URL
  changed. A `resolve` the queue makes that times out fails that download only: it does not count
  toward the three timeouts in a row that switch your plugin off ("No responde"), which only calls
  made for the person on screen do.
- A plugin that is disabled, waiting for its settings, or uninstalled downloads nothing: its titles
  show no download button, and a title already queued fails with "Este plugin ya no puede descargar
  videos". Files already downloaded keep playing offline and stay removable in Descargas, whatever
  happens to the plugin afterwards.

Declaring `download` shows "Puede descargar videos para verlos sin conexión" on the consent sheet,
and an update that newly declares it waits for the person's approval ([Publishing](publish.md#updates)).
