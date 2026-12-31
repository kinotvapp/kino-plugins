# Novedades para quienes escriben plugins { #changelog }

Lo que cambió en Kino y que importa cuando escribes un plugin, por versión de la app. Cada número
está en [el contrato](contract.md) y en [los archivos de referencia](reference/index.md).

## Kino 1.3.0 (aún sin publicar): fotos en la tienda, buscar directo en GitHub y avisos de estrenos { #v130 }

!!! note "Sin `apiVersion` nuevo"
    Kino 1.3.0 todavía no se ha publicado. Todo es aditivo: un Kino anterior lo ignora.

- **Tienda nueva en el celular**, con una página para cada plugin. [Cómo se ve tu plugin](listed.md#store-page).
- **`screenshots`** en el manifiesto: hasta 8 fotos para la tienda, sin cambiar la firma ni subir de versión.
  [El manifiesto](manifest.md#screenshots).
- **Tiendas:** `"pluginStore": { "github": true }`, `reason: "github"`, `more` y `asOf`.
  [Buscar directo en GitHub](plugin-stores.md#github).
- **Kino avisa de capítulos nuevos y de películas esperadas**, y para eso llama en segundo plano tu `episodes` o `search` y después
  `resolve`. No tienes que implementar nada. Si cada `resolve` gasta un cupo o cuenta una reproducción, exporta `prepare` (sin
  `resolveAhead` ni consumir el resolvedor): así nunca se te llama `resolve` por un aviso.
  [Avisos de capítulos y películas nuevos](contract.md#notices).

## Kino 1.2.0: `apiVersion` 44 (dibujo, fuentes propias, proveedores de IA y secciones del Inicio) { #v120 }

!!! note "Necesita Kino 1.2.0 o posterior"
    Lo de `apiVersion` 44 pide ese número (un Kino anterior rechaza `"apiVersion": 44`;
    `enhancements["44"]` se ignora); lo demás es aditivo y un Kino anterior lo ignora. Conserva tu alternativa.

### apiVersion 44 { #v120-api44 }

- **Colores libres, degradados, `polygon`, `rotate` e `italic`** en los nodos de una pantalla (`caps` `"drawing"`): letreros,
  etiquetas, barras y sombras sin imágenes pequeñas. [Dibujo](screen-reference.md#drawing).
- **Tu propia fuente** (`screen.fonts`, `font` y `size` en `Text`, `caps` `"fonts"`).
  [Tu propia fuente](screen-reference.md#own-font).
- **Cambia una regla:** los colores, la cursiva y una fuente propia son del autor; que se lea, el foco y la escala de letra
  de la persona son de Kino. Los paneles del reproductor no dibujan nada de esto.
- **Proveedores de IA** (`aiProvider`, export `aiAnswer`): tu plugin puede ser la IA de Kino.
  [Ser la IA de Kino](jobs-and-shared.md#ai-provider). La línea de `ai` ahora dice «la IA de Kino, un servicio de terceros», y
  `kino.ai.ask` va a la IA que tenga Kino.
- **Secciones y portadas del Inicio del teléfono** (`homeSections`, exports `homeSection` y `homeSectionEvent`).
  [Secciones y portadas del Inicio](home-sections.md).

### Sin `apiVersion` nuevo { #v120-additive }

- **`size.width` y `size.height`** en dp en `screen` y `screenEvent`, para plugins de `apiVersion` 44.
  [Los exports](screens.md#exports).
- **Con fuente propia**, un texto de una línea se achica antes de cortarse cuando solo la escala de letra lo ensancha, y cada
  línea mide 1,15 veces su `size`. Sobre una caja que pintaste, lo que escribe Kino va en negro o blanco.
  [Dibujo](screen-reference.md#drawing).
- **`trailerByIds`**: tu `trailer` responde también por títulos de otros plugins. [Tráiler del título](trailer.md#by-ids).
- **`metaMany` y `{width}`**: muchos títulos en una llamada, y Kino elige el ancho de la imagen. [`metaMany`](contract.md#meta-many).
- **A quién le cree Kino**: los plugins `meta` van antes que TMDB y AniList, y el Inicio del teléfono también les pregunta.
  [A quién le cree Kino](contract.md#whom-kino-believes).
- **`from` en la respuesta de `trailer`**: de dónde sale el video. [La respuesta](trailer.md#answer).
- **Un plugin que solo completa títulos no tiene ícono.**
- **`pick` de `stream`**: un número entra en una lista (`choices.0.delta.content`). [`stream`](screens.md#stream).
- **Kit:** el envío en modo desarrollador funciona en Android 14 (el archivo va directo a la carpeta propia de Kino; sirve con
  el Kino ya publicado), y `validate.mjs` comprueba las fuentes de pantalla. [Modo desarrollador](dev-mode.md).
- **`kino.pluginVersion` y `kino.pluginRepo`**: la versión de tu manifiesto y el repositorio desde el que se instaló.
  [La API `kino`](kino-api.md#plugin-version).
- **`go.installPlugin` actualiza.** Para un plugin ya instalado, busca su actualización en lugar de solo decir que ya está.
  [`go.installPlugin`](screen-forms.md#go-install-plugin).
- **`go.updateResolver`** (`caps` `"updateResolver"`): ofrece la compilación actual de la app de tu `externalResolver`.
  [`go.updateResolver`](screen-forms.md#go-update-resolver).
- **Un stream de bytes lista otras copias** (`alternatives`), y una copia perezosa puede responder un stream de bytes.
  [Otras copias](bytes.md#copies).
- **`reading`**: un stream de bytes dice cómo quiere leerse (`chunkBytes`, `ahead`, `keep`), y ahora hay hasta 3 streams
  abiertos a la vez. [`reading`](bytes.md#reading).
- **Descargar un stream de bytes** con la capacidad `download`: queda cifrado y solo se reproduce en Kino, en ese aparato.
  [Descargas](manifest.md#downloads).

## Kino 1.1.2: vibración, `startAtMs` en el nodo `video`, orientación e instalación más corta { #v112 }

!!! note "Necesita Kino 1.1.2 o posterior"
    Sin `apiVersion` nuevo.

- **`kino.haptics.vibrate`** desde `plugin.js`. [`kino.haptics`](kino-api.md#haptics).
- **El nodo `video` respeta `startAtMs`** (`kino.screen.videoStartAtMs`); la posición cuenta desde `resolve`, se vuelve a
  ella tras un corte largo, y un canal cuyo archivo termina se resuelve otra vez.
  [Posición de inicio](live-channels.md#start-at-ms).
- **`screen.orientation`** fija tu pantalla en horizontal o vertical en un teléfono. [El bloque `screen`](screens.md#manifest).
- **La hoja de instalación es más corta**: una línea por permiso en rojo, «Ver detalles» para el resto, y una actualización
  que no pide nada nuevo lo dice. [Lo que ve la persona](what-people-see.md).
- **En la TV, una pulsación por fila de pósters**, y cada fila horizontal recuerda dónde estabas.
  [`Scroll`](screen-components.md).
- **Juegos**: un juego abierto mientras se actualiza ya no mezcla dos versiones, y uno de hasta 200 archivos se puede
  compartir como `.kinoplugin`. [Kino Juegos](games.md).

## Kino 1.1.1: `apiVersion` 43, tiendas con pestañas y secciones { #v111 }

!!! note "Necesita Kino 1.1.1 o posterior"
    Un Kino anterior rechaza `"apiVersion": 43`.

- **`layout`** en la respuesta de `storeSync`: tu tienda ordenada en pestañas de secciones. Sin cambios en el manifiesto.
  [Pestañas y secciones](plugin-stores.md#layout).

## Kino 1.1.0: `apiVersion` 41 y 42, Kino Juegos, plataformas, modo desarrollador y el servidor MCP { #v110 }

!!! note "Disponible desde Kino 1.1.0"
    Los `apiVersion` 41 y 42 llegan con Kino 1.1.0: un Kino anterior rechaza `"apiVersion": 41` o `42`. `devices` también va en
    `enhancements["42"]`, que un Kino anterior ignora (y muestra el plugin en todas partes), y un `screen` con `web` en
    `enhancements["41"]`. Lo demás de abajo es un cambio de Kino o del kit y no pide `apiVersion` nuevo.

### apiVersion 41: Kino Juegos (`screen.web`) { #v110-web }

- **Una página HTML local a pantalla completa.** `screen.web` declara una página (canvas, WebGL, un juego) que la pantalla del
  plugin corre a pantalla completa y **sin conexión**, sin export `screen`: el puente `kino` de la página, los exports
  `web_<nombre>` de tu `plugin.js`, paquetes descargables, las salas, la imagen de la persona y las puertas del protocolo. El
  kit trae un kit de juegos (`node sdk/init.mjs mi-juego --kind game`). [Kino Juegos](games-start.md),
  [Lienzo y kit de juegos](games-canvas.md), [Herramientas y servidores MCP](games-tools.md).
- **Topes.** Hasta 200 archivos, 64 MB por archivo y 128 MB en total; necesita WebView 124 o más nuevo; la página no sale a
  la red. [Límites, el muro de red y salas](games-limits.md).
- **La firma `v2`.** Un plugin con `screen.web` firma `kino-signed-entry:v2`, que además cubre sus archivos web.
  [Plugins firmados](signed.md#v2).
- **La categoría `games`.** Nueva en `categories` (manifiesto y entradas de catálogo); un plugin con `screen.web` se archiva
  siempre en `games`, y la tienda tiene la lista Juegos. [Manifiesto](manifest.md).
- **El archivo `.kinoplugin` de un juego** lleva también los archivos de su página, hasta 128.000.000 bytes más.
  [Exportar e importar un plugin](plugin-files.md).

### apiVersion 42: elegir plataformas (`devices`) { #v110-devices }

- **`devices`** en el manifiesto: `["phone"]`, `["tv"]`, `["desktop"]` o cualquier mezcla sin repetir; sin la clave, todas.
  En una plataforma que deja fuera, Kino oculta el plugin de la tienda, rechaza una primera instalación («Este plugin es solo
  para TV»), lo salta como `bundles` y deja oculta una copia instalada. `node sdk/init.mjs <carpeta> --devices tv,phone` lo
  escribe. [Elegir plataformas](manifest.md#devices).
- **Las tiendas** pueden llevar la misma pista `devices` en cada entrada; Kino Plugins la copia de tu manifiesto.
  [Tiendas de plugins](plugin-stores.md#entry).

### Sin `apiVersion` nuevo { #v110-none }

- **Modo desarrollador de plugins.** Con **Ajustes ▸ Ajustes de todos los perfiles ▸ Plugins ▸ Modo desarrollador de
  plugins** encendido y la depuración por adb, `npm run push -- --watch` (o `node sdk/dev.mjs push --watch`) instala tu
  plugin en el aparato y lo vuelve a empujar cada vez que guardas; la pantalla o el juego abiertos se recargan solos.
  [Modo desarrollador de plugins](dev-mode.md).
- **El servidor MCP del kit.** `sdk/mcp/server.mjs`: 9 herramientas, 3 recursos y 4 prompts (`new-game` hace un juego de [Kino Juegos](games-start.md)) para que tu asistente de IA
  busque en esta guía, consulte el contrato y cree, valide, ejecute y firme plugins, y con `kino_push` los instale en tu aparato (la CLI también tiene `push`). [Servidor MCP del SDK](mcp.md).
- **Telegram se vincula solo cuando hace falta.** Kino ya no pide Telegram al abrirse: lo pide al instalar un plugin con
  `identity` o `vault` (o un paquete que trae uno), y sobre la pantalla abierta de un plugin cuya llamada no encontró
  identidad (nunca sobre el reproductor). También desde **Ajustes ▸ App ▸ Comunidad**. Tu plugin sigue recibiendo `not_available`.
  [Vincular Telegram](identity.md#linking).
- **Los kinos están apagados.** `kino.coins.balance()` y `give()` responden siempre `disabled` y todos los temas de la app son
  gratis. [`kino.coins`](kino-api.md#coins), [Temas con precio](themes.md#price).

## Kino 1.0.0: `apiVersion` 40, tráileres, avisos push y más pantallas { #v100 }

!!! note "Disponible desde Kino 1.0.0"
    Kino 1.0.0 es la versión que sigue a la 0.9.99 (no hubo una 0.9.100). El `apiVersion` 40 llega con ella; lo demás es
    aditivo y sin `apiVersion` nuevo: un Kino anterior lo ignora, así que ten tu respaldo.

### apiVersion 40: el tráiler del título { #v100-trailer }

- **Capacidad `trailer`.** Exporta `trailer(ref)` y responde `{ sources: [{ url, mime?, height? }], headers?, thumbnail?,
  durationMs?, expiresInSeconds?, title? }`: la página de tus títulos muestra **Ver tráiler** y lo reproduce en una ventana.
  De 1 a 8 fuentes, 10 s en su propio carril, un fallo solo significa que no hay botón. También en `enhancements["40"]`.
  [Tráiler del título](trailer.md).

### Sin `apiVersion` nuevo { #v100-none }

- **Avisos push de plugins (Kino 1.0.0).** Envías un aviso a quienes tienen tu plugin instalado desde el panel o con una llave desde tu servidor o CI; al tocarlo, tu plugin recibe `route.args.dest`. [Avisos push de tu plugin](push-notices.md).
- **`hide` en la ventana de navegador.** `kino.visualBrowser.open({ hide: [".banner", "footer"] })` oculta partes de cada
  página con CSS que arma Kino (hasta 32 selectores de 200 caracteres). [La ventana de navegador](visual-browser.md#hide).
- **`collect.cookiePaths`.** Hasta 8 rutas cuyas cookies Kino también lee y vence, para una cookie con `Path` propio que llega
  antes de que la página la pida. [La ventana de navegador](visual-browser.md#cookie-paths).
- **Imágenes del plugin en las pantallas.** Con `imageSource`, una referencia `{ "source": "plugin", "handle": "…" }` también
  vale en el `poster`/`backdrop` de `titleCard`, `titleRail` y `titleGrid`, en el `image`/`logo` de `heroCard` y en el `url`
  de un `Image` (dale un `fallback`). [Imágenes del plugin](images.md#screens).
- **`adultsUnlocked` y `go.adultUnlock`.** Tu pantalla sabe si el candado +18 de Kino está abierto y puede pedir su código, sin
  ver nunca el código (`caps` con `"adultUnlock"`). [`go.adultUnlock`](screen-forms.md#go-adult-unlock).
- **Pulsaciones ocupadas más rápidas.** El aspecto ocupado de un nodo pulsado sale a los 150 ms (antes 400) y dura hasta que se
  muestra la pantalla redibujada; una segunda pulsación del mismo nodo mientras tanto se ignora.
  [Pulsaciones ocupadas](screen-components.md#busy).
- **Ejemplo `notice-dest`.** Cómo una pantalla atiende el toque en uno de sus avisos push (`route.args.dest`).
  [Plugins de ejemplo](examples.md).

## Kino 0.9.99: apiVersion 38 y 39, streaming, ciclo de vida, IA con herramientas y `codec` { #v0999 }

<a id="v0997-slot"></a><a id="v0998"></a>

!!! note "Disponible desde Kino 0.9.99"
    Los `apiVersion` 38 y 39 llegan con Kino 0.9.99 (las versiones 0.9.97 y 0.9.98 llegaron como mucho a 37): un Kino anterior rechaza `"apiVersion": 38` o `39`. Declara el número más bajo
    que tenga lo que usas. Todo lo demás de abajo es aditivo y sin `apiVersion` nuevo: `stream` se detecta con
    `caps?.includes("stream")`, `lifecycle` con `caps?.includes("lifecycle")`, `kino.ai.tools === true` y
    `caps?.includes("doorStream")`; un Kino anterior los ignora, así que ten tu respaldo. `bundles`, la copia de la bóveda y
    ASS/SSA no piden nada a tu plugin.

### apiVersion 39

- **Capacidad `codec` (apiVersion 39).** Una app de códec acompañante decodifica audio o video que Kino no puede, declarada en el bloque `codec` del manifiesto; Kino recomienda sus propios paquetes de códec. [Plugins de códec](codec.md).

### apiVersion 38: el hueco del reproductor en el teléfono y `play` en un toque { #v0999-slot }

- **`slot.surfaces`.** `["tv", "phone", "music"]` pone el hueco también en el reproductor de video del teléfono (solo VOD) y en el
  de música del teléfono, solo con los controles a la vista; sin él, solo la TV. En el teléfono todo elemento se comporta como
  `overlay`, la fila ocupa como máximo el 45 % del ancho (vertical) o el 35 % (horizontal) y un `text` una línea.
  [Superficies del teléfono](player-slot.md#phone).
- **`surface` en el contexto.** `playerSlot` y `playerSlotAction` (también el contexto mínimo) reciben `surface`: `"tv"`,
  `"phone"` o `"music"`. [El contexto](player-slot.md#context).
- **`play` en la respuesta a un toque.** `playerSlotAction` puede responder `{ play: { ref, kind, id, title, adult?, positionMs? } }`
  en cualquier superficie: Kino reproduce ese título de tu propio plugin, empezando en `positionMs` si lo das. Gana a `player` y a
  `openPanel`. [La respuesta a un toque](player-slot.md#action).

### Sin `apiVersion` nuevo

- **`stream` en la respuesta de una pantalla.** Kino hace una petición SSE, pinta el texto acumulado en un `Text` (como mucho cada
  80 ms, hasta 20.000 caracteres) sin llamar a `screen()`, y al terminar entrega el evento `done` con `{ key, text, error?, status? }`.
  Solo en la respuesta a un toque o envío de la persona; un stream por pantalla; sin cookies.
  [Streaming de texto](screens.md#stream). El kit lo valida y, con `KINO_STREAM_SSE`, lo simula
  ([Probar en local](test-locally.md#stream)).
- **`lifecycle` en la raíz del árbol.** `ready`, `show`, `hide` y `close` (`caps` con `"lifecycle"`): Kino llama tu `screenEvent` al
  terminar el primer render, al volver a verse o dejar de verse la pantalla y al cerrarla (2.000 ms, para guardar un borrador).
  [Ciclo de vida](screens.md#lifecycle).
- **Bóveda validada al instalar.** Kino guarda una copia cifrada de 24 h del secreto de cada plugin con `vault` aprobado, leída en
  segundo plano al instalar o actualizar y renovada sola. `kino.vault.get()` desde una puerta del protocolo, un trabajo o un
  temporizador responde esa copia; la salida del grupo o una rotación se notan en hasta ~24 h en un aparato sin uso.
  [La copia validada](vault.md#cache).
- **`kino.ai.ask` con herramientas.** `messages` (hasta 40, en lugar de `prompt`), `tools` (hasta 16), `toolChoice` y la respuesta
  `toolCalls: [{ id, name, arguments }]`. Los modelos de Kilo se descartan al vuelo (429, fallo o más de 8 s) y, si no queda
  ninguno, la pregunta falla en el acto con `rate_limited` y `retryAfterMs`. Límites nuevos: 30 por minuto, 500 al día y 2 a la
  vez por plugin; 1500 al día y 3 a la vez en el aparato. [Herramientas y conversación](jobs-and-shared.md#ai-tools).
- **`kino.ai.ask` desde más sitios.** Desde un tic de pantalla hasta 30 s después de un toque o envío en esa pantalla, y desde una
  llamada de la puerta (`proto_*`) cuando la llamada del consumidor nace de una acción de la persona o de su trabajo; se cobra al
  proveedor. [Cuándo se puede preguntar](jobs-and-shared.md#ai-when).
- **Streaming por la puerta.** Una llamada de proveedor con `"out": "stream"` devuelve `{ request, format: "sse", pick }`; la
  pantalla del consumidor usa `stream: { door: { alias, call, arg }, key, done }` (`caps` con `"doorStream"`). La petición del
  proveedor nunca llega al consumidor; los errores terminan en `done` con `error: "door"` y `status` el código.
  [Llamadas de texto en vivo](protocol.md#stream-calls), [`stream.door`](screens.md#stream-door).
- **`bundles` de cualquier autor.** La pantalla de instalación dice «También instala <nombre>, de <dueño>, con estos permisos:»;
  también en las actualizaciones (un incluido que falta se ofrece, y una actualización silenciosa con uno faltante pide
  consentimiento); uno que la persona quitó se vuelve a ofrecer; máximo 3. [`bundles`](manifest.md#bundles).
- **`bundleVersions`.** Junto a `bundles`, `{ "owner/name": "1.2.3" }` pide una versión mínima del incluido: si el instalado es menor, se actualiza en la misma hoja («También actualiza <nombre> a la versión <v>»). En una actualización silenciosa, la del incluido se aplica primero si no pide aprobación; si la pide, el principal pide consentimiento. Un Kino anterior lo ignora. [`bundleVersions`](manifest.md#bundleversions).
- **Los subtítulos ASS/SSA conservan su composición.** Una `url` de subtítulos en `ass`/`ssa` dibuja los letreros como los escribió el autor y muestra el diálogo con el estilo de la persona. No hay nada que cambiar en tu plugin. [Subtítulos](contract.md#subtitles).
- **El selector de servidores descarta las copias exactamente duplicadas** y solo el plugin resolvedor se instala en silencio: cambios de Kino que no piden nada a tu plugin.
- **Estilo de `TextField` y `TextArea`.** `borderRadius`, `border` y `background` se aplican a su caja. [Componentes](screen-reference.md).

## Kino 0.9.98: sin cambios en la API de plugins { #v0998-none }

Kino 0.9.98 no cambió nada que use quien escribe plugins (filas del Inicio por categorías y arreglos de la importación del catálogo).

## Kino 0.9.97: `kino.catalog.importFile` y temporizadores `steady` { #v0997 }

!!! note "Disponible desde Kino 0.9.97"
    Sin `apiVersion` nuevo; ambos son aditivos.

- **`kino.catalog.importFile` / `importStatus`.** Kino descarga, comprueba, descifra, descomprime y escribe un archivo entero en tu
  catálogo en una sola transacción, y tú consultas el trabajo. Detéctalo con `typeof kino.catalog.importFile === "function"`.
  [Importar un archivo entero](catalog.md#import-file).
- **Direcciones del navegador visual.** Las páginas a las que pasa la ventana pueden tener direcciones de hasta 8192 caracteres
  (la `url` inicial sigue en 2048). [Largo de las direcciones](visual-browser.md).
- **`steady: true` en un temporizador de pantalla.** Tras un tic lento, el temporizador descansa la cuarta parte del tic en lugar
  del doble; envíalo solo cuando `caps` tenga `"steadyTimers"`. [Temporizadores](screens.md#timers).

## Kino 0.9.96: `apiVersion` 37, tema desde una imagen como llamada y posición de inicio { #v0996 }

!!! note "Disponible desde Kino 0.9.96"
    El `apiVersion` 37 llega con Kino 0.9.96: un Kino anterior rechaza `"apiVersion": 37` e ignora un bloque
    `enhancements["37"]`. Las letras por palabra y el cambio de la ventana visible son aditivos: un Kino anterior los ignora.

- **`kino.theme.applyFromUrl` / `applyFromImage` (37).** La forma de función de `go.applyImageTheme`: ofrece una imagen como tema de
  Kino detrás de la hoja propia de Kino y se resuelve con `{ applied: true }` o `{ applied: false, error }` (`cancelled`, `busy`,
  `timeout`, `not_allowed`, `refused`, `failed`). Solo desde una pulsación de la persona; nunca en un trabajo.
  [Formularios y navegación](screen-forms.md#kino-theme).
- **`startAtMs` (37).** Un canal en vivo que es un VOD finito empieza en esa posición (1 a 86.400.000 ms) en lugar de en el borde en
  vivo. [Canales en vivo](live-channels.md#start-at-ms).
- **Letras con tiempo por palabra.** Una línea sincronizada puede llevar `endMs` y `words` (máximo 120), y Kino la rellena palabra por
  palabra. [El contrato](contract.md#lyrics-words).
- **Ventana visible con `"fetchHosts": "any"`.** Con esa opción aprobada, la ventana puede ir a cualquier host público https y
  `collect` lee de todos los hosts por los que pasó. [Ventana de navegador](visual-browser.md#rules).
- **`go.applyImageTheme`** lee `colors.primary` como `accent` y acepta un prefijo `data:image/...;base64,` en `data`.

## Kino 0.9.95: `apiVersion` 36, el nodo `video` y más { #v0995 }

!!! note "Disponible desde Kino 0.9.95"
    El `apiVersion` 36 llega con Kino 0.9.95: un Kino anterior rechaza `"apiVersion": 36` e ignora un bloque
    `enhancements["36"]`. Todo lo demás de esta lista es aditivo: se usa en cualquier `apiVersion`, y un Kino anterior lo
    ignora o lo rechaza con un código.

- **Nodo `video` (36).** Un plugin reproduce un canal o un ítem dentro de su propia pantalla: `{ type: "video", key, source?, aspect? }`,
  con `source` `{ channel }` o `{ ref }` (sin `source`, queda en reposo) y `aspect` como en `image`. Máximo 1 por pantalla, con
  Reproducir/Pausa y Pantalla completa; el contenido con DRM, 18+ o `clockLive` pasa al reproductor completo. No va en ventanas
  emergentes ni en el panel del reproductor. [Componentes de pantalla](screen-components.md#video).
- **`kino.crypto.xor(data, key, opts)`.** Datos XOR llave repetida, de forma nativa; ambos no vacíos, datos de máximo 5 MB, un valor
  sellado se rechaza. [Bytes](bytes.md#crypto).
- **Algoritmo `"sha256-ctr"`** en `kino.crypto.encrypt`/`decrypt`: flujo de claves `SHA-256(key || iv || counter)`, con `counter`
  (`bytes` 4 u 8, `endian`, `start`). Detéctalo con `typeof kino.crypto.xor === "function"`. [`kino.crypto`](kino-api.md#crypto).
- **`connectTo` en `kino.fetch`.** Una IPv4 pública a la que Kino se conecta conservando el host de la URL (SNI, `Host`,
  certificado); solo https; detéctalo con `kino.fetchConnectTo === true`. [`kino.fetch`](kino-api.md#fetch).
- **`kino.catalog` en un trabajo.** Un trabajo en segundo plano puede llamar a `kino.catalog` (con la capacidad `catalog`); un Kino
  anterior responde `not_allowed`. [Trabajos en segundo plano](jobs-and-shared.md).
- **Topes mayores para `catalogLarge`.** Un trabajo de un plugin `catalogLarge` tiene 60 s, 20 peticiones, 8 MB de respuestas y 4 MB
  escritos en `kino.storage`. [Trabajos en segundo plano](jobs-and-shared.md#jobs-caps), [Catálogo](catalog.md#catalog-large).
- **`gunzip`** de `kino.crypto` infla hasta 15 MB (ahora documentado como límite). [Límites](engine-limits.md).
- **Subtítulos `ass` y `ssa`.** El `format` de un subtítulo de un `Stream` acepta también `ass` y `ssa` (solo con `url`, no con `text`).

## Kino 0.9.94: `apiVersion` 35, widget del Home, accesos directos y pantallas inmersivas { #v0994 }

!!! note "Disponible desde Kino 0.9.94"
    El `apiVersion` 35 llega con Kino 0.9.94: un Kino anterior rechaza `"apiVersion": 35` e ignora un bloque
    `enhancements["35"]`. `go.addShortcut`, `go.episode`, `go.searchHere`, `manifest.shareCatalog`, `manifest.catalogLarge`
    y `job.plugins` son aditivos: se usan en cualquier `apiVersion`, y un Kino anterior los ignora o los rechaza con un código.

- **Widget en la pantalla de inicio del celular (`homeWidget`).** La capacidad `homeWidget` y el export `widget()` alimentan el
  único widget genérico de Kino con hasta 6 títulos tuyos (nunca 18+; solo celulares). [Widget del Inicio](home-widget.md).
- **Acceso directo fijado (`go.addShortcut`).** `go: { addShortcut: true }` le pide al lanzador de Android fijar un acceso a tu
  plugin; la persona confirma en el diálogo del lanzador. [Pantallas](screen-forms.md#go-add-shortcut).
- **Pantallas inmersivas.** `scaffold.immersive: true` quita la barra de Kino (Kino dibuja su propio Cerrar flotante); el
  contexto de la pantalla trae `insets` (`top`, `bottom`, `left`, `right` en dp) y `caps` (qué sabe hacer este Kino:
  `immersive`, `searchHere`, `focusLogo`...). [Pantallas](screen-immersive.md#immersive).
- **Detalle que sigue al foco.** `focusDetails` más `focusData.id` y `focusData.logo`, y el hueco `focusSlot` `"logo"`: el
  detalle de la TV cambia con el foco, y el hueco de reproducir envía `go.play { ref, kind, id, title }`. [Pantallas](screen-immersive.md#focus-details).
- **`go.episode`.** Abre un capítulo (`season`, `episode`) de la serie de otro plugin, nombrado por su `origin`. [Pantallas](screen-forms.md#go-episode).
- **`go.searchHere`.** `go.search` con `q` vacío abre la búsqueda de Kino limitada a tu plugin (revisa que `caps` traiga `searchHere`). [Formularios y `go`](screen-forms.md#go-search).
- **Tareas que llaman a otros plugins (`job.plugins`).** Un `job` puede usar `kino.plugins.call`, `callAll` y `providers`; cada
  llamada cuenta como una de las peticiones de la corrida. [Tareas en segundo plano](jobs-and-shared.md).
- **Catálogo compartido (`shareCatalog`).** `"shareCatalog": false` en el manifiesto saca tu plugin de los datos anónimos de
  catálogo que Kino comparte para los plugins que usan el resolutor. [El manifiesto](manifest.md).
- **Catálogo enorme (`catalogLarge`).** `"catalogLarge": true`, junto a `catalog`, sube `kino.catalog` a 1.000.000 de ítems y
  512 MiB (sin `apiVersion` nuevo). [Catálogo](catalog.md).
- **`gunzip`** de `kino.crypto` puede inflar hasta 15 MB. [Límites](engine-limits.md).

## Kino 0.9.93: `apiVersion` 31 a 34, federación, cola de música, tema desde una imagen y resolutores { #v0993 }

!!! note "Disponible desde Kino 0.9.93"
    Los `apiVersion` 31, 32, 33 y 34 llegan juntos con Kino 0.9.93: un Kino anterior rechaza esos números e ignora
    `enhancements["31"]` a `enhancements["34"]`.

- **Federación (31).** `consumes` por autor (`"author"` en vez de `"repo"`), `kino.plugins.callAll` y
  `kino.plugins.providers`, y `origin` en una tarjeta para abrirla en el plugin que la dio. [El protocolo](protocol.md#consumes).
- **Gestionar y paquetes (31).** La capacidad `manage` (`kino.manage.updates`, `updateAll`) mantiene al día los otros plugins
  de tu autor; un plugin puede traer otros de su autor en su hoja de instalación; `go.uninstallPlugin` abre la pregunta de
  desinstalar de Kino. [El protocolo](protocol.md).
- **Color `success` (31).** Un rol de color más para las pantallas. [Pantallas](screen-components.md#colors).
- **Cola de música (32).** La capacidad `queue`, `kino.player.queue` (`list`, `add`, `remove`, `move`, `playAt`, `clear`; las
  escrituras solo desde un toque de la persona) y el export opcional `upNext`; `timeoutsMs.upNext` en el contrato.
  [Música y podcasts](music.md#queue).
- **Tema desde una imagen (33).** `go.applyImageTheme` ofrece una imagen como tema; nada cambia sin el sí de la persona.
  [Personaliza tu plugin](screen-forms.md#go-apply-image-theme).
- **Resolutores (34).** El rol `resolver` (la puerta `resolver`, llamada `resolve`), `consumes` por rol y `embed` en la
  respuesta de `resolve()` para que un resolutor instalado abra la página de un servidor. [Apps resolutoras](resolver.md).

## Kino 0.9.91: `apiVersion` 29 y 30, buscar y configurar otro plugin { #v0991 }

!!! note "Disponible desde Kino 0.9.91"
    Los `apiVersion` 29 y 30 llegan con Kino 0.9.91: un Kino anterior rechaza esos números.

- **`go.searchScreen`.** Abre la pantalla de búsqueda de Kino, vacía. [Pantallas](screen-forms.md#go-search-screen).
- **`go.relinkTelegram`.** Abre «Reautenticar Telegram» para un plugin con `identity` (el arreglo de un `not_available`).
  [Identidad](identity.md).
- **`kino.plugins.setup` y `setupStatus` (30).** Piden configurar otro plugin instalado, con el OK de la persona, y dicen cómo
  va. Nunca desde una tarea. [El protocolo](protocol.md#setup).

## Kino 0.9.90: `apiVersion` 28, la bóveda { #v0990 }

!!! note "Disponible desde Kino 0.9.90"
    El `apiVersion` 28 llega con Kino 0.9.90: un Kino anterior rechaza `"apiVersion": 28`.

- **La bóveda (`vault`).** Una capacidad declarativa que requiere `identity`: `await kino.vault.get()` lee el secreto propio
  del plugin sin que el plugin vea la bóveda. [La bóveda](vault.md).

Kino 0.9.89 y 0.9.92 no cambian el contrato de plugins.

## Kino 0.9.88: títulos listos por adelantado, en vivo por reloj, imágenes http en las pantallas { #v0988 }

!!! note "Disponible desde Kino 0.9.88"
    El `apiVersion` 27 (`clockLive`) llega con Kino 0.9.88: un Kino anterior rechaza `"apiVersion": 27` e ignora un bloque
    `enhancements["27"]`. Todo lo demás de aquí es aditivo, sin `apiVersion` nuevo: un Kino anterior ignora `resolveAhead`,
    nunca llama `prepare`, no tiene `kino.pluginApiVersion` ni `kino.screen.httpImages`, y descarta las imágenes http de una
    pantalla.

- **Dejar listo un título por adelantado.** El `"resolveAhead": true` del manifiesto deja que Kino llame `resolve` para una
  película o un episodio cuando la persona lleva unos 0,3 s en la página del título, y que reproduzca esa respuesta si
  aprieta reproducir dentro de 20 minutos; solo para un plugin cuyo `resolve` no puede preguntarle nada a la persona (un
  `"fetchHosts": "any"` aprobado y video desde cualquier servidor). [Dejar listo un título](contract.md#resolve-ahead).
- **Prepararse antes de reproducir.** El export opcional `prepare(ref)`, para un plugin cuyo `resolve` nunca debe correr
  para títulos que nadie reproduce (un cupo por cuenta, reproducciones contadas): Kino lo llama en el mismo momento e ignora
  su respuesta, así puede preparar una sesión o un token. 15 s, en segundo plano, una vez por `ref` cada 5 minutos, 6 por
  minuto; `node sdk/run.mjs . prepare <ref>`. [Prepararse antes de reproducir](contract.md#prepare).
- **En vivo por reloj (`apiVersion` 27).** Un stream en vivo puede llevar `clockLive`: la plantilla, la serie de duraciones
  y el ancla de un CDN que nombra sus segmentos con un reloj de medios, y Kino arma la ventana HLS él mismo, sin llamar a tu
  plugin mientras se ve. Kino lo lee de tu apiVersion efectivo, así que un `"enhancements": { "27": {} }` vacío lo enciende
  sin subir el tuyo. [En vivo por reloj](live-channels.md#clock-live).
- **`kino.pluginApiVersion`.** Tu apiVersion efectivo en este Kino: tu `apiVersion` o la clave más alta de `enhancements`
  aplicada. Revísalo, no `kino.apiVersion`, antes de enviar `clockLive`.
  [`kino.pluginApiVersion`](kino-api.md#plugin-api-version).
- **Imágenes http en las pantallas.** Las imágenes de una pantalla (una `Image`, la imagen y el logo de un `heroCard`, un
  `CircleAvatar`, los pósters de `titleCard`, `titleRail` y `titleGrid`) pueden ser http en un host público, como un póster
  del Inicio: se ven los logos de los canales de IPTV. Revisa `kino.screen.httpImages === true`; los `headers` siguen yendo
  solo con https. [Imágenes http](screen-components.md#http-pictures).
- **Identidad.** `kino.identity.telegram` da el `token` solo a las llaves de autor de `kinoIdentity.tokenAuthors`, ahora
  dos; cualquier otro autor recibe el `id` y, con un desafío, la atestación, donde Kino 0.9.87 respondía `permission_denied`.
  [Identidad](identity.md).
- **Pantallas.** En la TV el botón de un plugin mide 40 dp de alto con 14 dp a cada lado (eran 52 dp y 22 dp), y su propio
  `padding` reemplaza ese espacio ([Botones](screen-components.md#button)); cada destino de la `NavigationBar` de un
  `Scaffold` conserva su desplazamiento, como cada pestaña de un `TabBar` ([NavigationBar](screen-components.md#navigation-bar)).
- **Lo que ve la persona.** Una tarjeta de "Continuar viendo" abre la página del título, y la confirmación de instalación
  dice "Abrir &lt;name&gt;" cuando abre tu pantalla ([Lo que ve la persona](what-people-see.md#v0988)).

## Kino 0.9.87: temas que pintan, y los datos guardados del sitio en la ventana del navegador { #v0987 }

!!! note "Disponible desde Kino 0.9.87"
    Los temas llegan con `"apiVersion": 26`, que un Kino anterior rechaza entero; `collect.localStorage` y
    `doneWhen.localStorage` son aditivos dentro de apiVersion 20, así que un Kino anterior los ignora y responde sin
    `localStorage`.

- **Temas que pintan (`apiVersion` 26).** Un tema puede declarar `surfaces` (un relleno, un contorno y un resplandor para los botones,
  el menú, el riel, los botones redondos, las tarjetas, el aro de foco, el héroe y la barra de progreso), `style.gloss`, `layout` (un
  héroe enmarcado y un riel flotante, solo en la TV), `assets` (una imagen de fondo y una fuente que viajan en tu repositorio, con su
  hash comprobado al instalar), `background.image`, `typography.fontFamily`, y los tokens `shape.heroRadius` y `shape.railItemRadius`.
  Siete interruptores en Ajustes ▸ Experiencia visual dejan que la persona quite cada efecto por separado.
  [Superficies pintadas, capas y archivos](themes.md#level2).
- **`kino.visualBrowser`: el `localStorage` de la página.** `collect.localStorage: ["clave", …]` te entrega los valores de las claves
  que nombras, leídas de la página donde termina la ventana, y `doneWhen.localStorage` cierra la ventana cuando la página las guardó.
  La hoja lista las claves; `storeAs` sigue cubriendo solo las cookies. [Las reglas](visual-browser.md#rules) y
  [una receta](visual-browser.md#recipe-localstorage).

## Kino 0.9.85 y 0.9.86: streams protegidos en lista, y subtítulos con su propio texto { #v0985 }

- **ClearKey y una lista de opciones de DRM (`apiVersion` 24, Kino 0.9.85).** El `drm` de un stream puede ser una lista, la mejor
  opción primero, y un bloque puede ser `type: "clearkey"` con sus `keys`. En un teléfono con Widevine L1, una licencia rechazada por
  protección de salida se reintenta una vez en L1. Kino 0.9.85 también cambia el zoom del reproductor por un botón de formato de imagen.
- **Un subtítulo con su propio texto (`apiVersion` 25, Kino 0.9.86).** Una entrada `subtitles` de un stream puede llevar su propio
  `text` descifrado (con `format` `vtt` o `srt`, hasta 2.000.000 de bytes) en lugar de una `url`; Kino lo reproduce desde un archivo local.

## Kino 0.9.84: tarjetas para compartir, quién llama a una puerta y miniaturas { #v0984 }

!!! note "Disponible desde Kino 0.9.84"
    No hay `apiVersion` nuevo: un Kino anterior descarta `go.plugin`, ignora `openFrom` dentro de `enhancements["20"]`, no
    tiene `ctx` ni `kino.image` e ignora la operación `fullscreen`.

- **`go.plugin` (`apiVersion` 20).** Un botón de tu pantalla abre la pantalla de **otro** plugin, o su búsqueda, a partir de
  su repositorio: `{ plugin: { repo, route?, args?, query? } }`, solo desde la pulsación o el envío de la persona. Kino ofrece
  instalarlo si falta, respeta el candado +18, pregunta «¿Activar?» si está apagado, abre la `route` solo si el destino la
  lista en `openFrom.routes` y, si no, busca la `query` en ese plugin o abre su sección. [`go.plugin`](share.md#go-plugin).
- **`openFrom.routes` en el manifiesto (`apiVersion` 20, también en `enhancements["20"]`).** De 1 a 16 rutas de tu pantalla que
  las tarjetas de otros plugins pueden abrir; tu pantalla lee `route.args` en su evento `open`.
  [`openFrom`](share.md#open-from).
- **`ctx.caller` para los proveedores.** Cada exportación `proto_` recibe un segundo argumento, `ctx`, con el plugin que
  llama: `{ id, repo, name, adult }` (quita el `@ref` de `repo` antes de usarlo en `go.plugin`). [`ctx.caller`](share.md#ctx-caller).
- **`kino.image.thumbnail(url, { maxWidth?, maxBytes? })`.** Kino descarga una imagen con las reglas de red de tu plugin y
  responde un JPEG pequeño como `data:` (32 a 400 de ancho, 2.048 a 32.768 bytes, 20 por minuto). Revisa
  `typeof kino.image === "object"`. [`kino.image.thumbnail`](share.md#thumbnail).
- **Compartir en Kino Social.** Kino Social mostrará las tarjetas en una versión posterior; hasta entonces, un plugin comparte
  con la llamada `share` de su puerta `wall` (Kino 0.9.81 y Kino Social 0.9.7), que deja un borrador que la persona revisa y
  publica. [Compartir](share.md).
- **Pantalla completa.** La operación `ui` `{ fullscreen: true }` esconde la barra de título de Kino y las barras del
  teléfono para un lienzo de borde a borde, y `{ fullscreen: false }` las devuelve. Solo tu pantalla la cambia, así que dibuja
  tu propia salida; el Atrás del teléfono siempre cierra la pantalla. [Operaciones `ui` locales](screen-components.md#ui-ops).
- **La «Letra» también en los podcasts.** El botón «Letra» del reproductor de música sale también en los ítems `podcast`: la
  transcripción de un episodio, el texto de un audiolibro o de una lectura. [Letras](contract.md#lyrics).

## Kino 0.9.83: guardar dónde va la persona, el hueco del reproductor, e imágenes que necesitan un Referer { #v0983 }

!!! note "Disponible desde Kino 0.9.83"
    Un Kino anterior rechaza `"apiVersion": 22` y `23`, e ignora los `headers` de una `Image`.

- **Guardar dónde va la persona (`apiVersion` 22).** La capacidad `progress` y `kino.progress` (`set`, `get`, `list`, `clear`):
  Kino guarda hasta dónde va la persona en un capítulo o un libro, por perfil, sincronizado entre sus aparatos y en las copias
  de seguridad; `resume` son hasta 1024 bytes de tu propio JSON que Kino nunca lee. **Kino no dibuja nada**: tu plugin arma su
  propio estante "Seguir leyendo" con `list`. Sin línea de consentimiento; se rechaza en un trabajo que corre para otro perfil;
  se puede declarar en `enhancements["22"]`. [Guardar dónde va la persona](progress.md).
- **El hueco del reproductor (`apiVersion` 23).** La capacidad `playerSlot` y el bloque `slot` del manifiesto: hasta tres
  elementos pequeños (un texto, un ícono, una imagen, un botón) en la esquina superior derecha del reproductor de la TV, en
  películas, series y canales de En vivo, que llena tu export `playerSlot(context)` y que se aprietan con
  `playerSlotAction({ id, context })`. Los elementos `overlay` salen con los controles; uno `fixed` se queda y le pregunta a
  la persona en rojo, en cada aparato. El ejemplo es un reloj. Un texto también puede decir su `size`, `weight`, `color` y
  `background`, y cualquier elemento su `left` y `top`, para que la persona vista el reloj desde los ajustes del plugin (la
  zona horaria incluida). [El hueco del reproductor](player-slot.md).
- **La tipografía nueva de Kino, tus pantallas sin cambios.** Las pantallas propias de Kino pasan a pesos más livianos en
  esta versión; las pantallas de los plugins conservan la escala de texto con la que se diseñaron (los encabezados siguen en
  negrita), así que nada cambia en tu pantalla.
- **Imágenes que necesitan un Referer.** Una `Image` acepta `headers: { Referer?, User-Agent? }` (sin `apiVersion` nuevo), que
  se envían solo cuando el host de la imagen, y el del Referer, están en los `hosts` de tu manifiesto: lectores de manga cuyas
  imágenes le responden 403 a cualquier otro. [Imágenes que necesitan un Referer](screen-components.md#image-headers).

## Kino 0.9.82: archivos del aparato, deslizar y bordes de temas { #v0982 }

- **Archivos del aparato (`apiVersion` 21).** La capacidad `files` y `kino.files`: la persona elige archivos o una carpeta, el
  plugin recibe handles opacos, los lee por rangos o los reproduce con `kino-file:<id>`. No sube nada. [Archivos del aparato](files.md).
- **Deslizar.** `onSwipeLeft` y `onSwipeRight` en cualquier nodo (sin `apiVersion` nuevo; un Kino anterior los ignora); en la TV
  responden a Derecha e Izquierda cuando el foco no tiene más a dónde ir. [Deslizar](screen-components.md#swipe-actions).
- **Imágenes `data:`.** Una `Image` acepta `data:image/png|jpeg|webp|gif;base64,…` de hasta 200.000 caracteres (la portada de un
  libro leída de su archivo). Un Kino anterior dibuja el `fallback`. [Image](screen-components.md#image).
- **Barras y héroes.** `AppBar` y `TabBar` aceptan `divider: false`; `heroCard` acepta `logo` (https) y `h` (alto); `dense` también
  aprieta la barra en la TV (8 dp); las pestañas de la TV son texto con una línea bajo la elegida.
- **Temas de la app.** Bordes opcionales (`colors.border` y `shape.dialogBorder`, `menuBorder`, `headerBorder`, `cardBorder`,
  `panelBorder`), `logo.decor` y fondos claros cuando el tema trae su propio texto legible. [Temas de la app](themes.md).

## Kino 0.9.81: una sola barra compacta y bloques de lector para las pantallas { #screens-reader }

!!! note "Sin `apiVersion` nuevo"
    Estas funciones de pantalla son aditivas: necesitan la versión de Kino que las trae y nada en el manifiesto. Un Kino
    que no conoce una propiedad la ignora (un `AppBar` dibuja dos barras con su altura normal, una `Image` lee todo `fit`
    como `cover`). `mergeWithKinoBar` y `onBack` son las funciones de `apiVersion` 19 que se documentan abajo.

- **Recomendado para cada pantalla: una sola barra compacta.** Pon `mergeWithKinoBar: true` y `dense: true` en el `AppBar` de
  cada pantalla, con un `leading` que sea una salida real (`{ close: true }` en la portada). En un celular es una barra de
  56 dp en vez de unos 150 dp de encabezado; la TV ignora `dense` y un panel del reproductor ignora las dos.
  [Una sola barra compacta](screen-components.md#one-compact-bar).
- **`AppBar`**: `dense` (4 dp arriba y abajo de la fila en un celular) y `mergeWithKinoBar` (una barra: tu `leading` donde
  estaba Cerrar, tu `title` donde estaba el nombre del plugin). **`Scaffold`**: `onBack` (Atrás te lo envía a ti en vez de
  salir). [AppBar](screen-components.md#app-bar).
- **Lectores (manga, cómics, documentos largos)**: `Image` `fit` (`cover`, `contain`, `width`), `focus` y cualquier `w:h` en
  `aspect`; `SingleChildScrollView` `zoom` y `onScroll`; `pages` `reverse` (de derecha a izquierda) y `progress`
  (`segments`, `bar`, `none`; hasta 250 páginas con `bar` o `none`). [Scroll](screen-components.md#scroll),
  [Image](screen-components.md#image), [pages](screen-components.md#pages).
- **Rutas**: `route.name` es `"main"` cuando la pantalla se abre sin una ruta (el Home de Kino, una tarjeta, el menú).
  [Rutas](screen-forms.md#routes).
- **Seis recetas nuevas**: [una vista de búsqueda que Atrás cierra primero](screen-reference.md#recipe-search-back),
  [un lector](screen-reference.md#recipe-reader), [un carrusel](screen-reference.md#recipe-carousel),
  [una tarjeta del Home de Kino que abre tu pantalla](screen-reference.md#recipe-home-opens-screen),
  [buscar dentro del campo](screen-reference.md#recipe-search-field) y
  [filtros en una hoja inferior](screen-reference.md#recipe-filter-sheet).

- **Los tipos de plugin son dinámicos**: un tipo nuevo en una entrada del catálogo, de una tienda o en un manifiesto (`manga`,
  `audio-books`: de 2 a 24 letras minúsculas, dígitos y guiones, empezando por una letra) aparece solo como chip de filtro,
  con el nombre sacado de su id. Decláralo en la entrada del catálogo: un Kino anterior a la regla rechaza un manifiesto que
  nombra un tipo nuevo. [`categories`](manifest.md).

## Kino 0.9.81: `apiVersion` 20, plugins que se usan entre sí y una ventana de navegador que la persona maneja { #v20 }

!!! note "Disponible desde Kino 0.9.81"
    El `apiVersion` 20 llega con Kino 0.9.81. Todo Kino anterior rechaza un manifiesto con
    `"apiVersion": 20` con «Este plugin necesita una versión más nueva de Kino»; un `provides` o un `consumes` dentro de
    `enhancements["20"]`, en cambio, ahí se ignora. `contract.json` dice `maxApiVersion` 20.

| Novedad | Desde | Cómo saberlo |
| --- | --- | --- |
| `provides` en el manifiesto: hasta 4 **puertas** que otros plugins pueden usar, cada una con llamadas y flujos, que responden las exportaciones `proto_<puerta>_<nombre>` | `apiVersion` 20, o `enhancements["20"]` con cualquier `apiVersion` | un Kino anterior rechaza el `apiVersion` 20 e ignora el enhancement |
| `consumes` en el manifiesto y `kino.plugins.call(alias, llamada, arg)`: usar la puerta de otro plugin a través de Kino, con siete códigos de error | lo mismo | `typeof kino.plugins === "object"` |
| Flujos: `state.protocol.<alias>.<flujo> = true` en una pantalla y el evento `protocol` en `screenEvent` | `apiVersion` 20, con `screen` | lo mismo |
| Un plugin que solo tiene `provides`: sin capacidades, `"hosts": []` | `apiVersion` 20 | un Kino anterior rechaza el `apiVersion` 20 |
| Un consumidor solo de pantalla (un `consumes` no vacío, `capabilities` exactamente `["screen"]`): `"hosts": []` | `apiVersion` 20 | un Kino anterior rechaza el `apiVersion` 20 |
| `visualBrowser` en el manifiesto y `kino.visualBrowser.open`: una ventana web que la persona ve y maneja (para iniciar sesión, resolver una verificación), con la hoja de consentimiento propia de Kino en cada apertura | `apiVersion` 20, o `enhancements["20"]` con cualquier `apiVersion` | `kino.visualBrowser` es `undefined` en un Kino anterior; `kino.visualBrowser.available` es `false` sin WebView |
| `storeAs.spill`: una lista de cookies de más de 500 caracteres se reparte en hasta 3 ajustes `password` más, en un solo guardado; y el `timeoutMs` propio de la ventana reemplaza el límite de tiempo de la llamada que la abrió mientras está abierta | `apiVersion` 20, con `visualBrowser` | lo mismo |
| `storeAs.thenEvent`: cuando Kino escribe las cookies en un ajuste `password`, le envía a tu pantalla abierta un evento que tú eliges | `apiVersion` 20, con `screen` | lo mismo |
| La línea de consentimiento «Usa datos de &lt;proveedor&gt; (&lt;resumen de la puerta&gt;)» en la hoja de instalación de un consumidor | Kino 0.9.81 | — |

- **El protocolo entre plugins**: un plugin abre puertas (TMDB 1.3.0 y posteriores abre `movies`), otro las usa (el juego
  [Cine Trivia](https://github.com/kinotvapp/kino-plugin-cine-trivia)). Kino es el único intermediario: revisa cada petición con
  rigor y cada respuesta con holgura contra los tipos que declaró el proveedor, máximo 64 KB en cada sentido, 10 s por llamada
  y 30 llamadas en cualquier ventana de 10 s por puerta. El contenido 18+ nunca llega a un plugin que no es 18+, los secretos
  sellados no pasan nunca y nada se instala solo: el consumidor ofrece al proveedor con `go.installPlugin`.
  [Protocolo entre plugins](protocol.md).
- **El kit**: `node sdk/run.mjs --provider <carpeta>` responde las llamadas de un consumidor desde un proveedor en tu
  computador; `screenEvent protocol <alias>.<flujo>` consulta un flujo una vez. [Probar sin conexión](protocol.md#kit).
- **Una ventana de navegador que la persona maneja**: con `"visualBrowser": true`, `kino.visualBrowser.open({ url, title, doneWhen, collect,
  userAgent, timeoutMs })` abre sobre tus propios `hosts` una ventana web que la persona ve y usa, en teléfono y tableta Android y, de forma
  experimental, en Android TV. Kino pregunta en su propia hoja en cada apertura, empieza con un almacén de cookies limpio, devuelve cookies,
  el HTML de la página o su última dirección y, con `collect.storeAs`, escribe las cookies directo en uno de tus ajustes `password`
  (`thenEvent` le avisa a tu pantalla cuándo). La receta "Vincular cuenta" está en [la página](visual-browser.md#recipe-link); `enhancements`
  ahora puede llevar `visualBrowser`. [Una ventana de navegador que la persona maneja](visual-browser.md).

## Kino 0.9.81: `apiVersion` 19, letras y `go.installPlugin` { #v19 }

!!! note "Disponible desde Kino 0.9.81"
    El `apiVersion` 19 llega con Kino 0.9.81. Todo Kino anterior rechaza un
    manifiesto con `"apiVersion": 19` con «Este plugin necesita una versión más nueva de Kino». `contract.json` dice `maxApiVersion` 19.

| Novedad | Desde | Cómo saberlo |
| --- | --- | --- |
| La capacidad `lyrics` y la exportación `lyrics(query)`: la letra sincronizada o en texto plano de una canción, para la «Letra» del reproductor de música | `apiVersion` 19 | un Kino anterior rechaza el `apiVersion` 19 |
| `go.installPlugin`: un botón en tu pantalla que abre la hoja de instalación propia de Kino para el repositorio de otro plugin | `apiVersion` 19, con `screen` | por debajo de 19 el `go` se descarta, con registro |
| `recommends` en el manifiesto e `installed` en `screen` y `screenEvent`: si cada plugin recomendado está instalado ahora | Kino 0.9.81, con cualquier `apiVersion` | un Kino anterior ignora el campo; `installed` no llega |

- **Letras**: un plugin responde `{ synced?, plain?, label?, instrumental?, matchDurationMs? }` para la canción que suena; la
  persona elige la fuente cuando varios plugins responden. [Letras para el reproductor de música](contract.md#lyrics).
- **Instalar otro plugin desde el tuyo**: `go.installPlugin` abre la hoja de instalación de siempre de Kino encima de tu
  pantalla, y solo el Instalar de la propia persona lo instala; con `recommends`, tu pantalla sabe cuáles de esos plugins
  están instalados y Kino la vuelve a dibujar cuando eso cambia. [`go.installPlugin`](screen-forms.md#go-install-plugin).
- **Pantallas**: `Scaffold.onBack` y `AppBar.mergeWithKinoBar` son funciones de `apiVersion` 19 ([una sola barra compacta](screen-components.md#one-compact-bar)),
  y un `TextField` esconde el teclado cuando se envía.

## Kino 0.9.81: `apiVersion` 18, temas de la app { #v18 }

!!! note "Disponible desde Kino 0.9.81"
    `apiVersion` 18 llega con Kino 0.9.81. Todo Kino anterior rechaza un
    manifiesto con `"apiVersion": 18` con «Este plugin necesita una versión más nueva de Kino». `contract.json` dice
    `maxApiVersion` 18.

| Función | Desde | Cómo saberlo |
| --- | --- | --- |
| `appThemes` en el manifiesto: de 1 a 8 temas para toda la app, como datos (39 tokens, un fondo, `tv`/`phone`, `adjustable`, `pluginColors`) | `apiVersion` 18 | un Kino más viejo rechaza `apiVersion` 18; por debajo de 18 el campo se ignora |
| El `price` de un tema (`kinos` de 1 a 1000, `payTo` la cuenta de kinos del autor, 64 hex), que se compra una vez por cuenta en la hoja propia de Kino | `apiVersion` 18 | lo mismo |
| La `experience` de un tema (`"light"` o `"full"`), que se pregunta con el consentimiento de la persona al activar el tema | `apiVersion` 18 | lo mismo |
| El `logo` vectorial de un tema (`wordmark`, `mark`) en el menú, la cabecera y el riel del TV | `apiVersion` 18 | lo mismo |
| `go.useTheme` y `go.setExperience` en la pantalla propia del plugin; `activeTheme` en `screen` y `screenEvent` | `apiVersion` 18, con `screen` | lo mismo |
| La categoría `themes` de la tienda; `"hosts": []` en un plugin que solo trae `appThemes` | `apiVersion` 18 para `hosts: []` | lo mismo |

- **Temas de la app**: un plugin puede cambiar el aspecto de toda la app (colores, fondo, esquinas, tamaño del texto, sombras,
  movimiento, tamaño de los controles del reproductor, su propio logo). Kino mantiene los pares de legibilidad (texto 4,5:1,
  acento y foco 3:1, un fondo oscuro por ahora), deja que mande el aparato (efectos reducidos, esquinas redondeadas apagadas) y
  nunca cambia sus pantallas de decisión, la puerta de entrada ni la pantalla de inicio. La persona elige un tema por perfil en
  Ajustes ▸ Apariencia, ajusta lo que el autor permite, y la elección se sincroniza. [Temas de la app](themes.md).
- **Vender un tema**: con `price`, Kino le pide a la persona comprarlo antes de activarlo, le muestra el precio y su saldo, y le
  paga al autor; el plugin no necesita la capacidad `coins` y nunca ve la compra. [Temas con precio](themes.md#price).
- **Pantallas**: un botón en la pantalla propia del plugin activa o desactiva uno de sus temas (`go.useTheme`, con el aviso de
  Kino «Tema aplicado») o pide la experiencia ligera o completa (`go.setExperience`, Kino pregunta antes). `screen` y
  `screenEvent` reciben `activeTheme`. [`go.useTheme`](screen-forms.md#go-use-theme).

## Kino 0.9.81: `apiVersion` 17, tu mes en Kino, trabajos por perfil y más pantallas { #v17 }

!!! note "Disponible desde Kino 0.9.81"
    `apiVersion` 17 llega con Kino 0.9.81. Una versión anterior
    rechaza un manifiesto con `"apiVersion": 17` con «Este plugin necesita una versión más nueva de Kino». `contract.json`
    dice `maxApiVersion` 17.

| Función | Desde | Cómo saberlo |
| --- | --- | --- |
| `kino.library.stats`: los números de un mes (`month` como `yyyy-mm`, el actual por defecto), nada más fino; `top` de hasta 20 títulos; comparte las 30 llamadas por minuto de `watched` y `saved`; nunca +18 | `apiVersion` 17, con la capacidad `library` | un Kino más viejo rechaza `apiVersion` 17 |
| Trabajos con `perProfile` | `apiVersion` 17 | lo mismo |
| `kino.tmdb` dentro de un trabajo | `apiVersion` 17 | lo mismo |
| Corridas de IA de 60 s y 20 peticiones | `apiVersion` 17, con `ai` aprobada | lo mismo |
| El widget `pages` y el estilo de texto `hero` | `apiVersion` 17 | lo mismo (un Kino anterior dibuja `hero` como `p`) |
| Las respuestas `share` y `enableJob` | `apiVersion` 17 | lo mismo |
| `go.search` con `"scope": "all"` y `go.syncProvider` | `apiVersion` 17 | lo mismo |

- **Tu mes en Kino**: `kino.library.stats` deja leer los hábitos de un mes de la persona (agregados, no filas) con su
  aprobación de `library`. [Salas, biblioteca y control del reproductor](rooms.md).
- **Trabajos por perfil**: un trabajo con `perProfile` corre una vez por cada perfil del aparato. El consentimiento es una
  fila propia de Kino (cada perfil puede quedar fuera), el trabajo entrega su resultado con `kino.shared` y se salta el
  trabajo si ya llegó uno fresco. Un manifiesto con `perProfile` y un `apiVersion` menor se rechaza. [Trabajos, resultados
  compartidos e IA](jobs-and-shared.md).
- **`kino.tmdb` en un trabajo** y **más espacio para la IA**: un plugin con `ai` aprobada tiene corridas de 60 s y 20
  peticiones (antes, 20 s y 10). [Trabajos, resultados compartidos e IA](jobs-and-shared.md).
- **Pantallas**: el widget `pages` (páginas a pantalla completa bajo la barra de progreso de Kino, que se pasan con el dedo en
  el celular y con Izquierda y Derecha en el TV), el estilo de texto `hero` (un número grande, un paso encima de `h1`), la
  respuesta `share` (Kino dibuja un nodo como imagen y abre el menú de compartir del sistema, solo tras un toque de la
  persona), la respuesta `enableJob` (enciende la fila de Kino de un trabajo, solo tras un toque), `go.search` con
  `"scope": "all"` (la búsqueda normal de Kino en todas las fuentes) y `go.syncProvider` (abre los ajustes del proveedor de
  sincronización). [Pantallas](screens.md) y [componentes](screen-components.md).

## Kino 0.9.78: `apiVersion` 16, monedas de Kino, y `kino.sync.setActive` { #v16 }

!!! note "Disponible con Kino 0.9.78"
    `apiVersion` 16 y `kino.sync.setActive` llegan con Kino 0.9.78. Una versión anterior rechaza un manifiesto con
    `"apiVersion": 16`.

| Función | Desde | Cómo saberlo |
| --- | --- | --- |
| La capacidad `coins` y `kino.coins.balance()` / `kino.coins.give({ to, postId })` | `apiVersion` 16 | `typeof kino.coins === "object"` |
| `kino.sync.active()` y `kino.sync.setActive(on)`, con la capacidad `syncProvider` | Kino 0.9.78, con cualquier `apiVersion` del manifiesto | `typeof kino.sync.setActive === "function"` |

- **Monedas de Kino** (`coins`): las monedas de Kino son una moneda gratuita compartida por todo Kino: la persona gana 1 cada
  10 minutos que ve, hasta 20 por día UTC, y las regala de una en una. `kino.coins.balance()` responde
  `{ balance, earnedToday, capToday }` y `kino.coins.give({ to, postId })` regala UNA moneda a la cuenta `to` por la
  publicación `postId`. Es una capacidad declarativa que no va sola, no se ofrece con `enhancements` y se aprueba con una
  línea de consentimiento en rojo. Si la persona apaga las monedas en los ajustes de Kino, el plugin no debe mostrar nada de
  ellas. El cliente de Kino habla con el servicio de monedas: tu plugin nunca conoce su dirección ni su sesión.
- **Cambiar de proveedor desde el plugin**: `kino.sync.active()` dice si este plugin es el proveedor de sincronización de
  este aparato y `kino.sync.setActive(on)` lo cambia. Encender pregunta a la persona con el diálogo de Kino (rechazar
  responde `false` y no cambia nada); apagar no pregunta y vuelve a la sincronización local de Kino. Solo corre desde un
  toque de la persona, nunca desde un trabajo. No es un `apiVersion`: detéctalo con
  `typeof kino.sync.setActive === "function"`. [Proveedores de sincronización](sync-providers.md).

## Kino 0.9.77: `apiVersion` 15, identidad, avisos y tiendas de plugins { #v15 }

!!! note "Disponible con Kino 0.9.77"
    Disponible con Kino 0.9.77. Una versión anterior rechaza estos
    plugins con «Este plugin necesita una versión más nueva de Kino»; ninguna de las novedades se ofrece con
    `enhancements`.

Documentado el 2026-10-29. `contract.json` dice `maxApiVersion` 15; `apiVersion` 15 llega con Kino 0.9.77. El kit de Node ya lo conoce todo ([Probar en local](test-locally.md#api15)).

| Función | Desde | Cómo saberlo |
| --- | --- | --- |
| La capacidad `identity` y `kino.identity.telegram` | `apiVersion` 15 | `typeof kino.identity === "object"` |
| La capacidad `notifications`, `kino.notifications.post` y `clear` | `apiVersion` 15 | `typeof kino.notifications === "object"` |
| La capacidad `pluginStore`, el bloque `pluginStore` del manifiesto y los exports `storeSync`, `storeList` y `storeSearch` | `apiVersion` 15 | un Kino más viejo rechaza `apiVersion` 15 |
| `season` y `episode` en `kino.library.watched()` de una serie | Kino 0.9.77, con la capacidad `library` | los campos solo están en una serie vista |

- **Identidad**: el servidor de tu plugin sabe quién es la persona sin un registro, con un seudónimo por plugin y un token
  firmado, ligado a este aparato y a tu código con un desafío. Solo responde a plugins firmados con la llave de autor de
  Kino. [Identidad](identity.md).
- **Avisos**: tu plugin deja avisos cortos en la campanita de Inicio, desde una pantalla o su trabajo en segundo plano.
  [Avisos en la campanita](notifications.md).
- **Tiendas de plugins**: un plugin que es una **fuente de plugins** para la tienda de Kino (local, con una lista que
  entrega en segundo plano, o en vivo, con su propia API). Kino pinta la tienda desde un índice local, mezcla las tiendas,
  aplica su lista de bloqueo y el código +18, y instala con su hoja de consentimiento. La vista de la tienda tiene las pestañas «De Kino», «De la comunidad» e «Instalados»; un ícono de recargar termina con un aviso. Un plugin por `id` en todas las tiendas; una tienda cuyas filas perdió Kino se sincroniza desde cero (sin `since` ni `state`: responde la lista completa); la lista de bloqueo se refresca con cada sincronización. Con **Kino Plugins**, la tienda que
  viene en la app, la app ya no busca en GitHub por su cuenta. [Tiendas de plugins](plugin-stores.md) y dos
  [tiendas de ejemplo](store-examples.md); `node sdk/init.mjs mi-tienda --store local|live`.
- **La biblioteca**: una serie vista trae `season` y `episode`. [Salas, biblioteca y control del reproductor](rooms.md#library).

## Kino 0.9.74: `apiVersion` 14, pantallas del plugin { #v14 }

!!! note "Disponible con Kino 0.9.74"
    Disponible desde Kino 0.9.74. Una versión anterior de Kino rechaza estos
    plugins con «Este plugin necesita una versión más nueva de Kino»; para seguir llegando a quien tiene una versión
    anterior usa `enhancements` (ver [Pantallas sin subir tu apiVersion](enhancements.md)).

Documentado el 2026-10-28. **`apiVersion` 12, 13 y 14 llegan juntos con Kino 0.9.74**:
`contract.json` dice `maxApiVersion` 14 y `apiVersionFromApp` da 0.9.74 para las tres. El kit de Node ya lo
conoce todo ([Probar en local](test-locally.md#api14)).

| Función | Desde | Cómo saberlo |
| --- | --- | --- |
| La capacidad `screen`, los exports `screen` y `screenEvent` y el bloque `screen` del manifiesto | `apiVersion` 14 | `kino.screen` es `undefined` en un Kino anterior |
| `playerPanelTab` (una pestaña en el panel del reproductor de cualquier título, también en canales en vivo con `"kinds": ["live"]`), el panel en modo pantalla y el panel fijo | `apiVersion` 14 | un Kino más viejo rechaza `apiVersion` 14 |
| `library`, `playerControl` y `room` (`kino.library`, `kino.room`) | `apiVersion` 14 | lo mismo |
| `schedule` (el bloque `jobs` y el export `job`), `shared` (`kino.shared`) y `ai` (`kino.ai`) | `apiVersion` 14 | lo mismo |
| `unlockWith` en un `toggle` o un `select` | `apiVersion` 14 | por debajo la clave se ignora |
| `maxBytes` y `stopAt` en `kino.fetch`, `r.truncated` | `apiVersion` 14 | por debajo las opciones se ignoran |
| El bloque `enhancements` del manifiesto | Kino 0.9.74, con cualquier `apiVersion` | un Kino anterior lo ignora |
| `kino.qr.scan` desde un `screenEvent` que sigue a un toque de la persona | `apiVersion` 14 | — |
| Exportar e importar un plugin como archivo `.kinoplugin` | Kino 0.9.74, cualquier `apiVersion` | nada que revisar |

- **Pantallas**: tu plugin dibuja una pantalla completa dentro de Kino con un árbol JSON de componentes al estilo
  Flutter (`Scaffold`, `AppBar`, `TabBar`, `ListTile`, `Card`, formularios, el nodo `settings`, tablas, acordeones,
  ventanas emergentes ancladas, toasts, banners, las tarjetas y filas de pósteres de Kino), con valores por tamaño, en el
  celular y en el TV desde el mismo árbol. Kino guarda el estado, valida el árbol y descarta lo que está mal sin cerrarse.
  [Pantallas](screens.md), y el catálogo: [diseño, contenido y acciones](screen-components.md),
  [formularios, ventanas y navegación](screen-forms.md), [estado, estilo y recetas](screen-reference.md).
- **Panel del reproductor**: el panel puede usar el kit de pantallas, una pestaña puede ir en el panel del título de
  otro plugin o de un canal en vivo, y el panel se puede fijar al lado del video.
  [Panel del reproductor](player-panel.md#screen-kit).
- **Salas, biblioteca y control del reproductor**: `kino.room` abre salas por internet alojadas en el aparato de la
  persona, `kino.library` lee lo que vio y guardó, `playerControl` deja pausar y mover el video desde el panel.
  [Salas, biblioteca y control del reproductor](rooms.md).
- **Trabajos en segundo plano, resultados compartidos e IA**: `job(ctx)` corre cada cierto tiempo, `kino.shared`
  sincroniza unos pocos resultados entre los aparatos de la persona, `kino.ai.ask` le hace una pregunta corta a la IA de
  texto de Kino. [Trabajos, resultados compartidos e IA](jobs-and-shared.md).
- **Sin subir tu apiVersion**: `enhancements` ofrece todo esto a quien tiene Kino 0.9.74 y deja tu plugin igual para
  los demás. [Pantallas sin subir tu apiVersion](enhancements.md).
- **Un ajuste que guarda el código +18**: `"unlockWith": "adultCode"`. [Formulario de ajustes](settings-form.md#unlock-with).
- **Leer solo la cabecera de una página**: `kino.fetch` con `maxBytes` y `stopAt`. [API kino](kino-api.md#fetch).
- **Un plugin como archivo**: Kino exporta un plugin instalado como `.kinoplugin` y lo importa como plugin local.
  [Exportar e importar un plugin](plugin-files.md).
- **Plugins más grandes**: `src/` empaquetado con esbuild, con `check:built`. [Estructurar un plugin grande](structure.md).
- **Ejemplos**: [kino-plugin-ui-gallery](https://github.com/kinotvapp/kino-plugin-ui-gallery),
  [kino-plugin-news](https://github.com/kinotvapp/kino-plugin-news) (Solo noticias) y
  [kino-plugin-watch-party](https://github.com/kinotvapp/kino-plugin-watch-party) (Party Chat).

## Kino 0.9.74: `apiVersion` 13, sockets, bytes e imágenes que sirve el plugin, un catálogo, códigos QR { #v13 }

(Publicada el 29 de octubre de 2026.) **`apiVersion` 13 = Kino 0.9.74, junto con `apiVersion` 12**
([abajo](#v0974)). El contrato (`contract.json`) dice `maxApiVersion` 13 y `apiVersionFromApp`
da 0.9.74 para las dos. Todo Kino anterior a 0.9.74 rechaza un manifiesto con `"apiVersion": 13` ("Este plugin necesita
una versión más nueva de Kino"), así que declara 13 solo si usas una de sus funciones. El kit de
Node ya lo conoce todo.

| Función | Desde | Cómo saberlo |
| --- | --- | --- |
| La capacidad `socket` y `kino.ws` (frames `hex`/`base64`) | `apiVersion` 13 | no hay nada que revisar: un Kino más viejo rechaza `apiVersion` 13 |
| La capacidad `byteSource`, los streams `{ source: "plugin", handle, size, mime }` y el export `read` | `apiVersion` 13 | lo mismo |
| La capacidad `storageLarge` (`kino.storage` de 16 MB, solo en el aparato) | `apiVersion` 13 | lo mismo |
| La capacidad `catalog` y `kino.catalog` | `apiVersion` 13 | lo mismo |
| La capacidad `qrScan`, `kino.qr.scan` y el tipo de ajuste `qr` | `apiVersion` 13 | lo mismo |
| La capacidad `imageSource`, las imágenes `{ source: "plugin", handle }` y el export `image` | `apiVersion` 13 | lo mismo |
| `kino.crypto.aesIge`, `aesIgeVerify`, `modPow`, `gunzip`, `convert` | Kino 0.9.74 (`kino.apiVersion` 13), con cualquier `apiVersion` en el manifiesto | `typeof kino.crypto.convert === "function"` |
| `"sync": false` en un ajuste `password` (se queda en este aparato) | `apiVersion` 13 | nada que revisar: un Kino más viejo ignora la clave y sincroniza la contraseña |
| Las respuestas de `kino.*` con `await` se liberan cuando tu código las tiene; recolección de basura después de una llamada que pasa la mitad de los 64 MB; `atob`/`btoa` más rápidos | Kino 0.9.74, cualquier `apiVersion` | nada que revisar |

- **Sockets** (`socket`): `kino.ws.open("wss://…")` a un host que declaras, solo por el puerto 443, máximo 4 sockets,
  8 MiB en cola por socket, 786.000 bytes por frame; frames como `Uint8Array` o, mucho más rápido, como textos
  `hex`/`base64`. [Sockets y bytes del plugin](bytes.md#ws).
- **Bytes que sirve el plugin** (`byteSource`): `resolve()` responde un stream sin URL y Kino le pide a tu `read` 1 MiB a
  la vez, lo reproduce en su reproductor y lo envía a Chromecast y DLNA desde el teléfono. Un ejemplo completo sobre un
  WebSocket, con su prueba: [Sockets y bytes del plugin](bytes.md#example).
- **Un catálogo propio** (`catalog`): `kino.catalog` guarda hasta 100.000 ítems en un archivo SQLite por plugin y busca
  en ellos (cada palabra, sin mayúsculas ni tildes, sin SQL de tu lado); solo en el aparato, nunca se sincroniza, no va
  en las copias de seguridad. **`storageLarge`** deja `kino.storage` en 16 MB para unos pocos valores grandes, también
  solo en el aparato. [Catálogo y almacenamiento grande](catalog.md).
- **Códigos QR**: el tipo de ajuste `qr` dibuja un QR con lo que devuelve tu `settingsStatus()` y lo refresca cada
  `refreshMs`; `kino.qr.scan()` (`qrScan`) abre el lector de cámara del teléfono desde una acción de los ajustes o del
  panel. Una receta de inicio de sesión entre dos aparatos: [Códigos QR](qr.md#recipe).
- **Imágenes del plugin** (`imageSource`): un `poster`, un `backdrop`, un `still` o la `image` del encabezado de una
  sección puede ser `{ source: "plugin", handle }`; Kino le pide los bytes a tu export `image` (máximo 256 KB, JPEG, PNG o
  WebP) cuando la tarjeta aparece en pantalla, una a la vez, nunca mientras se reproduce uno de tus streams de bytes.
  [Imágenes del plugin](images.md).
- **Operaciones de bytes en `kino.crypto`**: AES-256-IGE, un descifrado revisado con su MAC SHA-256 en una sola llamada,
  `modPow` de números grandes, `gunzip` y un `convert` nativo entre `utf8`, `hex` y `base64`.
  Dependen de la versión de Kino, no de tu manifiesto
  (Kino 0.9.74 tiene las cinco, un Kino más viejo ninguna): revisa cada una.
  [Operaciones de bytes](bytes.md#crypto).
- **El kit**: `run.mjs . resolve` acepta streams de bytes, `run.mjs --size <bytes> . read …` y `run.mjs --out <archivo> .
  image …` llaman tus exports como Kino (`askRead`, `askImage` desde las pruebas), e `init.mjs --with
  byteSource,images,catalog,socket` arma un plugin de apiVersion 13. [Probar en local](test-locally.md#api13).
- **Una contraseña que se queda en un aparato**: un ajuste `password` puede decir `"sync": false` (una contraseña de
  verificación en dos pasos que se manda una vez y se borra): nunca se envía a un aparato emparejado, no va en copias de
  seguridad ni en kits. [Formulario de ajustes](settings-form.md#sync-false).
- **Memoria del motor** (Kino 0.9.74, cualquier `apiVersion`): la respuesta de una llamada `kino.*` con
  `await` ya no se queda en tus 64 MB hasta que se cierra el sandbox, y Kino recoge la basura después de una llamada que
  deja el motor por encima de la mitad de su límite. [Cómo vive tu código](engine-limits.md#lifecycle).

### Agregado a apiVersion 13 el 2026-10-25: proveedores de sincronización y el formulario de ajustes { #v13-2026-10-25 }

Sigue siendo `apiVersion` 13 y Kino 0.9.74, agregado para el proveedor de sincronización con
cuenta [Sync-Gram Cuenta](sync-providers.md#examples). Un Kino más viejo rechaza `apiVersion` 13, así que no hay nada
que revisar.

| Función | Desde |
| --- | --- |
| `syncProvider` (o `subtitles`, `tracking`, `segments`) junto a `socket`, `storageLarge`, `catalog` y `qrScan` no necesita `resolve`, `search` ni `home` | `apiVersion` 13 |
| El `setSettings` de una acción puede llenar uno de tus propios ajustes `password` | `apiVersion` 13 |
| `sync.provision` puede nombrar una contraseña con `"sync": false`, un secreto de un solo uso para el aparato nuevo | `apiVersion` 13 |
| `sync.generateKey: true`: Kino crea él mismo el valor de `keySecret` | `apiVersion` 13 |
| Una respuesta de `settingsStatus` puede llevar `hide: [claves de ajustes]`; un ajuste `qr` sin texto no dibuja nada | `apiVersion` 13 |
| Un ajuste `text` puede decir `"sync": false` | `apiVersion` 13 |

- **Independiente con espacio de ejecución**: un proveedor de sincronización que habla por un WebSocket declara
  `["syncProvider", "socket"]` (y `storageLarge`, `catalog` o `qrScan` si los necesita) y sigue sin exportar `resolve`,
  `search` ni `home`. [El manifiesto](manifest.md).
- **`setSettings` llena una contraseña**: se guarda sellada como una escrita, nunca se registra y se borra del
  `message` y del `link` de la respuesta; el kit la muestra con asteriscos. [Llenar una contraseña](settings-form.md#set-password).
- **Un secreto de un solo uso en `provision`**: una contraseña con `"sync": false` (una contraseña de dos pasos que el
  TV no debería escribir) va con "Enviar configuración" solo mientras tiene valor, la pantalla que envía la nombra en
  una línea y el aparato que recibe la guarda sellada y solo ahí; nunca como `keySecret`.
  [Proveedores de sincronización](sync-providers.md#one-shot).
- **`sync.generateKey`**: para un proveedor cuyo servicio no tiene secreto compartido (la propia cuenta de la persona),
  Kino escribe 32 bytes aleatorios en hexadecimal en el ajuste `keySecret` vacío cuando se enciende el proveedor y cuando
  se toca "Enviar configuración"; sin paso "Crear clave". [Una llave que crea Kino](sync-providers.md#generate-key).
- **`hide` en `settingsStatus`**: hasta 32 claves de tus ajustes que el formulario no dibuja mientras esa respuesta sea
  la vigente (los valores se quedan); un `qr` sin texto no dibuja nada. [Esconder lo que no hace falta](settings-form.md#status-hide).
- **Un `text` que se queda en el aparato**: `"sync": false` en un `text` (un número de teléfono que se ve tal cual):
  nunca se sincroniza, no va en copias de seguridad ni en `sync.provision`.
  [Un valor que se queda en este aparato](settings-form.md#sync-false).
- **Lo que ve la persona** (sin cambio de contrato): los botones para pasar los ajustes ahora son **"Enviar
  configuración"** y **"Recibir configuración"**, el botón de ajustes en la tarjeta de un proveedor es **"Configurar"**
  en celular y TV, las tarjetas siguen el estado del proveedor (en un aparato al que le faltan los ajustes, "Recibir
  configuración" va primero), la línea roja de consentimiento se queda en la hoja de instalación y en la confirmación al
  encenderlo, una cámara rechazada dice cómo activarla, y desinstalar el proveedor activo avisa que la sincronización se
  apaga.
- **Un tercer proveedor de ejemplo**: [Sync-Gram Cuenta](https://github.com/kinotvapp/kino-plugin-sync-gram-account)
  sincroniza por la propia cuenta de Telegram de la persona (MTProto sobre `kino.ws`), firmado, en ningún catálogo: se
  instala pegando `kinotvapp/kino-plugin-sync-gram-account`. [Los tres proveedores de ejemplo](sync-providers.md#examples).

## Kino 0.9.74: `apiVersion` 12, proveedores de sincronización, `link` y `help`, `setSettings` y "¿Eres tú?" { #v0974 }

(Publicada el 29 de octubre de 2026.) **`apiVersion` 12 = Kino 0.9.74.** El contrato (`contract.json`) dice ahora
`maxApiVersion` 13 y `kino.apiVersion` informa 13, porque [apiVersion 13](#v13) sale en la misma versión. Kino 0.9.73 y anteriores rechazan un manifiesto con
`"apiVersion": 12` ("Este plugin necesita una versión más nueva de Kino"), así que declara 12 solo si
usas algo de esta versión.

| Qué | Desde | Cómo saberlo |
| --- | --- | --- |
| La capacidad `syncProvider` (`syncPull`, `syncPush`, `syncStatus` opcional) y el bloque `sync` del manifiesto | Kino 0.9.74, `apiVersion` 12 | nada que revisar: un Kino anterior rechaza `apiVersion` 12 |
| Los tipos de ajuste `link` y `help` | Kino 0.9.74, `apiVersion` 12 | nada que revisar: un Kino anterior rechaza `apiVersion` 12 |
| `devices` en los ajustes y `linkOnly` en una acción | Kino 0.9.74, `apiVersion` 12 | nada que revisar: un Kino anterior rechaza `apiVersion` 12 |
| `kino.sync.remoteChanged()` para un proveedor `realtime` | Kino 0.9.74 | `typeof kino.sync === "object"` |
| Las respuestas `setSettings` y `link` de una acción | Kino 0.9.74, cualquier `apiVersion` | nada que revisar: un Kino anterior ignora las dos, así que di también en `message` qué hacer |
| Topes de `kino.fetch` ampliados dentro de `syncPull`/`syncPush` | Kino 0.9.74 | solo dentro de esas dos llamadas |

- **Proveedores de sincronización** (apiVersion 12): un plugin puede ser el transporte de la
  sincronización entre los aparatos de la persona. Kino se queda con la lógica, cifra la copia y le pasa
  a tu `syncPush` un blob opaco en base64 (como mucho `sync.maxBlobBytes`, 4 MiB) para guardarlo, y tu
  `syncPull` lo devuelve byte por byte, con una `version` tuya; `kino.error("conflict", …)` hace que Kino
  traiga, combine y vuelva a enviar. El bloque `sync` del manifiesto fija cada cuánto (`poll` o
  `realtime`), el tamaño del blob, el `keySecret` obligatorio (Kino deriva la llave de sincronización de
  uno de tus ajustes `password` en cada aparato, así que ninguna llave viaja y el plugin y su servicio
  pueden leer los datos) y el `provision` obligatorio (los ajustes que "Enviar configuración" le pasa a
  un segundo aparato, por la red local o por un túnel rápido de Cloudflare). La capacidad puede ser la única de un plugin.
  [Proveedores de sincronización](sync-providers.md).
- **Consentimiento**: una línea en rojo, "Sincronizará tus datos a través de su servicio: el plugin y su
  servicio podrán leerlos". Una actualización que agrega la capacidad siempre espera la aprobación de la
  persona.
- **Ayudas para configurar** (apiVersion 12): un ajuste `link` (un botón que abre una dirección `https`
  por el sistema solo cuando la persona lo toca; en un TV, la dirección y un QR) y un ajuste `help` (un
  botón que abre tus instrucciones en texto plano en una ventana), máximo 4 de cada uno.
  [Ayudas para configurar](settings-form.md#aids).
- **`devices`** (apiVersion 12): cualquier elemento de los ajustes puede dibujarse solo en el celular
  (`["phone"]`) o solo en el TV (`["tv"]`); el valor sigue guardado, sincronizado y provisionado.
  [Ajustes para un tipo de aparato](settings-form.md#devices).
- **`linkOnly`** (apiVersion 12): una acción que nunca se dibuja y solo corre como `confirm` de un `link`.
  [Acciones que solo corre un link](settings-form.md#link-only).
- **Lo que Kino agrega a un proveedor**: la página de cada proveedor empieza con el botón "Sincronización ▸
  Proveedor"; cada proveedor es su propia tarjeta en esa lista, con "Sincronizar cada" (1 a 60 minutos,
  por aparato; `pullEveryMs` es solo el valor de partida). [Proveedores de sincronización](sync-providers.md).
- **`setSettings`** (Kino 0.9.74, aditivo): una acción puede llenar hasta 8 de tus ajustes `text` o
  `select`, guardados como si la persona los hubiera escrito; nunca un `url`, y un `password` solo desde apiVersion 13.
  [Llenar ajustes propios](settings-form.md#set-settings).
- **"¿Eres tú?"** (`action.link`, Kino 0.9.74, aditivo): una acción responde
  `link: { candidate, confirm }` y Kino le pregunta a la persona con sus propias palabras antes de correr
  la acción `confirm`. [Vincular](settings-form.md#link).
- **El registro de las peticiones de un plugin guarda solo el host**: la línea de Kino por cada
  `kino.fetch` de un plugin ahora lleva el método, el host, el estado, el tamaño y el tiempo, nunca la
  ruta ni la query (un token de bot en la ruta, como en la Bot API de Telegram, nunca llega a un
  registro).
- **Dos proveedores de ejemplo**, repositorios públicos: Sync-Gram
  ([kinotvapp/kino-plugin-sync-gram](https://github.com/kinotvapp/kino-plugin-sync-gram), un bot de Telegram de la persona, recomendado) y Sync Servidor
  ([kinotvapp/kino-plugin-sync-server](https://github.com/kinotvapp/kino-plugin-sync-server), un servidor que corre la persona, no listado).
  [Los dos proveedores de ejemplo](sync-providers.md#examples).

## Kino 0.9.71: `apiVersion` 11, `kino.nuvio` { #v0971 }

- **Un plugin puede usar los scrapers de un repositorio de Nuvio.** Declaras la capacidad `nuvio` y `nuvioRepos` (de 1 a 4 repositorios) y, dentro de tus funciones, llamas a `kino.nuvio.available`, `use`, `scrapers` y `streams`: Kino instala los scrapers como la importación, sin pantallas, les pregunta por un título y tú ordenas, mezclas y etiquetas las copias. Los scrapers quedan bajo tu plugin y se quitan con él; los de solo torrents nunca se instalan. Experimento: detéctalo con `typeof kino.nuvio === "object"`. [Plugins que usan scrapers de Nuvio](nuvio-plugins.md).

## Home por categorías, `genre` abierto en las filas { #home-categories }

- **`genre` en una fila de Inicio acepta cualquier categoría.** Antes eran diez ids cerrados. Ahora un id o alias
  conocido (en español o inglés: `"Action"`, `"Acción"`, `"Thriller"`, `"Sci-Fi & Fantasy"`…) se lleva al id base, y
  cualquier otra cosa se guarda como un slug (minúsculas ASCII `[a-z0-9-]`, hasta 40 caracteres) que se agrega al final,
  después de las conocidas. Las categorías en vivo y las listas siguen con los diez ids. Las versiones anteriores de
  Kino ignoran un valor fuera de esos diez. [Home por categorías](categories.md).
- **Home por categorías** (opcional para la persona): una sola lista de filas por categoría (filas de género con todos los tipos mezclados, una fila completa
  por tipo temático como Anime o Infantil, sin pestañas), una tarjeta por título,
  armado solo con lo que tus filas de Inicio ya dejaron guardado. Declara `genre` en cada fila y `genres` en cada ítem, de
  preferencia con los ids del vocabulario, y manda `ids`/TMDB y `year` para que un título sea una sola tarjeta entre
  fuentes. [Qué hace el Inicio con tus categorías](categories.md#how).

## Kino 0.9.66: `apiVersion` 11, apps resolutoras externas, `media` y `portable` { #v0966 }

**`apiVersion` 11 = Kino 0.9.66.** El contrato (`contract.json`) dice ahora
`maxApiVersion` 11 y `kino.apiVersion` informa 11. Kino 0.9.65 y anteriores rechazan un manifiesto con
`"apiVersion": 11` ("Este plugin necesita una versión más nueva de Kino"), así que declara 11 solo si usas
`externalResolve`.

- **`externalResolve`** (apiVersion 11): una capacidad declarativa (no hay nada que exportar). Una respuesta de
  `resolve()`, o una entrada de las `alternatives` de un Stream, puede ser `{ external: { protocol, ref, resolver? } }`
  en vez de una `url` reproducible: Kino le pasa `ref` a una app instalada por separado que declara resolver
  `protocol`, después de que la persona permite esa app para tu plugin, y reproduce la respuesta que recibe
  (validada como la tuya, con los hosts juzgados como en la respuesta de cualquier resolutor). Tu plugin nunca
  sabe qué app lo atendió. [Aplicaciones resolutoras externas](resolver.md), [el contrato](contract.md#external-resolve).
- **`externalResolver`** (campo del manifiesto, apiVersion 11): `{ package, apk?: { url, sha256, label? }, fdroid?: true, downloader?: { code } }` nombra
  la única app que quieres (a ninguna otra se le pregunta) y dónde puede Kino ofrecer descargarla, de un release de
  GitHub, comprobada contra el `sha256`; `fdroid: true` y un `code` de Downloader (se muestra, Kino nunca lo instala) son dos formas más, opcionales, de conseguirla. [El manifiesto](manifest.md#external-resolver).
- **`media`** (la descripción opcional e informativa de un stream sobre el archivo: contenedor, video, pistas de
  audio y subtítulos, si se convirtió) y **`portable`** (una copia HLS universal del mismo video, hecha bajo
  demanda, que Kino puede enviar a la TV): se leen de la respuesta de cualquier plugin o resolutor, en cualquier
  `apiVersion`; un Kino más viejo ignora las dos. [Las reglas del `Stream`](contract.md#stream).
- **Lo que ve la persona**: una pregunta de consentimiento la primera vez que se necesita una app, "Abriendo con
  ..." con el progreso en vivo de la app y *Cancelar* y, cuando falla, la frase corta de la propia app junto al
  código ("No se pudo resolver este contenido (`timeout`): ..."). [Lo que ve la persona](what-people-see.md#resolver).
- **Enviar a la TV** un título de un resolutor pasa por el proxy de cast de Kino; está cubierto por pruebas con un
  resolutor falso y se probó con un Chromecast real (un archivo directo, un HLS convertido con renditions, una copia `portable`); DLNA se probó en una TV LG webOS: el HLS reproduce (la ruta de TS continuo no).
  [Enviar a la TV un título de un resolutor](resolver.md#cast).

## Kino 0.9.65: `apiVersion` 10, la capacidad `playlists` { #v0965 }

**`apiVersion` 10 = Kino 0.9.65.** El contrato (`contract.json`) dice ahora
`maxApiVersion` 10 y `kino.apiVersion` informa 10. Kino 0.9.64 y anteriores rechazan un manifiesto con
`"apiVersion": 10` ("Este plugin necesita una versión más nueva de Kino"), así que declara 10 solo si
usas la capacidad `playlists`.

- **`playlists`** (apiVersion 10): el SDK ahora acepta que un plugin declare esta capacidad -- el
  contrato para que, el día que la interfaz de Kino se conecte a ella, un plugin pueda exponer,
  dentro de "Mis listas", las listas que la persona ya tiene en la cuenta de tu servicio, junto a las
  suyas. Por ahora ningún plugin instalado ni anunciado la usa, y esa conexión con la interfaz
  todavía no existe. Seis exports, todos independientemente opcionales -- a diferencia de `channels`,
  que exige dos --, ni siquiera `playlists()` mismo: `playlists()`, `playlistItems({ playlistId, cursor })`,
  `playlistCreate({ title })`, `playlistAddItem({ playlistId, ref })`,
  `playlistRemoveItem({ playlistId, ref })` y `playlistReorder({ playlistId, refs })`. No tiene nada
  que ver con [`KinoPlaylist`](live-channels.md#live-contract) (la lista M3U/IPTV de En vivo) ni con
  el `kind: "playlist"` que firma [`sign()`](signed-streams.md). [Playlists](contract.md#playlists).

## Kino 0.9.55: `apiVersion` 9, panel del reproductor, `fetchHosts` en plugins escritos a mano, textos en inglés, `kino.meta` por título { #v0955 }

<span id="next"></span>(Publicada el 8 de octubre de 2026.) **`apiVersion` 9 = Kino 0.9.55.** El contrato (`contract.json`) ahora dice
`maxApiVersion` 9 y `kino.apiVersion` informa 9. Kino 0.9.54 y anteriores rechazan un manifiesto con `"apiVersion": 9`
(«Este plugin necesita una versión más nueva de Kino»), y todas las novedades piden `apiVersion` 9: por debajo, Kino las
ignora como lo hace una versión anterior.

| Novedad | Desde | Cómo saberlo |
| --- | --- | --- |
| Panel del reproductor: `panel`, `panelAction`, `playerEvent`, el campo `panel` y las propiedades del reproductor | Kino 0.9.55, `apiVersion` 9 | nada que revisar: un Kino anterior rechaza `apiVersion` 9; no dependas de él para reproducir |
| `settingsLayout`: filas, columnas y tarjetas en tus ajustes | Kino 0.9.55, `apiVersion` 9 | nada que revisar: por debajo de 9, o en un Kino anterior, se ve la lista de siempre |
| `"fetchHosts": "any"` en un plugin escrito a mano | Kino 0.9.55, `apiVersion` 9 | `kino.fetchAnyHost === true` (aprobado por la persona) |
| Textos de ajustes y de `section` en inglés (`labelEn`, `hintEn`, `confirmEn`) | Kino 0.9.55, `apiVersion` 9 | nada que revisar: por debajo de 9, o en un Kino anterior, se ven los de siempre |
| `kino.meta({ type, title, year? })` sin ids | Kino 0.9.55, `apiVersion` 9 | `kino.meta.byTitle === true` |
| [`kino.device`](kino-api.md#device): `"tv"` o `"phone"`, la interfaz que Kino muestra en este aparato | Kino 0.9.55, todo `apiVersion` | `kino.device === "tv"` (`undefined` antes) |
| [`kino.seed(session)`](kino-api.md#seed): compartir una sesión de invitado anónima de tu fuente (requiere el consentimiento de telemetría de la persona) | Kino 0.9.55, todo `apiVersion` | `typeof kino.seed === "function"` |

- **El panel del reproductor** (apiVersion 9). Un botón junto al de subtítulos, solo mientras suena un título tuyo,
  abre un panel que armas con `panel(context)`: texto, imágenes, botones, interruptores, listas y campos, en filas,
  columnas y tarjetas, con pestañas, y con valores que se guardan por video o para todo tu plugin y se sincronizan.
  `panelAction(event, context)` responde a cada botón o campo (con `panel`, `patch`, `values`, `save`, `focus`,
  `message` y `player`), y el manifiesto lleva `"panel": { "label", "icon" | "iconFile" }` (un PNG de 96×96).
  [El panel del reproductor](player-panel.md).
- **Propiedades del reproductor** (apiVersion 9): `player` en la respuesta de `panelAction` y `playerEvent` mueve el
  reproductor: `seekToMs`, `seekStepMs` (5 a 120 s), `speed`, `resize`, `skip`, `markers` (hasta 30 puntos en la barra)
  y `autoNext` (cuenta regresiva al siguiente episodio, o `{ enabled: false }`). Lo que la persona hace a mano gana.
  [Controlar el reproductor](player-panel.md#player).
- **`playerEvent(event, context)`** (apiVersion 9): te avisa de `started`, `paused`, `resumed`, `ended`, `failed` y
  `copyChanged` mientras suena un título tuyo; sin esperar tu respuesta, 5 s, uno a la vez.
  [`playerEvent`](player-panel.md#player-event).
- **`settingsLayout`** (apiVersion 9): acomoda los ajustes que ya declaraste en filas, columnas y tarjetas, sin quitar
  ninguno. [`settingsLayout`](player-panel.md#settings-layout).
- **`"fetchHosts": "any"` para tu plugin** (apiVersion 9): hasta ahora solo lo respetaba en los scrapers de Nuvio que
  convierte. Desde Kino 0.9.55 un plugin escrito a mano con `"apiVersion": 9` y `"fetchHosts": "any"` puede llegar con
  `kino.fetch` a hosts que no declaró (redirecciones incluidas), solo por `https` en el puerto 443 y a un nombre con
  punto o una IPv4 pública, para sitios y extractores que cambian de dominio. Esas peticiones gastan un cupo por
  plugin (60 por minuto a un mismo sitio, 600 cada 10 minutos; pasado el cupo, `rate_limited`); tus `hosts` declarados
  conservan sus reglas y no lo gastan, así que declara tus sitios principales. La persona lo aprueba en rojo ("Puede
  conectarse a cualquier servidor público de internet (solo https, nunca tu red local)") y una actualización que lo
  agrega espera su aprobación otra vez, también la primera vez que se abre Kino después de actualizarlo; la red de
  la casa sigue rechazada y un secreto sellado solo va a tus `hosts`. En las páginas ocultas, la dirección inicial y
  cada navegación principal siguen la misma regla. Un `host_not_allowed` de `kino.fetch` trae ahora `e.host`. `kino.fetchAnyHost` es
  `true` cuando está activo (`false` si no; `undefined` en un Kino anterior). Por debajo de apiVersion 9 nada cambia.
  [Conectarse a cualquier servidor](manifest.md#fetch-hosts).
- **Tu formulario de ajustes y tu sección, también en inglés** (apiVersion 9). Cada ajuste puede llevar `labelEn` y
  `hintEn` (un `action` con `confirm`, también `confirmEn`), cada opción de un `select` y cada campo de una `list` su
  `labelEn`, y `section` del manifiesto su `labelEn`, con los mismos límites que el texto de siempre. Con la app en
  inglés Kino los muestra; el texto de siempre sigue siendo el español y el de respaldo donde falte uno. Por debajo de
  apiVersion 9 son claves desconocidas: se ignoran sin revisarlas. [Textos en inglés](settings-form.md#english).
- **`kino.meta` por título** (apiVersion 9). Si tu fuente solo te da el nombre y el año, `kino.meta({ type, title,
  year })` busca el título en TMDB (es-MX, comparando también con el título original, el año exacto o a un año) y
  responde lo mismo que con un id, `ids` incluidos. Si dos resultados empatan o ninguno coincide responde `null`: nunca
  adivina. Revisa `kino.meta.byTitle === true` antes; por debajo de apiVersion 9, o en un Kino anterior, el título no
  llega y la consulta responde `invalid_request`. [Por título, sin ids](kino-api.md#meta-by-title).

## Kino 0.9.54: `apiVersion` 8, música y podcasts, plugins de solo catálogo { #v0954 }

(Publicada el 2026-10-06.) **`apiVersion` 8 = Kino 0.9.54.** El contrato (`contract.json`) ahora dice
`maxApiVersion` 8 y `kino.apiVersion` informa 8. Kino 0.9.53 y anteriores rechazan un manifiesto con `"apiVersion": 8`
(«Este plugin necesita una versión más nueva de Kino»), así que declara 8 solo si devuelves ítems `music` o `podcast`
o exportas `details`. Todo lo demás de esta lista es aditivo (vale en cualquier `apiVersion` y un Kino anterior lo
ignora), y nada de esto te obliga a cambiar tu plugin. Cómo usar cada cosa y seguir corriendo en un Kino anterior:

| Novedad | Desde | Cómo saberlo |
| --- | --- | --- |
| Ítems `music` / `podcast`, export `details` | Kino 0.9.54, `apiVersion` 8 | declara `"apiVersion": 8` (un Kino anterior rechaza el plugin) |
| `"catalogOnly": true` | Kino 0.9.54, cualquier `apiVersion` | un Kino anterior lo ignora: conserva `resolve` y `search` o `home` |
| `captureAll`, `alsoMatch`, `waitForCookie`, `returnCookiesOnTimeout` en `kino.browser.capture` | Kino 0.9.54, `apiVersion` 6 con `"browser": true` | `kino.browser.captureAll === true` |
| `rating`/`runtimeMinutes` en `episodes().series`, `ids.mal`/`anilist`/`kitsu` | Kino 0.9.54, cualquier `apiVersion` | nada que revisar: un Kino anterior los ignora |
| `kino.lang` en el idioma de la app | Kino 0.9.54 | lee `kino.lang`; antes siempre era `"es-CO"` |

- **Música y podcasts** (apiVersion 8): un ítem puede ser `kind: "music"` (un álbum, una lista o una sola pista) o
  `kind: "podcast"` (un programa o un audiolibro), con un `artist` opcional. Con `episodes` declarada, Kino le pide
  las pistas o los episodios; sin ella, el `ref` del ítem va directo a `resolve`. La persona recibe portadas
  cuadradas en filas propias, páginas de álbum y de podcast con «Reproducir» y «Aleatorio», un reproductor de audio,
  «Seguir escuchando» para podcasts en el Inicio, descargas de audio (con `download`) y envío de audio a Chromecast y
  DLNA. `search` puede recibir `type: "music"` o `"podcast"`, y `migrate` puede responder uno.
  [Música y podcasts](contract.md#music-podcasts).
- **`details(ref)`** (apiVersion 8, opcional, sin capacidad): tu propia sinopsis, arte, géneros, año, nota y duración
  para la página de una película, pedida junto con TMDB con sus propios 20 s y con permiso para usar
  `kino.browser.page`. Desde apiVersion 8 **`details` es un nombre de export reservado**: renombra una función tuya que
  lo tenga. `episodes().series` también acepta `rating` y `runtimeMinutes`, y los `ids` pueden llevar los `mal`,
  `anilist` y `kitsu` de un anime, con los que se consultan AniList y los plugins `meta`. La página del título sigue
  ahora un orden fijo por campo sin importar quién responda primero, con TMDB primero para la sinopsis, el año, los
  géneros, la nota y la duración. [Los detalles propios de un título](contract.md#details).
- **`"catalogOnly": true`** en `kino-plugin.json`: tu plugin muestra y describe títulos, pero no reproduce ninguno (un
  catálogo de TMDB, una lista de estrenos, calificaciones). Kino 0.9.54 manda sus títulos a «Buscar dónde verlo» (las
  otras fuentes de la persona) en vez de abrir el reproductor, nunca lo usa como fuente de un título (la búsqueda, «Ver
  en otros plugins», «Buscar por fuente», el «Servidor» del reproductor), nunca llama su `resolve`, no lo cuenta como fuente
  en «Elige tus fuentes» y la ventana de instalación dice «Solo catálogo: no reproduce videos». Con el campo, `resolve`
  deja de ser obligatorio y basta una de `home`, `browse`, `search` o `meta`; se rechazan `download`, `drm`, `channels`,
  `streamHosts` y `"browser": true` (`"pages"` sí vale).
- **Es aditivo**: vale en cualquier `apiVersion`, y un Kino anterior ignora el campo como ignora cualquier clave que no
  conoce. Para que tu plugin se siga instalando y actualizando en Kino 0.9.53 y anteriores, **sigue declarando y
  exportando `resolve`** (que falle con `kino.error("not_found", …, { userMessage })`) **y `search` o `home`**: esas
  versiones los exigen. `node sdk/validate.mjs` te dice si tu manifiesto sirve también para ellas, y
  `node sdk/run.mjs . resolve <ref>` recuerda que Kino 0.9.54 ya no lo llama.
  [Plugins de solo catálogo](contract.md#catalog-only).
- **`kino.browser.capture` atrapa cada coincidencia**: `captureAll` junta cada petición que coincide (máximo 20)
  hasta que la página se calma, `alsoMatch` agrega hasta 10 patrones más, `waitForCookie` espera una cookie como
  `cf_clearance` (sin `match`, una página solo de cookie) y `returnCookiesOnTimeout` responde lo que la página tenía
  en vez de lanzar `timeout`. La respuesta agrega entonces `requests`, `cookies`, `userAgent` y `timedOut`. Sin
  apiVersion nuevo: revisa primero `kino.browser.captureAll === true`; un Kino anterior ignoraba estos nombres, 0.9.54
  revisa sus tipos (`invalid_request`). [Navegador oculto](browser.md#capture-all).
- **`kino.lang` sigue el idioma de la app.** Kino 0.9.54 habla español o inglés (Ajustes ▸ App ▸ Idioma), y
  `kino.lang` es `"es-CO"` o `"en-US"` según eso (antes siempre `"es-CO"`). Un cambio de idioma cierra tu sandbox y
  la siguiente llamada abre uno con el valor nuevo; la caché de `kino.meta` se vacía y las filas de los plugins en el
  Inicio se vuelven a pedir. Escribe los títulos de tus filas y tu `userMessage` en ese idioma.
  [La API `kino`](kino-api.md#lang).
- **Los mensajes de error de Kino para tu código están en inglés** (el `e.message` de una falla de `kino.fetch`,
  `kino.storage`, `kino.html`, las reglas de la firma) y pueden cambiar: compara con `e.code`, nunca con el texto. Los
  rechazos del manifiesto que la persona lee al instalar quedan como estaban.
  [Errores que tu código puede atrapar](kino-api.md#catch).
- **`telemetry: true`** tiene una nueva línea de consentimiento, «Comparte con Kino registros de errores y datos
  técnicos de algunas reproducciones para corregir fallas», y también envía una pequeña muestra de reproducciones que
  salieron bien (una de cada veinte, máximo 6 hasta que Kino se reinicie), solo después de que la persona aceptó esa
  redacción. La pestaña de tu plugin en Ajustes tiene un interruptor «Enviar registros de errores y de reproducción»,
  encendido por defecto. Los registros de reproducción agregan el códec, la forma de entrega, la causa probable de
  cada pausa y el tipo de red. [Registro y telemetría](diagnostics.md#telemetry).
- **Copias: el mismo video, el mismo idioma.** Cada entrada de `alternatives` tiene que ser el mismo video en el mismo
  idioma (Kino cambia entre ellas por su cuenta). Después de varias pausas para cargar, Kino puede pasar una vez, por
  su cuenta, a una copia claramente más liviana cuando las etiquetas nombran la resolución (`"720p"`, `"Full HD"`).
  [Las reglas del `Stream`](contract.md#stream).
- **Las descargas** que no se pueden guardar ahora terminan como «Este contenido no se puede descargar» (antes «Este
  video no se puede descargar»). [Descargas](manifest.md#downloads).
- **«De la comunidad»** lee 100 plugins por página (antes los 30 con más estrellas), ordenados por «Populares» o
  «Recientes», con «Cargar más» y «Buscar en GitHub» para el texto escrito: un nombre y una descripción claros en tu
  repositorio ayudan a que te encuentren. [Publicar](publish.md#discovery-0954).
- **Plugins de CloudStream**: la persona puede agregar un repositorio de CloudStream y Kino convierte cada plugin que
  elige en un plugin de Kino que corre a través de una app complemento aparte; Music/Audio pasan a `music` y
  Podcast/AudioBook a `podcast`. No tienes nada que escribir: es lo que puede esperar quien mantiene un repositorio de
  CloudStream. Los plugins generados reciben un objeto `kino.cloudstream` que el tuyo nunca tiene. Un repositorio también
  se agrega con su código corto de CloudStream (cutt.ly, o py.md con `!` al principio), y la pantalla de ajustes propia
  de un plugin se abre en el teléfono.
  [Plugins de CloudStream](cloudstream.md).
- **Corregido: `kino.tmdb` y `kino.meta` después de una llamada abandonada.** Cuando Kino abandonaba una llamada tuya
  (una pantalla que se cerró, un límite de tiempo) pero igual usaba su respuesta tardía, cada `kino.tmdb` o
  `kino.meta` que esa llamada hacía después fallaba con `not_allowed`, así que un catálogo de TMDB podía mostrar una
  sola fila en el Inicio en vez de todas hasta reiniciar. Desde 0.9.54 siguen respondiendo hasta que termina la
  evaluación de esa llamada. [La API `kino`](kino-api.md#tmdb).
- **La frase de `no_tmdb_key` para la persona** ahora es «Agrega tu llave de TMDB en Ajustes ▸ Tu llave de TMDB»
  («Add your TMDB key in Settings ▸ Your TMDB key»); la de 0.9.53 también mencionaba un addon de TMDB de Stremio. El Kino
  de hoy dice «Agrega tu llave de TMDB en Ajustes de todos los perfiles ▸ Llaves», que es donde vive ahora la llave. No hay
  nada que cambiar: compara `e.code`, nunca el texto. [La API `kino`](kino-api.md#tmdb).

## Kino 0.9.53: `kino.meta` y `kino.tmdb` { #v0953 }

Sin `apiVersion` nuevo: sigue siendo 7, y nada de esta lista te obliga a cambiar tu plugin. Las dos
llamadas nuevas existen solo desde Kino 0.9.53, así que compruébalas antes de usarlas
(`typeof kino.meta === "function"`, `typeof kino.tmdb === "function"`); `node sdk/validate.mjs` avisa si tu código llama
alguna sin esa comprobación.

- **`kino.meta(query)`**: pregúntale a Kino qué sabe de un título (`{ type, ids: { imdb, tmdb, tvdb, kitsu, mal, anilist
  }, lang }`) y recibe sinopsis, año, póster, fondo, logo, géneros, duración, capítulos con sus ids, la equivalencia de
  todos los ids, notas y reparto, o `null`. Kino responde con su propia consulta de TMDB, AniList para el anime y los
  demás plugins `meta` de la persona, combinados igual que en la ficha; tu plugin nunca toca una llave de TMDB, y nunca
  se le pregunta a sí mismo. 30 llamadas por minuto, máximo 8 s, en caché 30 minutos.
  [La API `kino`](kino-api.md#meta).
- **`kino.tmdb(path, params)`**: la API v3 de TMDB, solo lectura, **sin una llave en tu plugin**. Primero va la llave
  propia de Kino, detrás de la caché de TMDB de Kino (en disco, la misma de sus pantallas, con una copia de hasta 7 días
  cuando TMDB no responde) y de límites propios (20 llamadas cada 10 s por plugin, 60 cada 10 s entre todos los plugins),
  para que los plugins no gasten la cuota de Kino. Solo cuando la llave de Kino falla (TMDB le responde 401/403/429, o se
  agota uno de esos límites) la misma petición sale otra vez con la llave de la persona: la que escribe en Ajustes ("Tu
  llave de TMDB", hoy en Ajustes de todos los perfiles ▸ Llaves; opcional, sincronizada entre sus aparatos) o, si no hay, la que configuró en un addon de Stremio
  instalado, si acepta usarla. Una llave que tu plugin guarda en sus propios ajustes nunca se usa. Kino pone la llave; tu
  código nunca ve ninguna, y TMDB no necesita una entrada en tus `hosts`. `no_tmdb_key` (con la frase de Kino para la
  persona en `e.userMessage`: "Agrega tu llave de TMDB en Ajustes, o instala un addon de TMDB de Stremio configurado con
  tu llave.") queda para una versión de Kino sin llave propia y una persona sin llave. Solo rutas de lectura permitidas,
  40 llamadas cada 10 s por plugin conteste la llave que conteste, en caché 10 minutos. Un catálogo hecho con TMDB ya no necesita su propio ajuste de
  llave (déjalo solo como respaldo para versiones anteriores). [La API `kino`](kino-api.md#tmdb),
  [un ejemplo completo](cookbook.md#tmdb-catalog).
- **El kit de Node** corre las dos: `KINO_META_FIXTURE`, `KINO_TMDB_KEY` (o `"tmdbKey"` en `sdk/config.json`) y
  `KINO_TMDB_FIXTURE`. [Probar en local](test-locally.md#kino-services).

## Kino 0.9.51: `apiVersion` 7 { #v0951 }

**`apiVersion` 7 = Kino 0.9.51.** El contrato (`contract.json`) dice ahora `maxApiVersion` 7 y
`kino.apiVersion` reporta 7. Un manifiesto con `"apiVersion": 7` se rechaza en Kino 0.9.50 y anteriores
("Este plugin necesita una versión más nueva de Kino"), así que declara 7 solo si usas `tracking` o
`segments`. Nada más de esta lista te obliga a cambiar tu plugin.

- **`tracking`** (apiVersion 7): tu plugin exporta `track(event)` y Kino le cuenta qué película o
  capítulo suena en ese aparato, de cualquier fuente: `start`, `progress`, `stop` y `watched`, con los
  ids propios del capítulo y los de la serie aparte. Se aprueba en rojo ("Le contará a … qué ves y
  cuándo lo terminas"), trae el interruptor "Enviar lo que veo" en tu pestaña de Ajustes, y los eventos
  esperan en una cola que sobrevive sin conexión y con la app cerrada (reintentos ordenados, 200 por
  plugin, 7 días). Devuelve `{ skipped: true }` para un evento que a tu servicio no le sirve.
  [Contarle a un servicio de seguimiento qué ve la persona](contract.md#tracking).
- **`segments`** (apiVersion 7): tu plugin exporta `segments(query)` y le dice a Kino dónde están la
  intro y los créditos de cualquier película o capítulo; los botones "Saltar intro" y "Saltar outro" y
  el salto automático los usan en celular y TV. Sin aprobación en rojo.
  [Dónde están la intro y los créditos](contract.md#segments).
- **Subtítulos por archivo**: `subtitles()` recibe `file: { hash?, size?, name? }`, lo que Kino sabe del
  archivo que suena (el hash de OpenSubtitles, su tamaño, su nombre, o uno al estilo de un release armado
  con el título), para poner primero la versión exacta. Un addon de Stremio lo recibe como los extras
  `videoHash`, `videoSize` y `filename`. Sin `apiVersion` nuevo.
  [Subtítulos para cualquier título](contract.md#subtitles), [Addons de Stremio](stremio.md#subtitles).
- **`meta` con logo, notas y reparto**: la respuesta de `meta` puede traer `logo` (se muestra en lugar
  del nombre en la ficha), `ratings` (hasta 6, de IMDb, Rotten Tomatoes, Letterboxd…) y `cast` (hasta
  20); un addon de Stremio al estilo de AIOMetadata los da con su `logo`, `imdbRating` y
  `app_extras.cast`. Sin `apiVersion` nuevo: las versiones anteriores los ignoran.
  [Describir otros títulos](contract.md#meta).
- **Los enlaces `stremio:///detail/…` abren el título en Kino** (el "Open in Stremio" de Seenr y
  similares), en vez de ignorarse. [Addons de Stremio](stremio.md#detail-links).
- **"Tu servidor" 1.5.0**, el plugin de referencia, ahora muestra todo lo que un servidor propio puede
  usar hasta apiVersion 7: `tracking`, `segments`, `subtitles` con `file`, `meta` con logo, notas y
  reparto, y lo de apiVersion 6 (sección, categorías, firma por petición, copias, el formulario de
  ajustes completo, una lista con `resolve: true`, `liveSearch` y paginación de canales).
  [Plugins de ejemplo](examples.md#reference-plugin).

- **Compatibilidad de Nuvio v2**: Kino convierte muchos más scrapers de Nuvio. Scrapers de varios
  archivos (los hermanos se leen del mismo repositorio, máximo 16 archivos y 1 MiB), un subconjunto de
  Node (`path`, `url`, `util`, `events`, `querystring`, `timers`, `buffer` y `http`/`https`/`undici`
  sobre `kino.fetch`; `setInterval`, `queueMicrotask`), el `onSettings` de cada scraper como formulario
  de ajustes que se sincroniza entre aparatos, y cada copia reproducible ofrecida como alternativa con
  etiqueta en el menú Servidor (las páginas de embed de últimas). Una dirección al estilo Kodi
  `url|User-Agent=…` se vuelve encabezados. Los scrapers P2P y de debrid se rechazan ("No compatible").
  Nada de esto es para tu propio plugin: es lo que puede dar por hecho un scraper de Nuvio.
  [Scrapers de Nuvio](nuvio.md#runtime).
- **Formulario de ajustes**: el `hint` de una `section` puede tener hasta 300 caracteres y se parte en
  varias líneas (`sectionHintMaxChars` en `contract.json`). Las versiones anteriores a 0.9.51 rechazan
  uno de más de 80, así que mantenlo corto si tu plugin tiene que instalarse en ellas.
  [Formulario de ajustes](settings-form.md#types).
- **Un `%` en el texto de un error ya no tumba la app.** Hasta 0.9.50, un error de tu plugin cuyo texto
  llevaba un `%` (una URL codificada como `?q=Inception%20s` en un "fetch failed") podía cerrar Kino de
  golpe. Ahora el texto de un error puede ser cualquiera; si tu plugin tiene que correr en 0.9.50 y
  anteriores, no metas direcciones codificadas en sus mensajes de error.
  [Errores que tu código puede atrapar](kino-api.md#catch).
- **Recomendados** suma addons de Stremio de utilidad (subtítulos como OpenSubtitles v3 y Subtis,
  catálogos como Cinemeta, TMDB e IMDb) y canales gratis y legales (Pluto TV, Radios). La lista ya no
  se publica en npm: Kino la lee de este repositorio en GitHub, luego de archive.org y luego de la copia
  de jsDelivr del mismo archivo de GitHub. Un addon que reproduce video sigue sin recomendarse.
  [Addons de Stremio](stremio.md#subtitles).
- **La tarjeta de tu plugin ya no lleva la insignia "Kino"** (parecía hecho por Kino); los addons de
  Stremio y los scrapers de Nuvio conservan la suya.
- **Un addon de Stremio cuya descripción niega los torrents ya no se oculta** ("no incluye streams,
  torrents ni contenido P2P"); el id y el nombre siguen estrictos. [Lo que Kino rechaza](stremio.md#refused).

## Kino 0.9.50: `apiVersion` 6 { #v0950 }

**`apiVersion` 6 = Kino 0.9.50.** El contrato (`contract.json`) dice ahora `maxApiVersion` 6 y
`kino.apiVersion` reporta 6. Un manifiesto con `"apiVersion": 6` se rechaza en Kino 0.9.49 y anteriores
("Este plugin necesita una versión más nueva de Kino"), así que declara 6 solo si usas algo de esta
lista. Todo lo que un plugin ahora puede cambiar de cómo lo muestra Kino está reunido en
[Personaliza tu plugin](customize.md).

- **Secretos sellados más grandes y con tipo**: hasta 8.192 bytes, y llaves de cifrado con tipo
  (`use: "cipher-key"`) que sirven también para `des-ede3`. [Manifiesto](manifest.md#typed-keys).
- **`migrate`**: pasar a tu plugin lo que la persona tenía guardado y Kino ya no puede abrir.
  [Pasar lo guardado](migrate.md).
- **Streams firmados por petición**: `signing: "request"`, `signContext`, el export `sign`,
  `resolve(ref, { retry })` y `alternateHosts`. [Firma por petición](signed-streams.md).
- **El formulario de ajustes**: tipos `section`, `status` y `action` (hasta 16, además de los 12 con
  valor), `settingsStatus`, `action` con `clearSettings`, `validateSettings`, la pestaña propia en
  Ajustes y la sincronización entre aparatos. [Formulario de ajustes](settings-form.md).
- **`debug`** y **`telemetry`** (`true` o `"verbose"`), `kino.log.report`, la página Registro, las
  etiquetas de logcat `KinoPlugin/<id>` y `KinoPlay`, y las métricas de reproducción.
  [Registro y telemetría](diagnostics.md).
- **Modo debug en todo plugin**: todo plugin instalado (el tuyo, un addon de Stremio convertido, un
  scraper de Nuvio) tiene un interruptor "Modo debug" en su pestaña de Ajustes, sin que hagas nada:
  encendido, sus fallas se ven en pantalla y su Registro se puede copiar o compartir, así que una persona
  te puede mandar una captura o su Registro. `"debug": true` ahora solo lo deja encendido de entrada; sin
  él arranca apagado. La decisión de la persona se conserva en las actualizaciones y se sincroniza con sus
  otros aparatos. [Modo debug](diagnostics.md#debug).
- **Los rechazos tempranos se atajan**: un `throw` en una función `async` antes de su primer `await` lo
  ataja el `try`/`catch` de quien la llama (o un `.catch()`, un `Promise.all`), como en Node; solo un
  rechazo que nadie maneja nunca sigue haciendo fallar la llamada. Sigue haciendo el `await` primero si tu
  plugin tiene que correr en 0.9.49 y anteriores. [La trampa del rechazo](engine-limits.md#rejection-trap).
- **`section`, `categories` y `theme`**: una sección propia, un grupo en Categorías y tus colores.
  [Sección, categorías y colores](section-theme.md).
- **`scopedSearch`**: responder tú la búsqueda dentro de un "Ver más". [Contrato](contract.md#scoped-search).
- **`kino.error(code, message, { userMessage })`**: tu propia frase para la persona, con reglas de
  seguridad y atribuida a tu plugin. [Contrato](contract.md#user-message).
- **Entradas `adult: true`** detrás del código +18 de la persona (antes se descartaban).
  [Contenido +18](contract.md#adult).
- **Canales en tus filas de Inicio** (`kind: "live"` en `home`; antes se quitaban).
  [Canales en vivo](live-channels.md#home-rows).
- **Pares de llaves en `kino.crypto`**: `generateKeyPair`, `sign`, `verify`, `importKey`,
  `deriveSharedSecret`. [API kino](kino-api.md#key-pairs).
- **El navegador oculto**: `"browser": true` (aprobado en rojo, "Puede abrir páginas web ocultas para
  encontrar el video") y `kino.browser.capture`, que abre un embed en una WebView oculta dentro de la app,
  en un `resolve` que empezó la persona, y devuelve las peticiones de video que hizo, retenidas para que
  sus tokens sigan frescos, con los encabezados y cookies para reproducirlas. Todo su tráfico pasa por un
  proxy con una credencial por captura e IP revisadas y fijas; la red de la casa nunca; una página a la
  vez; cookies y almacenamiento borrados. Una página que pide una persona termina con `blocked`: **Kino
  nunca resuelve un captcha**. El `resolve` de un plugin aprobado tiene 75 s. También,
  con `"browser": "pages"` (su propia línea roja), `kino.browser.page`, que lee el HTML de una página a través del mismo navegador oculto cuando la
  revisión automática del sitio pasa sola (nunca desde `categories`; el documento principal tiene que quedarse
  en tus hosts, revisando cada salto de redirección, o la lectura termina en `blocked`). [Navegador oculto](browser.md).
- **`Stream.label` y copias perezosas con etiqueta**: nombra cada copia ("Latino · Servidor 1") para el
  nuevo menú **Servidor** del reproductor, y lista copias como `{ label, ref }` que Kino resuelve con
  `resolve(ref)` solo cuando la persona escoge una, el cambio automático llega a ella (máximo 20 s cada
  una) o la elección de copia de una descarga la prueba. Si la escogida falla, se vuelve a la copia que
  se estaba viendo. [Copias con etiqueta y perezosas](contract.md#lazy-copies).
- **`meta`**: describir títulos que listaron otras fuentes (sinopsis, imágenes, capítulos) cuando TMDB
  y AniList no tienen nada. [Describir otros títulos](contract.md#meta).

Sin `apiVersion` nuevo (sirve para cualquier plugin):

- **`alternatives`** en un `Stream`: hasta 8 copias del mismo video; Kino pasa a la siguiente cuando una
  no se puede reproducir en el aparato. [Contrato](contract.md#stream).
- **Reproducir en el TV desde el celular**, **capítulos nuevos** de las series seguidas y **"Para ti"**
  funcionan para títulos de cualquier plugin. [Lo que ve la persona](what-people-see.md#v0950).
- **Actualizaciones**: revisión al abrir la app (máximo cada 12 h), insignia de pendientes, y una llamada
  fallida con una actualización pendiente lo dice. [Publicar](publish.md#updates).
- **Un plugin firmado en dos repositorios** cuenta como el mismo con el mismo `id` y la misma llave.
  [Plugins firmados](signed.md#two-addresses).
- **Export `subtitles`**: responder la "Buscar subtítulos en línea" del reproductor para cualquier
  título que Kino conozca por id de IMDb o TMDB, junto a tus videos o como proveedor de subtítulos
  (`"capabilities": ["subtitles"]` sola). [Subtítulos para cualquier título](contract.md#subtitles).
- **`Stream.skip`**: dónde están la entrada y el cierre de este archivo, para "Saltar intro" / "Saltar
  outro"; los tuyos le ganan a AniSkip, una corrección a mano le gana a los tuyos. [Contrato](contract.md#stream).
- **El campo `categories` del manifiesto** (`movies`, `series`, `anime`, `live`, `radio`, `subtitles`,
  `utilities`, `adult`): los chips de categoría de la tienda de plugins. [Manifiesto](manifest.md).
- **Formulario de ajustes**: `settingsStatus()` se vuelve a pedir después de cada acción, así que
  `refresh: true` ya no hace falta. [Formulario de ajustes](settings-form.md#ui-types).
- **Registros**: solo un plugin que declara `telemetry` envía líneas de `kino.log` con una falla,
  recomendado o no; por ahora no hay interruptor para apagarlo. [Registro y telemetría](diagnostics.md#telemetry).
- **"De la comunidad"** es su propia pestaña de la pantalla Plugins. [Publicar](publish.md#get-found).
- **Addons de subtítulos de Stremio** (OpenSubtitles v3, traductores como GTSubs) se instalan como
  proveedores de subtítulos; las traducciones automáticas salen como "Español (traducido)". No tienes
  nada que escribir. [Addons de Stremio](stremio.md#subtitles).
- **Ids reservados**: `live`, `local`, `unknown`, `plugin`, `own`, `subtitle-keys`, `subtitle-prefs` (la lista cambió:
  las versiones anteriores reservan algunos más, así que si una dice "El id … está reservado por Kino",
  escoge otro).
- **Reclamos y retiro de plugins de la comunidad**: [`community-blocklist.json`](claims.md).
- **Enviar a la TV**: todo HLS pasa por el celular; un archivo sin `headers` va directo y, si la TV no
  puede, por el celular. [Enviar a la TV](what-people-see.md#cast).
- **`genre`** en una fila de Inicio, una categoría en vivo o una lista (`peliculas`, `series`, `anime`,
  `infantil`, `documentales`, `deportes`, `noticias`, `musica`, `entretenimiento`, `otros`): Categorías
  agrupa por él las filas navegables de todos los plugins, y En vivo filtra por él entre proveedores.
  Opcional; sin él, Kino lo adivina por el título. [Contrato](contract.md#returns).
- **`streamHeaders`** en una lista: el `User-Agent` o el `Referer` que el reproductor manda para cada
  canal de la lista, aparte de los `headers` de descarga de la propia lista.
  [Canales en vivo](live-channels.md#live-contract).
- **Una llamada `kino.*` síncrona que falla se puede atajar** (un `kino.storage` lleno, un error de
  `kino.crypto`): tu `try`/`catch` recibe un `Error` normal; Kino 0.9.49 terminaba ahí la llamada entera.
  [Errores que tu código puede atrapar](kino-api.md#catch).
- **Después de actualizar Kino**, las actualizaciones de plugins que esperan aprobación se instalan una
  vez, desde la dirección del propio plugin, con un aviso único "Se actualizaron tus plugins" que dice lo
  que cada uno puede hacer ahora. [Publicar](publish.md#updates).
- **El formulario de ajustes, documentado entero**: cada tipo de campo, atributo y valor por defecto,
  con un ejemplo completo. [Formulario de ajustes](settings-form.md#types).

(Las versiones de Kino anteriores a `genre` y `streamHeaders` los ignoran; no se revisó la versión exacta
en que salió cada uno.)

También en esta versión (ya documentado antes en esta página como "próxima versión"):

- **Instalar desde la URL del manifiesto.** La gente puede pegar la URL `https` de un
  `kino-plugin.json` en cualquier servidor público, no solo un `owner/repo` de GitHub. Una instalación
  `url:` así lee `entry` e `icon` al lado del manifiesto, no puede usar `secrets` sellados, siempre
  cuenta como no firmada y nunca sale en "De la comunidad" (el descubrimiento sigue usando el topic de
  GitHub). Una URL de `kino-plugin.json` en GitHub, raw.githubusercontent.com o jsDelivr
  (`cdn.jsdelivr.net/gh/owner/repo@<ref exacta>/…`; `@latest` es la rama por defecto, un rango de
  versiones se rechaza) se vuelve `owner/repo` como antes.
  [Instalar desde la URL del manifiesto](index.md#manifest-url), [Publicar](publish.md#manifest-url).
- **`liveSearch`, un export opcional nuevo para canales en vivo** (sin `apiVersion` nuevo: sigue
  siendo 3 con `channels`). Kino lo pide desde la búsqueda de En vivo mientras algunos de tus canales
  nunca se han listado; devuelve canales como una página de `liveChannels`, máximo 100 conservados,
  desde 2 caracteres escritos, 15 s. [Canales en vivo](live-channels.md#live-search).
- **Los catálogos en vivo grandes siguen paginando.** `liveChannels` recibe 10 páginas al comienzo, y
  5 más cada vez que la persona se acerca al final, hasta 10.000 canales (200 páginas) por categoría.
  Las versiones anteriores se quedan en 10 páginas. Pruébalo con `node sdk/run.mjs . live search <consulta>`.
- **Listas M3U** en UTF-8, Latin-1 o UTF-16; los atributos de `#EXTINF` pueden ir con comillas simples
  o sin comillas; una lista de más de 20 MB o una guía de más de 50 MB se corta en su última línea
  completa en vez de rechazarse. [Canales en vivo](live-channels.md#live-contract).
- **Addons de Stremio**: la gente los puede instalar desde el mismo campo (Kino genera el plugin; no
  tienes nada que escribir). Su `resolve`, como el de un scraper de Nuvio convertido, tiene 75 s.
  Qué se admite, qué se rechaza (torrents y P2P siempre) y cómo hacer que un addon funcione bien:
  [Addons de Stremio](stremio.md).
- `ditu` ya no es un `id` de plugin reservado (las versiones anteriores lo siguen rechazando, así que
  evítalo).

## Kino 0.9.46 a 0.9.49 { #v0946 }

- **Se acepta un `./` al principio de `entry` e `icon`.** Kino lo quita e instala el plugin.
  **Kino 0.9.45 y anteriores lo siguen rechazando** (`El campo "entry" debe ser una ruta relativa a
  un archivo .js`), así que sigue escribiendo `"plugin.js"` e `"icon.png"`. El `validate.mjs` del
  kit rechaza `"./plugin.js"` por eso. [Detalles](manifest.md#entry-dot-slash).
- **Tus logs ayudan cuando falla un plugin recomendado.** En un plugin del catálogo recomendado de
  Kino, las últimas 30 líneas de `kino.log` de una llamada fallida (depuradas, 2 KB) van con el reporte
  del error como `plugin_log`. Registra pasos y estados, nunca lo que la persona escribió ni un
  secreto. [`kino.log`](kino-api.md#log).
- Un canal en vivo nunca muestra el botón de descarga, aunque el plugin declare `download`.

!!! note "Sobre la versión de cada punto"
    Estos puntos están en las versiones publicadas como 0.9.46 a 0.9.49; no se comprobó la versión
    exacta en la que apareció cada uno.

## Kino 0.9.45 { #v0945 }

**Contrato (`contract.json`, `maxApiVersion` 5):**

- **Plugins firmados, `apiVersion` 5.** Firma opcional del autor en `kino-plugin.json`
  (`node sdk/seal.mjs --keygen`, `--sign`; `validate.mjs` la comprueba), clave fijada en la primera
  instalación, "Firmado por su autor" en la hoja de consentimiento, insignia "Firmado", la clave del
  autor en los detalles. Necesita Kino 0.9.45+; las apps más viejas rechazan un manifiesto con
  `apiVersion` 5. Borradores anteriores de estos documentos decían 0.9.46: salió en **0.9.45**.
  [Plugins firmados](signed.md).
- **Sin máximo de `hosts`.** El límite de 20 desapareció (solo lo acota el manifiesto de 16 KB). Kino
  0.9.44 y anteriores siguen rechazando más de 20, y el kit avisa. [Manifiesto](manifest.md).
- **`kino.apiVersion`** reporta 5.

**Comportamiento que puedes notar (sin cambio de manifiesto):**

- **Enviar a la TV (Chromecast y DLNA) funciona para títulos de plugins.** Directo para mp4/webm y HLS
  sin `headers`; por el celular cuando pones `headers`; nunca para DRM, DASH, MPEG-TS progresivo o un
  formato que nada identifica. [Enviar a la TV](what-people-see.md#cast).
- **Los plugins acompañan a la persona entre sus aparatos** (celular y TV): instalaciones, encendidos,
  aprobaciones, ajustes y contraseñas (cifradas) se sincronizan, y el otro aparato instala tu plugin
  desde la misma dirección. [Plugins en otros aparatos](what-people-see.md#sync).
- **Direcciones de instalación**: también sirve una URL `raw.githubusercontent.com/.../kino-plugin.json`
  (o `manifest.json`, para Nuvio) o una `github.com/.../blob/...`; una ref que solo viene de una URL
  pegada no es un pin. [Inicio](index.md), [Scrapers de Nuvio](nuvio.md).
- **Descargas HLS**: `EXT-X-DISCONTINUITY` se deja tal cual salvo que el formato cambie en él; una
  llave mala o un segmento vacío terminan como "Este video no se puede descargar"; un reintento solo
  retoma con el mismo contenido. Las descargas siguen siendo declarativas: `"download"` en
  `capabilities`, nada que exportar. [Descargas](manifest.md#downloads).
- **Headers de canales M3U**: se leen `#EXTHTTP`, `url|User-Agent=...` y los headers de `#KODIPROP`;
  solo se conservan `User-Agent`, `Referer`, `Origin` y `Cookie`. [Canales en vivo](live-channels.md).
- **`kino.fetch`**: los saltos de redirección rechazados cuentan para las 60 peticiones, máximo 6
  fetch en vuelo, máximo 3 preguntas de host por llamada, se rechazan las formas IPv6 de direcciones
  privadas, sin proxy del dispositivo. Un plugin convertido desde un scraper de Nuvio tiene 250
  peticiones y 75 s de `resolve`. [Límites](engine-limits.md).

!!! note "Sobre la versión de cada punto"
    El archivo del contrato fija la versión solo para los plugins firmados y el límite de hosts
    (0.9.45). Los demás puntos están en la compilación que se publicó como 0.9.45; no se verificó en
    qué versión exacta apareció cada uno.

## Ya estaba antes de 0.9.45 { #earlier }

`streamHosts: "any"` (apiVersion 4), `liveStreamHosts: "any"` (apiVersion 3 más la capacidad
`channels`), `fetchHosts: "any"` (lo escribe Kino solo en scrapers de Nuvio convertidos, nunca para tu
plugin), y la pregunta que Kino le hace a la persona la primera vez que un stream usa un host que no
declaraste. Están documentados en [el manifiesto](manifest.md#stream-hosts),
[canales en vivo](live-channels.md) y [el contrato](contract.md#forgotten-host).
