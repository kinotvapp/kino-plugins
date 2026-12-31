# El manifiesto

`kino-plugin.json`, máximo 16 KB:

```json
{
  "id": "archive-org",
  "name": "Internet Archive",
  "version": "1.0.0",
  "apiVersion": 1,
  "entry": "plugin.js",
  "description": "Películas de dominio público y televisión clásica de archive.org",
  "author": "kinotvapp",
  "homepage": "https://github.com/kinotvapp/kino-plugin-archive",
  "hosts": ["archive.org", "*.archive.org"],
  "capabilities": ["search", "home", "browse", "episodes", "resolve"],
  "color": "#E0A030",
  "icon": "icon.png"
}
```

Si se rompe una regla de las de abajo, Kino se niega a instalar el plugin y muestra un mensaje en
español que nombra el campo.

| Campo | Regla |
| --- | --- |
| `id` | Obligatorio. `^[a-z0-9][a-z0-9-]{1,39}$` (de 2 a 40 letras minúsculas, dígitos o guiones, sin empezar por guion). No puede ser `live`, `local`, `unknown`, `plugin`, `own`, `subtitle-keys`, `subtitle-prefs`, `kino` ni `kino-user` (nombres propios de Kino; las versiones anteriores reservan además otros ids: si una dice "El id … está reservado por Kino", escoge otro). Es la identidad del plugin: nunca lo cambies cuando ya haya gente que lo instaló. |
| `name` | Obligatorio. De 1 a 40 caracteres. |
| `version` | Obligatorio. `MAJOR.MINOR.PATCH` y nada más (sin `-beta`, sin `+build`), cada número de hasta 6 dígitos y sin ceros a la izquierda. |
| `apiVersion` | Obligatorio. De `1` a `44` (`44` (Kino 1.2.0: uno anterior lo rechaza) agrega la capacidad [`aiProvider`](jobs-and-shared.md#ai-provider) (un plugin que puede ser la IA de Kino), la capacidad [`homeSections`](home-sections.md) (secciones y portadas en el Inicio del teléfono), las propiedades de [Dibujo](screen-reference.md#drawing) de las pantallas (colores hex y degradados, `polygon`, `rotate`, `italic`) y [`screen.fonts`](screen-reference.md#own-font) (también en `enhancements["44"]`); `43` (Kino 1.1.1) agrega el `layout` de la respuesta `storeSync` de una tienda (pestañas y secciones; sin cambios en el manifiesto, mira [Tiendas de plugins](plugin-stores.md#layout)); `42` (Kino 1.1.0) agrega [`devices`](#devices) (las plataformas en las que aparece tu plugin; también en `enhancements["42"]`); `41` (Kino 1.1.0) agrega `screen.web`, una página HTML local que la pantalla corre a pantalla completa y sin conexión, sin export `screen` ([Kino Juegos](games.md)); `40` (Kino 1.0.0) agrega la capacidad [`trailer`](trailer.md) (un tráiler para la página del título; también en `enhancements["40"]`); `39` (Kino 0.9.99) agrega la capacidad [`codec`](codec.md) y su [bloque del manifiesto](#codec) (una app de códec acompañante y los tipos MIME que decodifica); `38` (Kino 0.9.99) agrega [`slot.surfaces`, `surface` en el contexto del hueco y `play` en la respuesta a un toque](player-slot.md#phone) (el hueco del reproductor también en los reproductores de video y de música del teléfono, y un toque que reproduce un título tuyo); `37` (Kino 0.9.96) agrega [`kino.theme.applyFromUrl` y `applyFromImage`](screen-forms.md#kino-theme) (pone una imagen como tema de Kino de la persona desde una pulsación, detrás de la hoja propia de Kino, y te dice qué respondió) y [`startAtMs`](live-channels.md#start-at-ms) en el stream de un canal en vivo; `36` (Kino 0.9.95) agrega el [nodo `video`](screen-components.md#video) (un reproductor incrustado para tu propio canal en vivo o título: declara `36`); `35` (Kino 0.9.94) agrega la capacidad [`homeWidget`](home-widget.md) (el plugin alimenta con unos pocos títulos el widget de la pantalla de inicio del teléfono: declara `35` o usa `enhancements["35"]`) y cuatro cosas aditivas que un plugin usa con cualquier `apiVersion` (no necesita declarar `35`): [`go.addShortcut`](screen-forms.md#go-add-shortcut) (el lanzador de Android ancla un acceso directo a tu propio plugin, con un toque de la persona), un `job` que llama las puertas que consume (`kino.plugins.call`, `callAll` y `providers`), [`shareCatalog`](#share-catalog) y los campos nuevos de pantalla ([`scaffold.immersive`, `insets`, `caps`](screen-immersive.md#immersive), [`focusData`](screen-immersive.md#focus-details), [`go.episode`](screen-forms.md#go-episode), [`go.searchHere`](screen-forms.md#go-search)); `34` (Kino 0.9.93) agrega el [rol `resolver` y `embed`](protocol.md#resolver); `33` agrega [`go.applyImageTheme`](screen-forms.md#go-apply-image-theme); `32` agrega la capacidad `queue` ([`kino.player.queue`](music.md#queue) y el export opcional `upNext`); `31` (Kino 0.9.93) agrega [`consumes` por `author`](protocol.md#author), `kino.plugins.callAll` y `providers`, el `origin` de una tarjeta, la capacidad `manage` ([`kino.manage`](kino-api.md#manage)), [`bundles`](#bundles), `go.uninstallPlugin` y el color `success`; `30` (Kino 0.9.91) agrega el bloque [`setup`](#setup) y [`kino.plugins.setup`](protocol.md#setup); `29` agrega `go.searchScreen` y `go.relinkTelegram`; `28` (Kino 0.9.90) agrega la capacidad [`vault`](vault.md); `27` agrega el campo [`clockLive`](live-channels.md#clock-live) de un stream en vivo, Kino 0.9.88: Kino arma la ventana en vivo desde el reloj de medios de un CDN, y un plugin que se queda en un `apiVersion` más bajo lo enciende con un `enhancements["27"]` vacío; `26` agrega a `appThemes` las [superficies pintadas, el brillo, las capas, los assets, la imagen de fondo y la fuente](themes.md#level2), Kino 0.9.87; `25` deja que el subtítulo de un stream lleve su propio `text` descifrado en lugar de una `url`, Kino 0.9.86; `24` deja que el `drm` de un stream sea una lista y agrega el tipo `clearkey`, Kino 0.9.85; `23` agrega la capacidad [`playerSlot`](player-slot.md) y el bloque [`slot`](#slot), Kino 0.9.83; `22` agrega la capacidad [`progress`](progress.md), Kino 0.9.83; `21` agrega la capacidad [`files`](files.md), Kino 0.9.82): `12`, `13` y `14` llegan juntos en Kino 0.9.74. Un número más alto del que Kino soporta se rechaza con "Este plugin necesita una versión más nueva de Kino". Declara el número más bajo que tenga lo que usas, para que tu plugin también corra en versiones viejas de Kino: `2` para `download`, `drm`, `insecureHttp`, `"hosts": []` o ítems `live`; `3` para `channels`/`liveStreamHosts`; `4` para un ajuste `list`, `streamHosts` o `secrets`; `5` solo para un [plugin firmado](signed.md) (Kino 0.9.45+); `6` (Kino 0.9.50+) para cualquier cosa de la [lista de apiVersion 6](changelog.md#v0950): secretos con tipo o más grandes, `migrate`, `scopedSearch`, streams firmados por petición, `section`/`status`/`action` en los ajustes, `debug`, `telemetry`, `section`, `categories`, `theme`, `userMessage`, entradas `adult`, canales en filas de Inicio, las llamadas de pares de llaves de `kino.crypto`, la capacidad `meta`, [`"browser": true`](browser.md) con `kino.browser.capture` (y `"browser": "pages"` con `kino.browser.page` también), y las [copias con etiqueta y perezosas](contract.md#lazy-copies); `7` (Kino 0.9.51+) para las capacidades [`tracking`](contract.md#tracking) y [`segments`](contract.md#segments); `8` (Kino 0.9.54+) para los [ítems `music` y `podcast`](contract.md#music-podcasts) y el export [`details`](contract.md#details); `9` (Kino 0.9.55+) para `section.labelEn`, el [panel del reproductor](player-panel.md#manifest), `settingsLayout` y `fetchHosts: "any"` en un plugin escrito a mano; `10` (Kino 0.9.65+) para la capacidad [`playlists`](contract.md#playlists) (todavía solo un contrato: ningún plugin la usa hoy); `11` (Kino 0.9.66+) para la capacidad [`externalResolve`](resolver.md) y el [`externalResolver`](#external-resolver) del manifiesto; `12` (Kino 0.9.74+) para la capacidad [`syncProvider`](sync-providers.md), el bloque [`sync`](#sync) del manifiesto y los tipos de ajuste [`link` y `help`](settings-form.md#aids); `13` (Kino 0.9.74+) para las capacidades `socket` y `byteSource` ([Sockets y bytes del plugin](bytes.md)), `storageLarge` y `catalog` ([Catálogo y almacenamiento grande](catalog.md)), `qrScan` y el tipo de ajuste `qr` ([Códigos QR](qr.md)), `imageSource` ([Imágenes del plugin](images.md)); `14` (Kino 0.9.74+) para la capacidad [`screen`](screens.md) con su bloque [`screen`](#screen), las capacidades `library`, `room` y `playerControl` ([Salas, biblioteca y control del reproductor](rooms.md)), `playerPanelTab` ([Panel del reproductor](player-panel.md#contributed-tab)), `schedule` con [`jobs`](#jobs), `ai` y `shared` ([Trabajos en segundo plano, resultados compartidos e IA](jobs-and-shared.md)), [`unlockWith`](settings-form.md#unlock-with) en un ajuste y las opciones `maxBytes` y `stopAt` de [`kino.fetch`](kino-api.md#fetch); `15` (Kino 0.9.77) para las capacidades [`identity`](identity.md), [`notifications`](notifications.md) y [`pluginStore`](plugin-stores.md) con su bloque [`pluginStore`](#plugin-store), y para `season` y `episode` en `kino.library.watched()`; `16` (Kino 0.9.78) para la capacidad [`coins`](kino-api.md#coins) (`kino.coins`: el saldo de kinos de la persona y regalar un kino por una publicación) y para [`kino.sync.setActive`](kino-api.md#sync-active), que no es un `apiVersion`; `17` para [`kino.library.stats`](kino-api.md#library-stats) (los agregados de un mes de lo que la persona vio, para la capacidad `library`; Kino 0.9.81), `"perProfile"` en un trabajo ([Trabajos en segundo plano](jobs-and-shared.md)), `kino.tmdb` dentro de un trabajo y 60 s y 20 peticiones para un trabajo con `ai`; `18` (Kino 0.9.81) para [`appThemes`](#app-themes) (temas para toda la app), `go.useTheme`, `go.setExperience` y `activeTheme` ([Temas de la app](themes.md)); `19` (Kino 0.9.81) para la capacidad [`lyrics`](contract.md#lyrics) y [`go.installPlugin`](screen-forms.md#go-install-plugin); `20` (Kino 0.9.81) para el [protocolo entre plugins](protocol.md): [`provides`](#provides), [`consumes`](#consumes) y `kino.plugins.call` (los dos bloques también funcionan dentro de `enhancements["20"]` sin subir el tuyo), y para [`visualBrowser`](#visual-browser) y `kino.visualBrowser.open` ([una ventana de navegador que la persona maneja](visual-browser.md)); el bloque [`enhancements`](#enhancements) lo lee Kino 0.9.74 con cualquier `apiVersion` (las operaciones de bytes de `kino.crypto` llegan con esa misma versión de Kino en cualquier `apiVersion`; la `media` informativa de un stream y su copia `portable` se leen en cualquier `apiVersion`). |
| `entry` | Obligatorio. Ruta relativa del archivo JavaScript: solo letras, dígitos, `.`, `_`, `-` y `/`, sin `..`, máximo 200 caracteres, termina en `.js`. El archivo pesa máximo 1 MB. **Escribe `"plugin.js"`, nunca `"./plugin.js"`**: Kino 0.9.45 y anteriores rechazan un `./` al principio (mira la advertencia [más abajo](#entry-dot-slash)). |
| `signature` | Opcional, desde apiVersion 5: `{ "authorKey": "<64 hex>", "value": "<128 hex>" }`, la escribe `node sdk/seal.mjs --sign`: tu firma sobre el archivo de entrada. Necesita Kino 0.9.45+. Mira [Plugins firmados](signed.md). Por debajo de apiVersion 5 se ignora. <a id="signature"></a> |
| `hosts` | Obligatorio. Al menos 1 entrada, sin tope máximo desde Kino 0.9.45 (solo la acota el manifiesto de 16 KB). Kino 0.9.44 y anteriores rechazan más de 20, así que con más de 20 hosts el kit avisa "Más de 20 hosts: Kino 0.9.44 o anterior rechaza este plugin; necesita Kino 0.9.45 o superior". Desde apiVersion 2 puede estar vacío, `[]`, cuando el plugin tiene un ajuste de tipo `url`: mira [Los servidores propios de la persona](#own-servers)). Desde apiVersion 18 también puede estar vacío en un plugin que solo trae [`appThemes`](themes.md): no llega a ningún lado, y su tarjeta dice que no se conecta a internet. Desde apiVersion 20 también puede estar vacío en un plugin que solo abre puertas con [`provides`](protocol.md#provides-only), y en un [consumidor solo de pantalla](protocol.md#consumer-hosts): un `consumes` no vacío y `capabilities` exactamente `["screen"]` (su propio `kino.fetch` se rechaza entonces salvo que declare `fetchHosts: "any"` o un ajuste `url`; las imágenes de direcciones públicas (https, y http donde `kino.screen.httpImages`) no necesitan host; sin ningún ajuste, su tarjeta dice que no se conecta a internet). Nunca un relleno como `example.com`: `sdk/validate.mjs` avisa si lo hay. Cada una es un nombre DNS en minúsculas (`archive.org`), `*.` más un nombre DNS (`*.archive.org`) o (solo apiVersion 2) un objeto `{ "host": "…", "insecureHttp": true }` (abajo). Solo nombres de host: sin esquema, puerto ni ruta. Nada de `*` solo, nada de direcciones IP, nada de `localhost`, nada que termine en `.local`, `.lan`, `.internal`, `.localhost` o `.home.arpa`, y por lo menos un punto. **`*.x` cubre solo los subdominios, no `x` mismo**: si necesitas los dos, pon los dos. Los hosts que la persona aprueba después, uno por uno, mientras tu plugin corre ([Un host que se te olvidó](contract.md#forgotten-host)) no cuentan contra el manifiesto. |
| `capabilities` | Obligatorio. Un subconjunto de `search`, `home`, `browse`, `episodes`, `resolve`, `download`, `drm`, `channels`, `migrate`, `scopedSearch`, `meta`, `subtitles`, `tracking`, `segments`, `lyrics`, `playlists`, `externalResolve`, `nuvio` (apiVersion 11, con `nuvioRepos`), `syncProvider`, desde apiVersion 13 `socket`, `byteSource`, `storageLarge`, `catalog`, `qrScan`, `imageSource`, y desde apiVersion 14 `screen`, `library`, `playerPanelTab`, `playerControl`, `room`, `schedule`, `ai` y `shared`, y desde apiVersion 15 `identity`, `notifications` y `pluginStore`, y desde apiVersion 16 `coins`, y desde apiVersion 21 `files`, y desde apiVersion 22 [`progress`](progress.md) (declarativa, sin línea de consentimiento; puede ir sola o junto a cualquier otra capacidad y el plugin sigue siendo de ese tipo), y desde apiVersion 28 [`vault`](vault.md) (declarativa; **necesita `identity`** y se apoya en su consentimiento, sin línea propia), y desde apiVersion 31 `manage` (declarativa, línea de consentimiento en rojo: [`kino.manage`](kino-api.md#manage)), y desde apiVersion 32 `queue` (declarativa, solo junto a `resolve`; línea de consentimiento: «Podrá elegir qué suena después y añadir canciones a tu cola»; abre `kino.player.queue` y el export opcional `upNext`), y desde apiVersion 35 `homeWidget` (declarativa, sin línea de consentimiento; el export `widget()` alimenta el widget de inicio), y desde apiVersion 39 [`codec`](codec.md) (declarativa, puede ir sola; nombra una app de códec acompañante y los tipos MIME que decodifica; una línea de consentimiento dice que deja a Kino enviar audio a otra app; Kino 0.9.99), y desde apiVersion 23 [`playerSlot`](player-slot.md) (los exports `playerSlot` y `playerSlotAction` y el bloque [`slot`](#slot); puede ser la única capacidad del plugin; en la TV y, con apiVersion 38 y `slot.surfaces`, también en los reproductores del teléfono (Kino 0.9.99); línea de consentimiento en rojo solo con un elemento `fixed`), y desde apiVersion 44 [`aiProvider`](jobs-and-shared.md#ai-provider) (el export `aiAnswer`; puede ser la única capacidad; línea de consentimiento en rojo; Kino 1.2.0) y [`homeSections`](home-sections.md) (el export `homeSection`, con el campo [`homeSections`](home-sections.md#manifest); puede ser la única capacidad; sin línea de consentimiento; Kino 1.2.0). Debe incluir `resolve` y al menos uno de `search` o `home`, salvo en un [plugin de solo catálogo](contract.md#catalog-only) (`"catalogOnly": true`, Kino 0.9.54) y en un plugin que declara solo `subtitles`, `tracking`, `segments` y/o `syncProvider` (abajo); desde apiVersion 13 un plugin así también puede declarar `socket`, `storageLarge`, `catalog` y `qrScan` y seguir siendo de ese tipo (un proveedor de sincronización que habla por `kino.ws`, `["syncProvider", "socket"]`), mientras que esas cuatro solas, sin ninguna de las cuatro de arriba, siguen necesitando `resolve` y `search` o `home`. `search`, `home`, `browse`, `episodes` y `resolve` tienen que ser, cada una, una función exportada del archivo de entrada, o la instalación falla con "El plugin no carga: le falta ...". `download` y `drm` necesitan `apiVersion: 2` y son banderas declarativas — la app actúa sobre ellas, no tu código, así que no hay nada más que exportar; declarar una muestra su línea de consentimiento ("Puede descargar videos para verlos sin conexión" / "Reproduce video protegido (DRM)") y pide aprobación otra vez en una actualización que la agregue. `download` les da descargas sin conexión a tus títulos (mira [Descargas](#downloads)); `drm` le permite a un `Stream` llevar una licencia Widevine (mira [Un stream protegido con Widevine](cookbook.md#widevine)). `channels` necesita `apiVersion: 3` y los exports `liveCategories` y `liveChannels` (mira [Canales en la pestaña En vivo](live-channels.md#en-vivo-tab)). `migrate` necesita `apiVersion: 6` y el export `migrate`; declararla muestra "Revisar lo que tienes guardado (biblioteca, historial, favoritos) para pasarlo a este plugin" y pide aprobación otra vez en una actualización que la agregue (mira [Pasar lo guardado](migrate.md)). `scopedSearch` necesita `apiVersion: 6` y `search` (si no, se rechaza con "La capacidad \"scopedSearch\" necesita también \"search\""); no exporta nada propio: tu `search` recibe `within` cuando la persona busca dentro de un "Ver más" (mira [Buscar dentro de un "Ver más"](contract.md#scoped-search)). `meta` necesita `apiVersion: 6` y el export `meta`, sin línea de consentimiento (mira [Describir otros títulos](contract.md#meta)). `subtitles` necesita el export `subtitles`; `["subtitles"]` sola es un proveedor de subtítulos; un plugin que declara solo `subtitles`, `tracking` y/o `segments` (un proveedor de subtítulos, de seguimiento, de segmentos o una mezcla) también es una excepción a "`resolve` y `search` o `home`" (mira [Subtítulos para cualquier título](contract.md#subtitles)). `tracking` necesita `apiVersion: 7` y el export `track`; declararla muestra una línea en rojo con tus hosts ("Le contará a seenr.app qué ves y cuándo lo terminas") y pide aprobación otra vez en una actualización que la agregue, aunque Kino apruebe otras actualizaciones por su cuenta (mira [Contarle a un servicio de seguimiento qué ve la persona](contract.md#tracking)). `segments` necesita `apiVersion: 7` y el export `segments`; declararla muestra "Agrega el botón para saltar la intro y los créditos", no en rojo y sin aprobación propia (mira [Dónde están la intro y los créditos](contract.md#segments)). `playlists` necesita `apiVersion: 10`; a diferencia de las demás, ninguno de sus seis exports (`playlists`, `playlistItems`, `playlistCreate`, `playlistAddItem`, `playlistRemoveItem`, `playlistReorder`) es obligatorio — declara solo los que tu servicio soporta; sin línea de consentimiento propia; todavía ningún plugin instalado ni anunciado la usa, y Kino no la conecta a ninguna pantalla por ahora (mira [Playlists](contract.md#playlists)). `externalResolve` necesita `apiVersion: 11`, una bandera declarativa como `download` y `drm` (no hay nada que exportar): permite que una respuesta de `resolve()` (o una de las `alternatives` de un Stream) sea `{ external: { protocol, ref } }` en vez de una `url` reproducible, para que Kino le pase `ref` a una app resolutora instalada por separado; no agrega ninguna línea de consentimiento a tu hoja de instalación (el único consentimiento es por app, y se pide la primera vez que se necesita una; mira [Aplicaciones resolutoras externas](resolver.md) y [el contrato](contract.md#external-resolve)). `syncProvider` necesita `apiVersion: 12` (Kino 0.9.74) y los exports `syncPull` y `syncPush` (`syncStatus` es opcional); puede ser la única capacidad del plugin. El plugin pasa a ser el transporte de la sincronización entre los aparatos de la persona: Kino cifra la copia y le entrega al plugin un blob opaco en base64 para guardarlo y devolverlo byte por byte. Exige el bloque [`sync`](#sync) del manifiesto con `keySecret`. Declararla muestra una sola línea de consentimiento, siempre en rojo, "Sincronizará tus datos a través de su servicio: el plugin y su servicio podrán leerlos", y pide aprobación otra vez en una actualización que la agregue (nunca se aprueba sola). Mira [Proveedores de sincronización](sync-providers.md). Las seis de apiVersion 13 (Kino 0.9.74) no muestran línea de consentimiento ni piden aprobación propia: `socket` es declarativa y abre `kino.ws`, WebSockets solo a tus hosts declarados; `byteSource` necesita el export `read` y permite que un stream sea `{ source: "plugin", handle, size, mime }` ([Sockets y bytes del plugin](bytes.md)); `storageLarge` es declarativa y deja `kino.storage` en 16 MB, solo en el aparato; `catalog` es declarativa y abre `kino.catalog` ([Catálogo y almacenamiento grande](catalog.md)); `qrScan` es declarativa y abre `kino.qr.scan` ([Códigos QR](qr.md)); `imageSource` necesita el export `image` y permite que un `poster`, un `backdrop`, un `still` o la `image` del encabezado de una sección sea `{ source: "plugin", handle }` ([Imágenes del plugin](images.md)). Cada una por debajo de `"apiVersion": 13` se rechaza ("The \"catalog\" capability needs apiVersion 13"). Las ocho de apiVersion 14 (Kino 0.9.74): `screen` necesita los exports `screen` y `screenEvent` y el bloque [`screen`](#screen), puede ser la única capacidad del plugin y no muestra línea de consentimiento ([Pantallas](screens.md)); `library` (declarativa, puede ir sola) deja leer lo que la persona vio y guardó ([`kino.library`](rooms.md#library)); `playerPanelTab` necesita el export `panel` y `"panel": { "contributes": true }`, puede ir sola y agrega una pestaña al panel del reproductor del título de cualquier plugin ([Panel del reproductor](player-panel.md#contributed-tab)); `playerControl` (declarativa, nunca sola, necesita un `panel`) deja que tus acciones del reproductor pausen y muevan el video por su cuenta ([Control del reproductor](rooms.md#player-control)); `room` (declarativa, nunca sola) abre [`kino.room`](rooms.md#room), salas por internet alojadas en el aparato de la persona; `schedule` necesita el export `job` y el bloque [`jobs`](#jobs), nunca sola ([Trabajos en segundo plano](jobs-and-shared.md#jobs)); `ai` (declarativa, nunca sola) abre [`kino.ai.ask`](jobs-and-shared.md#ai); `shared` (declarativa, nunca sola) abre [`kino.shared`](jobs-and-shared.md#shared). `library`, `playerPanelTab`, `playerControl`, `room`, `schedule` y `ai` muestran cada una una línea de consentimiento en rojo y piden aprobación en la instalación y en la actualización que la agrega (nunca la aprueba Kino solo), y la persona puede apagarlas en tu pestaña de Ajustes; `shared` muestra una línea normal, no en rojo, y no espera aprobación. Un plugin que se queda en un `apiVersion` más bajo puede ofrecerlas con [`enhancements`](enhancements.md). Las tres de apiVersion 15 (Kino 0.9.77) no se ofrecen con `enhancements`: `identity` (declarativa, nunca sola) abre [`kino.identity.telegram`](identity.md), con una línea de consentimiento en rojo, y da el token firmado solo a las llaves de autor en las que Kino confía (`kinoIdentity.tokenAuthors`; cualquier otro autor recibe el seudónimo y la atestación desde Kino 0.9.88); `notifications` (declarativa, nunca sola) abre [`kino.notifications`](notifications.md), con una línea normal; `pluginStore` necesita el export `storeSync` (y `storeList` y `storeSearch` si la tienda es en vivo), puede ir sola y hace de tu plugin una fuente de plugins para la tienda de Kino, con una línea normal y, en una tienda en vivo, otra en rojo ([Tiendas de plugins](plugin-stores.md)). Las tres piden aprobación en la instalación y en la actualización que las agrega, y la persona puede apagar `identity` y `notifications` en tu pestaña de Ajustes. `coins` (apiVersion 16, Kino 0.9.78; declarativa, nunca sola y tampoco se ofrece con `enhancements`) abre [`kino.coins`](kino-api.md#coins), el saldo de kinos de la persona y regalar un kino, con una línea de consentimiento en rojo («Podrá ver tu saldo de kinos y regalar tus kinos»); pide aprobación igual y no tiene interruptor propio: la persona la revoca al desactivar o quitar tu plugin; desde Kino 1.1.0 los kinos están apagados y `kino.coins` responde `disabled` ([`kino.coins`](kino-api.md#coins)). `trailer` necesita `apiVersion: 40` (o `enhancements["40"]`) y el export `trailer`, sin línea de consentimiento: un tráiler para la página de tus títulos, Kino 1.0.0 ([Tráiler del título](trailer.md)). Desde apiVersion 20, un plugin cuyo único propósito es un [`provides`](#provides) no vacío puede no declarar ninguna capacidad (el campo puede faltar): mira [Un plugin que solo provee](protocol.md#provides-only). `provides` y `consumes` no son capacidades: un proveedor o un consumidor conserva las capacidades del tipo de plugin que es. |
| `settings` | Opcional. Lo que la persona llena en la pantalla "Configurar" de tu plugin: mira abajo. |
| `permissions` | Opcional. Una lista de nombres de la lista cerrada de `contract.json`. **La lista está vacía en esta versión**: cualquier nombre se rechaza con "permiso desconocido: …". Existe para que una versión futura pueda agregar permisos (cada uno visible en la pantalla de consentimiento) sin un `apiVersion` nuevo. |
| `color` | Opcional, `#RRGGBB`: el acento de la pestaña y los chips de tu plugin. Por defecto, un color neutro. |
| `icon` | Opcional, ruta relativa a un `.png` cuadrado de máximo 128 KB. Un ícono que falta o que pesa demasiado se omite sin que falle la instalación. |
| `screenshots` | <a id="screenshots"></a>Opcional, en cualquier `apiVersion` (Kino 1.3.0; un Kino anterior lo ignora): hasta 8 fotos de tu plugin para la tienda. Cada una es una ruta dentro del repositorio o una dirección `https` pública, en `.png`, `.jpg` o `.webp`. No cambia la firma ni exige subir de versión. Sin fotos, la tienda muestra carteles de títulos del tipo que trae tu plugin. Nunca rechaza el plugin: la tienda deja fuera lo que no le sirve. [Cómo se ve tu plugin en la tienda](listed.md#store-page). |
| `discoverable` | Opcional, `true` o `false` (por defecto `true`), en cualquier `apiVersion`. `false` deja el plugin por fuera de la búsqueda de la comunidad de Kino (mira [Hazte encontrar](publish.md#get-found)); la gente igual puede instalarlo escribiendo su dirección. Cualquier otro valor se rechaza con "El campo \"discoverable\" debe ser true o false". |
| `categories` | Opcional, en cualquier `apiVersion`: lo que ofrece tu plugin, para las categorías de la tienda de plugins de Kino. Una lista sin repetidos de `movies`, `series`, `anime`, `live`, `radio`, `subtitles`, `utilities`, `codecs`, `themes`, `games`, `adult` (`themes`: un plugin que ofrece [temas de la app](themes.md), listado en Temas; `games`: juegos, Kino 1.1.0; un plugin con una página [`screen.web`](games.md) se archiva siempre también en `games`, con o sin `categories`), o de un **tipo nuevo** tuyo (`manga`, `audio-books`): de 2 a 24 letras minúsculas, dígitos y guiones, empezando por una letra. Un tipo nuevo no pide cambiar Kino: su chip (el id con los guiones como espacios y la primera letra en mayúscula: "Manga", "Audio books") aparece solo mientras algún plugin listado lo lleve. Declara el tipo nuevo en la **entrada del catálogo** siempre que puedas: un Kino anterior a los tipos nuevos rechaza un manifiesto que lo nombra, mientras que en una entrada del catálogo simplemente descarta el id. Si está, reemplaza lo que Kino adivina por tus capacidades (`channels` es `live`, `episodes` es `series`, todo lo que lista y reproduce es `movies`); el chip de un plugin `adult` solo se ve mientras el código +18 de la persona está desbloqueado. Cualquier otro valor se rechaza con "The \"categories\" field must be a list without repeats of: movies, series, anime, live, radio, subtitles, utilities, codecs, themes, games, adult, or a new type (2 to 24 lowercase letters, digits and hyphens, starting with a letter)". No es lo mismo que el export `categories()` (mosaicos dentro de Categorías de Kino, mira [Sección, categorías y colores](section-theme.md)). |
| `catalogOnly` | Opcional, `true` o `false` (por defecto `false`), en cualquier `apiVersion`, desde Kino 0.9.54 (un Kino anterior lo ignora). `true` dice que el plugin lista y describe títulos pero no reproduce ninguno: `resolve` deja de ser obligatorio y Kino nunca lo llama; sus títulos van a "Buscar dónde verlo". Necesita una de `home`, `browse`, `search` o `meta`, y rechaza `download`, `drm`, `channels`, `streamHosts` y `"browser": true`. Para seguir instalándose en Kino 0.9.53 y anteriores, sigue declarando y exportando `resolve` (que falle con `not_found`) y `search` o `home`. Mira [Plugins de solo catálogo](contract.md#catalog-only). Cualquier otro valor se rechaza con "El campo \"catalogOnly\" debe ser true o false". |
| `resolveAhead` | <a id="resolve-ahead"></a>Opcional, `true` o `false` (por defecto `false`), en cualquier `apiVersion` (sin `apiVersion` propio; lo lee por primera vez Kino 0.9.88 y un Kino anterior lo ignora). `true` deja que Kino llame tu `resolve` para una película o un episodio antes de que la persona apriete reproducir, para que el video arranque antes. Kino lo hace solo cuando tu `resolve` no puede preguntarle nada a la persona: un `"fetchHosts": "any"` aprobado, video desde cualquier servidor (un `"streamHosts": "any"` aprobado o el permiso de video amplio), sin `externalResolve` y sin `browser`. Decláralo solo si un `resolve` que nadie reproduce no tiene ningún efecto que la persona note; si no, déjalo afuera y exporta [`prepare`](contract.md#prepare). Nunca rechaza el plugin: cualquier otro valor se ignora (con registro, y `sdk/validate.mjs` avisa), y también un `true` al lado de `catalogOnly` o `browser`. Mira [Dejar listo un título](contract.md#resolve-ahead). |
| `shareCatalog` | <a id="share-catalog"></a>Opcional, `true` o `false` (por defecto `true`), en cualquier `apiVersion` (sin `apiVersion` propio; lo lee por primera vez Kino 0.9.94 y un Kino anterior lo ignora). `false` saca a tu plugin de los datos anónimos de catálogo que Kino comparte de los plugins que usan el resolutor: mira [Qué comparte Kino para el catálogo](diagnostics.md#share-catalog). Cualquier otro valor rechaza el plugin («The "shareCatalog" field must be true or false»). |
| `catalogLarge` | <a id="catalog-large"></a>Opcional, `true` o `false` (por defecto `false`), solo junto a la capacidad `catalog` (así que `apiVersion` 13 o más; sin `apiVersion` propio; lo lee por primera vez Kino 0.9.94 y un Kino anterior lo ignora). `true` sube `kino.catalog` a 1.000.000 de ítems y 512 MiB, con una guarda de espacio libre: mira [Un catálogo grande](catalog.md#catalog-large). Sin `catalog` se rechaza con «The "catalogLarge" field needs the "catalog" capability»; cualquier otro valor, con «The "catalogLarge" field must be true or false». Sin línea de consentimiento. |
| `bundles` | <a id="bundles"></a>Opcional, `apiVersion` 31 (Kino 0.9.93): una lista de máximo 3 textos `owner/name` de GitHub sin más (hasta 100 caracteres cada uno), plugins que se instalan junto con este en su misma hoja de consentimiento («También instala <nombre>, de <dueño>, con estos permisos:», o «…, del mismo autor, …» si el dueño es el tuyo, seguido de los servidores a los que se conecta y sus propias líneas). Plugins de **cualquier dueño** de GitHub, en la primera instalación y también en cada actualización: se ofrece cada repositorio que todavía no esté instalado (uno que la persona quitó se vuelve a ofrecer; nunca uno que ya tiene). Una actualización que Kino haría en silencio pide consentimiento con esa hoja mientras falte un incluido, y nunca se instala uno sin que la persona lo vea; uno que no se puede leer queda fuera y la instalación principal sigue. Cada uno se registra y sincroniza como una instalación propia de la persona. Una lista mal formada se rechaza con «The "bundles" field must be a list of at most 3 plain GitHub owner/name repositories», y por debajo de apiVersion 31 con «The "bundles" field needs apiVersion 31». |
| `bundleVersions` | <a id="bundleversions"></a>Opcional, `apiVersion` 31, junto a [`bundles`](#bundles): `{ "owner/name": "1.2.3" }`, la versión mínima `MAJOR.MINOR.PATCH` de un plugin incluido. Cada clave debe estar en `bundles` (si no, se ignora). Un incluido ya instalado con una versión menor se actualiza en la misma hoja («También actualiza <nombre> a la versión <v>»). Una actualización silenciosa tuya aplica primero la del incluido si no pide nada, y si la pide, tu plugin pide consentimiento. Un incluido cuya versión publicada sigue por debajo de la mínima no bloquea tu instalación. Es un campo aparte a propósito: un Kino anterior (antes de 0.9.99) lo ignora en vez de rechazar el manifiesto. Ejemplo: `"bundles": ["kinotvapp/kino-plugin-resolver"], "bundleVersions": { "kinotvapp/kino-plugin-resolver": "1.2.0" }`. |
| `setup` | <a id="setup"></a>Opcional, `apiVersion` 30 (Kino 0.9.91; también dentro de `enhancements["30"]`): `{ "route"?, "inputs"? }` para un plugin que necesita un trabajo único antes de servir (bajar un catálogo, por ejemplo). `route` (necesita la capacidad `screen`) es la ruta de pantalla que muestra la configuración; sin ella Kino muestra su propia hoja. `inputs` es una lista permitida sobre tus PROPIOS ajustes que otro plugin puede fijar: cada clave debe ser un ajuste `select`, `toggle` o `text` existente (nunca `password`), con su `type` y, en un `select`, `options` que sean un subconjunto de las del ajuste. Declararlo exige los exports `setupStatus()` (responde `{ ready, label?, progress? }`, barato, 10 s) y `setupRun({ inputs?, step })` (hace un trozo acotado, 20 s, y responde `{ done, progress?, label? }`; Kino sigue llamando con `step` 0, 1, 2... hasta `done`); guarda tu avance en `kino.storage`. Otro plugin lo dispara con [`kino.plugins.setup`](protocol.md#setup). |
| `recommends` | <a id="recommends"></a>Opcional (Kino 0.9.81), con cualquier `apiVersion` (un Kino anterior lo ignora; no tiene `apiVersion` propio): una lista de máximo 8 textos `owner/name` de GitHub sin más, los plugins con los que el tuyo funciona mejor (sin URL, sin subcarpeta, sin `@ref`, de máximo 100 caracteres cada uno; se conservan las mayúsculas que escribiste y un repetido, sin importar mayúsculas, se junta). Cualquier otra cosa se rechaza: `The "recommends" field must be a list of at most 8 plain GitHub owner/name repositories`. Tus `screen` y `screenEvent` reciben `installed`, `{ "<repo tal como lo escribiste>": true \| false }` solo para estas entradas, para ofrecer un botón [`go.installPlugin`](screen-forms.md#go-install-plugin) por cada uno que falte: mira [Plugins recomendados e `installed`](screen-forms.md#recommends-installed). Un consumidor del protocolo también nombra aquí a su proveedor ([la puerta de instalación](protocol.md#install-gate)). |
| `creator` | Opcional, en cualquier `apiVersion` (Kino no lo lee; no tiene `apiVersion` propio). Tu usuario de Kino Social (de 3 a 20 caracteres: letras, dígitos y `_`), p. ej. `"lordmacu"`. Solo viaja en el `kino-plugin.json` publicado para que el índice de plugins de la comunidad de Kino Social asocie el plugin a tu perfil allí. Si lo omites, el plugin simplemente no aparece en ningún perfil de Kino Social. Un valor que no tenga esa forma se ignora. |
| `provides` | <a id="provides"></a>Opcional, `apiVersion` 20 (Kino 0.9.81; también dentro de `enhancements["20"]`, que conserva tu `apiVersion`): las puertas que este plugin abre a otros plugins, `{ "<puerta>": { "summary", "calls", "streams", "types" } }`: máximo 4 puertas, cada una con un `summary` de máximo 120 caracteres, máximo 16 llamadas y 8 flujos, que responden tus exportaciones `proto_<puerta>_<llamada>(arg)` y `proto_<puerta>_<flujo>(cursor)`. Kino revisa cada petición y cada respuesta contra los tipos declarados. Un bloque mal formado rechaza el manifiesto con un mensaje que nombra la puerta y el campo; un bloque en el nivel principal por debajo de `apiVersion` 20 se rechaza con `The "provides" block needs apiVersion 20`. Un plugin que solo tiene `provides` no necesita capacidades y puede tener `"hosts": []`. Mira [Protocolo entre plugins](protocol.md#provides). |
| `consumes` | <a id="consumes"></a>Opcional, `apiVersion` 20 (Kino 0.9.81; también dentro de `enhancements["20"]`): las puertas de otros plugins que este usa, `{ "<alias>": { "repo", "door", "calls", "streams" } }`: máximo 8 entradas; `repo` el `owner/name` de GitHub del proveedor, sin más (un fork no lo reemplaza), o bien `author` (apiVersion 31: todos los plugins de ese dueño) o `role: "resolver"` (apiVersion 34: el resolutor instalado; mira [`author`](protocol.md#author) y [`resolver`](protocol.md#resolver)), `door` su puerta, `calls` (máximo 16) y `streams` (máximo 8) los nombres que usas. Tu código llama `await kino.plugins.call("<alias>", "<llamada>", arg)`; la hoja de consentimiento muestra «Usa datos de &lt;proveedor&gt; (&lt;resumen de la puerta&gt;)». Acompáñalo de `recommends` y `go.installPlugin` para invitar a la persona a instalar al proveedor. Mira [Protocolo entre plugins](protocol.md#consumes). |
| `openFrom` | <a id="open-from"></a>Opcional, `apiVersion` 20 (Kino 0.9.84; también dentro de `enhancements["20"]`): `{ "routes": ["detail", …] }`, los nombres de las rutas de tu propia pantalla que las tarjetas de otros plugins pueden abrir con [`go.plugin`](share.md#go-plugin). Necesita la capacidad `screen`. De 1 a 16 nombres distintos, cada uno de 1 a 64 letras, dígitos o `. _ ~ -` (los mismos que acepta la `route` de `go.screen`). Dice qué se puede abrir, no cómo: tú decides después, en tu pantalla, cómo llega cada ruta a su contenido. Una tarjeta cuya ruta no listas cae en una búsqueda. Una lista mala rechaza el manifiesto con un mensaje que nombra `openFrom.routes`. Mira [Compartir](share.md#open-from). |
| `visualBrowser` | <a id="visual-browser"></a>Opcional, `true` o `false` (por defecto `false`), `apiVersion` 20 (Kino 0.9.81; también dentro de `enhancements["20"]`, que conserva tu `apiVersion`); por debajo la clave se ignora y cualquier otro valor se rechaza (`The "visualBrowser" field must be true or false`). `true` deja que el plugin abra `kino.visualBrowser.open`, una ventana web que la persona maneja sobre los `hosts` del propio plugin (o sobre cualquier host público https cuando su `"fetchHosts": "any"` está aprobado, desde Kino 0.9.96). No es una capability: en la instalación solo se aprueba una línea de consentimiento sencilla, y Kino pregunta en su propia hoja en cada apertura. Mira [Una ventana de navegador que la persona maneja](visual-browser.md). |
| `browser` | Opcional, `true`, `false` o `"pages"`, desde `apiVersion` 6; por debajo se ignora. `true` deja que el plugin abra páginas en una vista web oculta en el aparato con `kino.browser.capture` (en `resolve`), en rojo como "Puede abrir páginas web ocultas para encontrar el video"; `"pages"` agrega `kino.browser.page`, como "Puede abrir páginas web ocultas para mostrar contenido y encontrar el video". Una actualización que lo agrega, o que pasa de `true` a `"pages"`, espera aprobación de nuevo; el `resolve` de un plugin aprobado tiene 75 s. Mira [Navegador oculto](browser.md). Cualquier otro valor se rechaza con "El campo \"browser\" debe ser true, false o \"pages\"". |
| `externalResolver` | <a id="external-resolver"></a>Opcional, desde `apiVersion` 11, y solo con la capacidad `externalResolve` (si no, se rechaza el manifiesto: `The "externalResolver" field needs the "externalResolve" capability`): `{ "package": "com.example.resolver", "apk"?: { "url": "https://github.com/<owner>/<repo>/releases/download/<tag>/<file>.apk", "sha256": "<64 caracteres hex>", "label"?: "..." }, "fdroid"?: true, "downloader"?: { "code": "<3 a 10 dígitos>" } }`. `package` es la única app resolutora a la que este plugin quiere que se le pasen sus respuestas `external`; con él puesto no se le pregunta a ninguna otra app, aunque otra declare el protocolo (el `external.resolver` de un stream lo pasa por encima). `apk`, `fdroid` y `downloader` son opcionales e independientes: formas de conseguir esa app cuando no está instalada; `apk` es dónde puede Kino ofrecer descargarla. Solo se acepta un archivo de un release de GitHub (`https://github.com/<owner>/<repo>/releases/download/<tag>/<file>`) o un archivo de archive.org (`https://archive.org/download/<item>/<file>`) (https, sin query), de 300 MB como máximo, y el archivo descargado debe tener exactamente ese `sha256` o no se ofrece nada; `label` es el nombre de la app para la persona (40 caracteres como máximo). `fdroid: true` dice que el mismo `package` está en F-Droid (Kino abre F-Droid para exactamente ese paquete; solo se acepta `true`). `downloader.code` es un código de Downloader (la app para instalar en la TV) de 3 a 10 dígitos que Kino solo muestra. Cualquier cosa mal formada rechaza el manifiesto (`The "externalResolver" field must be an object with a "package" (an Android package name) and, optionally, an "apk" with a GitHub release "url" ... and a 64-character hex "sha256"; "fdroid" may only be true and "downloader" an object with a "code" of 3 to 10 digits`). Un Kino más viejo ignora el campo. Mira [Aplicaciones resolutoras externas](resolver.md). |
| `sync` | <a id="sync"></a>Desde `apiVersion` 12 (Kino 0.9.74), **obligatorio** con la capacidad `syncProvider` y solo con ella (si no, se rechaza el manifiesto: `The "sync" field needs the "syncProvider" capability`; un proveedor sin él o sin `keySecret`: `The "syncProvider" capability needs a "sync" field whose "keySecret" is the key of one of the plugin's own "password" settings`): `{ "mode"?: "poll" \| "realtime", "pullEveryMs"?: 600000, "pushDebounceMs"?: 300000, "maxBlobBytes"?: 4194304, "keySecret": "<clave de un ajuste>", "provision": ["<clave de un ajuste>", ...] }`. `mode` es `poll` por defecto (Kino trae la copia cuando pasa al frente y cada `pullEveryMs`, y la envía `pushDebounceMs` después de un cambio); `realtime` le permite al proveedor llamar a [`kino.sync.remoteChanged()`](kino-api.md#sync) cuando se entera de que la copia remota cambió. Los tiempos son milisegundos enteros positivos que Kino sube a sus propios mínimos. `maxBlobBytes` es el blob más grande que acepta el proveedor (por defecto y como máximo 4194304, 4 MiB); también fija cuánto pueden medir las peticiones, respuestas y resultados de `kino.fetch` dentro de `syncPull`/`syncPush` (ceil(maxBlobBytes × 4/3) + 64 KB). `keySecret` nombra uno de tus ajustes `password` (sin `default`): Kino deriva la llave de sincronización de su valor en cada aparato, así que la llave nunca viaja, y el plugin y su servicio **sí** pueden leer los datos sincronizados (línea de consentimiento en rojo). `provision` lista hasta 8 de tus ajustes con valor (secretos o no) que "Enviar configuración" le pasa a un segundo aparato; tiene que incluir `keySecret`, y desde apiVersion 13 puede nombrar una contraseña con `"sync": false` como secreto de un solo uso (nunca como `keySecret`), nunca un texto con `"sync": false`. Desde apiVersion 13, `"generateKey": true` hace que Kino cree él mismo el valor de `keySecret` (32 bytes aleatorios en hexadecimal) mientras está vacío ([Una llave que crea Kino](sync-providers.md#generate-key)); cualquier cosa que no sea un booleano se rechaza. Todas las reglas, mensajes y compromisos: [Proveedores de sincronización](sync-providers.md#sync-block). Un Kino más viejo ignora el campo. |
| `screen` | <a id="screen"></a>Desde `apiVersion` 14 (Kino 0.9.74), obligatorio con la capacidad `screen`: la entrada del menú y las opciones de la pantalla completa del plugin, `{ "label": "Noticias", "labelEn": "News", "icon": "list", "menuOpens": "screen" }`. Cada campo y cada regla: [El bloque `screen` del manifiesto](screens.md#manifest). |
| `jobs` | <a id="jobs"></a>Desde `apiVersion` 14 (Kino 0.9.74), obligatorio con la capacidad `schedule` y rechazado sin ella: de 1 a 3 trabajos en segundo plano, cada uno `{ "id": "refresh", "label": { "es": "Actualizar noticias", "en": "Refresh news" }, "everyMin": 60, "everyOptions": [15, 30, 60, 180, 720, 1440] }`, con `runOn` opcional (`"any"` o `"preferPhone"`) y `perProfile` (apiVersion 17, `true` o `false`, siempre con `runOn: "any"`): una ejecución por perfil del aparato que tiene tu plugin activado. Cada campo y cada regla: [Trabajos en segundo plano](jobs-and-shared.md#jobs). |
| `slot` | <a id="slot"></a>Desde `apiVersion` 23 (Kino 0.9.83), con la capacidad `playerSlot` (cada una necesita a la otra): `{ "elements": [ { "id", "kind", "mode" } ] }`, de 1 a 3 elementos; `id` cumple `^[a-z][a-z0-9_-]{0,23}$` y es único; `kind` es `text`, `icon`, `image` o `button`; `mode` es `overlay` (sale con los controles) o `fixed` (siempre a la vista; una línea de consentimiento en rojo). Opcional, `"surfaces": ["tv", "phone", "music"]` (apiVersion 38, Kino 0.9.99): dónde se dibuja; sin él, solo la TV. Hasta tres elementos pequeños en la esquina superior derecha del reproductor de la TV: mira [El hueco del reproductor](player-slot.md). |
| `codec` | <a id="codec"></a>`apiVersion` 39 (Kino 0.9.99), con la capacidad `codec` (cada una necesita a la otra): `{ "package", "mimeTypes", "apk"?, "fdroid"?, "downloader"?, "signer"? }`, la app acompañante que decodifica esos tipos MIME. No se usa con `desktop`. Cada campo, lo que ve la persona y cuándo usa Kino la app: [Plugins de códec](codec.md). |
| `pluginStore` | <a id="plugin-store"></a>Desde `apiVersion` 15 (Kino 0.9.77), opcional y solo con la capacidad `pluginStore` (sin ella se rechaza): `{ "mode"?: "local" \| "live", "name"?: 1 a 60 caracteres }`. `mode` es `"local"` por defecto; `name` es cómo sale la tienda en el filtro y en las tarjetas (por defecto, el `name` del plugin). Ver [Tiendas de plugins](plugin-stores.md#manifest). Desde Kino 1.3.0, `"github": true` dice que la tienda sabe [buscar directo en GitHub](plugin-stores.md#github). |
| `devices` | Opcional, `apiVersion` 42 (Kino 1.1.0; también dentro de `enhancements["42"]`; por debajo se ignora): las plataformas para las que es tu plugin, cualquiera de `"phone"`, `"tv"` y `"desktop"` sin repetir, por ejemplo `["tv"]` o `["phone", "desktop"]`. Sin la clave, todas las plataformas. Una lista vacía o un valor desconocido rechazan el manifiesto (`The "devices" field must be a list of different devices: "phone", "tv", "desktop"`). Mira [Elegir plataformas](#devices). |
| `homeSections` | <a id="home-sections"></a>Opcional, desde `apiVersion` 44 o en `enhancements["44"]` (Kino 1.2.0; por debajo se ignora). Va con la capacidad `homeSections`: cada una necesita a la otra. De 1 a 8 `{ "id", "title", "titleEn"?, "icon"?, "tabs", "kind"?, "header"?, "theme"? }`. Sin línea de consentimiento. [Secciones y portadas del Inicio](home-sections.md#manifest). |
| `trailerByIds` | <a id="trailerbyids"></a>Opcional, con cualquier `apiVersion` (Kino 1.2.0; un Kino anterior lo ignora): `"imdb"`, `"tmdb"` o ambos, los ids con los que tu `trailer` también responde por títulos que listaron **otros plugins**. Solo cuenta con la capacidad `trailer`. Sin línea de consentimiento. [Tráiler del título](trailer.md#by-ids). |
| `enhancements` | <a id="enhancements"></a>Opcional, lo lee Kino 0.9.74 (apiVersion 14) con cualquier `apiVersion`; un Kino anterior lo ignora como cualquier clave que no conoce. Funciones de un `apiVersion` más nuevo **sin subir el tuyo**: `"apiVersion": 8, "enhancements": { "14": { "capabilities": ["screen", "library"], "screen": { "label": "Inicio" } } }`. Un bloque que no cumple las reglas se descarta y se registra, nunca rechaza tu plugin. Desde Kino 0.9.81 un bloque también puede llevar `provides` y `consumes` (`"enhancements": { "20": { "provides": { … } } }`): el [protocolo entre plugins](protocol.md#versions) en un plugin que se queda en un `apiVersion` más bajo. Desde Kino 0.9.88 un bloque vacío `"27": {}` sube tu apiVersion efectivo a 27, lo que enciende [`clockLive`](live-channels.md#clock-live-older) en tus streams en vivo; tu código lee ese número en [`kino.pluginApiVersion`](kino-api.md#plugin-api-version). Todo: [Pantallas sin subir tu apiVersion](enhancements.md). |
| `debug` | Opcional, `true` o `false` (por defecto `false`), desde `apiVersion` 6; por debajo se ignora. Desde Kino 0.9.50 todo plugin instalado tiene un interruptor "Modo debug" en su pestaña de Ajustes (errores en pantalla y un "Registro" que la persona puede copiar o compartirte); este campo solo lo deja **encendido de entrada**. Sin él arranca apagado y cada persona lo enciende cuando quiere mandarte un reporte. Cuando la persona lo toca, manda su decisión (`validate.mjs` te dice qué significa `true`). Mira [Registro y telemetría](diagnostics.md#debug). Cualquier otro valor se rechaza con "El campo \"debug\" debe ser true o false". |
| `telemetry` | Opcional, `true`, `false` o `"verbose"` (por defecto `false`), desde `apiVersion` 6; por debajo se ignora. Pide compartir las líneas de diagnóstico de tu plugin con el registro de errores de Kino cuando una llamada falla, venga de donde venga el plugin, y enciende `kino.log.report`. Se muestra en la hoja de consentimiento y una actualización que lo declara por primera vez espera su aprobación. Hasta Kino 0.9.53 las líneas de todo plugin que lo declara se envían siempre, sin interruptor; desde Kino 0.9.54 la pestaña de tu plugin en Ajustes tiene un interruptor "Enviar registros de errores y de reproducción", encendido por defecto, y la línea de consentimiento dice "Comparte con Kino registros de errores y datos técnicos de algunas reproducciones para corregir fallas" (`true` también envía una pequeña muestra de reproducciones que salieron bien). Mira [Registro y telemetría](diagnostics.md#telemetry). Cualquier otro valor se rechaza con "El campo \"telemetry\" debe ser true, false o \"verbose\"". |
| `section` | Opcional, `{ "label": "…" }` (de 1 a 20 caracteres), desde `apiVersion` 6; por debajo se ignora. Le da a tu plugin su propia sección y exige el export `section`: mira [Sección, categorías y colores](section-theme.md). Desde `apiVersion` 9 (Kino 0.9.55) puede llevar también `"labelEn"` (de 1 a 20 caracteres): el nombre de la sección cuando la app está en inglés; `label` sigue siendo el texto en español y el de respaldo. Por debajo de 9 se ignora sin revisarlo. Uno vacío, de más de 20 o que no sea texto se rechaza con "El campo \"section.labelEn\" debe tener entre 1 y 20 caracteres". Mira [Textos en inglés](settings-form.md#english). |
| `theme` | Opcional, un objeto, desde `apiVersion` 6; por debajo se ignora. Hasta cinco colores `#RRGGBB`: `accent`, `onAccent`, `background`, `surface`, `highlight`; cualquier otra clave se rechaza con "El campo \"theme\" tiene un color desconocido". El manifiesto solo revisa el formato; las protecciones de lectura corren cuando Kino usa los colores ([Tus colores](section-theme.md#theme)). |
| `appThemes` | <a id="app-themes"></a>Opcional, una lista, desde `apiVersion` 18 (Kino 0.9.81); por debajo se ignora y no se ofrece por `enhancements`. De 1 a 8 temas para toda la app, declarados como datos (sin código, sin red, sin capacidades), cada uno `{ "id", "name": { "es", "en" }, "colors", "background", "shape", "typography", "elevation", "motion", "player", "tv", "phone", "adjustable", "pluginColors", "price", "experience", "logo" }`. Un error de formato (un campo o token desconocido, un tipo equivocado, un `id` inválido o repetido) rechaza el manifiesto; un valor fuera de su rango se descarta con una advertencia y queda el de Kino. Un plugin que solo trae `appThemes` no necesita capacidades y puede tener `"hosts": []`; ponle `"categories": ["themes"]`. Cada token, rango y protección, el precio en kinos, la experiencia sugerida, el logo vectorial y `go.useTheme`: [Temas de la app](themes.md). No es lo mismo que `theme` de arriba, que solo colorea tus propias páginas. Desde `apiVersion` 26 un tema también puede pintar (`surfaces`, `style.gloss`, `layout`, `assets`, `background.image`, `typography.fontFamily`, `shape.heroRadius`, `shape.railItemRadius`): ver [Superficies pintadas, capas y archivos](themes.md#level2). |
| `panel` | <span id="panel"></span>Opcional, `{ "label", "labelEn?", "icon?" \| "iconFile?" }`, desde `apiVersion` 9 (Kino 0.9.55); por debajo se ignora. Un botón en el reproductor, junto al de subtítulos, mientras suena un título de tu plugin, que abre tu propio panel. `label` de 1 a 24 caracteres; `icon` uno de 16 nombres (`tune` por defecto) o `iconFile`, un PNG de 96×96 con alfa de máximo 24 KB, nunca los dos. Exige el export `panel`; `panelAction` y `playerEvent` son opcionales. Mira [El panel del reproductor](player-panel.md#manifest). |
| `settingsLayout` | Opcional, una lista de filas, columnas y tarjetas con `{ "setting": "<clave>" }`, desde `apiVersion` 9; por debajo se ignora. Acomoda los ajustes que ya declaraste sin quitar ninguno (los que no nombres van al final). Mira [`settingsLayout`](player-panel.md#settings-layout). |
| `fetchHosts` | Opcional, solo `"any"`. Deja que tu `kino.fetch` llegue a **cualquier host público, solo por `https` en el puerto 443**, para scrapers cuyos sitios o redirecciones de extractores cambian de dominio. En un plugin escrito a mano Kino lo respeta **desde `apiVersion` 9 (Kino 0.9.55)**, después de que la persona lo aprueba en rojo ("Puede conectarse a cualquier servidor público de internet (solo https, nunca tu red local)"); `kino.fetchAnyHost` es `true` cuando está activo. Con un cupo de peticiones y sin tocar tus `hosts` declarados. Por debajo de apiVersion 9 solo lo respeta en los manifiestos que arma al convertir un [scraper de Nuvio](nuvio.md); en tu plugin se ignora (tu `kino.fetch` sigue limitado a tus `hosts`) y `sdk/validate.mjs` avisa "fetchHosts only takes effect on plugins converted from Nuvio or, on one written by hand, from apiVersion 9 (Kino 0.9.55); in your plugin it is ignored". Mira [Conectarse a cualquier servidor](#fetch-hosts). Desde `apiVersion: 4` su único valor es `"any"`; cualquier otro se rechaza con `The "fetchHosts" field only takes "any"`. Por debajo de apiVersion 4 se ignora. |
| `nuvioRepos` | <span id="nuvio-repos"></span>Opcional, desde `apiVersion` 11 (Kino 0.9.71); por debajo se ignora. De 1 a 4 repositorios de Nuvio, cada uno `owner/repo` de GitHub o la dirección https de su `manifest.json`. Va junto con la capacidad `nuvio` (cada una exige a la otra) y fija los repositorios que `kino.nuvio` puede usar: cualquier otro se rechaza con `not_allowed`. La capacidad es declarativa y la persona la aprueba al instalar. Mira [Plugins que usan scrapers de Nuvio](nuvio-plugins.md). |
| `description`, `author`, `homepage` | Textos opcionales. Se les quitan los espacios de los extremos y se cortan a 300, 60 y 200 caracteres. Kino muestra el nombre, el autor, la versión y la descripción cuando le pregunta a la persona si quiere instalar. |
| `support` | Opcional. El correo del autor, una sola dirección (`nombre@ejemplo.com`). Con él, la hoja de acciones del plugin ofrece **Reportar un problema**: abre la app de correo de la persona con un mensaje para esa dirección, con el registro limpio del plugin y los datos del aparato en el cuerpo. La persona lo lee y lo edita antes de enviarlo; Kino no envía nada y no tiene servidor. Solo en el teléfono (la TV no tiene correo). Una dirección inválida se ignora: el manifiesto sigue siendo válido y el plugin no ofrece **Reportar un problema**. Para Kino 0.9.58 o más nueva; las anteriores ignoran el campo. |

Las demás claves se ignoran. `hosts` cumple tres funciones: es lo que la persona aprueba, es el
único conjunto de sitios a los que llega `kino.fetch`, y es el conjunto en el que deben estar las
URL de un `Stream`: el video, sus subtítulos, sus `audioTracks` y la `licenseUrl` de un bloque
`drm` (además del servidor propio de la persona).

Hay un campo más, `liveStreamHosts`, que solo se lee con `"apiVersion": 3` y solo en plugins con la
capacidad `channels`: mira [Canales desde cualquier servidor](live-channels.md#live-stream-hosts).
Los ítems en vivo (apiVersion 2) y la pestaña En vivo (apiVersion 3) tienen su propia página,
[Canales en vivo](live-channels.md).

## Elegir plataformas (`devices`, apiVersion 42) { #devices }

!!! note "Disponible desde Kino 1.1.0"
    `devices` es de `apiVersion` 42 y llega con Kino 1.1.0. Si tu plugin conserva un `apiVersion` más bajo, ponlo en
    `"enhancements": { "42": { "devices": [...] } }`: un Kino anterior a 42 lo ignora y muestra el plugin en todas partes.

Cualquier plugin (una fuente, una pantalla, un juego, una tienda) puede decir para qué plataformas es:

```json
"devices": ["tv"]
```

Los valores son `"phone"`, `"tv"` y `"desktop"`, en cualquier combinación sin repetir: los mismos nombres que toma el `devices`
de un nodo de pantalla. `phone` y `tv` son la división propia de la app Android (lo que dice `kino.device`); `desktop` es la
versión de escritorio. Sin la clave, el plugin es para todas las plataformas, como siempre. Una lista vacía o un valor
desconocido rechazan el manifiesto.

En una plataforma que la lista deja fuera, Kino:

- **lo oculta de todas las listas de la tienda** (Recomendados por Kino, Populares, las categorías) y de su búsqueda. La entrada de una
  tienda puede llevar la misma pista `devices`; Kino Plugins la copia de tu manifiesto ([Tiendas de plugins](plugin-stores.md#entry));
- **rechaza una primera instalación** (por dirección, URL, archivo `.kinoplugin` o [`go.installPlugin`](screen-forms.md#go-install-plugin))
  con un mensaje armado con la lista: «Este plugin es solo para TV», «Este plugin es solo para celular y computador»;
- **lo salta como [`bundles`](#bundles) de otro plugin** (nunca es un error: la hoja dice que no se instaló aquí);
- **mantiene sincronizada** la copia instalada en los otros aparatos de la persona como «No disponible en este aparato»: nunca
  la instala aquí y nunca la quita de los otros aparatos (las copias de seguridad siguen la misma regla);
- **deja instalada pero oculta** una copia cuya actualización achicó `devices`: sin pantalla, fila del Home, hueco del
  reproductor, panel, widget, trabajo ni aviso, y su tarjeta en Plugins dice «No disponible en este aparato». Una
  actualización que amplía la lista la vuelve a mostrar. Cambiar `devices` no pide consentimiento nuevo.

Un plugin del que otros dependen (un proveedor de puertas [`provides`](#provides), un resolutor) tiene en cuenta las
plataformas de sus consumidores: achicar su `devices` deja a cada consumidor con `provider_missing` en las plataformas que
quedaron fuera.

### Con un `apiVersion` más bajo { #devices-enhancements }

```json
{
  "id": "mi-canal-tv",
  "name": "Mi canal de TV",
  "version": "1.0.0",
  "apiVersion": 14,
  "entry": "plugin.js",
  "hosts": ["example.org"],
  "capabilities": ["home", "resolve", "channels"],
  "enhancements": { "42": { "devices": ["tv"] } }
}
```

`devices` dentro de un bloque de `enhancements` con clave menor que `42` descarta ese bloque entero (un Kino de esa clave lo
ignoraría). `node sdk/validate.mjs` avisa cuando `devices` está en el nivel de arriba de un manifiesto por debajo de
apiVersion 42, y `node sdk/init.mjs <carpeta> --devices tv,phone` lo escribe por ti al crear un plugin.

## Rutas en `entry` e `icon`: sin `./` al principio { #entry-dot-slash }

!!! danger "Escribe plugin.js, nunca ./plugin.js"
    `entry` e `icon` son rutas relativas al manifiesto. **Kino 0.9.45 y anteriores rechazan un `./`
    al principio**: la instalación falla con `El campo "entry" debe ser una ruta relativa a un
    archivo .js` (o lo mismo para `"icon"`), y en la app solo parece que el plugin "no se instala".
    Un plugin generado con IA escribió `"./plugin.js"` y falló en unas 35 instalaciones. Kino 0.9.46
    y posteriores aceptan un `./` al principio y lo quitan, pero todavía hay gente con versiones
    más viejas, así que escribe siempre `"plugin.js"` e `"icon.png"`, sin `./` (una carpeta sí vale:
    `"src/plugin.js"`). El `validate.mjs` del kit lo rechaza con: `Quita el "./" del campo "entry"
    (por ejemplo "plugin.js"): Kino 0.9.45 y anteriores no instalan el plugin con "./"`.

## Reproducir desde cualquier servidor (`streamHosts`, apiVersion 4) { #stream-hosts }

Algunas fuentes sirven el video desde CDNs cuyos dominios no puedes listar (cambian, o están en TLDs
sueltos, que una entrada `*.xyz` nunca cubre). Con `"apiVersion": 4` un plugin puede agregar:

```json
"apiVersion": 4,
"streamHosts": "any"
```

`"any"` es el único valor y no hace falta ninguna capacidad; un manifiesto más viejo ignora el campo.
Deja que **lo que el plugin reproduce** esté en **cualquier host público**, por `http` o `https`:

- una película o un episodio: exactamente la regla del
  [permiso amplio de video](contract.md#broad-video) -- la misma regla, pedida por ti de entrada en
  vez de concedida por la persona. En el reproductor, la `url` que devuelve `resolve`, todo lo que
  nombra su manifiesto, cada salto de redirección **y** los `subtitles` y `audioTracks` que
  devuelves pueden estar en cualquier host público, y nunca se pregunta por un host de video. Una
  [descarga](#downloads) de esa película o episodio sigue la misma regla;
- un canal en vivo: la regla de [`liveStreamHosts: "any"`](live-channels.md#live-stream-hosts) (el
  stream, su manifiesto y sus redirecciones; tus `subtitles` y `audioTracks` siguen en tus `hosts`).

No cambia nada más: `kino.fetch` (y por tanto todo [secreto sellado](#secrets)), las imágenes y los
servidores de licencia DRM siguen en los `hosts` que declaraste, y las direcciones locales o privadas
(y los nombres públicos que resuelven dentro de la red de la casa) siguen rechazadas. La pantalla de
consentimiento lo muestra en rojo ("Puede reproducir video desde cualquier servidor que indique"), y
una actualización que lo agrega espera a que la persona apruebe de nuevo. Si puedes, lista los
dominios reales: la gente confía más en una lista corta.

## Conectarse a cualquier servidor (`fetchHosts`, apiVersion 9) { #fetch-hosts }

Hay scrapers que no pueden listar sus hosts: el sitio cambia de dominio cada tanto, o un extractor
redirige a un CDN distinto en cada video. Desde **Kino 0.9.55** un plugin escrito a mano puede pedir:

```json
"apiVersion": 9,
"fetchHosts": "any"
```

Con eso, **tu `kino.fetch`** (cada salto de redirección incluido, y su tarro de cookies) puede llegar a
hosts que no declaraste, sin una pregunta por host, con estas reglas (la tienen los
[scrapers de Nuvio](nuvio.md) que Kino convierte, desde antes):

- **La persona lo aprueba.** La pantalla de consentimiento lo muestra en rojo ("Puede conectarse a
  cualquier servidor público de internet (solo https, nunca tu red local)"), y una actualización que lo
  agrega espera a que la persona apruebe de nuevo. Sin esa aprobación, `kino.fetch` sigue en tus `hosts`.
- **Solo `https`, por el puerto 443, y solo a un nombre con punto o a una IPv4 pública.** Esto vale para un
  host que llega **únicamente** por este permiso (no está en tus `hosts` ni es un servidor que escribió la
  persona), en cada salto de redirección. Un `http://`, otro puerto o un nombre de una sola etiqueta
  (`router`, `nas`) falla con `host_not_allowed` (y `e.host` dice cuál). Desde la versión de Kino
  posterior a la 0.9.72, una redirección que nombra `http://` en el puerto por defecto se sigue por
  `https://`: nunca se envía nada en claro; cualquier otro puerto se rechaza.
- **Un cupo de peticiones.** Esas peticiones (cada salto que sale) gastan un cupo que Kino lleva por plugin
  para toda la app: como mucho **60 por minuto a un mismo sitio** (un dominio y sus subdominios cuentan
  juntos) y **600 cada 10 minutos en total** (250 y 2500 en un plugin convertido de Nuvio); se rellena de forma
  continua. Pasado el cupo, la petición falla al instante con `rate_limited`. Los 60 pedidos por llamada de
  [`kino.fetch`](kino-api.md#fetch) siguen aplicando.
- **Tus `hosts` declarados y los servidores que escribió la persona conservan sus propias reglas** (un host
  `insecureHttp` sigue aceptando `http`, uno declarado cualquier puerto) y **no gastan cupo**. **Declara tus
  sitios principales**: es más rápido, no depende del cupo y la gente confía más en una lista corta.
- **Nunca la red de la casa.** Las direcciones locales o privadas (`localhost`, `192.168.x.x`,
  `10.x.x.x`, `.local`…) y los nombres públicos que resuelven dentro de la red de la casa siguen
  rechazados con `host_not_allowed`, también en un salto de redirección. Una dirección IPv6 escrita
  tal cual (`[2001:db8::1]`) se rechaza siempre, sea local o pública: usa un nombre.
- **Los [secretos sellados](#secrets) no cambian**: un pedido que lleva un valor sellado solo va a los
  `hosts` que declaraste, por `https`, en cada salto.
- **Las páginas ocultas.** Si además declaraste [`"browser"`](browser.md), la dirección inicial de lo que abren
  `kino.browser.capture` y `kino.browser.page`, y cada navegación de la página principal que sigue (una
  redirección, un `location`), siguen **una sola regla**: un host que declaraste o que escribió la persona
  conserva la suya, y uno que llega solo por este permiso tiene que ser `https`, puerto 443 y un nombre con
  punto o una IPv4 pública. La navegación puede salir de tus `hosts` (los embeds saltan de host), y la primera
  que rompe la regla termina la captura o la lectura con `blocked`. Es detección, no siempre prevención: cuando el WebView del
  aparato pasa la página por el proxy de Kino, una redirección de servidor de la página principal puede
  contactar su destino una vez antes de que la captura termine. Lo que la página carga después (frames, scripts, el
  CDN del video) sigue siendo libre (cualquier host público, nunca la red de la casa) y no gasta cupo. Lo que
  reproduces sigue sus propias reglas ([`streamHosts`](#stream-hosts)); las imágenes, las licencias DRM
  y las descargas no cambian.
- **`kino.fetchAnyHost`** es `true` cuando el permiso está activo en esta instalación (declarado, con
  apiVersion 9 y aprobado), `false` si no, y `undefined` en un Kino anterior: úsalo para elegir entre
  ir directo al host nuevo o quedarte con tu propio respaldo. [La API `kino`](kino-api.md#fetch-any-host).

Por debajo de apiVersion 9 un plugin escrito a mano puede declarar el campo (el manifiesto sigue
siendo válido), pero Kino lo ignora: la pantalla de consentimiento no lo muestra y `kino.fetch` sigue
en tus `hosts`. Y como Kino 0.9.54 y anteriores rechazan `"apiVersion": 9`, ese plugin necesita Kino
0.9.55. Si puedes, lista los dominios reales: la gente confía más en una lista corta.

## Secretos sellados (apiVersion 4) { #secrets }

Un plugin que trae una clave fija (un token de API metido en el cliente del propio sitio, un secreto
por cliente que es del autor) puede sellarla en vez de escribirla en texto plano en el manifiesto:

```
node sdk/seal.mjs --repo owner/repo --name apiKey
```

(`owner/repo/ruta` para un plugin que vive en una subcarpeta.) `--repo` sigue las mismas reglas que
la dirección desde la que la gente instala: se quitan un `/` final y un `.git`, pero una URL
(`https://github.com/...`) y un `@ref` se rechazan en vez de adivinar. El valor se lee de un prompt
oculto o por stdin -- nunca como argumento de la línea de comandos, que quedaría en el historial de la
terminal. Debe tener de 1 a 4.096 bytes (UTF-8) -- hasta 8.192 con `"apiVersion": 6`; la herramienta imprime una línea,
`kino-sealed:v1:...`, para pegar en el manifiesto:

```json
"apiVersion": 4,
"secrets": { "apiKey": "kino-sealed:v1:AbC123..." }
```

- Hasta 16 secretos; cada nombre cumple `^[A-Za-z][A-Za-z0-9_]{0,31}$`. `secrets` necesita
  `"apiVersion": 4`; por debajo el campo se ignora (el plugin se instala sin secretos y `kino.secret`
  lanza error con cualquier nombre), y un Kino demasiado viejo para apiVersion 4 rechaza toda la
  instalación con "Este plugin necesita una versión más nueva de Kino".
- Un sello queda atado al repositorio (y subcarpeta) que le pasaste a `seal.mjs`, en minúsculas,
  **nunca a un ref**. Al instalar y en cada actualización, Kino abre cada sello una vez contra la
  dirección desde la que la persona instala, solo para comprobar que es de ahí; cada ejecución del
  plugin los vuelve a abrir, en memoria, solo para esa ejecución. Un sello hecho para otro
  repositorio, ruta o nombre, o uno dañado, se rechaza con "Los datos sellados de este plugin no son
  para este repositorio o están dañados"; una versión que no puede abrir sellos los rechaza con "Este
  Kino no puede abrir datos sellados".
- **Solo desde la rama principal, nunca con un `@ref` explícito.** GitHub sirve cualquier commit
  alcanzable en la red de forks de un repositorio -- el de un fork o el de un pull request -- por la
  dirección del repositorio padre, y no solo con un SHA evidente: un prefijo hexadecimal corto o un
  ref de git-describe resuelven igual. Así, `owner/repo@<lo-que-sea>` puede ser el manifiesto de otra
  persona, con sus propios `hosts`, mientras el sello sigue diciendo `owner/repo`. Un plugin con
  secretos que se instala o actualiza con cualquier `@ref` explícito -- rama, etiqueta o commit -- se
  rechaza con "Los datos sellados solo funcionan si instalas el plugin desde su rama principal, sin
  @rama", y una ejecución desde una dirección así no recibe secretos.
- Un sello confía en el *nombre* del repositorio: si su dueño cambia de nombre o se borra y otra
  persona registra ese nombre, su repositorio abre tus sellos. Vuelve a sellar para el nombre nuevo, y
  cambia el valor si el viejo valía la pena protegerlo.
- Declarar cualquier secreto agrega "Usa datos sellados por su autor" a la hoja de consentimiento;
  una actualización que trae secretos a un plugin que no tenía pide aprobación otra vez, igual que un
  host nuevo. Agregar, cambiar o quitar un secreto en un plugin que ya declaraba alguno no la pide.

### Llaves de cifrado con tipo (apiVersion 6) { #typed-keys }

Un valor sellado que se usa como llave de `kino.crypto.encrypt`/`decrypt` se puede declarar como llave,
para que Kino lea sus bytes con una codificación fijada en el manifiesto en vez del `keyEncoding` que
pase el código. Eso es lo que deja que una llave sellada sirva también para `des-ede3-*` (una llave
sellada sin tipo sigue siendo solo para AES):

    node sdk/seal.mjs --repo owner/repo --name portalKey --use cipher-key --encoding hex

imprime una línea JSON para pegar como valor del secreto:

```json
"apiVersion": 6,
"secrets": { "portalKey": { "seal": "kino-sealed:v1:...", "use": "cipher-key", "encoding": "hex" } }
```

- `use` tiene que ser `"cipher-key"`; `encoding` es `"hex"` o `"base64"`; no se permite ningún otro
  campo.
- El valor, leído con esa codificación, tiene que dar una llave de 16, 24 o 32 bytes: `seal.mjs` rechaza
  cualquier otra cosa, y Kino rechaza la instalación con "El secreto "portalKey" debe ser una clave de
  16, 24 o 32 bytes".
- `kino.secret("portalKey")` sirve como la `key` **completa** de cualquier `encrypt`/`decrypt`; el
  `keyEncoding` que pases se ignora. Se rechaza, con "a sealed value can't be used here", como llave
  de HMAC, como entrada de `pbkdf2`, en cualquier parte de `data`/`iv`/`aad`, y en cualquier parte de una
  petición de `kino.fetch` (la URL, los nombres o valores de los headers, un cuerpo de texto, JSON o
  formulario): una llave con tipo es solo para `kino.crypto` y nunca sale por la red.
- Por debajo de apiVersion 6 un objeto aquí no es un sello: el manifiesto se rechaza.
- El kit de Node simula todo esto a partir del valor en claro de `.kino-secrets.json`; los bytes de la
  llave, en hex (mayúsculas o minúsculas) o base64, también se tapan en todo lo que devuelve un servidor.

**Qué protege y qué no.** Esto es ofuscación, no secreto: la clave privada que abre un sello va dentro
de cada copia de Kino. Sellar un valor lo saca de tu manifiesto y del historial de tu repositorio; no
impide que alguien desarme Kino y abra el sello por su cuenta, igual que no impide que el sitio al que
llamas vea el valor en claro de su lado. No selles un valor que ya es público (una clave que ya está
en el JavaScript del reproductor de ese sitio no gana nada sellada en el tuyo), y nunca selles las
credenciales **de la persona**: esas van en un [ajuste](#settings) de tipo `password`.

**Cómo se usa.** [`kino.secret(name)`](kino-api.md#secret) devuelve un marcador, no el valor; Kino
cambia el marcador por el valor real solo dentro de `kino.fetch`, hacia los `hosts` de tu manifiesto
por `https`, y tapa el valor en todo lo que vuelve a tu código. Las reglas completas (dónde se cambia
el marcador, `kino.crypto`, el tapado) están en [La API kino](kino-api.md#secret); cómo probarlo con
el kit de Node, en [Probar en local](test-locally.md#secrets).

## Ajustes { #settings }

`settings` es una lista de máximo 12 entradas que guardan un valor (más, desde apiVersion 6, máximo 16
que solo muestran o hacen algo: mira [Formulario de ajustes](settings-form.md)). Cada una se vuelve un
campo en la pantalla "Configurar" del plugin (en la pantalla Plugins, y desde Kino 0.9.50 también la propia
pestaña de tu plugin en Ajustes), y tu código lee su valor con `kino.config.get(key)`:

```json
"settings": [
  { "key": "server", "label": "Servidor", "type": "url", "required": true, "hint": "http://192.168.1.10:8096" },
  { "key": "user", "label": "Usuario", "type": "text", "required": true },
  { "key": "password", "label": "Contraseña", "type": "password", "required": true },
  { "key": "quality", "label": "Calidad", "type": "select", "default": "hd",
    "options": [{ "value": "hd", "label": "Alta" }, { "value": "sd", "label": "Normal" }] },
  { "key": "subs", "label": "Subtítulos", "type": "toggle", "default": true }
]
```

| type | valor | puede ser `required` | puede tener `default` | valor más largo |
| --- | --- | --- | --- | --- |
| `text` | texto | sí | sí | 500 caracteres |
| `url` | texto | sí | no (usa `hint` para un ejemplo) | 2.048 caracteres |
| `password` | texto | sí | sí | 500 caracteres |
| `toggle` | `true` / `false` | no (siempre tiene valor) | sí | — |
| `select` | uno de los valores de `options` | no (siempre tiene valor) | sí | — |
| `list` | una lista de entradas, cada una un objeto con los `fields` de la lista | sí | no | — |
| `section` | ninguno (apiVersion 6) | no (no guarda valor) | no | — |
| `status` | ninguno (apiVersion 6) | no (no guarda valor) | no | — |
| `action` | ninguno (apiVersion 6) | no (no guarda valor) | no | — |
| `qr` | ninguno (apiVersion 13) | no (no guarda valor) | no | 512 caracteres |
| `link` | ninguno (apiVersion 12) | no (no guarda valor) | no | — |
| `help` | ninguno (apiVersion 12) | no (no guarda valor) | no | — |

**Un valor que se queda en un aparato (`"sync": false`, apiVersion 13, Kino 0.9.74).** Un `password` puede decir
`"sync": false` para quedarse en el aparato donde la persona lo escribió: para un valor que solo tiene sentido una vez, en
un aparato, como una contraseña de verificación en dos pasos que tu plugin manda enseguida y después borra
(`clearSettings`). Nunca se envía a un aparato emparejado, un valor que manda otro aparato nunca lo pone ni lo borra, y no
va en ninguna copia de seguridad ni en ningún kit. El `sync.provision` de un proveedor de sincronización sí puede
nombrarlo como [secreto de un solo uso](sync-providers.md#one-shot), nunca como su `keySecret`. Un `text` también puede
decir `"sync": false` (un número de teléfono que se ve tal cual y se queda en el aparato), pero nunca va en
`sync.provision`. `sync` en cualquier otro tipo, o que no es un booleano, rechaza el manifiesto; por debajo de apiVersion 13, y en un Kino que no lo tiene, la clave se ignora (la contraseña se sincroniza
como siempre). [Formulario de ajustes](settings-form.md#sync-false).

- `link` y `help` (apiVersion 12, Kino 0.9.74) son ayudas para configurar: un botón que abre una
  dirección `https` por el sistema y un botón que abre tus instrucciones en una ventana. Mira
  [Ayudas para configurar](settings-form.md#aids).
- `key` cumple `^[a-z][a-zA-Z0-9_]{0,31}$` y no se repite; `label` tiene de 1 a 40 caracteres; `hint`
  (el ejemplo que sale debajo del campo), máximo 80.
- `select` necesita `options` (de 1 a 20, cada una con un `value` y un `label` de máximo 40
  caracteres); su `default` tiene que ser uno de los valores. El `default` de un `toggle` es `true` o
  `false`.
- `list` (apiVersion 4) es una lista que la persona arma con un botón "Agregar": cada entrada es una
  línea de texto con un botón "Editar", y el diálogo para agregar o editar muestra los `fields` de la
  lista (de 1 a 4, cada uno con `key`, `label`, un `type` `text` o `url`, y opcionalmente `hint` y
  `required`; sin `default`). `max` (de 1 a 50, 20 por defecto) limita las entradas.
  `kino.config.get(key)` devuelve un arreglo de objetos `{ [field.key]: string }`, sin espacios
  sobrantes y sin las entradas totalmente vacías; una lista vacía es `undefined`. Una lista `required`
  necesita al menos una entrada. Los campos `url` de las entradas se vuelven hosts a los que tu plugin
  puede llegar, igual que un ajuste `url` (así que `hosts` puede ser `[]`).
  ```json
  { "key": "sources", "label": "Direcciones", "type": "list", "max": 30,
    "fields": [ { "key": "url", "label": "Dirección", "type": "url", "required": true },
                { "key": "category", "label": "Categoría", "type": "text" } ] }
  ```
- **Un ajuste `url` no tiene `default`**: un servidor que escribe la persona se vuelve un host al que
  tu plugin puede llegar, así que solo la persona puede escogerlo. Un manifiesto con `default` en un
  ajuste `url` se rechaza; pon una dirección de ejemplo en `hint`.
- **Un ajuste `required` sin valor** frena cualquier llamada a tu plugin antes de que corra: el
  plugin muestra "Falta configurar", no se le piden sus filas de Inicio, y todo lo que la persona abra
  de él dice "Configura &lt;name&gt; en Ajustes ▸ Plugins" (en el celular, "… en Mis plugins (botón Plugins) ▸ Agregar plugins") con un botón a esa pantalla.
- **Las contraseñas** se guardan cifradas en el dispositivo. Tu código puede leerlas (tiene que
  enviarlas), y por eso la pantalla de consentimiento dice "Este plugin usa tu usuario y contraseña".
  Kino nunca escribe un ajuste en su log; no lo hagas tú tampoco.
- **Cambiar cualquier ajuste** cierra el sandbox de tu plugin y borra sus cookies y sus filas de
  Inicio guardadas, así que la siguiente llamada arranca una sesión nueva con los valores nuevos.
  `kino.storage` **no** se borra: si guardas un token ahí, ponle como clave el usuario y el servidor a
  los que pertenece (el recetario lo hace).
- Desinstalar borra los ajustes, contraseñas incluidas.
- Desde apiVersion 6 el formulario también puede mostrar estados, botones de acción y validar antes de
  guardar, y los ajustes viajan entre los aparatos de la persona: mira
  [Formulario de ajustes](settings-form.md).

## Los servidores propios de la persona { #own-servers }

Un ajuste `url` es la forma en que un plugin habla con un servidor que no está en internet: un
servidor multimedia en la casa, por ejemplo. **El servidor que escribe la persona se vuelve un host
más al que tu plugin puede llegar**, exactamente como se escribió: su esquema (aquí se permite
`http`, porque los servidores caseros casi nunca tienen certificado), su host y su puerto. Nada más de
esa máquina o de esa red se permite, sus redirecciones solo pueden ir al mismo servidor o a tus
`hosts` declarados, y las URL de tus streams y de tus imágenes pueden apuntar a él. La pantalla de
consentimiento avisa "Se conectará a los servidores que escribas en su configuración", y Ajustes
lista a qué llega cada plugin ("Se conectará a: …").

Un plugin que **solo** llega a ese servidor (nunca llama a un sitio propio) declara `"hosts": []`
desde `"apiVersion": 2`, siempre que tenga al menos un ajuste `url`: la pantalla de consentimiento
entonces no lista ningún host, solo la línea sobre los servidores que escribe la persona, y Ajustes
dice "Se conectará solo a los servidores que escribas en su configuración" hasta que se escriba uno.
Un `hosts` vacío sin ajuste `url` se rechaza (`El campo "hosts" solo puede estar vacío si el plugin
tiene un ajuste de tipo "url"`), y con `"apiVersion": 1` se rechaza como siempre. (Kino tampoco
lista nunca un host bajo el dominio reservado `.invalid`, el comodín que usaban manifiestos viejos.)

Solo cuentan el esquema, el host y el puerto: cualquier ruta de ese servidor es alcanzable, y
`kino.config.get` devuelve el valor tal como se escribió. Kino rechaza, con un mensaje debajo del
campo, un valor que no sea una URL `http`/`https`, o cuyo host sea `localhost`, una dirección de
loopback (`127.0.0.1`, `::1`), una link-local (`169.254.x.x`, `fe80::`) o `0.0.0.0`. Las direcciones
de la red de la persona (`192.168.x.x`, `10.x.x.x`, un nombre `.local`) sí se permiten: ese es el
punto.

## Declarar un host inseguro (apiVersion 2) { #insecure-host }

Una entrada de `hosts` también puede ser un objeto, para un sitio tuyo que no tiene certificado:

```json
"hosts": ["archive.org", { "host": "cdn.example.org", "insecureHttp": true }]
```

Esto necesita `"apiVersion": 2`. `insecureHttp: true` es lo único que puede llevar además de `host`,
y marca los únicos hosts *declarados* (no el servidor propio de la persona, de arriba) que se
permiten por `http` plano: `kino.fetch`, la `url` de un `Stream`, sus `subtitles`, sus `audioTracks`
y la `licenseUrl` de un bloque `drm` aceptan `http://cdn.example.org/…` cuando se declara así, y cada
salto de redirección se juzga con la misma regla. Todos los demás hosts declarados siguen siendo solo
https, `https` sigue funcionando en el inseguro, y el host se compara exacto: `sub.cdn.example.org`
no queda cubierto. Siguen aplicando las mismas reglas que para un texto simple (nombre DNS público,
sin `*`, sin IP, nada privado ni de LAN; un nombre que resuelve dentro de la red de la persona igual
se rechaza) más una: **sin comodín `*.`** — un host inseguro se nombra exacto. La pantalla de
consentimiento lo muestra en rojo, "Conexión sin cifrar con cdn.example.org", y una actualización que
marque un host así por primera vez espera aprobación, igual que un host nuevo. Mira
[Un sitio tuyo sin certificado](cookbook.md#insecure-site).

## Descargas (apiVersion 2) { #downloads }

Declara `"download"` en `capabilities` (con `"apiVersion": 2`) y Kino ofrece tus títulos para verlos
sin conexión: "Descargar" en la página de información y "Guardar en el dispositivo" en la biblioteca,
en celulares (Kino nunca descarga en un televisor). No hay nada más que exportar. Cuando la persona
guarda un título, Kino llama a tu `resolve(ref)` en el momento en que la descarga de verdad arranca,
igual que al reproducir, y guarda el `Stream` como **un solo archivo**, con tus `headers` en cada
petición, por el mismo filtro de hosts que el reproductor usa con ese stream: https en tus `hosts` o
el servidor propio de la persona -- o cualquier host público cuando tu manifiesto tiene
[`streamHosts: "any"`](#stream-hosts) o la persona le dio a tu plugin el
[permiso amplio de video](contract.md#broad-video) --, cada salto de redirección revisado, nunca la
red de la casa. Una descarga nunca pregunta por un host. Un servidor que el filtro rechaza termina la
descarga para siempre (sin "Reintentar": no es un problema de red), con una frase que nombra el
servidor; cuando es uno por el que reproducir habría preguntado, la frase dice que reproduzcas el
título una vez para aprobarlo, y después una descarga nueva funciona. Tus `subtitles` se
guardan al lado. Los `audioTracks` **no** se guardan: la copia sin conexión solo tiene el audio que va
dentro del archivo de video, así que una fuente que dobla con pistas aparte se oye con su audio
principal cuando está sin conexión.

Qué se descarga y qué no:

- Un stream que sirves tú ([`byteSource`](bytes.md#byte-source), `{ source: "plugin" }`) también se descarga, desde Kino
  1.2.0 o posterior, cuando tu plugin declara `download`: Kino lee todo el `size` con tu `read`, en tus
  [`reading.chunkBytes`](bytes.md#reading), un trozo por delante, desde una sesión propia que no le quita ninguna a los
  streams que se reproducen ni frena tus imágenes. Se guarda el stream que respondió `resolve` (no una de sus
  `alternatives`), con sus `subtitles` y su `skip`. El archivo **queda cifrado y solo se reproduce en Kino, en ese
  aparato**: la fila lo dice, nunca se envía a un televisor y copiado a otro lado no abre. Es un candado sobre el archivo,
  no DRM. Es solo para video: un stream `audio/*`, una playlist o manifiesto (por su `mime` o sus primeros bytes) y un
  canal en vivo se rechazan como no descargables. Un reintento sigue donde se detuvo mientras `size` sea el mismo; con
  otro `size` empieza de nuevo. Un `read` que falla termina la descarga con tu propia frase.
- Un archivo progresivo (`mp4`, `mkv`, `webm`, `ts`, …) se descarga. El archivo guardado toma su
  extensión de tu `mime` cuando lo das, si no de la URL, y si no `mp4`; el reproductor igual mira los
  bytes.
- Un stream HLS bajo demanda (`.m3u8`, un `mime` `mpegurl`, o una respuesta que resulta ser una
  playlist) también se descarga, guardado como un solo archivo: los segmentos MPEG-TS quedan en un
  `.ts` y los fMP4 (`EXT-X-MAP`) en un `.mp4`. De una playlist maestra Kino toma la variante más alta
  hasta 1080p cuyo audio va dentro del video; se manejan las llaves AES-128 y los rangos de bytes, y
  tus `headers` van en las playlists, la llave y cada segmento. En un `EXT-X-DISCONTINUITY` los
  segmentos se guardan tal cual (los tiempos arrancan de nuevo ahí y el reproductor los sigue; adelantar
  justo en el empalme puede caer un poco corrido), salvo que ahí cambie el formato del video o del audio
  (por ejemplo H.264 → HEVC, o una pista que aparece o desaparece): eso se rechaza como abajo. Las
  pistas de metadatos (ID3, SCTE-35, datos privados) no cuentan como cambio, y los mismos formatos que
  llegan con otros números de pista (PID) después del empalme se reescriben con los del primer
  segmento, así que el `.ts` guardado se reproduce hasta el final. Un reintento retoma en el primer
  segmento que falta cuando recibe el mismo contenido (la misma variante, los mismos primeros bytes),
  aunque venga de otro CDN; un contenido distinto arranca de cero.
- El audio (Kino 0.9.54, [ítems `music` y `podcast`](contract.md#music-podcasts) de apiVersion 8):
  los archivos de audio progresivos y el HLS solo de audio también se descargan, y un álbum descargado
  se reproduce sin conexión en el reproductor de audio.
- Lo que no se puede guardar termina como "Este contenido no se puede descargar" ("Este video no se
  puede descargar" hasta Kino 0.9.53), un estado final sin
  "Reintentar" (se negaría igual) que la persona solo puede quitar, y el archivo parcial se borra: un
  manifiesto DASH o Smooth (`.mpd`, `application/dash+xml`, …), una playlist HLS en vivo (sin
  `EXT-X-ENDLIST`), SAMPLE-AES o cualquier llave DRM, una llave que no tiene 16 bytes o que no
  descifra, un segmento vacío (pedido 3 veces antes), una maestra en la que toda variante de video necesita una pista de audio aparte
  (Kino no guarda un video mudo), un stream con DRM y un canal en vivo (un canal en vivo ni siquiera muestra el botón de descarga,
  tampoco en un plugin que declara `channels` y `download` a la vez). Los subtítulos que vienen
  dentro de la playlist no se guardan (tus `subtitles` sí). No hay una llamada aparte de "resolve
  para descargar": si tu fuente ofrece DASH y también un archivo o HLS, prefiere esos, o acepta que
  esos títulos se reproducen pero no se descargan.
- La cola descarga un título a la vez, así que un `ref` puede esperar un rato antes de que se llame a
  `resolve`: guarda en él algo estable y busca el enlace fresco dentro de `resolve` (como se recomienda
  en [Contrato](contract.md#id-and-ref)). Un reintento retoma el archivo parcial aunque tu URL haya
  cambiado. Un `resolve` de la cola que se pasa del tiempo hace fallar solo esa descarga: no cuenta
  para los tres tiempos agotados seguidos que apagan tu plugin ("No responde"); eso solo lo cuentan las
  llamadas hechas para la persona que está en pantalla.
- Un plugin desactivado, esperando sus ajustes o desinstalado no descarga nada: sus títulos no
  muestran el botón de descarga, y un título que ya estaba en cola falla con "Este plugin ya no puede
  descargar videos". Los archivos ya descargados se siguen reproduciendo sin conexión y se pueden
  quitar en Descargas, pase lo que pase después con el plugin.

Declarar `download` muestra "Puede descargar videos para verlos sin conexión" en la hoja de
consentimiento, y una actualización que lo declare por primera vez espera la aprobación de la
persona ([Publicar](publish.md#updates)).
