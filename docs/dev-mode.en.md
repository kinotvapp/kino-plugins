# Plugin developer mode: testing on the device { #dev-mode }

!!! note "Available from Kino 1.1.0"
    Developer mode arrives with Kino 1.1.0 and works with the normal Kino (the community build and the Play Store one),
    nothing to compile. It does not depend on your plugin's `apiVersion`.

The [Node kit](test-locally.md) runs your code under Node. To see it **inside Kino**, on a real phone or TV, without publishing
a release or opening a file by hand, push it from your computer over **adb**: one command packs the plugin, copies it to the
device and asks Kino to install it; with `--watch` it pushes again every time you save, and if the plugin's screen or game is
open it reloads by itself.

```
npm run push -- --watch        # or: node sdk/dev.mjs push --watch
```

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
| `adb: no devices/emulators found` or `more than one device` | Connect the device or pass `--device <serial>` with one from `adb devices`. |
| `no answer from Kino in 60 s (is <package> installed and up to date?)` | The Kino you push to is not installed or is older than 1.1.0. For the Play Store build use `--play`. |
| `refused: …` with `--dest download` | Kino may lack "All files access": use the default destination (`--dest app`). |
| `needs consent on the device` on every push | Your change asks for something new (a host, a capability…): tap **Instalar** on the device. |
| `--watch` does not react | It needs Node 20 or later, and it does not watch `node_modules/`, `.git/` or `packs/`. |

For everything you can test without a device (each function, recorded fixtures, screens in the viewer), keep using
[the Node kit](test-locally.md).
