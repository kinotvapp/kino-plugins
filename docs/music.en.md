# Music and podcasts

From **`"apiVersion": 8` (Kino 0.9.54)** a plugin can offer audio next to (or instead of) video:
albums, playlists and tracks, podcasts, audiobooks and radio shows. This page is the short version;
every rule, with its exact values, is in the contract:
[Music and podcasts](contract.md#music-podcasts).

## The two kinds { #kinds }

| `kind` | What it is | One "episode" is |
| --- | --- | --- |
| `"music"` | an album, a playlist or a single track | a track |
| `"podcast"` | a show, an audiobook or a radio program | an episode or a chapter |

An audio item goes in `search`, `browse`, `home` rows and your section like any other item. The
optional `artist` field (`music` and `podcast` only, at most 200 characters) is the artist, or the
host or author: the album or podcast page shows it under the title.

## How it plays { #play }

- **With the `episodes` capability**, Kino calls `episodes(ref)` for **every** `music` and `podcast`
  item: the tracks of an album, the chapters of an audiobook, the episodes of a show, in your order.
  It must answer for each audio ref, even a single track (one entry): there is no per-item way to
  skip it. Each entry's `ref` goes to `resolve`.
- **Without `episodes`**, the item's own `ref` goes straight to `resolve` and plays as one track.
- The `Stream` is a normal one: progressive audio (MP3, M4A, AAC, OGG) or an HLS/DASH manifest.

## Before you declare 8 { #version }

- An older Kino refuses an apiVersion 8 plugin ("Este plugin necesita una versión más nueva de
  Kino"): declare 8 only when you return audio items or export [`details`](contract.md#details).
- Below apiVersion 8 a `music` or `podcast` item is dropped (with a line in the log); the rest of the
  answer stays.
- From apiVersion 8, `details` is a reserved export name: never export a helper called `details`.

## The reference audio plugin { #reference }

[**Internet Archive Audio**](https://github.com/kinotvapp/kino-plugin-archive-audio)
(`kinotvapp/kino-plugin-archive-audio`, apiVersion 8): free music, live concerts, audiobooks and
old-time radio from archive.org. Its `episodes` answers for every album, audiobook and show (a single
78 rpm side included), and `resolve` offers each audio format as a labelled lazy copy. Start from it
for an audio plugin; see also [Example plugins](examples.md).

What the person gets in Kino 0.9.54 (square covers, the album or podcast page, the audio player,
"Seguir escuchando", downloads and cast) is listed in
[the contract](contract.md#music-podcasts).

## The play queue (`queue`) { #queue }

!!! note "Kino 0.9.93, apiVersion 32"
    `queue` is a declarative `"apiVersion": 32` capability (also valid in `enhancements["32"]`). Only beside `resolve`, so only
    a plugin that plays music or podcasts has a queue.

Without `queue`, tapping a song plays that one song and stops. With it, Kino keeps **one in-memory queue** for the listening
session (not saved across restarts, not synced), owned by the plugin whose music plays: the track playing (`current`), what comes
after it (`upcoming`) and what already played (`history`, oldest first). It starts from the tracks of the album or podcast that
plays, in your order. **Kino draws no list**: you show it (your panel, your screen) and edit it through `kino.player.queue`.
Next, previous, the notification and the end of a track follow the queue.

A queued track is an `episodes` entry: `{ ref, title?, artist?, still?, runtimeMinutes?, ids? }`. Kino gives each one a `queueId`,
which is what you pass to `remove`, `move` and `playAt`.

| `kino.player.queue` function | What it does |
| --- | --- |
| `list()` | `{ current, upcoming, history, upcomingTotal, historyTotal }`: a window of up to 500 upcoming and 100 played |
| `add(tracks, { position })` | adds tracks (up to 50 per call); `position` is `"next"` or `"end"` (the default) |
| `remove(queueId)` | removes an upcoming or played track, not the one playing |
| `move(queueId, toIndex)` | moves an upcoming track (0 plays next) |
| `playAt(queueId)` | plays that track now |
| `clear()` | empties what is upcoming |

Each write answers the new queue. Errors are `not_allowed`, `not_playing`, `invalid_request`, `not_found` and `too_many`.
**Writes work only inside a call the person started with a press**: your `screenEvent` (a tap or a submit), your `panelAction` or
your `playerSlotAction`; from a job, a timer or a `playerEvent` they are refused with `not_allowed`.

### `upNext({ current, queue })`: what plays after the queue { #up-next }

When the last track starts and nothing is upcoming, Kino calls your optional `upNext` export with `{ current, queue }` and appends
what you return at the end; it asks again each time the queue runs out, so a plugin can offer an endless radio:

```js
export async function upNext({ current }) {
  const r = await kino.fetch("https://api.example.com/similar/" + current.ref).then((x) => x.json());
  return { tracks: r.items.map((t) => ({ ref: t.id, title: t.name, artist: t.artist })) };
}
```

Kino keeps the first 50 valid tracks. An empty answer (`null`, `{ tracks: [] }`) counts as empty: after 3 empty answers or failures
in a row Kino stops asking and playback ends as it does without a queue. The deadline is 20 s (`timeoutsMs.upNext` tunes it) and its
failures never mark your plugin "No responde". Your `playerEvent` also gets `trackChanged` and `queueChanged`.

**Consent.** The person approves a plain line («Podrá elegir qué suena después y añadir canciones a tu cola») at install and can
switch it off in your tab in Ajustes: without it `upNext` is not called and `kino.player.queue` rejects with `not_allowed`.
Try it with `node sdk/run.mjs <folder> upNext <ref>`. Full detail and limits: [`engine-limits`](engine-limits.en.md).
