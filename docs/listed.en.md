# Get listed in Kino

People get your plugin in two ways:

- **By typing its address.** In Kino, on Plugins, the **+** button (on a TV, **Agregar**), then
  `owner/repo`. This always works as long as the repository is public.
- **By finding it in the app, without knowing the address.** Kino shows a list, **"De la
  comunidad"**, of the plugins it finds on GitHub by itself. This page explains how to get into it.

Nobody approves community plugins: the app searches GitHub itself, with the rules below. Follow the
five steps and you are in.

!!! note "Changes with Kino 0.9.77"
    With Kino 0.9.77 (apiVersion 15) the app **no longer searches GitHub by itself**: the
    community list comes from **Kino Plugins**, its built-in store ([Plugin stores](plugin-stores.md#kino-plugins)), which
    reads an index built every day from the repositories with the `kino-plugin` topic plus what changed since. The rules below
    (public repository, not a fork, a valid `kino-plugin.json`, the topic) are still what gets you into that list; what
    changes is where people see it: one store view with search, categories and the tabs «De Kino» (Kino Plugins' default
    list), «De la comunidad» (everything else, from every store) and «Instalados», without the old «Buscar en GitHub» tab.
    There is one plugin per `id` across all stores, and the owner's blocklist is refreshed with every sync. And you can publish a **store of your own** with another list: [Plugin stores](plugin-stores.md).

!!! note "Changes on the phone with Kino 1.3.0"
    The phone's store no longer splits «De Kino» and «De la comunidad»: its tabs are «Para ti», «Populares», «Categorías»
    and «Instalados» (and «De terceros» when there is something). Where this page says «De la comunidad», on a phone your
    plugin is in that store, beside all the others. The TV keeps the view it had.

## How your plugin looks in the store { #store-page }

On a phone, with Kino 1.3.0, every plugin has **a page of its own**: icon, name and type; three facts (signed or not, when it was
updated and the version); the install button, which opens the usual consent sheet; your pictures; the description; which store
it comes from; and similar plugins.

- **Recommended by Kino** has a section of its own. In «Populares» and in the categories the others come first.
- **The band on top of «Para ti»** shows up to 6 plugins, from the recommended and popular ones that have pictures of their own
  (with fewer than 3, posters fill in). It uses your **first** picture.
- **With no pictures**, the store shows posters of titles of the kind you bring. A plugin that brings no titles (radio,
  utilities, themes) gets none, and an 18+ one is never shown pictures, not even its own.

To make the pictures look right ([`screenshots`](manifest.md#screenshots)):

```json
"screenshots": ["previews/1.jpg", "previews/2.jpg"]
```

- **Portrait**: 1080 × 1350 works well.
- **The title on top.** The band aligns the picture to its top and covers the lower part with your plugin's name and button, so
  what matters goes in the top third.
- Up to 8, ideally under 500 KB each: the phone downloads them while the person browses the store.
- A path is relative to `kino-plugin.json` (letters, digits, `.`, `_`, `-` and `/`, same case as the file); an address must be
  `https` on a public host, never an IP address.
- Kino Plugins reads them when it indexes your repository: they appear with its next index, with no version bump.
- Only pictures you may publish.

## The five steps { #steps }

### 1. A public repository, created from the template (not a fork) { #public-not-fork }

- Create the repository with the green **Use this template → Create a new repository** button of
  [kino-plugin-archive](https://github.com/kinotvapp/kino-plugin-archive) or
  [kino-plugin-own-server](https://github.com/kinotvapp/kino-plugin-own-server), and pick **Public**.
  **Never use the Fork button**: Kino leaves forks out of the list. A fork says "forked from …" under
  its name; if yours does, create a new one from the template and move your files over.
- Created it private? In your repository: **Settings → General**, at the bottom **Danger Zone →
  Change visibility → Change to public**. A private repository can be neither found nor installed.

### 2. `kino-plugin.json` at the root, and valid { #valid-manifest }

- Kino reads `https://raw.githubusercontent.com/<owner>/<repo>/HEAD/kino-plugin.json`: the file must
  be at the **root** of the **default branch** (a plugin in a subfolder can be installed by typing its
  address, but it is not listed).
- Check it with the kit: `node sdk/validate.mjs .` must end in `✓ Kino would accept this plugin` and
  **without** the line "No aparecerá en la búsqueda de Kino" (printed when the manifest says
  `"discoverable": false`).
- An `apiVersion` newer than the person's Kino hides it from them. Kino 0.9.54 goes up to `8` (0.9.51 to 0.9.53, up to `7`; 0.9.50, up to `6`; 0.9.45 to 0.9.49, up to `5`); use the
  lowest that works for you and older Kino builds see it too.
- An `id` of your own: never the template's `archive-org`, a recommended plugin's
  (`internet-archive`, `own-server`). With someone else's id your plugin is hidden
  ([why](publish.md#discovery-hidden)).

### 3. A good name and description, in the manifest { #name-description }

Your plugin's card in Kino shows the `name` and `description` **of `kino-plugin.json`**, not GitHub's.
Write them in Spanish, for the person picking sources on their TV:

- `name`: 1 to 40 characters, short and recognizable ("Cine clásico", not "my-plugin-v2").
- `description`: up to 300 characters. Say what is there (movies, series, anime, live channels),
  where it comes from, and whether it asks for anything (an account, a server address). Without a
  description the card has no text.

```json
"name": "Cine clásico",
"description": "Películas de dominio público de archive.org, con subtítulos en español cuando los hay. No pide cuenta."
```

Optional, but they make the card look right: `color` (`#RRGGBB`) and `icon` (a square PNG of at most
128 KB).

### 4. The `kino-plugin` topic and the GitHub description { #topic }

The topic is **mandatory**: it is the only way Kino finds a plugin. Put it on **the same repository
that holds `kino-plugin.json`**.

**By clicking**, on your repository's GitHub page:

1. On the right, in the **About** box, click the **⚙** gear.
2. In **Description**, write one line saying what it is ("Kino plugin: classic films from
   archive.org").
3. In **Topics**, type `kino-plugin` and press Enter (it becomes a blue tag).
4. Click **Save changes**.

**From the terminal** (with [GitHub CLI](https://cli.github.com/)):

```
gh repo edit OWNER/REPO --add-topic kino-plugin --description "Kino plugin: classic films from archive.org"
```

Kino does not read the GitHub description, but set it anyway: it is what people see when they reach
your repository from [github.com/topics/kino-plugin](https://github.com/topics/kino-plugin) or a
GitHub search, and a clear line gets more people to try it and star it.

### 5. Check it { #check }

1. **Does GitHub see the topic?** Open `https://api.github.com/repos/OWNER/REPO` in a browser and
   find `"topics"`: it must say `"kino-plugin"`. It should also show on
   [github.com/topics/kino-plugin](https://github.com/topics/kino-plugin).
2. **Is it in Kino's search?** Open
   [this search](https://api.github.com/search/repositories?q=topic:kino-plugin+fork:false&sort=stars&order=desc&per_page=50)
   (exactly the one Kino 0.9.53 and older make; from Kino 0.9.54 the app asks for `per_page=100`, sorted
   by `stars` or by `updated`, and reads further pages on "Cargar más") and find your repository in
   `items`.
3. **In the app.** Open Plugins (on a phone: the **☰ → Plugins** menu; on a TV: **Ajustes →
   Plugins**), tab **"De la comunidad"**, and tap **Actualizar**. Your
   card shows your name, your description and "por &lt;your user&gt;". The same list shows in "Elige tus
   plugins", the screen Kino shows when there is no source yet.

## How long it takes { #timing }

- **GitHub** indexes a new topic (or a repository just made public) on its own schedule: usually
  minutes, with no promised delay.
- **Kino** keeps the list on each device and only asks GitHub again when that copy is older than
  **12 hours**, or when the person taps **Actualizar** (at most once every 60 seconds).
- **Your repository's files** (`raw.githubusercontent.com`) are cached for about 5 minutes: a
  manifest change may take that long to show.

## The order { #ranking }

**From Kino 0.9.54** the app reads the matches 100 at a time (`per_page=100`), in the order the person
picks: "Populares" (most stars first, `sort=stars`, the default) or "Recientes" (most recently updated
first, `sort=updated`). "Cargar más" reads the next 100, and "Buscar en GitHub" finds a plugin by its
repository's name and description, so a plugin with no stars can be found too
([details](publish.md#discovery-0954)).

**Kino 0.9.53 and older** sort by GitHub **stars** and keep the **top 30** of a single search of 50
results; below that nothing is listed. Plugins that fail the rules still use up their slot, so the
list may hold fewer than 30.

Either way, stars put you higher: ask the people who use your plugin to give the repository a ⭐.

A plugin the Kino team recommends shows under "Recomendados", not "De la comunidad". Installing any
plugin from the list goes through the same consent sheet ("Es de la comunidad…"): nothing installs
by itself.

## If it does not show { #not-showing }

Go through [Why my plugin does not appear](publish.md#troubleshooting); every exact rule, with its
numbers, is in [Get found](publish.md#get-found).
