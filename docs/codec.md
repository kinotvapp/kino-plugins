# Plugins de códec (`codec`) { #codec }

!!! note "apiVersion 39, Kino 0.9.99"
    `codec` es una capacidad de `"apiVersion": 39`. Un Kino anterior rechaza `"apiVersion": 39`.

Un plugin `codec` deja que una **app de Android acompañante**, aparte, decodifique un formato que el aparato y el FFmpeg
incluido en Kino no pueden: **audio** (unidades de acceso de entrada, PCM de 16 bits de salida) y **video** (8 bits 4:2:0,
hasta 1920x1088). El plugin no tiene lógica propia: solo declara qué app decodifica qué tipos MIME. Kino enlaza esa app y le
envía los datos comprimidos por un contrato abierto. Kino igual exige un archivo `entry` y al menos un host, así que el
ejemplo mínimo trae un `plugin.js` vacío y lista el host de su documentación, al que nunca llama (el instalador de hoy
rechaza un `hosts` vacío salvo que el plugin tenga un ajuste `url`).

La app de códec es un APK normal que construyes y distribuyes tú. Kino además recomienda sus propios paquetes de códec donde
corren los plugins de códec.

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

- `package` y `mimeTypes` son obligatorios. `apk`, `fdroid` y `downloader` son formas opcionales de conseguir la app
  instalada; sin ninguna, a la persona se le dice qué app buscar. `fdroid: true` ofrece instalar la app desde F-Droid; `downloader.code` es un código (de 3 a 10 dígitos) de la app Downloader para instalarla en una TV, que Kino solo muestra y no instala nada por ese camino. La `url` del `apk` debe ser un asset de un release de GitHub
  (`https://github.com/<owner>/<repo>/releases/download/<tag>/<file>`) o un archivo de archive.org
  (`https://archive.org/download/<item>/<file>`): cualquier otro host se rechaza. Un plugin de códec no usa `desktop`.
- `signer` es opcional: el SHA-256 en hexadecimal minúscula (exactamente 64 caracteres, sin dos puntos) del certificado de
  firma de la app de códec. Si está, Kino enlaza la app solo si uno de sus firmantes actuales coincide; una app instalada con
  el nombre de tu paquete pero firmada con otra llave cuenta como no instalada (Kino ofrece tu instalación, y el instalador
  del sistema rechaza la firma en conflicto). Un manifiesto con un `signer` mal formado se rechaza.
- Cada tipo MIME declarado pone una etiqueta `codec:<mime>` en la entrada del plugin en la tienda, así la tienda se puede
  filtrar por formato (categoría "Códecs", `codecs` en [`categories`](manifest.md)).
- Solo se enlaza el paquete declarado por un plugin `codec` **activo** **en el perfil activo**. El servicio de la app de códec
  declara `CodecWire.ACTION_CODEC` y `CodecWire.META_MIME_TYPES`, como describe la referencia a nivel de cable
  ([PROTOCOL.md](https://github.com/kinotvapp/kino-codec-video/blob/main/contract/PROTOCOL.md); el `contract/` del repositorio también trae el `aidl/` para copiar y `kotlin/`).

## Apps de códec de video { #video }

Una app de códec también puede decodificar video: lista tipos MIME `video/*` en `META_MIME_TYPES` del servicio e implementa
`IExternalCodec.openVideo`. Kino solo la llama en apps que listan un tipo `video/*`. La app decodifica en cuadros que
retiene (como máximo `MAX_HELD_FRAMES`), le dice a Kino el tiempo de cada cuadro con `dequeueFrame`, y dibuja **solo**
cuando Kino llama a `renderFrame(timeUs, targetUptimeNanos)`: publica el cuadro en el `Surface` que Kino le prestó, desde su
propio hilo, para que se complete en el instante objetivo; `dropFrame` libera un cuadro sin mostrarlo.

FFmpeg es LGPL: una app de códec que lo enlaza de forma estática en un APK que distribuye debe permitir que se vuelva a
enlazar (entrega los archivos objeto o constrúyelo como bibliotecas compartidas, e incluye el texto de la LGPL), como hacen los paquetes de códec públicos.

## Lo que ve la persona { #person }

- Los textos de la app están en español.
- Al instalar, una línea de consentimiento dice que el plugin deja a Kino enviar audio a otra app del aparato.
- Si el plugin está instalado pero su app no, una hoja "Falta el códec" ofrece instalarla (una vez por título).
- Si ningún plugin declara un formato que un título necesita, un botón "Buscar códec" abre la tienda filtrada por ese formato.

## Cuándo usa Kino una app de códec { #when }

- Solo cuando el aparato (y el FFmpeg incluido en Kino) no tiene decodificador para el formato, o como reintento cuando el
  decodificador del aparato falla con él. Kino nunca le quita una pista a un decodificador del aparato que funciona.
- El contenido protegido con DRM nunca se envía a una app de códec.
- Si varias apps de códec sirven para un formato, se prueban primero las del plugin más antiguo; si una falla, se prueba la
  siguiente.
- Cada llamada corre fuera del hilo principal con un tiempo límite y cada respuesta se valida: una respuesta mal formada o
  tardía descarta ese códec y la reproducción sigue sin él (o falla con el error normal de reproducción si nada más puede
  decodificar la pista).

## Ejemplo { #example }

Referencias públicas completas, con el código del plugin y de la app acompañante:

- [kino-codec-audio](https://github.com/kinotvapp/kino-codec-audio): el paquete de audio (ALAC, FLAC, Opus, Vorbis), con el
  bloque `codec` del manifiesto (`package`, `mimeTypes` y un `apk` con `url`, `sha256` y `label`).
- [kino-codec-video](https://github.com/kinotvapp/kino-codec-video): el paquete de video y la referencia completa del cable (audio y video): VC-1 `video/wvc1`, MPEG-2 `video/mpeg2` y MPEG-4 Parte 2 `video/mp4v-es` con FFmpeg y su propio JNI, dibujando como YV12.
- [`examples/codec-alac`](https://github.com/kinotvapp/kino-plugin-sdk/tree/main/examples/codec-alac) en el kit de plugins: un
  plugin mínimo (`"capabilities": ["codec"]`, un bloque `codec` y un `plugin.js` vacío).
