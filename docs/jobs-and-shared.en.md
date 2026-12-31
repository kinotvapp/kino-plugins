# Background jobs, shared results and AI { #jobs-and-shared }

!!! note "Available with Kino 0.9.74"
    Available from Kino 0.9.74. An older Kino refuses these plugins with
    «Este plugin necesita una versión más nueva de Kino»; to keep reaching people on an older version use
    `enhancements` (see [Screens without raising your apiVersion](enhancements.md)).

Three capabilities help your [screen](screens.md) open with fresh data without making anybody wait:

- **`schedule`** (with the manifest's `jobs` field and the `job` export): Kino runs your code in the background every so
  often ([below](#jobs)).
- **`shared`**: a few small results that sync between the person's linked devices, so the phone does the work and the TV
  reads it ([below](#shared)).
- **`ai`**: one short ask to Kino's text AI, to summarise or classify ([below](#ai)).

None stands alone: a job feeds what your screen or catalog shows.

The reference example is **Solo noticias** (<https://github.com/kinotvapp/kino-plugin-news>): a news screen and a job that,
from the phone, fetches the headlines, sorts them with the AI and leaves the result in `kino.shared` so the TV's screen
reads it when it opens.

## Consent { #consent }

| Capability | What the person reads | Red, waits for approval | The person's switch (your tab in Ajustes) |
| --- | --- | --- | --- |
| `schedule` | «Podrá ejecutarse en segundo plano cada cierto tiempo para actualizar sus datos, usando internet y batería» ("Can run in the background every so often to refresh its data, using your internet and battery") | yes | «Dejar que trabaje en segundo plano» ("Let it work in the background") |
| `ai` | «Podrá enviar texto a la IA de Kino, un servicio de terceros, para que lo resuma o clasifique; lo que envíe sale de tu aparato» ("Can send text to Kino's AI, a third-party service, to have it summarized or classified; what it sends leaves your device") | yes | «Dejar que use la IA de texto» ("Let it use the text AI") |
| `shared` | «Guarda unos pocos resultados que se sincronizan entre tus aparatos vinculados» ("Keeps a few small results that sync between your linked devices") | no | none |

- A red line is asked at install and again on the update that adds it, and **Kino never approves it on its own**; the
  kit's import starts it unticked. Until the person approves it the API refuses, so always handle the refusal and work
  without it.
- Each switch is in your plugin's tab in Ajustes, covers the whole device and every profile, and syncs to the person's
  other devices. Off, the API refuses at once (a job's work is cancelled).
- `shared` is a plain line: marked new on the update that adds it and never waiting for approval (it is the person's own
  data on the person's own devices). An update that adds only `shared` applies without a sheet.
- Be honest in your own UI: say what you send and where (Solo noticias' settings say «Los titulares se envían al servicio
  de IA de terceros de Kino»).

The whole model is in [Screens](screens.md#consent).

## Background jobs (`schedule`, `jobs`, `job(ctx)`) { #jobs }

The capability `schedule`, the manifest's `jobs` field and the export `job` need each other; a job never stands alone (it
feeds what your screen or catalog shows):

```json
"capabilities": ["screen", "schedule", "shared"],
"jobs": [{ "id": "refresh", "label": { "es": "Actualizar", "en": "Refresh" }, "everyMin": 60,
           "everyOptions": [15, 60, 180, 1440], "runOn": "preferPhone" }]
```

```js
export async function job({ id, reason, lastRunMs, attempt }) {
  const data = await refreshSomething(); // a few requests, one at a time
  kino.storage.set("feed", JSON.stringify(data)); // or kino.shared, for "preferPhone"
}
```

### The manifest's `jobs` field { #jobs-manifest }

Required with the `schedule` capability and refused without it: 1 to 3 jobs, each like this:

```json
{ "id": "refresh", "label": { "es": "Actualizar noticias", "en": "Refresh news" }, "everyMin": 60,
  "everyOptions": [15, 30, 60, 180, 720, 1440] }
```

| Field | What it is |
| --- | --- |
| `id` | 1 to 24 characters (`a-z`, `0-9`, `-`), unique. |
| `label` | `{ es, en? }`: `es` 1 to 40 characters, `en` optional with the same limit (control and bidirectional characters are dropped). |
| `everyOptions` | 1 to 6 different whole minutes, from 15 (Android's floor for periodic work) to 1440. |
| `everyMin` | The default: one of `everyOptions`. |
| `runOn` | Optional: `"any"` (the default) or `"preferPhone"`; see [below](#prefer-phone). |
| `enabledBy` | Optional: the key of one of your `toggle` settings; see [below](#enabled-by). |
| `perProfile` | Optional, apiVersion 17 (`true` or `false`, always with `runOn: "any"`): one run per profile of the device with your plugin on; see [below](#per-profile). |

Any other key of a job is ignored. The texts a manifest is refused with:

| Problem | Text |
| --- | --- |
| `jobs` without `schedule` | `The "jobs" field needs the "schedule" capability` |
| `schedule` without `jobs` | `The "schedule" capability needs a "jobs" list with 1 to 3 jobs` |
| `jobs` is not a valid list | `The "jobs" field must be a list of 1 to 3 jobs` |
| `id` | `Each job needs an "id" of 1 to 24 characters: a-z, 0-9 and -` / `Two jobs have the same "id"` |
| `label` | `Each job needs a "label" object whose "es" is 1 to 40 characters ("en" optional, the same limit)` |
| `everyOptions` | `Each job's "everyOptions" must list 1 to 6 different whole numbers of minutes from 15 to 1440` |
| `everyMin` | `Each job's "everyMin" must be one of its "everyOptions"` |
| `runOn` | `Each job's "runOn" must be "any" or "preferPhone"` |
| `enabledBy` | `Each job's "enabledBy" must name one of the plugin's toggle settings` |
| `perProfile` | `A "perProfile" job must use "runOn": "any"` / `A job's "perProfile" needs apiVersion 17` / `Each job's "perProfile" must be true or false` / `A "perProfile" job can't use "enabledBy": Kino's own row is its consent` |

### How it runs { #jobs-run }

- Kino runs `job(ctx)` headless, through Android's WorkManager, every `everyMin` minutes while the person has that job
  switched on: **each job starts off** (the person switches it on), and off again after any gap in its approval
  (uninstalled, an update without it, a reinstall).
- `ctx` is `{ id, reason, lastRunMs, attempt }`: `id` is the manifest's; `reason` is `scheduled` or `manual` («Ejecutar
  ahora»); `lastRunMs` is when it last ran on this device (`null` before the first run); `attempt` is 1 plus its failures
  in a row.
- **Its answer is never read and nothing of a job is shown**: write to `kino.storage` (or [`kino.shared`](#shared)) and
  let your screen read it when it opens (stale-while-revalidate).
- It never starts while your screen, panel or catalog call runs (it waits up to 30 s, then gives way).
- It needs a network and the battery not low; «Solo con Wi-Fi» is on by default (per plugin).
- It stops when the plugin is disabled, removed or updated (it then runs as a new work), when the job is switched off or
  paused, or when Kino switches plugin screens off.

### Caps per run { #jobs-caps }

| What | Cap |
| --- | --- |
| Time | 20 s (60 s with `ai`, see below) |
| Requests | 10, made one at a time (the next answers `rate_limited`); 20 with `ai` |
| Answer bodies | 2 MB in all (an answer that would cross it is refused with `too_large`, never handed over) |
| Written to `kino.storage` | 256 KB (UTF-8 bytes of keys and values; the next `set` throws `too_large`) |
| Runs | 96 a day per plugin (UTC), all its jobs together |

From apiVersion 17, a run of a plugin whose `ai` is approved and switched on has 60 s and 20 requests instead of 20 s and 10;
every other cap stands. From Kino 0.9.95 (additive, no apiVersion), a run of a plugin that declares
[`catalogLarge`](catalog.md#catalog-large) has 60 s, 20 requests, 8 MB of answer bodies and 4 MB written to `kino.storage`
(with `ai` approved too, the larger of each cap); the `too_large` messages name the run's own cap.

A cap crossed cuts the run and counts as a failure. A failure waits 15 minutes, doubling up to 6 h; **3 in a row pause the
job** until the person switches it off and on, or a manual run succeeds. Kino words the failure itself (`timeout`,
`cap_fetches`, `cap_bytes`, `cap_storage`, `network` only when `kino.fetch` itself failed to reach a site, `plugin_error`).

### A job's APIs { #jobs-apis }

An allow-list:

- `kino.fetch` (your declared hosts and every usual rule and quota), `kino.storage`, `kino.log`, `kino.config` (read),
  `kino.cookies`, `kino.crypto`, `kino.sleep`, `kino.html`, `kino.secret`, `kino.error`, `kino.rank`.
- [`kino.library`](rooms.md#library), with its own approval (the same 18+ rule, rounding and rate).
- [`kino.ai`](#ai), with its own approval; each ask is one of the run's requests (10, or 20 with `ai`).
- `kino.tmdb` (apiVersion 17): each call, a cached one too, is one of the run's requests.
- [`kino.shared`](#shared).
- [`kino.progress`](progress.md) (apiVersion 22), but not in a job that runs for a profile other than the active one.
- [`kino.notifications`](notifications.md) (apiVersion 15), with its own approval: typically the job posts what is new here.
- [`kino.seed`](kino-api.md#seed), under exactly its usual rules: the same telemetry consent, filter and caps. So a
  contribution may move from after Home into a job (with [`enabledBy`](#enabled-by) on your contribution setting, it runs
  exactly while the person leaves that setting on).
- [`kino.plugins`](kino-api.md#plugins) (apiVersion 35, Kino 0.9.94, additive): a job may call the doors its plugin consumes,
  exactly as a screen does (`consumes`, the same consent lines, rate limits and checks): `kino.plugins.call`, `callAll` and
  `providers`. Each is **one of the run's requests** (10, or 20 with `ai`; a `callAll` counts once, however many providers
  answer); past them it answers `rate_limited` and the run is cut, like a fetch. The run's 20 s keep running while a provider
  answers. `kino.plugins.setup` and `setupStatus` stay `not_allowed` (a job has nobody to ask), and an older Kino answers
  `not_allowed` to the whole object: check `kino.apiVersion >= 35`, or catch it. A typical use: a job that asks the plugins
  it consumes for a series' episodes and leaves a [notice](notifications.md) whose `go.episode`
  ([Forms and `go`](screen-forms.md#go-episode)) plays the new chapter.
- `kino.catalog` (Kino 0.9.95, with your own `catalog` capability): `upsert`, `search`... on your own `catalog.db`, so a large
  catalog applies its updates without the screen open; it counts no request. An older Kino answers `not_allowed`: feature-detect
  by catching it.
- The plain values: `kino.apiVersion`, `kino.appVersion`, `kino.lang`, `kino.device`, `kino.fetchAnyHost`, `kino.screen`.

Everything else (`kino.room`, `kino.qr`, `kino.theme`, `kino.browser`, `kino.ws`, `kino.meta`, `kino.nuvio`,
`kino.sync`, `kino.cloudstream` and any later API) answers `not_allowed` (logged). No UI, `go`, toast,
player action or room can come out of a job. Once a run is over (it answered or was cut), every API refuses whatever its
evaluation still tries.

### Kino's rows in Ajustes { #jobs-rows }

In your plugin's tab in Ajustes Kino draws, for each job (you draw nothing): its switch, its frequency (only your
`everyOptions`), «Solo con Wi-Fi», the last run and «Ejecutar ahora» (`reason: "manual"`, the same caps; with the
permission off not even a manual run goes). The person's choices (on, frequency, Wi-Fi only) sync between their devices.

An update never makes a job that is on run more often than before: the person's choice stays while it is still an option,
else the nearest option at least as slow as both the new `everyMin` and the period it ran at; when no option is that slow,
the job is switched off and its row asks the person to choose again.

### `runOn: "preferPhone"` { #prefer-phone }

`runOn: "any"` (the default): every device that has the plugin runs its own job, for its own `kino.storage`.

`runOn: "preferPhone"`: **ONE** of the person's linked devices runs it, a linked phone first:

- A TV never runs it while a phone that ran it **successfully** within two of its periods can. With no phone, or no
  successful run on the phone for two periods (its job paused or switched off there, no Wi-Fi with «Solo con Wi-Fi», the
  app force-stopped), the device that has the plugin (the TV) runs it itself.
- Each device decides by itself from a synced record (no voting); on a device whose turn it is not, the firing skips at
  once (no network, never a failure). A rare overlap runs it twice, harmless with last-writer-wins results.
- Write the result with [`kino.shared`](#shared) so the TV's screen reads it, and read `kino.device` in the job to do a
  lighter batch when the TV does run it (Kino enforces nothing extra; the job's caps apply).
- Kino's row adds «Hacer el trabajo en» ("Do the work on") with two choices, «Este aparato» ("This device") and «El
  celular si está vinculado» ("The phone, if linked", the default), and «Última ejecución en: {device}» ("Last run on:
  {device}"). «Ejecutar ahora» runs on the device where it is pressed.

### A setting that switches it on (`enabledBy`) { #enabled-by }

A job may name one of your own `toggle` settings, `"enabledBy": "contribute"`: that setting is then the person's on/off for
the job instead of the job's own switch (no second switch to find).

- The job is on while the setting is on (its `default` counts) and the job's row in Ajustes holds no OFF of the person's:
  the row still switches it off, and that OFF wins until the person switches the row on again. With the setting off the
  job never runs.
- Kino's row says which setting drives it: «Lo enciende y lo apaga el ajuste «{label}» del plugin; aquí también puedes
  apagarlo.» ("The plugin's “{label}” setting turns it on and off; you can also switch it off here.")
- Anything but the key of one of your `toggle` settings refuses the manifest (`Each job's "enabledBy" must name one of the
  plugin's toggle settings`); in an `enhancements` block, the block is dropped.
- The consent line, the permission switch, the frequency, «Solo con Wi-Fi» and every cap stay as above.

### One run per profile (`"perProfile": true`) { #per-profile }

From apiVersion 17 (always with `runOn: "any"`), Kino runs `job(ctx)` once for each profile of the device with your plugin on,
one at a time, oldest result first, each as its own run: its own caps, `lastRunMs`, `attempt`, backoff and pause, and one of the
96 runs a day.

- What does not fit the worker's nine minutes continues in the next period. A failure pauses that profile's turn, not the
  others'.
- `ctx` is unchanged: your code gets no profile id or name and cannot tell them apart.
- `kino.library`, `kino.shared`, `kino.storage`, `kino.config` and `kino.cookies` (with `kino.fetch`'s jar) answer for that
  profile only. For a profile that is not the one in use the runtime is opened for that run alone, so nothing in memory crosses:
  never count on a module variable from one run to the next.
- There, `kino.notifications`, `kino.coins`, `kino.seed`, `kino.progress`, `kino.plugins` (apiVersion 35) and `kino.catalog` (Kino 0.9.95: that turn would get the profile in use's `catalog.db`) have no per-profile home and answer `not_allowed`: catch it.
  `kino.log` stays out of the Registro and of reports, `kino.tmdb` uses Kino's key only, and hosts, `kino.lang` and typed
  servers are that profile's; code at module level there only reads.
- **Consent is Kino's own row.** A `perProfile` job may not declare `enabledBy`: consent is Kino's own job row in Ajustes, off by
  default, device-wide and synced, covering every profile of the device and linked devices. Ask on your screen, saying what
  runs and what leaves the device, and answer the person's tap with `{ enableJob: "<jobId>" }` ([answers](screens.md#answers)):
  it turns the row on, only after a tap, with the plugin's approvals in place; no answer turns it off.
- `kino.jobOn("<jobId>")` answers `true` or `false` in `screen` and `screenEvent`, so you know whether to ask; it is refused in a
  job.
- **«Incluir este perfil» / "Include this profile".** Each profile also has Kino's own row, on by default: a profile that
  leaves itself out gets no turn, and its data is not read. `kino.jobOn` reads the first row; nothing tells you about the
  second: with no turn the job simply does not run for that profile.
- A person who switched the first row off keeps it off: `enableJob` is dropped and Kino tells them to turn it on in your tab.
  `enableJob` applies only to a job without `enabledBy`. Do not rename a `perProfile` job's id: both rows go by it, so a new id
  loses the person's choice and every profile's left-out mark.
- It must use `runOn: "any"` (a TV may hold profiles the phone lacks): each device serves the profiles it holds; share a result
  through `kino.shared` and skip the work when a fresh one already arrived.
- «Ejecutar ahora» runs the profile in use only, even one left out, since the person pressed it.
- The consent line says it works for every profile of the device and linked devices, and an update that adds `perProfile` asks
  again.

### Trying it with the kit { #jobs-kit }

```
node sdk/run.mjs <folder> job [jobId] [scheduled|manual]        # one job run, with Kino's caps
node sdk/run.mjs --device phone <folder> job refresh manual      # the job, as the phone
node sdk/run.mjs --device tv <folder> screen                     # ...then read what the job shared, as the TV
```

## Results shared between devices (`shared`) { #shared }

A declarative capability (no export) that never stands alone, with a **plain** consent line (not red, never waiting: the
person's own data on the person's own devices; an update that adds only `shared` applies without a sheet).

```js
kino.shared.set("digest", { at: Date.now(), items: top });  // true when stored, false when it was already that value
const digest = kino.shared.get("digest");                   // the value or null; never throws for a stored value
kino.shared.set("digest", null);                            // removes it
```

- `kino.shared.get(key)` answers the value or `null` (it never throws for a stored value: one this engine cannot read
  answers `null`). `kino.shared.set(key, value)` answers `true` when stored and `false` when it was already that value
  (nothing written or sent); `set(key, null)` removes it.
- Synchronous, like `kino.storage`, from screens, panels, settings and jobs (in a job it does not count against its
  `kino.storage` cap, but against these limits).
- Feature-detect it with `typeof kino.shared === "object"`.

### Limits { #shared-limits }

| What | Limit |
| --- | --- |
| Keys | up to 4 per plugin, `^[A-Za-z0-9_.-]{1,40}$` |
| A value | strict JSON of at most 64 KB (UTF-8) and 16 levels |
| The whole plugin | 128 KB of values |
| Writes | 30 a minute per plugin (`rate_limited`) |
| Travel | a key's new value travels at most once a minute, and at most 4 of your keys a minute |

- Values sync between the person's linked devices, both ways, **per profile** (a TV that carries several people's
  profiles never hands one person's values to another's phone); last writer wins by a clock Kino assigns. A scheduled job
  (device-wide) writes to the profile in use. Reads on this device see the new value at once.
- A device not linked to any other keeps them as an ordinary local store.
- They go (on every linked device) when the plugin is removed. Each plugin reaches only its own keys.
- Errors (thrown as Kino errors): `not_allowed` (no capability, the plugin off, a sealed value), `bad_request` (a bad key,
  a value that is not JSON, a secret-like key), `too_large`, `rate_limited`.

!!! warning "Never a secret in `shared`"
    Never put a token, a password, a cookie or a session there: it is copied to every linked device. A key with a word
    like one (`token`, `secret`, `password`, `cookie`, `session`, `auth`, `apiKey`, plurals too; `author` is fine) is
    refused, and so is a value holding a sealed secret. Those belong in `kino.storage` or your settings.

!!! warning "What `get` answers is untrusted"
    Another device wrote it, maybe with another version of your plugin. Validate its shape, sizes and every field before
    you use it.

### Trying it with the kit { #shared-kit }

`--device phone` and `--device tv` are two simulated devices sharing `.kino-shared.json`:

```
node sdk/run.mjs --device phone <folder> job
node sdk/run.mjs --device tv <folder> screen
node sdk/run.mjs <folder> shared                                 # what the simulated phone and TV hold
```

## Kino's text AI (`ai`) { #ai }

`kino.ai.ask({ prompt, system?, json?, maxChars? })` sends one short text to whichever AI Kino has: its own, or an
approved [AI provider](#ai-provider) plugin (no key and no server of yours), and answers `{ ok: true, text, model }` or
`{ ok: false, error, message }`. **It never throws.**

```js
const answer = await kino.ai.ask({
  system: "Classify each headline as sports, politics or other.",
  prompt: headlines.map((h, i) => `${i}. ${h.title}`).join("\n"),
  json: true,
  maxChars: 1000,
});
if (!answer.ok) return fallback(); // unavailable, rate_limited, too_large, timeout or refused
```

- No memory between asks (you send the whole conversation each time), no streaming, no images or files; Kino adds no persona and keeps nothing (its
  logs carry sizes and codes only).
- `model` is only the name of the model that answered: never an address, a key or a header. `message` is Kino's English
  detail for you, never for the person.
- `json: true` only **ASKS** for JSON (Kino adds an instruction to the system text); the text comes back as the model
  wrote it, parseable or not.
- Feature-detect it with `typeof kino.ai === "object"`.

### Tools and conversation { #ai-tools }

!!! note "Kino 0.9.99, additive"
    Same `apiVersion`. Feature-detect with `kino.ai.tools === true`.

`kino.ai.ask({ messages, tools, toolChoice })` lets the model ask for functions of yours.

- `messages` (instead of `prompt`: exactly one of the two) is 1 to 40 of `{ role: "user" | "assistant" | "tool", content, toolCallId?, toolCalls? }`.
- `tools` is up to 16 of `{ name, description?, parameters }`: `name` 1 to 64 characters of `A-Z a-z 0-9 _ -`, `parameters` a JSON Schema object of at most 8192 bytes.
- `toolChoice` is `"auto"`, `"none"`, `"required"` or `{ name }`.
- When the model asks for functions the answer carries `toolCalls: [{ id, name, arguments }]`; `arguments` is the JSON text as the model wrote it: parse and validate it yourself.
  Run the functions, append an `assistant` message with those `toolCalls` and one `tool` message per call (`toolCallId`, `content`), and ask again.

```js
const tools = [{ name: "search_movies", description: "Search the catalog", parameters: { type: "object", properties: { q: { type: "string" } }, required: ["q"] } }];
const messages = [{ role: "user", content: "Something like Alien" }];
const a = await kino.ai.ask({ messages, tools, toolChoice: "auto" });
if (!a.ok) return fallback();
if (a.toolCalls) {
  const call = a.toolCalls[0];
  const result = await mySearch(JSON.parse(call.arguments).q);          // validate the arguments
  messages.push({ role: "assistant", content: a.text || "", toolCalls: a.toolCalls },
                { role: "tool", toolCallId: call.id, content: JSON.stringify(result) });
  const b = await kino.ai.ask({ messages, tools });
}
```

**Models are dropped on the fly.** Each model gets 8 s: a slow or failing one is skipped and the next is tried inside the same
ask, and a model that answers 429 is paused and skipped at once, never waited for. When no model is left the ask fails
immediately with `rate_limited` and `retryAfterMs` (milliseconds): use your own fallback now and try again later.

### Limits { #ai-limits }

| What | Limit |
| --- | --- |
| `prompt` | non-empty, at most 8192 UTF-8 bytes |
| `system` | at most 2048 UTF-8 bytes |
| `maxChars` | 1 to 4096 (default 2048): the reply is cut there |
| `messages` / `tools` | up to 40 messages; up to 16 tools, `parameters` at most 8192 bytes each |
| Per plugin | 30 asks in any minute, 500 a day (UTC), 2 at a time (the next is `rate_limited`, never queued), 20 s each |
| The whole device | 1500 a day and 3 at once for every plugin together, so plugins never starve Kino's own assistant (which shares that AI's quota) |

The errors: `unavailable` (no model could answer: no internet, every free model busy), `rate_limited` (with `retryAfterMs` when every model is paused), `too_large`,
`timeout`, `refused` (anything else: not approved, switched off, the plugin disabled, the wrong origin, a malformed
request).

### When it can ask { #ai-when }

- **Only after the person's own press**: a settings `action`, a `panelAction`, a `screenEvent` that follows a tap or a
  submit. Never from a screen's `open`, a tick, a load-more, a change, a `playerEvent`, Home, search or play.
- **Or from your [job](#jobs)**: each ask is one of the run's 10 requests, and is refused once the run is over.
- **A screen tick** (`every`) may ask up to 30 s after the person tapped or submitted in that same screen; a tick without a recent tap, or 31 s after it, is `refused`. That way you can answer live while it searches.
- **A door call** (`proto_<door>_<call>`, and its stream call) may ask when the consumer's own call was the person's action (a `screenEvent` after a tap or submit, an `action`, a `panelAction`) or its scheduled job; never a tick, an `open` or a background call. That ask counts against the **provider's** quota and needs the **provider's** `ai` approval.
- A screen event is still bounded by its session's own 60 s: ask once per event and batch items into one prompt.

!!! warning "The reply is untrusted data"
    The model read whatever you sent, and text you took from the web or from the person can steer it (prompt
    injection). Validate every field against what you sent (drop ids and categories you did not ask for), never execute
    it, never follow instructions found in it, never open a URL from it without checking it, and keep a fallback for when
    the AI is off or unavailable. Kino never shows a reply by itself: your screen shows what you decide.

What you send leaves the device: say so in your own UI.

### Trying it with the kit { #ai-kit }

The kit answers canned text. The variables `KINO_AI_REPLY` (the reply), `KINO_AI_ERROR` (an error) and
`KINO_AI_REVOKED=1` (the capability switched off) play what happens on the device.

## Being Kino's AI (`aiProvider`, apiVersion 44) { #ai-provider }

!!! note "Needs Kino 1.2.0 or later, not released yet"
    Declare `"apiVersion": 44`, or keep yours and add
    `"enhancements": { "44": { "capabilities": ["aiProvider"] } }`, which an older Kino ignores.

Kino's AI answers Kinobot, "Para ti", the fun facts and the other plugins' [`kino.ai.ask`](#ai). A plugin that declares
`aiProvider` **can be that AI**: installed, it replaces Kino's own; the newest installed one when there are several. It may be
your only capability. You export one function, `aiAnswer(req)`.

**What Kino asks, and how often**, so you know what your service has to take: every Kinobot message; "Para ti" at most once a
day per profile (one long question, then a short one per candidate), on phone and TV; the fun facts when a title starts (kept
for a month); short background JSON texts for Home, once a day; and whatever other plugins ask, within the
[`kino.ai`](#ai-limits) quota.

Here is a whole provider. It streams, because it answers with a `request` instead of with the text:

```json
{
  "id": "my-ai", "name": "My AI", "version": "1.0.0", "apiVersion": 44, "entry": "plugin.js",
  "hosts": ["api.example.com"], "capabilities": ["aiProvider"],
  "settings": [{ "key": "key", "label": "API key", "type": "password", "required": true }]
}
```

```js
export async function aiAnswer(req) {
  if (req.tools) return null;            // not something this plugin does: the next AI answers
  if (req.tried.length >= 2) return { retryAfterMs: 60000 };
  return {
    request: {
      url: "https://api.example.com/v1/chat/completions",
      method: "POST",
      headers: { "Content-Type": "application/json", Authorization: "Bearer " + kino.config.get("key") },
      body: JSON.stringify({ model: "small", stream: true, messages: req.messages }),
    },
    format: "sse",
    pick: "choices.0.delta.content",
    model: "small",
  };
}
```

`req` is `{ messages, tools?, toolChoice?, json, live, from, maxChars, timeoutMs, tried }`:

- `messages`: the whole conversation every time, Kino's own instructions included (`role` is `system`, `user`, `assistant` or
  `tool`; a turn may carry `toolCallId` or `toolCalls`). `tools` and `toolChoice` have the shapes of `kino.ai.ask`.
- `json`: the reader parses JSON (the messages already ask for it). `live`: the person watches the text arrive.
- `from`: `"kino"`, or `"plugin"` when another plugin's `kino.ai.ask` is asking.
- `maxChars`: the text is cut there. `timeoutMs`: what this call has left.
- `tried`: `[{ model?, error, status?, retryAfterMs? }]`, your own requests that gave nothing for this same ask, oldest first.
  `error` is `"empty"` when a request ended well with no text; `retryAfterMs` is the `Retry-After` of a bad answer, when it
  came in seconds.

You answer one of four things:

1. `{ request: { url, method?, headers?, body? }, format: "sse", pick, model? }`: Kino runs the request under your approved
   `hosts` (https, redirects checked), as a screen's [`stream`](screens.md#stream) does, and shows the text as it arrives.
   `pick` is a dotted path into each `data:` JSON; a number goes into a list.
2. `{ text, model?, toolCalls? }`: the answer itself (`toolCalls` is `[{ id, name, arguments }]`).
3. `{ retryAfterMs }`: you are paused for that long (at most one hour).
4. `null`: not something you do. Kino asks its own AI, and your plugin is not rested.

**Answer a `request` whenever you can.** It is the only way the person sees the text arrive, and your plugin stays free while
the AI thinks: a `kino.fetch` inside `aiAnswer` keeps its 30 s cap and holds the call until the whole answer is there.

**Times.** One `aiAnswer` call takes at most 45 s, and never more than `timeoutMs`. One `request` takes at most 45 s (8 s when
another plugin asks). A request that gives no text is asked for again with `tried`, at most 4 requests an ask. The text is at
most 20,000 characters.

**If you fail.** Kino's own AI is behind you, so the person still gets an answer: after a throw, a timeout or a malformed
answer, or with no first text within 20 s in Kinobot, no answer within 45 s for Kino's other asks or within 12 s of another
plugin's ask, Kino's AI answers and your plugin rests 5 minutes (or your `retryAfterMs`; 10 minutes when all four requests of one ask answered 429). Once some of your text is on screen
nothing is swapped. You never receive yourself: your own `kino.ai.ask` (capability `ai`) goes to Kino's AI. An 18+ plugin is
never asked.

**What the person approves**, in red, at install and on the update that adds it (or that adds hosts): «Será la IA de Kino:
recibirá lo que le preguntes a Kinobot, los títulos que has visto y lo que otros plugins le pidan a la IA» ("Will be Kino's
AI: it receives what you ask Kinobot, the titles you have watched and what other plugins ask the AI"). Kino never approves it
by itself, not even in an update a `manage` plugin installs, and the person can switch it off in your tab in Ajustes. Someone
who already had that version of yours on an older Kino is asked once they update Kino.

## Limits in one place { #limits }

| What | Limit |
| --- | --- |
| Jobs (`schedule`) | 1 to 3 jobs, every 15 to 1440 minutes; one run at most 20 s, 10 requests made one at a time, 2 MB of answers and 256 KB written to `kino.storage`; 96 runs a day per plugin; a failure waits 15 minutes, doubling up to 6 h, and 3 in a row pause the job; from apiVersion 17 a plugin with `ai` approved gets 60 s and 20 requests; from Kino 0.9.95 a `catalogLarge` plugin gets 60 s, 20 requests, 8 MB of answers and 4 MB written |
| `kino.shared` | 4 keys of at most 40 characters per plugin; a value at most 64 KB and 16 levels, 128 KB in all; 30 writes a minute; a key's new value travels at most once every 60 s |
| `kino.ai` | a `prompt` at most 8192 bytes, `system` 2048; the reply cut at `maxChars` (1 to 4096, default 2048); 30 asks in any minute, 500 a day and 2 at a time per plugin; 1500 a day and 3 at a time for every plugin of the device together; 20 s an ask |
