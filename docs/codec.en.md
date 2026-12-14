# Codec plugins (`codec`) { #codec }

!!! note "apiVersion 39, Kino 0.9.99"
    `codec` is a capability of `"apiVersion": 39`. An older Kino refuses `"apiVersion": 39`.

A `codec` plugin lets a separate, **companion Android app** decode a format the device and Kino's bundled FFmpeg cannot:
**audio** (access units in, 16-bit PCM out) and **video** (8-bit 4:2:0, up to 1920x1088). The plugin has no logic of its
own: it only declares which app decodes which MIME types. Kino binds that app and sends it the compressed data over an open
wire contract. Kino still requires an `entry` file and at least one host, so the minimal example ships an empty
`plugin.js` and lists its docs host, which it never contacts (today's installer refuses an empty `hosts` unless the plugin
has a `url` setting).

The codec app is a normal APK that you build and distribute yourself. Kino also recommends its own codec packs wherever
codec plugins run.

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

- `package` and `mimeTypes` are required. `apk`, `fdroid` and `downloader` are optional ways to get the app installed; with
  none of them the person is told which app to look for. `fdroid: true` offers to install the app from F-Droid; `downloader.code` is a code (3 to 10 digits) of the Downloader app to install it on a TV, which Kino only shows and installs nothing on that path. The `apk` url must be a GitHub release asset
  (`https://github.com/<owner>/<repo>/releases/download/<tag>/<file>`) or an archive.org file
  (`https://archive.org/download/<item>/<file>`): any other host is refused. A codec plugin does not use `desktop`.
- `signer` is optional: the lowercase hex SHA-256 (exactly 64 characters, no colons) of the codec app's signing certificate.
  When set, Kino binds the app only if one of its current signers matches; an app installed under your package name but
  signed with another key counts as not installed (Kino offers your install, and the system installer refuses the
  conflicting signature). A manifest with a malformed `signer` is refused.
- Each declared MIME type puts a `codec:<mime>` tag on the plugin's store entry automatically, so the store can be filtered
  to a format (category "Códecs", `codecs` in [`categories`](manifest.md)).
- Only the package declared by an **active** `codec` plugin **in the active profile** is ever bound. The codec app's service
  declares `CodecWire.ACTION_CODEC` and `CodecWire.META_MIME_TYPES`, as described in the wire-level reference
  ([PROTOCOL.md](https://github.com/kinotvapp/kino-codec-video/blob/main/contract/PROTOCOL.md); the repo's `contract/` also holds the `aidl/` to copy and `kotlin/`).

## Video codec apps { #video }

A codec app may also decode video: list `video/*` MIME types in the service's `META_MIME_TYPES` and implement
`IExternalCodec.openVideo`. Kino only calls it on apps that list a `video/*` type. The app decodes into frames it holds (at
most `MAX_HELD_FRAMES`), tells Kino each frame's time from `dequeueFrame`, and draws **only** when Kino calls
`renderFrame(timeUs, targetUptimeNanos)`: it posts the frame into the `Surface` Kino lent it, from its own thread, so it
completes at the target; `dropFrame` frees a frame unseen.

FFmpeg is LGPL: a codec app that links it statically into an APK it distributes must let people relink it (ship the object
files or build it as shared libraries, and include the LGPL text), as the public codec packs do.

## What the person sees { #person }

- The app's texts are in Spanish.
- At install, a consent line says the plugin lets Kino send audio to another app on the device.
- If the plugin is installed but its app is not, a "Falta el códec" sheet offers to install it (once per title).
- If no plugin declares a format a title needs, a "Buscar códec" button opens the store filtered to that format.

## When Kino uses a codec app { #when }

- Only when the device (and Kino's bundled FFmpeg) has no decoder for the format, or as a retry when the device decoder
  fails on it. Kino never takes a track away from a working device decoder.
- DRM-protected content is never sent to a codec app.
- Several codec apps for one format are tried oldest plugin first; the next one is tried when one fails.
- Every call runs off the main thread with a timeout and every reply is validated: a malformed or late reply drops that codec
  and playback goes on without it (or fails with the normal playback error when nothing else can decode the track).

## Example { #example }

Complete public references, plugin and companion app source:

- [kino-codec-audio](https://github.com/kinotvapp/kino-codec-audio): the audio pack (ALAC, FLAC, Opus, Vorbis), with the
  manifest `codec` block (`package`, `mimeTypes` and an `apk` with `url`, `sha256` and `label`).
- [kino-codec-video](https://github.com/kinotvapp/kino-codec-video): the video pack and complete wire reference (audio and video): VC-1 `video/wvc1`, MPEG-2 `video/mpeg2` and MPEG-4 Part 2 `video/mp4v-es` through FFmpeg and its own JNI, drawing as YV12.
- [`examples/codec-alac`](https://github.com/kinotvapp/kino-plugin-sdk/tree/main/examples/codec-alac) in the plugin kit: a
  minimal plugin (`"capabilities": ["codec"]`, a `codec` block and an empty `plugin.js`).
