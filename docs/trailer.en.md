# Title trailer (`trailer`, apiVersion 40) { #trailer }

!!! note "Available from Kino 1.0.0"
    `trailer` is `apiVersion` 40 and arrives with Kino 1.0.0. You can declare `"apiVersion": 40` (an older Kino refuses the
    plugin with "Este plugin necesita una versión más nueva de Kino") or, better, keep your `apiVersion` and offer it through
    [`enhancements["40"]`](enhancements.md): an older Kino ignores it and your plugin keeps working as before.

`trailer` lets your plugin hand Kino a **trailer for a title's page**. When the person opens a movie or a series of your
plugin, Kino asks `trailer(ref)` in the background, beside everything else it asks for that page; if you answer with at least
one valid source, the page shows a **Ver tráiler** (Play trailer) button that plays it in a window over the page (on the phone
and on the TV). When it closes ("Cerrar tráiler", Close trailer) the person is still on the same page.

- No consent line, no approval: it only answers addresses on your own `hosts`.
- It is a capability with an export: declaring it requires exporting `trailer` from the entry file.
- It goes beside the capabilities of a plugin whose titles have a page (the ones it lists with `search`, `home` or `browse`).

## Declaring it { #declare }

At your usual `apiVersion`, in an `enhancements` block (recommended):

```json
{
  "id": "my-catalog",
  "name": "My catalog",
  "version": "1.4.0",
  "apiVersion": 14,
  "entry": "plugin.js",
  "hosts": ["api.example.com", "cdn.example.com"],
  "capabilities": ["search", "home", "episodes", "resolve"],
  "enhancements": { "40": { "capabilities": ["trailer"] } }
}
```

Or by raising your `apiVersion`:

```json
"apiVersion": 40,
"capabilities": ["search", "home", "episodes", "resolve", "trailer"]
```

## The export { #export }

```ts
export async function trailer(ref: string): Promise<KinoTrailer | null>
```

`ref` is **the title's own ref**, the one Kino passes to `details` (a movie) or to `episodes` (a series). It is asked **once
per movie or series, never per episode**.

```js
export async function trailer(ref) {
  const t = await kino.fetch(`https://api.example.com/title/${encodeURIComponent(ref)}/trailer`).then((r) => r.json());
  if (!t.videos?.length) return null;                     // no trailer: no button, nothing else changes
  return {
    sources: t.videos.map((v) => ({ url: v.url, height: v.height })), // several heights: Kino picks
    title: t.name,                                         // read by screen readers ("Play trailer: …")
    thumbnail: t.poster,                                   // optional
    durationMs: t.seconds * 1000,                          // optional
    expiresInSeconds: 3600,                                // signed addresses expire: Kino does not reuse the answer past it
  };
}
```

## Trailers for other plugins' titles (`trailerByIds`) { #by-ids }

!!! note "Kino 1.2.0, not released yet"
    No `apiVersion` of its own: an older Kino ignores the field and asks you about your own titles only.

A plugin that finds trailers by id can be asked for any title's, whatever plugin listed it. Name the ids it finds them by
(`"imdb"`, `"tmdb"` or both) in the manifest, at its top level:

```json
"enhancements": { "40": { "capabilities": ["trailer"] } },
"trailerByIds": ["imdb"]
```

The same export then gets one of two arguments: the `ref` of a title of yours, always a string, or `{ type, ids }` for a title
another plugin listed.

```json
"enhancements": { "40": { "capabilities": ["trailer"] } },
"trailerByIds": ["imdb"]
```

El mismo export recibe entonces una de dos cosas: el `ref` de un título tuyo, siempre un texto, o `{ type, ids }` para un
título que listó otro plugin.

```js
export async function trailer(title) {
  // Another plugin's: { type: "movie", ids: { imdb: "tt0133093" } }
  const id = typeof title === "string" ? title : title.ids.imdb;
  const t = await kino.fetch(`https://api.example.com/title/${id}/trailer`).then((r) => r.json());
  return t.videos?.length ? { sources: t.videos.map((v) => ({ url: v.url, height: v.height })) } : null;
}
```

- **When.** On the phone's Home, once the person touches "Tráiler" on a title whose own plugin has no trailer, or whose
  trailer did not play (API KIMDb is asked before that plugin). Nothing is asked ahead. A title's own page asks only the plugin that listed it.
- **What you get.** `type` (`movie` or `series`) and, in `ids`, only the ids your list names and Kino knows for the title
  (`imdb` is the `tt…` its card brings, else TMDB's; `tmdb` a number). There is always at least one, and nothing about the person.
- **Whom Kino asks.** The plugins that declare the field, switched on, set up and not 18+, but never the one that listed the
  title, in [the same order as for everything else](contract.md#whom-kino-believes), one at a time, **8 s for all of them together**. An error, `null` or no valid source passes
  the turn on, and after the last one to YouTube. Answer `null` for a title you do not know.
- **The same answer**, checked the same way: every `url` on your own `hosts`. The window names you, or says what your answer's `from` says.
- The field goes with the `trailer` capability and never inside `enhancements`. It is a hint and never refuses the plugin:
  Kino leaves out an id it does not know and anything that is not a list, and `sdk/validate.mjs` warns. No consent line.

## The answer { #answer }

`{ sources, headers?, thumbnail?, durationMs?, expiresInSeconds?, title?, from? }`. Unknown fields are ignored.

| Field | Rule |
| --- | --- |
| `sources` | Required. **1 to 8** entries (extra ones are dropped), each `{ url, mime?, height? }`. |
| `sources[].url` | An mp4 or HLS address. Checked like a stream's against your plugin's `hosts`; a bad source is dropped and logged. |
| `sources[].mime` | Optional. Defaults from the address: `.m3u8` is HLS, anything else mp4. |
| `sources[].height` | Optional. Its height in pixels (`1080`, `720`, `480`…). |
| `headers` | Optional. A stream's `headers` rules. |
| `thumbnail` | Optional. Checked like an image address; dropped if bad (the trailer is still offered). |
| `durationMs` | Optional. Its length. |
| `expiresInSeconds` | Optional. Kino does not reuse the answer past it: a **Play trailer** press after that asks once again (and if that fails, the button goes). |
| `title` | Optional. Read by screen readers ("Play trailer: &lt;title&gt;"). |
| `from` | Optional (Kino 1.2.0, not released yet; an older one ignores it). Where the video comes from, one line of at most **24** characters. The modal on the phone's Home says it instead of your plugin's name: `from: "IMDb"` reads «Tráiler en IMDb». Anything else is ignored with a line in your log. |

The types are in [`kino.d.ts`](reference/index.md) (`KinoTrailer`, `KinoTrailerSource`) and the contract in `contract.json`
(`trailer`, `timeoutsMs.trailer`).

## How Kino picks the source { #pick }

Kino picks by size:

- **720 px** high in the phone's window, **1080** on a TV and **480** on a metered network;
- never above the screen's height;
- **HLS first** when you give one.

So list several heights: with a single one, Kino uses that one.

## Timing and failures { #timing }

- A **10 s** limit (`timeoutsMs.trailer`), on its **own lane**: the call runs on a separate runtime of your plugin, so it
  never waits for your other calls (`details`, `episodes`, the person's `resolve`) and never holds them up.
- **A failure is nothing**: an error, a timeout, `null` or no valid source simply mean no button. The title's page stays as
  it was, and Kino never says "No responde" or shows an error for it.
- **Nothing is recorded** while the trailer plays: no progress, history, "Seguir viendo", coins, or any plugin's
  [`tracking`](contract.md#tracking).

## Good practice { #tips }

- Answer fast. If your site needs several requests to find the trailer, keep the result per `ref` in `kino.storage` for next
  time.
- Your `sources` must be on your own `hosts`: an address on any other host is dropped.
- If your trailer addresses expire (signed URLs), say how long they last with `expiresInSeconds`.
- There is no kit command for `trailer` yet: try it on a device with [plugin developer mode](dev-mode.md) and read the log
  with `adb logcat -s KinoPlugin/<id>`.
