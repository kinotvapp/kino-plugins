# Push notices from your plugin { #push-notices }

!!! note "Available with Kino 1.0.0"
    A **plugin notice** is a push notification you send to the people who have your plugin installed. It is different from
    [notices in the bell](notifications.md), which your plugin posts from inside the app. Here you send from **outside**:
    a panel, your server or your CI.

## What it is and who receives it { #what }

You write a short notice (title and text, in Spanish, English or both) and Kino shows it as an Android notification.

It reaches a device only if **all** of these are true:

- the person has **your plugin installed**;
- they run **Kino 1.0.0 or newer**;
- the device has **Google Play services** (Fire TV does not, so it gets no push);
- notifications are **on** for Kino.

How it looks: the notice always uses the **installed plugin's own icon and name** (what is inside the message is ignored), on
**its own Android channel** grouped under **"Avisos de plugins"**. People can **mute your channel** in Android settings.
Notices from an 18+ plugin are **hidden while the adults lock is on**. The same notice goes to everyone: you cannot target one
person, and there are no read or delivery statistics.

## Requirements { #requirements }

- A **public GitHub repository** with the topic **`kino-plugin`**.
- You are **admin** of it (owner, collaborator or organization member with admin permission). It is checked on every call.
- A `kino-plugin.json` with an **`id`** on the default branch. A signature is **not** required for notices (it is for the
  [secrets vault](secrets-vault.md)).

## Step 1: enter the panel { #panel }

1. Open **<https://secrets.kinoverse.app/admin>** and press **"Entrar con GitHub"** (scope `public_repo`; the session lasts 8 h,
   **"Salir"** ends it).
2. You see your repositories where you are admin and that carry the `kino-plugin` topic. Click your plugin.
3. A window opens with two tabs, **"Secreto"** and **"Avisos"**. It opens on "Secreto": go to **"Avisos"**.

If the repo has no `id`, the panel says "El repo no tiene un kino-plugin.json con id.".

![Your plugins in the panel, after signing in with GitHub](assets/push-notices/panel-plugins.png)

## Step 2: send one by hand { #by-hand }

The tab starts with "Avisos a quienes tienen tu plugin instalado · 1 al día y 3 por semana". Fill in:

- **"Título (español)"** and **"Texto (español)"**;
- **"Title (English, opcional)"** and **"Text (English, opcional)"**;
- the **destination** field (default `home`): when someone taps the notice, Kino opens your plugin and hands it this value;
  your plugin decides where to take them (see [step 5](#tap)). `home` is the plugin's start.

With a single language, that text reaches everyone. Limits: title up to **65** characters, text up to **240**.

A line tells you your quota: "Te queda N aviso hoy (llevas M esta semana)." or "Sin cupo: N hoy, M esta semana.". Press
**"Enviar aviso"**; the button answers "Enviado ✓" or the error. Below, **"Últimos avisos"** lists your last 10 sends with date,
title and result: "enviado (es + en)", "enviado en es, falló en en" or "no salió (...)".

![The Avisos tab with a notice ready to send, the quota, the latest notices and the key section](assets/push-notices/panel-avisos.png)

## Step 3: generate your key { #key }

To send from a server or CI you need a key. In the same tab, section **"Llave para tu servidor o tu CI"**:

1. Press **"Generar llave"** and confirm ("¿Generar una llave nueva? La anterior deja de funcionar.").
2. The key (`kpn_` + 43 characters) is shown **once**: "Cópiala ahora: no se vuelve a mostrar." Use **"Copiar"**. Kino
   keeps only its hash.
3. Store it as a **CI secret** (for example a GitHub Actions secret named `KINO_PUSH_KEY`) or on your server.
   **Never put it in your plugin's code**: plugin repositories are public.

There is **one active key per plugin**. **Rotate** with "Generar llave" (the old one stops at once). **"Revocar"** disables it
without replacing it ("Llave revocada."). The key remembers your plugin's `id`, name and icon **at the moment you generate it**:
if you change the `id` in `kino-plugin.json`, generate a new key. Sends from the panel always read the current file.

![The newly generated key: shown only once](assets/push-notices/panel-llave.png)

## Step 4: send from your server or CI { #api }

`POST https://secrets.kinoverse.app/push/plugin`, with the headers `Authorization: Bearer kpn_...` and
`Content-Type: application/json`. The body is at most 8 KB:

```json
{
  "es": { "title": "Nuevo capítulo", "body": "Ya está el capítulo 5 de Mi Serie" },
  "en": { "title": "New episode", "body": "Episode 5 of My Show is out" },
  "dest": "series:mi-serie"
}
```

- At least one of `es` / `en`. Inside each, `title` **and** `body` are required (ends are trimmed and control characters
  removed before counting; empty counts as missing).
- `title` up to 65 characters, `body` up to 240.
- With one language, the same text goes to both; with both, each goes to its own.
- `dest` is optional (default `"home"`): any value without spaces or control characters, up to 200 characters. Kino passes it to
  your plugin as is.

```sh
curl -sS -X POST https://secrets.kinoverse.app/push/plugin \
  -H "Authorization: Bearer $KINO_PUSH_KEY" -H "Content-Type: application/json" \
  -d '{"es":{"title":"Nuevo capítulo","body":"Ya está el capítulo 5 de Mi Serie"},"en":{"title":"New episode","body":"Episode 5 of My Show is out"},"dest":"series:mi-serie"}'
```

### Responses

| Code | Body | Meaning |
|---|---|---|
| 200 | `{"send_id":"9f1c...","sent":{"es":{"topic":"plugin.demo.es","ok":true},"en":{"topic":"plugin.demo.en","ok":true}},"quota":{"day":1,"week":1,"left":0}}` | Sent. If Google fails for a language, that one is `{"ok":false,"error":"fcm_failed"}` and it is still 200. A notice where no language went out does not count toward the quota. |
| 400 | `{"error":"<code>","message":"..."}` | `missing_text` (no text in any language, or a title/body missing or empty), `too_long`, `bad_text` (a language that is not an object), `bad_dest`. |
| 400 | `{"detail":"invalid_json"}` | The body is not a JSON object. |
| 401 | `{"detail":"bad_key"}` | Missing, unknown or revoked key. |
| 413 | `{"detail":"too_large"}` | Over 8 KB. |
| 429 | `{"error":"rate_limited","message":"..."}` | The plugin already used its quota. |
| 503 / 502 | `{"error":"push_not_configured"}` / `{"error":"token_failed"}` | The server cannot send. Not your fault: retry later. |

### Quota

**Rolling** windows: at most **1 notice in the last 24 hours** and **3 in the last 7x24 hours**. It counts notices (Spanish +
English is one) and only those that went out in at least one language. The panel and the API **share** the quota of the plugin.

### From GitHub Actions

Fail softly: a failed notice should not break your release.

```yaml
- name: Notify installed users
  run: |
    curl -sS -X POST https://secrets.kinoverse.app/push/plugin \
      -H "Authorization: Bearer ${{ secrets.KINO_PUSH_KEY }}" -H "Content-Type: application/json" \
      -d '{"es":{"title":"Nuevo capítulo","body":"Ya está el capítulo 5"},"en":{"title":"New episode","body":"Episode 5 is out"},"dest":"series:mi-serie"}' \
      || echo "notice not sent"
```

## Step 5: handle the tap in your plugin { #tap }

When the person taps the notice, Kino opens your plugin's screen at its **start route** with `route.args = { dest }`
(**no args at all** for `"home"`). It arrives in `screen({ state, route })` on the first render and in the reserved `open`
event of `screenEvent` if the screen is already alive. A tap while a video plays opens the plugin once the player is closed.

Your plugin decides where to go: a known `dest` (say `series:mi-serie`) shows that item; no `dest` shows your home; an
**unknown** `dest` must also **show your home**, never a blank screen (the plugin may be older than the notice).

A working example is in the kit: **kit example `notice-dest`**, at
[`docs/plugins/examples/notice-dest`](https://github.com/kinotvapp/kino-plugin-sdk/tree/main/docs/plugins/examples/notice-dest)
in `kinotvapp/kino-plugin-sdk`. For the screens themselves, see [Plugin screens](screens.md).

## Good practice and privacy { #practice }

- Send **real news** only: new content, an important fix. No "come back to the app" reminders: people mute channels fast.
- Keep the key secret and rotate it if it leaks.
- **Delivery is best effort**: Google may deliver late, for instance if the phone is asleep. Do not depend on it for anything
  critical.
- **Privacy:** to receive notices, the device subscribes to topics named after the plugins it has installed
  (`plugin.<id>.<es|en>`), so **Google learns which plugins a device has**. The server keeps only time, plugin, channel,
  topic, title and result of each send, never keys or tokens. There is no API to list past sends: use "Últimos avisos".
