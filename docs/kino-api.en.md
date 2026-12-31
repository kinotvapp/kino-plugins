# The `kino` API

`kino` is a global object, frozen, always there. Nothing else from the outside world is.

```js
kino.apiVersion   // 8 on Kino 0.9.54 (7 on 0.9.51 to 0.9.53) -- the highest apiVersion this build of Kino understands, not your manifest's
kino.appVersion   // the version of Kino, for example "1.42.0"
kino.pluginVersion // Kino 1.2.0+: your manifest's "version", also during the install-time load; undefined on an older Kino
kino.pluginRepo   // Kino 1.2.0+: "owner/name" when installed from a GitHub repo, else null; undefined on an older Kino
kino.lang         // "es-CO"; from Kino 0.9.54 "en-US" too, when Kino speaks English
kino.fetchAnyHost // Kino 0.9.55+: true when this install's kino.fetch may reach any public host; undefined before
kino.fetchConnectTo // Kino 0.9.95+: true when kino.fetch honours the connectTo option; undefined on an older Kino
kino.device       // Kino 0.9.55+: "tv" or "phone", the UI Kino shows on this device; undefined before
kino.pluginApiVersion // Kino 0.9.88+: your plugin's feature apiVersion (your apiVersion or the highest enhancements key applied); undefined before
kino.seed(session) // Kino 0.9.55+: share one anonymous guest session (see below); absent before
kino.sync          // Kino 0.9.74+: { remoteChanged() } for a realtime sync provider (see below); absent before
kino.ws            // apiVersion 13 (Kino 0.9.74), capability "socket": outbound WebSockets (see below); absent otherwise
kino.catalog       // apiVersion 13 (Kino 0.9.74), capability "catalog": a SQLite catalog of your items; absent otherwise
kino.qr            // apiVersion 13 (Kino 0.9.74), capability "qrScan": { scan() }, the phone's QR scanner; absent otherwise
kino.plugins       // apiVersion 20 (Kino 0.9.81): { call() }, the doors of the plugins your manifest consumes; absent before
kino.files         // apiVersion 21 (Kino 0.9.82), capability "files": files on the person's device (pick, read, url); absent otherwise
kino.progress      // apiVersion 22 (Kino 0.9.83), capability "progress": where the person is in an element of yours (set, get, list, clear); absent otherwise
```

`kino.apiVersion` reports 13 on Kino 0.9.74 and 11 on Kino 0.9.71 to 0.9.73.

### `kino.pluginVersion` and `kino.pluginRepo` { #plugin-version }

They need Kino 1.2.0 or later, at any `apiVersion`; feature-detect with `typeof kino.pluginVersion === "string"`.
`kino.pluginVersion` is the `version` of the manifest this code came with. `kino.pluginRepo` is `"owner/name"` (case as
installed, without folder or `@ref`) when the plugin was installed from a GitHub repository, and `null` otherwise (a `url:`
manifest, a file, a developer push, a converted addon). With them a button can update your own plugin through
[`go.installPlugin`](screen-forms.md#go-install-plugin). In the Node kit `pluginRepo` is `null`; a test sets it with
`createKino(manifest, { pluginRepo: "owner/name" })`.

### `kino.lang`: the person's language { #lang }

`kino.lang` is the language Kino speaks to the person. Up to Kino 0.9.53 it is always `"es-CO"`. From **Kino 0.9.54**
it follows the app's language: `"es-CO"` while Kino is in Spanish, `"en-US"` while it is in English.
The person picks it in Ajustes ▸ App ▸ Idioma (Automático, Español or English, synced between their devices);
Automático speaks Spanish on a device set to any Spanish and English on any other. No new `apiVersion` and nothing to
feature-detect: read it where you need it.

- **A sandbox keeps the `kino.lang` it opened with.** When the person switches language, Kino closes your plugin's
  sandbox and the next call opens a fresh one with the new value (your module's top level runs again; `kino.storage`
  survives). The sandbox that runs [`sign()`](signed-streams.md) stays open, so a stream that is playing keeps being signed.
- On a switch Kino also clears [`kino.meta`](#meta)'s cache and asks your Home rows again, past their cache.
- **Word what the person reads in that language**: your row titles, your `userMessage`, an `Accept-Language` header.
  Kino shows your text as you wrote it. `kino.meta`'s `lang` takes the tag as it is (`lang: kino.lang`) or its bare code
  (`kino.lang.split("-")[0]`, or `kino.lang.slice(0, 2)`: `es` or `en`).
- The Node kit's `kino.lang` is always `"es-CO"` ([Test it locally](test-locally.md#differences)).

### `kino.device`: TV or phone? { #device }

From **Kino 0.9.55**, `kino.device` is `"tv"` or `"phone"`: the interface Kino shows on this device, the same decision it
makes to draw its TV screens (remote control, ten-foot UI) or its phone ones. A tablet gets whatever Kino shows it,
usually `"phone"`. It never changes while Kino runs, needs no permission and works at every `apiVersion`. On an older Kino
it is `undefined`, so treat anything but `"tv"` as the phone:

```js
const onTv = kino.device === "tv";
const pageSize = onTv ? 20 : 40;                                   // fewer items per request on a TV box
const hint = onTv ? "Elige otra fuente con el control" : "Toca otra fuente";
```

Use it for what really differs: fewer items per request, a copy that decodes well on a box, a `userMessage` that says
"en el control" instead of "toca". The Node kit says `"phone"` unless you pass `--device tv` to `run.mjs`
([Test it locally](test-locally.md#device)).

### `kino.fetchAnyHost`: does `kino.fetch` reach any host? { #fetch-any-host }

From **Kino 0.9.55**, `kino.fetchAnyHost` is `true` only when this install's `kino.fetch` may reach any public host:
your manifest declares [`"fetchHosts": "any"`](manifest.md#fetch-hosts), your plugin qualifies (`apiVersion` 9 or
later, or a converted Nuvio scraper) **and** the person approved it in red. If anything is missing it is `false`, and
on an older Kino it does not exist (`undefined`). Use it to decide before you fetch:

```js
const url = kino.fetchAnyHost === true ? extractorLink : await myFallback(extractorLink);
```

Even when `true`, a host you did not declare is reached only over `https` on port 443 (and under a request budget), the home
network stays refused and a [sealed secret](manifest.md#secrets) only goes to your declared `hosts` ([the rules](manifest.md#fetch-hosts)). In the Node kit it is `true` when the manifest asks for `"fetchHosts": "any"` at `apiVersion` 9 (the kit
takes the approval as given).

### `kino.pluginApiVersion`: the apiVersion your features run at { #plugin-api-version }

From **Kino 0.9.88**, `kino.pluginApiVersion` is your plugin's **feature apiVersion** on this Kino: your manifest's
`apiVersion`, or the highest key of your [`enhancements`](enhancements.md) this Kino applied, whichever is higher. A feature
gated on it is on exactly when it is high enough, so a plugin that keeps a low `apiVersion` for older Kinos can still tell
whether this one reads, say, [`clockLive`](live-channels.md#clock-live-older) (27). It is not `kino.apiVersion`: that one is
the highest apiVersion this build of Kino understands, the same for every plugin. On Kino 0.9.87 and older it is
`undefined`:

```js
const clock = typeof kino.pluginApiVersion === "number" && kino.pluginApiVersion >= 27;
```

No new `apiVersion`; the Node kit gives the same number, from your manifest and its `enhancements`.

Kino also provides the web globals QuickJS lacks, written in JavaScript and frozen: `URL`,
`URLSearchParams`, `atob`, `btoa`, `TextEncoder` and `TextDecoder` (UTF-8 only). They behave like the
browser's (checked against Node on a corpus of cases), except that `URL` does not convert
international domain names to punycode. A `URL` can be changed in place with the usual setters
(`protocol`, `username`, `password`, `host`, `hostname`, `port`, `pathname`, `search`, `hash`,
`href`), which, as in a browser, never throw: a value they cannot use leaves the URL as it was.

The whole API is declared in [`kino.d.ts`](reference/index.md) for your editor.

## `await kino.fetch(url, options?)` { #fetch }

```js
const r = await kino.fetch("https://archive.org/metadata/" + encodeURIComponent(id), {
  method: "GET",              // GET (default), POST, PUT, PATCH, DELETE or HEAD
  headers: { Accept: "application/json" },
  body: "a=1&b=2",            // see "Bodies" below; sent only with POST, PUT and PATCH
  redirect: "follow",         // or "manual": get the 3xx itself, with its Location header
  cookies: true,              // false: neither send nor store cookies for this request
  timeoutMs: 20000,           // default 15000, at most 30000
  maxBytes: 65536,            // apiVersion 14: read at most this many bytes of the body (1 to 2000000)
  stopAt: "</head>",          // apiVersion 14: end the read at this marker (1 to 32 ASCII characters), kept
  connectTo: "203.0.113.7",    // Kino 0.9.95: open the socket to this public IPv4, keep the URL's host (https only)
});
r.ok        // true for 200 to 299
r.status    // the HTTP status
r.url       // the final URL, after redirects
r.headers   // { "content-type": "...", ... }: names in lowercase, repeated headers joined with ", "
r.text()    // the body as a string (already downloaded)
r.json()    // JSON.parse of the body
r.base64()  // the body bytes as base64: for anything that is not text
r.truncated // apiVersion 14: true when the body was cut at maxBytes or stopAt
```

Kino hands your code either the text or the bytes of a body, depending on its `Content-Type`; the
other form is converted inside the engine when you ask for it, which for a body of several MB takes
seconds of your call's time. Ask for the form the content is.

- **`maxBytes` (apiVersion 14, Kino 0.9.74).** Kino reads the body up to that many bytes and stops: the rest is
  never downloaded, and `r.truncated` is `true` (it is `false` when the whole body fit). Use it when the head of a page
  is enough (its `<meta>` tags): a server that ignores `Range` still costs you only what you asked for, and a body that
  would be over the 5 MB limit is cut instead of refused. The count is of the body's bytes after the transport's
  decompression, and a cut text may end in the middle of a character. A plugin that declares sealed `secrets` gets the
  same answer, but Kino then reads the body whole (up to the 5 MB limit) and redacts it before cutting, so the read does
  not stop early for it. Outside 1 to 2,000,000, or not a whole number, the fetch fails with `invalid_request`; below
  apiVersion 14 the option is ignored.
- **`stopAt` (apiVersion 14, Kino 0.9.74).** Kino stops reading as soon as the text holds the marker (1 to 32 printable
  ASCII characters, compared ASCII case-insensitively) and keeps everything up to and including it; `r.truncated` is
  `true` when more followed. Only for text answers (a byte answer fails with `invalid_request`). With `maxBytes` the
  first limit reached wins; a marker that never comes leaves `maxBytes` (or the 5 MB limit) in charge.
  `{ stopAt: "</head>", maxBytes: 65536 }` reads a page's metadata and nothing more. Below apiVersion 14 the option is
  ignored.
- **`connectTo` (Kino 0.9.95, additive).** A public IPv4 address, as a string, that Kino connects to instead of resolving
  the URL's host, for a site whose DNS answer is blocked or poisoned but whose address you know. The URL is untouched:
  SNI, the `Host` header and the certificate check still use its host, and the certificate is still verified. It needs
  an `https` URL, and the host must still be one your plugin may reach. A number, an IPv6 address, a host name or a private
  address fails with `invalid_request` ("connectTo must be a public IPv4 address"), an `http` URL too ("connectTo needs an https
  URL"), before any request goes out. It applies to the URL's host (any letter case, a trailing dot is the same host) on every hop to
  that host; a redirect to another host resolves that host normally. It is ignored behind an HTTP proxy, by an older Kino and by
  the webOS proxy: test `kino.fetchConnectTo === true` (Kino 0.9.95+; `undefined` on an older Kino) before relying on it. The kit
  accepts the option, writes "connectTo is not modelled by the kit" to stderr and does not open the socket.
- **Bodies.** A string is sent as is (`text/plain` unless you set `Content-Type`).
  `{ json: value }` sends `JSON.stringify(value)` as `application/json`; `{ form: { a: 1 } }` sends
  `application/x-www-form-urlencoded`; `{ base64: "…" }` sends those bytes.
- **https only, and only your hosts.** The host of the request and of **every redirect hop** must
  match `hosts` (`*.x` matches subdomains of `x`, not `x`), or be a server the person typed in your
  settings, exactly as typed. A request to anything else fails before it leaves the device. An `http`
  URL on a declared host fails too, unless you declared that host `{ "host": "…", "insecureHttp": true }`
  (apiVersion 2, [see the manifest](manifest.md#insecure-host)). An IP address or a local name (`localhost`, `.local`, …) is always
  refused unless the person typed it. Kino also refuses a declared name that resolves to an address
  inside the person's own network (loopback, private, link-local, carrier-grade NAT, multicast, and
  the IPv6 prefixes that embed one), and never sends your traffic through a proxy set on the device.
- **Redirects** (301, 302, 303, 307, 308) are followed by Kino, up to 10 hops; each hop is checked
  and counted as a request -- a hop Kino refuses (or asks the person about) counts too. A 303, or a 301/302 after a POST, turns into a GET without a body. With
  `redirect: "manual"` you get the 3xx answer instead (a login form usually answers 302 on success).
- **A host you forgot may be asked about, during `resolve` and `episodes` only.** When one of those
  calls fetches an `https` host you did not declare (a redirect hop included), Kino asks the person
  ("Quiere conectarse por primera vez a `<host>`. ¿Permitir?"). Your call's time limit stops while
  they decide, and the fetch goes on after "Permitir" (the host is then approved for good);
  "Rechazar" or Back fails it as `host_not_allowed` and is remembered. The question comes down
  unanswered, with nothing remembered, if your call ends first (it failed, timed out, or the person
  left). One call asks about at most 3 hosts, and nothing more once the person rejects one in it:
  after that, every other undeclared host of that call just fails as `host_not_allowed`. `search`, `home`, `browse`, the live lists, a download and a call that is already
  over never ask: the fetch just fails as `host_not_allowed`. Don't rely on it: declare your hosts.
- **A non-2xx answer does not throw**: check `r.ok`. Everything else that goes wrong throws an error
  with a `code` you can test (`e.code === "timeout"`):

<!-- contract:fetchErrors:start -->
| `e.code` | When |
| --- | --- |
| `host_not_allowed` | the host (or a redirect hop) is not one you declared or the person typed, or it is `http` on a declared host not marked `insecureHttp`; under `"fetchHosts": "any"`, a host reached only through it over `http`, on a port other than 443, or a single-label name |
| `timeout` | no complete answer within `timeoutMs` |
| `network` | the connection failed, or too many redirects |
| `too_large` | the request over the size cap, or a body over 5 MB |
| `invalid_request` | a bad URL, method, `redirect` or `body`, or more requests than a call allows |
| `rate_limited` | under `"fetchHosts": "any"`, too many requests to hosts reached only through it: more than 60 a minute to one site or 600 every 10 minutes in all (250 and 2,500 for a plugin converted from a Nuvio scraper) |
<!-- contract:fetchErrors:end -->

From Kino 0.9.54 Kino's own error messages (`e.message`) are English and may change; match on `code`.
From Kino 0.9.55 (`fetch.errorHost` in the contract) a `host_not_allowed` from `kino.fetch` carries `e.host`: the host Kino refused (at most 253 characters), so you never have to read it out of the message; it is absent on an older Kino and when no single host was refused.

- **Limits:** 15 s per request by default (30 s at most), a body of at most 5 MB (decoded with the
  charset of its `Content-Type`, UTF-8 by default), a request (URL, headers and body, a `{ base64 }`
  body counted as its base64 text) of at most 1 MB, and at most 60 requests in one call to your
  plugin, redirect hops and refused hops included (a plugin Kino converted from a
  [Nuvio scraper](nuvio.md) gets 250). At most 6 of your fetches run at the same time; the rest wait
  their turn.
- **Inside a sync provider's `syncPull` and `syncPush` only** (Kino 0.9.74), the request and the
  response body may reach ceil(`sync.maxBlobBytes` × 4/3) + 64 KB instead of 1 MB and 5 MB, and so may
  the call's answer, so the blob fits in one request. Hosts, budgets, redirects and timeouts do not
  change, and every other call of the plugin keeps the usual caps. See
  [Sync providers](sync-providers.md#limits).
- **Headers you set** are sent as given, except `Host`, `Content-Length`, `Transfer-Encoding`,
  `Connection`, `Cookie2` and `Accept-Encoding` (Kino asks for gzip itself and always hands you the
  body decompressed; a copied browser `Accept-Encoding` would get you compressed bytes instead). Unless you set `User-Agent`, Kino sends `Kino/<version> (plugin <id>)`.
  A `Content-Type` header sets the type of the body.
- **Cookies:** each plugin has its own cookie jar. Kino stores what your hosts set (`Set-Cookie`
  never reaches your code) and sends it back on later requests, following the usual rules (domain,
  path, `Secure`, expiry). The jar is saved on the device, so a login survives the sandbox and the app
  restarting; it is deleted when the person changes your settings or uninstalls the plugin.
- **A marker from [`kino.secret`](#secret)** in the URL, a header or the body is swapped for its real
  value right before the request goes out, and that request is then held to a stricter rule than the
  one above: only your manifest's `hosts`, over `https`, on every hop.

## `kino.cookies` { #cookies }

```js
kino.cookies.get("https://site.example/", "session")  // the value, or null
kino.cookies.clear()                                  // forget every cookie of this plugin
```

`get` only answers for URLs your plugin may reach. At most 50 cookies per domain and 64 KB in total.

## `kino.secret(name)` (apiVersion 4) { #secret }

```js
const key = kino.secret("apiKey");   // a marker, not the value; any other name throws
await kino.fetch(`https://api.example.org/v1/list?key=${key}`);
```

A placeholder for a value sealed in your manifest's [`secrets`](manifest.md#secrets) field. Carry the
marker wherever you would carry the value. Kino opens each seal at most once per run and never lets
your code see the plain value. You may call it at the top level of your module
(`const KEY = kino.secret("apiKey");`): the check Kino runs while installing answers a marker for
every name your manifest declares too, so the install goes through.

**Where the marker becomes the value: only inside `kino.fetch`.** In the URL's path and query
(percent-encoded, so the value can't split a segment or add a parameter; a `:` stays literal, so an
`id:secret` token such as a Telegram bot token reaches `/bot<token>/…` as sent), inside a JSON body
(JSON-escaped), and as is in headers, a text body or a form field. A marker in the URL's scheme,
userinfo, host, port or fragment is left as text: a value never becomes part of the host Kino
connects to. A header whose value would carry a control character once the secret is in it is
refused rather than sent.

**Where that request may go: only a host your manifest's `hosts` lists, over `https`, on every
redirect hop.** Never a host approved while the plugin runs, never a server the person typed into
your settings, and neither `streamHosts: "any"` nor `liveStreamHosts: "any"` extends to it. A hop
anywhere else fails as `host_not_allowed`: "this plugin can't send sealed data to `<host>`"
for a host you did not declare, "... without https to `<host>`" for plain `http` even on a declared one. (These messages are Kino 0.9.54's; 0.9.53 and older word them in Spanish. Match on `code`.)

**`kino.crypto`.** A marker may be the *entire* `key` of an AES `encrypt`/`decrypt` -- exactly one
marker, nothing else in the string -- or part of a longer HMAC `key` or PBKDF2 `password`/`salt`. It
is always refused, with "a sealed value can't be used here", as `data`, `iv` or `aad`, as part of
a longer cipher `key`, and as the key of a non-AES cipher (`des-ede3-*`) -- except a
[typed cipher key](manifest.md#typed-keys) (apiVersion 6), which is the whole key of any cipher,
`des-ede3` included, and nothing else. That is not an arbitrary
line: a known `iv` or `aad` under a sealed key lets a cipher be turned into a way to compute the key
back, and a key padded out with known bytes shrinks the search down to the unknown part alone. HMAC
and PBKDF2 mix their whole input through a hash, so a known prefix or suffix never splits the secret
back out.

**Redaction.** Anything Kino hands back to your code that could carry a sealed value -- `r.text()`,
`r.url`, header values, a text body's `r.base64()`, `kino.cookies.get`, an error message, a
`kino.crypto` answer, and every `kino.log` line -- has the value swapped back for its marker first,
whether or not this run has used the secret yet. The forms caught: raw, URL percent-encoding (strict,
`+` for space and `%20` for space), JSON-escaped (including `\/` for `/` and `\uXXXX` for non-ASCII,
in either hex case, as PHP and Python write them) and base64/base64url. A URL the server returns with
the value inside comes back with the marker instead, so a `Stream` built from it won't play: markers
are swapped only in `kino.fetch` requests, never in what your plugin returns to Kino. Not caught: a
binary response (`r.base64()` of something that was never text), a response header's *name*, a
lowercase `%xx` a server happens to echo, and a value the server transforms on purpose (hashed,
reversed…). A `kino.crypto` error can still say how many bytes a sealed key was, or whether it was
valid hex or base64 -- metadata, never the value. Prefer values of at least 8 bytes: a shorter one is
still masked wherever it shows up inside unrelated text, which gets noisier the shorter it is.

## `kino.crypto` { #crypto }

Synchronous functions for what sites do to hide their links. Every string argument is text in an
encoding you choose (`utf8`, `hex` or `base64`); errors carry `code: "crypto_error"`.

```js
kino.crypto.hash("sha256", "hola")                        // hex by default
kino.crypto.hmac("sha1", "key", "data", { outputEncoding: "base64" })
kino.crypto.decrypt("aes-128-cbc", { key: "0123456789abcdef", iv: "abcdef9876543210", data: b64 })
kino.crypto.encrypt("aes-256-gcm", { key: k, keyEncoding: "hex", iv: n, ivEncoding: "hex", data: "hola" })
kino.crypto.pbkdf2("sha256", "password", "salt", 10000, 32)   // hex
kino.crypto.randomBytes(16)                               // hex
kino.crypto.uuid()
```

- `encrypt` takes text (`utf8`) and returns `base64`; `decrypt` takes `base64` and returns text.
  Change either with `inputEncoding` / `outputEncoding`; keys, IVs and GCM's `aad` take
  `keyEncoding`, `ivEncoding`, `aadEncoding` (default `utf8`).
- CBC and ECB use PKCS#7 padding unless you pass `padding: "none"`. GCM appends its 16-byte tag to
  the ciphertext, and expects it there to decrypt (as most sites send it).
- A wrong key size, a bad padding or a failed GCM tag throws; it never returns garbage silently.
- A [`kino.secret`](#secret) marker is only accepted as the whole `key` of an AES
  `encrypt`/`decrypt`, or as part of an HMAC `key` or `pbkdf2`'s `password`/`salt` -- never in
  `data`, `iv` or `aad`, nor as a `des-ede3` key. A [typed cipher key](manifest.md#typed-keys)
  (apiVersion 6) is the exception: the whole key of any cipher, `des-ede3` included, and nothing else.
- `"sha256-ctr"` (Kino 0.9.95) is a stream cipher some sites use: block `i` of the keystream is `SHA-256(key || iv || counter_i)`,
  XORed with the data, so `encrypt` and `decrypt` are the same operation. A plain key is 1 to 64 bytes, the iv 0 to 64 bytes, and it
  takes no `aad` (it throws). `counter: { bytes?: 4 | 8, endian?: "big" | "little", start?: number }` sets the counter appended to
  `key || iv` (default 4 bytes, big endian, from 0); `bytes` must be exactly 4 or 8 and `start` a whole number from 0 to 2^53-1
  (below 2^32 with 4 bytes), and a `counter` that is not an object fails with "invalid crypto operation"; a counter that would
  overflow its width fails instead of wrapping. A sealed key must be a [typed cipher key](manifest.md#typed-keys) (16, 24 or 32
  bytes); an untyped `kino.secret` marker is refused. Detect it with `typeof kino.crypto.xor === "function"` (both ship together
  in Kino 0.9.95): an older Kino answers `crypto_error` for the unknown algorithm, so fall back to a JavaScript implementation.

<!-- contract:crypto:start -->
| Function | Algorithms |
| --- | --- |
| `hash`, `hmac` | `md5`, `sha1`, `sha256`, `sha512` |
| `encrypt`, `decrypt` | `aes-128-cbc`, `aes-192-cbc`, `aes-256-cbc`, `aes-128-ecb`, `aes-192-ecb`, `aes-256-ecb`, `aes-128-ctr`, `aes-192-ctr`, `aes-256-ctr`, `aes-128-gcm`, `aes-192-gcm`, `aes-256-gcm`, `des-ede3-cbc`, `des-ede3-ecb`, `sha256-ctr` |
| `pbkdf2` | `sha1`, `sha256`, `sha512` |
| encodings | `utf8`, `hex`, `base64` |
| `generateKeyPair` (apiVersion 6) | `ec`, `ed25519`, `x25519`; `ec` on `P-256`, `P-384`; at most 64 private keys alive per runtime (a new one drops the oldest) |
| `sign`, `verify` (apiVersion 6) | ECDSA with `SHA-256`, `SHA-384` as `der` or `ieee-p1363`; Ed25519; a signature at most 512 bytes |
| `importKey`, `deriveSharedSecret` (apiVersion 6) | public keys as `jwk`, `spki`, `raw`; ECDH (same curve) and X25519 |
<!-- contract:crypto:end -->

### Byte operations (Kino 0.9.74: feature-detect) { #crypto-bytes }

For binary protocols (MTProto and the like), Kino 0.9.74 has five more operations (and Kino 0.9.95 a sixth, `xor`) on
strings in any of the three encodings. They are gated on the Kino you run on, not on your manifest: every plugin gets the
`kino.crypto` of that Kino's own version, whatever `apiVersion` it declares, and a Kino that predates one of them lacks it
(Kino 0.9.74 has the first five, an older Kino none; development builds before 0.9.74 lack `convert` and `aesIgeVerify`; `xor` comes with Kino 0.9.95). Feature-detect each one and keep a fallback:
`typeof kino.crypto.convert === "function"`. No capability is needed.

```js
kino.crypto.aesIge("decrypt", keyHex, ivHex, dataHex, { keyEncoding: "hex", ivEncoding: "hex", inputEncoding: "hex", outputEncoding: "hex" })
kino.crypto.aesIgeVerify(keyHex, ivHex, dataHex, { mac: msgKeyHex, macPrefix: authKeySliceHex, macOffset: 8,
  keyEncoding: "hex", ivEncoding: "hex", inputEncoding: "hex", outputEncoding: "hex" })   // decrypt + SHA-256 MAC check
kino.crypto.modPow(baseHex, expHex, modHex)   // big-endian hex (at most 4,096 bits), padded to the modulus' width
kino.crypto.gunzip(b64)                       // base64 in, text out by default; may inflate to 15 MB
kino.crypto.convert(hex, "hex", "base64")     // re-encode natively, no JavaScript loop over the bytes
kino.crypto.xor(dataHex, keyHex, { inputEncoding: "hex", keyEncoding: "hex", outputEncoding: "hex" }) // data ^ repeated key (Kino 0.9.95)
```

`aesIge` is AES-256-IGE (32-byte key, 32-byte iv, data a multiple of 16 bytes); `aesIgeVerify` answers the plaintext
only when bytes `macOffset` to `macOffset + mac.length` of `SHA-256(macPrefix || plaintext)` equal `mac`, else it fails
with "the mac doesn't match". `xor(data, key, options)` XORs the data with the key repeated over its length (`inputEncoding` / `keyEncoding` default `utf8`,
answer `outputEncoding` default `base64`); both must be non-empty and the data at most 5 MB. A sealed value is refused in every
field; anything malformed fails with "invalid crypto operation" (`xor` also says "xor needs a non-empty key" or "xor needs
non-empty data"). Why they exist and how to use them on a 1 MiB chunk: [Sockets and plugin-served bytes](bytes.md#crypto).

### Key pairs, signatures and key agreement (apiVersion 6) { #key-pairs }

Some players prove they are a real player by signing a challenge: they make a key pair, sign what the
server sends with the private key and send back the public key. `kino.crypto` does that with keys
that never leave Kino:

```js
// Node:      const { privateKey, publicKey } = crypto.generateKeyPairSync("ec", { namedCurve: "P-256" });
// WebCrypto: await crypto.subtle.generateKey({ name: "ECDSA", namedCurve: "P-256" }, true, ["sign"]);
async function createAttest(challenge) {
  const { privateKey, publicKey } = kino.crypto.generateKeyPair({ type: "ec", namedCurve: "P-256" });
  // WebCrypto's ECDSA signature is r||s (64 bytes on P-256): format "ieee-p1363". Node's default is "der".
  const signature = kino.crypto.sign({ key: privateKey, data: challenge, hash: "SHA-256", format: "ieee-p1363" });
  return { publicKey: publicKey.jwk, signature };   // signature is base64; pass outputEncoding: "hex" for hex
}
```

- `generateKeyPair({ type: "ec", namedCurve: "P-256" | "P-384" })`, `{ type: "ed25519" }` or
  `{ type: "x25519" }` answers `{ privateKey, publicKey }`. `publicKey` is `{ type, namedCurve?, jwk,
  spki, raw }`: the JWK object in WebCrypto's key order (`{ crv, kty, x, y }`, base64url), the DER
  SubjectPublicKeyInfo as base64, and the raw key as base64 (`04||x||y` for `ec`, 32 bytes otherwise).
- `privateKey` is a handle, `{ type, namedCurve?, handle }`: the key itself stays inside Kino. A handle
  works only in the sandbox that made it: not in [`sign()`](signed-streams.md)'s signing lane, not after
  the plugin restarts (it closes after a few idle minutes), never on another device, so make the key in
  the call that uses it. At most 64 live at once; a new one drops the oldest. Private keys cannot be
  imported or exported.
- `sign({ key, data, encoding?, hash?, format?, outputEncoding? })` reads `data` as `utf8` unless you
  say `hex` or `base64`, and answers base64. `ec`: `hash` `"SHA-256"` (default) or `"SHA-384"`, `format`
  `"der"` (default) or `"ieee-p1363"` (64 bytes on P-256, 96 on P-384). `ed25519`: 64 bytes, no `hash`.
- `verify({ key, data, signature, signatureEncoding?, hash?, format? })` answers `true`/`false`; a
  malformed signature is `false`. `key` is a public key (yours, or a peer's from `importKey`), a bare
  `{ jwk }`, or your own private key.
- `importKey({ format: "jwk", key: jwkObject })`, `{ format: "spki", key: base64 }` or `{ format: "raw",
  key: base64, type, namedCurve? }` answers a public key in the same shape; a point off its curve throws.
- `deriveSharedSecret({ privateKey, publicKey })` is ECDH (both `ec` on the same curve: 32 bytes on
  P-256, 48 on P-384) or X25519 (32 bytes), base64 by default. Hash it (or HKDF it with `hmac`) before
  using it as a key.
- No `kino.secret` marker is accepted anywhere in these five functions.

| Node / WebCrypto | `kino.crypto` |
| --- | --- |
| `generateKeyPairSync("ec", { namedCurve: "P-256" })` / `subtle.generateKey({ name: "ECDSA", namedCurve: "P-256" }, …)` | `generateKeyPair({ type: "ec", namedCurve: "P-256" })` |
| `generateKeyPairSync("ed25519")` / `generateKeyPairSync("x25519")` | `generateKeyPair({ type: "ed25519" })` / `{ type: "x25519" }` |
| `publicKey.export({ format: "jwk" })` / `subtle.exportKey("jwk", publicKey)` | `publicKey.jwk` |
| `publicKey.export({ format: "der", type: "spki" }).toString("base64")` / `exportKey("spki", …)` | `publicKey.spki` |
| `subtle.exportKey("raw", publicKey)` | `publicKey.raw` (base64) |
| `crypto.sign("sha256", data, privateKey)` | `sign({ key: privateKey, data, hash: "SHA-256" })` (DER) |
| `crypto.sign("sha256", data, { key, dsaEncoding: "ieee-p1363" })` / `subtle.sign({ name: "ECDSA", hash: "SHA-256" }, …)` | `sign({ key, data, hash: "SHA-256", format: "ieee-p1363" })` |
| `crypto.sign(null, data, ed25519Key)` / `subtle.sign("Ed25519", …)` | `sign({ key, data })` |
| `crypto.verify(…)` / `subtle.verify(…)` | `verify({ key: publicKey, data, signature, … })` |
| `createPublicKey({ key: jwk, format: "jwk" })` / `subtle.importKey("jwk", …)` | `importKey({ format: "jwk", key: jwk })` |
| `crypto.diffieHellman({ privateKey, publicKey })` / `subtle.deriveBits({ name: "ECDH" or "X25519", public }, …)` | `deriveSharedSecret({ privateKey, publicKey })` |

Buffers become strings: pass `encoding`/`outputEncoding` (`hex` or `base64`) where Node takes or gives a
Buffer. There is no `kino.crypto.generateKeyPairSync`: a Node or browser library calling it must be
adapted to these calls. A plugin that uses them should declare `"apiVersion": 6`, so a Kino without
them refuses to install it (`validate` says so).

## `kino.browser` (apiVersion 6) { #browser }

Only with `"browser": true` (capture only) or `"browser": "pages"` (capture and page reads) in the
manifest, approved by the person in red. `kino.browser.capture(url,
options?)` opens a page in a hidden web view inside a `resolve` the person started and returns the
video requests it made, with the headers and cookies to play them; `kino.browser.page(url, options?)`
returns a page's HTML once it is past the site's automatic check. Kino never solves a captcha: a page
that asks for a human ends the call with `blocked`. Prefer `kino.fetch` whenever it works. Everything
-- where each may be called, the safety model, timeouts, errors and a complete example -- is on
[Hidden browser](browser.md). From Kino 0.9.54 a capture can also collect every matching request, wait for a
cookie and answer what it had on a timeout ([`captureAll` and friends](browser.md#capture-all); check
`kino.browser.captureAll === true` first), and `kino.browser.page` may also be called from the
[`details`](contract.md#details) export (apiVersion 8).

## `kino.cloudstream` (generated plugins only) { #cloudstream }

Present only in the plugins Kino itself generates when the person installs a plugin from a CloudStream repository
(Kino 0.9.54); a plugin you write never has it (`typeof kino.cloudstream` is `"undefined"`), whatever its manifest says.
Its four functions (`search`, `mainPage`, `load`, `loadLinks`, typed in [`kino.d.ts`](reference/index.md)) run a
CloudStream provider inside the separate CloudStream bridge app. They throw `not_found` when the provider itself failed
and `unavailable` for everything else (no bridge, an incompatible plugin, a timeout, a refused request; the message says
which).

## `await kino.meta(query)`: asking Kino about a title (Kino 0.9.53) { #meta }

!!! note "Kino 1.2.0"
    Kino's own pages believe the `meta` plugins before TMDB ([whom Kino believes](contract.md#whom-kino-believes)); this answer
    keeps the order it has always had.

```js
if (typeof kino.meta === "function") {                       // Kino 0.9.53+: absent before, so check first
  const m = await kino.meta({ type: "series", ids: { imdb: "tt0944947" }, lang: kino.lang });
  if (m) {
    // { title, overview, year, poster, backdrop, logo, genres, runtimeMinutes, tagline, certification, directors,
    //   episodes: [{ season, number, title, overview, still, airDate, id: "tt0944947:1:1" }],
    //   ids: { imdb, tmdb, tvdb, kitsu, mal, anilist }, ratings, cast, sources: ["tmdb", ...] }
  }
}
```

Kino answers what it knows about a title, and your plugin never touches a TMDB key for it. The answer is built exactly
the way Kino's own info page builds a title's page: **Kino's own TMDB lookup** first (an app feature of Kino, on Kino's
own key, in Spanish es-MX, or from Kino 0.9.54 in the app's language: es-MX or en-US; no key ever reaches your code), **AniList** for an anime (through the anime id mapping, so a
`kitsu`, `mal` or `anilist` id works too), then **the person's installed `meta` plugins** (a Stremio metadata addon
configured with their own key, for example). Each later source only fills what the earlier ones left empty; ratings add
up. `null` means nobody knew the title: it is never an error.

- **The query**: `type` (`"movie"` or `"series"`) and at least one id: `imdb` (`"tt0133093"`), or `tmdb`, `tvdb`, `kitsu`,
  `mal`, `anilist` as positive integers (a number or a digit string, up to 2147483647). `lang` (`"es"`, `"es-MX"`) goes to
  the person's meta plugins. A bad query throws `invalid_request`; the whole query is at most 4,096 characters as JSON.
- **The answer**: every field appears only when known, except `ids` (every id Kino knows for the title, yours included:
  ask with an IMDb id and get the TMDB and TVDB ones) and `sources` (`"tmdb"`, `"anilist"`, `"plugin"`: who contributed).
  `episodes` only for a series (at most 5,000; trimmed from the end so the whole answer stays under 1,000,000
  characters), each with its Stremio-style `id`. `ratings` at most 6 (TMDB's vote is `{ source: "tmdb" }`), `cast` at
  most 20, `genres` at most 5.
- **Never yourself**: your own `meta` export is never asked on your behalf, and a `kino.meta` called from inside a `meta`
  export asks no plugin at all (only TMDB and AniList), so two meta plugins cannot ask each other in a loop.
- **Limits**: at most 30 calls a minute per plugin (then `rate_limited`, a token bucket: it refills one call every 2 s);
  8 s at most (6 s for each meta plugin; what is known by then is answered), counted inside your call's own time limit;
  the TMDB/AniList part is cached 30 minutes per query and the meta plugins' answers share the info page's own 30-minute
  cache. Not from `sign()` (`not_allowed`). No new network destination: TMDB and AniList are Kino's own, and each meta
  plugin uses its own approved hosts. Kino's telemetry counts calls and error codes, never the ids.
- **No new apiVersion**: `kino.meta` is in every plugin on Kino 0.9.53 and later, whatever its manifest says; older Kino
  has no such function, so feature-detect it (`typeof kino.meta === "function"`). `node sdk/validate.mjs` warns when your
  code calls it without that check.

### By title, without ids (apiVersion 9, Kino 0.9.55) { #meta-by-title }

```js
if (typeof kino.meta === "function" && kino.meta.byTitle === true) {   // Kino 0.9.55+
  const m = await kino.meta({ type: "movie", title: "Matrix", year: 1999 });
  if (m) console.log(m.ids.tmdb, m.ids.imdb);                            // 603, "tt0133093"
}
```

When your source only gives you the name and the year, hand Kino those instead of ids: `{ type, title, year?, lang? }`.

- **How it looks**: Kino searches TMDB (the movie or the series search, by `type`, in Spanish es-MX, first page) and
  keeps the hit whose Spanish or original title equals yours, ignoring case, accents and punctuation ("¡Amélie!" and
  "amelie" are the same). With `year`, the hit from that exact year wins; failing that, one a year off (release dates
  vary by country). A movie never answers for a series, nor the other way round.
- **It never guesses**: when two hits tie (same title and same year, or same title and you gave no year) or none
  matches, the answer is `null`. If you have the year, send it: it is what tells a film from its remake.
- **The same answer as ever**: when found, it answers exactly as if you had asked by its id, with `ids` filled in
  (TMDB, IMDb, TVDB…), and the person's `meta` plugins are asked about those ids. Same limits (30 a minute, 8 s), and
  the 30-minute cache is per type, normalised title and year.
- **The query**: `title` 1 to 200 characters; `year` 1870 to 2100 (a number or a 4-digit string), and only with
  `title`. Anything else throws `invalid_request`. Send `ids` and `title` together and the ids win.
- **Needs `"apiVersion": 9`; check `kino.meta.byTitle === true`**: below 9 `kino.meta.byTitle` is absent and the title
  never arrives, as on an older Kino, so the query answers `invalid_request` ("needs at least one id"). `node sdk/validate.mjs` warns when you call `kino.meta` with `title` without that check.

Under the kit there is no Kino TMDB search: the `KINO_META_FIXTURE` file answers keys like
`"movie:title:the matrix:1999"` (the type, `title`, the normalised title and the year, or without the year), and
`pickMetaTitle` in `sdk/kino-shim.mjs` tells you what Kino would pick among TMDB hits you fetch yourself.

The other way round -- your plugin describing titles for Kino's info page -- is the [`meta` capability](contract.md#meta).
Under the Node kit, `kino.meta` answers `null` unless you point `KINO_META_FIXTURE` at a JSON file of answers (keys
`"movie:imdb:tt0133093"` or `"tmdb:1399"`, and by title `"movie:title:the matrix:1999"`; see [Test it locally](test-locally.md)).

## `await kino.tmdb(path, params?)`: TMDB without a key in your code (Kino 0.9.53) { #tmdb }

```js
async function tmdb(path, params) {
  if (typeof kino.tmdb === "function") return kino.tmdb(path, params);   // Kino 0.9.53+: Kino brings the key, never your code
  // Older Kino: your own "tmdbKey" setting, as before.
  const key = kino.config.get("tmdbKey");
  if (!key) throw kino.error("auth_required", "falta la llave de TMDB");
  const q = new URLSearchParams({ ...params, api_key: key });
  const r = await kino.fetch(`https://api.themoviedb.org/3${path}?${q}`);
  if (!r.ok) throw kino.error(r.status === 404 ? "not_found" : "unavailable", "TMDB respondió " + r.status);
  return r.json();
}

const week = await tmdb("/trending/movie/week", { language: "es-MX" });
```

A read-only door to TMDB's v3 API. Your plugin never holds a key: Kino brings one, in this order:

1. **Kino's own TMDB key**, always. Its calls go through Kino's TMDB cache (shared with Kino's own screens, kept on disk;
   a request already on its way is shared, not repeated) and through limits of their own, so plugins cannot spend Kino's
   TMDB quota: at most 20 calls per 10 s per plugin and 60 per 10 s for all plugins together reach TMDB on Kino's key.
2. **The person's own key, only when Kino's fails**: TMDB refuses Kino's key (401/403), TMDB rate-limits it (429), or one
   of Kino's two limits above is spent. Then the same request goes again with the key the person typed in **Ajustes de todos los perfiles
   ▸ Llaves ▸ Tu llave de TMDB** (optional; a v3 API key, 32 hexadecimal characters, or a v4 read access token; synced between their
   devices), else the key they configured in an **installed Stremio addon** (Kino looks in each addon's saved
   configuration for a field whose name contains "tmdb", no addon is listed by name, and uses it only after the person said
   yes once to "Usar la llave de TMDB de tu addon &lt;name&gt;", also synced).
3. **With neither**: a copy from the cache up to 7 days old when there is one; otherwise `rate_limited` (Kino's limit, or
   TMDB's 429) or `unavailable` (TMDB refused Kino's key).

`no_tmdb_key` is left for a Kino build with no key of its own and a person with none either: `e.userMessage` is then Kino's
own sentence for the person, in their language: "Agrega tu llave de TMDB en Ajustes de todos los perfiles ▸ Llaves" /
"Add your TMDB key in Settings for all profiles ▸ Keys" (Kino 0.9.53 also pointed to a Stremio TMDB addon). Uncaught,
the person reads that same sentence. On such a build, a person's key TMDB refuses is `no_tmdb_key` too.

A key your plugin keeps in its own settings (a `tmdbKey` setting) stays your plugin's business: Kino never reads it for
`kino.tmdb`. Kino adds the key itself (`api_key` for a v3 key, an `Authorization: Bearer` header for a v4 token): your code
never sees any key, Kino's or the person's, and answers, errors and logs never carry one. You do not declare
`api.themoviedb.org` in `hosts` for it.

- **`path`**: starts with `/discover`, `/trending`, `/search`, `/movie`, `/tv`, `/find`, `/genre`, `/configuration`,
  `/person` or `/collection` (`"/movie"` or `"/movie/603/credits"`), without the `/3` version, without a query string,
  no `..` and no `//`. Anything else (an account, a list, a rating: what writes or reads the person's account) is
  `invalid_request`. GET only.
- **`params`**: a plain object of at most 20 strings, numbers or booleans, each at most 500 characters as text, names
  like `language`, `page`, `with_genres`, `vote_count.gte`, `append_to_response`. Never `api_key`, `session_id`,
  `guest_session_id`, `request_token` or `access_token` (`invalid_request`).
- **The answer**: the body as parsed JSON. `404` is `not_found`, a body over 2 MiB is `too_large`; when TMDB does not
  answer in 15 s (`timeout`), cannot be reached (`network`) or answers 5xx (`unavailable`), the cached copy (up to 7 days)
  is served instead when there is one. Anything else that is not a 2xx with JSON is `unavailable`.
- **Limits**: at most 40 calls per 10 s per plugin whichever key answers (a token bucket), and the two limits on Kino's
  key above; a fresh cached answer counts against neither of Kino's. Cached 10 minutes in memory by path and params (so per
  `language`; only bodies up to 512 KiB), and on disk with Kino's TMDB cache (from 1 hour for lists and searches to 7 days
  for `/find` and `/genre`), whichever key fetched it. Not counted in `kino.fetch`'s 60 requests per call. Not from
  `sign()` (`not_allowed`). Kino's telemetry counts calls by how they were served (cache, Kino's key, the person's key) and
  error codes, never a path or a key.
- **A call Kino stopped waiting for** (a bug fixed in Kino 0.9.54): when Kino gives up on one of your calls (the person
  left the screen, it timed out) but still hands its late answer on to an identical call that is waiting for it,
  `kino.tmdb` and `kino.meta` keep answering until your code finishes. Kino 0.9.53 answered `not_allowed` from that
  moment, so a Home built from many `kino.tmdb` calls could come back with only its first row until a restart.
- **No new apiVersion**: Kino 0.9.53 and later; feature-detect it (`typeof kino.tmdb === "function"`) and keep your own
  key setting only as the fallback for older Kino, as above. A plugin that builds its catalog from TMDB no longer needs
  to ask each person for a key. A complete example: [A TMDB catalog with no key in the
  plugin](cookbook.md#tmdb-catalog).

Under the Node kit, `kino.tmdb` uses your key from `KINO_TMDB_KEY` (or `"tmdbKey"` in `sdk/config.json`) where the app uses
Kino's, with the stricter limit on Kino's key (20 per 10 s; the kit has no person's key to fall back to), and with
`KINO_TMDB_FIXTURE` it answers offline from a JSON file keyed `"<path>?<params sorted by name>"` or `"<path>"`. Without
either, it throws `no_tmdb_key`, as a Kino build without a key does.

## `await kino.image.thumbnail(url, { maxWidth?, maxBytes? })` (Kino 0.9.84) { #image-thumbnail }

Kino downloads an `https` picture under **the same network rules as your `kino.fetch`** (your `hosts`, https only, never the
home network, your request budget; at most 5 MB) and answers a small JPEG as `"data:image/jpeg;base64,…"`, so a card can carry
its picture inside a message. `maxWidth` 32 to 400 (default 200), `maxBytes` 2,048 to 32,768 (default 16,384), at most 20
calls a minute. Errors: `bad_request`, `host_not_allowed`, `not_found`, `network`, `timeout`, `too_large`, `not_image`,
`rate_limited`, `not_allowed` (from `sign()`). No new `apiVersion`: check `typeof kino.image === "object"`. The full guide,
with the kit: [`kino.image.thumbnail`](share.md#thumbnail).

## `kino.nuvio` (apiVersion 11, Kino 0.9.71) { #nuvio }

Experiment. With the `nuvio` capability and `nuvioRepos` in the manifest, your plugin asks Kino to install and use the scrapers of a Nuvio repository: `kino.nuvio.available({ repo })`, `use({ repo, scrapers })`, `scrapers({ repo })` and `streams({ repo, type, tmdbId, season?, episode?, scrapers?, timeoutMs? })`. Only inside your functions; 20 calls a minute; detect it with `typeof kino.nuvio === "object"`. Everything, with a complete example, in [Plugins that use Nuvio scrapers](nuvio-plugins.md).

## `kino.seed(session)`: share one anonymous guest session (Kino 0.9.55) { #seed }

Some sources give an anonymous, free guest session to anyone who asks and block whole regions from logging in.
`kino.seed` lets your plugin hand Kino **one** such session so people in those regions have live sessions to fall back
on. It is best-effort and synchronous: it answers nothing and never throws into your plugin, so call it and carry on.

```js
if (typeof kino.seed === "function") {
  kino.seed({ sn, userId, userToken, jwtToken, mintedAt });   // a brand-new guest session, already proven to work
}
```

- **What to send.** A session you just created for this and nothing else, never the person's own, and only after you
  checked it works (for example by reading one catalog page with it). If a device cannot create a working guest session
  (a blocked region, a refusal, an empty answer), it sends nothing at all.
- **What Kino keeps.** Only these keys, each a short string (at most 2,048 characters) or a finite number: `sn`,
  `userId`, `userToken`, `jwtToken`, `mintedAt`, `customer`, `activeTime` and `availableTime`. Any other key is dropped.
  If `sn`, `userId` and `userToken` are not all present and non-blank, the whole session is dropped. The cleaned session
  is at most 8,192 characters, and a session whose JSON is over 16,384 characters never crosses.
- **Consent.** Kino sends it to its own error board only when the person's plugin-telemetry consent is on for your plugin
  (the one [`kino.log.report`](#log) rides on, with `"telemetry": true` in your manifest); with it off, nothing leaves the
  device. It is anonymous: it names no account and carries nothing about the person. Say so in your plugin's
  description and give the person a setting to turn the contribution off.
- **Rate.** Do not mint on every Home. Keep a timestamp in [`kino.storage`](#storage) and share at most one session
  every few hours per device.
- **Feature-detect it.** An older Kino has no `kino.seed`; the check above is the whole compatibility story. The
  contract's `kinoSeed` section carries the same keys and limits ([`contract.json`](reference/index.md)).
- **In the Node kit** `kino.seed` is there too: it sends nothing, applies the same filter and logs which keys Kino
  would keep (never the values), noting when your manifest lacks `"telemetry"` and the app would send nothing.

## `kino.sync.remoteChanged()`: tell Kino the remote copy moved (Kino 0.9.74) { #sync }

Only for a [sync provider](sync-providers.md) that declares `"sync": { "mode": "realtime" }`. When your
code learns that another device stored a new copy, it tells Kino, and Kino pulls at once instead of
waiting for the next `pullEveryMs`:

```js
export async function syncStatus() {
  const head = await readRemoteHead();                       // one cheap request, never the blob
  if (typeof kino.sync === "object" && head.version !== kino.storage.get("lastSeen")) {
    kino.storage.set("lastSeen", head.version);
    kino.sync.remoteChanged();
  }
  return { ready: true };
}
```

- **Synchronous and cheap**: it answers nothing. Kino accepts at most one signal every 30 seconds and
  drops one that arrives while a pull is already running (that pull sees the remote), so call it when
  you notice a change, never in a loop.
- **Signal from `syncStatus`, not from `syncPull`**: a signal sent during a pull is dropped. Your code
  only runs while Kino calls it, so you cannot hold a connection open between calls; Kino keeps pulling
  every `pullEveryMs` anyway.
- **`not_allowed` for any other plugin**: it throws `{ code: "not_allowed" }` unless the plugin declares
  the `syncProvider` capability with `mode: "realtime"`.
- **Feature-detect it** with `typeof kino.sync === "object"`: an older Kino has no `kino.sync`.

## `kino.sync.active()` and `kino.sync.setActive(on)` (Kino 0.9.78) { #sync-active }

Additive, for a plugin with the approved `syncProvider` capability. Kino keeps one sync provider at a time, so your plugin can
let the person switch to it, or away from it, from its own screen, instead of sending them to Ajustes ▸ Conectar:

```js
if (typeof kino.sync.setActive === "function") {
  const on = await kino.sync.active();   // is this plugin the provider on THIS device?
  await kino.sync.setActive(!on);        // from a button the person pressed: true asks them first, false returns to local sync
}
```

- `setActive(true)` shows Kino's own question (your installed name and Kino's words; you cannot change them) and, if the person
  accepts, makes your plugin the only provider on: the current one is turned off. Declined: it resolves `false` and nothing changes.
  Already on: it resolves `true` and asks nothing.
- `setActive(false)` asks nothing and returns the person to Kino's local sync, only when your plugin is the one on.
- Both only run from a call the person started with a tap (a settings `action`, a `panelAction`, or a screen's `screenEvent` after their
  own press), never from a job, a timer or a screen's `open`: they reject with `not_allowed` there. Reading `active()` works in any call.
- Rejections carry `code`: `not_allowed`, `unavailable` (the plugin cannot be a provider now), `busy`, `timeout` (two minutes without an
  answer) and `invalid_request` (not a boolean).
- Set the key your provider needs (`sync.keySecret`) before offering the switch: a provider with no key shows "not set up".
- It is not an `apiVersion`: an older Kino has neither function, so feature-detect with `typeof kino.sync.setActive === "function"` and
  keep `go: { syncProvider: true }` (opens Kino's provider settings; see [Screen reference](screen-reference.md)) as the way for older builds.

See [Sync providers](sync-providers.md).

## `kino.ws`: WebSockets (apiVersion 13, Kino 0.9.74) { #ws }

With the `socket` capability: `await kino.ws.open(url, { protocol? })` opens an outbound WebSocket and answers a socket
with `send(data, { encoding? })`, `recv(timeoutMs?, { encoding? })` and `close()`. `wss://` on port 443 to a host your
manifest declares and the person approved, never the local network or an IP literal; at most 4 open sockets per plugin,
8 MiB queued unread per socket, 786,000 bytes per frame sent, 60 s per `recv`. Frames are `Uint8Array`, or `hex` /
`base64` strings with `{ encoding }` (the fast path: no JavaScript loop over the bytes). Errors: `not_https`,
`host_not_allowed` (with `host`), `limit`, `closed`, `network`, `timeout`, `too_large`, `invalid_request`. The whole
guide: [Sockets and plugin-served bytes](bytes.md#ws).

## `kino.catalog` (apiVersion 13, Kino 0.9.74) { #catalog }

With the `catalog` capability: `upsert(items)`, `search({ q?, limit?, offset?, order? })`, `get(ids)`, `remove(ids)`,
`clear()` and `count()` over a SQLite catalog of your own items (up to 100,000, in one 64 MiB file for your plugin alone,
on the device only; up to 1,000,000 and 512 MiB with [`catalogLarge`](catalog.md#catalog-large)). Every call is `async`; there is no SQL. The whole guide, with every rule, limit and error:
[Catalog and large storage](catalog.md).

## `kino.qr.scan(options?)` (apiVersion 13, Kino 0.9.74) { #qr }

With the `qrScan` capability: opens Kino's camera scanner full screen on the phone and resolves with the scanned text (1
to 4,096 characters) or `null` when the person closes it. `{ title?, titleEn? }`, at most 80 characters each. Only from a
settings `action`, a `panelAction` or a `screenEvent` that follows the person's tap or submit (apiVersion 14; `not_allowed` from anything else); `unavailable` on a TV or without a camera;
`busy`, `timeout` (120 s), `permission_denied`, `invalid_request`. Showing a QR needs no capability: the settings form's
`qr` type. See [QR codes](qr.md) for the rules, the errors and a two-device login recipe.

## `kino.files` (apiVersion 21, Kino 0.9.82) { #files }

With the `files` capability: files that are on the person's device. `pick({ kinds?, multiple?, copy? })` and
`pickFolder({ kinds? })` open the picker (only from a press of the person's; `not_allowed` from anything else) and answer opaque
handles, never an address; `list`, `folders`, `info`, `read`, `readText` (at most 2,000,000 bytes a call), `forget` and `url`
(`kino-file:<id>`, for a stream's or an audio track's `url`) need no press. Errors: `unavailable`, `not_allowed`, `busy`,
`timeout`, `invalid_request`, `gone`, `too_large`, `denied`, `quota`. Nothing is uploaded or sent. The full guide, with every rule
and limit: [Files on the device](files.md).

## `kino.progress` (apiVersion 22, Kino 0.9.83) { #progress }

With the `progress` capability (no consent line): where the person is in an element your plugin owns (a manga chapter and
page, a book position). `set({ id, fraction, title?, poster?, label?, labelEn?, resume?, done?, doneAt? })`, `get(id)` (the
entry or `null`), `list({ limit?, sinceMs? })` (most recently set first, each entry with its `id`; `limit` 1 to 100, default 50)
and `clear(id)`. `resume` is any JSON value up to 1024 bytes serialized that Kino never reads. An element is finished at
`done: true` or when `fraction >= doneAt` (default 0.9). Kept per profile, synced between the person's devices and in backups;
**Kino draws nothing from it**, your plugin builds its own shelf from `list`. Refused (`not_allowed`) in a job that runs for a
profile other than the active one. Errors: `not_allowed`, `bad_request`, `too_large`. The full guide:
[Saving where the person is](progress.md).

## `kino.screen` (apiVersion 14, Kino 0.9.74) { #screen }

What this Kino's screen canvas draws, for feature detection: `kino.screen.names` (the node types as this guide spells
them, `Column`, `TextField`, `titleRail`...), `kino.screen.widgets` (the same by their older names) and
`kino.screen.version` (the screen contract's own number, 1 for now). `undefined` on an older Kino. See
[Screens](screens.md). `kino.screen.httpImages` (Kino 0.9.88, no new `apiVersion`) is `true` when this Kino draws a screen's
pictures over http on a public host too, as it draws a poster; `undefined` before, where they are https only
([http pictures](screen-components.md#http-pictures)).

`kino.screen.videoStartAtMs === true` (Kino 1.1.2, no new `apiVersion`) says a screen's `video` node honours a channel's
[`startAtMs`](live-channels.md#start-at-ms); `undefined` before (it starts at 0 there).

## `kino.library`, `kino.room`, `kino.ai` and `kino.shared` (apiVersion 14, Kino 0.9.74) { #api14 }

Each needs its capability: what the person watched and saved ([`library`](rooms.md#library); from apiVersion 17 also [`kino.library.stats`](#library-stats)), a room over the Internet
hosted on the device ([`room`](rooms.md#room)), one ask to Kino's text AI ([`ai`](jobs-and-shared.md#ai)) and a few small
results synced between the person's devices ([`shared`](jobs-and-shared.md#shared)). A background `job(ctx)`
(`schedule`) is described in [Background jobs](jobs-and-shared.md#jobs).

## `kino.identity` and `kino.notifications` (apiVersion 15) { #api15 }

Each needs its capability (declarative, you export nothing): `kino.identity.telegram({ challenge? })` answers a pseudonym of
the person for your plugin and, for the author keys Kino trusts (`kinoIdentity.tokenAuthors`), the signed token that
proves it; from Kino 0.9.88 any other author gets the pseudonym and the attestation without the token
([`identity`](identity.md)); `kino.notifications.post({ id, title, titleEn?, text?, textEn?, go? })` and `clear(id?)` leave
and remove notices in the Home bell ([`notifications`](notifications.md)). Detect them with
`typeof kino.identity === "object"` and `typeof kino.notifications === "object"`. On a watched series,
`kino.library.watched()` also carries `season` and `episode` ([Rooms, the library and player control](rooms.md#library)).
A plugin that is a store does not call `kino`: it exports `storeSync` ([Plugin stores](plugin-stores.md)).

## `kino.coins` (apiVersion 16, Kino 0.9.78) { #coins }

!!! warning "Kino coins are switched off from Kino 1.1.0"
    From Kino 1.1.0 coins are **switched off for now** (not deleted): Kino shows nothing about coins, earns none while
    watching and never asks the service. For your plugin, `kino.coins.balance()` and `kino.coins.give()` always reject with
    `disabled` (message "kino.coins is switched off in Kino's settings"), as when the person switched them off in Ajustes, and
    **every app theme is free** (a [`price`](themes.md#price) is not charged). Catch `disabled` and show nothing about coins;
    the contract and the capability stay the same, so a plugin that already handles it needs no change.

`coins` (apiVersion 16, a declarative capability that never stands alone and is not offered through `enhancements`) lets your
plugin show the person's Kino coins and give them away. Kino coins are a free currency shared by all of Kino: the person earns 1
coin every 10 minutes watched, at most 20 a UTC day, and gives them one at a time. `await kino.coins.balance()` answers
`{ balance, earnedToday, capToday }`; `await kino.coins.give({ to, postId })` gives ONE coin to the account `to` (1 to 128
characters: the coins service's id of the recipient, which your own server hands you, e.g. Kino Social's `coinsAccount`) for
the post `postId` (1 to 64 characters) and answers `{ balance, postTotal }` (the balance left, the coins the post holds now).

Kino's own client talks to the coins service, signed in with the device's Telegram validation: your plugin never learns the
service's address nor its session, and never needs `hosts` for it.

- **When:** `give` works only inside a call the person started from `screen`, `screenEvent` or `panelAction` (never a timer tick
  nor a job); `balance` also from a timer tick and from your scheduled `job` (a daily balance notice through
  [`kino.notifications`](notifications.md)). 30 calls a minute per plugin.
- **Errors:** both reject with a KinoError whose `code` is `permission_denied`, `not_available` (the service is down or slow, or
  this device was never validated with a Telegram account: keep your screen working without coins), `rate_limited`,
  `bad_request`, `disabled` (the person switched Kinos off in Kino's Ajustes, message "kino.coins is switched off in Kino's
  settings": show nothing of coins, no button, no balance, no notice), or the service's own `no_balance` (nothing to give),
  `self_gift` (to yourself) and `unknown_account`.
- **Approval:** a red consent line («Podrá ver tu saldo de kinos y regalar tus kinos»), never approved by Kino on its own and
  unticked in a kit import. There is no switch of its own: the person revokes it by disabling or removing your plugin.
- **Detect it** with `typeof kino.coins === "object"`: an older Kino has no `kino.coins`, so hide your coin button there
  (`kinoCoins` in the contract, [`contract.json`](reference/index.md)).
- **Selling a theme needs none of this:** a priced [app theme](themes.md#price) (apiVersion 18) is bought through Kino's own
  sheet, which shows the price and the balance and pays the author; your plugin never sees the purchase.

## `kino.library.stats` (apiVersion 17): a month's habits { #library-stats }

```js
const s = await kino.library.stats({ month: "2026-10" }); // default: the current month
// { month, estimated, seconds, secondsByKind: { movie, series, live },
//   secondsByBand: { morning, afternoon, night, lateNight } | null,
//   titles, episodes, activeDays, longestStreakDays,
//   top: [{ title, year?, kind, ids: { tmdb?, imdb? }, poster?, genres?, seconds }] /* at most 20 */ }
```

Same capability (`library`) and the same switch as `watched` and `saved` ([Rooms, the library and player control](rooms.md#library)),
but **only a plugin that declares `"apiVersion": 17` or later has the function** (feature-detect with
`typeof kino.library.stats === "function"`). Because the red consent line now says the plugin can read **how much and at what
time of day** the person watches, an update that raises a plugin already holding `library` to apiVersion 17 asks the person again.

- **Active profile only**, every device of the person summed. Nothing finer than the month's aggregates: no per-day series and no
  timestamps. `month` is `yyyy-mm` (a real month); any other value, or any other option, is `bad_request`.
- **Never 18+**: a title Kino knows to be 18+ when you ask leaves the totals and `top`. A title Kino merely cannot place now (its
  plugin is gone) stays in the totals and is not in `top`. Live channels are in the totals and never named.
- `titles` counts distinct movies and series; `episodes` the distinct chapters of series played in the month (a rewatch does not add).
- `poster` and `genres` are only what Kino already holds for the item, with no network call; a field Kino does not have is left out.
  Kino holds no genres for its library items today, so `genres` is usually absent: fill the gaps with `kino.tmdb`.
- **Before the counter existed**: Kino counts the seconds really played from the release that brought it. A month before it is
  estimated from the play history (`estimated: true`, `secondsByBand: null`); the month of the release mixes both, and its
  `secondsByBand` covers the counted part only.
- Same call rules, rate limit (30 a minute together with `watched` and `saved`) and error codes as the rest of `kino.library`;
  it also answers from a job.
- Kit: the fixture's `stats` is `{ "2026-10": { seconds, secondsByKind, secondsByBand, titles, episodes, activeDays, longestStreakDays, top } }`.

## `kino.plugins.call(alias, call, arg?)` (apiVersion 20, Kino 0.9.81) { #plugins }

Asks a **door another plugin opens**, through Kino: the [plugin protocol](protocol.md). `alias` is a key of your manifest's
[`consumes`](manifest.md#consumes), `call` a name listed there, `arg` JSON (at most 64 KB) that matches the call's `in`.

```js
if (typeof kino.plugins === "object") {                 // absent on a Kino older than 0.9.81
  try {
    const movie = await kino.plugins.call("tmdb", "random", { fromYear: 1990 });   // the provider's answer, checked against "out"
  } catch (e) {
    // e.code: provider_missing, not_declared, bad_input, bad_output, rate_limited, timeout or provider_failed
  }
}
```

- Resolves to the provider's answer checked against the call's `out` (fields the door does not declare are dropped).
- Rejects with an `Error` whose `code` is `provider_missing`, `not_declared`, `bad_input`, `bad_output`, `rate_limited`
  (more than 30 calls in any 10 s to one provider door), `timeout` (10 s) or `provider_failed`; in a background `job` of a
  Kino older than 0.9.94, `not_allowed`. What each one means and what to do: [Errors](protocol.md#errors).
- Usable wherever the other Kino services are (`screen`, `screenEvent`, a panel's exports...); in a `job` only from Kino 0.9.94 (apiVersion 35, additive: each call is one of the run's requests); never in `sign()`.
- `arg` reaches the provider, which may send it to its own hosts: put nothing private in it.
- A provider's **streams** are not called with this function: your screen switches them on with
  `state.protocol.<alias>.<stream> = true` and receives the event `protocol` ([Streams](protocol.md#streams)).
- From Kino 0.9.84 the provider knows who calls: its `proto_` exports get `ctx.caller`
  ([`ctx.caller`](share.md#ctx-caller)). To share to Kino Social with this function, see [Sharing](share.md#social).

### `kino.plugins.callAll`, `providers` and `setup` { #plugins-more }

- `await kino.plugins.callAll(alias, call, arg, { only })` (apiVersion 31, Kino 0.9.93): with a `consumes` entry by `author`,
  calls **every** plugin of that owner at once and resolves with `{ repo, id, name, ok, value | code }` per plugin;
  `kino.plugins.providers(alias)` only lists them. See [All of an author's plugins](protocol.md#author).
- `await kino.plugins.setup(repo, inputs?)` and `await kino.plugins.setupStatus(repo)` (apiVersion 30, Kino 0.9.91): ask Kino
  to set up another installed plugin, with the person's OK, and see how it goes. No `consumes`: see
  [Setting up another plugin](protocol.md#setup).
- With a `role: "resolver"` entry in `consumes`, `call("resolver", "resolve", { url })` uses whichever resolver the person
  installed: see [Any resolver plugin](protocol.md#resolver).

## `kino.manage` (apiVersion 31, Kino 0.9.93) { #manage }

With the `manage` capability (approved once, red line; the plugin is pinned to an author key and was installed from GitHub):
`await kino.manage.updates()` lists the person's other installed plugins of the same owner and key with the update the last
check found (no network), and `await kino.manage.updateAll({ only? })` starts one pass on Kino's side and answers
`{ started, running }` at once (at most one every 10 minutes; a job may call it too). Per-plugin statuses: `updated`,
`current`, `left`, `later`, `failed`, `skipped`. Errors: `permission_denied`, `bad_request`, `rate_limited`,
`auto_update_off`. The full rules: [Keeping an author's plugins up to date](protocol.md#manage).

## `kino.visualBrowser.open(options)` (apiVersion 20, Kino 0.9.81) { #visual-browser }

With `"visualBrowser": true` in the manifest: opens a web window **the person sees and drives** (to sign in, solve a challenge, accept
terms) on your declared `hosts`, and resolves with `{ status: "done" | "closed" | "timeout", finalUrl?, cookies?, html?, stored?,
storedNames?, userAgent? }`. Kino asks the person in its own sheet at every open. Only from a settings `action`, a `panelAction` or a
`screenEvent` the person pressed (`forbidden` from anything else); errors `bad_args`, `forbidden`, `unavailable`, `busy` and
`store_failed`. `kino.visualBrowser` is `undefined` without the manifest key or on a Kino before 0.9.81, and
`kino.visualBrowser.available` is `false` on the desktop and on a device without a WebView (Android TV has one: experimental there).
The rules, the cookie caps, `storeAs` and the "Vincular cuenta" recipe are on
[A browser window the person drives](visual-browser.md). From Kino 1.0.0, `options.hide` (up to 32 CSS selectors) hides
parts of the pages the window shows ([`hide`](visual-browser.md#hide)) and `collect.cookiePaths` (up to 8 paths) reads the
cookies of those paths ([`cookiePaths`](visual-browser.md#cookie-paths)).

## `kino.theme.applyFromUrl(options)` and `kino.theme.applyFromImage(options)` (apiVersion 37, Kino 0.9.96) { #theme }

Offer the person an image as their Kino theme and resolve with their answer, `{ applied: true }` or `{ applied: false, error }`,
behind Kino's own confirmation sheet. Only from the person's own press (a `screenEvent` after a tap or submit, or a settings
`action`). Feature test: `typeof kino.theme?.applyFromUrl === "function"`. The whole guide: [`kino.theme`](screen-forms.md#kino-theme).

## `kino.sleep(ms)` and `kino.error(code, message?, { userMessage }?)` { #sleep-error }

`await kino.sleep(1500)` waits 0 to 5000 ms (for a site that rate-limits you); the time counts
inside the call's own limit. `kino.error` builds the typed errors of
[Errors people understand](contract.md#errors); its optional `{ userMessage }` (apiVersion 6) is your
own sentence for the person, shown under [its rules](contract.md#user-message) as "Mensaje de &lt;your
plugin&gt;: …".

### Errors your code can catch { #catch }

Every failure a `kino.*` call reports is an ordinary `Error` your `try`/`catch` receives (your own
`throw`s still have [the rejection trap](engine-limits.md#rejection-trap)). Test `e.code`, never the
text of `e.message`: that is for the log, and may change (Spanish up to Kino 0.9.53, English from Kino 0.9.54).

| Where | `e.code` |
| --- | --- |
| `kino.fetch` | `host_not_allowed`, `timeout`, `network`, `too_large`, `invalid_request`, and `rate_limited` under `fetchHosts` ([the table](#fetch)) |
| `kino.crypto` | `crypto_error` |
| `kino.browser.capture` | `browser_unavailable`, `timeout`, `blocked`, `busy`, `not_allowed`, `invalid_request` |
| `kino.browser.page` | the same, plus `rate_limited` ([Hidden browser](browser.md#page)) |
| `kino.plugins.call` | `provider_missing`, `not_declared`, `bad_input`, `bad_output`, `rate_limited`, `timeout`, `provider_failed`; `not_allowed` in a `job` of a Kino older than 0.9.94 ([the plugin protocol](protocol.md#errors)); `kino.plugins.setup`: [its codes](protocol.md#setup) |
| inside [`sign()`](signed-streams.md#rules) | `host_not_allowed` from `kino.fetch`; `not_allowed` from `kino.storage`, `kino.cookies` and `kino.sleep` |
| `kino.storage` over 256 KB or a bad `ttlMs`, `kino.html.select` over its limits, `kino.secret` with an undeclared name | no `code`: a plain `Error` with a message (Spanish up to Kino 0.9.53, English from Kino 0.9.54) |

From Kino 0.9.50 a **synchronous** `kino.*` call that fails (a full `kino.storage`, a bad cipher key, a
selector that is too long) is caught by your `try`/`catch` like any other error. Kino 0.9.49 and older
ended the whole call there even inside a `try`/`catch`, so on those versions keep an eye on what you
store.

`kino.error(code, message?, { userMessage }?)` builds an `Error` whose `name` is `KinoError_<code>`
(`KinoError_not_found`), with `code` and, when you passed one, `userMessage`. A code that is not one of
the five becomes `code: "unknown"`, and the person reads a plain error. Throw it as it is, or rethrow a
caught one: the code reaches the person only when the error leaves your function with it. Whatever you
throw (an `Error`, a string, anything) reaches Kino as text, cut at 2,000 characters.

```js
try {
  kino.storage.set("cache:" + key, JSON.stringify(rows), { ttlMs: 3600000 });
} catch (e) {
  kino.log("cache: not saved", e.message);   // full storage: keep going without the cache
}

try {
  return await api("/play/" + encodeURIComponent(ref));
} catch (e) {
  if (e.code === "timeout" || e.code === "network") return backupStream(ref);
  throw e;                                     // a kino.error keeps its code and its userMessage
}
```

## `kino.haptics` (Kino 1.1.2) { #haptics }

`kino.haptics.vibrate(pattern, { strength }?)` vibrates from `plugin.js` while your plugin's own screen is open, and
`kino.haptics.available` says whether this device has some motor. For example, a quiz button that answers with a short
pulse when right and two when wrong:

```js
export async function screenEvent({ name, arg }) {
  if (name !== "answer") return null;
  const right = arg === "b";
  kino.haptics?.vibrate(right ? 30 : [80, 60, 80]); // no need to await it
  return { toast: right ? "Correct" : "Try again" };
}
```

- `pattern` is a pulse in ms or `[on, off, on, ...]`: each pulse is clamped to 0..500 ms, at most 20 entries and 5,000 ms in
  total. All zeros rejects with `bad_args`, and so does anything over those limits or not a number. `strength` is 0..1
  (default 1).
- At most 10 calls a second per plugin (`rate_limited`).
- It plays on the phone's motor, or on a connected gamepad when the device has none, and follows the system's vibration
  settings.
- It resolves `false` when there is no motor, or when your screen is not the one on display (closed, behind another app, or
  still opening: a call inside the very first `screen()` may get `false`). Leaving the screen stops the vibration.
- Not available in a scheduled job nor in `sign()`.
- No capability, no consent line and no new `apiVersion`: feature-detect it with `kino.haptics?.vibrate(30)`; an older Kino
  has no `kino.haptics`.
- A `screen.web` page has its own [`kino.haptics`](games-canvas.md#haptics), with an `on` option and another `available`.

## `kino.config` { #config }

```js
kino.config.get("server")   // text, url, password, select: a string; toggle: true/false
kino.config.get("sources")  // list (apiVersion 4): [{ url: "https://…", category: "Noticias" }, …]
kino.config.all()           // every setting that has a value, as an object
```

Read-only: the values the person saved, or the `default` of a setting they left alone. A `toggle`
without a `default` is `false` and a `select` without one is its first option, so both always have a
value. A `text` or `password` with no value and no `default`, a `url` the person left empty (it never
has a default) and an empty `list` are `undefined`. A `list` is an array of objects, one per entry,
keyed by its `fields`' keys, trimmed, without all-blank entries. The `section`, `status` and `action`
types hold no value and never appear here. Every type is on [The settings form](settings-form.md#types).

## `kino.html.select(html, css)` { #html }

Parses `html` and returns `[{ text, html, attrs }]` for every element matching the CSS selector
(Jsoup's selector syntax): `text` is its text, `html` its inner HTML, `attrs` an object of its
attributes. Only the first 2,000,000 characters of `html` are read, at most 500 elements come back,
and it throws if the combined text and HTML of the matches goes over 5,242,880 characters (5 MB). A
selector longer than 10,000 characters throws `Error("CSS selector too long (over 10000 characters)")` (Kino 0.9.53 and
older: `"selector CSS demasiado largo (más de 10000 caracteres)"`). **It
exists only inside Kino**: the Node kit's version throws, so test anything that uses it in the app.

## `kino.storage` { #storage }

```js
kino.storage.get("key")                          // the string, or null
kino.storage.set("key", "v")                     // values are converted to strings
kino.storage.set("key", "v", { ttlMs: 3600000 }) // expires after that many milliseconds
kino.storage.remove("key")
kino.storage.keys()                              // every key, as an array (expired keys are already gone)
```

Synchronous, private to your plugin, and it survives restarts of the sandbox and of the app. At most
256 KB in total (measured as the JSON of all keys and values); going over throws
`Error("plugin storage full (256 KB)")` (Kino 0.9.53 and older: `"almacenamiento del plugin lleno (256 KB)"`). It is deleted when the person uninstalls the
plugin, and it is **not** cleared when they change your settings.

**A bigger store (`storageLarge`, apiVersion 13, Kino 0.9.74).** A plugin that declares `storageLarge` gets the same
API with 16 MB in total, at most 2 MB per value and at most 1,000 keys of at most 256 characters, kept one file per value
**on the device only: never synced and not in any backup** (declaring it moves your existing keys there too). Keep
credentials in sealed secrets or settings, and shard big data into values of about 512 KB. To search thousands of
records use `kino.catalog` instead. [The rules](catalog.md#storage-large).

`set`'s third argument is optional: leave it out for a permanent entry, exactly as before this option
existed. Give `{ ttlMs }` to make the entry expire -- after that many milliseconds `get` returns `null`
and `keys()` no longer lists it, even across a restart of the app. `ttlMs` must be a whole number
greater than 0 and at most 2,592,000,000 (30 days); anything else throws before your entry is
touched, the same way an oversized value already does. An expired entry never counts against the
256 KB cap (16 MB with `storageLarge`): it is dropped the next time your plugin reads or writes storage. Example, a Home row
cached for an hour:

```js
export async function home() {
  const cached = kino.storage.get("home-rows");
  if (cached) return JSON.parse(cached);
  const rows = await buildHomeRows();
  kino.storage.set("home-rows", JSON.stringify(rows), { ttlMs: 60 * 60 * 1000 });
  return rows;
}
```

## `kino.log(...args)` { #log }

Also `console.log`, `console.info`, `console.warn` and `console.error`: they all go to the log
(tag `KinoPlugin` in `adb logcat`; `KinoPlugin/<your id>` in a debug build of Kino, or in any build
while your plugin's [Modo debug](diagnostics.md#debug) switch is on: `"debug": true` only makes that the default), objects are written as JSON, and a message is cut at 2000
characters. Under the Node kit they go to stderr.

When a call of a plugin whose manifest says `"telemetry": true` or `"verbose"` (apiVersion 6) **fails**
(it throws, times out, returns something unusable, including `sign`, `settingsStatus`, `action` and
`validateSettings`), the lines it logged during that call (the last 30, each cut at 300
characters) travel with the failure report to the maintainers' error tracker as `plugin_log`, so a
`kino.log("home: status", r.status)` before the throw is how you see why it failed on someone else's
phone. Each report is tagged with your plugin's id and version; at most one report per function and
kind of failure an hour. Nothing is sent for a call that succeeds, and no line of any plugin that does
not declare `telemetry` (recommended or not, a converted Nuvio scraper): for those Kino only notes that
the call failed (your id and version, the function, the kind of failure). Up to Kino 0.9.53 a declared plugin's lines
are always sent; from Kino 0.9.54 the person can turn "Enviar registros de errores y de reproducción" off in your
plugin's tab in Ajustes (see [Logs and telemetry](diagnostics.md#telemetry)), and then nothing is sent while it is off. Before it leaves the device
every line has URLs, hostnames, IPs, e-mails, long ids, long hex/base64 runs, credential-shaped text,
the person's setting values and the text of their search or title removed, and the whole is capped at
2 KB (the newest lines win). Still: log what happened (a status, a step, a count), never what the
person typed or a secret, and never a setting's value. Works on every `apiVersion`.

**`kino.log.report(...args)`** (apiVersion 6, with `telemetry`) writes a line like `kino.log` and also
tells the error tracker that your plugin served a **degraded** result even though the call worked: it
fell back to a shared account, used a backup source, trimmed a list. The details (the area, the caps)
are on [Logs and telemetry](diagnostics.md#report).

## `kino.rank` { #rank }

For a search backend that only matches a loose bag of shared words rather than a title as a whole:
asking it a long title can return twenty unrelated results that merely share one common word, with
the real match buried on page two. These three pure functions make a backend like that behave like a
title search, without touching its own JSON shape.

```js
kino.rank.shortQuery(query)
kino.rank.sortBySimilarity(items, query, getTitle?)
kino.rank.filterRelevant(items, query, getTitle?)
```

- **`shortQuery(query)`** returns the title's HEAD, up to its first `:`, `,`, `|`, en dash or em
  dash: ask your backend that instead of the whole title, so its own ranking has less noise to sort
  through. A one- or two-letter head ("El", "A") identifies nothing, so the whole (trimmed) text
  comes back instead; a plain `-` is never a cut point (it would split "Spider-Man"). Try it against
  your backend first -- some do worse with a short query, not better.
- **`sortBySimilarity(items, query, getTitle?)`** reorders `items` so the ones sharing the most words
  with `query` come first; ties keep the backend's own order.
- **`filterRelevant(items, query, getTitle?)`** drops items that only share a stray word with
  `query`. Reordering alone still shows a full page of near-misses when the title genuinely is not on
  the backend; this makes an absent title come back with 0 results instead.

`query` is a title, or an array of several forms of one worth trying together --
`[query.q, query.originalTitle, ...query.altTitles]`, since a backend may only know a title in one
language. `getTitle` reads a title off one of your own `items`; it defaults to
`(item) => item.title`, and may itself return an array the same way `query` can, when an item keeps
a title in more than one field or language (every form's words are combined). Matching folds accents
and case and ignores words of 1-2 letters (the "el", "de", "of" that make unrelated titles look
alike); `filterRelevant` keeps an item once it shares at least 60% of a requested title's distinctive
words.

**Bad input never throws.** Unlike `kino.fetch`/`kino.crypto`/`kino.sleep`, these three never raise a
`kino.error` for a malformed argument: `items` that is not an array answers `[]` from either
function. An item with no usable title -- `null`, `undefined`, `getTitle` returning something that is
not a string (or an array with none in it), or `getTitle` itself throwing -- is treated as "no title"
rather than crashing your call: `filterRelevant` drops it like an actual near-miss, and
`sortBySimilarity` sorts it after every item that does have one, in your list's own order among
themselves.

```js
export async function search(query) {
  const titles = [query.q, query.originalTitle, ...query.altTitles];
  const r = await kino.fetch(BASE + "/search?q=" + encodeURIComponent(kino.rank.shortQuery(query.q)));
  const found = r.json().results; // whatever shape your backend answers with
  const relevant = kino.rank.filterRelevant(found, titles, (x) => x.name);
  return kino.rank.sortBySimilarity(relevant, titles, (x) => x.name).map(toItem);
}
```

If your backend already ranks a full title well, skip `shortQuery` and run only
`filterRelevant`/`sortBySimilarity`, on what it gives you for `query.q` as typed.

Two things left out on purpose. Neither retries with the full title: if `shortQuery`'s head happens
to be a common word (e.g. "Love, Death & Robots" -> "Love") and the backend returns nothing relevant
for it, retry `search` with the full title yourself when the short one comes back empty. And neither
does anything with season numbers or ordering: how a backend spells "season 2" in its own titles
("T2", "Temporada 2", …) is specific to that backend, not something these can fold in.
