# The SDK MCP server: your AI assistant with the kit { #mcp }

!!! note "New in the kit with Kino 1.1.0"
    The server lives in `sdk/mcp/` of the [SDK kit](https://github.com/kinotvapp/kino-plugin-sdk). It is installed **from a
    clone**: there is no published npm package yet.

A **zero-dependency** [MCP](https://modelcontextprotocol.io/) (Model Context Protocol) server (stdio, Node 18 or newer) that
gives your AI assistant (Claude Code, Claude Desktop, Cursor, VS Code and any MCP client) the kit's tools: search and read
these docs, look up the contract, create a plugin, validate it, run its functions and sign it, **with no copy and paste on
your side**. It is the easiest way to [build a plugin with AI](ai.md).

## What it offers { #what }

### 9 tools { #tools }

| Tool | What it does | Arguments |
| --- | --- | --- |
| `kino_docs_search` | Searches these docs (the site's [`llms-full.txt`](https://kinotvapp.github.io/kino-plugins/llms-full.txt), cached a day) and returns the best matching sections with their URLs. | `query` (required), `limit` (1 to 20) |
| `kino_docs_read` | Reads a section by heading or by URL (a section URL or a whole page URL). | `section` or `url` |
| `kino_contract` | The kit's contract (`contract.json`): no `topic` gives an overview (the `apiVersion` range, capabilities, topics); a `topic` gives that block plus the matching `kino.d.ts` declarations (the topic `games`, or `screen.web`, gives the Kino Games blocks: `manifest.screen.web` and `kinoWeb`). | `topic`, `folder` (uses that plugin's own `sdk/`) |
| `kino_examples` | Lists the kit's example plugins, or reads every file of one. | `name` |
| `kino_create_plugin` | Scaffolds a new plugin with `init.mjs`, copies the kit into it (`sdk/`, `contract.json`, `kino.d.ts`) without overwriting anything, and validates it. With `kind: "game"` it creates a [Kino Games](games-start.md) game (apiVersion 41; `with` then takes `rigid` and `raycast`). | `folder` (required), `id`, `name`, `host`, `with`, `store`, `bundle`, `kind`… |
| `kino_validate` | Checks a plugin the way Kino does (manifest, entry, exports), optionally running one function (`run`) with fixtures (`replay`) and settings (`config`). | `folder` (required), `run`, `args`, `config`, `replay`, `repo` |
| `kino_run` | Runs one function of the plugin under Node with the same `kino` API the app provides and prints what Kino would keep (any `run.mjs` command: `search`, `home`, `browse`, `resolve`, `screen`, `job`, `proto`…). | `folder`, `fn` (required), `args`, `within`, `env` |
| `kino_sign` | Author key, signature and sealed secrets: `keygen` creates the key, `sign` signs the plugin's entry for `owner/repo`, `seal` seals the secret `name` for `owner/repo`. | `action` (required: `keygen`, `sign` or `seal`), `folder`, `key`, `repo`, `name`, `use`, `encoding` |
| `kino_push` | Installs the plugin on a phone or TV running Kino through [developer mode](dev-mode.md#step-by-step): packs it, sends it with adb and returns the script's output, ending with Kino's result line. | `folder` (required), `device`, `package`, `play`, `dest` |

The kit tools (`kino_create_plugin`, `kino_validate`, `kino_run`, `kino_sign`) take `timeoutMs` (120,000 by default, at most
600,000). `kino_validate` and `kino_run` use the plugin folder's own `sdk/` scripts when it has them (same as its `npm test`);
`kino_sign` always uses the server's own kit.

#### `kino_push`: try the plugin on the device { #kino-push }

Does **one push**, the same as `node sdk/dev.mjs push` (it reads the plugin's kit from `folder`).

- **Arguments.** `folder` (required); `device` is the serial from `adb devices` when several devices are connected; `package` is
  the applicationId of a Kino build other than the default one (`com.arkiv.player.light`) and `play: true` targets the Play
  Store build (`app.kinoverse`), never both; `dest` is `app` (default) or `download`.
- **Prerequisites on the device.** Kino 1.1.0 or later, **Plugin developer mode** on, adb debugging on, and adb in the `PATH`
  (or its path in the `ADB` environment variable). The steps are in the
  [developer mode step by step](dev-mode.md#step-by-step).
- **The first push asks for consent on the device.** The tool returns `needs consent on the device`: accept the prompt on the
  device and the assistant pushes again.
- **Result.** It ends with one line from Kino: `installed`, `needs consent on the device`, `refused: <why>` or `devmode off`;
  when it did not install, the answer is an error. It waits up to 150 s.
- **Why there is no `--watch`.** A process that never ends does not fit a tool call, and `--build` and `--adb` run arbitrary
  commands, so they are not offered. To re-push on every save, run `node sdk/dev.mjs push --watch` in a terminal inside the
  plugin folder.

### 3 resources { #resources }

| URI | What it is |
| --- | --- |
| `kino://AGENTS.md` | The rules for AI assistants authoring Kino plugins (the [super prompt](ai.md)). |
| `kino://contract.json` | The plugin contract of the server's kit. |
| `kino://kino.d.ts` | The TypeScript declarations of the runtime API. |

### 4 prompts { #prompts }

| Prompt | What for | Arguments |
| --- | --- | --- |
| `new-plugin` | Build a new plugin for a site, from scaffold to validated and run. | `site` (required), `content` ("movies and series", "live TV", "music" or "podcasts") |
| `debug-plugin` | Find and fix why a function returns nothing or drops entries. | `folder`, `fn` (required) |
| `upgrade-api-version` | Move a plugin to a newer `apiVersion` and apply what changed (it reads [What's new](changelog.md)). | `folder`, `target` (required) |
| `new-game` | Make a [Kino Games](games-start.md) game, from the idea to trying it on the device: it reads the guide and the contract's `games` topic, creates it with `kino_create_plugin` (`kind: "game"`), uses art MCP servers if you have them, and validates it. | `idea` (required), `genre` (e.g. "platformer", "puzzle"), `dimension` (`2D`, the default, or `3D`) |

Each prompt renders numbered steps naming the tools above, so the assistant follows them instead of improvising. `new-plugin`, `debug-plugin` and `new-game` end with an optional step: try the plugin on the device with `kino_push`.

## Install (from a clone) { #install }

```
git clone https://github.com/kinotvapp/kino-plugin-sdk
```

Replace `/path/to` with the path of your clone.

**Claude Code**

```
claude mcp add kino -- node /path/to/kino-plugin-sdk/sdk/mcp/server.mjs
```

To pass env vars:

```
claude mcp add kino -e KINO_TMDB_KEY=… -- node /path/to/kino-plugin-sdk/sdk/mcp/server.mjs
```

**Claude Desktop and Cursor**

```json
{ "mcpServers": { "kino": { "command": "node", "args": ["/path/to/kino-plugin-sdk/sdk/mcp/server.mjs"] } } }
```

**VS Code (`.vscode/mcp.json`)**

```json
{ "servers": { "kino": { "type": "stdio", "command": "node", "args": ["/path/to/kino-plugin-sdk/sdk/mcp/server.mjs"] } } }
```

**A plugin's own copy.** Inside a plugin you wrote that already ships `sdk/`, use `node sdk/mcp/server.mjs` as the command.

**Also a CLI:** `node sdk/mcp/cli.mjs mcp | init | validate | run | seal | push` (`mcp` serves over stdio; the others pass through
to the kit scripts).

## Secrets and keys { #secrets }

!!! warning "Never give a secret to the assistant"
    Secrets go in the plugin's **`.kino-secrets.json`**, which **you write by hand** (`{ "<name>": "…" }`). `kino_sign` only
    takes the secret's **name** and reads the value from that file; the server tells the assistant never to ask you for a
    value nor type one in a call.

- Your author keys live in `~/.config/kino/` (by default `~/.config/kino/kino-author-key.pem`). `keygen` never overwrites a
  key and only returns its path and fingerprint; a key inside a git repository is refused and the server never returns its
  bytes.
- `KINO_TMDB_KEY` and `KINO_VAULT_SECRET` go in the `env` of your MCP client config, never in a call.
- `KINO_MCP_DOCS_FILE` points to a local docs file (a downloaded `llms-full.txt`) for offline use.

## A sample conversation { #example }

> Build a Kino plugin for `https://example.com`, which has movies and series. Validate it and try `search` and `resolve`.

The assistant reads `kino://AGENTS.md`, finds the guide with `kino_docs_search`, creates the folder with
`kino_create_plugin`, writes `plugin.js` and `kino-plugin.json`, calls `kino_validate` and `kino_run` for each export, and
fixes every dropped entry until none is left. To try it on your phone or TV, go on with [developer mode](dev-mode.md):
`npm run push -- --watch` in a terminal, or ask the assistant for a single push with `kino_push`.

## A Kino Games game { #games }

For a game, use the `new-game` prompt (`idea`, and optionally `genre` and `dimension`), or ask the assistant to create it
with `kino_create_plugin` and `kind: "game"` (the same as
`node sdk/init.mjs <folder> --kind game`; `with: ["rigid"]`, `["raycast"]` or both add the kit's opt-in modules). Keep
`npm run push -- --watch` running in a terminal inside the game's folder: every file the assistant saves reloads the game on
your TV or phone. For art, levels and 3D models, pair this server with the MCP servers in
[Tools and MCP servers](games-tools.md#mcp) (Piskel, Tiled, three.js); everything else about games is in
[Kino Games](games-start.md).
