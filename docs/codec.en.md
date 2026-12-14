# Codec plugins (`codec`, apiVersion 39) { #codec }

!!! note "Available from Kino 0.9.99"
    apiVersion 39 arrives with Kino 0.9.99. A Kino that does not have it refuses a manifest with the `codec` capability or the
    `codec` block ("Este plugin necesita una versión más nueva de Kino").

## What it is { #what }

A `codec` plugin lets a separate, companion Android app decode an audio format that the device and Kino's bundled FFmpeg cannot.
The plugin has no logic: it only declares which app decodes which MIME types (Kino still requires an `entry` file and at least one
host, so a codec plugin ships an empty `plugin.js` and lists a docs host it never contacts: today's installer refuses an empty
`hosts` unless the plugin has a `url` setting). Kino binds that app and sends it the compressed audio over the open wire
contract. v1 covers **audio** (access units in, 16-bit PCM out). The codec app is a normal APK you build and distribute yourself.

Public references:

- The protocol: [`PROTOCOL.md`](https://github.com/kinotvapp/kino-codec-audio/blob/main/contract/PROTOCOL.md).
- Two complete reference packs: [kino-codec-audio](https://github.com/kinotvapp/kino-codec-audio) (ALAC, FLAC, Opus, Vorbis) and
  [kino-codec-video](https://github.com/kinotvapp/kino-codec-video) (VC-1, MPEG-2, MPEG-4 Part 2).

## The manifest block { #manifest }

```json
{
  "apiVersion": 39,
  "capabilities": ["codec"],
  "codec": {
    "package": "com.example.mycodec",
    "mimeTypes": ["audio/alac"],
    "apk": { "url": "https://github.com/example/mycodec/releases/download/v1.0.0/mycodec.apk", "sha256": "<64 hex>", "label": "My codec" },
    "fdroid": true,
    "downloader": { "code": "12345" }
  }
}
```

| Field | What it is |
| --- | --- |
| `package` | Required. The codec app's package name. |
| `mimeTypes` | Required. The MIME types it decodes (for example `audio/alac`). |
| `apk` | Optional. `{ url, sha256, label? }`: where to download the APK. The `url` must be a GitHub release asset (`https://github.com/<owner>/<repo>/releases/download/<tag>/<file>`) or an archive.org file (`https://archive.org/download/<item>/<file>`): any other host is refused. |
| `fdroid` | Optional. Offers to install the app from F-Droid. |
| `downloader` | Optional. `{ code }`: a code (3 to 10 digits) of the Downloader app to install it on a TV; Kino only shows it and installs nothing on that path. |
| `signer` | Optional. The lowercase hex SHA-256 (exactly 64 characters, no colons) of the codec app's signing certificate. When set, Kino binds the app only if one of its current signers matches: an app installed under your package name but signed with another key counts as not installed (Kino offers your install, and the system installer refuses the conflicting signature). A manifest with a malformed `signer` is refused. |

`apk`, `fdroid` and `downloader` are optional ways to get the app installed; with none of them the person is told which app to
look for. A codec plugin does not use `desktop`.

Each declared MIME type automatically puts a `codec:<mime>` tag on the plugin's store entry, so the store can be filtered to a
format (category "Códecs").

Only the package declared by an **active** `codec` plugin **in the active profile** is ever bound. The codec app's service
declares `CodecWire.ACTION_CODEC` and `CodecWire.META_MIME_TYPES`, as described in the
[protocol](https://github.com/kinotvapp/kino-codec-audio/blob/main/contract/PROTOCOL.md), which is the wire-level reference and
the AIDL to copy.

## Video codec apps { #video }

A codec app may also decode **video** (8-bit 4:2:0, up to 1920x1088): list `video/*` MIME types in the service's
`META_MIME_TYPES` and implement `IExternalCodec.openVideo`. Kino only calls it on apps that list a `video/*` type. The app
decodes into frames it holds (at most `MAX_HELD_FRAMES`), tells Kino each frame's time from `dequeueFrame`, and draws **only**
when Kino calls `renderFrame(timeUs, targetUptimeNanos)`: it posts the frame into the `Surface` Kino lent it from its own thread
so it completes at the target, and `dropFrame` frees a frame unseen. The
[kino-codec-video](https://github.com/kinotvapp/kino-codec-video) pack is the reference (VC-1 `video/wvc1`, MPEG-2
`video/mpeg2` and MPEG-4 Part 2 `video/mp4v-es`); the full semantics are in the Video section of the
[protocol](https://github.com/kinotvapp/kino-codec-audio/blob/main/contract/PROTOCOL.md).

## What the person sees { #person }

- At install, a consent line says the plugin lets Kino send audio to another app on the device.
- If the plugin is installed but its app is not, a "Falta el códec" sheet offers to install it (once per title).
- If no plugin declares a format a title needs, a "Buscar códec" button opens the store filtered to that format.

The texts in the app are in Spanish.

## When Kino uses a codec app { #when }

- Only when the device (and Kino's bundled FFmpeg) has no decoder for the format, or as a retry when the device decoder fails on
  it. Kino never takes a track away from a working device decoder.
- DRM-protected content is never sent to a codec app.
- Several codec apps for one format are tried oldest plugin first; the next one is tried when one fails.
- Every call runs off the main thread with a timeout and every reply is validated: a malformed or late reply drops that codec
  and playback goes on without it (or fails with the normal playback error when nothing else can decode the track).

## License: FFmpeg is LGPL { #lgpl }

FFmpeg is LGPL: a codec app that links it statically into an APK it distributes must let people relink it (ship the object
files or build it as shared libraries, and include the LGPL text).
