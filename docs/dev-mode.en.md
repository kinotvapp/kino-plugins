# Plugin developer mode: testing on the device { #dev-mode }

!!! note "Available from Kino 1.1.0"
    Developer mode arrives with Kino 1.1.0 and works with the normal Kino (the community build and the Play Store one),
    nothing to compile. It does not depend on your plugin's `apiVersion`.

The [Node kit](test-locally.md) runs your code under Node. To see it **inside Kino**, on a real phone or TV, without publishing
a release or opening a file by hand, push it from your computer over **adb**: one command packs the plugin, copies it to the
device and asks Kino to install it; with `--watch` it pushes again every time you save, and if the plugin's screen or game is
open it reloads by itself.

```
node sdk/dev.mjs push --watch  # or, if your package.json has the script: npm run push -- --watch
```

Never used Node or adb? Start with the [step by step](#step-by-step). If you already have them, skip to [the reference](#adb).

## Step by step: from zero to `--watch` running { #step-by-step }

For someone who has never used Node or adb. At the end you will have a terminal open that installs your plugin on the phone
or TV every time you save a file. Commands go in a terminal: **PowerShell** on Windows, **Terminal** on macOS, your desktop's
terminal on Linux. Where a command differs by system, there is one per system.

### Step 1. Install Node.js 20 or later { #sbs-node }

`--watch` needs Node 20 or later (the rest of the kit runs on Node 18). Install the **LTS** release:

- **Windows:** the installer from [nodejs.org](https://nodejs.org/), or in PowerShell:

    ```
    winget install OpenJS.NodeJS.LTS
    ```

- **macOS:** the installer from [nodejs.org](https://nodejs.org/), or with [Homebrew](https://brew.sh/):

    ```
    brew install node
    ```

- **Linux:** your distribution's package is often old; check the version it ships. On Debian or Ubuntu,
  [NodeSource](https://github.com/nodesource/distributions)'s repository gives you the LTS:

    ```
    curl -fsSL https://deb.nodesource.com/setup_lts.x | sudo -E bash -
    sudo apt install -y nodejs
    ```

Close the terminal, open a new one (so it finds what you just installed) and check:

```
node -v
```

It must say `v20` or a higher number (for example `v22.12.0`).

### Step 2. Install adb { #sbs-adb }

adb comes in Google's **Android SDK Platform-Tools**. You don't need Android Studio.

- **Windows:**

    ```
    winget install Google.PlatformTools
    ```

- **macOS:**

    ```
    brew install --cask android-platform-tools
    ```

- **Linux (Debian or Ubuntu):**

    ```
    sudo apt install adb
    ```

- **Without a package manager (any system):** download the ZIP from
  [developer.android.com/tools/releases/platform-tools](https://developer.android.com/tools/releases/platform-tools),
  unzip it (for example to `C:\platform-tools` or `~/platform-tools`) and add that folder to the `PATH`. On Windows:
  **Edit the system environment variables ▸ Environment Variables ▸ Path ▸ New**. On macOS or Linux, add
  `export PATH="$HOME/platform-tools:$PATH"` at the end of `~/.zshrc` or `~/.bashrc`.

Open a new terminal and check:

```
adb version
```

It must say `Android Debug Bridge version …`. If you would rather not touch the `PATH`, the kit takes the full path with
`--adb <path>` or in the `ADB` variable (for example `--adb C:\platform-tools\adb.exe`).

### Step 3. Get a plugin { #sbs-plugin }

The command runs **inside the plugin's folder**, which must hold `kino-plugin.json` and the kit's `sdk/` folder. The easiest
start is a template, which already has the kit:

- [kinotvapp/kino-plugin-archive](https://github.com/kinotvapp/kino-plugin-archive): the simplest (archive.org search and
  videos).
- [kinotvapp/kino-plugin-own-server](https://github.com/kinotvapp/kino-plugin-own-server): the complete example.

```
git clone https://github.com/kinotvapp/kino-plugin-archive.git
cd kino-plugin-archive
```

`git clone` needs [Git](https://git-scm.com/downloads). Without Git, on the template's page press **Code ▸ Download ZIP**,
unzip it and enter that folder with `cd`. For a real plugin of your own, create your own repository from the template with
**Use this template** ([Where the `sdk/` comes from](first-plugin.md#get-the-sdk)). You can also ask the kit for a skeleton
with `node sdk/init.mjs my-plugin` and copy `sdk/` and `contract.json` into it ([Your first plugin](first-plugin.md)).

The templates have no `package.json`, so in them the command is always `node sdk/dev.mjs push`. `npm run push` exists only
where a `package.json` defines the `push` script (`init.mjs`'s game and bundle skeletons have it).

### Step 4. Prepare the device { #sbs-device }

First turn on Android's **Developer options**: in **Settings ▸ About phone** (or **Device information**; on a TV,
**Settings ▸ System ▸ About**), tap **Build number** seven times in a row. The exact name changes by brand.

- **Phone, over a cable:**
    1. **Developer options ▸ USB debugging**: turn it on.
    2. Plug the phone into the computer with a USB cable that carries data.
    3. The phone shows **Allow USB debugging?**: tick **Always allow from this computer** and tap **Allow**.
- **TV or TV box, over the network:**
    1. **Developer options ▸ Network debugging** (or "ADB debugging", or "USB debugging" on Google TV): turn it on.
    2. Find the TV's IP in its network settings (something like `192.168.1.50`). The TV and the computer must be on the same
       network.
    3. On the computer:

        ```
        adb connect 192.168.1.50:5555
        ```

    4. The TV shows **Allow debugging?**: tick **Always allow** and accept. If `adb connect` said `failed to authenticate`,
       accept on the TV and run `adb connect` again.

Check that adb sees it:

```
adb devices
```

The device must show with the word `device` next to it (for example `R58M123ABC  device` or `192.168.1.50:5555  device`).
If it says `unauthorized`, the prompt on the device is still waiting; if nothing shows, check the cable or the IP.

### Step 5. Turn on the switch in Kino { #sbs-switch }

You need **Kino 1.1.0 or later** on the device (the community build or the Play Store one). In Kino:
**Ajustes ▸ Ajustes de todos los perfiles ▸ Plugins ▸ Modo desarrollador de plugins** (*Settings ▸ Settings for all
profiles ▸ Plugins ▸ Plugin developer mode*), and turn it on. A **DEV** chip shows on every screen while it is on.
[More about the switch](#switch).

### Step 6. First push, without `--watch` { #sbs-first-push }

From the plugin's folder:

```
node sdk/dev.mjs push
```

With the Play Store build add `--play` (`node sdk/dev.mjs push --play`). The kit packs the plugin, copies it to the
device and prints one line with Kino's answer:

- The first time it prints `needs consent on the device: archive-org 1.6.4`: the usual install sheet opens on the device;
  tap **Instalar**. This happens on the first push of each plugin and whenever the plugin asks for something new
  ([When Kino asks](#consent)).
- Run `node sdk/dev.mjs push` again: now it prints `installed: archive-org 1.6.4`, without asking anything. The plugin is in
  Kino, marked **DEV** in Plugins.

Any other line is in [the answers table](#what-it-does) and in [Common problems](#troubleshooting).

If you use an AI assistant with the [kit's MCP server](mcp.md), it can do this single push for you (the `kino_push` tool, see
[the MCP server](mcp.md#kino-push)); `--watch` always runs in your terminal.

### Step 7. Leave it running with `--watch` { #sbs-watch }

```
node sdk/dev.mjs push --watch
```

(`npm run push -- --watch` only if your `package.json` defines the `push` script.) It pushes once right away, then prints
`watching <folder> (Ctrl+C to stop)` and waits. Leave that terminal open and work in your editor: every time you save a file
that changed, about 0.4 s later it pushes again and prints another `installed: …` line. If the plugin's screen or game is open
in Kino, it reloads by itself; otherwise, open it to see the change. An error never stops the watch: fix it and save again.

- **Several devices connected:** say which one with `--device` and the name `adb devices` shows:
  `node sdk/dev.mjs push --watch --device 192.168.1.50:5555`. For two devices at once, open one terminal per device.
- **The Play Store build:** add `--play`.
- **Your logs:** in another terminal, `adb logcat -s KinoPlugin/archive-org KinoDev` (replace `archive-org` with your
  plugin's `id`; [more](#logcat)).

### Step 8. Stop it { #sbs-stop }

In the `--watch` terminal, press **Ctrl+C**. When you are done testing, turn **Modo desarrollador de plugins** off in Kino.

### Step 9. If something fails { #sbs-problems }

| What you see | What to do |
| --- | --- |
| `node` is not recognized / `command not found` | Node is not installed or the terminal predates the install: open a new one ([step 1](#sbs-node)). |
| `spawnSync adb ENOENT` | The kit cannot find adb: add it to the `PATH` or pass it with `--adb <path>` ([step 2](#sbs-adb)). |
| `no kino-plugin.json in <folder>` | You are not inside the plugin's folder: enter it with `cd` ([step 3](#sbs-plugin)). |
| `Command failed: adb … shell mkdir …` | adb did not reach the device. Run `adb devices`: if nothing shows, connect it ([step 4](#sbs-device)); if it says `unauthorized`, accept the prompt on the device; if several show, use `--device <serial>`. |
| `devmode off` | Turn on the switch ([step 5](#sbs-switch)). |
| `no answer from Kino in 60 s …` | That Kino is not installed or is older than 1.1.0; with the Play Store build use `--play`. |
| `refused: <why>` | Kino refused the plugin; the reason says what to fix. Run `node sdk/validate.mjs .` ([the answers table](#what-it-does)). |
| `--watch` does nothing on save | Check `node -v` (it needs 20 or later), that you save inside that folder and not in `node_modules/`, `.git/` or `packs/`, and that the file really changed. |

Everything else is in [Common problems](#troubleshooting).

## 1. Turn on adb debugging on the device { #adb }

- **Phone:** Android's developer options ▸ **USB debugging** (and plug it in), or **Wireless debugging**
  (`adb pair <ip>:<port>` then `adb connect <ip>:<port>`).
- **TV or TV box:** developer options ▸ **Network debugging** (or "ADB debugging"), then `adb connect <ip>:5555`.

`adb devices` must list it. Use the `adb` of Android's *platform-tools* (or point to another one with `--adb` or the `ADB`
variable).

## 2. Turn on the switch in Kino { #switch }

**Ajustes ▸ Ajustes de todos los perfiles ▸ Plugins ▸ Modo desarrollador de plugins** (*Settings ▸ Settings for all profiles ▸
Plugins ▸ Plugin developer mode*).

- It is **off** by default.
- It belongs to **this device** only: never synced to the person's other devices nor restored from a backup.
- While it is on, Kino shows a small **DEV** chip on every screen, so you don't forget it.

## 3. Push the plugin { #push }

From the plugin's folder (with `sdk/` copied in, as always):

```
npm run push                   # the game and bundle templates have it; otherwise: node sdk/dev.mjs push
npm run push -- --watch        # pushes again every time you save (npm needs the -- before the kit's options)
node sdk/dev.mjs push my-plugin --device R58M123 --watch
```

If your `package.json` lacks the script, add it:

```json
{ "scripts": { "push": "node sdk/dev.mjs push" } }
```

| Option | What it does |
| --- | --- |
| `[folder]` | The plugin's folder (the current one by default). |
| `--device <serial>` (or `-s`) | The device of `adb devices` to push to (needed when more than one is connected). |
| `--watch` | Watches the folder (not `node_modules/`, `.git/` or `packs/`) and pushes again 0.4 s after the last save that changed a file's content (Node 20 or later). An error never stops the watch: it is said and the next save tries again. |
| `--package <id>` / `--play` | The Kino to push to: `com.arkiv.player.light` by default (the community APK); `--play` for the Play Store build (`app.kinoverse`). |
| `--dest app` / `--dest download` | Where the file goes: Kino's own folder (`/sdcard/Android/data/<package>/files/kino-dev/`, the default, readable with no permission) or `/sdcard/Download/kino-dev/` (Kino reads it only where Android lets it: "All files access" on Android 11 and later). |
| `--build "<command>"` | Runs a command before every push (the bundle template's `npm run push` passes `--build "npm run build"`). |
| `--adb <path>` | The adb to use (or the `ADB` variable); `adb` from the `PATH` otherwise. |

### What the kit does { #what-it-does }

1. Packs the plugin into a `.kinoplugin` with exactly the files Kino's own export holds
   ([Exporting and importing a plugin](plugin-files.md)): the manifest, its entry, its icons and, for a game,
   `kino-files.json` and every file under `game/`; never `packs/`. It first refreshes a game's file list, as `npm run build`
   does.
2. Copies it to the device with `adb push`.
3. Asks Kino to install it (sending the file's sha256 along).
4. Prints Kino's answer:

| Answer | What it means |
| --- | --- |
| `installed: <id> <version>` | Installed. If the plugin's game or screen is open, it reloads in place: a game starts over with the new files and keeps its `localStorage` and `kino.storage`; a screen asks your code for its tree again. |
| `needs consent on the device: <id> <version>` | Kino opened Plugins with the normal consent sheet: tap **Instalar** on the device. Nothing was installed yet. |
| `refused: <why>` | The same refusals as opening a `.kinoplugin` (an invalid manifest, a file the manifest does not name, an id that belongs to someone else...), a file outside the two folders above, or a file whose sha256 is not the one sent. |
| `devmode off` | The switch is off on the device: nothing was read. |

On `refused` and `devmode off` the kit deletes the copy it pushed, so nothing is left in the folder. Without `--watch`, the
command exits 0 only when the answer was `installed`; with no answer from Kino within 60 s it says `no answer from Kino in 60 s`.

## 4. Read your logs { #logcat }

```
adb logcat -s KinoPlugin/<id> KinoDev
```

- `KinoPlugin/<id>`: your `kino.log` lines, which a pushed plugin **always** writes under its own tag (no need to switch on
  "Modo debug"), and a pushed game's page errors, with their message cut at 300 characters.
- `KinoDev`: the pushes' answers.

## When Kino asks { #consent }

- **The first push of a plugin id** always shows the consent sheet on the device, as does a push over a plugin with that id
  that developer mode did **not** install (one from a store, a repository or a file you opened).
- After that, a push that **asks for nothing new** installs without asking, like an approved update.
- One that **asks for anything new** (a host, a permission, a capability, any-host access, telemetry...) shows the sheet
  again.

A plugin installed this way is a **local plugin** marked **DEV** in Plugins: it has no address, never checks for updates and
stays on this device only (it is never offered to the person's other devices). **Signatures are not checked on a push**:
publish and install from your repository to test signing ([Signed plugins](signed.md)).

## Security: who can push { #security }

- Kino's receiver is protected by Android's `DUMP` permission, so a push can come only from **adb**, or from an app someone
  granted `DUMP` with adb (`pm grant`).
- Even then: the switch must be on (it is off by default, and with it off Kino ignores every push without reading anything);
  the first push of an id and anything new ask on the device; and Kino installs only a file from the two folders above whose
  sha256 is the one the kit sent over adb with the push (the file is deleted once read).
- **Turn it off when you are done.**

## Common problems { #troubleshooting }

| What you see | What to check |
| --- | --- |
| `devmode off` | Turn on **Modo desarrollador de plugins** on the device (step 2). |
| `Command failed: <adb> shell mkdir -p …` | Connect the device or pass `--device <serial>` with one from `adb devices`. |
| `no answer from Kino in 60 s (is <package> installed and up to date?)` | The Kino you push to is not installed or is older than 1.1.0. For the Play Store build use `--play`. |
| `refused: …` with `--dest download` | Kino may lack "All files access": use the default destination (`--dest app`). |
| `needs consent on the device` on every push | Your change asks for something new (a host, a capability…): tap **Instalar** on the device. |
| `--watch` does not react | It needs Node 20 or later, and it does not watch `node_modules/`, `.git/` or `packs/`. |

For everything you can test without a device (each function, recorded fixtures, screens in the viewer), keep using
[the Node kit](test-locally.md).
