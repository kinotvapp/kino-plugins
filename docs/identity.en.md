# Identity: knowing who the person is without a sign-up { #identity }

!!! note "Available with Kino 0.9.77"
    `identity` is `apiVersion` 15 and arrives with Kino 0.9.77. An older version refuses these
    plugins with «Este plugin necesita una versión más nueva de Kino».

`identity` lets your plugin's server know **who the person is without asking for a username or a password**. It is a
**declarative** capability (you export nothing new), cannot stand alone (a [screen](screens.md) or a
[panel](player-panel.md) action uses it) and is not offered through [`enhancements`](enhancements.md): the plugin declares
`apiVersion` 15 itself.

!!! warning "The token goes only to the author keys Kino trusts"
    **Only plugins signed with one of the author keys in `contract.json` `kinoIdentity.tokenAuthors` get the `token`**:
    `07DA-B67F-2ACF-B4D3` (Kino's own) and, from Kino 0.9.88, `E04E-EA25-1A34-290E` (a second author key Kino trusts like
    its own); Kino 0.9.87 and older give it to `07DA-B67F-2ACF-B4D3` only. A debug build of Kino gives it to any author, for
    development. The token works as a login for every server that trusts Kino's bot and its payload names the Telegram
    account, so any other author (a community plugin) never gets it, whatever the person approved: from Kino 0.9.88 it still
    gets `id` and, with a challenge, the [attestation](#challenge); Kino 0.9.87 and older refuse it with
    `permission_denied`. A per-plugin token from the bot would lift this restriction.

```json
"capabilities": ["screen", "identity"]
```

## The call { #call }

```js
const { id, token } = await kino.identity.telegram(); // token only for the author keys above
```

- **`id`** is a **pseudonym of the person for your plugin**: the first 32 hex characters of SHA-256 of
  `"kino-identity-v1\n" + yourPluginId + "\n" + telegramAccountId`. It is the same on every install and every device of the
  person and **different for every plugin**. You never receive the Telegram id or the username.
- **`token`** is the token Kino's bot signed for this device (`base64url(payload).base64url(Ed25519 signature)`). Your server
  verifies it with the bot's public key. It still names the Telegram account, so treat it as a credential: **never log or
  show it**. It is optional in `kino.d.ts`: a plugin by any other author gets no `token`, and without it your server cannot
  check the `id` against the bot, so treat that `id` as a pseudonym your plugin reports and use the
  [attestation](#challenge) to bind a session to this install and to your own code.

## With a challenge: binding the session to this device and to your code { #challenge }

```js
const who = await kino.identity.telegram({ challenge }); // the nonce your server issued
// who = { id, token?, deviceKey, signature, author, codeHash }
```

`challenge` is a nonce from your server: 16 to 128 characters of `A-Z a-z 0-9 _ -`. With it, Kino also **signs**
(SHA256withECDSA, curve P-256, with a non-exportable key of its own for **your plugin on this install**, held in the Android
Keystore, created on first use and never synced or backed up) the UTF-8 bytes of:

```
"kino-identity-v2\n" + yourPluginId + "\n" + challenge + "\n" + author + "\n" + codeHash
```

| Field | What it is |
| --- | --- |
| `deviceKey` | The public key (X.509 SubjectPublicKeyInfo DER), base64url without padding. |
| `signature` | The DER signature, base64url without padding. |
| `author` | The fingerprint of the author key Kino verified and pinned when your signed plugin was installed (for example `07DA-B67F-2ACF-B4D3`), or `""` for an unsigned plugin. |
| `codeHash` | The lowercase hex SHA-256 of the entry file Kino runs (the runtime refuses a script whose bytes differ). |

`author` and `codeHash` come from Kino's record of the installed plugin, **never from your code**. So your server can:

1. issue a one-use `challenge`;
2. verify the `token` with the bot's public key;
3. verify the `signature` with `deviceKey` over the bytes above;
4. **require its own fingerprint in `author`** (and, if it wants, a known `codeHash`): a modified copy of your plugin cannot
   log in;
5. bind the session to `deviceKey` and refuse a replayed token.

Keys are per plugin, so two plugins cannot match the person by key. A reinstall makes a new key.

## When you can call it { #when }

Only inside a call **the person started**: what a `screen`, a `screenEvent` or a `panelAction` runs. Never from a screen
timer's tick, a [background job](jobs-and-shared.md#jobs), Home, search, play or sync. At most **10 calls a minute** per
plugin.

## Errors { #errors }

`kino.identity.telegram` rejects with an error carrying one of these `code`s:

| `code` | When |
| --- | --- |
| `permission_denied` | The person did not approve it or switched it off, the plugin is disabled, the owner's switch, or the call is not one of the allowed ones; on Kino 0.9.87 and older also a plugin not signed with Kino's key. |
| `not_available` | This device holds no token (the person has not linked Telegram on this device yet: from Kino 1.1.0 Kino offers it over your screen, see [Linking Telegram](#linking)) or the key could not sign. From apiVersion 29 your screen can answer `go.relinkTelegram`, which opens Kino's own «Reautenticar Telegram» screen. |
| `rate_limited` | More than 10 calls in a minute. |
| `bad_request` | Options that are not an object, an unknown key or a `challenge` that does not match the pattern. |

Detect it with `typeof kino.identity === "object"` and **still** catch the errors. Always keep another way in without it (or
say what is missing): the person can switch it off whenever they want.

## Linking Telegram: when Kino asks (Kino 1.1.0) { #linking }

!!! note "A Kino 1.1.0 change"
    It is a Kino change, not a contract one: your plugin declares nothing new. What changes is **when** the person has a
    Telegram token on the device.

Up to Kino 1.0.0, Kino asked to validate Telegram when it opened. **From Kino 1.1.0 it no longer asks when the app opens**:
the person links Telegram (joins the Kino group on Telegram; the bot gives them the invite and links them, only once per
device) only when a plugin that declares `identity` or [`vault`](vault.md) needs it. Kino asks in three places:

1. **On install.** If the plugin, or one it brings in [`bundles`](manifest.md#bundles), declares `identity` or `vault` and this
   device holds no token naming a Telegram account, the install stops on a Kino sheet before installing anything, wherever
   the plugin comes from (a store, a repository, a URL, a file):
    - the plugin itself: «Para usar este plugin debes unirte al grupo de Kino en Telegram» ("To use this plugin you need to
      join the Kino group on Telegram") — «Solo una vez en este aparato: el bot te da la invitación y te vincula.» ("Only once
      on this device: the bot gives you the invite and links you.");
    - only a bundled one: "To use &lt;name&gt; you need to join the Kino group on Telegram" — "&lt;name&gt;, which is
      installed too, needs it.", with an **Install without &lt;name&gt;** option that installs the rest without that plugin;
    - Cancel installs nothing.

    An update asks only when it **adds** `identity` or `vault` (its own or a bundled one's); one that already had them does
    not ask again.
2. **Over your open screen.** An installed plugin that reaches a device without a token (synced from another device, with an
   old token, or installed before Kino 1.1.0) and calls `kino.identity.telegram()` or `kino.vault.get()` from a call the person
   started: the call rejects with `not_available` as always, and Kino shows its Telegram sheet **over that plugin's open
   screen** (phone, TV, canvas or web page). **Never over the player**: from a `panelAction` nothing is shown. When the person
   links, Kino **reloads your screen**, so your `screen` asks again and gets the identity this time. «Ahora no» (Not now) or
   Back: Kino does not ask for your plugin again until its screen opens again, even if you ask on every press.
3. **In Ajustes ▸ App ▸ Comunidad ▸ Grupo de Kino** (Settings ▸ App ▸ Community ▸ Kino group). "Join the Kino group on Telegram", or
   "Linked as @username" once it is. [`go.relinkTelegram`](screen-forms.md#go-relink-telegram) (apiVersion 29) opens that same Kino screen.

What your plugin should do:

- **Keep catching `not_available`** and say what is missing ("Link Telegram to keep your progress"): Kino's sheet comes up by
  itself over it, and after linking your screen reloads. You need no button of your own, though a `go.relinkTelegram` in your
  message still helps when the person said «Ahora no».
- **Call `kino.identity` from the screen** (`screen`, `screenEvent`), not only from a `panelAction`: Kino never shows the
  sheet over the player.
- A plugin **without** `identity` or `vault` never makes Kino ask for Telegram.

## Consent { #consent }

The person reads, **in red**, on the install sheet and on the update that adds it (Kino never approves it on its own; in a kit
import it comes unticked):

- «Podrá saber tu usuario de Telegram y enviarlo a sus servicios» ("Can know your Telegram user and send it to its
  services").

And in your plugin's tab in Ajustes there is a switch, for the whole device and their synced devices: «Dejar que sepa mi
usuario de Telegram» ("Let it know my Telegram user").

## Testing with the kit { #kit }

The kit answers with a fake account:

| Variable | What it does |
| --- | --- |
| `KINO_IDENTITY_TG=<id\|none>` | The fake Telegram account id; `none` simulates a device without a token (`not_available`). |
| `KINO_IDENTITY_TOKEN=<text>` | The token it returns. |
| `KINO_IDENTITY_AUTHOR=<fingerprint>` | The `author` it attests (empty by default: the kit verifies no author signature). |
| `KINO_IDENTITY_REVOKED=1` | The person switched it off (`permission_denied`). |

```
KINO_IDENTITY_TG=401234567 node sdk/run.mjs --device phone . screenEvent open
```

The kit applies the same gates as the app (the capability, the call being the person's, `bad_request`, 10 a minute) but
**not** the token rule: the kit gives the `token` to any author, like a debug build of Kino, so try it in the app, with a
signed plugin, before you depend on it.

The contract is in `contract.json` (`kinoIdentity`) and the types in `kino.d.ts`.

## Worked example: Kino Social { #example }

**Kino Social** (a Kino experiment: a feed to tell what you watch) is a screen plugin that logs in like this, asking for
nothing. It has a server of its own (the plugin holds no key: Kino signs everything):

```js
// 1. When the person opens the screen: the server's one-use challenge
const { challenge } = await post("/session/challenge", {});
// 2. Kino signs the challenge with this device's key and attests who is asking
const who = await kino.identity.telegram({ challenge });
// 3. The server verifies token, signature, author fingerprint and code hash, and answers with its own session
const body = await post("/session", {
  token: who.token, challenge, deviceKey: who.deviceKey, signature: who.signature,
  author: who.author || "", codeHash: who.codeHash || "",
});
kino.storage.set("session", body.session, { ttlMs: SESSION_TTL_MS }); // the session is the server's, not the token
```

If `kino.identity` does not exist or the call fails, the screen says it cannot sign in instead of breaking. The session is
the server's: the Telegram token is neither stored nor sent again.
