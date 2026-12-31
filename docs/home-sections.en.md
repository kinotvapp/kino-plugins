# Home sections and covers (`homeSections`, apiVersion 44) { #home-sections }

!!! note "Needs Kino 1.2.0 or later, not released yet"
    `homeSections` is apiVersion 44. Declare `"apiVersion": 44`, or keep yours and put it in
    [`enhancements["44"]`](enhancements.md): an older Kino ignores that block.


The phone's Home is one page per tab (Para ti, Películas, Series, Anime, Manga, Doramas, Infantil) that each person arranges
piece by piece. A plugin that declares `homeSections` (Kino 1.2.0) offers pieces of its own: **sections** (a top ten, a card
that changes every day, a row) and **covers** (what a tab opens with), drawn with the nodes of a
[screen](screens.md). None of them enters by itself: the person adds it in the Home's editor, under your
plugin's name, and moves or removes it like Kino's own. Phone only: not on the TV, the desktop or the web. (The widget of the
Android home screen is [another thing](home-widget.md).)

It may be your only capability, or be added to a plugin that keeps its own `apiVersion`, with the list in the same block:
`"enhancements": { "44": { "capabilities": ["homeSections"], "homeSections": [ … ] } }`; an older Kino ignores that block. You
export `homeSection(context)` and, when something in a section calls you, `homeSectionEvent(event)`. When sections are all you
bring, declare `"devices": ["phone"]` ([Choosing platforms](manifest.md#devices)); such a plugin has no icon
among the person's plugins, because there would be nothing behind it: Ajustes ▸ Plugins lists it.

## A whole plugin { #example }

Here is a whole plugin: a top ten with a filter for two tabs, and a cover for one. It has no titles of its own: a tap opens Kino's
page of the title, with every source the person has.

```json
{
  "id": "my-top", "name": "My top", "version": "1.0.0", "apiVersion": 44, "entry": "plugin.js",
  "hosts": ["api.example.com"], "capabilities": ["homeSections"],
  "homeSections": [
    { "id": "top", "title": "Top 10", "icon": "star", "tabs": ["movies", "series"] },
    { "id": "premiere", "kind": "cover", "title": "Estreno de la semana", "titleEn": "Premiere of the week", "tabs": ["movies"] }
  ]
}
```

```js
const api = (path) => kino.fetch(`https://api.example.com/${path}`).then((r) => r.json());
// A go never wakes your plugin: Kino opens the title by itself.
const open = (t) => ({ go: { titleByIds: { tmdb: t.tmdb, kind: t.kind, title: t.title } } });

export async function homeSection({ id, tab, state, lang }) {
  if (id === "premiere") {
    const [t] = await api(`premiere?lang=${lang}`);
    if (!t) return null;                                      // nothing this week: Kino's own cover is there
    return { ttlMinutes: 1440, root: { type: "heroCard", title: t.title, text: t.tagline, image: t.backdrop, height: 480, onTap: open(t) } };
  }
  const when = state.when ?? "today";
  const titles = await api(`top?kind=${tab === "series" ? "series" : "movie"}&when=${when}&lang=${lang}`);
  if (!titles.length) return null;                            // nothing today: the section is not there
  return {
    ttlMinutes: 180,                                          // good for three hours
    root: { type: "Column", gap: 12, children: [
      { type: "Column", padding: { x: 16 }, children: [
        { type: "Chips", key: "filter", value: when, onChanged: "filter", options: [
          { value: "today", label: "Hoy", labelEn: "Today" }, { value: "week", label: "Semana", labelEn: "Week" },
        ] },
      ] },
      // The margin inside what scrolls: the row starts where the rest does and leaves by the edge of the phone.
      { type: "SingleChildScrollView", direction: "horizontal", children: [
        { type: "Row", padding: { x: 16 }, gap: 12, crossAxisAlignment: "start", children: titles.slice(0, 10).map((t, i) => (
          { type: "Column", width: 120, gap: 4, onTap: open(t), children: [
            { type: "Image", url: t.poster, aspect: "2:3", radius: "medium", alt: t.title },
            { type: "Text", text: `${i + 1}. ${t.title}`, style: "caption", maxLines: 2 },
          ] })) },
      ] },
    ] },
  };
}

export async function homeSectionEvent({ name, value }) {
  return name === "filter" ? { state: { when: value } } : null; // a new state: Kino asks homeSection again
}
```

```sh
node sdk/validate.mjs .
node sdk/run.mjs . homeSection top --tab series
node sdk/run.mjs --state '{"when":"week"}' . homeSection top
node sdk/run.mjs . homeSection premiere --light
```

`run.mjs homeSection` prints the tree Kino keeps, every node and field it dropped with the reason, and about how tall it is.

## The manifest { #manifest }

**The manifest's `homeSections`**, 1 to 8 entries:

- `id`: 1 to 16 of `a-z`, `0-9` and `-`, different from each other. The person's arrangement remembers it: change it and the
  section they had is gone.
- `title`: 1 to 40 characters, shown over the section and in the editor; `titleEn` (optional, the same limit) when Kino is in English.
- `tabs`: where it can go, at least one of `foryou`, `movies`, `series`, `anime`, `manga`, `doramas` and `kids`. One that this Kino
  does not have is ignored, so you can already name a tab of a later one; a section left with none is not offered. In `kids` Kino
  offers only the sections of plugins for children (`kids` or `infantil` in the manifest's `categories`).
- `kind`: `"section"` (the default) or `"cover"`, which takes the place of a tab's cover.
- `icon`: optional, one of the names [`screen.icon`](screens.md#manifest) takes; it stands for the section in the editor.
- `header`: `false` when you draw your own title (default `true`: Kino writes yours, with its own letter). A cover never has one.
- `theme`: `"own"` draws it in your [`theme`](section-theme.md)'s colours; without it, in the tab's.

**The margins are yours.** A section is drawn from one edge of the phone to the other, under a title that starts at 18 dp like
everything of Kino's. Put `padding: { x: 16 }` (the nearest of the [scale](screens.md#layout)) on what should line up
with it, and let a picture or a row that scrolls sideways go to the edge. A `titleRail` brings its own margin: leave it outside a
padded `Column`. Between one section and the next Kino puts the space.

A bad entry refuses the plugin; a tab or an icon only a newer Kino has is left out (`sdk/validate.mjs` warns). In the example,
replace `api.example.com` with your own server.

## The two calls { #exports }

**`homeSection(context)`** gets `{ id, tab, state, lang, light, size, device }`: which section, the tab it is in, its state (Kino's, as a
[screen's](screens.md#state)), `"es"` or `"en"`, whether the page is a light one (Manga is; pick your picture with it), the
width and height classes and `"phone"`. It answers:

- `{ root, ttlMinutes }`: the tree, and for how long it is good (15 to 1440 minutes; 60 when you leave it out). Until then Kino draws
  the one it has.
- `null`: nothing today. The section is not there until the next time (a cover gives its place back to Kino's own).

**`homeSectionEvent(event)`** gets what [`screenEvent`](screens.md#exports) gets, plus `id`, `tab` and `light`, and
answers what it does: `state`, `toast`, `go`, a `dialog`... With a new `state` Kino calls `homeSection` again and draws the new tree in
place. Two fields do nothing here: `config` and `share`. A `toast` comes out as a notice of the Home, with your plugin's icon and name.
The export is optional: a tap that is a `go` or a `ui` never calls your plugin, and it is the fastest. Prefer it.

**Where a tap may go.** Every [`go`](screens.md#go) of the player panel: a title (`titleByIds`, `title`, `play`,
`episode`), a search, a page of yours (`browse`, `section`, `categories`, `screen`), a link (`url`), `copy`, a live channel. What
changes Kino or its plugins is kept for a press on your own screen and is dropped here, said in your log: `useTheme`, `setExperience`,
`applyImageTheme`, `installPlugin`, `uninstallPlugin`, `plugin`, `addShortcut`, `adultUnlock` and `updateResolver`. Holding a finger on a
section opens the Home's editor, so an `onLongPress` never fires.

**What it does not get.** Nothing about the person: not which profile is in use, what they watched or saved, nor what else their Home
shows, and it is not told when they add or remove a section. The doors that need a permission stay shut in these two functions
too: `kino.library`, `kino.identity`, `kino.vault`, `kino.notifications` and `kino.coins` reject with `permission_denied`,
`kino.ai.ask` answers `refused`. A plugin the person already gave one of them to uses it where it always could (`home`, `screen`,
a `job`), keeps the result in [`kino.storage`](kino-api.md) and reads it here. So `homeSections` adds no line to the consent sheet.

## What differs from a screen { #differences }

**Drawing.** The [drawing properties](screen-reference.md#drawing) work here too, and there are no `caps` to ask first: every Kino with sections has them.
Your own `font` does not: a section writes with Kino's letter.

**What a section never draws** is dropped with a line in your log, and the rest stays: `video`, `settings`, text fields (a
`NumberStepper` keeps its buttons), declared pop-ups (`AlertDialog`, `BottomSheet`, `PopupMenuButton`; an answer's `dialog`, `sheet` or
`menu` is fine), `Scaffold` and `FloatingActionButton`. All of that belongs to your screen, one `go.screen` away.

**What never wakes your plugin.** A root's `every`, `lifecycle` and `layout` are not read, and a `PageView` that turns by itself
(`autoPlayMs`) loses its `onPageChanged`, each said in your log: a section is asked for when `ttlMinutes` is over, and answers what
the person touches. Nor is the `onExpire` of a `QrImage` sent. A `ListView` or a `titleGrid` is drawn whole here, so leave load more
(`onEndReached`) to a `titleRail`, whose end the person scrolls to.

```json
{ "type": "Column", "gap": 8, "children": [
  { "type": "Row", "gap": 12, "crossAxisAlignment": "center", "onTap": { "go": { "titleByIds": { "tmdb": 10378, "kind": "movie", "title": "Big Buck Bunny" } } }, "children": [
    { "type": "Text", "text": "1", "style": "h1", "color": "primary" },
    { "type": "Image", "url": "https://peach.blender.org/wp-content/uploads/title_anouncement.jpg", "width": 120, "aspect": "16:9", "radius": "small", "alt": "Big Buck Bunny" },
    { "type": "Column", "flex": 1, "gap": 4, "children": [
      { "type": "Text", "text": "Big Buck Bunny", "style": "h4", "maxLines": 2 },
      { "type": "Text", "text": "Animación · 2008", "textEn": "Animation · 2008", "style": "caption", "color": "muted" }
    ] }
  ] }
] }
```

## Limits { #limits }

| What | Limit |
| --- | --- |
| Tree | 150 nodes, 8 levels |
| Titles in one `titleRail` or `titleGrid` | 30 |
| Pictures (`Image`, a `heroCard`'s two, `CircleAvatar`; not a title's poster) | 24 |
| Animating nodes (`animate`) | 6 |
| Answer, as JSON | 200,000 characters |
| Time | 8 s a call |
| Height | 640 dp, a cover 620; the rest is cut, with «Ver más» to open your plugin's page when it has one |

## When Kino calls you { #when }

**When Kino calls you.** The Home draws what you answered last, kept on the device, before it calls anybody. It asks again when that
is no longer good and the person is near the section: in the background (it never says "No responde"), two plugins at a time and
never before the cover is up. A new tree never moves what the person is reading: it enters when the section is out of sight, or
at once when it answers their own touch. It also asks again when the language, the theme or your settings change. After `null` Kino
asks again in an hour.

**When you fail** (an error, 8 s without an answer, a tree with nothing to draw) the section stays as it was, or is not there if there
was nothing kept, and Kino tries again 5 minutes later, then 10. After 3 failures in a row it leaves the section alone for 24 hours,. While it has nothing to draw, the editor says it did not answer. No connection is not a failure, and neither is `null`. A touch you do not answer leaves the
section as it was and says so with your plugin's name.

**What is kept.** Only the tree asked with an empty state: what the person changed inside lasts while Kino is open. The sections of an
18+ plugin show only while the person's 18+ code is open, never in `kids`, and are never kept on the device.
