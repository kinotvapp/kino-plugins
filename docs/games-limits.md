# Límites, el muro de red, salas y publicación { #games-limits }

!!! note "Disponible con Kino 1.1.0"
    Todo lo de esta página es de apiVersion 41 (Kino 1.1.0), salvo `devices`, que es de apiVersion 42 (también Kino
    1.1.0). Las demás páginas de Kino Juegos: [Kino Juegos: qué es](games-start.md), [Tu primer juego y el manifiesto](games.md),
    [El lienzo y el kit de juegos](games-canvas.md) y [Herramientas y servidores MCP](games-tools.md).

## Todos los números { #limits }

Los valores salen de `contract.json` (`manifest.screen.web` y `kinoWeb`); el kit los lee de ahí.

| Qué | Tope |
| --- | --- |
| Archivos por juego | 200 |
| Un archivo | 64.000.000 bytes |
| Todos los archivos juntos | 128.000.000 bytes |
| El índice de archivos (`kino-files.json`) | 2.000.000 bytes |
| El manifiesto | 16 KB (por eso existe el índice) |
| Una ruta | 200 caracteres |
| Capítulos (`packs`) | 32 por juego, 64.000.000 bytes cada uno, 512.000.000 bytes entre todos; menos de 32.000.000 en total también se descargan por datos móviles; un error de red se reintenta 5 veces |
| `screen.label` | 20 caracteres |
| Android System WebView | 124 o más nuevo |
| `kino.app.ready()` | la pantalla de carga se quita sola a los 10 s |
| `kino.storage` | 256 KiB para el plugin, compartido con su JavaScript, sincronizado; `ttlMs` de 1 a 2.592.000.000 |
| `kino.app.prompt` | `title` y `hint` de 80 caracteres, el texto de 1 a 200 caracteres, uno a la vez |
| El toque de la persona | 2 s; un toque sirve para un `go`, un `pick`, un `open`/`join` de sala o una `kino.script.call` como acción |
| `kino.image` | 8.000.000 bytes y 4096 px por lado por imagen, un cuarto de la memoria de Kino (máximo 48 MB) por sesión, 16 cargas esperando, 30 cargas cada 10 s |
| `kino.plugins` | argumento de 64 KB, 30 llamadas por puerta cada 10 s, 10 s por llamada, 4 a la vez por página (`rate_limited`, nunca en cola) |
| `kino.script.call` | 20 s por llamada, 10 llamadas por segundo, 4 a la vez; nombre de 1 a 32 caracteres; error de máximo 200 caracteres |
| `kino.web.post` | 32 mensajes (8 MiB) esperando a la página |
| Peticiones esperando | 64 peticiones o 16 MiB de ellas todavía esperando la respuesta de Kino: la siguiente rechaza `rate_limited` de una vez |
| Vibración | pulso de máximo 500 ms, patrón de máximo 20 entradas y 5000 ms, máximo 10 llamadas por segundo |
| `kino.motion` | 60 Hz (`"game"`) o 15 Hz (`"ui"`) |
| Una hoja de sprites | se rechaza al cargar si pasa el tamaño de textura del aparato (4096 px por defecto) |
| Mensaje de sala | máximo 8192 bytes y 4 niveles ([Salas](rooms.md#room-limits)) |
| Código de sala de un juego | de 8 a 12 dígitos |

### Extensiones y rutas { #files }

| Regla | Valor |
| --- | --- |
| Extensiones | `html htm js mjs css json txt png webp jpg jpeg gif svg ogg mp3 wav m4a woff2 woff ttf otf fnt xml tmj tsj mp4 webm wasm glb gltf bin ktx2 hdr data wad pck` |
| Rutas | relativas, máximo 200 caracteres, tramos de letras, dígitos, `.`, `_` y `-`, ningún tramo `.` o `..`, ninguna ruta absoluta, ninguna barra invertida, únicas sin importar mayúsculas (los archivos del juego y los de cada capítulo juntos), nunca empezando con `_kino/` (en cualquier combinación de mayúsculas: son las direcciones propias de Kino, como `/_kino/img/`) ni con un primer tramo `packs/` (en cualquier combinación de mayúsculas: esa carpeta es de los capítulos) |
| Un archivo | no vacío |

Cualquier otra extensión rechaza la instalación con un error claro para el autor; `npm run build` también lo dice, antes de
que publiques. Un `.md` junto al juego se salta, no se rechaza. Un mapa de Tiled se entrega en JSON, como `.tmj` o `.json`
(con sus tilesets en `.tsj` o dentro del mapa); el kit no lee el `.tmx`/`.tsx` de XML.

## Las reglas de la página { #page-rules }

Una página de juego no llega a ninguna red. Kino lo impone con una política estricta, y unas cuantas costumbres comunes de
la web no funcionan ahí. `node sdk/validate.mjs .` rechaza lo que Kino rechaza y avisa de lo que Kino bloquea mientras el
juego corre.

- **Nada de elementos `<link>`**, sea cual sea su `rel`: Kino responde 403 a cualquier archivo `.html`, `.htm`, `.svg` o
  `.xml` que tenga uno. Pon el CSS en `<style>` o cárgalo con `@import url(style.css)`, y las fuentes con `@font-face`.
- El mismo 403 vale para marcado con una etiqueta de marco, `srcdoc`, un `<!ENTITY>` o `<!ATTLIST>` de XML,
  `<?xml-stylesheet?>`, `x-dns-prefetch-control`, reglas de especulación, o un byte NUL/ESC. Guarda los archivos en UTF-8.
- **Nada de manejadores en línea** (`onclick="..."`, `onload="..."`): nunca corren. Usa `addEventListener`.
- **Nada de URL `javascript:`**, en enlaces, `location` o `iframe.src`: nunca corren.
- **Nada de `document.write` ni `writeln`**: lanzan un error. Arma el DOM con `createElement`, o con `innerHTML` (un texto
  HTML que nombra un enlace, `srcdoc` o una entidad XML también lanza ahí).
- **Nada de documentos de `XMLHttpRequest`**: `responseType = "document"` lanza un error y `responseXML` es `null`. Usa
  `DOMParser` sobre el texto.
- **Nada de marcos, objetos ni embebidos** (`<iframe>`, `<frame>`, `<object>`, `<embed>`): la página es un solo
  documento. Kino responde 403 a marcado con una de esas etiquetas, y `createElement("iframe")` (o `frame`, `object`,
  `embed`, en cualquier espacio de nombres, o un elemento propio que extienda uno de ellos) lanza un error. Usa el lienzo o
  capas del DOM, y escenas separadas para mantener aparte las partes del juego.
- **El HTML pegado o soltado se ignora**: un soltar que trae HTML se cancela, y un pegado HTML llega al juego como texto
  simple que inserta Kino: tu propio manejador de pegado no corre para él. Pegar y soltar texto simple no cambia.
- **Un `<script>` en línea en tu `.html` está bien**: Kino le pone un nonce nuevo a cada uno al servir la página. Un script
  que creas al correr también necesita ese nonce: `s.nonce = document.currentScript.nonce` (léelo mientras corre tu
  script en línea), o cárgalo de un archivo (`s.src = "level2.js"`).
- **Exportaciones de motores** (Godot, Unity, Construct, los shells de Emscripten): suelen traer un `<link rel="icon">` o
  una hoja de estilos enlazada y atributos `onload=`/`onclick=`. Quita los enlaces (pasa el CSS a `<style>`) y convierte
  los atributos en `addEventListener` antes de hacer la lista de archivos.

## El muro de red { #network-wall }

**La página no tiene red. Ni siquiera hacia los hosts que declara el plugin.** Es a propósito: Kino no tiene servidor
propio y tiene una lista fija de hosts, y una página web puede hacer muchas más cosas que el motor de plugins.

| Lo que la página intenta | Qué pasa |
| --- | --- |
| `fetch` o `XMLHttpRequest` de **tus propios archivos declarados** | Funciona (el kit carga los JSON así). |
| `import()` dinámico de tus `.js` / `.mjs` | Funciona. |
| Web Workers (también desde URL `blob:`) y WebAssembly | Funcionan, detrás del mismo muro: un worker puede pedir tus archivos y nada más. |
| `fetch`, `XMLHttpRequest` o `WebSocket` a cualquier otra dirección | Falla. |
| `RTCPeerConnection` | Falla. |
| Una imagen, un script o una hoja de estilos `https://` de otro sitio, o CSS remoto con `@import` | Falla. Una imagen remota llega con [`kino.image.load`](games-canvas.md#kino-image): Kino la trae, la página nunca. |
| Service workers | Fallan. |
| `fetch` o `WebSocket` dentro de un Worker | Fallan, igual que en la página. |
| Marcos, `<object>` / `<embed>`, un documento de XHR, `document.write` | Se rechazan ([reglas de la página](#page-rules)). |
| Ventanas emergentes, navegar fuera de la página, descargas | No hay. |
| Cámara, micrófono, ubicación | No hay. |
| Cookies | No hay: guarda en [`kino.storage`](games-canvas.md#kino-storage) (o `localStorage`, que se apoya en él y se sincroniza). |

- La página se sirve desde un origen privado (`https://<hash>.game.kino.invalid/`) y solo se responden las **rutas exactas
  que declaraste**; todo lo demás es un 403 o un 404.
- Empaca cada biblioteca, fuente y sonido en tus archivos: no hay CDN.
- Lo que necesite internet lo hace tu `plugin.js`, que corre en el motor de plugins con sus hosts y sus capacidades
  aprobadas, y la página se lo pide con [`kino.script`](games-canvas.md#kino-script). Lo que comparten los amigos va por
  [`kino.room`](#rooms).
- El muro se midió con **Android System WebView 124**: con un WebView más viejo, o uno cuya versión Kino no puede leer, el
  juego no abre y Kino le pide a la persona actualizar «Android System WebView».
- Los mosaicos **Red** y **Red 2** de la [comprobación del motor](games.md#engine-check) intentan cada uno de estos caminos
  en tu aparato (y más: pistas de red desde JavaScript, sockets en `window.open`, `data:` y `blob:` de nivel superior,
  `setHTMLUnsafe`, `document.open` con tres argumentos...) y muestran cada uno como bloqueado o alcanzado.

## Salas y multijugador { #rooms }

`kino.room` es el [`kino.room` del propio plugin](rooms.md#room) expuesto a la página, con las mismas reglas, topes y
códigos de error: un buzón de corta vida **alojado en el aparato de una persona**, consultado más o menos una vez por
segundo. Sirve para puntajes y un reto entre dos («mira el puntaje del otro en vivo»), no para jugar en tiempo real. No hay
una tabla de líderes que dure; fuera de un reto solo queda el récord personal (sincronizado).

Una sala necesita la capacidad `room` en el manifiesto, con su línea roja de consentimiento que la persona aprueba
([el consentimiento](rooms.md#consent)); y como es una capacidad además de `screen`, el juego vuelve a declarar `hosts`.
Hasta que la persona la aprueba, las llamadas rechazan `permission_denied`: maneja ese rechazo y deja que el juego funcione
sin sala.

```js
// Host: open a room and show the words and the code to the friend.
const { words, code, expiresAtMs } = await kino.room.open({ ttlMin: 30, max: 2, name: "Ana", codeDigits: 8 });

// Guest, on another device: pass the host's words. Kino asks the person for the code in its own dialog.
const joined = await kino.room.join({ words, name: "Luis" });   // keep joined.handle

// Either side: send your score (an object, at most 8,192 bytes).
await kino.room.send({ score: 120 });
await kino.room.send({ score: 120 }, { to: "all", session: joined.handle });

// Poll about once a second; pass the last answer's `last` as `since`.
let since = 0;
const timer = setInterval(async () => {
  const box = await kino.room.inbox({ since });
  since = box.last;
  for (const ev of box.events) if (ev.kind === "msg") showRivalScore(ev.payload.score);
}, 1000);

const people = await kino.room.members();      // [{ memberId, name, host }]
const st = await kino.room.state();            // { role: "host" | "guest" | "none", joined, hosted }
await kino.room.close();                       // end it (the host) or leave it (a guest)
```

| Llamada | Notas |
| --- | --- |
| `open(options?)` | `{ ttlMin?, max?, name?, codeDigits? }` → `{ code, words, expiresAtMs }`. Solo desde el toque de la persona, y un toque abre una vez. `codeDigits` de 8 a 12 en un juego. |
| `join({ words, name? })` | → `{ handle, memberId, host: { name }, expiresAtMs }`. Solo desde el toque de la persona; **sin `code`** ([abajo](#room-code)). |
| `send(payload, { to?, session? })` | Un objeto JSON de máximo 8192 bytes y 4 niveles. Sin toque. |
| `inbox({ since?, limit?, session? })` | → `{ events, last, more, reachable }`. Sin toque. |
| `members({ session? })` | → `[{ memberId, name, host }]`, nunca una dirección. Sin toque. |
| `close({ session? })` | Termina la sala (el anfitrión) o sale de ella (un invitado). Sin toque. |
| `state()` | → `{ role, joined, hosted }`. Sin toque. |

Las funciones, los eventos (`msg`, `join`, `leave`, `closed`), los topes y los códigos de error (`room_denied`,
`room_closed`, `room_full`, `room_unreachable`, `room_busy`, `rate_limited`, `permission_denied`, `bad_request`) están
completos en [Salas por internet](rooms.md#room).

### Las tres reglas de las salas de un juego { #room-code }

Las salas de un juego pueden juntar a gente que la persona no conoce, así que tienen tres reglas que las salas de otros
plugins no tienen. Valen para todo el plugin, no solo para su página: el propio script del plugin (`web_<nombre>`,
`screenEvent`...) recibe el mismo largo de código, y su `kino.room.join` se rechaza con `permission_denied` (solo entra el
`join` de la página, a través del diálogo de Kino).

1. **El código viene de la persona, nunca de la página.** `join` recibe solo `{ words, name? }` (un `code` se rechaza con
   `bad_request`). El toque abre el diálogo propio de Kino, con el título «"tu plugin" quiere unirte a una sala», donde la
   persona escribe el código que le mostró el anfitrión; el `join` corre con ese. La página recibe la respuesta del `join`,
   o un error: `cancelled` cuando la persona se echó para atrás, o el código propio de la sala (`room_denied` para un código
   equivocado, etc.). Nunca ve el código.
2. **Los códigos tienen 8 dígitos o más** (`kinoRoom.codeDigits.webMin` en el contrato): `open({ codeDigits })` acepta de 8
   a 12, y un juego entra solo con un código de 8 o más.
3. **Kino muestra quién está en la sala.** Mientras el juego tiene una sala, una etiqueta pequeña («Sala · 3 personas») se
   muestra unos segundos cada vez que cambia el número de personas. El menú de pausa de Kino (Atrás) lista a los miembros con
   los nombres que escogieron los juegos, tiene *Salir de la sala* (este aparato sale; una sala alojada se cierra) y, para
   el anfitrión, *Expulsar* junto a cada invitado. Un invitado expulsado aparece como `leave` en el buzón de todos, y su
   propia sesión termina (`closed`) en su siguiente consulta. Expulsar no es vetar: quien todavía tenga las palabras y el
   código puede volver a entrar. Para dejar a alguien fuera de verdad, sal y abre una sala nueva (palabras nuevas, código
   nuevo).

Trata cada mensaje que recibes como datos no confiables: revisa su tipo, sus campos exactos y sus tamaños, acota los
textos y nunca lo ejecutes ni lo dibujes como marcado. La sala se cierra con `close`, al llegar a su duración, o si Kino
se queda mucho tiempo en segundo plano.

### Otras formas de jugar con otros { #multiplayer }

- **Por turnos o por puntaje**: una sala basta, consultando `inbox` una vez por segundo.
- **Con lo que ofrece otro plugin**: las [puertas](games-canvas.md#kino-plugins) de un proveedor (por ejemplo, las líneas
  de un personaje) llegan por `kino.plugins`, sin que el juego declare hosts.
- **Con un servicio tuyo**: tu `plugin.js` puede hablar con tus hosts (o abrir `kino.ws` si declara `socket`), y la página
  se lo pide con [`kino.script`](games-canvas.md#kino-script); cada capacidad que agregues aparece en la hoja de
  instalación.
- Lo que pasa entre aparatos de la misma persona (partidas, récords, logros) ya se sincroniza con `kino.storage`.

## Publicar { #publish }

Un juego se publica igual que cualquier plugin ([Publicar tu plugin](publish.md)): un repositorio público de GitHub con
`kino-plugin.json` en la raíz, la entrada, el `kino-files.json`, la carpeta `game/` y, si tienes, `packs/`. La gente lo
instala escribiendo `usuario/repositorio` y lo encuentra en la tienda si cumples [los pasos para aparecer](listed.md).

- **Sube `version` en cada actualización** (un `MAJOR.MINOR.PATCH` estrictamente mayor). Kino vuelve a descargar los
  archivos declarados y revisa todos los tamaños y hashes otra vez. Corre `npm run build` (o `npm run sign`) antes de
  cada commit que toque `game/` o `packs/`: una lista vieja rechaza la instalación.
- **Juegos en la tienda**: un plugin con `screen.web` siempre queda en la categoría **games**, y la tienda lo muestra en
  la lista **Juegos**. Con [`devices`](games.md#devices) decides si aparece en la TV, en el celular o en los dos.
- **Nombre**: `screen.label` (máximo 20 caracteres) es lo que se lee en el menú; `name` y `description` son lo que
  se lee en la tienda.
- **GitHub tarda**: los archivos crudos tienen un caché de unos cinco minutos, así que un cambio recién subido puede tardar
  eso en verse.

### La revisión { #review }

Nadie aprueba los plugins de la comunidad a mano: la tienda integrada, Kino Plugins, arma su lista cada 10 minutos con los repositorios que cumplen las reglas, y el dueño mantiene una lista de bloqueo ([Aparecer en Kino](listed.md)). Lo que sí
revisa Kino, siempre y en el aparato de cada persona:

- el manifiesto, con las mismas reglas de `node sdk/validate.mjs .`;
- cada archivo del juego, su tamaño y su sha256, al instalar y en cada actualización (y cada capítulo, al descargarlo);
- la firma v2, si el plugin va firmado;
- el muro de red, mientras el juego corre.

La hoja de instalación muestra la línea «Trae un juego o página propia (sin internet), N MB» y, aparte, cada capacidad que
declares además de `screen`, con sus propias palabras. Lo que hace cada autor con su juego es responsabilidad suya, como
con cualquier plugin.

**Antes de publicar, revisa que:**

- `npm run build` (o `npm run sign`) corrió después del último cambio, y `node sdk/validate.mjs .` no muestra problemas;
- la página no tiene `<link>`, `on*` en línea, `javascript:`, `document.write`, marcos ni nada de otro host;
- todo texto visible pasa por `t({ es, en })`;
- el juego se juega con las flechas y OK en una TV (o declara `"devices": ["phone"]`) y con el dedo en un celular (o declara
  `"devices": ["tv"]`);
- el juego se pausa con `onPause` (el `loop()` del kit lo hace) y se ve bien en vertical y horizontal (o fija la
  orientación);
- lo probaste en un aparato real con `npm run push` ([modo desarrollador](games.md#developer-mode)), incluida una TV box
  si la TV está entre tus plataformas;
- no declaraste `storageLarge`, y `"hosts": []` si las capacidades son solo `["screen"]`.
