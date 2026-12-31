# Test it locally

The Node kit is the `sdk/` folder of the example plugins ([where to get it](first-plugin.md#get-the-sdk)), and it is
also on its own in [kinotvapp/kino-plugin-sdk](https://github.com/kinotvapp/kino-plugin-sdk):
`run.mjs` (run one function), `validate.mjs` (check a plugin the way Kino does), `init.mjs` (scaffold
a new one), `kino-shim.mjs` (the `kino` API in Node), `contract.mjs` (the rules, read from
`contract.json`), `seal.mjs` (seals a [secret](manifest.md#secrets) for your manifest, and `--keygen`/`--sign` for a [signed plugin](signed.md)) and
`guide-tables.mjs` (regenerates the guide's tables) and `ui-tables.mjs` (regenerates the screen components' tables). There is nothing to
install. It needs Node 18 or newer (checked on 18.20, 20.11 and 24.14); `node --test sdk/test/kit.test.mjs`
runs its own tests. The game kit has its own: `node --test sdk/test/game-*.test.mjs` (see [Kino Games](games.md#kit-tests)). From Kino
1.1.0 the kit also ships `dev.mjs`, which pushes your plugin to a device over adb, and `mcp/`, an [MCP server](mcp.md) for
your AI assistant.

!!! tip "Try it on the device too: developer mode (Kino 1.1.0)"
    `npm run push -- --watch` (or `node sdk/dev.mjs push --watch`) packs your plugin, installs it on the phone or TV connected
    over adb and pushes it again every time you save; the open screen or game reloads by itself. Switch it on in **Ajustes ▸
    Ajustes de todos los perfiles ▸ Plugins ▸ Modo desarrollador de plugins**. All the detail:
    [Plugin developer mode](dev-mode.md).

```
node sdk/run.mjs ./plugin.js search "metropolis"
node sdk/run.mjs ./plugin.js home
node sdk/run.mjs ./plugin.js browse films 2
node sdk/run.mjs ./plugin.js episodes 'Dragnet1951'
node sdk/run.mjs ./plugin.js resolve 'Dragnet1951|Dragnet/Season 1/Dragnet (1951) - S01E01 - The Human Bomb.mp4'
```

The first argument is your entry file (or the folder that holds `kino-plugin.json`), then the
function, then its argument: the text to search for, the `ref` for `episodes` and `resolve`, or the
`ref` and an optional cursor for `browse`. The runner reads your manifest, provides the `kino`
global, calls that one function the way Kino does, **checks the answer with the app's rules** and
prints what Kino would keep as JSON on stdout; every entry Kino would drop is reported on stderr with
the reason (`--raw` prints your answer untouched). Logs, `console.*` and errors go to stderr, so you can
pipe the result (`... | head -30`, `... | jq`). The exit code is 0 on success, 1 when your code
throws and 2 when the command is wrong. The runner only runs functions your manifest declares.

- `--config key=value` (repeatable) sets a setting; the runner also reads `sdk/config.json`
  (`{ "server": "http://192.168.1.10:8096", "user": "ana" }`; keep it out of git). A required setting
  with no value stops the run with `auth_required`, as in the app.
- `--record fixtures.json` saves every `kino.fetch` answer; `--replay fixtures.json` answers from that
  file only, with no network. Record once, then your tests run offline and always the same (the
  scaffold's `test/plugin.test.mjs` does exactly that).
- `--device tv|phone` (or `KINO_DEVICE=tv`) sets what [`kino.device`](kino-api.md#device) says, to try the TV side of your
  plugin; the default is `"phone"`. Any other value stops the run.
- `KINO_TYPE=movie|series|music|podcast|any` sets the `type` of the search (default `any`; `music` and `podcast` are
  [apiVersion 8](contract.md#music-podcasts), Kino 0.9.54).
- To fill the other fields of the query, pass the whole query as JSON:
  `node sdk/run.mjs ./plugin.js search '{"q":"dragnet","type":"series","year":1951}'`
  (`season`, `episode`, `tmdbId` and `year` are `0` otherwise).
- Under the Node kit `kino.storage` is a file named `.kino-storage.json` and the cookie jar
  `.kino-cookies.json`, both next to your manifest. Add them to your `.gitignore`. Delete them to
  start from scratch. A plugin with `secrets` also reads `.kino-secrets.json` from the same folder
  ([below](#secrets)). `node sdk/init.mjs` already lists all three in the scaffold's `.gitignore`.
- `node sdk/validate.mjs <folder>` checks the manifest with every rule of [the manifest](manifest.md)
  (the same Spanish messages the app shows) and that each declared capability is exported, and prints the
  consent sheet's extra lines as the person will read them (the red ones, an `insecureHttp` host,
  `"liveStreamHosts": "any"` or `"streamHosts": "any"`, marked "(en rojo)"; `secrets` adds "Usa
  datos sellados por su autor", with a note that only the app can check which repository they were
  sealed for);
  `--run <function> [argument]` also runs it and lists what Kino would drop. With
  `--run liveCategories`, every declared playlist is downloaded and parsed too: one that cannot be
  downloaded or parses to 0 channels is a problem, and its discarded entries are listed. With
  `--run meta <ids>` it asks your `meta` ([below](#meta)). `--run section [tab]`, `--run categories`,
  `--run settingsStatus`, `--run action <key>` and `--run validateSettings '<json>'` (apiVersion 6) run them as `run.mjs`
  does and as the app reads them: the section and categories with their drops, each status line and its missing ones,
  what an action shows (and whether it refreshes or clears settings), and whether the save is accepted. A call the app
  never makes is a problem: no `"section"` in the manifest, `categories` without apiVersion 6 and `browse`, an action
  key no `action` setting has, a function not exported, or a `validateSettings` answer Kino cannot read. Exit code 0
  means Kino would accept it.
- The `sdk/` folder does not have to live in your repository. Copy it anywhere and run
  `node /path/to/sdk/run.mjs ./plugin.js ...`.
- A stack trace names a temporary `plugin.mjs`: the runner loads a copy of your file so that Node
  treats it as an ES module whatever its version and `package.json` say. The line numbers are your
  `plugin.js`'s.

## Copy the kit into a new plugin { #copy-the-kit }

A repository made with **Use this template** already has the kit. When you start from `node sdk/init.mjs` instead, copy the
kit next to the new plugin's `kino-plugin.json`: the folder `sdk/` and the file `contract.json` (the kit looks for it next to
`sdk/`: both are required; `kino.d.ts` is optional, only for your editor's typings, since the kit never reads it). Leave out `sdk/test/`: those are the kit's own tests (more than 60 files),
useless in a plugin, and a bare `node --test` would run them. Copy without it, or delete it afterwards:

```sh
cp -r kino-plugin-sdk/sdk kino-plugin-sdk/contract.json kino-plugin-sdk/kino.d.ts my-plugin/
rm -rf my-plugin/sdk/test        # PowerShell: Remove-Item -Recurse -Force my-plugin\sdk\test
```

A plugin made from a template carries `sdk/test/` too: delete it the same way. Nothing in `sdk/` reads `sdk/test/` when it
runs; your plugin's own tests live in `test/`, and you run them by name (`node --test test/plugin.test.mjs`).

## Sealed secrets (apiVersion 4) { #secrets }

The kit can never open a seal: it has no private key. So it reads the plain values straight from
`.kino-secrets.json` next to your manifest (`{ "apiKey": "..." }`; keep it out of git, as the
scaffold's `.gitignore` does) and simulates every rule of [`kino.secret`](kino-api.md#secret): the
markers, the substitution inside `kino.fetch`, the manifest-hosts-over-https check on every hop, the
`kino.crypto` restrictions and the redaction of what comes back. `--record` never writes the plain
value to a fixtures file either: a canonical placeholder stands in for it, so a committed recording
never carries a secret however it is replayed later.

To make the seal itself: `node sdk/seal.mjs --repo owner/repo --name apiKey`, then type the value at
the hidden prompt (or pipe it on stdin). Seal for the repository people will install from, and test
the sealed build in the app installed from its default branch, with no `@ref`
([why](manifest.md#secrets)).

## Signed plugins (apiVersion 5) { #signing }

`validate.mjs` checks a [signed plugin](signed.md) the way Kino does: the `signature` field's shape,
the signature itself against your entry file (`--repo owner/repo[/folder]`, or the folder's GitHub
`origin` when you omit it), that no `*.pem` is tracked by git, and it prints the author key's
fingerprint and the consent line "Firmado por su autor". It also refuses `"entry": "./plugin.js"`
(Kino 0.9.45 and older do not install it) and warns when `hosts` has more than 20 entries (Kino 0.9.44
and older refuse that). Sign again after every change to the entry file or the `version`.

## Live channels (apiVersion 3) { #live }

The `channels` exports run through `live`, with the plugin folder first:

```
node sdk/run.mjs . live categories
node sdk/run.mjs . live channels noticias
node sdk/run.mjs . live channels noticias 2
node sdk/run.mjs . live guide canal1,canal2
node sdk/run.mjs . live search noticias
node sdk/run.mjs live playlist https://iptv-org.github.io/iptv/countries/co.m3u
node sdk/run.mjs live playlist ./lista.m3u --epg ./guia.xml.gz
```

- `live categories` calls `liveCategories()` and prints what Kino keeps. Then, for each `{ playlist }`
  in the answer, it downloads the list as the app would (your `headers`, your `hosts` or the person's
  server only, every redirect too) and prints, on stderr, the same summary as `live playlist` and
  the list's groups as the categories people will see.
- `live channels <categoryId> [cursor]` calls `liveChannels({ categoryId, cursor })`, then plays the
  first channel that has a `ref` and no `stream` the way Kino would: it sends that `ref` to
  `resolve()` and checks the answer as a live channel's (so `"liveStreamHosts": "any"` applies). With
  `validate.mjs --run liveChannels`, a refused answer there is a problem.
- `live search <query>` calls `liveSearch({ query })`, prints the channels Kino keeps (at most 100)
  and plays the first one with a `ref` like `live channels` does.
- `resolve <ref> --live` checks a `resolve()` answer as a live channel's. Without `--live` the kit
  cannot know the `ref` is a channel's and applies the strict rule; when only that stops the URL
  and your manifest has `"liveStreamHosts": "any"`, it says "si este ref es de un canal en vivo,
  prueba con --live".
- `live guide <id,id>` calls `guide()` with those ids and a 24-hour window starting two hours ago.
- `live playlist <url|file>` needs no plugin: it reads any M3U list with Kino's own rules and prints
  `N canales en M categorías; K entradas descartadas; L ocultas (adultos)`, the categories, and the
  first 20 channels as `group › name  url`. With `--epg <url|file>` it also shows what each of those
  20 has on now, or "sin guía". A guide that declares a DOCTYPE is refused, as in the app, and the
  command says so: "La guía declara un DOCTYPE; Kino la rechaza por seguridad". Use it on a list
  before you write a line of plugin.

The kit reads lists and guides with `sdk/live-playlist.mjs`, a copy of the app's readers pinned to
the same test files (`docs/plugins/fixtures/live` in Kino's repository): what it keeps is what Kino
keeps.

## What's new in apiVersion 6 { #api6 }

```
node sdk/run.mjs . section [tab]                  # needs "section" in the manifest
node sdk/run.mjs . categories                     # needs the browse capability
node sdk/run.mjs . theme                          # your colors, their contrast ratios and fallbacks
node sdk/run.mjs . settingsStatus
node sdk/run.mjs . action logout
node sdk/run.mjs . validateSettings '{"email":"ana@x.co"}'
node sdk/run.mjs --within '<ref>' ./plugin.js search "texto"   # scopedSearch
node sdk/run.mjs ./plugin.js sign '{"url":"https://cdn.example/seg.ts","kind":"segment","ref":"<ref>","context":"<signContext>"}'
node sdk/run.mjs --retry conflict:1 ./plugin.js resolve '<ref>'  # or conflict:1:409
node sdk/validate.mjs . --run liveSearch noticias  # 18+ marks on liveSearch hits
node sdk/run.mjs ./plugin.js migrate '{"kind":"title","ref":"<old ref>"}'
```

`run.mjs` shows what Kino would drop as `[dropped by Kino]` (`clearSettings`, `alternateHosts`), prints
what the person would read for a [`userMessage`](contract.md#user-message) (or why it would not be
shown), and `validate.mjs` warns about `debug` before publishing, about a `scopedSearch` that never reads
`within` and about a plugin that uses `kino.crypto`'s key pairs without `"apiVersion": 6`. The pages:
[The settings form](settings-form.md), [Signing every request](signed-streams.md),
[Moving saved titles](migrate.md), [Section, categories and colors](section-theme.md),
[Logs and telemetry](diagnostics.md).

## Describing titles (`meta`) { #meta }

```
node sdk/run.mjs . meta tt1254207 tmdb:10378        # apiVersion 6, "meta": Kino's verdict field by field and the info page
node sdk/validate.mjs . --run meta tt1254207        # the same, as a check; null is a note, not a problem
```

From Kino 1.2.0 (not released yet) the kit also tries [`metaMany`](contract.md#meta-many)
(`node sdk/run.mjs . metaMany tt0133093 tt0944947 series`), [`trailer`](trailer.md) (`node sdk/run.mjs . trailer <ref>`) and
[Home sections](home-sections.md) (`node sdk/run.mjs . homeSection <id> --tab movies --light`).

`meta <ids> [movie|series]` calls your `meta()` with the query Kino builds for a title another source listed,
`{ type, ids: { imdb?, tmdb?, kitsu?, mal?, anilist? }, id?, lang? }`: `tt…` is `ids.imdb`, `tmdb:N` `ids.tmdb`, and
`kitsu:N`, `mal:N`, `anilist:N` set that id and the query's `id` (the source's own id, as for a Stremio anime);
`lang=xx` (default `KINO_LANG`, else `es`), `id=<source id>`, or the whole query as JSON. It never takes a `ref`: Kino
describes a title by its ids, whatever plugin listed it, and asks nobody about a title with none. The call gets Kino's
6 s; past them the kit stops waiting, as the app does. On stderr: the query, your answer as you returned it, Kino's
verdict field by field (`✓` kept, `~` cut or partly kept, `✗` dropped, `·` absent, `-` ignored, with the reason for each
dropped entry), then how the info page would use it; on stdout, what Kino keeps (`null` when it is no answer). If the
manifest declares `meta` and the entry does not export it, the runner says Kino refuses the install. A shortened run
against the [own-server reference plugin](examples.md#reference-plugin) (Tu servidor 1.5.0, its `server.mjs` running):

```
$ node sdk/run.mjs --config server=http://192.168.1.50:8096 --config user=ana --config password=s3cr3t . meta tt1254207 tmdb:10378
meta({"type":"movie","ids":{"imdb":"tt1254207","tmdb":10378},"lang":"es"})
the plugin answered:
{ … }
Kino's verdict, field by field:
  ✓ title           kept: 14 characters; the page keeps the source's own title, this one is not shown
  ✓ overview        kept: 73 characters; the synopsis when the title's own plugin has none (HTML tags stripped)
  ✓ poster          kept: http://192.168.1.50:8096/img/poster/bbb.png (a server the person typed); used when the title's own plugin has none
  ✓ backdrop        kept: http://192.168.1.50:8096/img/backdrop/bbb.png (a server the person typed); used when the title's own plugin has none (a landscape picture)
  ✓ year            kept: 2008
  ✓ genres          kept: 2 of 2: Animación, Comedia
  ✓ runtimeMinutes  kept: 10; shown only for a movie (a series' runtime is per episode)
  · episodes        absent: not given
  ✓ logo            kept: http://192.168.1.50:8096/img/logo/bbb.png (a server the person typed); drawn instead of the title's name at the top of the page (Kino 0.9.51+)
  ✓ ratings         kept: 2 of 2: imdb 6.4, letterboxd 3.4/5
  ✓ cast            kept: 2 of 2
{ … }
How the info page would use it (where the title's own plugin left the part blank; before what TMDB and AniList say):
  top: the logo http://192.168.1.50:8096/img/logo/bbb.png instead of the title's name (the name stays for TalkBack and comes back if the image fails)
  background: http://192.168.1.50:8096/img/backdrop/bbb.png
  poster: http://192.168.1.50:8096/img/poster/bbb.png
  info line: ★ <the page's score>  ·  IMDb 6.4  ·  Letterboxd 3.4/5  ·  2008  ·  10 min  (the IMDb rating is the ★ when the title's own plugin has no score)
  synopsis: Un conejo enorme y tranquilo contra tres roedores que no lo dejan en paz.
  genres: Animación, Comedia
  Reparto (only when TMDB has no cast): Ana Prueba, Luis Ensayo; character and photo are kept for later, not shown
  title: "Big Buck Bunny" is not shown (the page keeps the source's title)
Kino asks this plugin only about titles another source listed (never its own), with every other meta plugin at once: each field is told by the first of them that says it, the last installed first, within 6 s, remembered 30 minutes (200 titles)
logo, ratings, cast need Kino 0.9.51 or newer; an older Kino ignores them and uses the rest
```

A dropped part reads like `✗ backdrop        dropped: 192.168.1.4 is a private, local or reserved IP address: never the home network`,
and a list with bad entries like `~ ratings         partly kept: 3 of 4: …` followed by one line per entry. The same rules
run on the app's own test vectors (`docs/plugins/fixtures/meta/vectors.json` in Kino's repository), so what the kit keeps
is what Kino keeps.

`validate.mjs --run` also chains `meta`: with `--run search`, `browse`, `home` or `section` and the `meta` capability, your
`meta` is asked about the first title of the answer that carries `ids.imdb` or `ids.tmdb` (the way Kino builds the
query); what it drops is listed, and a throw or a timeout past 6 s is a problem.

## `kino.meta` and `kino.tmdb` (Kino 0.9.53) { #kino-services }

Both work in every function the runner calls, through the kit's stand-ins (any apiVersion):

```
KINO_META_FIXTURE=meta.json node sdk/run.mjs . home        # kino.meta answers from meta.json; without it, null
KINO_TMDB_KEY=<your TMDB key> node sdk/run.mjs . home      # kino.tmdb asks TMDB with YOUR key where Kino uses its own (or "tmdbKey" in sdk/config.json)
KINO_TMDB_FIXTURE=tmdb.json node sdk/run.mjs . search matrix   # kino.tmdb answers offline from tmdb.json
```

- `meta.json` maps `"<type>:<idKey>:<value>"` or `"<idKey>:<value>"` (`"movie:imdb:tt0133093"`, `"tmdb:1399"`) to an
  answer; the first id of the query with an entry answers, else `null` (Kino's own TMDB/AniList lookup and the person's
  other plugins do not exist in Node).
- `tmdb.json` maps `"<path>?<params sorted by name, URL-encoded>"` or just `"<path>"` to TMDB's body
  (`"/trending/movie/week?language=es-MX"`); a fixture stands in for TMDB and for a key, and a path it lacks
  answers `not_found`.
- Your key stands in for Kino's own, under Kino's limit for its key (20 calls per 10 s); the kit has no person's key to
  fall back to, so past that limit it throws `rate_limited`.
- Without a key or a fixture, `kino.tmdb` throws `no_tmdb_key`, as a Kino build without a key of its own does for a person
  who has none, and the runner prints the sentence Kino would show. Your key is never printed.
- Validation, rate limits, the cache and the error codes are the app's ([`kino.meta`](kino-api.md#meta),
  [`kino.tmdb`](kino-api.md#tmdb)); `node sdk/validate.mjs` warns when your code calls either without
  `typeof kino.<name> === "function"` (older Kino has neither). Samples of both files are in
  `docs/plugins/fixtures/kino-services/` of Kino's repository.

## `kino.device` and `kino.seed` (Kino 0.9.55) { #device }

The kit has both. `kino.device` is `"phone"` unless you pass `--device tv` (or set `KINO_DEVICE=tv`), so you can run your
plugin once as each. [`kino.seed`](kino-api.md#seed) sends nothing anywhere: it applies the same filter as the app
(the contract's `kinoSeed` keys and limits) and logs which keys Kino would keep, never their values, because they are
tokens; with no `"telemetry"` in your manifest the line says the app would send nothing.

## apiVersion 13 (Kino 0.9.74) { #api13 }

The kit knows apiVersion 13, which Kino supports from 0.9.74 ([What's new](changelog.md#v13)):
`validate.mjs` checks the six new capabilities (each refused below 13, `read` required with `byteSource` and `image`
with `imageSource`) and the settings form's `qr` type with its `refreshMs`. What each one does in the kit:

- **`kino.ws`** runs over Node's global `WebSocket` with the app's rules: `wss://` only, a declared host on port 443, no
  IP literal or local name, 4 sockets, the frame cap, `hex`/`base64` frames accepted and refused word for word like the
  app. Swap `globalThis.WebSocket` for a fake to test offline ([an example](bytes.md#testing)).
- **`byteSource`**: `run.mjs . resolve` accepts a `{ source: "plugin", handle, size, mime }` answer with the app's rules;
  `node sdk/run.mjs --size <total bytes> . read <handle> <offset> <length>` calls your `read` as Kino's proxy does and
  prints the byte count, the sha256 and the first bytes; `askRead(plugin, manifest, stream, offset, length)` does the same
  from a test ([Sockets and plugin-served bytes](bytes.md#testing)).
- **`kino.catalog`** is the app's catalog in memory, for one run: the same answers and errors (both run the same shared
  test vectors), with the file size estimated instead of measured.
- **`storageLarge`** gives `kino.storage` the 16 MB, 2 MB per value and 1,000-key limits of the app.
- **`kino.qr.scan`** needs a fake: `createKino(manifest, { qrScan: async ({ title }) => "text" })`; without one, or with
  `--device tv`, it fails with `unavailable`. It checks where the call comes from like the app ([QR codes](qr.md#kit)).
- **`imageSource`**: `checkOutput` keeps or drops a reference like the app, and `askImage(plugin, manifest, ref)` from
  `sdk/kino-shim.mjs` asks your `image` the way Kino does ([Images from the plugin](images.md#kit));
  `node sdk/run.mjs --out poster.jpg . image <handle>` writes what it answers.
- **`kino.crypto`**'s byte operations (`aesIge`, `aesIgeVerify`, `modPow`, `gunzip`, `convert`) give the app's answers.
  They depend on the Kino version, not on your manifest, so the kit offers what its own contract has: feature-detect each
  one in your plugin (`typeof kino.crypto.convert === "function"`).
- **`init.mjs --with byteSource,images,catalog,socket`** (any of them) scaffolds an apiVersion 13 plugin that declares
  those capabilities, with a working, commented example of each (`read`, `image`, `kino.catalog`, `kino.ws`).

## apiVersion 14: screens, panels, jobs and shared results { #api14 }

!!! note "Available with Kino 0.9.74"
    Available from Kino 0.9.74. The kit knows all of it.

[Screens](screens.md), panels in screen mode, tabs you contribute to another plugin's panel,
[background jobs](jobs-and-shared.md#jobs) and `kino.shared` have their own commands:

```
node sdk/validate.mjs <folder>                                    # the manifest, the exports, every consent line, enhancements
node sdk/run.mjs <folder> screen                                  # the tree as Kino reads it (aliases resolved, drops logged)
node sdk/run.mjs --device tv <folder> screen                      # as a TV
node sdk/run.mjs --state '{"inputs":{"q":"dune"}}' <folder> screenEvent search
node sdk/run.mjs --context '{"route":{"name":"categories","params":{},"args":{"from":"categories"}}}' <folder> screen
node sdk/run.mjs <folder> panel <ref>                             # a panel (legacy or screen format)
node sdk/run.mjs --state '{}' --screen <folder> panelAction <ref> <name> press
node sdk/run.mjs --foreign latino:Latino <folder> panel <ref>     # a tab you contribute to another plugin's title
node sdk/run.mjs --device phone <folder> job refresh manual       # one job run, with Kino's caps
node sdk/run.mjs --device tv <folder> screen                      # ...then read what the job shared, as the TV
node sdk/run.mjs <folder> shared                                  # what the simulated phone and TV hold
```

`run.mjs` prints the tree after Kino's rules (with the older names Kino reads internally, the per-size values resolved in
`byClass`), every dropped node and field, and the answer's fields; `validate.mjs` checks the tree and `go` objects like
the app, and reports every [`enhancements`](enhancements.md) block Kino would drop as a problem. The environment
variables `KINO_LIBRARY_FIXTURE`, `KINO_LIBRARY_REVOKED`, `KINO_ROOM_REVOKED`, `KINO_PLAYER_CONTROL_REVOKED`,
`KINO_AI_REPLY`, `KINO_AI_ERROR` and `KINO_AI_REVOKED` play the person's data and choices. In `node --test` files,
import the kit's helpers (`createKino`, `createKitRoom`...) as the examples' tests do
([kino-plugin-news](https://github.com/kinotvapp/kino-plugin-news),
[kino-plugin-watch-party](https://github.com/kinotvapp/kino-plugin-watch-party)). The shared case files in `sdk/test/`
(`screen-cases.json`, `room-cases.json`, `job-cases.json`, `ai-cases.json`, `shared-cases.json`,
`player-control-cases.json`, `panel-foreign-cases.json`, `qr-origin-cases.json`) are the very cases the app's tests
run. More in [Screens: testing with the kit](screens.md#testing).

## apiVersion 15: identity, notices and stores { #api15 }

Arrives with Kino 0.9.77. The kit already checks and runs all of it with the app's rules:

- **`identity`**: `kino.identity.telegram` answers with a fake account: `KINO_IDENTITY_TG=<id|none>`,
  `KINO_IDENTITY_TOKEN`, `KINO_IDENTITY_AUTHOR` and `KINO_IDENTITY_REVOKED=1`. Only inside a call the person started
  (`screen`, `screenEvent`, `panelAction`). The kit gives the `token` to any author, like a debug build of Kino. [Identity](identity.md#kit).
- **`notifications`**: `kino.notifications.post` and `clear` write to `<folder>/.kino-notices.json`;
  `node sdk/run.mjs . notifications` prints it and `KINO_NOTIFICATIONS_REVOKED=1` simulates the person switching it off.
  [Notices in the bell](notifications.md#kit).
- **`pluginStore`**: `node sdk/run.mjs <folder> storeSync [--since <ms>] [--state '<json>']`, `storeList [popular|recent]
  [category]` and `storeSearch "<q>" [category]` print the answer as Kino's index would keep it and tell you on stderr
  what Kino would drop. `node sdk/init.mjs my-store --store local|live` scaffolds a store.
  [Plugin stores](plugin-stores.md#kit) and [Example stores](store-examples.md).
- **`kino.library`**: on a watched series, `season` and `episode` (the latest chapter played, only when its source numbered
  it); never on a movie. With `KINO_LIBRARY_FIXTURE`.

## apiVersion 16 to 18: coins, your month and app themes { #api16 }

- **`kino.coins`** (apiVersion 16): a pretend balance with the app's gates (the capability, the calling export, 30 calls a
  minute). `KINO_COINS_BALANCE=<n>` sets the starting balance (5 by default; each `give` lowers it by one),
  `KINO_COINS_DISABLED=1` is the person's Kinos switch off (`disabled`) and `KINO_COINS_REVOKED=1` a revoked approval
  (`permission_denied`). [`kino.coins`](kino-api.md#coins).
- **`kino.library.stats`** (apiVersion 17): answered from `KINO_LIBRARY_FIXTURE` like `watched` and `saved`;
  `KINO_LIBRARY_REVOKED=1` simulates the switch off. A screen's `enableJob` answer is checked (`run.mjs` says on stderr when Kino
  would drop it, for example below apiVersion 17).
- **`appThemes`** (apiVersion 18): `node sdk/validate.mjs .` checks the format with the app's parser and prints each theme's
  warnings for the phone and the TV (`appThemes <id> (tv): …; Kino's is used`). `node sdk/run.mjs --context
  '{"activeTheme":"<id>"}' . screen` draws your presentation screen with a theme on, and `screenEvent <name> --trigger tap`
  says what Kino does with a `go.useTheme` or `go.setExperience` in the answer. The kit draws no colours: check the look in
  Kino. [App themes](themes.md#kit).

## apiVersion 20: the plugin protocol { #api20 }

The whole workflow, with examples, is in [the plugin protocol](protocol.md#kit). In short:

- **Scaffolds**: `node sdk/init.mjs my-provider --kind provider` (provides-only, a door with a call and a stream, its test) and
  `node sdk/init.mjs my-consumer --kind consumer --repo owner/name --door <door> --call <call>` (a screen-only consumer, `"hosts": []`: a screen
  with the install gate, one compact bar, a detail route, the error codes and a stream switch, tested against
  `test/provider`: a **stand-in** with the same door and call names, to replace with a copy of the real provider).
  `node sdk/init.mjs --help` lists the options; `--host <a host the screen really fetches from>` adds one, only if it fetches
  ([the consumer's `hosts`](protocol.md#consumer-hosts)).
- **A provider on its own**: `node sdk/run.mjs <provider folder> proto <door>.<call> '<arg json>'` and
  `proto <door>.<stream> ['<cursor json>']` go through the app's checks and error codes. Exit 0 with the answer, 1 with
  `✗ <code>: <message>`, 2 for a wrong command.
- **A consumer against a provider folder**: `node sdk/run.mjs --context '{"installed":{"kinotvapp/kino-plugin-tmdb":true}}'
  --provider ../kino-plugin-tmdb ./cine-trivia screenEvent play` answers every `kino.plugins.call` from the provider's
  `proto_<door>_<call>` exports, with the app's types, sizes, error codes and rate limits. `--provider` can be repeated;
  without it every call rejects with `provider_missing`. Without `installed` a gated consumer does nothing.
- **A stream**: `... screenEvent protocol tmdb.trending` polls the stream once and sends the `protocol` event
  `{ alias, stream, items }`; `--cursor '<json>'` polls from a cursor the provider already returned (try repeated items).
- **A route and a typed value**: `--context '{"installed":{…},"route":{"name":"detail","params":{"id":1}}}'` draws a
  pushed route; `screenEvent search "" '"tomate"' --trigger submit` sends a field's text (the value is the third word, JSON).
- **Error codes**: the kit provokes only `provider_missing` (no `--provider`) and `provider_failed` (the provider throws); the
  other codes are tested by drawing them, `--state '{"error":"timeout"}'` ([which codes](protocol.md#kit)).
- **Was a prop accepted?** The printed tree does not echo every flag (`dense` is not printed); a wrong value prints a
  `· dropped:` line (`appBar dense "yes" is not true or false, ignored`), so no `dropped` line means it was accepted, and
  `--raw` shows the tree as your plugin returned it.
- **The install gate**: `screen` gets `installed` with every `recommends` entry `false`; `--context
  '{"installed":{"kinotvapp/kino-plugin-tmdb":true}}'` draws it as if the provider were installed.
- **The English texts**: `--lang en` (the same as `"lang": "en"` in `--context`). `run.mjs` prints the Spanish ones otherwise.
- **The manifest**: `node sdk/validate.mjs .` checks `provides` and `consumes`, at the top level and inside
  `enhancements["20"]`, like the app; a declared call or stream without its `proto_` export fails it, and it warns about a
  consumed repository missing from `recommends`, an `everySeconds` outside 30..86,400, a `providesOnly` field and a
  placeholder host (`example.com`, `*.example.com`, `example.org`, `.test`, `.invalid`, `.example`; a screen-only consumer is
  told to declare none, `"hosts": []`).
- The kit serves a `consumes` entry with the first provider that has the door (it has no repositories, so it never checks your
  `repo`), and it does not apply the 18+ rule, the sealed-secret check nor the self-call refusal: see
  [the plugin protocol](protocol.md#kit) and [What the kit cannot copy](engine-limits.md#kit-protocol).

## apiVersion 22 and 23: progress and the player slot { #api23 }

`kino.progress` (apiVersion 22) keeps its elements in memory for the run, with Kino's checks and error codes. The player slot
(apiVersion 23) has its own two commands, with the same context switches as a panel:

```bash
node sdk/run.mjs <folder> playerSlot [ref]                       # the frame Kino keeps: declared order, refreshMs clamped
node sdk/run.mjs <folder> playerSlotAction <ref> <button id>     # what Kino does with a press: { openPanel, player, controlled }
node sdk/run.mjs --bare <folder> playerSlot                      # the context of a title Kino cannot share (no kind)
node sdk/run.mjs --live-channel tdt:la1:La 1 <folder> playerSlot - # an En vivo channel
```

`validate.mjs` checks the `slot` block and the two exports and prints the red line of a `fixed` element. See
[The player slot](player-slot.md#kit).

## Kino 0.9.88: getting ready ahead, live by clock { #v0988 }

```bash
node sdk/run.mjs <folder> prepare <ref>     # runs prepare(ref): what Kino does with it, or why it never calls it
node sdk/validate.mjs <folder>              # notes what "resolveAhead": true and an exported prepare mean, and warns
```

- `prepare <ref>` runs your [`prepare`](contract.md#prepare) with that `ref` and prints what Kino does with it (its answer is
  ignored), or warns that Kino never calls it (beside `"resolveAhead": true`, `catalogOnly` or `browser`, or without the
  `resolve` capability); past 15 s it warns that Kino stops waiting there.
- `validate.mjs` warns about a `resolveAhead` that is not `true` or `false`, or that sits beside `catalogOnly` or `browser`,
  in the words the app logs, and notes what a `true` that stands means. It does not check the rest of the rule: Kino resolves
  ahead only with an approved `"fetchHosts": "any"` and video from any server ([Getting a title ready ahead](contract.md#resolve-ahead)).
- [`kino.pluginApiVersion`](kino-api.md#plugin-api-version) is your feature apiVersion: your `apiVersion` or the highest
  `enhancements` key the kit applied.
- `clockLive` is not modelled yet: `resolve` checks the plain `url` ([Live by clock](live-channels.md#clock-live-older)).

## Text streaming (Kino 0.9.99) { #stream }

`node sdk/run.mjs <folder> screenEvent <name> --trigger tap` validates the answer's `stream` field with Kino's rules (`key`,
`request`, `format`, `pick`, `done`, `timeoutMs`) and prints what it would do. With `caps` that includes `"stream"`
(`--context '{"caps":["stream"]}'`) and the environment variable `KINO_STREAM_SSE=<SSE text>`, it simulates the stream with that
text and delivers the `done` event. [Text streaming](screens.md#stream). `run.mjs` also lists the tree's `lifecycle` events
([Lifecycle](screens.md#lifecycle)).

## What the Node kit does not reproduce { #differences }

Kino is the authority; the kit only approximates it so
you can iterate fast. Before you publish, install the plugin in the app and try it there. The
differences:

- `kino.html.select` throws (it uses Jsoup, which exists only in the app).
- The kit's XMLTV reader is a tolerant regex walk, not the app's XML parser. It gives the app's answer
  on every shared test guide, but on malformed XML in mid-document it may keep more than the app
  (which stops at the first error and keeps what it read up to there).
- The rejection trap of [Limits and engine quirks](engine-limits.md#rejection-trap): Node catches what Kino 0.9.49 and older would not.
- The globals Kino lacks (`setTimeout`, `fetch`, `Buffer`, ...) are missing in the kit too: your plugin
  runs in an isolated environment that holds only what Kino provides (`KINO_SDK_NO_SANDBOX=1` turns
  it off for debugging). Kino's `URL` has no punycode.
- The host, redirect and request-count rules are the same, and so are the cookie rules as far as
  Node's own parsing goes, but there is no refusal of names that resolve to private addresses, bodies
  are always read as UTF-8, and the 15 s timeout covers the wait for the response but not the
  download.
- The kit never asks about a host: an undeclared one fails as `host_not_allowed` even during
  `resolve` or `episodes`, where the app could [ask the person](kino-api.md#fetch). It has no broad
  video permission either; `"streamHosts": "any"` it does apply.
- The per-call time limits, the memory limit and the size caps on requests, answers and selectors
  are not enforced, except `meta`'s 6 s (Kino gives up silently there, so the kit says so).
- `kino.browser.capture` and `kino.browser.page` always answer `browser_unavailable` ([Hidden browser](browser.md)).
  The kit's `kino.browser.captureAll` is `true` and it checks the [Kino 0.9.54 capture options](browser.md#capture-all)
  as the app does (`invalid_request`) before answering that.
- `kino.lang` is always `"es-CO"`; the app's follows its language from Kino 0.9.54 ([`kino.lang`](kino-api.md#lang)).
- There is no `details` command: try the [`details`](contract.md#details) export (apiVersion 8, Kino 0.9.54) on a movie
  page in the app.
