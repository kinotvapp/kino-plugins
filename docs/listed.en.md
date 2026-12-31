# Get listed in Kino

People get your plugin in two ways:

- **By typing its address.** On a phone: the «Plugins» button on the bottom bar ▸ «Add plugins» ▸ **+**; on a TV: Ajustes ▸
  Plugins ▸ **+**. Then `owner/repo`. This always works as long as the repository is public.
- **By finding it in the store, without knowing the address.** The built-in store, **Kino Plugins**, lists every GitHub repository
  with the topic `kino-plugin`. This page explains how to get into that list.

Nobody approves plugins one by one. Follow the five steps and you are in. On a phone there is one store, with the tabs «For you»,
«Popular», «Categories», «Installed» and, when there is something, «Third-party»; the TV shows «From Kino», «Community» and
«Installed». You can also publish a **store of your own** with another list: [Plugin stores](plugin-stores.md).

## How your plugin looks in the store { #store-page }

On a phone, with Kino 1.3.0, every plugin has **a page of its own**: icon, name and type; three facts (signed or not, when it was
updated and the version); the install button, which opens the usual consent sheet; your pictures; the description; which store
it comes from; and similar plugins.

- **Recommended by Kino** has a section of its own. In «Popular» and in the categories they come last.
- **The band on top of «For you»** shows up to 6 plugins, from the recommended and popular ones that have pictures of their own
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
- Declare the lowest `apiVersion` that works for you: with one newer than the person's Kino, they cannot install it.
- An `id` of your own: never the template's `archive-org` nor a recommended plugin's (there are dozens:
  [how to check](publish.md#discovery-hidden)). With someone else's id your plugin is hidden.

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
2. **In the app.** Wait about 15 minutes, open the store (phone: the «Plugins» button ▸ «Add plugins»; TV: Ajustes ▸ Plugins), press
   «Refresh my sources» and search your plugin by name.

## How long it takes and the order { #timing }

The list is rebuilt every 10 minutes and Kino reads it at most once an hour, or right away with «Refresh my sources»; details in
[When it appears](publish.md#discovery-search).

<span id="ranking"></span>The order is ruled by **reliability** (how often it fails for the people who use it); GitHub stars only
break ties, and recommended plugins have their own section ([The order](publish.md#ranking)). Installing any plugin goes through the
same consent sheet: nothing installs by itself.

## If it does not show { #not-showing }

Go through [Why my plugin does not appear](publish.md#troubleshooting); every exact rule, with its
numbers, is in [Get found](publish.md#get-found).
