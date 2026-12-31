# Build a plugin with AI

An AI coding assistant (Claude Code, Codex, Gemini CLI, Cursor, GitHub Copilot, Aider…) can write a
Kino plugin for you if it reads the rules first, **even if you cannot program**: you say which source
you want and try the result in Kino; the assistant writes the code, tests it with the kit and tells
you what to do at each step. This site publishes the rules in the shapes those tools read best:

| File | What it is |
| --- | --- |
| [`AGENTS.md`](https://kinotvapp.github.io/kino-plugins/AGENTS.md) | The instructions for the assistant: its role, what to read, the step-by-step workflow, the hard rules with their exact numbers, a checklist and the usual mistakes. Also in [the repository](https://github.com/kinotvapp/kino-plugins/blob/main/AGENTS.md). |
| [`llms-full.txt`](https://kinotvapp.github.io/kino-plugins/llms-full.txt) | This whole guide as one text file (English), plus `AGENTS.md`, `contract.json` and `kino.d.ts`. Built with the site, so it is always the same version as these pages. |
| [`llms.txt`](https://kinotvapp.github.io/kino-plugins/llms.txt) | The short index, in the [llms.txt](https://llmstxt.org/) format. |

!!! tip "Does your assistant speak MCP? Give it the kit as tools"
    Claude Code, Claude Desktop, Cursor, VS Code and any MCP client can use the **kit's MCP server**
    (`sdk/mcp/server.mjs`, zero dependencies): 9 tools to search and read these docs, look up the contract, create, validate,
    run and sign a plugin, and install it on your device (`kino_push`), 3 resources (`AGENTS.md`, `contract.json`, `kino.d.ts`) and 4 prompts (`new-plugin`,
    `debug-plugin`, `upgrade-api-version`, `new-game`). With it you need not paste this prompt: ask "build a Kino plugin for …". How to
    install it: [The SDK MCP server](mcp.md).

!!! tip "Try it on your phone or TV while it writes"
    With Kino 1.1.0 or later, switch on **Ajustes ▸ Ajustes de todos los perfiles ▸ Plugins ▸ Modo desarrollador de
    plugins** (Plugin developer mode) and adb debugging, and the assistant can install it with the `kino_push` tool (one push) or you run `node sdk/dev.mjs push --watch`: the plugin installs
    on the device and reloads every time it changes. See [Plugin developer mode](dev-mode.md).

!!! tip "Want to use a Nuvio scraper?"
    To **add** scrapers to Kino you do not need this prompt: Kino installs the scrapers of a Nuvio repository directly,
    converting them on the device. See [Nuvio scrapers](nuvio.md).

!!! tip "Want a plugin that finds its links through Nuvio scrapers?"
    That is a plugin of your own, and an assistant writes it well if it reads [Plugins that use Nuvio scrapers](nuvio-plugins.md)
    (`kino.nuvio`, Kino 0.9.71). Use [the short Nuvio prompt](#nuvio-prompt) or, in the prompt below, fill in the «Nuvio scrapers» line.

!!! tip "Want to use a Stremio addon?"
    You do not need this prompt either. In Ajustes ▸ Plugins, "Agregar plugin", choose **Stremio** and paste
    the address of the addon's `manifest.json`: Kino reads it and generates, on the device, a plugin that talks to the
    addon's server. See [Stremio addons](stremio.md).

!!! tip "Want to use a CloudStream plugin?"
    No prompt needed (Kino 0.9.54). In "Agregar plugin", paste the address of a CloudStream repository, or its short
    code, and Kino converts the plugins the person picks. **One thing to know: it needs an auxiliary app.**
    CloudStream code never runs inside Kino; it runs in a small separate app, the **CloudStream complement** (an extra
    APK). The first time, Kino offers to install it ("Instalar complemento"): it downloads it from the same servers as
    Kino's own updates, checks that it is Kino's copy (package, version, sha256 and signature) and Android asks for
    permission to install it. The complement has no internet permission: every request goes through Kino. Until it is
    installed, those plugins say "Necesitas el complemento de CloudStream" with a button to install it. See
    [CloudStream plugins](cloudstream.md) and [the complement](cloudstream.md#complement).

!!! tip "Want a plugin that uses another plugin's data, or offers its own to other plugins?"
    From Kino 0.9.81 plugins can use each other through Kino: one opens **doors**, another asks them (a movie trivia that
    takes its movies from the TMDB plugin, say). An assistant gets it right if it reads [The plugin protocol](protocol.md).
    Use [the short protocol prompt](#protocol-prompt).

!!! tip "Want to make a Kino Games game?"
    From Kino 1.1.0 a plugin can bring its own game: a local HTML page Kino opens full screen and offline, on the TV and on
    the phone. An assistant does it well if it reads [Kino Games](games-start.md) and the "Kino Games" section of
    `AGENTS.md`. Use [the short game prompt](#game-prompt), and give it the MCP servers in
    [Tools and MCP servers](games-tools.md#mcp) so it draws the sprites, builds the levels and finds 3D models.

## Before you start { #before }

You need five things. All are free except, sometimes, the assistant.

1. **A GitHub account** ([github.com/signup](https://github.com/signup)). Your plugin lives in a
   public GitHub repository; Kino installs it from there.
2. **Node.js 18 or newer** ([nodejs.org](https://nodejs.org/), the "LTS" version). It runs the test
   kit. To check, in a terminal: `node --version` must answer `v18` or a higher number.
3. **Git** ([git-scm.com](https://git-scm.com/downloads)), to download and upload the repository.
   Optional but handy: [GitHub CLI](https://cli.github.com/) (`gh`), with which the assistant can
   create the repository and set its topic for you (the first time, `gh auth login`).
4. **An assistant that can use the terminal**, that is, one that runs commands and reads what they
   answer:
    - in the terminal: Claude Code, Codex CLI, Gemini CLI, Aider;
    - in an editor: Cursor, or VS Code with GitHub Copilot in agent mode.

    **How to open a terminal:** on Windows, Start menu → type "Terminal" (or "PowerShell"); on a
    Mac, Cmd + Space → type "Terminal"; on Linux, Ctrl + Alt + T. Create an empty folder, go into it
    and start the assistant there.

    A chat in the browser, with no terminal, works too, but then you copy each command, run it and
    paste what it answers back into the chat.
5. **Kino on a phone or a TV**, to try the plugin for real before sharing it. With Kino 1.1.0 or later and adb debugging,
   [developer mode](dev-mode.md) installs it from your computer every time you save.

And one more thing: **the right to use the source.** A plugin can only reach what the person could
watch anyway; do not ask an assistant to get around a paywall, someone else's login or DRM.

## The prompt { #prompt }

Copy it (the copy button is at the top right of the block), change what is between `<<<` and `>>>`
and paste it into your assistant. If you do not know what to put on a line, leave it as it is: the
assistant will ask you.

```text
You are going to write a Kino plugin: a public GitHub repository with kino-plugin.json and one
JavaScript ES module (plugin.js) that the Kino app (video, live TV, music and podcasts; on phones,
TVs and computers) runs in a QuickJS sandbox.

I may not know how to program. Explain each step in plain English, run the commands yourself (tell
me which one and why first), ask me before anything that cannot be undone (deleting, publishing,
pushing to GitHub) and, when I have to do something on GitHub or in Kino, give me the exact clicks.

Before writing anything:
1. Read https://kinotvapp.github.io/kino-plugins/AGENTS.md in full and follow it as your
   instructions. It holds the hard rules with their numbers, which apiVersion each feature needs and
   the checklist. If this prompt and AGENTS.md disagree, AGENTS.md wins.
2. https://kinotvapp.github.io/kino-plugins/llms-full.txt is the whole guide (plus contract.json and
   kino.d.ts), but it weighs about 3 MB: do not read it whole. Use it as a reference and search it
   only for the features my plugin uses; if you have the kit's MCP server, search with
   kino_docs_search and kino_docs_read and check the contract with kino_contract instead of guessing.
   If you cannot open URLs, tell me and I will paste what is needed.
4. Start from a template or a kit scaffold, never from a blank file or a fork:
   kinotvapp/kino-plugin-archive if it is simple, kinotvapp/kino-plugin-own-server if it needs
   settings, a session, downloads or live channels, kinotvapp/kino-plugin-archive-audio for music or
   podcasts, and node sdk/init.mjs --help for a plugin that uses or opens other plugins' doors, a
   store or a game. Use "Use this template" on GitHub.

What I want:
- Source: <<< the site or the API, e.g. https://example.com >>>
- Content: <<< movies / series / anime / live TV / music / podcasts / a catalog that plays nothing; language and country >>>
- Access: <<< none / each person's username and password / an API key of mine I do not want to publish / a server address each person types >>>
- Name in Kino and a short description: <<< e.g. "My source": "Movies from …, in English" >>>
- Platforms: <<< all / TV only / phone only / phone and computer >>>
- Extras (delete the ones you do not want; if unsure, leave it and ask me): <<< offline downloads /
  its own screen (what it shows) / a Share button to Kino Social / a trailer on the title page /
  a spot in the player (clock, score, button) / remember where I left off (chapter, page) /
  use another plugin's data or offer mine / files on my device / Nuvio scrapers (owner/repo) /
  a separate resolver app / sync Kino between my devices / a plugin store /
  identity, the vault or notices in the bell / a theme for the whole app >>>
- Does each play cost something at the source? <<< nothing / it counts a play / it spends a quota or a trial >>>
- Sign the plugin with my own key: <<< yes / no >>>
- My GitHub username: <<< e.g. my-user >>>

The rules that break plugins most often (the detail is in AGENTS.md):
- Declare every host in "hosts": the API's and those of the video, subtitles, audio, segments and
  redirects (*.x does not cover x). Use "streamHosts", "liveStreamHosts" or "fetchHosts" set to
  "any" only when the hosts really change.
- In kino-plugin.json, "entry": "plugin.js" and "icon": "icon.png", never with a leading "./".
- It is neither Node nor a browser: no fetch, setTimeout, Buffer, process, require or import; use
  kino.fetch, kino.sleep, kino.crypto and kino.storage. Never throw before the first await.
- Use kino.fetch to find the video; the hidden browser only if the embed builds the address with its
  own scripts. Never try to get around a captcha, a paywall, someone else's login or DRM.
- Errors for the person through kino.error("auth_required" | "not_found" | "geo_blocked" |
  "rate_limited" | "unavailable"), with a short userMessage that never asks for money or data.
- Nothing secret in the code or the repository: each person's passwords in a "password" setting; a
  key of mine sealed with node sdk/seal.mjs and read with kino.secret.
- The lowest apiVersion that works. New features (screens, the protocol, trailer, platforms...) go
  in "enhancements" so the plugin still installs on an older Kino.
- Feature-detect what is additive (no new apiVersion) before using it and keep a fallback: AGENTS.md says which Kino
  version each one needs.
- A screen of its own uses Kino's components, with one compact bar (AppBar with
  mergeWithKinoBar: true and dense: true), and is tested on a phone and a TV.
- On screens, colours, italic and a shipped font are the author's (apiVersion 44, Kino 1.2.0 or later, with caps "drawing"
  and "fonts" and a fallback look made of roles); readability, focus and the person's font scale are Kino's. Draw signs,
  labels, bars and gradients with properties, not small pictures.
- A plugin can be Kino's AI (the aiProvider capability, the aiAnswer export, apiVersion 44, Kino 1.2.0, not released yet):
  if that is what I ask for, answer with a request so the text arrives live.
- A plugin can offer sections and covers for the phone's Home (the homeSections capability, the homeSection export,
  apiVersion 44, Kino 1.2.0, not released yet): the margins are yours, no font of your own, and a go for a tap whenever possible.
- What the person reads is in Spanish from Bogotá with tuteo, never voseo; in English when kino.lang
  is "en-US". 18+ content carries adult: true.
- No "debug": true in a published plugin; "telemetry" only if I accept it.

Work step by step: first explore the source with real requests, then the manifest, then each
function. After each step run `node sdk/validate.mjs .` and `node sdk/run.mjs . <function> …` (with
a screen, also --device tv) and fix everything Kino would drop. Record fixtures with --record and
make `node --test test/` pass offline. If I have Kino 1.1.0 or later with Plugin developer mode and
adb, install it with `node sdk/dev.mjs push --watch` (or kino_push) so I can try it on my device
(https://kinotvapp.github.io/kino-plugins/en/dev-mode/).

Before handing it over, go through the checklist in section 5 of AGENTS.md and tell me the result
of every line that applies, at least:
- `node sdk/validate.mjs .` exits 0 with no ✗;
- "version" raised, the lowest apiVersion that works, no undeclared host;
- `node sdk/run.mjs` prints no [dropped by Kino] line;
- if signed: the signature was made AFTER the last change and no .pem is in git;
- the repository is public, not a fork, has the kino-plugin topic, and the manifest has a Spanish
  "name" and "description".

At the end, walk me through:
1. Publishing it: the public repository with the files at the root, the kino-plugin topic and a
   GitHub description (About → ⚙, or `gh repo edit USER/REPO --add-topic kino-plugin`).
2. Installing it in Kino: on a phone, menu ☰ → Plugins → + button; on a TV, Ajustes → Plugins →
   Agregar. Type USER/REPO → Agregar → read the sheet → Instalar (and Configurar if it asks for data).
3. What to try by hand in Kino, and what to do if something fails.
```

## A filled-in example { #example }

This is the "What I want" part for a simple public source. Paste it instead of the prompt's if you
want to rehearse the whole path before making your own:

```text
What I want:
- Source: https://archive.org, only the film noir collection (https://archive.org/details/Film_Noir)
- Content: movies; in English
- Access: none
- What Kino asks the person when setting it up: nothing
- Offline downloads: yes
- Name in Kino and a short description: "Cine negro": "Películas clásicas de cine negro de archive.org, de dominio público. No pide cuenta."
- My GitHub user: my-user
```

## Short prompt: a plugin with Nuvio scrapers { #nuvio-prompt }

If all you want is a plugin whose catalogue is yours and whose links are found by the scrapers of a Nuvio
repository, this prompt is shorter (the assistant still reads `AGENTS.md`):

```text
You are going to write a Kino plugin that finds its links with the scrapers of a Nuvio repository.

I may not know how to program: explain every step in plain English, run the commands yourself (tell me
which one and why first) and ask me before anything that cannot be undone.

Read, in this order:
1. https://kinotvapp.github.io/kino-plugins/AGENTS.md (your instructions).
2. https://kinotvapp.github.io/kino-plugins/en/nuvio-plugins/ (kino.nuvio: the manifest, the four
   calls, the limits and a complete example you must follow).
3. https://kinotvapp.github.io/kino-plugins/llms-full.txt (the whole guide, contract.json and kino.d.ts):
   it weighs about 3 MB, so do not read it whole; search it for what you need.

What I want:
- Nuvio repository: <<< owner/repo, or the https address of its manifest.json >>>
- Catalogue: <<< movies / series / anime; where it comes from (e.g. TMDB with kino.tmdb) >>>
- Which scrapers to ask first: <<< e.g. the Spanish-speaking ones / anime ones only for animation / the plugin decides >>>
- Name in Kino and a short description: <<< e.g. "Mi todo en uno": "Películas y series, enlaces de Nuvio" >>>
- My GitHub user: <<< e.g. my-user >>>

Rules: "apiVersion": 11, "nuvio" in "capabilities", "nuvioRepos" with that repository, and
"streamHosts": "any". Call kino.nuvio only inside your functions and behind
`typeof kino.nuvio === "object"`. Ask few scrapers at a time (start with 4 to 6), lower timeoutMs so a
hung one does not spend the resolve's 75 s, and remember in kino.storage which ones worked. A scraper
that fails is an entry with ok: false, not an error. Return one Stream with the best copy and the rest
in alternatives. Every text for the person in Bogota Spanish with tuteo (or kino.lang's language).

The Node kit (the current one) knows "nuvio": `node sdk/validate.mjs .` checks nuvioRepos and `node sdk/run.mjs`
answers kino.nuvio from a fixture you write (KINO_NUVIO_FIXTURE; sample at
https://github.com/kinotvapp/kino-plugin-sdk/blob/main/fixtures/nuvio.json), so test it that way. If validate
says `Unknown capability: "nuvio"`, my copy of the kit is old: tell me to copy sdk/, contract.json and
kino.d.ts again from kinotvapp/kino-plugin-sdk (do not remove the capability). When you finish, tell me how to test
the real scrapers by installing the plugin in Kino 0.9.71 or newer, with the exact clicks.
```


## Short prompt: plugins that use each other { #protocol-prompt }

For a plugin that **uses** another plugin's door (a consumer) or **opens** one for other plugins (a provider). The
[plugin protocol](protocol.md) arrives with Kino 0.9.81: the plugin will only install, or only
open its door, on Kino 0.9.81 or newer. Fill in the part that applies and delete the other:

```text
You are going to write a Kino plugin that uses the plugin protocol (apiVersion 20, Kino 0.9.81):
plugins that use each other through Kino.

I may not know how to program: explain every step in plain English, run the commands yourself (tell me
which one and why first) and ask me before anything that cannot be undone.

Read, in this order:
1. https://kinotvapp.github.io/kino-plugins/en/protocol-quick/ (the protocol on one page: shapes, a minimal
   screen, the test commands, the five traps), then https://kinotvapp.github.io/kino-plugins/AGENTS.md (your
   instructions; its contents table at the top gives the line where each part starts; section 4,
   "apiVersion 20: the plugin protocol", is the part that matters most here).
2. https://kinotvapp.github.io/kino-plugins/en/protocol/ (provides, consumes, kino.plugins.call, the types,
   the seven error codes, the limits, streams, the install gate, and the TMDB + Cine Trivia example).
3. https://kinotvapp.github.io/kino-plugins/llms-full.txt (the whole guide, contract.json and kino.d.ts:
   the "protocol" section of contract.json has every number). It weighs about 3 MB: do not read it
   whole, search it for what you need.
Study the two reference plugins before writing anything: https://github.com/kinotvapp/kino-plugin-cine-trivia
(a consumer) and https://github.com/kinotvapp/kino-plugin-tmdb (a provider, TMDB 1.3.0 and later).

What I want:
- Role: <<< consumer (uses another plugin's door) / provider (opens a door for others) / both >>>
- If consumer: the provider's repository and door: <<< e.g. kinotvapp/kino-plugin-tmdb, door "movies" >>>
  and what my plugin does with that data: <<< e.g. a movie quiz / a "random movie tonight" screen >>>
- If provider: what other plugins could ask for: <<< e.g. "a song's lyrics by title and artist", "today's matches" >>>
  and where that data comes from: <<< e.g. kino.tmdb / my site https://example.org/api >>>
- Should my plugin stay installable on older Kinos? <<< yes (use enhancements["20"]) / no (apiVersion 20) >>>
- Name in Kino and a short description: <<< e.g. "Cine Trivia": "Preguntas de cine con películas de TMDB" >>>
- My GitHub user: <<< e.g. my-user >>>

Rules:
- Kino is the only middleman: never import, fetch or copy the other plugin; a consumer only uses
  `await kino.plugins.call(alias, call, arg)` with a "consumes" entry; a provider only answers through
  exports named exactly proto_<door>_<call>(arg) and proto_<door>_<stream>(cursor) -> { items, cursor }.
- Names of doors, calls, streams and aliases: letters and digits, starting with a letter, at most 32. Types
  only from the closed language (string, number, boolean, T?, T[], a door type, an inline object).
- Consumer: list in "consumes" only the calls and streams it uses, put the same repository in "recommends",
  and while installed["owner/name"] is not true draw ONLY an install screen with one button
  { go: { installPlugin: { repo: "owner/name" } } }; never install anything yourself. Every
  kino.plugins.call goes in try/catch and shows a short message for each code (provider_missing,
  not_declared, bad_input, bad_output, rate_limited, timeout, provider_failed); no retry loops, no calls from
  a background job. Arguments never carry tokens, passwords or anything private: they reach the provider.
- Provider: answer only what the door declares, nothing private in answers or thrown errors, never a sealed
  secret; a short "summary" the person understands; once published, a door only grows (new calls,
  optional fields).
- Limits: 64 KB per request and answer, 10 s per call, 30 calls in any 10 s per door, 4 doors per plugin,
  16 calls and 8 streams per door, 8 consumes entries, streams polled every 30 s at least.
- Every text for the person in Spanish (neutral, tuteo, never voseo) and English (text + textEn).
- A screen-only consumer (apiVersion 20, a non-empty "consumes", "capabilities" exactly ["screen"]) declares
  "hosts": [] (an Image needs no host declaration; its own kino.fetch is refused with no host unless it declares
  fetchHosts "any" or a url setting). Any other capability brings back "at least one host": then list only the real
  hosts its kino.fetch reaches. Never example.com or an invented host (validate warns on a placeholder). See
  https://kinotvapp.github.io/kino-plugins/en/protocol/#consumer-hosts. A provides-only plugin (apiVersion 20,
  provides, no capabilities, no settings) may also have "hosts": []; there is no "providesOnly" field.
- Screen trees: a Scaffold whose appBar is { "type": "AppBar", ... }; SingleChildScrollView takes "children"
  (a list), never "child"; buttons are ElevatedButton/TextButton with labelText + labelTextEn and onPressed
  (FilledButton does not exist). Copy the minimal consumer screen of AGENTS.md section 4.

Start from the kit's scaffold, not from a blank file: `node sdk/init.mjs my-plugin --kind provider` or
`node sdk/init.mjs my-plugin --kind consumer --repo owner/name --door <door> --call <call>` (`"hosts": []`)
(`node sdk/init.mjs --help`), replace its stand-in `test/provider` with a copy of the real provider, then copy `sdk/`
without `sdk/test/` and `contract.json` next to it (`kino.d.ts` is optional, only editor typings). Test it offline before anything else:
`node sdk/validate.mjs .` (no ✗, and read every ! line); for a provider
`node sdk/run.mjs . proto <door>.<call> '<json>'` and `node sdk/run.mjs . proto <door>.<stream> ['<cursor>']`;
for a consumer `node sdk/run.mjs --context '{"installed":{"owner/name":true}}' --provider <provider folder> . screen`
(also with false, with --lang en and with --device tv: no "dropped" line on stderr), the same --context and
--provider with `screenEvent <event>`, and `screenEvent protocol <alias>.<stream>` (with --cursor '<json>' to
try repeated items). The kit ignores "repo" (it uses the first provider with the door): check it by hand.
If run.mjs does not know --provider or proto, or init.mjs does not know --kind, tell me how to get a newer kit
instead of working around it. The kit does not check the 18+ rule, sealed secrets in answers nor self-calls:
when you finish, tell me how to try it in Kino 0.9.81 or newer with both plugins installed, then with the
provider switched off and removed, with the exact clicks.
```

## Short prompt: a Kino Games game { #game-prompt }

For a game people play inside Kino ([Kino Games](games-start.md), `screen.web`, apiVersion 41): the game only installs on
Kino 1.1.0 or newer. Fill in what goes between `<<< >>>`:

```text
You are going to make a Kino Games game: a Kino plugin with screen.web (apiVersion 41, Kino 1.1.0),
a local HTML page Kino opens full screen and offline, on the TV and on the phone.

I may not know how to code: explain every step in plain English, run the commands yourself
(tell me which and why first) and ask me before anything that cannot be undone.

Read, in this order:
1. https://kinotvapp.github.io/kino-plugins/AGENTS.md (your instructions, above all its "Kino Games" section).
2. https://kinotvapp.github.io/kino-plugins/en/games-start/ (what you can and cannot do, and the recommended path).
3. https://kinotvapp.github.io/kino-plugins/en/games/, https://kinotvapp.github.io/kino-plugins/en/games-canvas/ and
   https://kinotvapp.github.io/kino-plugins/en/games-limits/ (the manifest, the kino bridge and the kit, the limits,
   the page rules and the network wall).
4. https://kinotvapp.github.io/kino-plugins/en/games-tools/ (how sprites, maps and models get into the kit).

What I want:
- The game: <<< e.g. a pixel-art platformer where a cat jumps between rooftops >>>
- 2D or 3D: <<< 2D with the game kit / 3D with three.js >>>
- Where it is played: <<< the TV with the remote / the phone with a finger / both >>>
- The art: <<< you draw it with the Piskel MCP / I give you my PNGs / coloured squares for now >>>
- With other people: <<< no / rooms to compare scores >>>
- Name in Kino's menu (20 characters at most): <<< e.g. "Rooftop Cat" >>>
- My GitHub user: <<< e.g. my-user >>>

Rules:
- Start from the template, never from a blank file: `node sdk/init.mjs my-game --kind game --id my-game
  --name "My game"` (`--with rigid`, `--with raycast` or `--with rigid,raycast` if needed; `--devices tv` or
  `--devices phone` if it is for one platform only), and copy sdk/ without sdk/test/ and contract.json next to it.
  With the kit's MCP server it is kino_create_plugin with kind "game".
- The page has no network: no fetch, XMLHttpRequest or WebSocket to another site, no CDN or scripts from another
  host, no <iframe>, <frame>, <object>, <embed>, <link>, onclick="...", javascript: or document.write. Every
  library, sprite, sound and font is copied into game/. Whatever needs the internet is done by plugin.js with its
  hosts, and the page asks it with kino.script.
- "hosts": [] with "capabilities": ["screen"]; any other capability (a room needs "room") brings hosts back.
- Use the game kit (loop, input, fitScreen, loadAssets, Sheet, loadTiled, menu...) and pass every visible text
  through t({ es, en }).
- On the TV everything is played with the arrows and OK; on the phone, with a finger. Back belongs to Kino: pause on
  kino.app.onPause.
- Save with kino.storage; never declare storageLarge.
- Caps: 200 files, 64 MB a file, 128 MB in all. Orthogonal Tiled maps as .tmj. A .wasm, without threads.
- In a room, the person types the code in Kino's dialog: kino.room.join takes only { words }.
- After every change in game/: `npm run build` and `node sdk/validate.mjs .` (no ✗, and read every !).
- Every third-party asset with its licence and its credit in CREDITS.md.

To see it on my device, tell me how to switch on Plugin developer mode
(https://kinotvapp.github.io/kino-plugins/en/dev-mode/#step-by-step); I keep `npm run push -- --watch` running in
a terminal, and you can do one push with kino_push. When you finish, tell me how to publish it
(https://kinotvapp.github.io/kino-plugins/en/games-limits/#publish).
```

**With the MCP servers, pasting nothing.** If your assistant has the [kit's MCP server](mcp.md), ask it "make a Kino Games
game: …" and it creates the folder with `kino_create_plugin` (`kind: "game"`), validates it and installs it with
`kino_push`. The server's **`new-game`** prompt guides the assistant step by step, from the idea to
`kino_push`: pick it from your client's list of prompts and give it the `idea` (and optionally `genre` and `dimension`, `2D` or `3D`). For the art, add the servers in
[Tools and MCP servers](games-tools.md#mcp): Piskel MCP draws the sprites (`export_atlas`), TiledMCP or `tiled-mcp` build
the levels (`.tmj`), and the three.js ones look up the API and find 3D models (check each one's licence). The whole flow,
step by step: [An AI workflow](games-tools.md#ai-workflow).

## Getting Kino to find your plugin { #listed }

Installing it by typing its address works from the start. For it to also show up by itself in Kino,
in the "De la comunidad" tab of the Plugins screen, the repository must:

1. be **public** and **not a fork** (create it with "Use this template");
2. have `kino-plugin.json` at its root, valid for `node sdk/validate.mjs .`, with a `name` and a
   `description` in Spanish (that is what the card shows);
3. carry the topic **`kino-plugin`** (About → ⚙ → Topics) and, better, a GitHub description;
4. on Kino 0.9.53 and older, be among the 30 with the most stars on the topic.

From Kino 0.9.54 the app reads the matches 100 at a time, in the order the person picks ("Populares"
or "Recientes"), "Cargar más" reads the next 100, and "Buscar en GitHub" finds a plugin by its
repository's name and description, so a plugin with no stars is found too. Each device searches again
every 12 hours, or when "Actualizar" is tapped. The exact clicks and how
to check it: [Get listed in Kino](listed.md).

With Kino 0.9.77 (apiVersion 15) the app no longer searches GitHub by itself: the "De la
comunidad" tab of the store view (beside "De Kino" and "Instalados") is filled by Kino Plugins, whose daily index is built
from the repositories with the `kino-plugin` topic; the rules above still apply. There is one plugin per `id` across stores,
and a reload icon ends with a toast ("Se actualizaron N plugins" or "Tus plugins están al día").

## Signed plugins { #signed }

If you want people to know that every update comes from you, ask for a [signed plugin](signed.md)
(`"apiVersion": 5`, Kino 0.9.45+): you make a key once, the assistant signs `plugin.js` with it
after every change, and Kino checks the signature at install and at each update. The private key
stays on your computer: it must **never** go to GitHub (`*.pem` in `.gitignore`), and you should back
it up, because if it is lost, everyone who installed the plugin has to uninstall and reinstall it.
It is optional: an unsigned plugin works the same. [Read the whole page](signed.md).

## If something fails { #troubleshooting }

Paste **the full text** the terminal printed into the assistant (not a summary) and say what you
expected. Some common cases:

| What you see | What to do |
| --- | --- |
| `node: command not found`, "node is not recognized…" | Node is not installed, or you opened the terminal before installing it: install it and open a new terminal. |
| `✗ kino-plugin.json: …` | The manifest breaks a rule; the message is the one Kino gives. Ask the assistant to fix it following AGENTS.md. |
| `[dropped by Kino] …` | Kino would drop those results. Ask which rule of [the contract](contract.md) they break, instead of accepting a blind patch. |
| `[host_not_allowed] …` | A host missing from `hosts`: have it declared. |
| `El campo "entry" debe ser una ruta relativa a un archivo .js` (Kino) or `Quita el "./" del campo "entry"` (kit) | `"entry"` (or `"icon"`) starts with `./`. Write `"plugin.js"`: Kino 0.9.45 and older refuse the `./` ([why](manifest.md#entry-dot-slash)). |
| `La firma del autor no es válida…` | The plugin is [signed](signed.md) and `plugin.js` or `version` changed after signing: run `node sdk/seal.mjs --sign --repo owner/repo` again. |
| `[timeout] …` | The source is slow or there are too many requests: have it make fewer requests per call. |
| Works in the kit but fails in Kino | The Node kit is more permissive than the app ([what it does not reproduce](test-locally.md#differences)): missing globals, a `throw` before the first `await` (on Kino 0.9.49 and older), `kino.html.select`. Give the assistant the exact message Kino shows (or a photo of the screen). |
| Kino says "Configura … en Ajustes ▸ Plugins" | The plugin needs data: tap the message's Configurar button, or go to Plugins → Instalados → your plugin → Configurar. |
| It does not show in "De la comunidad" | See [Get listed in Kino](listed.md). |

**Kino's logs** (for someone with a computer connected to the phone with `adb`):
`adb logcat -s KinoPlugin` shows what the plugin writes with `kino.log`. Never paste passwords or
keys into the chat.

## Tips { #tips }

- **Give the assistant a terminal.** The kit only helps if the assistant can run
  `node sdk/validate.mjs .` and `node sdk/run.mjs …` and read what they print.
- **Try it in the app.** The Node kit is more permissive than Kino
  ([what it does not reproduce](test-locally.md#differences)): install the plugin and check that it
  searches, lists episodes, plays (and downloads, if you declared it) before sharing it.
- **Ask for the reasons.** When the kit reports a dropped item, ask the assistant which rule of
  [the contract](contract.md) it broke, instead of accepting a patch.
- **Raise the version on every change.** Kino only installs an update whose `version` is higher
  ([Publishing](publish.md#updates)).
- **Mind the rights.** A plugin can only reach what the person could watch anyway; do not ask an
  assistant to get around a paywall, a login or DRM.
