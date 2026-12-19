# Kino Juegos { #kino-juegos }

!!! note "Disponible con Kino 1.1.0"
    Por dentro, Kino Juegos es la propiedad `screen.web` del manifiesto (apiVersion 41). Un Kino anterior a 1.1.0 rechaza el
    plugin con «Este plugin necesita una versión más nueva de Kino».

**Haz un juego que se juega dentro de Kino: en la TV con el control remoto y en el celular con el dedo.** Un plugin de
Kino Juegos trae su propia página HTML (un `<canvas>`, WebGL, un motor en WebAssembly, sus sprites y sus sonidos) y Kino la
abre **a pantalla completa y sin internet**. Tú pones el juego; Kino pone la pantalla de carga, el menú de pausa, el
guardado sincronizado entre los aparatos de la persona, el sonido, la vibración y las salas para jugar con amigos. El kit
de juegos, gratis y sin dependencias, resuelve lo de siempre: el bucle, los controles, los sprites, la física, los mapas,
los menús y el sonido.

<div class="grid cards" markdown>

-   :material-rocket-launch:{ .lg .middle } **Tu primer juego**

    ---

    Una plantilla que ya es un juego, en cinco minutos: `node sdk/init.mjs my-game --kind game`. El manifiesto, cómo
    carga Kino la página y los capítulos descargables.

    [:octicons-arrow-right-24: Tu primer juego y el manifiesto](games.md#first-game)

-   :material-gamepad-variant:{ .lg .middle } **El lienzo y el kit de juegos**

    ---

    El objeto `kino` de la página (controles, guardado, sonido, vibración, movimiento) y cada módulo del kit: sprites,
    física, mapas de Tiled, menús, partículas, 3D y WebAssembly.

    [:octicons-arrow-right-24: Lienzo y kit de juegos](games-canvas.md)

-   :material-palette-outline:{ .lg .middle } **Herramientas y servidores MCP**

    ---

    Con qué dibujar sprites, armar niveles y hacer modelos 3D, cómo entra cada archivo al kit, y los servidores MCP que
    le dan esas herramientas a tu asistente de IA.

    [:octicons-arrow-right-24: Herramientas y servidores MCP](games-tools.md)

-   :material-shield-lock-outline:{ .lg .middle } **Límites y reglas**

    ---

    Todos los números, las reglas de la página, el muro de red (la página no tiene internet) y las salas.

    [:octicons-arrow-right-24: Límites, el muro de red y salas](games-limits.md)

-   :material-cellphone-arrow-down:{ .lg .middle } **Probar en tu aparato**

    ---

    De instalar Node a `npm run push -- --watch` corriendo: cada vez que guardas, el juego se recarga en tu TV o tu
    celular.

    [:octicons-arrow-right-24: Modo desarrollador, paso a paso](dev-mode.md#step-by-step)

-   :material-upload-outline:{ .lg .middle } **Publicar**

    ---

    Un repositorio público de GitHub, la lista de revisión antes de publicar y la lista **Juegos** de la tienda.

    [:octicons-arrow-right-24: Publicar un juego](games-limits.md#publish)

</div>

## Lo que SÍ puedes hacer { #can }

| Puedes | Cómo | Dónde leer |
| --- | --- | --- |
| Dibujar con un `<canvas>` 2D, el DOM, **WebGL** y **WebAssembly**, a la frecuencia de la pantalla | Es una página web normal, en el WebView del aparato | [Qué es un plugin de juego](games.md#what) |
| Hacer **3D** con three.js, Babylon o PlayCanvas, y traer modelos `glb`, `gltf` + `bin`, texturas `ktx2` y entornos `hdr` | Copias la biblioteca en `game/` (sin CDN) y la cargas con un import map | [3D](games-canvas.md#three-d) |
| Portar un **motor compilado** (Emscripten, la exportación web de Godot, un Doom) | Un `.wasm` y su `.data` / `.wad` / `.pck` de hasta 64 MB cada uno, compilado **sin hilos** | [Motores en WebAssembly](games-canvas.md#wasm) |
| Jugar con el **control remoto**, un teclado, un **mando Bluetooth**, el **toque**, el ratón y la rueda | `kino.input`: una sola forma de evento para todo; el kit agrega joystick virtual y botones en pantalla | [Controles](games-canvas.md#input), [Toque](games-canvas.md#touch) |
| Usar el **giroscopio**, el acelerómetro y la inclinación | `kino.motion`, y `tilt()` / `shake()` del kit | [`kino.motion`](games-canvas.md#kino-motion) |
| **Vibrar** el celular o el mando | `kino.haptics.vibrate` | [Vibración](games-canvas.md#haptics) |
| Poner **música, efectos y videos** de escena | `ogg`, `mp3`, `wav`, `m4a`; videos `mp4` y `webm`; `sound()`, `audio()` y `cutscene()` del kit | [Sonido](games-canvas.md#audio), [Música y videos](games-canvas.md#sound) |
| **Guardar** partidas, récords y logros, **sincronizados** entre los aparatos de la persona | `kino.storage` (256 KiB por plugin); `localStorage` también funciona y se sincroniza | [Guardar](games-canvas.md#kino-storage) |
| Jugar **sin conexión**, desde el aviso sin red de Kino | `screen.web.offline: true` | [Jugar sin internet](games.md#offline-play) |
| Descargar **capítulos** después de instalar (mundos, música) | `packs`: hasta 32, de 64 MB cada uno, 512 MB entre todos | [Capítulos descargables](games.md#packs) |
| Jugar **con amigos** por puntaje o por turnos | Salas: el anfitrión muestra palabras y un código de 8 a 12 dígitos que la otra persona escribe | [Salas y multijugador](games-limits.md#rooms) |
| Traer **datos de internet** (un ranking tuyo, una IA) | Tu `plugin.js` los trae con sus hosts aprobados y la página se los pide con `kino.script` | [`kino.script`](games-canvas.md#kino-script) |
| Mostrar una **imagen de internet** o una foto que escoge la persona | `kino.image.load` (Kino la trae por la página) y `kino.image.pick` | [`kino.image`](games-canvas.md#kino-image) |
| Usar los datos de **otros plugins** y abrir páginas de Kino | `kino.plugins` (las puertas del protocolo) y `kino.app.go` | [`kino.plugins`](games-canvas.md#kino-plugins), [`kino.app.go`](games-canvas.md#app-go) |
| Pedir **texto** con el teclado de Kino | `kino.app.prompt` | [`kino.app.prompt`](games-canvas.md#app-prompt) |
| Fijar la **orientación** en el celular, o dejarla libre | `screen.web.orientation` y `kino.app.setOrientation` | [Orientación](games-canvas.md#orientation) |
| Decidir si el juego sale **solo en la TV**, **solo en el celular** o en los dos | `devices` (apiVersion 42) | [Elegir plataformas](games.md#devices) |
| **Firmar** el juego como autor | La firma v2 cubre la lista de archivos | [La firma (v2)](games.md#signing) |
| Usar el **kit de juegos** completo, o ignorarlo y traer Phaser, PixiJS o tu propio código | Módulos ES sin dependencias, MIT, copiados en `game/kit/` | [El kit de juegos](games-canvas.md#kit) |

## Lo que NO puedes hacer, y por qué { #cannot }

| No puedes | Por qué | Qué hacer en cambio |
| --- | --- | --- |
| Hacer peticiones de red desde la página (`fetch`, `XMLHttpRequest` o `WebSocket` a otra dirección, `RTCPeerConnection`, service workers), **ni siquiera a los hosts que declara el plugin** | Kino no tiene servidor propio y tiene una lista fija de hosts; una página web puede hacer mucho más que el motor de plugins, así que vive detrás de un **muro de red** | Pídeselo a tu `plugin.js` con [`kino.script`](games-canvas.md#kino-script); las imágenes, con [`kino.image.load`](games-canvas.md#kino-image) |
| Cargar bibliotecas, fuentes o CSS de un **CDN** u otro sitio | Lo mismo: todo lo de otro host falla | Copia cada archivo en `game/` y decláralo con `npm run build` |
| Usar marcos, objetos ni embebidos (`<iframe>`, `<frame>`, `<object>`, `<embed>`), documentos de `XMLHttpRequest` ni `document.write` | La página es un solo documento: Kino responde 403 al marcado con esas etiquetas y esas llamadas lanzan un error | El lienzo, capas del DOM y escenas; `DOMParser` sobre el texto |
| Usar elementos `<link>`, manejadores en línea (`onclick="..."`) ni URL `javascript:` | La política de la página: un `<link>` da 403 y lo demás nunca corre | `<style>` o `@import`, `addEventListener` ([reglas de la página](games-limits.md#page-rules)) |
| Pasar de **64 MB por archivo**, **128 MB entre todos** o **200 archivos** | Son los topes del contrato; Kino descarga y revisa cada archivo al instalar | Lo que no hace falta al principio va en [capítulos](games.md#packs) |
| Abrir el juego con un **Android System WebView anterior a 124** | Es la versión en la que se midió el muro de red | Kino le pide a la persona actualizar «Android System WebView» |
| **Entrar a una sala sin que la persona escriba el código** | Las salas de un juego pueden juntar a desconocidos: el código viene de la persona, en el diálogo de Kino, y la página nunca lo ve | `kino.room.join({ words })`: Kino pregunta el código ([las tres reglas](games-limits.md#room-code)) |
| Jugar **en tiempo real** por internet, o guardar una tabla de líderes que dure | Una sala es un buzón de corta vida alojado en el aparato de una persona, consultado más o menos una vez por segundo | Puntajes, retos por turnos, o un servicio tuyo a través de `plugin.js` ([otras formas](games-limits.md#multiplayer)) |
| Atrapar el botón **Atrás** | Atrás siempre es de Kino: abre su menú de pausa, así nadie se queda atrapado en un juego | Pausa con `kino.app.onPause` (el `loop()` del kit lo hace solo) |
| Usar la cámara, el micrófono, la ubicación, cookies, ventanas emergentes o descargas | La página no tiene esas puertas | Guarda en `kino.storage` |
| Usar hilos en WebAssembly (`SharedArrayBuffer`, `-pthread`) | Necesitan aislamiento entre orígenes, que la página no tiene | Compila sin hilos |
| Declarar `storageLarge` en un juego | Convierte el guardado en un almacén solo del aparato: las partidas **dejan de sincronizarse** | No lo declares (`validate.mjs` avisa) |
| Usar la API Gamepad del navegador o `requestPointerLock` | El WebView de Android no tiene la API Gamepad; la captura del ratón la hace Kino | `kino.input` y `kino.input.capturePointer` |
| Leer mapas de Tiled en XML (`.tmx`), isométricos o hexagonales con el kit | `loadTiled` lee solo mapas ortogonales en JSON | Exporta `.tmj` (o `.json`) ortogonal ([Mapas de Tiled](games-canvas.md#tiled)) |

## Ruta recomendada: de cero a un juego publicado { #path }

1. **Prepara tu computador y tu aparato.** Node.js 20 o más nuevo, adb, y el **Modo desarrollador de plugins** encendido
   en Kino. Cada paso: [el paso a paso del modo desarrollador](dev-mode.md#step-by-step).
2. **Consigue el kit** ([de dónde sacar el `sdk/`](first-plugin.md#get-the-sdk)) y **crea el juego desde la plantilla**,
   nunca desde un archivo en blanco:

    ```
    node sdk/init.mjs my-game --kind game --id my-game --name "My game"
    cd my-game
    # once: copy sdk/ (without sdk/test/) and contract.json into this folder
    ```

    `--with rigid`, `--with raycast` o `--with rigid,raycast` agregan los módulos opcionales, y `--devices tv` (o `phone`)
    elige las plataformas ([Tu primer juego](games.md#first-game)).

3. **Déjalo corriendo en tu aparato** mientras escribes, desde la carpeta del juego:

    ```
    npm run push -- --watch        # or: node sdk/dev.mjs push --watch
    ```

    El primer empuje pide permiso en el aparato; después, cada vez que guardas, el juego se recarga ahí mismo.
4. **Pruébalo en la TV box de verdad**: corre una vez la [comprobación del motor](games.md#engine-check)
   (`sdk/game/check`), que ejercita cada función del lienzo y del kit y muestra el muro de red en verde.
5. **Escribe el juego** con el [kit](games-canvas.md#kit): reemplaza `game/main.js`, pon tu arte en `game/sprites/` y
   tus mapas y modelos junto a él. Las herramientas y los servidores MCP que ayudan están en
   [Herramientas y servidores MCP](games-tools.md).
6. **Revisa antes de cada commit**: `npm run build` (o `npm run sign` si firmas) después de **cualquier** cambio en
   `game/` y `node sdk/validate.mjs .` sin problemas.
7. **Publica**: un repositorio público de GitHub, `version` más alta en cada actualización, y la lista de
   [antes de publicar](games-limits.md#review). Para salir en la tienda, [Aparecer en Kino](listed.md).

!!! tip "¿Con un asistente de IA?"
    El [servidor MCP del SDK](mcp.md) crea el juego, lo valida y lo instala en tu aparato (`kino_push`), y los servidores
    MCP de [Herramientas y servidores MCP](games-tools.md#mcp) dibujan sprites, arman niveles y buscan modelos 3D. Hay un
    prompt listo para copiar en [Crear un plugin con IA](ai.md#game-prompt).

## ¿Kino Juegos o una pantalla normal? { #or-screen }

Si lo tuyo es una lista, un formulario, un catálogo o un chat, una [pantalla](screens.md) (apiVersion 14) es mejor: la
dibuja Kino con su tema y su foco. Kino Juegos es para lo que se dibuja a 60 cuadros por segundo: acción, animación, 3D,
un motor portado. La comparación completa: [`screen.web` o la pantalla de siempre](games.md#web-or-screen).
