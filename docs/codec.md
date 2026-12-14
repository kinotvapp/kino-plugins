# Plugins de códec (`codec`, apiVersion 39) { #codec }

!!! note "Disponible desde Kino 0.9.99"
    apiVersion 39 llega con Kino 0.9.99. Un Kino que no la tiene rechaza un manifiesto con la capacidad `codec` o con el bloque
    `codec` ("Este plugin necesita una versión más nueva de Kino").

## Qué es { #what }

Un plugin `codec` deja que una app de Android aparte, que la acompaña, decodifique un formato de audio que el dispositivo y el
FFmpeg que trae Kino no pueden. El plugin no tiene lógica: solo declara qué app decodifica qué tipos MIME (Kino sigue pidiendo un
archivo `entry` y al menos un host, así que un plugin de códec lleva un `plugin.js` vacío y lista un host de documentación al que
nunca llama: el instalador de hoy rechaza `hosts` vacío salvo que el plugin tenga un ajuste `url`). Kino se conecta a esa app y le
manda el audio comprimido por el contrato abierto. La versión 1 cubre **audio** (unidades de acceso de entrada, PCM de 16 bits de
salida). La app de códec es un APK normal que tú construyes y distribuyes.

Referencias públicas:

- El protocolo: [`PROTOCOL.md`](https://github.com/kinotvapp/kino-codec-audio/blob/main/contract/PROTOCOL.md).
- Dos packs de referencia completos: [kino-codec-audio](https://github.com/kinotvapp/kino-codec-audio) (ALAC, FLAC, Opus,
  Vorbis) y [kino-codec-video](https://github.com/kinotvapp/kino-codec-video) (VC-1, MPEG-2, MPEG-4 Part 2).

## El bloque del manifiesto { #manifest }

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

| Campo | Qué es |
| --- | --- |
| `package` | Obligatorio. El nombre de paquete de la app de códec. |
| `mimeTypes` | Obligatorio. Los tipos MIME que decodifica (por ejemplo `audio/alac`). |
| `apk` | Opcional. `{ url, sha256, label? }`: de dónde bajar el APK. La `url` debe ser un archivo de un release de GitHub (`https://github.com/<owner>/<repo>/releases/download/<tag>/<archivo>`) o un archivo de archive.org (`https://archive.org/download/<item>/<archivo>`): cualquier otro host se rechaza. |
| `fdroid` | Opcional. Ofrece instalar la app desde F-Droid. |
| `downloader` | Opcional. `{ code }`: el código (de 3 a 10 dígitos) de la app Downloader para instalarla en una TV; Kino solo lo muestra, no instala nada por esa vía. |
| `signer` | Opcional. El SHA-256 en hex minúscula (exactamente 64 caracteres, sin dos puntos) del certificado con que se firma la app de códec. Si lo pones, Kino conecta la app solo si uno de sus firmantes actuales coincide: una app instalada con tu nombre de paquete pero firmada con otra llave cuenta como no instalada (Kino ofrece tu instalación y el instalador del sistema rechaza la firma en conflicto). Un manifiesto con un `signer` mal formado se rechaza. |

`apk`, `fdroid` y `downloader` son formas opcionales de conseguir la app; sin ninguna, a la persona se le dice qué app buscar.
Un plugin de códec no usa `desktop`.

Cada tipo MIME declarado pone solo una etiqueta `codec:<mime>` en la ficha del plugin en la tienda, así que la tienda se puede
filtrar por formato (categoría "Códecs").

Solo se conecta el paquete que declara un plugin `codec` **activo** en el **perfil activo**. El servicio de la app de códec declara
`CodecWire.ACTION_CODEC` y `CodecWire.META_MIME_TYPES`, como describe el
[protocolo](https://github.com/kinotvapp/kino-codec-audio/blob/main/contract/PROTOCOL.md), que es la referencia a nivel de cable
y el AIDL que se copia.

## Apps de códec de video { #video }

Una app de códec también puede decodificar **video** (8 bits 4:2:0, hasta 1920x1088): lista tipos MIME `video/*` en
`META_MIME_TYPES` del servicio e implementa `IExternalCodec.openVideo`. Kino solo la llama en apps que listan un tipo `video/*`.
La app decodifica en cuadros que retiene (como máximo `MAX_HELD_FRAMES`), le dice a Kino la hora de cada cuadro desde
`dequeueFrame` y dibuja **solo** cuando Kino llama `renderFrame(timeUs, targetUptimeNanos)`: publica el cuadro en la `Surface`
que Kino le prestó, desde su propio hilo, para que se complete en el instante objetivo; `dropFrame` libera un cuadro sin
mostrarlo. El pack [kino-codec-video](https://github.com/kinotvapp/kino-codec-video) es la referencia (VC-1 `video/wvc1`, MPEG-2
`video/mpeg2` y MPEG-4 Part 2 `video/mp4v-es`); la semántica completa está en la sección de video del
[protocolo](https://github.com/kinotvapp/kino-codec-audio/blob/main/contract/PROTOCOL.md).

## Qué ve la persona { #person }

- Al instalar, una línea de consentimiento dice que el plugin deja que Kino mande audio a otra app del dispositivo.
- Si el plugin está instalado pero su app no, una hoja "Falta el códec" ofrece instalarla (una vez por título).
- Si ningún plugin declara un formato que necesita un título, un botón "Buscar códec" abre la tienda filtrada a ese formato.

## Cuándo usa Kino la app de códec { #when }

- Solo cuando el dispositivo (y el FFmpeg que trae Kino) no tiene decodificador para el formato, o como reintento cuando el
  decodificador del dispositivo falla con él. Kino nunca le quita una pista a un decodificador del dispositivo que funciona.
- El contenido con DRM nunca se manda a una app de códec.
- Si hay varias apps de códec para un formato, se prueban primero las del plugin más antiguo; si una falla, se prueba la siguiente.
- Cada llamada corre fuera del hilo principal, con tiempo límite, y cada respuesta se valida: una respuesta mal formada o tardía
  descarta ese códec y la reproducción sigue sin él (o falla con el error normal de reproducción si nada más puede decodificar la
  pista).

## Licencia: FFmpeg es LGPL { #lgpl }

FFmpeg es LGPL: una app de códec que lo enlaza de forma estática en un APK que distribuye debe permitir que se le vuelva a
enlazar (entrega los archivos objeto o constrúyelo como bibliotecas compartidas, e incluye el texto de la LGPL).
