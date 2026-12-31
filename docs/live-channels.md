# Canales en vivo

Hay dos formas de darle televisión en vivo a Kino, y un plugin puede usar las dos:

- **Ítems `live`** (apiVersion 2): canales mezclados en tus páginas de "Ver más" y resultados de
  búsqueda, al lado de tus películas y series, y desde apiVersion 6 también en tus filas de Inicio.
- **La capacidad `channels`** (apiVersion 3): tus canales en la pestaña En vivo de Kino, la guía de
  TV, el cajón de canales y la fila "Canales en vivo" de Inicio, dados uno por uno o como una lista
  M3U con una guía XMLTV que Kino descarga y analiza por su cuenta.

Para un CDN que nombra sus segmentos con un reloj de medios, un stream en vivo también puede darle a Kino el reloj en lugar
de una lista, y Kino arma la ventana en vivo él mismo: [En vivo por reloj](#clock-live) (apiVersion 27, Kino 0.9.88).

Cómo probarlos con el kit de Node está en [Probar en local](test-locally.md#live).

## Canales en vivo (apiVersion 2) { #live-items }

Con `"apiVersion": 2` un ítem puede ser un canal en vivo: `kind: "live"`, en una página de `browse` o
un resultado de `search`, al lado de tus películas y series. No hay nada que declarar además de la
versión. En una fila de `home` un canal se queda solo desde `"apiVersion": 6` ([abajo](#home-rows)).

```js
export async function home() {
  return [{
    id: "en-vivo", title: "En vivo",
    items: [
      { id: "canal-1", ref: "live:1", title: "Canal Uno", kind: "live", poster: "https://cdn.example.org/canal-1.png" },
    ],
  }];
}

export async function resolve(ref) {
  if (ref.startsWith("live:")) {
    const url = await freshPlaylistUrlFor(ref); // look the live link up here, never in home()
    return { url, mime: "application/vnd.apple.mpegurl" };
  }
  // ...movies and episodes as before
}
```

(Busca el enlace en vivo dentro de `resolve`, nunca en `home()`.)

Lo que hace Kino con un ítem `live`:

- Su tarjeta lleva la insignia "EN VIVO" (Inicio, "Ver más", búsqueda, celular y TV), y al tocarla va
  **directo al reproductor**: sin página de información, nada que leer ni escoger. `resolve(ref)`
  recibe el `ref` del ítem, igual que con una película.
- En la **búsqueda**, un ítem `live` solo se queda si su nombre coincide con lo que se pidió (la
  mayoría de las palabras de 3 o más letras de la búsqueda, de su `originalTitle` o de uno de sus
  `altTitles`, como [`kino.rank.filterRelevant`](kino-api.md#rank)). A un plugin de canales que
  responde cualquier búsqueda con toda su lista cuando nada coincide se le descartan esos canales; las
  películas y series nunca se juzgan así.
- El `Stream` se reproduce en vivo: lo que espera el reproductor es un manifiesto en vivo HLS o DASH
  (`.m3u8`/`.mpd`); un archivo progresivo también se reproduce, pero se ve como un canal (sin barra de
  avance, sin duración). `headers`, `subtitles` y `expiresInSeconds` funcionan como en cualquier
  stream; `durationMs` y `audioTracks` se ignoran (un archivo de audio aparte no puede seguir una
  ventana en vivo: pon los otros idiomas de un canal dentro de su manifiesto, p. ej. renditions HLS
  `EXT-X-MEDIA`, y el menú de audio del reproductor los ofrece).
- El reproductor muestra la capa de en vivo (sin barra de progreso, sin adelantar, sin "siguiente") y
  arranca en el borde en vivo. Si se queda atrás de la ventana en vivo, o la lista se reinicia o se
  frena, vuelve al borde en vivo en el mismo lugar sin llamarte (unas cuantas veces por minuto). Ante
  cualquier otro corte, o cuando tu URL deja de funcionar, vuelve a llamar a `resolve` con el mismo
  `ref` a los 2 s, luego a los 4 s, luego a los 8 s: tres reaperturas, que se recargan cuando el canal
  lleva cinco segundos reproduciéndose. Solo después de la tercera reapertura fallida la persona lee
  "Se cortó la señal de &lt;canal&gt; y no volvió". `expiresInSeconds` no juega ningún papel en un
  canal: un corte siempre vuelve a resolver.
- Un canal nunca se guarda: no tiene fila en la biblioteca, ni posición para retomar, nunca sale en
  "Continuar viendo" y nunca se puede descargar (un plugin que declara `download` recibe "Este contenido
  no se puede descargar" para él). `runtimeMinutes` en el ítem se ignora; un canal no tiene
  `episodes`.

Límites: un ítem `live` de un plugin con `"apiVersion": 1` se descarta en silencio, como cualquier
ítem inválido (y una fila que se queda sin ítems desaparece), así que declara `2` antes de devolver
uno. Un canal cuenta para los mismos tamaños de fila y de página que cualquier ítem. Estos canales
aparecen en tus filas, con el nombre de tu plugin; para poner canales en la pestaña En vivo de Kino y
en su fila "Canales en vivo", usa la capacidad `channels` de apiVersion 3 ([abajo](#en-vivo-tab)).

### Canales en tus filas de Inicio (apiVersion 6) { #home-rows }

Desde `"apiVersion": 6` (Kino 0.9.50) un ítem `kind: "live"` se queda en una fila de `home`: se ve como
una tarjeta de canal con la insignia "En vivo" y se abre como un canal de En vivo. Una fila de canales
en Inicio (por ejemplo, los canales de un país) es solo una fila de `home` cuyos ítems son
`kind: "live"`. Por debajo de 6, Kino quita los canales del Inicio. Un canal `adult: true` sigue el mismo
[candado +18](contract.md#adult) que cualquier entrada +18, y una fila que se queda sin nada que mostrar
no se muestra.

## Canales en la pestaña En vivo (apiVersion 3) { #en-vivo-tab }

Declara `"apiVersion": 3` y la capacidad `"channels"`, y exporta `liveCategories()` y
`liveChannels({ categoryId, cursor })` (y, si quieres, `guide(...)` y `liveSearch(...)`, mira [abajo](#live-contract)).
Tus canales aparecen entonces en la pestaña En vivo de Kino, la guía de TV, el cajón de canales y la
fila "Canales en vivo" de Inicio, en una sección con el nombre de tu plugin. `channels` no reemplaza
a `search`/`home`: el manifiesto igual necesita uno de los dos (un plugin que solo tiene canales
exporta un `home()` que devuelve `[]`). Los ítems de tipo `"live"` en tus filas siguen funcionando; un
plugin puede hacer las dos cosas. Al instalar, y en una actualización que la agregue, la persona lee
y aprueba "Agrega canales en vivo a la pestaña En vivo".

## Canales desde cualquier servidor (`liveStreamHosts`, apiVersion 3) { #live-stream-hosts }

Las listas IPTV nombran sus streams en servidores que no puedes conocer de antemano, muchas veces por
`http` plano y muchas veces con una IP pública pelada. Para eso, y solo para eso, un plugin
`channels` puede agregar:

```json
"apiVersion": 3,
"capabilities": ["home", "resolve", "channels"],
"liveStreamHosts": "any"
```

Solo se lee con `"apiVersion": 3` (un manifiesto más viejo lo ignora, como cualquier campo que no
conoce). Ahí, `"any"` es el único valor y necesita la capacidad `channels`: si no, el manifiesto se
rechaza con `El campo "liveStreamHosts" solo admite "any"` o
`"liveStreamHosts" necesita la capacidad "channels"`.

Lo que permite: **el stream de un canal en vivo** (la `url` del `stream` en línea de un canal, o la
`url` que devuelve `resolve` para un canal; los ítems que marcas como en vivo se tratan como canales)
puede estar en **cualquier host público**, por `http` o `https`, incluida una dirección IPv4 pública
(no un literal IPv6). El reproductor pide entonces ese manifiesto y sus variantes, segmentos y llaves,
y sigue sus redirecciones, con la misma regla. Las renditions de audio y subtítulos que lista el propio
manifiesto HLS (`#EXT-X-MEDIA`) son parte de ese stream y siguen la misma regla; los `subtitles` y
`audioTracks` que devuelves en un `Stream` no (mira abajo).

Lo que nunca permite:

- la red de la casa: direcciones privadas, de loopback, link-local y de NAT de operador, literales
  IPv6, `localhost` y nombres locales (`.local`, `.lan`, …), y un nombre público que resuelve a
  cualquiera de ellas (se rechaza cuando el reproductor se conecta);
- otros puertos o esquemas de un servidor que escribió la persona: a ese servidor se llega
  exactamente como se escribió, nunca "any";
- `kino.fetch`: tus propias peticiones siguen llegando solo a tus `hosts` y a los servidores de la
  persona;
- las descargas de la lista y del XMLTV que una declaración `{ playlist }` le pide a Kino: esas URL
  igual tienen que estar en tus `hosts` (o en el servidor de la persona);
- subtítulos, pistas de audio y la `licenseUrl` de un bloque `drm`: siguen siendo solo tus `hosts`, y
  cada redirección que hagan se juzga igual;
- películas y capítulos: un `Stream` que no es en vivo se revisa exactamente como antes (salvo que tu
  plugin declare [`streamHosts: "any"`](manifest.md#stream-hosts) o la persona le haya dado el
  [permiso amplio de video](contract.md#broad-video));
- imágenes: la regla de los pósters (http o https, nunca local) no cambia.

La hoja de consentimiento lo muestra en rojo, "Puede reproducir canales desde cualquier servidor que
indique su lista", y una actualización que lo agregue por primera vez espera la aprobación de la
persona, como un host nuevo.

## Las funciones de canales (apiVersion 3) { #live-contract }

Con la capacidad `channels` ([arriba](#en-vivo-tab)) Kino llama hasta cuatro funciones más. Sus
argumentos:

- `liveCategories()` recibe `null`.
- `liveChannels({ categoryId, cursor })` recibe el `id` de una de tus categorías, y `cursor` `null`
  para la primera página o el `next` de la página anterior.
- `guide({ channelIds, from, to })` recibe máximo 50 ids de tus canales y una ventana de máximo
  24 horas: `from` y `to` son milisegundos epoch.
- `liveSearch({ query })` (opcional) recibe lo que la persona escribió en la búsqueda de En vivo, sin
  espacios a los lados, de mínimo 2 caracteres.

Devuelven:

```ts
LiveCategory = { id: string, title: string, country?: string, adult?: boolean, genre?: Genre }
Playlist     = { playlist: { url: string, format: "m3u", headers?: Record<string, string>,
                             streamHeaders?: Record<string, string>, genre?: Genre,
                             epg?: { url: string, format: "xmltv" }, refreshHours?: number,
                             hideGroups?: string[], resolve?: boolean } }
LiveChannel  = { id: string, title: string, categoryId?: string, ref?: string, stream?: Stream,
                 logo?: string, number?: number, adult?: boolean }
GuideEntry   = { channelId: string, title: string, start: number, end: number, description?: string }
```

Un plugin puede dar sus canales de tres formas, y mezclarlas:

1. **Un canal con `ref`.** El `ref` va a `resolve(ref)` cuando la persona lo reproduce, igual que el
   de un ítem `live`, y su Stream se reproduce en vivo.
2. **Un canal con `stream` en línea.** Un `Stream` revisado con las mismas reglas que la respuesta de
   `resolve()` ([Las reglas del `Stream`](contract.md#stream)); se reproduce sin llamar a tu plugin. Un
   canal cuyo `stream` se rechaza se descarta. Con `ref` y `stream` a la vez, se reproduce el stream y
   el `ref` es solo el respaldo (pero un stream en línea [firmado por petición](signed-streams.md) se
   deja de lado, y se reproduce el `ref`). Un canal sin ninguno de los dos se descarta. Algunos canales solo
   responden a un reproductor conocido: dale al `Stream` unos `headers` con el `User-Agent` (o el `Referer`)
   que exige, y el reproductor lo envía en cada petición de ese canal.
3. **Una lista.** Pon entradas `{ playlist: { ... } }` junto a tus categorías en la respuesta de
   `liveCategories()` (o devuelve una sola). Kino descarga la lista M3U por su cuenta, y su guía XMLTV
   desde `epg.url`, y agrupa las entradas en categorías. Las dos URL tienen que ser `https` en uno de
   tus `hosts` (o `http` en uno declarado `insecureHttp`, o un servidor que escribió la persona),
   siempre: una lista en otro host se descarta, y un `epg` en otro host solo pierde la guía. Los
   `headers` van con esas descargas. `streamHeaders` es lo que envía el **reproductor** en cada canal de la
   lista, para los canales que solo responden a un `User-Agent` (o un `Referer`) conocido: se filtran igual
   que los `headers` de un `Stream` y van aparte de `headers` a propósito, porque estos llevan las
   credenciales de tu lista y van solo al host de la lista, nunca a los muchos hosts donde están los canales.
   Un header que la propia entrada del M3U nombra (`#EXTVLCOPT:http-user-agent=...`, `#EXTHTTP:{"User-Agent":"..."}`, un sufijo `url|User-Agent=...&Referer=...`, o los headers de stream de `#KODIPROP`) gana; solo se conservan `User-Agent`, `Referer`, `Origin` y `Cookie`, y un valor con un carácter de control se descarta. La lista
   puede venir en UTF-8, Latin-1 o UTF-16 (con o sin BOM); los atributos de `#EXTINF` pueden ir entre
   comillas dobles, simples o sin comillas (`tvg-id=abc`). Una lista de más de 20 MB, o una guía de
   más de 50 MB, no se rechaza: Kino se queda con su comienzo, hasta su última línea completa
   (`node sdk/run.mjs live playlist` avisa cuando pasa). Un `<programme>` de la guía sin `stop` termina
   donde empieza el siguiente programa de su canal, o una hora después de su inicio si no sigue
   ninguno. Las versiones de
   Kino anteriores a la que agregó `streamHeaders` ignoran el campo, así que la lista se reproduce sin él.
   `refreshHours` va de 1 a 168 (por defecto 12); `hideGroups` lista
   títulos de grupo que no se muestran (sin importar mayúsculas, máximo 50). Con `resolve: true`, cada
   entrada se reproduce por tu `resolve(<entry url>)`, para listas cuyos enlaces necesitan un token
   fresco. Máximo 10 por respuesta.

    Cada entrada recibe un código de canal, la clave de favoritos y recientes: su `tvg-id` cuando es
    un id válido y la entrada es la **primera de la lista en usarlo**; si no, uno hecho con su URL y
    su nombre. Una entrada posterior que repite un `tvg-id` nunca le mueve el código a la primera, pero
    ella misma recibe un código de URL y nombre, que cambia (y sus favoritos y recientes dejan de
    coincidir) cuando cambia su URL; una copia insertada *antes* de la primera se queda con el código
    del `tvg-id`. Dale a cada entrada un `tvg-id` estable y único; `node sdk/run.mjs live playlist <list>`
    lista los repetidos.

Las reglas:

- Los tiempos son milisegundos epoch.
- Máximo 200 categorías (las listas no cuentan), y máximo 500 canales por página de `liveChannels`.
  `id` sigue el patrón del `id` de un ítem; un `id` que empieza por `~` está reservado para las
  entradas de lista propias de Kino y se descarta. Un `id` repetido en una respuesta se descarta.
  `title` es obligatorio.
- `country` es un código ISO 3166 de dos letras (`"CO"`), informativo; cualquier otra cosa se ignora.
  `number` va de 1 a 9999 (cualquier otra cosa cuenta como sin número); `logo` sigue las reglas de los
  pósters; `categoryId` es opcional e informativo en `liveChannels` (un canal se lista bajo la categoría
  por la que se le preguntó a `liveChannels`); uno que no es un id válido queda vacío. En un resultado de
  `liveSearch` es como Kino sabe si el resultado es +18 ([abajo](#live-search-adult)).
- Kino pagina `liveChannels` hasta que `next` falta, se repite o no trae nada nuevo. El primer
  listado de una categoría pide máximo 10 páginas; si la última todavía trae `next`, Kino lo guarda y
  pide 5 páginas más cada vez que la persona se acerca al final de la lista desplazándose, hasta
  10.000 canales (o 200 páginas) por categoría. Kino 0.9.49 y anteriores se quedan en las primeras 10
  páginas y nunca piden `liveSearch`.
- <span id="live-search"></span>`liveSearch` es opcional, para un catálogo demasiado grande para
  listarlo entero. Kino lo pide desde la búsqueda de En vivo (el campo del celular, el de la guía de
  la TV y el del cajón de canales de la TV) cuando la persona deja de escribir, solo mientras algunos
  de tus canales nunca se han listado (una categoría que no se ha abierto, o una a la que le quedan
  páginas), y guarda cada respuesta 10 minutos por consulta. Devuelve canales exactamente como una
  página de `liveChannels` (`next` se ignora), máximo 100 conservados, con el mismo `id` que tiene
  el canal listado, para que favoritos y recientes coincidan. Kino igual solo muestra los que tienen
  en el nombre lo que se escribió (o cuyo número es ese). Un canal encontrado así se reproduce como uno
  listado, y un favorito que Kino ya no tiene en memoria ni en su caché se vuelve a buscar por nombre
  con `liveSearch` (una llamada) antes que en las primeras páginas de tus primeras 10 categorías; sin
  `liveSearch`, solo se miran esas primeras páginas, nunca las siguientes. Su límite de tiempo es
  15 s y corre como una llamada de fondo: una búsqueda lenta nunca marca el plugin "No responde".
  Exporta `liveSearch` solo si de verdad puedes buscar: una respuesta vacía se toma como "no hay
  nada", y Kino sigue diciendo que algunos canales no se cargaron. Un precalentamiento del canal
  siguiente (Kino resolviendo por adelantado un vecino mientras uno se reproduce) nunca pide
  `liveSearch`: solo mira tus listados, y el zapping mismo pregunta cuando hace falta.
- <span id="live-search-adult"></span>**Marca cada resultado de `liveSearch`** (apiVersion 6, cuando
  tienes una categoría +18): un resultado no nombra ningún listado, así que dale `adult: true`/
  `adult: false`, o el `categoryId` de la categoría a la que pertenece. Un resultado con `adult: true` o
  con el `categoryId` de una categoría +18 es +18; uno con el `categoryId` de una categoría normal, o con
  `adult: false`, es normal. Un resultado sin ninguna de las dos cuenta como +18 en un plugin que tiene
  alguna categoría +18, y, cuando tus categorías no se pueden leer (falló `liveCategories`), todo
  resultado que no diga `adult: false` cuenta como +18. Mientras el código +18 está bloqueado, Kino deja
  esos resultados por fuera de la búsqueda, no los abre y no los pone en "Recientes".
  `node sdk/run.mjs <carpeta> live search <consulta>` y `sdk/validate.mjs --run liveSearch` marcan los
  resultados igual y avisan de los que no traen ninguna marca.
- Kino guarda tus categorías y canales 1 hora y tu guía 30 minutos.
- `guide` es opcional. Kino conserva las entradas de los canales por los que preguntó, con `end`
  después de `start`, dentro de la ventana, máximo 100 por canal y una por hora de inicio. Una `guide`
  que falla o no está exportada simplemente no se vuelve a pedir durante 30 minutos: tus canales se
  siguen listando.
- `adult: true` en una categoría o un canal: desde apiVersion 6 marca una entrada +18, que Kino muestra
  solo mientras el código +18 de la persona está desbloqueado en ese aparato (Ajustes ▸ Control parental) y
  vuelve a esconder cuando lo bloquea; por debajo de apiVersion 6 se descarta. Todo canal de una
  categoría +18 cuenta como +18, y un canal +18 nunca entra a "Recientes". Mira
  [Contenido +18](contract.md#adult).
- Mientras se reproduce un canal, Kino puede resolver por adelantado el canal vecino para que el zapping
  sea rápido (se cancela al salir). Eso es una llamada más a tu `resolve`: no la cuentes como una
  reproducción.

Un `liveSearch` para una API que sabe buscar sus canales por nombre:

```js
export async function liveSearch({ query }) {
  const r = await kino.fetch("https://api.example.com/channels?q=" + encodeURIComponent(query));
  if (!r.ok) throw kino.error("unavailable");
  return r.json().items.map(c => ({ id: c.id, title: c.name, ref: c.id, logo: c.logo }));
}
```

Usa el mismo `id` que tu `liveChannels` le da a ese canal. Pruébalo con
`node sdk/run.mjs . live search <consulta>` ([Probar en local](test-locally.md#live)).

### Posición de inicio (`startAtMs`, apiVersion 37) { #start-at-ms }

Un canal en vivo cuyo stream es un VOD finito (un bucle 24/7) puede agregar `startAtMs`, un número entero de ms de 1 a 86.400.000,
a su respuesta de `resolve`: el reproductor empieza ahí en lugar de en el borde en vivo, y otra vez después de cada nueva
resolución que sigue a un corte. Fuera de rango o si no es un número entero, se ignora; una película o un capítulo nunca lo leen.
Necesita `"apiVersion": 37` (Kino 0.9.96).

La posición cuenta desde el momento de `resolve`: Kino le suma el tiempo que pasa hasta que el reproductor arranca, y vuelve a
esa posición de reloj cuando si no volvería al borde en vivo, o después de un corte de 15 s o más (como mucho una vez por
minuto). Cuando el archivo de un canal en vivo termina, Kino llama a `resolve` otra vez (desde Kino 1.1.2): de inmediato y,
mientras siga terminando a los pocos segundos, después de 5 s, 10 s y luego cada 15 s. En el nodo
[`video`](screen-components.md#video) de una pantalla, comprueba antes `kino.screen.videoStartAtMs === true`.

## En vivo por reloj (`clockLive`, apiVersion 27) { #clock-live }

!!! note "Disponible desde Kino 0.9.88"
    Kino 0.9.88 es el primero que lee `clockLive`, y solo de un plugin cuyo apiVersion efectivo es 27: declara
    `"apiVersion": 27`, o conserva el tuyo y agrega `"enhancements": { "27": {} }` ([más abajo](#clock-live-older)). Un Kino
    anterior ignora el campo.

Algunos CDN de TV en vivo nombran sus segmentos con un **reloj de medios**: el segmento de un canal es
`.../{código}/{código}_<n>.ts`, donde `<n>` es el inicio del segmento en el reloj de medios, en ms, y avanza según una serie
fija de duraciones que se repite desde un instante conocido. Cuando ese CDN es abierto (sin DRM, sin firma por petición), un
stream `live` puede darle a Kino el **reloj** en lugar de una lista, y Kino arma la ventana en vivo **él mismo**, en su propio
proxy local, de nuevo cada vez que el reproductor vuelve a pedir la lista. Ninguna llamada a tu plugin corre mientras el canal
se ve y Kino nunca descarga una lista del CDN: el reproductor baja cada segmento directo del CDN, por la conexión de quien
mira.

Es un campo de un stream `live` (lo que `resolve` devuelve para un canal o un ítem `live`, o el `stream` en línea de un
canal):

```js
export async function resolve(ref) {
  const canal = await buscarCanal(ref); // tu propia consulta: el código del canal y dónde va su reloj
  return {
    url: canal.urlDeRespaldo,            // Kino 0.9.88 la ignora; es lo que reproduce un Kino anterior (mira abajo)
    mime: "application/vnd.apple.mpegurl",
    clockLive: {
      template: "https://cdn.example.com/live/{mc}/{mc}_{seg}.ts",
      mediaCode: canal.codigo,           // llena cada {mc}
      grid: [4004, 6006],                // las duraciones de los segmentos, que se repiten, en ms
      anchor: { t: canal.instanteMs, s: canal.segmento, firstStep: 0 },
      window: { count: 6, behind: 3 },            // opcional; los valores por defecto
      reanchor: { everySec: 1200, probeSpan: 4 }  // opcional; los valores por defecto
    }
  };
}
```

Los campos (los tipos en [`kino.d.ts`](reference/index.md), `KinoClockLive`; los rangos en `contract.json`,
`output.clockLive`):

| Campo | Qué es | Reglas |
| --- | --- | --- |
| `template` | la dirección de un segmento | obligatorio; `{seg}` obligatorio, puede repetirse; `{mc}` opcional; cualquier otro `{…}` rechaza el stream (un error de tipeo nunca se descarga); como mucho 2.048 caracteres; su host se revisa como la `url` de un canal |
| `mediaCode` | lo que reemplaza cada `{mc}` | obligatorio cuando la plantilla usa `{mc}`; `^[A-Za-z0-9._~-]{1,128}$` (sin barra: no puede cambiar el host ni la ruta) |
| `grid` | las duraciones de los segmentos, que se repiten, en ms | obligatorio; de 1 a 16 números enteros de 200 a 60.000: `[4004, 6006]` son 4004 ms, luego 6006 ms, y otra vez |
| `anchor` | `{ t, s, firstStep? }`: en el instante `t` (ms, UTC) empieza el segmento número `s`, en la posición `firstStep` de `grid` | `t` y `s` obligatorios (enteros, `t` positivo); `firstStep` cuenta desde 0, por defecto 0, fuera de rango se lee como 0 |
| `rate` | ms de medio por cada 1.000 ms de reloj | por defecto 1.000; se lleva a 500..2.000 |
| `window` | `{ count?, behind? }`: la ventana lista `count` segmentos que terminan `behind` segmentos antes del borde en vivo | `count` por defecto 6 (2..20), `behind` por defecto 3 (0..20); se llevan a su rango |
| `reanchor` | `{ everySec?, probeSpan? }`: cada cuánto Kino vuelve a fijar el borde sobre segmentos reales, y hasta dónde puede buscar hacia cada lado (4 × `probeSpan` segmentos, nunca menos de 16) | `everySec` por defecto 1.200 (60..21.600), `probeSpan` por defecto 4 (0..12); se llevan a su rango |
| `segWidth` | ceros a la izquierda para `{seg}` | de 0 a 12, por defecto 0 (`000042` es ancho 6) |

El número de un segmento (`{seg}`) es su inicio en el reloj de medios, en ms: con `grid` `[4004, 6006]` y un `anchor.s` de
`1180000`, los segmentos siguientes son `1184004`, `1190010`, `1194014`… `rate` importa cuando la serie se aparta del reloj
de pared, por ejemplo con la velocidad NTSC 1001/1000, que hace que `[4004, 6006]` sume 10.010 ms.

**Estructura y ajuste.** Lo que podría ubicar mal la ventana o descargar una dirección que no querías (un `grid` malo, un
`template` sin `{seg}` o con un marcador desconocido, un `{mc}` sin `mediaCode`, un `anchor` malo, un host que las reglas
rechazan) **rechaza el stream**. Cada perilla de ajuste (`rate`, `window`, `reanchor`, `segWidth`, `firstStep`) se lleva a su
rango o a su valor por defecto, sin aviso; nunca rechaza.

**Hosts.** Cada dirección de segmento (la plantilla con sus marcadores llenos) se revisa exactamente como la `url` de un
canal: en uno de tus `hosts`, o con [`liveStreamHosts: "any"`](#live-stream-hosts) (con `channels`) o
[`streamHosts: "any"`](manifest.md#stream-hosts); nunca la red de la casa.

**Lo que hace Kino con él.**

- Antes de que empiece el canal, Kino le pide al CDN unos segmentos reales alrededor de donde el reloj pone el borde en
  vivo. Un canal del que no responde ningún segmento cuenta como fuera del aire: la persona lee que no está disponible y el
  reproductor no recibe ninguna lista.
- Mientras se ve, Kino vuelve a fijar el borde cada `reanchor.everySec` segundos (cada 20 minutos por defecto, también si
  no envías `reanchor`), así que un reloj que se desvía nunca acumula el error.
- La ventana es por lo menos tan larga como la que necesita el reproductor para arrancar con seguridad detrás del borde:
  Kino puede listar más segmentos que tu `window.count` (como mucho 20). Mientras una revisión confirmó el borde en los
  últimos 25 minutos (con el `reanchor` por defecto, mientras sus revisiones lo sigan encontrando), la ventana termina un
  segmento antes del borde, o en él con `behind: 0`, aunque pongas un `behind` mayor.
- Las revisiones que hace Kino al CDN salen de un mismo cupo que comparten todos los canales, así que ningún plugin puede
  hacer que Kino inunde un CDN con ellas (los segmentos que baja el reproductor no cuentan).

**Lo que ignora.** Con `clockLive`, la `url` se ignora, y también `alternatives` y lo que un canal en vivo nunca usa
(`audioTracks`, `durationMs`, `skip`, `expiresInSeconds`); el stream siempre se reproduce como HLS. Un `drm`, una firma por
petición (`signing`) o un `external` a su lado **rechazan** el stream. `headers` y `subtitles` siguen valiendo para cada
petición del reproductor. En un stream que no es en vivo (una película, un episodio) Kino ignora el campo, así que una `url`
vacía ahí se rechaza.

### Conserva tu apiVersion: `enhancements["27"]` { #clock-live-older }

`"apiVersion": 27` hace que todo Kino anterior a la 0.9.88 rechace tu plugin entero. Kino lee `clockLive` de tu **apiVersion
efectivo** (tu `apiVersion`, o la clave más alta de `enhancements` que aplicó), así que conserva tu base y agrega un bloque
vacío:

```json
{
  "id": "mis-canales", "name": "Mis canales", "version": "2.1.0", "apiVersion": 6, "entry": "plugin.js",
  "hosts": ["api.example.com", "cdn.example.com"],
  "capabilities": ["home", "resolve", "channels"],
  "enhancements": { "27": {} }
}
```

Un Kino con `clockLive` aplica el bloque y lee el campo; uno anterior ignora la clave y reproduce la `url` que envías al lado
de `clockLive`. Para saber mientras corre si este Kino lo va a leer, revisa
[`kino.pluginApiVersion`](kino-api.md#plugin-api-version):

```js
const conReloj = typeof kino.pluginApiVersion === "number" && kino.pluginApiVersion >= 27;
return conReloj
  ? { url: "", mime: "application/vnd.apple.mpegurl", clockLive: { /* ... */ } }
  : { url: await urlDeLaLista(ref), mime: "application/vnd.apple.mpegurl" };
```

Revisa `kino.pluginApiVersion`, no `kino.apiVersion`: en Kino 0.9.88 `kino.apiVersion` es 27 para todo plugin, pero Kino lee
`clockLive` solo de un plugin cuyo propio apiVersion efectivo es 27. Un plugin de `"apiVersion": 6` sin el bloque enviaría una
`url` vacía, que Kino rechaza.

El kit de Node todavía no modela `clockLive`: `run.mjs resolve` revisa la `url` normal, así que deja una `url` real a su lado
mientras pruebas, y prueba el reloj en Kino 0.9.88 ([Lo que el kit no puede copiar](engine-limits.md#kit-differences)).

## Tres recetas (apiVersion 3) { #recipes }

Tres formas de llenar la pestaña En vivo, de la que menos código pide a la que más control da. Cada
una es un plugin completo (mira [Canales en la pestaña En vivo](#en-vivo-tab) y
[Las funciones de canales](#live-contract) para las reglas).

### 1. Una lista M3U simple que escribe la persona { #recipe-m3u }

La persona pega la dirección de su lista (y, si la tiene, la de su guía) en Configurar; Kino la
descarga, la agrupa y reproduce cada entrada por su cuenta.

```json
{
  "id": "mi-lista", "name": "Mi lista", "version": "1.0.0", "apiVersion": 3, "entry": "plugin.js",
  "hosts": [],
  "capabilities": ["home", "resolve", "channels"],
  "liveStreamHosts": "any",
  "settings": [
    { "key": "lista", "label": "Lista M3U", "type": "url", "required": true },
    { "key": "guia", "label": "Guía XMLTV", "type": "url" }
  ]
}
```

`"hosts": []` es suficiente: la lista y la guía están en servidores que escribió la persona. Sus
streams no: una lista IPTV apunta a decenas de servidores que nadie puede declarar de antemano, y para
eso es `"liveStreamHosts": "any"` ([Canales desde cualquier servidor](#live-stream-hosts)). La persona
lo ve en la hoja de consentimiento, en rojo: "Puede reproducir canales desde cualquier servidor que
indique su lista". Déjalo por fuera cuando todos los streams estén en hosts que puedas declarar.

```js
// Kino downloads the list (and the guide), groups it and plays each entry by itself.
export async function liveCategories() {
  const guia = kino.config.get("guia");
  return [{
    playlist: {
      url: kino.config.get("lista"),
      format: "m3u",
      epg: guia ? { url: guia, format: "xmltv" } : undefined,
      hideGroups: ["Compras"],
    },
  }];
}

// Every channel comes from the list: no categories of your own to page.
export async function liveChannels() {
  return { items: [] };
}

// The manifest needs search or home; a plugin with only channels has an empty home.
export async function home() {
  return [];
}

// A direct list never calls resolve: its entries play as they are.
export async function resolve() {
  await null;
  throw kino.error("not_found");
}
```

```
node sdk/run.mjs . --config lista=https://iptv-org.github.io/iptv/countries/co.m3u live categories
```

### 2. Un token por canal { #recipe-token }

Tu API lista los canales, y cada reproducción necesita una URL recién firmada. `liveChannels`
devuelve ítems `{ id, title, ref }`; `resolve(ref)` firma la URL cuando la persona lo reproduce. El
`expiresInSeconds` de un canal se ignora: cuando se corta un stream en vivo, Kino simplemente vuelve a
llamar a `resolve`.

```json
{
  "id": "mi-tv", "name": "Mi TV", "version": "1.0.0", "apiVersion": 3, "entry": "plugin.js",
  "hosts": ["api.example.com", "cdn.example.com"],
  "capabilities": ["home", "resolve", "channels"],
  "settings": [{ "key": "token", "label": "Código de acceso", "type": "password", "required": true }]
}
```

```js
const API = "https://api.example.com";

async function api(path) {
  const r = await kino.fetch(API + path, { headers: { Authorization: "Bearer " + kino.config.get("token") } });
  if (r.status === 401) throw kino.error("auth_required", "código de acceso inválido");
  if (!r.ok) throw kino.error("unavailable", "la API respondió " + r.status);
  return r.json();
}

export async function home() {
  return [];
}

export async function liveCategories() {
  const cats = await api("/categorias"); // [{ slug, nombre }]
  return cats.map((c) => ({ id: c.slug, title: c.nombre }));
}

// One page of a category. The ref is only the channel's id: the signed URL is made on play.
export async function liveChannels({ categoryId, cursor }) {
  const page = await api("/canales?categoria=" + encodeURIComponent(categoryId) + (cursor ? "&pagina=" + encodeURIComponent(cursor) : ""));
  return {
    items: page.canales.map((c) => ({ id: c.id, title: c.nombre, categoryId, ref: c.id, logo: c.logo, number: c.numero })),
    next: page.siguiente || undefined,
  };
}

// Called on every play, and again when the stream is cut: always a fresh token.
export async function resolve(ref) {
  const s = await api("/firmar/" + encodeURIComponent(ref)); // { url: "https://cdn.example.com/…?token=…" }
  return { url: s.url, mime: "application/vnd.apple.mpegurl" };
}
```

```
node sdk/run.mjs . --config token=... live channels noticias
```

### 3. Mixto { #recipe-mixed }

Tu propia categoría "Destacados" con ítems de `stream` en línea (se reproducen sin llamar a tu
plugin, así que cambiar entre ellos es instantáneo), más la lista completa del proveedor declarada con
`resolve: true`: Kino la descarga y la agrupa, y cada una de sus entradas se reproduce por tu
`resolve(<entry url>)`, que le pega un token.

```json
{
  "id": "mi-mezcla", "name": "Mi mezcla", "version": "1.0.0", "apiVersion": 3, "entry": "plugin.js",
  "hosts": ["api.example.com", "live.example.com", "listas.example.com"],
  "capabilities": ["home", "resolve", "channels"]
}
```

```js
// Your own featured channels: inline streams, played with no call to the plugin (fast zapping).
const DESTACADOS = [
  { id: "noticias24", title: "Noticias 24", number: 1, url: "https://live.example.com/noticias24/index.m3u8" },
  { id: "deportes", title: "Deportes", number: 2, url: "https://live.example.com/deportes/index.m3u8" },
];

export async function home() {
  return [];
}

export async function liveCategories() {
  return [
    { id: "destacados", title: "Destacados" },
    // The provider's full list: Kino downloads and groups it; each entry plays through resolve().
    {
      playlist: {
        url: "https://listas.example.com/todos.m3u",
        format: "m3u",
        epg: { url: "https://listas.example.com/guia.xml.gz", format: "xmltv" },
        resolve: true,
      },
    },
  ];
}

export async function liveChannels({ categoryId }) {
  if (categoryId !== "destacados") return { items: [] };
  return {
    items: DESTACADOS.map((c) => ({ id: c.id, title: c.title, number: c.number, categoryId, stream: { url: c.url } })),
  };
}

// Only the list's entries get here (resolve: true), with the entry's URL as the ref.
export async function resolve(url) {
  const r = await kino.fetch("https://api.example.com/token");
  if (!r.ok) throw kino.error("unavailable", "no hay token");
  const { token } = r.json();
  return { url: url + (url.includes("?") ? "&" : "?") + "token=" + encodeURIComponent(token) };
}
```

Aquí los streams de la lista tienen que estar en tus `hosts` (`live.example.com`), porque este
manifiesto no declara `"liveStreamHosts": "any"`; `live categories` cuenta como descartadas las
entradas que no lo estén.

```
node sdk/run.mjs . live categories
node sdk/run.mjs . live channels destacados
```

El demo publicado [Tu servidor](cookbook.md#own-server) (1.5.0) usa las tres formas a la vez (canales
con `ref`, canales con `stream` en línea y una lista M3U con guía XMLTV), más una segunda lista con
`resolve: true` cuyos enlaces necesitan su token, `liveSearch` y `liveChannels` paginado
([Las funciones de canales](#live-contract)), todo en el servidor propio de la persona: mira
`liveCategories`, `channel`, `liveChannels`, `liveSearch` y `resolveListEntry` en su
[`plugin.js`](https://github.com/kinotvapp/kino-plugin-own-server/blob/main/plugin.js#L357-L436).
