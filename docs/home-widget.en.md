# Home-screen widget (`homeWidget`) { #home-widget }

!!! note "Kino 0.9.94, apiVersion 35"
    `homeWidget` is an `"apiVersion": 35` capability (also valid in `enhancements["35"]`). It has no consent line: it only
    answers a list of your own titles.

Your plugin can feed Kino's **one generic widget** for the Android home screen (phones only, never a TV). The person adds the
widget from the launcher and, in Kino's own configuration screen, picks one of their installed, enabled, set-up plugins that
declare `homeWidget`.

Declare the capability in the manifest and export `widget()`:

```js
export async function widget() {
  const hot = await kino.fetch("https://api.example.com/new").then((r) => r.json());
  return {
    title: "New episodes",
    items: hot.slice(0, 6).map((t) => ({ title: t.name, subtitle: t.when, image: t.poster, backdrop: t.banner, ref: t.id, kind: "series" })),
  };
}
```

- `title`: the heading, 1 to 40 characters (a missing or longer one is replaced by your plugin's name).
- `items`: **at most 6**. Each has `title` (1 to 60), `ref` (1 to 4096, your own `ref`) and `kind` (`movie`, `series`, `live`,
  `music` or `podcast`); optional: `subtitle` (1 to 60), `image` (an **https** address of at most 2048 characters on a host you
  already declare in `hosts`), `backdrop` (a wide 16:9 picture under the same rules; without it `image` is used) and `id`.
- Texts are plain and short. **Never 18+**: an item with `adult: true` is always dropped, and an 18+ plugin is not offered for
  the widget («Plugin no disponible»).
- Kino calls `widget()` in the background like a job (20 s, never "No responde"): every 2 hours with a network and the battery
  not low, when Kino opens (not more than every 15 minutes) and when the person taps the refresh button. An error or an empty
  answer keeps the last good one. Each image downloads under your plugin's host rules (at most 3 MB) and is shrunk to
  240 x 360 px (the `backdrop` to 640 x 360 px).
- A tap on a title opens it in your plugin the way a `go.title` with the same `ref` and `kind` does. A tap on the heading opens
  your plugin's screen, like the pinned shortcut of [`go.addShortcut`](screen-forms.en.md#go-add-shortcut). If your plugin is
  uninstalled, switched off, no longer declares `homeWidget` or is 18+, the widget says «Plugin no disponible».

Try it with `node sdk/run.mjs <plugin folder> widget`: it says what Kino would keep and drop.
