# Publishing your plugin

## To appear in the app, two things { #appear-in-the-app }

People can always install your plugin by typing `owner/repo`, or by pasting the URL of its
`kino-plugin.json` ([below](#manifest-url)). To make it **show up on its own** in
Kino's plugin store, you need:

1. **The topic `kino-plugin` on the GitHub repository.** It is the only way the app discovers a
   plugin. Set it on the repository that holds `kino-plugin.json` (About ▸ ⚙ ▸ Topics), and keep the
   repository public and not a fork.
2. **A `description` in `kino-plugin.json`** (up to 300 characters). It is the text on your card in
   the app; without it the card has no text. (The GitHub repository description is not read by the
   app, but set it too, for people who open your repository.)

One command does the topic and the repository description:

```
gh repo edit OWNER/REPO --add-topic kino-plugin --description "What your plugin does, in one line"
```

Step by step, with the exact clicks and how to check it: [Get listed in Kino](listed.md).

Then wait: the list is rebuilt every 10 minutes and Kino reads it at most once an hour, or right away with «Refresh my sources»
([When it appears](#discovery-search)). If it still does not appear, see [Troubleshooting](#troubleshooting).

1. **Create a public GitHub repository** and put `kino-plugin.json` and your entry file (for
   example `plugin.js`) at its root, plus an optional `icon.png` and a `README.md`. Add
   `.kino-storage.json` to `.gitignore`. (A plugin can also live in a subfolder; people then type
   `owner/repo/sub/dir`.)
2. **People install it** in Kino. On a phone: the «Plugins» button on the bottom bar ▸ «Add plugins» ▸ «+». On a TV: Ajustes ▸
   Plugins ▸ «+». There they type `owner/repo` in the field ("Escribe
   usuario/repositorio de GitHub o pega la URL del manifest (kino-plugin.json)") and pressing
   "Agregar". To point at a release, they type `owner/repo@v1.0.0`. Tag your releases so that people
   can pin them. They can also paste the URL of your `kino-plugin.json` on GitHub, on
   raw.githubusercontent.com or on jsDelivr (`https://cdn.jsdelivr.net/gh/owner/repo@v1.0.0/kino-plugin.json`;
   jsDelivr needs an exact ref such as `@main` or `@v1.0.0`, `@latest` is the default branch, a range
   such as `@1` is refused): Kino turns any of those into the repository address
   ([every address Kino accepts](index.md#what-a-plugin-is)).
3. **A private repository cannot be installed.** Kino reads your files from
   `raw.githubusercontent.com` without any credentials, and GitHub answers a private repository with
   "not found". Make the repository public, or the plugin cannot be installed.
4. <span id="updates"></span>**To ship an update, raise `version`** (a strictly higher `MAJOR.MINOR.PATCH`; an unchanged or
   lower number is treated as "already up to date", so a fix without a version bump never reaches
   anyone). Kino checks for updates at most once a day per plugin, and when the person taps
   "Buscar actualización". From Kino 0.9.50 it also checks every installed plugin when the app starts
   (at most once every 12 hours).
    - If the new version does not add anything to `hosts`, `permissions`, `download`, `drm` or an
      `insecureHttp` host, and needs a supported `apiVersion`, it is installed silently.
    - If `hosts` or `permissions` grow, or the manifest newly declares `download`, `drm`, or marks an
      already-approved host `insecureHttp`, Kino does **not** apply it: the plugin shows "Actualización
      disponible — requiere tu aprobación" and the person sees the new ones (marked "nuevo") before
      accepting. Removing them needs no approval.
    - A new **required** setting does not block the update: it installs and the plugin shows "Falta
      configurar" until the person fills it in.
    - If the new version needs a higher `apiVersion` than the app supports, the check reports "Este
      plugin necesita una versión más nueva de Kino" and the installed version keeps working.
    - While an update waits for approval, the «Plugins» button (phone) and the Plugins entry in Ajustes (TV) show a badge with how many wait, and a failed call of that plugin says "Hay una versión nueva de &lt;name&gt;:
      actualízala en Ajustes ▸ Plugins" (on a phone, "… en Mis plugins (botón Plugins) ▸ Agregar plugins") instead of the usual error (a refused host, your
      [`userMessage`](contract.md#user-message) and `auth_required` still win over it). Kino never
      approves on the person's behalf in that check.
    - **After a Kino update**, the first start checks every plugin that was installed and enabled
      before it, right away. In this release (a build switch Kino will turn off later) the updates that
      wait for approval are then installed **without asking**, once, and only when read from the
      plugin's own install address; a one-time notice "Se actualizaron tus plugins" lists each plugin
      and what it may do now (for example "Envía registros de errores a Kino"), with shortcuts to its
      tab in Ajustes, to disable it and to uninstall it. With the switch off, a one-time sheet "Hay
      actualizaciones de tus plugins" offers "Actualizar todos" and shows each consent sheet in turn.
      Later updates of your plugin follow the rules above.
5. **Give it time.** GitHub serves raw files with a cache of about five minutes (measured:
   `cache-control: max-age=300`), so a change you just pushed can take that long to be visible to an
   install or an update check.
6. **Keep the `id` and the address.** An `id` that is already installed from a different address is
   refused ("Ya hay un plugin con ese id"), so renaming or moving your repository makes it a
   different plugin for the people who installed it. The same goes for a plugin installed from a
   manifest URL: that URL is its address.

The same approval applies to the other additions that need a line on the consent sheet: `channels`
([Live channels](live-channels.md#en-vivo-tab)), `"liveStreamHosts": "any"`
([Channels from any server](live-channels.md#live-stream-hosts)), `"streamHosts": "any"`
([Playing from any server](manifest.md#stream-hosts)), `migrate` ([Moving saved titles](migrate.md)),
`telemetry` or a move from `true` to `"verbose"` ([Logs and telemetry](diagnostics.md#telemetry)),
`"browser"` or a move from `true` to `"pages"` ([Hidden browser](browser.md#permission); also on the
automatic pass after a Kino upgrade) and `secrets` in a plugin that had none
([Sealed secrets](manifest.md#secrets); adding, changing or removing a secret after that asks
nothing). Hosts the person approved while your plugin ran ([A host you forgot](contract.md#forgotten-host))
and the broad video permission carry over to every update. A plugin with `secrets` only updates from
its default branch, with no `@ref`.

### Sharing it by its manifest URL { #manifest-url }

From the Kino version after 0.9.49 you can also share your plugin as the `https` URL of its `kino-plugin.json`, on GitHub or on any other
public server (your site, GitHub Pages, jsDelivr's `npm/`); the file must be named exactly
`kino-plugin.json`, and `entry` and `icon` are read next to it. A plugin hosted **outside GitHub**:

- cannot use [sealed secrets](manifest.md#secrets) (a manifest with `secrets` installed from a URL is
  refused) and always counts as **unsigned** (a [signature](signed.md) is bound to `owner/repo`);
- updates the same way (Kino re-reads that URL and applies a higher `version`, with the same
  approvals), and that URL is its identity, so do not move it;
- is **never listed in the store**: its list only searches GitHub repositories with the
  `kino-plugin` topic. To be found, publish on GitHub with the topic.

All the rules: [Installing from a manifest URL](index.md#manifest-url).

## Before you publish { #checklist }

Check that:

- `node sdk/validate.mjs . --run <function> ...` passes for every capability you declare;
- `"entry"` (and `"icon"`) are written **without a leading `./`**: `"plugin.js"`, never `"./plugin.js"`.
  Kino 0.9.45 and older refuse it and the plugin does not install ([why](manifest.md#entry-dot-slash));
- if you want people to know it is yours, [sign it](signed.md) (`apiVersion` 5, Kino 0.9.45+) and sign
  again after every change to `plugin.js` or `version`; the private key is never committed;
- every host your plugin talks to (and every stream and subtitle host) is in `hosts`, including the
  bare domain next to its `*.` form;
- there is no `throw` before the first `await` in a function that a caller wraps in `try`/`catch`
  ([the rejection trap](engine-limits.md#rejection-trap));
- your file uses none of the [missing globals](engine-limits.md#not-node);
- you installed it in Kino and it searches, lists episodes and plays.

## Get found: appear in the store { #get-found }

Kino ships a built-in store, **Kino Plugins** ([Plugin stores](plugin-stores.md#kino-plugins)). It builds its list from every public
GitHub repository with the topic `kino-plugin`; nobody approves them one by one. On a phone there is one store, with the tabs
«For you», «Popular», «Categories», «Installed» and, when there is something, «Third-party». The TV shows «From Kino», «Community»
and «Installed».

> **Important: without the `kino-plugin` topic, Kino will not find your plugin.** Put it on **the repository that contains
> `kino-plugin.json`** (a common mistake: adding it to another repository by the same author that only holds data, such as an
> `.m3u` playlist). Check it in 10 seconds:
>
> ```
> curl -s https://api.github.com/repos/OWNER/REPO | tr -d ' \n' | grep -o '"topics":\[[^]]*\]'
> ```
>
> `"kino-plugin"` must appear inside `topics`. An empty `"topics":[]` means Kino cannot see you yet.

!!! note "Kino 0.9.76 and older"
    They do not use the store: they search GitHub by themselves, ordered by stars. The rules below serve them too.
    <span id="discovery-0954"></span>

### Every requirement, one by one { #discovery-requirements }

| # | Requirement | The rule |
| --- | --- | --- |
| 1 | **A public repository that is not a fork** | The search asks `fork:false`. Create yours with "Use this template" or from scratch, never with "Fork". |
| 2 | **The topic `kino-plugin`** | On the repository that holds `kino-plugin.json` (About ▸ ⚙ ▸ Topics, or `gh repo edit owner/repo --add-topic kino-plugin`). |
| 3 | **`kino-plugin.json` at the root, on the default branch** | The list reads `https://raw.githubusercontent.com/<owner>/<repo>/HEAD/kino-plugin.json`. One in a subfolder or on another branch is not found. |
| 4 | **A valid manifest** | At most 16 KB, with `id` and `name`. The list looks only at that; at install Kino applies [every rule](manifest.md), so pass `node sdk/validate.mjs .`. |
| 5 | **Not `"discoverable": false`** | Leave it out or set `true`. |
| 6 | **An `id` of your own** | See [Why a valid plugin can still be hidden](#discovery-hidden). |

The card shows your manifest's `name` and `description` (up to 300 characters), your `icon` (a square PNG of at most 128 KB) and,
if you add them, your [`screenshots`](listed.md#store-page). The store does not use the GitHub repository description.

A plugin whose `apiVersion` is newer than the person's Kino may show up, but installing it answers «Este plugin necesita una versión
más nueva de Kino»: declare the lowest number that works for you.

### When it appears { #discovery-search }

- The list (`index.json`) is rebuilt **every 10 minutes**. GitHub then takes about 5 more minutes to drop its cached copy of it.
- Kino reads it again **at most once an hour**, when it syncs its stores (by default every 2 hours, on Wi-Fi only), or right away
  with «Refresh my sources».
- Between two reads, each sync also asks GitHub for the repositories of the topic that changed recently.
- GitHub indexes a new topic, or a newly public repository, on its own schedule: usually minutes, with no promised delay.

### If the list cannot be read or is old { #discovery-fallback }

Kino keeps what it already had (the first time, the list that ships in the app). On a phone, from Kino 1.3.0, the person can also
press **«Search GitHub directly»** (the store's ⋮ menu, or the notice shown when the list is more than 24 hours old or could not be
read): the store walks the whole topic, up to the 1,000 results GitHub hands over ([how it works](plugin-stores.md#github)).

### The order { #ranking }

- **Reliability rules.** The store orders by how often each plugin fails for the people who use it (over the last days). **GitHub
  stars only break ties.** A plugin with no data yet sits in the middle, neither buried nor on top.
- **The ones Kino recommends** have a section of their own («Recommended by Kino») and come last in «Popular» and in the categories.
- Kino may pin a plugin within the first places.
- «Recently updated» goes by your last push, and «Latest additions» by the date you created the repository.

### Why a valid plugin can still be hidden { #discovery-hidden }

- **A recommended plugin's `id`.** The ids in [Kino's catalog](https://github.com/kinotvapp/kino-plugins/blob/main/catalog.json) belong to their owners: another repository using one is
  dropped. There are dozens and they change, so check before you pick yours:

    ```
    curl -s https://raw.githubusercontent.com/kinotvapp/kino-plugins/main/catalog.json | grep -o '"id": *"[^"]*"'
    ```

- **Two repositories with the same `id`.** Only one is listed: the recommended one and, if neither is, the first by address
  (`owner/repo`, alphabetically). **Always change the template's `id`.**
- **The id `kino-plugins`** belongs to Kino's store, and `live`, `local`, `unknown`, `plugin`, `own`, `subtitle-keys`,
  `subtitle-prefs`, `kino` and `kino-user` are Kino's own names: a plugin with one of them does not install.
- **Already installed from another repository with that `id`:** the store shows it but will not install it.
- **A repository taken down.** The ones in [`community-blocklist.json`](claims.md) do not show.
- **18+:** seen only while the person's 18+ code is unlocked. **`devices`:** on a platform you leave out, it is not seen.

### "Mi plugin no aparece": troubleshooting { #troubleshooting }

1. **Does GitHub see the topic?** Use the command above. Also check that the repository is public and not a fork (under a fork's name
   it says "forked from …").
2. **Is the manifest there?** Open `https://raw.githubusercontent.com/<owner>/<repo>/HEAD/kino-plugin.json`. A 404 means it is not at
   the root of the default branch.
3. **Is it valid?** `node sdk/validate.mjs .` must exit 0, without the line "No aparecerá en la búsqueda de Kino".
4. **Is the `id` yours?** Compare it with the catalog (above), and do not keep the template's `archive-org`.
5. **Did you wait?** About 15 minutes for the list, then «Refresh my sources» in Kino.
6. **Can that device see it?** Check [`devices`](manifest.md#devices) and, to install it, the `apiVersion`.

## If your repository disappears: the plugin file { #plugin-files }

From Kino 0.9.74 a person can export any installed plugin as a `.kinoplugin` file
and install it on another phone as a local plugin; your signature is kept and, if you republish in a new repository
signed with the same key, it can update from there. Everything in
[Exporting and importing a plugin file](plugin-files.md).
