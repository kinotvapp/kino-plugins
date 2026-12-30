# El lienzo web y el kit de juegos { #games-canvas }

!!! note "Disponible con Kino 1.1.0"
    Todo lo de esta página es de apiVersion 41 (Kino 1.1.0). Empieza por [Kino Juegos](games-start.md) si todavía no
    tienes un juego; los números y lo que la página no puede hacer están en [Límites, red, salas y publicación](games-limits.md).

Esta página tiene dos partes: **el puente**, el objeto `kino` que Kino pone dentro de tu página, con cada llamada y sus
tipos; y **el kit de juegos**, una biblioteca opcional de módulos ES que resuelve lo de siempre (el bucle, los controles,
los sprites, la pantalla, la física, los menús, el sonido...).

## El puente: `kino` dentro de la página { #bridge }

Kino inyecta un objeto `kino` antes de que corran tus scripts, solo en la página del propio plugin. Cada llamada que puede
fallar o esperar devuelve una **Promise**; el objeto está congelado. **Cada registro de un oyente devuelve una función para
darlo de baja**:

```js
const off = kino.input.on((e) => console.log(e));   // off() stops it
```

| Parte | Para qué |
| --- | --- |
| [`kino.device`](#kino-device) | TV o celular, tamaño, densidad, zona segura, idioma, movimiento reducido, colores del tema. |
| [`kino.app`](#kino-app) | Listo, pausa y reanudación, foco de audio, salir, orientación, abrir una página de Kino, pedir texto. |
| [`kino.input`](#input) | Teclas, toques, deslizamientos, ratón, rueda; cursor y captura del puntero. |
| [`kino.storage`](#kino-storage) | Guardar, sincronizado entre los aparatos de la persona. |
| [`kino.haptics`](#haptics) | Vibración del celular o del control. |
| [`kino.motion`](#kino-motion) | Giroscopio, acelerómetro e inclinación. |
| [`kino.image`](#kino-image) | Una imagen de internet que trae Kino, o una foto que escoge la persona. |
| [`kino.packs`](#kino-packs) | Los capítulos descargables. |
| [`kino.plugins`](#kino-plugins) | Las puertas de otros plugins (el [protocolo entre plugins](protocol.md)). |
| [`kino.script`](#kino-script) | Pedirle cualquier otra cosa al `plugin.js` de tu plugin. |
| [`kino.room`](games-limits.md#rooms) | Salas por internet entre amigos. |

### Tipos de TypeScript { #types }

`kino.d.ts` del kit declara el `kino` de la página en `namespace KinoWebPage` (el del motor de plugins es otro objeto).
En el script de la página:

```js
/** @type {KinoWebPage.Kino} */ const kino = window.kino;
```

o, en TypeScript, `declare const kino: KinoWebPage.Kino;`. No cargues las dos declaraciones en un mismo proyecto.

### Errores { #errors }

Una llamada rechaza con un `Error` cuyo `.code` es uno de: `bad_args`, `bad_request` (una petición mal formada o
demasiado anidada, u opciones de sala malas), `invalid_request` (una clave de guardado o un `ttlMs` malos), `unknown_op`,
`unsupported`, `rate_limited`, `too_large`, `busy`, `needs_press` (una llamada que solo corre justo después de que la
persona presiona algo), `unknown_pack`, `internal` (una falla del lado de Kino), `not_found`, `timeout`, `failed` (estos
tres de [`kino.script`](#kino-script)), los códigos de imagen de [`kino.image`](#kino-image), un código de puerta
([`kino.plugins`](#kino-plugins)) o un código de sala ([salas](games-limits.md#rooms)).

Cualquier llamada rechaza `rate_limited` de una vez mientras 64 peticiones (o 16 MiB de ellas) siguen esperando la
respuesta de Kino.

### El toque de la persona { #press }

Unas pocas llamadas actúan por la persona, así que corren solo **dentro de los 2 s siguientes a una acción propia de la
persona en la página** (una tecla, un toque, un clic; nunca un movimiento), y **un toque sirve para una sola de ellas**:
`kino.app.go`, `kino.image.pick`, `kino.room.open` y `join`, y una `kino.script.call` que corre como acción de la persona.
Las puertas (`kino.plugins`) también cuentan como acción de la persona en esa ventana, pero no gastan el toque. Fuera de
la ventana, esas llamadas rechazan `needs_press`.

## `kino.device` { #kino-device }

Un objeto simple, actualizado en su lugar cuando cambia (girar el celular, cambiar de tamaño, la zona segura):

```js
kino.device.kind;           // "tv" | "phone"
kino.device.orientation;    // "landscape" | "portrait"
kino.device.width;          // CSS px
kino.device.height;
kino.device.dpr;            // device pixels per CSS px
kino.device.safeArea;       // { top, right, bottom, left } in CSS px: notch, rounded corners, gesture bar
kino.device.lang;           // "es" | "en"
kino.device.reducedMotion;  // true when the person asked for less motion
kino.device.theme;          // Kino's theme tokens as "#AARRGGBB" strings: accent, onAccent, surface, textPrimary, outline, focus, onFocus ...
const off = kino.device.onChange((d) => { /* rotation or resize: draw again */ });
```

Kino **no** pausa ni reinicia el juego cuando el celular gira: la misma página sigue viva y recibe el cambio.

## `kino.app` { #kino-app }

```js
await kino.app.ready();                 // hide Kino's loading screen; call it once your assets loaded (automatic after 10 s)
const offPause = kino.app.onPause(() => {});    // Kino paused the game: stop your loop and your sounds
const offResume = kino.app.onResume(() => {});
const offFocus = kino.app.onAudioFocus((e) => {});  // e.focus is "loss" | "transient" | "duck" | "gain"
await kino.app.exit();                  // leave the game, back to where it opened from
const ok = await kino.app.setOrientation("landscape");  // "any" | "landscape" | "portrait"; true on a phone, false on a TV
await kino.app.go({ titleByIds: { tmdb: 10378, kind: "movie" } }); // one of Kino's pages, right after the person's press
const name = await kino.app.prompt({ title: "Your name", maxLength: 12 }); // Kino's own keyboard dialog: the text, or null
```

| Llamada | Responde | Notas |
| --- | --- | --- |
| `ready()` | `Promise<void>` | Quita la pantalla de carga de Kino (sola a los 10 s). |
| `exit()` | `Promise<void>` | Sale del juego, de vuelta a donde se abrió. |
| `setOrientation(value)` | `Promise<boolean>` | `"any"`, `"landscape"` o `"portrait"`. `true` en un celular, `false` en una TV. Un valor desconocido rechaza `bad_args`. |
| `go(shape)` | `Promise<true>` | Una página de Kino ([abajo](#app-go)). |
| `prompt(options?)` | `Promise<string \| null>` | El diálogo de texto de Kino ([abajo](#app-prompt)). |
| `onPause(cb)`, `onResume(cb)` | función para dar de baja | [Ciclo de vida](#lifecycle). |
| `onAudioFocus(cb)` | función para dar de baja | `e.focus`: `"loss"`, `"transient"`, `"duck"` o `"gain"` ([sonido](#audio)). |

### `kino.app.go`: abrir una página de Kino { #app-go }

`go(shape)` recibe exactamente una de las formas `go` del protocolo de pantallas, leída con las mismas reglas que el
[`go` de una pantalla](screens.md#go): `titleByIds` (la página de un título en Kino), `episode` (un capítulo de la serie de
otro plugin), `plugin` (la pantalla o la búsqueda de otro plugin: `{ repo, route?, args?, query? }`), `search`
(`{ q?, scope? }`, ninguna otra clave), `url` e `installPlugin` (la hoja de instalación de Kino para un plugin, por ejemplo
el proveedor de una puerta que usa el juego).

- Corre solo dentro de los 2 s siguientes al toque de la persona (`needs_press` si no), y **un toque abre una página**: el
  siguiente `go` necesita un toque nuevo.
- Una forma mala, una clave desconocida o un `plugin` que nombra al propio plugin del juego rechazan `bad_args`.
- Resuelve `true` cuando Kino **aceptó** la petición. Kino todavía puede negarse después (el candado de 18+, un plugin que
  no está instalado, una dirección que Kino no abre) y entonces se lo dice a la persona con su propio mensaje; la página
  no se entera del motivo.
- El juego se pausa (`onPause`) mientras la persona está en esa página, y cuando vuelve, Kino muestra su menú de pausa: el
  juego sigue con *Seguir*.

```js
kino.input.on((e) => {
  if (e.type === "down" && e.key === "start" && missingChat)
    kino.app.go({ installPlugin: { repo: "owner/kino-plugin-chat" } }).catch(() => {});   // needs_press, bad_args...
});
```

### `kino.app.prompt`: texto desde el teclado de Kino { #app-prompt }

`prompt({ title?, hint?, initial?, maxLength?, kind? })` muestra el diálogo de texto de Kino (el teclado de la TV, el del
celular o uno físico) mientras el juego se pausa, y resuelve con el texto (cortado a `maxLength`) o `null` cuando la
persona cancela.

- `title` y `hint`: máximo 80 caracteres cada uno; `maxLength`: de 1 a 200 (por defecto 200); `initial`: máximo
  `maxLength`; `kind`: `"text"` (por defecto), `"number"` o `"code"`. Cualquier otra cosa rechaza `bad_args`.
- Uno a la vez: un segundo `prompt` mientras se muestra otro rechaza `busy`.
- **Después de cancelar, el siguiente `prompt` necesita un toque nuevo** (`needs_press` hasta que la persona presione algo
  en la página), así un juego que vuelve a preguntar ante un `null` nunca le quita a Atrás el menú de pausa de Kino.
- El widget [`textField`](#ui) del kit lo abre con OK o un toque.

## Guardar: `kino.storage` y `localStorage` { #kino-storage }

El mismo almacén, topes y reglas que el [`kino.storage`](kino-api.md#storage) del motor de plugins (256 KiB por plugin,
**sincronizado** entre los aparatos de la persona). El JavaScript del plugin y la página comparten los registros.

```js
await kino.storage.set("best", "42");
await kino.storage.set("daily", "seen", { ttlMs: 24 * 60 * 60 * 1000 }); // expires; 1 to 2,592,000,000 ms
const best = await kino.storage.get("best");   // string | null
await kino.storage.remove("daily");
const keys = await kino.storage.keys();        // string[]
```

- Pasado el tope, la llamada rechaza con `code: "too_large"`. Los valores son textos: usa `JSON.stringify` para objetos.
  `get` responde `null` para una clave que no existe o que venció.
- `localStorage` y `sessionStorage` también funcionan, porque muchos juegos HTML5 los llaman sin revisar:
  `sessionStorage` vive en memoria, y `localStorage` se apoya en `kino.storage` (con un prefijo), así que persiste y **se
  sincroniza** como cualquier registro. Pasado el tope, una escritura de `localStorage` solo aparece como un
  `console.warn`; `kino.storage` es la llamada que te avisa. En código nuevo, prefiere `kino.storage`.
- La página no tiene cookies.
- El kit guarda ahí sus cosas: los récords ([`records`](#sound)), los logros ([`achievements`](#achievements)), los
  volúmenes y el silencio del sonido.
- Con `storageLarge`, el almacén pasa a ser solo del aparato y **deja de sincronizarse**: no lo declares en un juego
  ([el manifiesto](games.md#manifest)).

## `kino.image` { #kino-image }

La página sigue **sin red**: Kino trae la imagen por ella, o la persona escoge una, y la sirve en el propio origen de la
página, así que el `url` de la respuesta funciona en `<img>`, `drawImage` y el `Sheet` del kit.

```js
const img = await kino.image.load("https://cdn.example.com/art/hero.png", { maxBytes: 2_000_000 });
// { id: "3f9c0a1b2c3d4e5f", url: "/_kino/img/3f9c0a1b2c3d4e5f", width: 512, height: 512 }
const pic = await kino.image.pick();     // the system photo picker; only right after the person's own press
```

- `load(url, { maxBytes? })`: **solo https**, con las reglas del `kino.fetch` del propio plugin (los hosts que declara y
  que la persona aprobó, nunca la red de la casa, cada redirección revisada; un juego con `"hosts": []` no llega a
  ninguno) más las imágenes de TMDB de Kino (`image.tmdb.org`). `maxBytes` de 1 a 8.000.000 (el valor por defecto).
- `pick()`: el selector de fotos de Android, sin permiso, una imagen. Solo abre justo después del toque de la persona
  (`needs_press` si no, y un toque abre un selector); una TV box sin selector responde `unsupported`. La imagen nunca sale
  del aparato: Kino la decodifica (también HEIC, desde Android 9), la endereza, la reduce a 4096 px en su lado más largo y
  la vuelve a escribir como JPEG (PNG si tiene transparencia), así que llega a la página **sin sus metadatos** (ni GPS, ni
  cámara, ni fecha).
- Toda imagen: PNG, JPEG, WebP o GIF según sus primeros bytes (un SVG o una página es `not_image`), máximo 8.000.000
  bytes y 4096 px por lado (`too_large`). Se queda en memoria solo esta sesión (un cuarto de la memoria de Kino, máximo
  48 MB; sale la menos usada) bajo un id imposible de adivinar (16 caracteres hexadecimales), y desaparece cuando el juego
  se cierra.
- Máximo 16 cargas esperando o corriendo (`busy`) y 30 cada 10 s (`rate_limited`): carga tu arte una vez, nunca en
  `draw()`.
- Códigos: `bad_args`, `needs_press`, `not_allowed` (no es https, o un host al que el plugin no puede llegar),
  `too_large`, `not_image`, `failed`, `cancelled` (la persona cerró el selector, o el juego se pausó), `unsupported`,
  `busy`, `rate_limited`.

| Tipo | Campos |
| --- | --- |
| `KinoImage` | `id` (16 hexadecimales en minúscula), `url` (`"/_kino/img/<id>"`), `width`, `height` |

## `kino.motion` { #kino-motion }

El giroscopio, el acelerómetro y la inclinación del aparato, leídos de forma nativa (el WebView de Android no tiene
eventos de movimiento confiables) y ya girados según la rotación de la pantalla: x a la derecha, y hacia arriba.

```js
kino.motion.available;                                   // { gyro, accel, tilt }: which sensors this device has
const kinds = await kino.motion.start({ rate: "game", kinds: ["tilt", "accel"] });   // the kinds actually started
const off = kino.motion.on((e) => {
  // e = { type: "motion", t, gyro?: { x, y, z } (rad/s), accel?: { x, y, z } (m/s², gravity included),
  //       tilt?: { pitch, roll, yaw } (degrees; roll > 0: right edge down, pitch > 0: top edge down) }
});
await kino.motion.stop();
```

- `start({ rate?, kinds? })`: `rate` `"game"` (60 Hz, por defecto) o `"ui"` (15 Hz); `kinds` cualquiera de `gyro`,
  `accel`, `tilt` (por defecto todos). Un `start` nuevo reemplaza al anterior. Resuelve con los tipos que este aparato pudo
  iniciar (`[]` en un aparato sin esos sensores); un ritmo o un tipo desconocido rechaza `bad_args`.
- `on(fn)` recibe como mucho un evento por intervalo con la última lectura de cada tipo, y uno último cuando el aparato
  queda quieto. `t` es el reloj de Kino en ms.
- Los sensores corren solo mientras el juego se juega: Kino los detiene al pausar, al pasar a segundo plano y al cerrar, y
  los vuelve a iniciar al reanudar.
- El kit tiene [`tilt()` y `shake()`](#motion-input) encima.

## `kino.packs`: capítulos descargables { #kino-packs }

El lado de la página de los [capítulos descargables](games.md#packs). Los archivos de un capítulo responden en
`/packs/<id>/<ruta>` solo cuando su estado es `ready`.

```js
const all = await kino.packs.list();      // [{ id, title: { es, en }, bytes, state, progress }]
await kino.packs.download("world-2");     // queued now, the game waiting for it; { background: true }: no hurry
const off = kino.packs.on((e) => { /* { id, state, progress } on every change */ });
await kino.packs.cancel("world-2");       // stop a queued or running download
await kino.packs.remove("world-2");       // free the space; state back to "absent"
```

- `state`: `absent`, `queued`, `downloading`, `ready` o `failed`; `progress` de 0 a 1; `bytes`, el total declarado.
- Una descarga sigue la [regla de red](games.md#packs): un juego cuyos capítulos suman 32.000.000 bytes o más espera
  (`queued`) el Wi-Fi mientras el interruptor *Solo con Wi-Fi* del plugin está prendido.
- Un id que no tiene forma de id de capítulo rechaza `bad_args`, uno sin declarar `unknown_pack`; un Kino sin capítulos
  responde `unsupported`.
- En el kit: `awaitPack(id, { onProgress, download })` resuelve cuando el capítulo está listo (y lo pide si está ausente o
  falló; con `download: false` solo espera una descarga que empezó otro); `packProgress({ id })` es una etiqueta y una
  barra listas; `loadPackAssets({ pack, images, sheets, sounds })` es `loadAssets` con nombres relativos al capítulo.

```js
import { awaitPack, packProgress, loadPackAssets } from "./kit/index.mjs";

const bar = packProgress({ id: "world-2" });               // a ui panel: draw it while you wait; bar.dispose() after
await awaitPack("world-2", { onProgress: (p) => {} });
const world2 = await loadPackAssets({ pack: "world-2", images: { tiles: "tiles.png" } });
```

## `kino.plugins`: las puertas de otros plugins, y un cuadro de diálogo { #kino-plugins }

Un juego usa las **puertas** de otros plugins exactamente como cualquier consumidor del
[protocolo entre plugins](protocol.md#consumer): declara `consumes` en su manifiesto (la persona ve la línea «Usa datos de
&lt;proveedor&gt;» en su hoja de instalación; el juego conserva `"hosts": []`), y Kino es el único intermediario.

- `kino.plugins.call(alias, call, arg)`, `callAll(alias, call, arg, { only })` y `providers(alias)` reciben y responden lo
  mismo que las del motor de plugins, con la misma validación, los mismos topes (argumento de 64 KB, 30 llamadas por puerta
  en cualquier ventana de 10 s, 10 s por llamada) y los mismos códigos (`provider_missing`, `not_declared`, `bad_input`,
  `bad_output`, `rate_limited`, `timeout`, `provider_failed`; también `internal` si falla el puente).
- Una llamada hecha **dentro de los 2 s siguientes a una acción de la persona** es acción de la persona, así que un
  proveedor puede contestarla con `kino.ai` (con su propio cupo); una llamada posterior igual corre, como llamada que no es
  acción. Una llamada a una puerta no gasta el toque (a diferencia de `kino.app.go`).
- Máximo 4 llamadas a puertas a la vez por página: la siguiente rechaza `rate_limited` (nunca hace cola). Una respuesta que
  llega después de que el juego se cerró o se recargó se descarta.
- Para traer al proveedor, ponlo en `bundles` (se instala en la misma hoja, «También instala…»); para invitar a instalarlo
  después, manda a la persona a la hoja de instalación de Kino con
  `kino.app.go({ installPlugin: { repo: "owner/name" } })` justo después de su toque.

Un juego mínimo cuyo guardia habla con las líneas de una puerta `chat`:

```json
{
  "id": "guard-chat-example",
  "name": "Guard chat (example web game)",
  "version": "1.0.0",
  "apiVersion": 41,
  "entry": "plugin.js",
  "hosts": [],
  "capabilities": ["screen"],
  "screen": {
    "label": "Guardia",
    "labelEn": "Guard",
    "web": { "entry": "game/index.html", "files": [{ "path": "game/index.html", "bytes": 1484, "sha256": "..." }] }
  },
  "consumes": { "chat": { "repo": "owner/kino-plugin-chat", "door": "chat", "calls": ["say"] } }
}
```

```js
// game/index.html (inline script)
kino.input.on((e) => {
  if (e.type !== "down" || e.key !== "ok") return;
  // Called right after the press: Kino tells the provider it is the person's action.
  kino.plugins.call("chat", "say", { character: "guard", text: "hello", lang: kino.device.lang })
    .then((r) => { line.textContent = r.text; })
    .catch((err) => {
      if (err.code === "provider_missing")
        kino.app.go({ installPlugin: { repo: "owner/kino-plugin-chat" } }).catch(() => {});   // the press still counts
    });
});
```

### El cuadro de diálogo del kit: `dialogue()` { #dialogue }

`dialogue()` es un cuadro de diálogo de juego de rol clásico: el texto aparece letra por letra (caracteres por segundo, con
un gancho de sonido por letra), OK / toque / clic termina la página y luego la pasa, ajuste de palabras y páginas, el nombre
de quien habla, una marca de «más» que parpadea, opciones dentro del cuadro (con el foco, los estilos, las pieles, el
cursor de sprite y los sonidos del [menú](#ui)), fuentes de mapa de bits dibujadas nítidas, y `ask()`, que muestra un
estado de «pensando» mientras una llamada a una puerta está pendiente. No trae palabras propias.

```js
import { dialogue, input, sound, t } from "./kit/index.mjs";

const sfx = sound({ blip: "sounds/blip.ogg" });
const box = dialogue({ speed: 40, lines: 3, style: { font, background: "rgba(0,0,0,0.85)" }, onChar: () => sfx.play("blip") });
// The box gets each event first; only what it does not take reaches the game's input state.
const keys = input({ auto: false });
kino.input.on((e) => { if (!box.handle(e)) keys.feed(e); });
// In your loop: box.update(dt); box.draw(ctx, viewW, viewH); and move the player only while !box.open.

async function talkToGuard() {           // call it from the person's press (OK next to the guard)
  const i = await box.choose(t({ es: "Guardia", en: "Guard" }), t({ es: "¿Qué quieres?", en: "What do you want?" }),
    [t({ es: "Pasar", en: "Go through" }), t({ es: "Nada", en: "Nothing" })], { cancel: true });
  if (i !== 0) return;
  try {
    // The guard's answer comes from the provider's door; "..." shows while it thinks.
    await box.ask(t({ es: "Guardia", en: "Guard" }), () =>
      kino.plugins.call("chat", "say", { character: "guard", text: "let me through", lang: kino.device.lang }));
  } catch (e) {
    if (e.code === "provider_missing") await box.say("", t({ es: "El guardia no dice nada.", en: "The guard says nothing." }));
  }
}
```

- `say(speaker, text)` resuelve cuando la persona cierra la última página (`text` puede ser una lista de páginas).
- `choose(speaker, text, options, { cancel })` resuelve con el índice escogido (de 1 a 6 opciones; flechas, toque, pasar el
  ratón y clic, rueda; `b` da `-1` solo con `cancel: true`; Atrás siempre es de Kino).
- `ask(speaker, fn)` resuelve con el texto de la respuesta (`fn` devuelve un texto o `{ text }`) o rechaza con el error de
  `fn`.
- Una línea nueva reemplaza la que se está mostrando (su promesa resuelve `undefined`, `-1` o `null`). `box.open` dice si
  está en pantalla: úsalo para frenar el juego (`if (!box.open && keys.pressed("ok")) talkToGuard();`), o un toque que pasa
  la última página del cuadro también empezaría la charla otra vez.

## `kino.script`: todo lo demás, a través de tu `plugin.js` { #kino-script }

La página no tiene red ni otra API, pero el script de entrada de tu plugin sí: `plugin.js` corre en el motor de plugins de
Kino con **cada capacidad que el plugin declaró y la persona aprobó** (`kino.fetch` a tus hosts, `kino.ai`,
`kino.identity`, `kino.notifications`, `kino.catalog`, las puertas a otros plugins, `kino.tmdb`, trabajos...), salvo
`kino.browser.page`: las páginas ocultas solo se leen desde `search`, `home`, `browse`, `episodes`, `details`, `section`,
`resolve` y `lyrics`, así que un export `web_` recibe `not_allowed`. La página le pregunta:

```js
// game/main.js (the page)
const r = await kino.script.call("talk", { npc: "Mago" });   // runs web_talk(arg, ctx) in plugin.js
const off = kino.script.on((msg) => showToast(msg.line));     // what plugin.js sends with kino.web.post
```

```js
// plugin.js (the script)
export async function web_talk(arg, ctx) {
  // ctx.action: the person pressed something on the page in the last 2 s. Only then may kino.ai ask.
  if (!ctx.action) return { text: null };
  const r = await kino.ai.ask({ prompt: `One short line, in Spanish, said by ${arg.npc}, a wizard in a pixel game.`, maxChars: 200 });
  return { text: r.ok ? r.text : null };
}

export async function web_scores() {
  // kino.fetch reaches only the hosts in your manifest.
  const res = await kino.fetch("https://scores.example.org/top.json");
  await kino.web.post({ line: "Scores updated" });   // to the open page; false when no page is open
  return res.json();
}
```

- `name` tiene de 1 a 32 letras, dígitos o `_`; el export es `web_<name>` (el prefijo `web_` está reservado para esto).
  `arg` y la respuesta son JSON dentro de los topes del puente (una respuesta que se pasa rechaza `failed`).
- `ctx.action` es `true` solo dentro de los 2000 ms siguientes a una acción real de la persona en la página (una tecla, un
  toque, un clic; nunca un movimiento), y un toque da una sola llamada así: la siguiente necesita un toque nuevo (como
  `kino.app.go`). Entonces la llamada cuenta como acción de la persona, igual que un `screenEvent` después de un toque:
  `kino.ai`, abrir o entrar a una sala, `kino.identity` y las demás API que necesitan el toque propio de la persona
  funcionan. Si no, la llamada corre como el tic de un temporizador de pantalla, y esas se niegan.
- 20 s por llamada, máximo 10 llamadas por segundo y 4 a la vez por página (`rate_limited`, nunca en cola). La llamada
  rechaza con `bad_args` (un nombre malo), `not_found` (no existe ese export, o la página no tiene script), `timeout`,
  `rate_limited` o `failed` (la primera línea de lo que lanzó tu script, máximo 200 caracteres). Una respuesta para una
  página que se cerró o se recargó entretanto se descarta.
- `kino.web.post(message)` existe solo en un plugin con una página `screen.web`, nunca en un trabajo programado; resuelve
  `true` cuando la página tomó el mensaje y `false` cuando no hay ninguna página del plugin abierta, o cuando 32 mensajes
  (8 MiB) todavía esperan llegar a ella. Rechaza `too_large` pasados los topes del puente.
- Nada cambia en el consentimiento: la hoja de instalación muestra cada capacidad que declaras, y cualquier capacidad
  además de `screen` necesita `hosts` como cualquier plugin (`"hosts": []` queda solo para un juego cuyas capacidades son
  exactamente `["screen"]`).

## Controles { #input }

Una sola forma de evento para todas las fuentes: el control remoto de la TV, un teclado físico, un mando Bluetooth, el
toque y el ratón.

```js
const off = kino.input.on((e) => {
  if (e.type === "down" && e.key === "ok") jump();
  if (e.type === "tap") shoot(e.x, e.y);
});
```

| Evento | Campos | Notas |
| --- | --- | --- |
| `{ type: "down" \| "up", key, source }` | `key`: `up down left right ok a b x y start select l r`; `source`: `remote`, `keyboard`, `gamepad` | |
| `{ type: "tap" \| "hold" \| "release", x, y, source }` | `x`, `y` en CSS px; `source`: `touch` o `mouse` | `tap` en menos de 300 ms y 16 dp de recorrido; `hold` pasados 300 ms sin moverse; `release` termina un `hold`. Un toque lento que termina donde empezó llega como `hold` y luego `release`, sin `tap`. |
| `{ type: "swipe", dir, source }` | `dir`: `up down left right` | Al menos 48 dp, en el eje dominante. |
| `{ type: "move", x, y, pressed, source: "mouse" }` | la posición del puntero | Pasar por encima y arrastrar: `pressed` es `true` mientras el botón izquierdo está apretado. |
| `{ type: "move", dx, dy, captured: true, source: "mouse" }` | movimiento relativo en CSS px | Solo mientras [el puntero está capturado](#cursor). |
| `{ type: "wheel", dy, source: "mouse" }` | `dy` en CSS px, positivo = hacia abajo | |

**Qué tecla es qué.** Kino traduce las teclas de Android de forma nativa y las reenvía, porque el WebView de Android no
tiene la API Gamepad y el foco con las flechas cambia de una TV box a otra:

| Físico | `key` |
| --- | --- |
| Flechas del control, flechas del teclado, `W A S D` | `up` `down` `left` `right` |
| Centro, Enter, Enter del teclado numérico, Espacio | `ok` |
| `A` `B` `X` `Y` del mando | `a` `b` `x` `y` |
| Select del mando, **Menú** del control | `select` |
| Start del mando, **Reproducir/Pausa** y Reproducir del control | `start` |
| L1 del mando, **Retroceder**, **Canal arriba**, **Página arriba** | `l` |
| R1 del mando, **Adelantar**, **Canal abajo**, **Página abajo** | `r` |

- El botón izquierdo del ratón sigue las reglas del toque (`tap`, `hold`, `release`, `swipe`). El derecho no se traduce:
  Android muchas veces lo convierte en Atrás, que es de Kino.
- **Atrás nunca llega a la página** ([ciclo de vida](#lifecycle)).
- Los eventos nativos del DOM (teclado y puntero) también llegan a la página; el puente es el camino que funciona en todos
  los aparatos. El seguimiento de cada dedo (multitoque) está en [Toque y joystick virtual](#touch).
- En la TV no hay puntero: todo tiene que poder hacerse con las flechas y OK. Un juego solo para la TV o solo para el
  celular lo dice con [`devices`](games.md#devices).

### Cursor del ratón y captura del puntero { #cursor }

```js
await kino.input.setCursor("none");        // "default" | "none" | "pointer" | "crosshair" | "grab" | "grabbing" | "text"
await kino.input.capturePointer(true);     // lock the mouse to the game: move events carry dx, dy, captured: true
await kino.input.capturePointer(false);
```

- `setCursor` se hace de forma nativa (el `cursor` de CSS es irregular en el WebView de Android). Usa `"none"` cuando el
  juego dibuja su propio cursor. Un nombre desconocido rechaza `bad_args`. Vuelve a `"default"` al pausar y al cerrar.
- `capturePointer` es para apuntar y para cámaras. Necesita Android 8 o más nuevo (antes rechaza `unsupported`). Kino
  siempre lo suelta al pausar, con Atrás, al pasar a segundo plano y al cerrar, así que la persona nunca queda atrapada.
  Para mirar con el ratón usa esto y sus `dx`/`dy`, no `requestPointerLock`.

## Ciclo de vida: Atrás, pausa y reanudación { #lifecycle }

- **Atrás es de Kino.** Nunca llega a la página como tecla. Atrás abre el menú de pausa propio de Kino (*Seguir* /
  *Salir*), así que nadie se queda atrapado en un juego, haga lo que haga la página. La página recibe `onPause`; *Seguir*
  da `onResume`; *Salir* cierra el juego.
- Kino también pausa el juego cuando la app pasa a segundo plano o la ventana pierde el foco (y pausa el WebView). Al
  volver se muestra el menú: el juego sigue solo cuando la persona escoge *Seguir*.
- Al pausar, Kino suelta la captura del ratón, devuelve el cursor normal y detiene la vibración.
- La pantalla no se apaga mientras el juego está abierto. Las barras del sistema están escondidas (inmersivo).
- Los errores de la página y los de `console` van al registro del plugin con su id.
- Salir de la pantalla destruye el WebView: nada corre en segundo plano.

**Lo que una página en pausa todavía puede hacer.** Mientras el juego está en pausa (Atrás, segundo plano, un `go` a otra
página de Kino, un `prompt`), su página queda estacionada, no desaparece, y un temporizador o una promesa tardía todavía
pueden correr. Ya no puede actuar sobre la pantalla ni las manos de la persona: **no puede vibrar, salir, abrir una página,
pedir texto ni escoger** una imagen (Kino lo rechaza o lo ignora). **Sí puede** seguir usando `kino.storage`, el tráfico
de la sala (`inbox`, `send`...), sus propios temporizadores, `kino.image.load`, las puertas y las llamadas de
`kino.script` que corren como tics, todo con sus topes de siempre. Guarda ahí; actúa al reanudar.

```js
kino.app.onPause(() => { loop.stop(); music.pause(); });
kino.app.onResume(() => { loop.start(); music.play(); });
```

El `loop()` y el `sound()` del kit lo hacen solos.

## Orientación { #orientation }

- **En el manifiesto**: `screen.web.orientation` (`any` | `landscape` | `portrait`) es cómo empieza el juego en un celular.
- **Mientras corre**: `await kino.app.setOrientation("portrait")` la fija o la libera (por ejemplo, un menú vertical y el
  campo de juego horizontal). Empieza con el valor del manifiesto y Kino lo restablece cuando el juego se cierra. Resuelve
  `true` en un celular y `false` en una TV (siempre horizontal); un valor desconocido rechaza `bad_args`.
- **Girar en medio del juego nunca lo reinicia.** La página recibe un cambio de tamaño y un `kino.device.onChange`; el
  `fitScreen` del kit vuelve a dibujar para la forma nueva ([Ajustarse a cada pantalla](#fit-screen)).

## Vibración: `kino.haptics` { #haptics }

Este es el objeto de la página. `plugin.js` tiene su propio [`kino.haptics`](kino-api.md#haptics), sin la opción `on`.

```js
const ok = await kino.haptics.vibrate(40);                          // one pulse of 40 ms
await kino.haptics.vibrate([0, 30, 60, 30]);                        // pattern: [on, off, on, ...] in ms
await kino.haptics.vibrate(80, { strength: 0.5 });                  // 0..1: amplitude where the hardware can, else on/off
await kino.haptics.vibrate(120, { on: "gamepad" });                 // "auto" (default) | "device" | "gamepad"
console.log(kino.haptics.available);                                // { device: true, gamepad: false }
```

- `on: "auto"` usa el mando cuando la última entrada vino de un mando con motor, y si no el motor del celular. `"device"` es
  el celular, `"gamepad"` la vibración de un mando: quien juega en la TV con un mando también la siente. Una TV con solo un
  control remoto no tiene motor.
- Resuelve `true` cuando movió un motor y `false` cuando no hay ninguno. Sigue los ajustes de vibración del sistema.
- Topes: cada pulso de máximo 500 ms, un patrón de máximo 20 entradas y 5000 ms en total, máximo 10 llamadas por segundo
  (pasado eso rechaza `rate_limited`). La vibración se detiene al pausar y al cerrar.

## Sonido { #audio }

- Kino tiene el foco de audio (uso de juego) mientras el juego se juega y le avisa a la página cuando lo pierde o lo
  recupera (otra app suena, una llamada) con `kino.app.onAudioFocus`: `"loss"`, `"transient"`, `"duck"` o `"gain"`. El
  último estado se manda otra vez a cada documento nuevo.
- `mediaPlaybackRequiresUserGesture` está apagado en el WebView, así que los sonidos pueden sonar de una vez, sin esperar
  un toque.
- Formatos de audio: `ogg`, `mp3`, `wav`, `m4a`. Video: `mp4` y `webm` (Kino los sirve con peticiones por rangos, así que
  buscar en el video funciona).
- Para música y efectos, usa [`sound()` y `audio()` del kit](#sound): pausan y reanudan con el juego y siguen el foco de
  audio solos.

## El kit de juegos { #kit }

El kit es una biblioteca, no parte de la API: **un conjunto de módulos ES, sin dependencias, MIT**, en `sdk/game/` y
copiado en `game/kit/` por `init --kind game`. Importa lo que uses desde `./kit/index.mjs`:

```js
import { fitScreen, input, loadAssets, loop, records, scenes, menu, button, t } from "./kit/index.mjs";
```

| Módulo | Qué da |
| --- | --- |
| `sprites` | `Sheet`, `AnimPlayer`, `parseAtlas`, `gridFrames`: sprites en todos los formatos; `imageUrl` convierte `{ remote }` en una imagen que trajo Kino. |
| `engine` | `loop`, `fitScreen`, `input`, `overlaps`, `camera`, `parallax`, `sound`, `records`, `loadAssets`. |
| `world` | `world`, `box`, `circle`, `fromHitbox`, `tiles`: capas de dibujo y colisionadores. |
| `physics` | `physics`, `controller`: física de arcade sobre `world()`. |
| `perspective` | `camera3d`, `billboards`, `groundPlane`, `iso`, `depthSort`. |
| `motion` | `tweens`, `timers`, `easings`. |
| `scenes` | `scenes`: un gestor de escenas con transiciones. |
| `fx` | `cameraFx`, `particles`. |
| `text` | `bitmapFont`, `drawText`, `measure`, `t`, `kinoTheme`. |
| `ui` | `menu`, `button`, `toggle`, `slider`, `choice`, `textField` (el teclado de Kino con `kino.app.prompt`), `label`, `image`, `bar`, `counter`, `panel`, `dialog`, `widget`, `boxFill` (la caja de un widget, para un `draw` propio). |
| `dialogue` | `dialogue`: un cuadro de diálogo de juego de rol con opciones y un estado de «pensando» ([arriba](#dialogue)). |
| `skin` | `nineSlice`, `skin`, `drawable`. |
| `touch` | `pointers`, `joystick`, `touchButton`. |
| `audio` | `audio`: música en streaming, fundido cruzado, volúmenes. |
| `cutscene` | `cutscene`: un video propio a pantalla completa. |
| `motion-input` | `tilt`, `shake`: la inclinación del aparato como joystick, y una sacudida, sobre [`kino.motion`](#kino-motion). |
| `packs` | `awaitPack`, `packProgress`, `loadPackAssets`: [capítulos descargables](#kino-packs). |
| `tiled` | `loadTiled`: mapas de Tiled. |
| `path` | `grid`, `astar`, `smooth`, `flowField`: buscar caminos. |
| `achievements` | `achievements`, `achievementToast`, `achievementsMenu`. |
| `debug` | `fpsMeter`, `debugOverlay`. |
| `rigid` (opcional) | `rigidWorld`: cuerpos rígidos y uniones (planck.js). No está en `index.mjs`: importa `./kit/rigid.mjs`. |
| `postfx` (opcional) | `postfx`: efectos WebGL y luces 2D. No está en `index.mjs`: importa `./kit/postfx.mjs`. |
| `raycast` (opcional) | `raycast`, `fromTiled`: vista en primera persona sobre una cuadrícula (paredes, puertas, sprites). No está en `index.mjs`: importa `./kit/raycast.mjs`. |

`init --kind game` copia todos los módulos menos `rigid` (agrégalo con `--with rigid`, que también copia planck.js y su
licencia), `raycast` (`--with raycast`; los dos: `--with rigid,raycast`) y la herramienta `pack-atlas` (nunca es parte de
un juego).

Puedes ignorar el kit y usar Phaser, PixiJS o tu propio código: la página es una página web normal. Empaca todo en tus
archivos (no hay CDN). Para 3D mira [3D](#three-d); para un motor compilado, [WebAssembly](#wasm).

### El bucle { #loop }

`loop({ update, draw })` corre una actualización fija a 60 Hz con un dibujo interpolado, y se pausa solo con `onPause`:

```js
const game = loop({
  update: (dtMs) => { player.x += 100 * (dtMs / 1000); keys.endFrame(); },
  draw: (_ctx, alpha) => { /* draw the current state; alpha is 0..1 between updates */ },
});
// game.stop()
```

Opciones: `{ hz = 60, maxSteps = 5 }`.

### Cargar { #load-assets }

`loadAssets` precarga con progreso y después llama `kino.app.ready()`:

```js
const assets = await loadAssets({
  images: { bg: "sprites/bg.png" },
  sheets: { hero: { image: "sprites/hero.png", json: "sprites/hero.json" } },
  sounds: { jump: "sounds/jump.ogg" },
}, (done, total) => drawProgress(done / total));
assets.images.bg; assets.sheets.hero; assets.sound.play("jump");
```

### El estado de los controles { #input-state }

`input()` convierte `kino.input` en el estilo de consulta que usan los juegos:

```js
const keys = input();
// in update():
if (keys.pressed("ok")) jump();        // went down this frame (a tap anywhere also counts as "ok")
if (keys.held("left")) x -= 2;         // held until the matching up
if (keys.released("a")) {}
const t = keys.tapped();               // { x, y } | null
if (keys.swiped("up")) {}
const { dx, dy } = keys.joystick();    // D-pad/arrows plus any virtual stick, -1..1
keys.source;                           // last device used: "remote" | "keyboard" | "gamepad" | "touch" | "mouse"
keys.endFrame();                       // call once at the end of each update
```

- Con `pointers` ([Toque](#touch)), un dedo que tomó un joystick, un botón táctil o el `touchLook` del raycaster es suyo:
  los `tap` y `swipe` de Kino para ese dedo se descartan mientras está abajo y 400 ms después de levantarlo, así que mover
  el joystick nunca aprieta también `ok`.
- `input({ auto: false })` no escucha nada: pasa cada evento tú con `keys.feed(e)`, después de que un cuadro de diálogo o
  un menú tuvieron su turno (`kino.input.on((e) => { if (!box.handle(e)) keys.feed(e); })`). Con el valor por defecto,
  cada evento llega a `keys` aunque un menú o el diálogo lo hayan usado: entonces frena el juego con `!box.open` (o el
  estado de tu menú).

## Tus propios sprites { #sprites }

Kino no trae arte. Tú traes los sprites en la forma que exporta tu herramienta y una sola API, `Sheet`, los carga todos.
Pon los archivos en `game/sprites/` (letras, dígitos, `.`, `_` y `-` en los nombres; PNG, WebP, JPG, GIF o SVG; JSON para
los atlas), corre `npm run build` y cárgalos. Con qué dibujarlos (Piskel, LibreSprite, Aseprite) y el servidor MCP que
los dibuja con tu asistente: [Herramientas y servidores MCP](games-tools.md#editors).

```js
import { Sheet, loadAssets } from "./kit/index.mjs";
```

### Aseprite { #aseprite }

*File > Export Sprite Sheet*. En la pestaña **Output**: activa **JSON Data**, escoge **Array** o **Hash** (los dos
sirven). En la pestaña **Meta** activa **Tags** (tus animaciones) y **Slices** (cajas de colisión). Deja el PNG al lado
del JSON.

```js
const hero = await Sheet.fromAtlas("sprites/hero.png", "sprites/hero.json");
const run = hero.anim("run", { fps: 12 });     // "run" is a tag; its direction (forward, reverse, ping-pong) is kept
```

- Las etiquetas se vuelven animaciones (`frameTags`); sin `fps`, se usa la `duration` de cada cuadro.
- Un slice llamado `hitbox` es la caja de colisión del sprite: `hero.hitbox(frameIndex)` la devuelve (un slice que cambia
  por cuadro se sigue).

### TexturePacker (y cualquier atlas JSON genérico) { #texturepacker }

Formato de datos **JSON (Hash)** o **JSON (Array)**. Funcionan los cuadros recortados y rotados (`spriteSourceSize`,
`rotated`). Un empaquetador no tiene etiquetas, así que declaras las animaciones en el código por índice de cuadro:

```js
const sheet = await Sheet.fromAtlas("sprites/atlas.png", "sprites/atlas.json");
sheet.define("walk", [0, 1, 2, 3], { fps: 10 });             // { fps, direction: "forward" | "reverse" | "pingpong", loop }
sheet.frames.map((f) => f.name);                              // the frame names from the file
```

### El MCP de Piskel (`export_atlas`) { #piskel-mcp }

El atlas que escribe el servidor MCP de Piskel (un PNG más un JSON con `tags` en el nivel de arriba y, por cuadro, `x`,
`y`, `w`, `h` y `durationMs`) se carga igual que el de Aseprite con `Sheet.fromAtlas`: las etiquetas se vuelven
animaciones y cada cuadro conserva su duración. Sirve para dibujar sprites con una IA que use ese MCP y llevarlos directo
al juego.

```js
const hero = await Sheet.fromAtlas("sprites/hero.png", "sprites/hero.json");
const run = hero.anim("run", { fps: 12 });
```

### LibreSprite, Piskel o cualquier PNG en cuadrícula { #grid-png }

Exporta una **hoja PNG** donde todos los cuadros tienen el mismo tamaño, sin JSON:

```js
const bat = await Sheet.fromGrid("sprites/bat.png", { frameW: 16, frameH: 16, margin: 0, spacing: 0 });
bat.define("fly", [0, 1, 2, 3], { fps: 8 });
```

Los cuadros se numeran de izquierda a derecha y de arriba abajo. Usa `margin` y `spacing` si tu hoja los tiene.

### Cuadros sueltos (`run_0.png`, `run_1.png`...) { #loose-frames }

```js
const coin = await Sheet.fromFrames(["sprites/coin_0.png", "sprites/coin_1.png", "sprites/coin_2.png"]);
coin.define("spin", [0, 1, 2], { fps: 10 });
```

### Imágenes sueltas { #single-images }

PNG, WebP, JPG, un GIF estático o un SVG, como un sprite de un cuadro:

```js
const rock = await Sheet.fromImage("sprites/rock.png");
const poster = await Sheet.fromImage({ remote: "https://image.tmdb.org/t/p/w342/abc.jpg" });  // fetched by Kino (kino.image.load)
```

`{ remote: url, maxBytes? }` funciona donde funciona una imagen suelta (`Sheet.fromImage`, las imágenes y hojas de
`loadAssets`); un objeto sin `remote` es un error del kit.

### Lo mismo, con `loadAssets` { #sheets-load-assets }

```js
const assets = await loadAssets({
  sheets: {
    hero: { image: "sprites/hero.png", json: "sprites/hero.json" },     // Aseprite or TexturePacker
    bat:  { image: "sprites/bat.png", grid: { frameW: 16, frameH: 16 } },
    coin: { frames: ["sprites/coin_0.png", "sprites/coin_1.png"] },
    rock: "sprites/rock.png",                                              // a single image
    cover: { remote: "https://cdn.example.com/cover.png" },               // a picture Kino fetches
  },
  images: { avatar: { remote: "https://cdn.example.com/me.webp" } },     // a plain <img>, same rule
});
const { hero, bat } = assets.sheets;
```

### Animar y dibujar { #animate }

```js
const run = hero.anim("run", { fps: 12, loop: true, onEnd: () => {} });   // loop: false plays once and calls onEnd
function update(dt) { run.update(dt); }                                     // dt in ms
function draw(ctx) {
  run.draw(ctx, x, y, { flipX: false, flipY: false, alpha: 1, originX: 0.5, originY: 1, scale: 1 });
}
```

`originX` / `originY` van de 0 a 1 del tamaño original del cuadro (un cuadro recortado se dibuja donde le corresponde). Una
hoja más grande que el tope de texturas del aparato (4096 px por defecto) se rechaza al cargarla, con un error claro.

### Empacar sprites en una hoja: `pack-atlas` { #pack-atlas }

`pack-atlas` es una herramienta de Node (nunca parte del juego) que empaca PNG sueltos en una hoja y un JSON de tipo hash
como el de TexturePacker, que `Sheet.fromAtlas` lee:

```
node sdk/game/pack-atlas.mjs game/sprites/frames --out game/sprites/sheet --padding 1 --pot --max 4096
```

Lee PNG de 8 bits (gris, gris con alfa, RGB, RGBA o paleta; no entrelazados) y dice claramente cuando uno no lo es.

## Ajustarse a cada pantalla { #fit-screen }

Un juego corre en la TV (horizontal) y en el celular vertical y horizontal, y el celular puede girar en medio del juego.
`fitScreen` ajusta el lienzo a la pantalla y te dice la vista lógica en la que dibujar:

```js
const canvas = document.getElementById("game");
const view = fitScreen(canvas, {
  landscape: { w: 320, h: 180 },     // the logical size per orientation
  portrait: { w: 180, h: 320 },
  mode: "integer",                   // "integer" (default): letterbox; "fill": extend the world to fill the screen
  pixelArt: true,                    // default true: integer scale, imageSmoothingEnabled = false, crisp on a 4K TV
});
// view = { scale, viewW, viewH, offsetX, offsetY }, updated in place on every device change
ctx.fillRect(0, 0, view.viewW, view.viewH);
```

El contexto del lienzo ya está escalado, así que dibujas en unidades lógicas. Para un juego que no es pixel art, pasa
`pixelArt: false`. Para pasar una posición del puntero (CSS px) a unidades lógicas:
`x = (clientX * kino.device.dpr - view.offsetX) / view.scale`. Ten en cuenta `kino.device.safeArea` (en CSS px) para lo
que va cerca de los bordes de un celular.

## Mundo, física, mapas y caminos { #world }

### Mundo: capas y colisionadores { #world-layers }

`world()` guarda entidades dibujadas en **capas con nombre** y probadas para colisiones. Las coordenadas son unidades
lógicas, y crece hacia abajo, y el `x, y` de una entidad es su esquina de arriba a la izquierda. Pon `collider` **antes**
de `add()` (la lista de colisionadores se guarda hasta el siguiente `add`/`remove`).

```js
import { world, box, circle, fromHitbox, tiles } from "./kit/index.mjs";

const w = world({
  layers: [
    { name: "far", order: 0, parallax: 0.3 },
    { name: "main", order: 1 },
    { name: "hud", order: 2, parallax: 0 },   // each layer: order, parallax (default 1), visible (true), alpha (1)
  ],
  cell: 64,          // broadphase grid cell
  skin: 0.5,         // pairs this close count as touching (contacts and `stay` persist while resting)
  ySort: "top",      // inside a layer: by z, then y ("bottom" sorts by feet, y + h)
});
w.addLayer({ name: "fx", order: 3 });
w.setLayer("far", { visible: false });

const hero = w.add({
  x: 40, y: 0, w: 16, h: 24, layer: "main", z: 0,
  sprite: run,                                  // anything with draw(ctx, x, y), or an image
  collider: fromHitbox(sheet, 0),               // or box({ w, h, offX, offY }), circle({ r, offX, offY })
  group: "player", collidesWith: ["enemy", "ground"],   // a pair collides only when each lists the other's group
  solid: true,                                  // solids push each other out; `trigger: true` only reports overlaps
  vx: 0, vy: 0,
});
w.add({ x: 0, y: 160, layer: "main", group: "ground", collidesWith: ["player"], solid: true,
  collider: tiles({ cols: 20, rows: 1, size: 16, solid: (c, r) => true }) });   // a tile grid of solid cells

w.onCollide((a, b, phase) => { /* phase: "enter" | "stay" | "exit" */ });
function update(dt) { hero.vy += 900 * (dt / 1000); w.step(dt); if (hero.contacts.ground) hero.vy = 0; }  // contacts: { ground, ceiling, left, right }
function draw(ctx) { w.draw(ctx, cam); }       // cam = { x, y }; each layer scrolls by cam * its parallax
```

Consultas: `w.overlapping(entity)`, `w.at(x, y)`, `w.raycast(x, y, "right", maxDist, ["ground"], hero)` (dirección
`up|down|left|right`, una lista opcional de grupos a los que pegar y una entidad o lista de entidades a excluir; el sólido
más cercano como `{ entity, dist }` o `null`), `w.remove(entity)`. Una cuadrícula uniforme mantiene rápidos cientos de
entidades en una TV box. `camera({ x, y })`, `parallax([{ sheetOrImage, factor }])` y `overlaps(a, b)` (cajas alineadas
simples) cubren los fondos que se desplazan. Agrega `oneWay: "up"` a un sólido para una plataforma que se atraviesa desde
abajo.

### Física de arcade { #physics }

`physics(world, options)` les da a los cuerpos gravedad, fricción y cajas empujables sobre `world()`. No es un motor de
cuerpos rígidos (sin rotación ni uniones; para eso, [abajo](#rigid)). Las velocidades son unidades/s, las aceleraciones
unidades/s², y `step(dtMs)` recibe milisegundos.

```js
import { world, box, tiles, physics, controller } from "./kit/index.mjs";

const sim = physics(w, { gravity: { x: 0, y: 980 }, substeps: "auto" });
const hero = w.add({ x: 40, y: 0, w: 16, h: 24, layer: "main", group: "player", collidesWith: ["ground", "crate"], solid: true,
  collider: box({ w: 16, h: 24 }),
  body: {
    type: "dynamic",            // "dynamic" (default) | "static" | "kinematic"
    mass: 1, pushable: false,   // a heavier body pushes a lighter `pushable` one
    bounce: 0,                  // 0..1 of the speed kept on impact
    friction: 1200,             // ground deceleration in units/s^2 (applies only while grounded)
    drag: 0,                    // air drag
    maxSpeed: { x: 140, y: 600 },
    gravityScale: 1, ax: 0, ay: 0,
  },
});
const pad = controller(hero, { jumpSpeed: 320, coyoteMs: 100, bufferMs: 120, runAccel: 900, runMax: 120 });

function update(dt) {
  pad.move(keys.held("right") ? 1 : keys.held("left") ? -1 : 0);   // sets body.ax = dir * runAccel until runMax
  if (keys.pressed("ok")) pad.jump();                              // buffered; jumps within the coyote time
  pad.update(dt);                                                  // before sim.step
  sim.step(dt);                                                    // replaces w.step for bodies; then read hero.contacts
  keys.endFrame();
}
```

- `substeps`: `"auto"` (cada cuerpo da los subpasos necesarios para nunca moverse más de `maxStep`, por defecto la mitad de
  su lado más corto; con un tope de 200) o un número. `restSpeed`: los impactos más lentos que esto no rebotan.
- **Plataformas de un solo sentido**: `oneWay: "up"` en una entidad sólida, con o sin física. Cualquier otro valor se
  ignora.
- **Rampas** (solo piso): `tiles({ ..., slope: (c, r) => null | "/" | "\\" | { h0, h1 } })`. Una celda de rampa no es
  sólida para `world()`; `physics` sube y baja los cuerpos por ella (`"/"` sube hacia la derecha; `h0`/`h1` son las
  alturas, de 0 a 1, de los bordes izquierdo y derecho).
- **Plataformas cinemáticas**: `body: { type: "kinematic" }` con `vx`/`vy` que pones tú; cargan los cuerpos que están
  encima.
- Agrega o quita cuerpos entre pasos, no durante uno. Otras formas de colisionador usan su caja envolvente.

### Cuerpos rígidos (opcional) { #rigid }

Para rotación de verdad, pilas y uniones, `rigid.mjs` envuelve [planck.js](https://github.com/piqnote/planck.js) (un
puerto de Box2D, MIT). Crea el juego con `node sdk/init.mjs my-game --kind game --with rigid` e importa
`./kit/rigid.mjs`. Trabajas en los píxeles del kit (y hacia abajo); se convierte a metros con `pixelsPerMeter`. Las
longitudes y posiciones van en px; los ángulos en **radianes**; las fuerzas y los torques en unidades de Box2D. Todas las
posiciones son **centros** de cuerpo.

```js
import { rigidWorld } from "./kit/rigid.mjs";

const rw = rigidWorld({ gravity: { x: 0, y: 10 }, pixelsPerMeter: 32 });
rw.edge(0, 170, 320, 170);                                              // static ground; also chain(points, loop)
const crate = rw.box(160, 20, 24, 24, { density: 1, friction: 0.3, restitution: 0.2 });   // circle(x, y, r), polygon(x, y, points)
const e = rw.attach(crate, { w: 24, h: 24 });                          // after every step: e.x, e.y (top-left), e.angle

rw.joint.revolute(a, b, { x: 100, y: 50 }, { enableLimit: true, lowerAngle: -0.5, upperAngle: 0.5 });
rw.joint.distance(a, b, anchorA, anchorB, { length: 40, frequencyHz: 4, dampingRatio: 0.5 });
rw.joint.rope(a, b, anchorA, anchorB, 80);
// also joint.prismatic(a, b, anchor, axis, opts), joint.weld(a, b, anchor, opts), joint.mouse(ground, body, target) -> j.moveTo(x, y)

rw.onBegin((a, b) => { /* entities (or bodies) that started touching */ });   // onEnd too
function update(dt) { rw.step(dt); }          // fixed 60 Hz from an accumulator
function draw(ctx) {
  rw.sync(rw.alpha);                          // smooth non-60 Hz displays
  ctx.save(); ctx.translate(e.x + e.w / 2, e.y + e.h / 2); ctx.rotate(e.angle);
  ctx.drawImage(crateImg, -e.w / 2, -e.h / 2, e.w, e.h); ctx.restore();
  rw.debugDraw(ctx);                          // outlines: static grey, awake green, asleep blue
}
```

Los eventos corren justo **después** de cada paso fijo: ahí es seguro crear o quitar cuerpos y uniones (`rw.remove(body)`).
`rw.fromTiles(tilesCollider, { x, y })` hace un cuerpo estático con una cuadrícula `tiles()`, y
`rw.raycast(x1, y1, x2, y2)` devuelve el más cercano, `{ body, entity, x, y, nx, ny, fraction }`, o `null`.

### Mapas de Tiled { #tiled }

`loadTiled` importa mapas del editor [Tiled](https://www.mapeditor.org/) a las capas y colisionadores de `world()`.
**Guarda o exporta el mapa en JSON** (`.tmj` o `.json`, con tilesets dentro del mapa o en `.tsj`; el `.tmx`/`.tsx` de XML no se
soporta). Solo mapas ortogonales; las imágenes de los
tilesets y cualquier tileset JSON externo tienen que estar entre tus archivos.

```js
import { loadTiled } from "./kit/index.mjs";

const map = await loadTiled("maps/level1.json", {
  world: w,                                    // created when absent
  group: "solid", collidesWith: ["player", "enemy"],   // layer properties group / collidesWith override
  onObject: { coin: (type, obj) => ({ x: obj.x, y: obj.y, w: 8, h: 8, sprite: coinSprite, collider: box({ w: 8, h: 8 }), trigger: true, group: "pickup", collidesWith: ["player"] }) },
  rigid: undefined,                            // a rigidWorld(): solid tile colliders also become rigid static bodies
});
// per frame: map.update(dt) (animated tiles); map.draw(ctx, { x: cam.x, y: cam.y, w: view.viewW, h: view.viewH })
```

- **Se soporta**: capas de tiles (también infinitas/por trozos, base64 con zlib o gzip, CSV), capas de objetos, capas de
  imagen, grupos, opacidad, desplazamientos y paralaje (`parallaxx`), tiles animados y volteados, varios tilesets (también
  externos), formas de colisión por tile (cajas y círculos; los polígonos pasan a su caja envolvente) y propiedades propias
  (`map.properties`, `obj.properties`).
- **Colisión por propiedades**: `solid` en una capa o un tile; `oneWay`; `slope: "/"` o `"\\"` en un tile. Un objeto sin
  tile y con `solid: true` se vuelve una caja sólida.
- **No se soporta**: mapas isométricos, hexagonales o escalonados, `.tmx`, el factor `parallaxy`, colisionadores de
  polígono (cajas envolventes) y tiles no cuadrados (un aviso; los colisionadores usan el ancho del tile).
- `map.tileAt(layer, col, row)`, `map.objects`, `map.layers`, `map.cols`, `map.rows`, `map.width`, `map.height`,
  `map.world`.
- Para armar los niveles con tu asistente de IA (TiledMCP o el liviano `tiled-mcp`), mira
  [Herramientas y servidores MCP](games-tools.md#tiledmcp).

### Caminos { #path }

`path.mjs` es A* sobre una cuadrícula, sin reservar memoria por búsqueda más allá del camino que devuelve.

```js
import { grid, astar, smooth, flowField } from "./kit/index.mjs";

const g = grid(40, 23, (c, r) => !wall(c, r), (c, r) => (mud(c, r) ? 3 : 1), { size: 16 });   // walkable(c,r), optional cost(c,r) >= 1
// or grid.fromTiles(tilesCollider, entity), or grid.fromTiled({ width, height, data }, (gid, props) => isSolid)
const from = g.cellAt(px, py), to = { c: 30, r: 5 };
const path = astar(g, from, to, { diagonal: true, cornerCut: false, maxNodes: 5000 });   // [{ c, r }, ...] or null
const steps = path && smooth(path, g);                    // drops waypoints with a clear straight line
const ff = flowField(g, to, { diagonal: false });         // { dx, dy, dist, index(c, r) }: one field, many agents
g.set(10, 4, false);                                       // change a cell later; g.center(c, r) -> { x, y }
```

## Perspectiva: 2.5D y primera persona { #perspective }

Sin motor 3D, las herramientas clásicas de pseudo-3D sobre canvas 2D. Ejes del mundo: x a la derecha, y hacia arriba, z
hacia adelante.

```js
import { camera3d, billboards, groundPlane, iso, depthSort } from "./kit/index.mjs";

const cam = camera3d({ fov: 60, x: 0, y: 2, z: 0, yaw: 0, pitch: -0.1, viewW: view.viewW, viewH: view.viewH });
const p = cam.project(3, 0, 20);      // { sx, sy, scale, depth } or null (behind the camera / out of near..far)
cam.lookAt(0, 0, 50);

// A textured floor ("mode 7"), with a horizon and optional fog; the camera must be above y = 0.
groundPlane(ctx, cam, { image: assets.images.floor, tile: 4, rows: 90, fog: { start: 30, end: 120, color: "#9fb4d6" } });

// Billboard sprites, scaled by distance and drawn far to near.
billboards(ctx, cam, [{ x: 2, y: 0, z: 15, sprite: tree, w: 2, h: 4, anchor: "bottom" }]);

// Isometric tiles.
const map = iso({ tileW: 32, tileH: 16 });
const s = map.toScreen(col, row, height);          // { x, y }
const t = map.toWorld(x, y);                        // { col, row }
const ordered = map.sort(tileList);                 // back to front
```

`depthSort(items, key = "depth")` ordena cualquier mezcla de lejos a cerca.

### Primera persona: `raycast` (opcional) { #raycast }

`raycast.mjs` es una vista en primera persona al estilo de los shooters de principios de los 90: un mapa en cuadrícula,
paredes con textura, piso y techo planos o con textura, niebla, puertas corredizas y sprites que se esconden detrás de las
paredes. El mapa se arma en código (filas de texto con una leyenda, o un arreglo numérico, así que los mapas generados
funcionan igual); Tiled es opcional. Una celda es 1 unidad, la y del mapa crece hacia abajo, los ángulos van en radianes (0
= este) y `fov` en grados. Crea el juego con `node sdk/init.mjs my-game --kind game --with raycast`.

```js
import { loop, input, pointers, joystick } from "./kit/index.mjs";
import { raycast, makeTexture, rgba } from "./kit/raycast.mjs";

const brick = makeTexture(32, 32, (x, y) => ((y % 8 === 0 || (x + (y >> 3) * 8) % 16 === 0) ? rgba(90, 90, 90) : rgba(150, 70, 50)));
const metal = makeTexture(32, 32, (x, y) => rgba(110, 120, 140 + (x % 4) * 10));
const orb = makeTexture(16, 16, (x, y) => ((x - 8) ** 2 + (y - 8) ** 2 < 40 ? rgba(240, 200, 60) : 0));   // alpha 0 = see-through

const rc = raycast({
  map: ["111111", "1....1", "1.o..1", "1111D1", "1....1", "111111"],
  legend: { 1: { wall: brick }, D: { door: metal }, o: { sprite: { tex: orb, radius: 0.3 } } },
  spawn: { x: 1.5, y: 1.5, angle: 0 },
  width: 320, height: 200, fov: 66,                          // internal resolution: the speed knob
  floor: "#3a3a3a", ceiling: "#1c1c24",                       // or textures
  fog: { color: "#000000", start: 2, end: 12 },               // black = light falloff
});
const P = pointers({ target: canvas, toLogical: (x, y) => ({ x: (x * kino.device.dpr - view.offsetX) / view.scale, y: (y * kino.device.dpr - view.offsetY) / view.scale }) });
const inp = input({ pointers: P });
joystick({ pointers: P, input: inp, side: "left", viewW: () => view.viewW });   // phones: walk with the left thumb...
rc.touchLook({ pointers: P, side: "right", sensitivity: 0.01, viewW: () => view.viewW });   // ...drag the right half to turn
await kino.input.capturePointer(true).catch(() => {});       // mouse look (captured move events); cleared on pause

loop({
  update(dt) {
    rc.control(inp, dt, { moveSpeed: 3, turnSpeed: 2.5 });   // stick walks and turns, l/r strafe, mouse and drags turn
    const p = rc.player;
    if (inp.pressed("ok")) rc.door(Math.floor(p.x + Math.cos(p.angle)), Math.floor(p.y + Math.sin(p.angle)))?.toggle();
    if (inp.pressed("a")) { const h = rc.hitScan(rc.player.angle); if (h.sprite) rc.removeSprite(h.sprite); }
    rc.update(dt);                                            // door animation
    inp.endFrame();
  },
  draw() { rc.draw(ctx, 0, 0, view.viewW, view.viewH); rc.minimap(ctx, 4, 4, 3); },
});
```

- **Texturas**: arreglos de píxeles. `makeTexture(w, h, fn)` para generadas, `textureFrom(image)` para una imagen cargada y
  `sheetTextures(sheet)` para cada cuadro de un `Sheet` del kit. Un id de pared sin textura se dibuja gris (útil para
  prototipos).
- **Puertas**: `rc.door(x, y)` con `open()`, `close()`, `toggle()`, `state`, `isOpen`, `amount` (0 a 1) y `speed`. Una
  puerta cerrada (o a medio abrir) bloquea rayos y movimiento y nunca se cierra sobre el jugador.
- **Sprites**: `rc.addSprite({ x, y, tex })` (también `{ sheet, frame }` o `{ anim }`); los que tienen `radius` son los que
  pega `hitScan`. `rc.lineOfSight(a, b)`: las paredes y puertas cerradas bloquean, los sprites no.
- **Colisión**: el jugador es un círculo de `radius` (0,25) que se desliza por las paredes; `moveCircle(rc, x, y, dx, dy,
  r)` hace lo mismo para los enemigos.
- **Velocidad**: todo se dibuja en un `ImageData` a la resolución interna y se escala nítido. 320x200 con piso y techo
  planos es lo liviano; con textura en piso y techo cuesta unas cinco veces más. En una TV box débil baja a
  `rc.resolution(240, 150)` o `160x100`.
- **Tiled** (opcional): `fromTiled(json)` toma la capa de tiles `walls`, objetos de tipo `door`, `spawn` y el resto como
  sprites (datos de tiles en CSV).

## Movimiento: interpolaciones, temporizadores, escenas, efectos de cámara y partículas { #motion }

Todo avanza con el tiempo del juego a través de `update(dtMs)`, así que pausar el bucle lo pausa todo, y todo respeta
`kino.device.reducedMotion` (movimiento más corto o ninguno).

```js
import { tweens, timers, scenes, cameraFx, particles, camera } from "./kit/index.mjs";

const tw = tweens();
const box = { x: 0, scale: 1, color: "#ff0000" };
tw.to(box, { x: 100, scale: 2, color: "#00ff00" }, { duration: 400, ease: "backOut", delay: 0, repeat: 0, yoyo: false,
  onUpdate: (e) => {}, onComplete: () => {} }).finished.then(() => {});
tw.sequence([{ target: box, props: { x: 50 }, duration: 200 }, { wait: 100 }, { target: box, props: { x: 0 }, duration: 200 }]);
tw.parallel([{ target: a, props: { x: 10 } }, { target: b, props: { y: 10 } }]);
// each returns { finished, pause(), resume(), stop() }; tw.clear() stops all
const timer = timers();
timer.after(1000, () => spawn());   // returns { cancel() }
timer.every(500, () => tick());
// in update(dt): tw.update(dt); timer.update(dt);
```

Curvas: `linear quadIn quadOut quadInOut cubicIn cubicOut cubicInOut sineIn sineOut sineInOut expoIn expoOut backIn
backOut elasticOut bounceOut` (o pasa una función). Una interpolación anima números y colores `#rrggbb`.

**Escenas**: cambiar, apilar y sacar con transiciones (`fade`, `crossfade`, `slide`, `wipe`, `iris`, `pixelate`):

```js
const manager = scenes({ size: () => view });     // required: the logical view size (a size() callback) or { width, height }
manager.add("title", { enter(data) {}, exit() {}, update(dt) {}, draw(ctx) {}, input(e) {}, pause() {}, resume() {} });
manager.switch("play", { level: 1 }, { type: "fade", duration: 300, color: "#000" });
manager.push("options", null, { type: "slide", dir: "left" }, { overlay: true });  // overlay: the scene below stays drawn
manager.pop();
kino.input.on((e) => manager.input(e));
// in the loop: manager.update(dt); manager.draw(ctx);
```

`push(..., { overlay: true })` deja dibujada la escena de abajo: así se hace un menú de pausa propio.

**Efectos de cámara** y **partículas**:

```js
const cam = camera({ x: 0, y: 0 });
const fx = cameraFx(cam, { size: () => view });
fx.shake(6, 300); fx.flash("#ffffff", 120); fx.zoomTo(1.5, 400); fx.follow(hero, { lerp: 0.1, deadzone: { w: 40, h: 20 } });
// draw: ctx.save(); fx.apply(ctx); ...scene...; ctx.restore(); fx.drawOverlay(ctx); in update: fx.update(dt)

const dust = particles({ max: 500 });
dust.burst(x, y, { count: 12, speed: [40, 120], spread: Math.PI, angle: -Math.PI / 2, life: [300, 600], gravity: 200,
  size: [2, 4], colors: ["#fff", "#ccc"], shape: "circle", fade: true });
const trail = dust.stream(x, y, { rate: 30 });   // trail.stop(); fixed pool, no allocation per frame
// dust.update(dt); dust.draw(ctx)
```

## Menús e interfaz del juego, a tu gusto { #ui }

Widgets de lienzo para pantallas de título, menús de pausa y opciones, pantallas de fin de juego y marcadores, con
**navegación por foco con las flechas y el mando** como la interfaz de TV de Kino (espacial, con vuelta, OK activa, un anillo
de foco y escala), y toque y ratón sobre los mismos widgets. El aspecto de Kino es un preajuste, nunca obligatorio.

```js
import { menu, button, toggle, slider, choice, label, image, bar, counter, panel, dialog, widget, textField, kinoTheme, t } from "./kit/index.mjs";

const m = menu({ fit: view, style: kinoTheme(), onBack: () => kino.app.exit() });
m.add(label(t({ es: "Mi juego", en: "My game" }), { style: { font: "bold 48px sans-serif" } }));
m.add(button(t({ es: "Jugar", en: "Play" }), () => manager.switch("play")));
m.add(toggle(t({ es: "Sonido", en: "Sound" }), true, (on) => sfx.setMuted(!on)));
m.add(slider(t({ es: "Volumen", en: "Volume" }), { min: 0, max: 1, step: 0.1, value: 1 }, (v) => {}));
m.add(choice(t({ es: "Dificultad", en: "Difficulty" }), ["Easy", "Hard"], 0, (i, value) => {}));
m.add(panel([counter({ icon: coinImage, value: 0 }), bar({ value: 3, max: 10 })], { layout: "row", gap: 8, title: "HUD" }));
// every frame: m.update(dt); m.draw(ctx, view.viewW, view.viewH);  and  kino.input.on((e) => m.handle(e));
```

- **Disposición**: `layout: "column"` (por defecto) | `"row"` | `"grid"` (con `columns`) | `"absolute"` (cada widget con su
  propio `{ x, y, w, h }`), `gap`, `anchor` (`"center"`, `"top"`, `"bottomright"`...; las palabras se combinan), `padding`.
  Una fila más ancha que la vista se reacomoda en menos columnas; un menú más alto que la vista se desplaza y sigue el foco.
- **Diálogos**: `m.open(dialog("Quit?", [{ label: "Yes", onPress }, { label: "No" }]))` atrapa el foco hasta un botón o `b`.
- **Punteros**: pasa `toLogical(x, y)` o `fit` (el resultado de `fitScreen`) para que los toques caigan en unidades
  lógicas; pasa `pointers` ([Toque](#touch)) para que arrastrar un deslizador siga al dedo.
- **Texto**: `textField` abre el teclado de Kino ([`kino.app.prompt`](#app-prompt)) con OK o un toque.

**Estilos, por widget y por estado.** Un objeto `style` en el menú (la base) o en cualquier widget (`{ style: {...} }`),
con sub-objetos para los estados `focused`, `pressed` y `disabled` que se mezclan encima (primero los del menú, luego los
del widget, que es más específico):

```js
button("Play", go, { style: {
  font: "bold 28px 'MyFont', sans-serif", color: "#ffffff", background: "#20222c", accent: "#4da3ff",
  radius: 12, borderColor: "#ffffff55", borderWidth: 2,
  shadow: { color: "#000a", blur: 8, x: 0, y: 4 }, gradient: ["#3a3f5c", "#20222c", 90],   // [from, to, angleDeg]
  textShadow: { color: "#000", x: 2, y: 2 }, uppercase: true, align: "center",
  padding: 12, minWidth: 220, focusScale: 1.06, focusColor: "#2f7de1", onFocus: "#ffffff", focusWidth: 3, focusRing: true,
  disabledAlpha: 0.4,
  focused: { background: "#2f7de1", color: "#ffffff" },
  pressed: { background: "#1d5fb0" },
  disabled: { color: "#888" },
} });
```

Otras claves: `width`, `height`, `maxWidth` (ajuste de una etiqueta), `iconSize` (contador), `outline`, `onAccent`, `gap`.
De menor a mayor prioridad: los valores del kit, el `style` del menú, el `style` del widget y, por cada estado activo, el
sub-estilo del menú y el del widget (gana el widget). `focusRing: false` apaga el anillo; `reducedMotion` apaga el zoom del
foco.

**Pieles con tus propios sprites.** Un **nine-slice** se estira sin deformar las esquinas. Una **piel** da una imagen por
estado. Una fuente es una imagen, un cuadro `{ sheet, frame }` de una hoja o un `AnimPlayer` (animado):

```js
import { nineSlice, skin } from "./kit/index.mjs";

const btnSkin = skin({
  normal: nineSlice({ sheet: ui, frame: 0 }, { left: 6, top: 6, right: 6, bottom: 6 }),
  focused: nineSlice({ sheet: ui, frame: 1 }, { left: 6, top: 6, right: 6, bottom: 6 }),
  pressed: { sheet: ui, frame: 2 },
  disabled: { sheet: ui, frame: 3 },       // a missing state falls back to `normal`
});
const m = menu({ fit: view, style: { skin: btnSkin } });
```

**Cursor de sprite y sonidos.**

```js
const m = menu({
  fit: view,
  cursor: { sprite: { sheet: ui, frame: 4 }, align: "left", offsetX: -4, offsetY: 0, slideMs: 120 },  // align: "left" | "right" | "over"
  sounds: { move: "tick", select: "ok", back: "back", error: "nope" },   // names in your `sound` bank
  audio: assets.sound,
});
```

**Widgets propios y un `draw` propio.** Cualquier widget acepta un `draw(ctx, w, state)` que reemplaza su dibujo (`state`
es `{ focused, pressed, disabled, f, style }`). `widget()` crea un tipo nuevo que participa en el foco, la disposición y
los toques como los del kit:

```js
const dial = widget({
  focusable: true,
  measure: (ctx, w) => ({ w: 120, h: 120 }),
  draw(ctx, w, st) { ctx.strokeStyle = st.focused ? "#fff" : "#888"; ctx.strokeRect(w.x, w.y, w.w, w.h); },
  handle(e) { if (e.type === "down" && e.key === "ok") { spin(); return true; } return false; },   // pointer events arrive in logical units
  onPress() { spin(); },
});
m.add(dial);
```

## Toque y joystick virtual { #touch }

`kino.input` le da al toque solo `tap`, `hold`, `release` y `swipe`. Para **multitoque**, el kit lee los eventos de
puntero del DOM, sigue cada dedo por su id y agrega un **joystick virtual** y **botones en pantalla** que se suman a
`input()`:

```js
import { pointers, input, joystick, touchButton } from "./kit/index.mjs";

const P = pointers({ target: canvas, toLogical: (x, y) => ({ x: (x * kino.device.dpr - view.offsetX) / view.scale, y: (y * kino.device.dpr - view.offsetY) / view.scale }) });
const keys = input({ pointers: P });

// Create touch buttons BEFORE floating joysticks: a button claims the pointer that lands on it.
const jump = touchButton({ x: 270, y: 140, r: 24, label: "A", key: "ok", input: keys, pointers: P });
const stick = joystick({ x: 50, y: 130, radius: 30, deadzone: 0.15, input: keys, pointers: P });   // fixed
// floating: appears where the thumb lands in the left half: joystick({ side: "left", viewW: () => view.viewW, input: keys, pointers: P })

// in update(): const { dx, dy } = keys.joystick();   // D-pad, arrows and the stick as one -1..1 pair
// in draw():   stick.draw(ctx); jump.draw(ctx);
// P.onDown((q) => ...) / onMove / onUp give every finger: { id, x, y, startX, startY, type: "touch" | "mouse", pressed }
```

Los controles se esconden solos, e ignoran los toques, cuando la última entrada vino de un control remoto, un teclado o un
mando (`showOn: "always"` los deja). Los botones aceptan un `sprite` en vez de un `label`; el joystick acepta
`style: { color, alpha }`. `stick.dx`, `dy`, `angle`, `strength` y `active` lo leen directo.

## Inclinar y sacudir: `tilt` y `shake` { #motion-input }

Sobre [`kino.motion`](#kino-motion). Todos los ayudantes de una página comparten los sensores, y el último que se va los
apaga.

```js
import { input, tilt, shake } from "./kit/index.mjs";

const keys = input();
const steer = tilt({ deadzone: 3, maxAngle: 30, input: keys });   // tilt as a stick, merged into keys.joystick()
steer.calibrate();                                                // the current pose is level
const stopShake = shake({ threshold: 15, cooldownMs: 1000 }, () => shuffle());
// later: steer.dispose(); stopShake();
```

- `tilt(o)`: `dx` (-1 izquierda a 1 derecha) del alabeo y `dy` (-1 arriba a 1 abajo) del cabeceo, en grados desde la pose
  calibrada. `{ deadzone = 3, maxAngle = 30, input }`: con `input` se suma a `joystick()`.
- `shake(o, cb)`: llama `cb()` cuando el aparato se sacude (aceleración por encima de la gravedad mayor que `threshold`
  m/s², máximo una vez cada `cooldownMs`). Devuelve una función que lo detiene.

## Texto: fuentes de mapa de bits y `t()` { #text }

Trae una **fuente web** (`woff2`, `woff`, `ttf`, `otf`; cárgala con un `@font-face` en tu CSS) o una **fuente de mapa de
bits hecha con tu propio arte**: AngelCode BMFont como texto, XML o el JSON que exportan las herramientas comunes (la imagen
de la primera página). Entrega el descriptor como `.fnt` (texto), `.xml` o `.json`.

```js
import { bitmapFont, drawText, measure, t, kinoTheme } from "./kit/index.mjs";

const fnt = bitmapFont(await (await fetch("fonts/pixel.fnt")).text(), assets.images.pixelFont);
drawText(ctx, fnt, "Score 120", 8, 8);                                              // top-left at (x, y)
drawText(ctx, "24px MyFont", t({ es: "Fin del juego", en: "Game over" }), 160, 90, { align: "center", maxWidth: 200, color: "#fff" });
const size = measure(fnt, "Hello world", { maxWidth: 100 });                         // { width, height, lines }
```

- Las dos clases soportan ajuste de palabras, alineación (`left`, `center`, `right`), `lineHeight` y kerning. Una fuente de
  mapa de bits conserva los colores de su arte (`color` aplica a las fuentes CSS).
- `t({ es: "...", en: "..." })` devuelve el texto para `kino.device.lang` (un subtag como `es-419` cuenta como `es`; si no,
  `en`): pasa por él cada texto visible, así el juego se ve en español y en inglés.
- `kinoTheme()` arma un objeto de estilo con los colores del tema de Kino (`kino.device.theme`) para `menu({ style })`, si
  quieres que el juego se parezca a la app.

## Sonido, música, récords y videos { #sound }

```js
import { sound, audio, records } from "./kit/index.mjs";

const sfx = sound({ jump: "sounds/jump.ogg", coin: "sounds/coin.ogg" });   // Web Audio effects; suspends on pause
await sfx.ready;
sfx.play("jump");
await sfx.setMuted(true);                                                   // the mute persists in kino.storage

// Music streams from an <audio> element (a 3-minute track is never decoded to memory), over the same audio graph.
const snd = audio(sfx, { music: { menu: "sounds/menu.ogg", level: "sounds/level.ogg" } });
await snd.ready;                                                            // loads the saved volumes
snd.music.play("menu", { loop: true, fadeMs: 400 });
snd.music.crossfade("level", 1000);                                         // fade out the current track, fade in the next
snd.music.stop(500);
await snd.setVolume("music", 0.6);                                          // "master" | "music" | "sfx", 0..1, saved in kino.storage (synced)

const best = records("my-game.records", 10);                                // top-N scores in kino.storage (synced)
const rank = await best.add(120);                                           // 1-based rank, 0 when it did not make the list
const top = await best.top();                                               // number[], best first
```

La música se pausa con `onPause` y vuelve con `onResume`. `audio()` escucha `kino.app.onAudioFocus` y pausa, baja o
reanuda la música solo.

**Videos de escena**: archivos `mp4` o `webm` propios, a pantalla completa sobre el lienzo, servidos por Kino por rangos:

```js
import { cutscene } from "./kit/index.mjs";

const scene = cutscene("video/intro.mp4", { skippable: true, volumes: snd.volumes, muted: sfx.muted, onEnd: (r) => {} });
const { skipped, failed } = await scene.done;   // OK, A, start or a tap skip it; scene.skip() does too
```

Se pausa y se reanuda con el juego, sigue el foco de audio de Kino como la música de `audio()`, suena al volumen general del
kit y queda en silencio con `muted`. Un video que no puede reproducirse termina con `failed: true`, así que un archivo malo
nunca atrapa el juego. El toque que lo salta también llega a tus propios oyentes: ignora la entrada hasta `done`.

## Logros, depuración y efectos { #achievements }

**Logros**, guardados en `kino.storage` (así que se sincronizan), con un aviso al desbloquear y un menú de lista listo:

```js
import { achievements, achievementToast, achievementsMenu } from "./kit/index.mjs";

const ach = achievements({
  first: { title: { es: "Primer salto", en: "First jump" }, description: { es: "Salta una vez", en: "Jump once" } },
  coins: { title: "Collector", goal: 50, icon: coinImage, hidden: true },
});
await ach.ready;
await ach.unlock("first");               // true only the first time
await ach.progress("coins", 12);         // the ABSOLUTE value so far, not an increment
ach.onUnlock((a) => {});                 // returns an unsubscribe function
const toast = achievementToast(ach, { duration: 3000 });   // each frame: toast.update(dt); toast.draw(ctx, view.viewW)
const list = achievementsMenu(ach, { fit: view, onBack: () => manager.pop() });   // a menu(); call list.dispose() when done
```

**Herramientas de depuración**, que no cuestan nada mientras están escondidas:

```js
import { fpsMeter, debugOverlay } from "./kit/index.mjs";

const fps = fpsMeter({ size: 120 });                        // fps.frame(dt) each tick; fps.stats() -> { fps, p50, p95, max, drawMs }
const dbg = debugOverlay({ world: w, physics: sim, rigid: rw, pointers: P, camera: cam, key: "F3", fps });
window.addEventListener("keydown", (e) => dbg.onKey(e.code));   // F3 toggles; dbg.toggle() / dbg.visible work too
// draw last: dbg.draw(ctx) paints collider outlines, body velocities and contacts, rigid outlines, pointers, the camera, the layers, the fps meter
```

**Efectos y luces 2D** (opcional, WebGL 1; importa `./kit/postfx.mjs`): el juego sigue dibujando en su lienzo 2D y
`postfx` pasa shaders encima. Sin WebGL (o después de que falla un shader), `available` es `false` y todo es un no-op.
Cada `render()` sube el lienzo entero a la GPU, así que en una TV box débil deja la lista corta.

```js
import { postfx } from "./kit/postfx.mjs";

const fx = postfx(canvas, { effects: ["bloom", "lights", "crt"], layout: view, vignette: { strength: 0.5 } });
// effects: crt, scanlines, vignette, blur, bloom, grade, lights (run in the order listed)
fx.lights.add({ x: 100, y: 80, radius: 90, color: "#ffcc88", intensity: 1 });   // at most 8
fx.set("lights", { ambient: 0.2 });
// each frame, after drawing: fx.render();   fx.destroy() when done
```

## 3D: three.js, Babylon o PlayCanvas { #three-d }

Una biblioteca 3D es JavaScript normal más WebGL, y los dos funcionan en la página. Lo que cambia es que la página está sin
red y amurallada, así que todo lo que la biblioteca bajaría de un CDN tiene que estar entre tus archivos.

- **Copia la biblioteca en `game/`.** Sin CDN, sin `npm` al correr: copia el módulo ES ya compilado (three.js:
  `build/three.module.min.js` y el `three.core.min.js` que importa; Babylon: `babylon.js` o el build ES de
  `@babylonjs/core`; PlayCanvas: `playcanvas.mjs`) y los complementos que uses (los `examples/jsm/...` de three) junto a
  tu juego, con el archivo de licencia de la biblioteca.
- **Los imports son relativos** (`import * as THREE from "./lib/three.module.min.js"`) o pasan por un **import map**, que
  deja a los complementos conservar su `from "three"`:

    ```html
    <script type="importmap">{ "imports": { "three": "./lib/three.module.min.js", "three/addons/": "./lib/addons/" } }</script>
    <script type="module" src="main.js"></script>
    ```

    El import map es un script en línea: Kino le pone el nonce de la página como a cualquier otro. El `import()` dinámico
    también funciona, así que una biblioteca pesada puede cargar solo cuando empieza la parte 3D.

- **Modelos y texturas.** Además de `png`, `jpg`, `webp` y `json`, un juego puede traer:

    | Extensión | Qué es | Tipo con que se sirve |
    | --- | --- | --- |
    | `glb` | glTF binario (todo en un archivo) | `model/gltf-binary` |
    | `gltf` | glTF en JSON | `model/gltf+json` |
    | `bin` | los búferes de un `gltf` | `application/octet-stream` |
    | `ktx2` | texturas comprimidas | `image/ktx2` |
    | `hdr` | mapas de entorno | `image/vnd.radiance` |

    Son datos: se sirven con ese tipo exacto y `nosniff`, los leen los cargadores con `fetch`, nunca se interpretan ni se
    muestran como página, y cuentan para los mismos topes que cualquier archivo (64.000.000 bytes cada uno, 128.000.000
    bytes entre todos; los niveles más grandes pueden ir en [capítulos descargables](games.md#packs)). Deja un `gltf`, su
    `bin` y sus texturas en la misma carpeta para que sus URI relativas funcionen.

- **Decodificadores: Draco, KTX2/Basis, meshopt.** Trae los archivos del decodificador en tu juego y apunta el cargador a
  ellos: en three, `dracoLoader.setDecoderPath("lib/draco/")` (con `draco_decoder.js`, `draco_wasm_wrapper.js` y
  `draco_decoder.wasm` de `examples/jsm/libs/draco/gltf/`) y `ktx2Loader.setTranscoderPath("lib/basis/")` (con
  `basis_transcoder.js` y `basis_transcoder.wasm`); en PlayCanvas `WasmModule.setConfig(...)` y en Babylon las URL de
  sus decodificadores Draco y KTX2, porque sus valores por defecto apuntan a un CDN. Los decodificadores corren en **Web
  Workers hechos con URL `blob:`** y compilan **WebAssembly**: las dos cosas están permitidas. Un worker tiene el mismo
  muro que la página: puede hacer `fetch` de tus archivos y nada más.
- **Controles.** En la TV no hay puntero: mueve la cámara con las teclas de `kino.input` (o el `input()` del kit), y agrega
  toque y arrastre de ratón con `pointers()` del kit o con eventos de puntero normales (llegan a la página). Para mirar con
  el ratón usa [`kino.input.capturePointer(true)`](#cursor), no `requestPointerLock`.
- **Ciclo de vida.** El bucle de dibujo de una biblioteca (`renderer.setAnimationLoop`, `runRenderLoop` de Babylon,
  `app.start` de PlayCanvas) no se pausa solo: detenlo en `kino.app.onPause` y arráncalo en `onResume`, o dibuja desde el
  `loop()` del kit, que hace las dos cosas.
- **Rendimiento en TV boxes.** Muchas tienen una GPU pequeña y una pantalla 4K: dibuja a 720p o menos
  (`renderer.setPixelRatio(1)` y un tamaño con tope, o la escala de resolución del motor), pocas luces, sombras apagadas o
  pequeñas, texturas KTX2 y glTF de pocos polígonos, sin posprocesado, y un contador de cuadros mientras ajustas. three.js
  r163 y siguientes necesitan WebGL 2; Babylon.js todavía cae a WebGL 1.
- **Las reglas de la página siguen valiendo**: nada de elementos `<link>` (el `index.html` de ejemplo de una biblioteca
  suele tener una hoja de estilos enlazada: pásala a `<style>`), nada de `on*` en línea, nada de `document.write` y nada de
  otro host ([reglas de la página](games-limits.md#page-rules)).

Para hacer modelos (Blender) o buscarlos con tu asistente, y revisar su licencia, mira
[Herramientas y servidores MCP](games-tools.md#threejs-models).

La [comprobación del motor](games.md#engine-check) tiene un mosaico «3D (three.js)»: three.js r185 copiado en
`game/lib/`, cargado con un import map, mostrando un modelo glTF hecho por su `make-model.mjs`.

## Motores en WebAssembly { #wasm }

Un motor compilado a WebAssembly (Emscripten, la exportación web de Godot, un puerto de Doom...) cabe: un archivo `.wasm`
y su archivo de datos (el `.data` de Emscripten, un `.wad`, un `.pck` de Godot) pueden tener hasta 64.000.000 bytes cada
uno, y Kino guarda cada archivo en el almacenamiento a medida que lo descarga, así que un archivo grande cuesta disco, no
memoria.

- **Compílalo sin hilos.** Un build con hilos (`-pthread`, `SharedArrayBuffer`, la exportación «threads» que Godot trae por
  defecto) necesita aislamiento entre orígenes (las cabeceras `Cross-Origin-Opener-Policy` y
  `Cross-Origin-Embedder-Policy`), que la página del juego no tiene: compila sin hilos (Emscripten sin `-pthread`; Godot 4
  con la opción de exportación «Thread Support» apagada).
- **Carga desde tus propios archivos.** El motor pide su `.wasm` y su archivo de datos al propio origen de la página
  (`fetch("engine.wasm")` y similares), y eso funciona con cada archivo declarado. Lee los `.data`, `.wad` y `.pck` como
  `arrayBuffer()`.
- **Lo que el juego no necesita al principio** (más niveles, música) va mejor en un [capítulo](games.md#packs) que en la
  instalación.
- **Limpia la página que exporta el motor.** Las exportaciones de Godot, Unity, Construct y los shells de Emscripten suelen
  traer un `<link rel="icon">` o una hoja de estilos enlazada y atributos `onload=`/`onclick=`. Quita los enlaces (pasa el
  CSS a `<style>`) y convierte los atributos en llamadas a `addEventListener` antes de hacer la lista de archivos
  ([reglas de la página](games-limits.md#page-rules)).
