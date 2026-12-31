# Kino Juegos: tu primer juego y el manifiesto (`screen.web`, apiVersion 41) { #games }

!!! note "Disponible con Kino 1.1.0"
    `screen.web` es de apiVersion 41 y llegó con Kino 1.1.0, igual que `devices` (apiVersion 42, elegir en qué plataformas
    aparece un plugin). Una versión anterior de Kino rechaza el plugin con «Este plugin necesita una versión más nueva de
    Kino».

Con **Kino Juegos**, un plugin puede traer una **página HTML local** (un `<canvas>`, JavaScript, CSS, sprites, sonidos, fuentes) y Kino la abre
**a pantalla completa, sin internet, en la TV y en el celular**, dibujando a la frecuencia de la pantalla. La página habla
con Kino a través de un objeto `kino` pequeño (controles, ciclo de vida, guardado, vibración, salas) y **no tiene red,
por diseño**.

Kino Juegos tiene cinco páginas:

| Página | Qué hay |
| --- | --- |
| [Kino Juegos: qué es](games-start.md) | La entrada: lo que sí y lo que no puedes hacer, y la ruta recomendada de cero a un juego publicado. |
| **Esta** | Qué es un plugin de juego, cuándo usarlo, el primer juego, el manifiesto, cómo carga Kino la página, los capítulos descargables, la firma, probar en un aparato y la comprobación del motor. |
| [El lienzo y el kit de juegos](games-canvas.md) | El puente `kino` de la página con cada llamada y sus tipos, los controles (control remoto, toque, movimiento), el sonido, el guardado, y cada módulo del kit de juegos con ejemplos cortos; también 3D y motores en WebAssembly. |
| [Límites, red, salas y publicación](games-limits.md) | Todos los números, las reglas de la página, el muro de red (lo que una página puede y no puede hacer), las salas y el multijugador, y publicar. |
| [Herramientas y servidores MCP](games-tools.md) | Con qué hacer sprites, niveles y modelos 3D, cómo entra cada archivo al kit, y los servidores MCP que se las dan a tu asistente de IA. |

## Qué es un plugin de juego { #what }

Es un plugin normal (un `kino-plugin.json`, un archivo de entrada `.js`) cuyo bloque `screen` tiene una propiedad `web`.
Esa pantalla **es** el lienzo web: en vez de describir una pantalla con nodos, el plugin trae su propia página y Kino la
muestra tal cual, en un WebView del propio aparato.

- La página y todo lo que carga (scripts, imágenes, sonidos, fuentes, modelos 3D, un motor en WebAssembly) son **archivos
  del plugin**, declarados con su tamaño y su sha256. Kino los descarga al instalar y los revisa uno por uno.
- La página **no llega a ningún host**, ni siquiera a los que declara el plugin. Lo que necesite de internet lo pide a
  través de Kino ([`kino.image`](games-canvas.md#kino-image)) o a través del propio `plugin.js` del plugin
  ([`kino.script`](games-canvas.md#kino-script)).
- Kino pone el marco: la pantalla de carga, el menú de pausa con *Seguir* / *Salir* (Atrás siempre es de Kino), la
  orientación, el sonido, la vibración y la tarjeta de quién está en una sala.
- Sirve para juegos y para cualquier página interactiva que deba correr dentro de Kino: un juego de plataformas, un
  rompecabezas, una escena en 3D, el puerto web de un motor (Godot, un Doom compilado con Emscripten...).

## `screen.web` o la pantalla de siempre { #web-or-screen }

Kino tiene dos maneras de que un plugin ocupe la pantalla entera. Elige según lo que hagas:

| | [Pantalla](screens.md) (`screen`, apiVersion 14) | Lienzo web (`screen.web`, apiVersion 41) |
| --- | --- | --- |
| Quién dibuja | Kino, con sus propios componentes, a partir del árbol de nodos que devuelve tu JavaScript | Tu página: un `<canvas>`, el DOM, WebGL |
| Dónde corre tu código | `plugin.js` en el motor de plugins de Kino, una llamada por evento (`screen`, `screenEvent`) | La página, en un WebView, todo el tiempo que está abierta, a la frecuencia de la pantalla |
| Exports | `screen` y `screenEvent` | Ninguno para la página; `web_<nombre>` si la página le pide algo a `plugin.js` |
| Red | `kino.fetch` a tus hosts | Ninguna en la página; tu `plugin.js` sí, a tus hosts |
| Controles | El foco y los widgets de Kino | Cada tecla, toque, deslizamiento, rueda y movimiento, en crudo |
| Sin internet | Depende de tu código | Siempre: es un archivo local (`offline: true` lo ofrece en el aviso sin red) |
| Aspecto | El tema de la app | El tuyo (el kit trae el de Kino como preajuste, nunca obligatorio) |
| Bueno para | Listas, formularios, ajustes, un catálogo, un chat, una sala de ver juntos | Juegos de acción, animación, 3D, un motor portado, cualquier cosa que se dibuja a 60 cuadros por segundo |

Una pantalla con `web` no exporta `screen` ni `screenEvent` (Kino nunca los llama para ella). Los demás campos del bloque
`screen` conservan su significado: `label`, `labelEn`, `icon`, `opensFrom`, el candado de 18+...

## Un primer juego en cinco minutos { #first-game }

Con el kit de Node ([de dónde sacar el `sdk/`](first-plugin.md#get-the-sdk)):

```
node sdk/init.mjs my-game --kind game --id my-game --name "My game"
cd my-game
# once: copy sdk/ (without sdk/test/) and contract.json into this folder
npm run build          # lists game/ (and packs/<id>/) into kino-files.json, the files index: paths, sizes, sha256
node sdk/validate.mjs .
npm run sign           # build + sign (v2); needs kino-author-key.pem (node sdk/seal.mjs --keygen) and your repo in package.json
npm run push           # install it on a device in plugin developer mode (adb)
```

`--name "Space Run"` también es la etiqueta del menú (`screen.label` y `labelEn`, cortadas a 20 caracteres). El esqueleto
ya es un juego: un menú de título (Jugar / Opciones / Salir) y una caja que salta sobre cajas.

- `--with rigid` agrega el módulo opcional de cuerpos rígidos (y la copia de planck.js con su licencia), `--with raycast`
  el de vista en primera persona, y `--with rigid,raycast` los dos. Un juego no acepta otros `--with`.
- `--devices tv` (o `phone`, `tv,phone`...) escribe [`devices`](#devices) en el manifiesto.

| Archivo | Qué es |
| --- | --- |
| `kino-plugin.json` | El manifiesto, con `screen.web` ya lleno: su `index` apunta a `kino-files.json`. |
| `kino-files.json` | El índice de archivos que escribe `npm run build`: cada archivo de `game/` (y de cada `packs/<id>/`) con su tamaño y su sha256. |
| `plugin.js` | El script del plugin. Kino exige un `entry` de JavaScript; este trae `web_hello`, un ejemplo de lo que la página puede pedir con [`kino.script`](games-canvas.md#kino-script). Un juego que no le pide nada puede dejar solo `export {};`. |
| `game/index.html` | La página: un `<canvas id="game">` y `<script type="module" src="main.js">`. |
| `game/main.js` | El juego. Reemplázalo. |
| `game/kit/` | Una copia del [kit de juegos](games-canvas.md#kit). Va copiado porque la página no tiene red ni CDN. |
| `game/sprites/` | Tu arte ([Tus propios sprites](games-canvas.md#sprites)). `box.png` y `player.png` son cuadrados de color. |
| `package.json` | Los scripts `build`, `sign`, `validate` y `push`. Necesita Node 20 o más nuevo. |

`npm run build` es lo único que escribe tamaños y hashes: nunca los escribas a mano, y córrelo otra vez después de
**cualquier** cambio en un archivo de `game/` (un README junto al juego, `.md`, se salta, no se rechaza). Si tu plugin va
firmado, corre `npm run sign` en su lugar, porque la firma cubre la lista de archivos.

Una página mínima sin el kit, para ver qué da el puente:

```html
<canvas id="c"></canvas>
<script>
  const c = document.getElementById("c"), ctx = c.getContext("2d");
  c.width = kino.device.width; c.height = kino.device.height;
  kino.input.on((e) => { if (e.type === "down" && e.key === "ok") kino.haptics.vibrate(30); });
  ctx.fillStyle = "#4da3ff"; ctx.fillRect(20, 20, 100, 100);
  kino.app.ready();
</script>
```

## El manifiesto: `screen.web` { #manifest }

`web` es una propiedad del bloque `screen` ([el manifiesto](manifest.md), [pantallas](screens.md#manifest)):

```json
{
  "id": "my-game",
  "name": "My game",
  "version": "0.1.0",
  "apiVersion": 41,
  "entry": "plugin.js",
  "hosts": [],
  "capabilities": ["screen"],
  "categories": ["games"],
  "screen": {
    "label": "Mi juego",
    "labelEn": "My game",
    "icon": "play",
    "web": {
      "entry": "game/index.html",
      "orientation": "any",
      "offline": true,
      "index": { "path": "kino-files.json", "bytes": 5120, "sha256": "..." },
      "packs": [
        { "id": "world-2", "title": { "es": "Mundo 2", "en": "World 2" }, "prefetch": "wifi" }
      ]
    }
  }
}
```

`kino-files.json`, al lado de `kino-plugin.json`, tiene las listas:

```json
{
  "files": [
    { "path": "game/index.html", "bytes": 214, "sha256": "..." },
    { "path": "game/main.js", "bytes": 3120, "sha256": "..." },
    { "path": "game/sprites/player.png", "bytes": 94, "sha256": "..." }
  ],
  "packs": {
    "world-2": [{ "path": "map.json", "bytes": 8000, "sha256": "..." }, { "path": "tiles.png", "bytes": 40000, "sha256": "..." }]
  }
}
```

Un juego pequeño puede listar sus archivos dentro del manifiesto (`npm run build -- --inline`): `"files": [{ "path",
"bytes", "sha256" }, ...]` en `screen.web` y, para un capítulo, sus propios `"files"`. Usa una forma, nunca las dos.

| Campo | Qué significa |
| --- | --- |
| `web.entry` | Obligatorio. La página que abre Kino. Tiene que ser uno de los archivos del juego, exacto (mayúsculas incluidas). |
| `web.orientation` | `any` (por defecto: el celular gira libre y el juego se adapta), `landscape` o `portrait` (un juego que solo funciona de un modo lo fija mientras está abierto). Solo en el celular: la TV siempre es horizontal. Para cambiarla mientras corre, mira [Orientación](games-canvas.md#orientation). |
| `web.offline` | `true` (por defecto `false`): el juego nunca necesita la red ni el JavaScript del plugin, así que Kino lo ofrece [desde su aviso sin conexión](#offline-play). |
| `web.index` | `{ path, bytes, sha256 }` del índice de archivos: un `.json` al lado de `kino-plugin.json` (un nombre de letras, dígitos, `_`, `-` y `.`), de máximo 2.000.000 bytes. Kino lo descarga primero y revisa su tamaño y su sha256 **antes** de leerlo. Tiene `files` (cada archivo del juego) y `packs` (los archivos de cada capítulo declarado, por id: cada capítulo declarado tiene su entrada y ninguna entrada nombra un capítulo sin declarar). Es lo que escribe `npm run build`: el manifiesto en sí tiene un tope de 16 KB. |
| `web.files` | En vez de `index`: cada archivo que la página puede cargar, cada uno `{ path, bytes, sha256 }`, al menos uno. |
| `web.packs` | Opcional, hasta 32: [capítulos descargables](#packs) `{ id, title: { es, en }, prefetch?, files? }`. `id` es de 1 a 40 caracteres entre `a-z`, `0-9` y `-`. Con un índice, un capítulo no lleva `files` propios. |

- `apiVersion` tiene que ser `41` o más (declara `41`). Un Kino más viejo rechaza el plugin con el mensaje de siempre,
  «necesita una versión más nueva de Kino».
- El manifiesto sigue exigiendo su `entry` `.js` (sirve uno vacío, `export {};`).
- `hosts` es `[]`: la página no llega a **ningún** host. Eso vale solo si `capabilities` es exactamente `["screen"]`.
  Cualquier otra capacidad (por ejemplo `room` para las [salas](games-limits.md#rooms), o `ai` para el `plugin.js`)
  vuelve a pedir `hosts` como en cualquier plugin.
- `screen.label` tiene como mucho 20 caracteres, como en toda pantalla; `screen.icon` es uno de los íconos de Kino
  (`contract.json`, `panel.icons`; el esqueleto usa `play`).
- La tienda de Kino siempre archiva un plugin con `screen.web` en **games** (`categories`), además de lo que declare.
- **No declares `storageLarge` en un juego**: convierte el `kino.storage` de la página (y su `localStorage`) en el almacén
  que vive solo en el aparato, así que las partidas y los récords **dejan de sincronizarse** y no van en las copias de
  seguridad. `validate.mjs` avisa.

## Elegir plataformas: `devices` (apiVersion 42) { #devices }

Un juego hecho para el control remoto puede decirlo: `"devices": ["tv"]` lo deja fuera de los celulares, así que lo
diseñas solo para las flechas y OK. Un juego táctil dice `"devices": ["phone"]` y nunca se encuentra con un control
remoto. Si no pones la clave, el juego tiene que jugarse con los dos ([Controles](games-canvas.md#input)).

- Los valores son `"phone"`, `"tv"` y `"desktop"`, cualquier combinación sin repetir. Una lista vacía o un valor
  desconocido rechazan el manifiesto.
- En una plataforma que la lista deja fuera, Kino esconde el plugin de todas las listas de la tienda (Recomendados por Kino, Populares, las categorías) y de su búsqueda, rechaza la primera instalación («Este plugin es solo para TV»), lo salta como parte
  de un `bundles` ajeno y, si llega sincronizado desde otro aparato, lo muestra como «No disponible en este aparato» sin
  instalarlo.
- Cambiar `devices` no pide un consentimiento nuevo.
- `devices` necesita apiVersion 42. Un juego que se queda en 41 lo pone en `"enhancements": { "42": { "devices": [...] } }`
  ([enhancements](enhancements.md)): un Kino anterior a 42 lo ignora y muestra el juego en todas partes.
  `node sdk/init.mjs my-game --kind game --devices tv` lo escribe por ti, y `validate.mjs` avisa si `devices` está en el
  nivel de arriba de un manifiesto con apiVersion menor que 42.

## Cómo carga Kino la página, sin red { #loading }

**Al instalar y en cada actualización**, Kino descarga cada archivo declarado del mismo lugar del que vino
`kino-plugin.json` y revisa el `bytes` y el `sha256` exactos. Cualquier archivo que falte o sea distinto rechaza la
instalación (un juego con un archivo de menos está roto, así que no hay «instalar sin él»). Los archivos viven en la
carpeta del propio plugin; una actualización los reemplaza y quitar el plugin los borra. Un juego abierto mientras llega su actualización sigue leyendo la versión con la que abrió hasta que se cierra; la próxima vez abre la nueva (Kino 1.1.2). Kino guarda cada archivo en el
almacenamiento a medida que lo descarga, así que un archivo grande cuesta disco, no memoria. Los capítulos no son parte
de la instalación: se descargan después ([abajo](#packs)).

La hoja de instalación muestra una sola línea neutra, «Trae un juego o página propia (sin internet), N MB». Como la página
no llega a nada, **no hay aprobación** ni línea roja por ella.

**Al abrir el juego:**

1. Kino necesita **Android System WebView 124 o más nuevo** (el contrato lo llama `manifest.screen.web.minWebView`): es
   la única versión en la que se midió el muro de red. Con un WebView más viejo, o uno cuya versión Kino no puede leer, el
   juego no abre y la tarjeta de Kino le pide a la persona actualizar «Android System WebView». Los celulares y TV con
   Play lo actualizan solos.
2. Kino abre el WebView a pantalla completa (barras del sistema escondidas, la pantalla no se apaga mientras el juego está
   abierto), con su pantalla de carga encima. El juego entra con un fundido desde Kino.
3. La página se sirve desde un origen privado (`https://<hash>.game.kino.invalid/`), y solo se responden las **rutas
   exactas que declaraste**; todo lo demás es un 403 o un 404. Las rutas relativas funcionan como en cualquier web:
   `fetch("sprites/hero.json")` desde `game/main.js` lee `game/sprites/hero.json`.
4. Kino inyecta el objeto `kino` antes de que corran tus scripts, solo en la página del plugin. El objeto está congelado.
5. Kino sirve cada archivo con el tipo de contenido de su extensión. `.xml` (un descriptor BMFont, por ejemplo) sale como
   `text/plain`, así que léelo con `fetch(...).then((r) => r.text())`. `.data`, `.wad` y `.pck` salen como bytes opacos
   (`application/octet-stream`, sin adivinar el tipo): léelos con `fetch(...).then((r) => r.arrayBuffer())`. Los tipos de
   datos 3D están en [3D](games-canvas.md#three-d).
6. Cuando tus recursos cargaron, llama `kino.app.ready()` y Kino quita su pantalla de carga. Si no lo llamas, la quita sola
   a los 10 s. El `loadAssets` del kit lo llama por ti.

**Mientras juega:** Atrás nunca llega a la página: abre el menú de pausa de Kino (*Seguir* / *Salir*), así que nadie se
queda atrapado en un juego, haga lo que haga la página. Kino también pausa el juego cuando la app pasa a segundo plano o la
ventana pierde el foco. Los errores de la página y de `console` van al registro del plugin con su id. Al salir de la
pantalla, Kino destruye el WebView: nada sigue corriendo en segundo plano. El detalle está en
[Ciclo de vida](games-canvas.md#lifecycle).

### Jugar sin internet { #offline-play }

Un plugin con `screen.web.offline: true` aparece en el aviso sin conexión de Kino («Jugar mientras vuelve la red»), en la
TV y en el celular: un solo juego abre directo, varios muestran un selector pequeño con el tema de la app. Para que eso sea
honesto, un juego sin conexión no debe necesitar nada de la red ni del JavaScript del plugin: cada recurso va en sus
archivos y cada registro en `kino.storage` (se sincroniza cuando vuelve la conexión). Si la conexión vuelve en medio del
juego, nada lo interrumpe; un aviso corto se lo dice a la persona.

## Capítulos descargables (`packs`) { #packs }

Un capítulo es un grupo de archivos que el juego no necesita al instalar (un mundo, un capítulo, un álbum de música):
Kino lo descarga cuando la página lo pide, o justo después de instalar si el autor así lo dice, y lo sirve en
`/packs/<id>/<ruta>` solo cuando **todo** el capítulo está descargado y revisado (`bytes` y `sha256` de cada archivo).

- En el repositorio, los archivos de un capítulo viven en `packs/<id>/`, al lado de `kino-plugin.json`. `npm run build`
  convierte cada carpeta `packs/<id>/` en un capítulo (conserva el `id`, el `title` y el `prefetch` que escribiste en el
  manifiesto; una carpeta nueva recibe `{ "es": id, "en": id }` y `"none"`). Se descargan de la dirección del plugin en
  su versión actual (o en la referencia desde la que la persona lo instaló, si fijó una), como una actualización.
- Topes: 32 capítulos, 64.000.000 bytes por capítulo, 512.000.000 bytes entre todos; cada archivo con las mismas
  extensiones y los mismos 64.000.000 bytes que un archivo del juego; un capítulo tiene al menos un archivo.
- `prefetch`: `none` (por defecto: solo cuando la página lo pide), `wifi` (Kino lo pone en cola justo después de
  instalar o actualizar, y esa descarga anticipada corre solo en una red sin medición, sea del tamaño que sea) o `always`
  (en cola justo después de instalar o actualizar, con la regla de red de abajo).
- **La regla de red**, contada por juego: si los bytes declarados de todos sus capítulos suman menos de 32.000.000, sus
  capítulos se descargan por Wi-Fi o por datos móviles sin preguntar. Con 32.000.000 o más, cada capítulo del juego espera
  el Wi-Fi mientras el interruptor **Solo con Wi-Fi** del plugin está prendido (lo está por defecto); el interruptor
  aparece en los ajustes del plugin para todo juego cuyos capítulos suman 32.000.000 bytes o más, y apagarlo deja usar
  datos móviles.
- Un error de red se reintenta hasta 5 veces; un archivo que falta, cambió o se pasa del tamaño hace fallar el capítulo
  (`failed`, y la página puede pedirlo otra vez). Quitar el plugin borra sus capítulos.
- La página los maneja con [`kino.packs`](games-canvas.md#kino-packs); `awaitPack`, `packProgress` y `loadPackAssets` del
  kit lo envuelven.

## La firma (v2) { #signing }

Un [plugin firmado](signed.md) que declara `screen.web` firma `kino-signed-entry:v2`: el texto de siempre más un
resumen (sha256) de la lista de archivos ya resuelta, ordenada por `path` (cada uno como `path\nbytes\nsha256\n`): los
archivos del juego más cada archivo de capítulo como `packs/<id>/<ruta>`, sacados del manifiesto o del índice por igual
(con un índice, el resumen cubre la lista que tiene, exactamente como una lista en línea). Kino acepta solo v2 para un
plugin así (una firma v1 se rechaza) y solo v1 para los demás.

- El resumen cubre la lista de archivos (rutas, tamaños, hashes), no `entry`, `orientation` ni `offline`, igual que v1 no
  cubre el resto del manifiesto.
- Firma otra vez después de cambiar cualquier archivo web o de capítulo, el script o la versión: `npm run sign` (el script
  del esqueleto, que es `node sdk/game/build-files.mjs . --sign kino-author-key.pem --repo your-user/your-repo`; cambia
  `your-user/your-repo` en `package.json` por tu repositorio).
- La llave se crea con `node sdk/seal.mjs --keygen`. Todo lo demás de la firma está en [Plugins firmados](signed.md).
  Un plugin sin firma sigue sin firma, igual que su JavaScript.

## Archivo del plugin, copia de seguridad y restauración { #plugin-file }

Un juego se instala desde su dirección como cualquier plugin. Un [archivo de plugin](plugin-files.md) (`.kinoplugin`, el
que Kino exporta y desde el que instala) lleva los archivos del juego (hasta 128.000.000 bytes además del tope normal del
archivo) pero **no sus capítulos**: un juego instalado desde un archivo no tiene una dirección de la cual descargarlos, así
que sus capítulos quedan en `failed`. Una copia de seguridad no lleva los archivos del juego: al restaurarla, Kino
reinstala el juego desde su dirección (su `kino.storage` sigue las reglas de siempre de la copia, como en cualquier
plugin).

## Probar en un aparato: el modo desarrollador { #developer-mode }

El kit corre tu `plugin.js` en Node, pero una página web se prueba en Kino mismo. Desde Kino 1.1.0 la empujas desde tu
computador por adb, sin publicar ni abrir un archivo a mano, y funciona con el Kino normal (de producción). Lo de siempre
para probar un plugin está en [Probar en local](test-locally.md).

1. **Prende la depuración por adb** en el aparato: opciones de desarrollador de Android ▸ *Depuración por USB* (y
   conéctalo), o *Depuración inalámbrica* (`adb pair` y luego `adb connect <ip>:<puerto>`). `adb devices` tiene que
   listarlo. En una TV box: opciones de desarrollador ▸ *Depuración por red*, luego `adb connect <ip>:5555`.
2. **Prende el interruptor en Kino**: Ajustes ▸ *Ajustes de todos los perfiles* ▸ Plugins ▸ **Modo desarrollador de
   plugins**. Viene apagado, es solo de ese aparato (nunca se sincroniza ni se restaura de una copia) y, mientras está
   prendido, Kino muestra una etiqueta pequeña **DEV** en cada pantalla.
3. **Empuja**, desde la carpeta del plugin (con `sdk/` copiado, como siempre):

    ```
    npm run push                   # the game and bundle templates have it; otherwise: node sdk/dev.mjs push
    npm run push -- --watch        # pushes again every time you save (npm needs the -- before the kit's options)
    node sdk/dev.mjs push my-game --device R58M123 --watch
    ```

    | Opción | Qué hace |
    | --- | --- |
    | `--device <serial>` | El aparato de `adb devices` al que empujar (hace falta si hay más de uno conectado). |
    | `--watch` | Vigila la carpeta (no `node_modules/`, `.git/` ni `packs/`) y empuja otra vez 0,4 s después del último guardado que cambió el contenido de un archivo (Node 20 o más nuevo). |
    | `--package <id>` / `--play` | A qué Kino empujar: el APK de la comunidad por defecto, `--play` para la versión de la Play Store. |
    | `--dest app` / `--dest download` | Adónde va el archivo: la carpeta propia de Kino (`/sdcard/Android/data/<paquete>/files/`, la de por defecto, legible sin permisos) o `/sdcard/Download/kino-dev/` (Kino lo lee solo donde Android lo deja: «Acceso a todos los archivos» en Android 11 y siguientes). |
    | `--build "<comando>"` | Corre un comando antes de cada empujón. |
    | `--adb <ruta>` | El adb a usar (o la variable `ADB`); si no, el `adb` del `PATH`. |

    El kit empaca el plugin en un `.kinoplugin` con exactamente los archivos que lleva la exportación de Kino (el
    manifiesto, su entrada, sus íconos y, para un juego, `kino-files.json` y cada archivo de `game/`; nunca `packs/`),
    después de rehacer la lista de archivos como lo hace `npm run build`. Lo copia al aparato con `adb push`, le pide a Kino
    que lo instale (mandando el sha256 del archivo) e imprime la respuesta de Kino:

    | Respuesta | Qué significa |
    | --- | --- |
    | `installed: <id> <version>` | Instalado. Si el juego del plugin está abierto, se recarga ahí mismo: empieza de nuevo con los archivos nuevos y conserva su `localStorage` y su `kino.storage`. |
    | `needs consent on the device: <id> <version>` | Kino abrió Plugins con la hoja de consentimiento normal: toca **Instalar** en el aparato. Todavía no se instaló nada. |
    | `refused: <why>` | Los mismos rechazos que abrir un `.kinoplugin` (un manifiesto inválido, un archivo que el manifiesto no nombra, un id que es de otro...), un archivo fuera de las dos carpetas de arriba, o un archivo cuyo sha256 no es el enviado. |
    | `devmode off` | El interruptor está apagado en el aparato: no se leyó nada. |

    Con `refused` y `devmode off`, el kit borra la copia que empujó, así que no queda nada en la carpeta.

4. **Lee tus registros** mientras corre: `adb logcat -s KinoPlugin/<id> KinoDev` (tus líneas de `kino.log`, que un plugin
   empujado siempre escribe con su propia etiqueta, los errores de la página de un juego empujado con su mensaje, cortado a
   300 caracteres, y las respuestas de cada empujón).

**Cuándo pregunta Kino.** El primer empujón de un id siempre muestra la hoja de consentimiento en el aparato, igual que un
empujón sobre un plugin con ese id que no instaló el modo desarrollador (uno de una tienda, de un repositorio o de un archivo
que abriste). Después, un empujón que no pide nada nuevo se instala sin preguntar, como una actualización aprobada; uno que
pide algo nuevo (un host, un permiso, una capacidad...) muestra la hoja otra vez. Un plugin instalado así es un **plugin
local** marcado **DEV** en Plugins: no tiene dirección, nunca busca actualizaciones y se queda solo en ese aparato. Las
firmas no se revisan en un empujón: para probar la firma, publica e instala desde tu repositorio.

**Seguridad.** El receptor de Kino está protegido por el permiso `DUMP` de Android, así que un empujón solo puede venir de
adb. Aun así, el interruptor tiene que estar prendido, el primer empujón de un id y cualquier cosa nueva preguntan en el
aparato, y Kino solo instala un archivo de esas dos carpetas cuyo sha256 es el que el kit mandó con el empujón (el archivo
se borra al leerlo). Apágalo cuando termines.

## La comprobación del motor (`sdk/game/check`) { #engine-check }

El kit trae un plugin de desarrollador que **ejercita cada función del lienzo web y del kit de juegos** en un aparato
real: `sdk/game/check` (id `kino-dev-enginecheck`, «Prueba del motor» / «Engine check»; no es para la tienda). Es la
forma más rápida de ver cómo se comporta tu TV o tu celular antes de escribir tu juego:

```
cd sdk/game/check
# once: copy sdk/ (without sdk/test/) and contract.json into this folder
node make-model.mjs    # writes game/assets/model.glb for the 3D tile (no third-party asset)
npm run build          # lists game/ with sizes and hashes
node sdk/validate.mjs .
node sdk/dev.mjs push  # install it on the device in plugin developer mode
```

Abre una cuadrícula de mosaicos, cada uno una prueba: Entradas, Sprites, Perspectiva, Isométrico, Mundo, Táctil, Menú,
Movimiento, Escala, Sonido, Récords, Sala, Vibración, **Red** y **Red 2**, más los del resto del kit y **3D (three.js)**.

- **Red** y **Red 2** intentan salir de la página por cada camino conocido (`fetch`, `XMLHttpRequest`, `WebSocket`,
  `RTCPeerConnection`, una imagen remota, un service worker, CSS remoto, `fetch` y `WebSocket` dentro de un Worker,
  marcos, `<object>` / `<embed>`, un documento de XHR, `document.write`, reglas de especulación...). Cada línea dice
  **bloqueado** en verde o **REACHED** en rojo; en un aparato sano, todo sale bloqueado. Mira
  [el muro de red](games-limits.md#network-wall).
- `game/probe/` tiene marcado que Kino tiene que rechazar con 403 (etiquetas `<link>`, marcos, `srcdoc`, entidades XML,
  `xml-stylesheet`, un byte ESC); el mosaico Red 2 pide cada archivo. `node sdk/validate.mjs .` lista exactamente esos
  13 archivos y nada más: cualquier otra línea ✗ es un problema real. Un juego de verdad no tiene ninguno.
- **3D (three.js)**: three.js r185 copiado en `game/lib/` (MIT, con su `LICENSE.txt`), cargado a través de un import map
  en `game/index.html`, mostrando un modelo glTF hecho por `make-model.mjs`.
- El mosaico Script usa `web_hello` de su `plugin.js`, que contesta y además manda un mensaje de vuelta con `kino.web.post`.

El manifiesto de la comprobación declara `"capabilities": ["screen", "room"]` (el mosaico Sala abre salas de verdad), así
que también declara `hosts`.

## Las pruebas del kit { #kit-tests }

El kit de juegos tiene sus propias pruebas de Node, desde la carpeta que tiene `sdk/`:

```
node --test sdk/test/game-*.test.mjs
```

Las del resto del kit se corren con `node --test sdk/test/kit.test.mjs` ([Probar en local](test-locally.md)).

## Siguiente { #next }

- [El lienzo y el kit de juegos](games-canvas.md): el puente `kino` completo y cada módulo del kit.
- [Límites, red, salas y publicación](games-limits.md): los números, el muro de red, las salas y cómo publicar.
- [Herramientas y servidores MCP](games-tools.md): editores, cómo entra cada archivo al kit y los servidores MCP para hacer juegos con IA.
