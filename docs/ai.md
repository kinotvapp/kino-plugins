# Crear un plugin con IA

Un asistente de programación con IA (Claude Code, Codex, Gemini CLI, Cursor, GitHub Copilot, Aider…)
puede escribirte un plugin de Kino si primero lee las reglas, **aunque tú no sepas programar**: tú
dices qué fuente quieres y pruebas el resultado en Kino; el asistente escribe el código, lo prueba con
el kit y te dice qué hacer en cada paso. Este sitio publica las reglas en los formatos que mejor leen
esas herramientas:

| Archivo | Qué es |
| --- | --- |
| [`AGENTS.md`](https://kinotvapp.github.io/kino-plugins/AGENTS.md) | Las instrucciones para el asistente: su rol, qué leer, el flujo de trabajo paso a paso, las reglas duras con sus números exactos, una lista de chequeo y los errores de siempre. También está en [el repositorio](https://github.com/kinotvapp/kino-plugins/blob/main/AGENTS.md). |
| [`llms-full.txt`](https://kinotvapp.github.io/kino-plugins/llms-full.txt) | Toda esta guía en un solo archivo de texto (en inglés), más `AGENTS.md`, `contract.json` y `kino.d.ts`. Se genera con el sitio, así que siempre es la misma versión de estas páginas. |
| [`llms.txt`](https://kinotvapp.github.io/kino-plugins/llms.txt) | El índice corto, en el formato [llms.txt](https://llmstxt.org/). |

!!! tip "¿Tu asistente usa MCP? Dale el kit como herramientas"
    Claude Code, Claude Desktop, Cursor, VS Code y cualquier cliente MCP pueden usar el **servidor MCP del kit**
    (`sdk/mcp/server.mjs`, sin dependencias): 9 herramientas para buscar y leer esta documentación, consultar el contrato,
    crear, validar, ejecutar y firmar un plugin, e instalarlo en tu aparato (`kino_push`), 3 recursos (`AGENTS.md`, `contract.json`, `kino.d.ts`) y 4 prompts
    (`new-plugin`, `debug-plugin`, `upgrade-api-version`, `new-game`). Con él no tienes que pegar este prompt: pídele «crea un plugin de
    Kino para …». Cómo instalarlo: [Servidor MCP del SDK](mcp.md).

!!! tip "Pruébalo en tu teléfono o tu TV mientras lo escribe"
    Con Kino 1.1.0 o posterior, enciende **Ajustes ▸ Ajustes de todos los perfiles ▸ Plugins ▸ Modo desarrollador de
    plugins** y la depuración por adb, y el asistente puede instalarlo con la herramienta `kino_push` (un empuje) o tú ejecutas `node sdk/dev.mjs push --watch`: el plugin se instala en el aparato y
    se recarga cada vez que cambia. Mira [Modo desarrollador de plugins](dev-mode.md).

!!! tip "¿Quieres usar un scraper de Nuvio?"
    Para **agregar** scrapers a Kino no necesitas este prompt: Kino instala directamente los scrapers de un repositorio de Nuvio,
    convirtiéndolos en el dispositivo. Mira [Scrapers de Nuvio](nuvio.md).

!!! tip "¿Quieres un plugin que busque sus enlaces en los scrapers de Nuvio?"
    Eso sí es un plugin tuyo, y el asistente lo escribe bien si lee la página [Plugins que usan scrapers de Nuvio](nuvio-plugins.md)
    (`kino.nuvio`, Kino 0.9.71). Usa [el prompt corto de Nuvio](#nuvio-prompt) o, en el prompt de abajo, rellena la línea «Scrapers de Nuvio».

!!! tip "¿Quieres usar un addon de Stremio?"
    Tampoco necesitas este prompt. En Ajustes ▸ Plugins, «Agregar plugin», elige **Stremio** y pega la dirección del
    `manifest.json` del addon: Kino lo lee y genera, en el dispositivo, un plugin que habla con el servidor del addon.
    Mira [Addons de Stremio](stremio.md).

!!! tip "¿Quieres usar un plugin de CloudStream?"
    No necesitas este prompt (Kino 0.9.54). En «Agregar plugin», pega la dirección de un repositorio de CloudStream, o su
    código corto, y Kino convierte los plugins que la persona elija. **Algo importante: necesita una app auxiliar.** El
    código de CloudStream nunca corre dentro de Kino; corre en una pequeña app aparte, el **complemento de CloudStream**
    (un APK adicional). La primera vez, Kino ofrece instalarlo («Instalar complemento»): lo descarga de los mismos
    servidores que sus propias actualizaciones, comprueba que es la copia de Kino (paquete, versión, sha256 y firma) y
    Android pide permiso para instalarlo. El complemento no tiene permiso de internet: toda petición pasa por Kino. Mientras
    no esté instalado, esos plugins dicen «Necesitas el complemento de CloudStream» con un botón para instalarlo. Mira
    [Plugins de CloudStream](cloudstream.md) y [el complemento](cloudstream.md#complement).

!!! tip "¿Quieres un plugin que use los datos de otro plugin, o que ofrezca los suyos a otros plugins?"
    Desde Kino 0.9.81 los plugins pueden usarse entre sí a través de Kino: uno abre **puertas** y otro les pregunta (una
    trivia de cine que saca sus películas del plugin TMDB, por ejemplo). Un asistente lo hace bien si lee
    [Protocolo entre plugins](protocol.md). Usa [el prompt corto del protocolo](#protocol-prompt).

!!! tip "¿Quieres hacer un juego de Kino Juegos?"
    Desde Kino 1.1.0 un plugin puede traer su propio juego: una página HTML local que Kino abre a pantalla completa y sin
    internet, en la TV y en el celular. Un asistente lo hace bien si lee [Kino Juegos](games-start.md) y la sección «Kino
    Games» de `AGENTS.md`. Usa [el prompt corto de un juego](#game-prompt), y dale los servidores MCP de
    [Herramientas y servidores MCP](games-tools.md#mcp) para que dibuje los sprites, arme los niveles y busque modelos 3D.

## Antes de empezar { #before }

Necesitas cinco cosas. Todas son gratis salvo, a veces, el asistente.

1. **Una cuenta de GitHub** ([github.com/signup](https://github.com/signup)). Tu plugin vive en un
   repositorio público de GitHub; de ahí lo instala Kino.
2. **Node.js 18 o más nuevo** ([nodejs.org](https://nodejs.org/), la versión "LTS"). Es lo que corre
   el kit de pruebas. Para comprobarlo, en una terminal: `node --version` tiene que responder `v18`
   o un número mayor.
3. **Git** ([git-scm.com](https://git-scm.com/downloads)), para bajar y subir el repositorio. Opcional
   pero útil: [GitHub CLI](https://cli.github.com/) (`gh`), con el que el asistente puede crear el
   repositorio y ponerle el topic por ti (la primera vez, `gh auth login`).
4. **Un asistente que pueda usar la terminal**, es decir, que ejecute comandos y lea lo que
   responden:
    - en la terminal: Claude Code, Codex CLI, Gemini CLI, Aider;
    - en un editor: Cursor, o VS Code con GitHub Copilot en modo agente.

    **Cómo abrir una terminal:** en Windows, menú Inicio → escribe "Terminal" (o "PowerShell"); en
    Mac, Cmd + Espacio → escribe "Terminal"; en Linux, Ctrl + Alt + T. Crea una carpeta vacía, entra
    en ella y abre ahí el asistente.

    Un chat en el navegador, sin terminal, también sirve, pero ahí te toca a ti copiar cada comando,
    ejecutarlo y pegarle al chat lo que responda.
5. **Kino en un celular o un televisor**, para probar el plugin de verdad antes de compartirlo. Con Kino 1.1.0 o posterior y
   la depuración por adb, el [modo desarrollador](dev-mode.md) lo instala desde tu computador cada vez que guardas.

Y una cosa más: **el derecho a usar la fuente.** Un plugin solo puede llegar a lo que la persona
igual podría ver; no le pidas a un asistente que se salte un muro de pago, un login ajeno o un DRM.

## El prompt { #prompt }

Cópialo (el botón de copiar está arriba a la derecha del bloque), cambia lo que está entre `<<<` y
`>>>` y pégalo en tu asistente. Si no sabes qué poner en una línea, déjala como está: el asistente te
lo va a preguntar.

```text
Vas a escribir un plugin de Kino: un repositorio público de GitHub con kino-plugin.json y un
módulo ES de JavaScript (plugin.js) que la app Kino (video, TV en vivo, música y podcasts; en el
celular, la TV y el computador) ejecuta en un sandbox de QuickJS.

Puede que yo no sepa programar. Explícame cada paso en español sencillo, ejecuta tú los comandos
(antes dime cuál y para qué), pregúntame antes de cualquier cosa que no se pueda deshacer (borrar,
publicar, subir a GitHub) y, cuando algo lo tenga que hacer yo en GitHub o en Kino, dame los clics
exactos.

Antes de escribir nada:
1. Lee completo https://kinotvapp.github.io/kino-plugins/AGENTS.md y síguelo como tus instrucciones.
   Ahí están las reglas duras con sus números, qué apiVersion pide cada función y la lista de
   chequeo. Si este prompt y AGENTS.md no coinciden, gana AGENTS.md.
2. https://kinotvapp.github.io/kino-plugins/llms-full.txt es la guía completa (más contract.json y
   kino.d.ts), pero pesa cerca de 3 MB: no lo leas entero. Úsalo como referencia y busca en él solo
   lo de las funciones que mi plugin usa; si tienes el servidor MCP del kit, busca con
   kino_docs_search y kino_docs_read y consulta el contrato con kino_contract en vez de suponer.
   Si no puedes abrir URL, dímelo y te pego lo que haga falta.
4. Parte de una plantilla o de un andamio del kit, nunca de un archivo en blanco ni de un fork:
   kinotvapp/kino-plugin-archive si es simple, kinotvapp/kino-plugin-own-server si necesita ajustes,
   sesión, descargas o canales en vivo, kinotvapp/kino-plugin-archive-audio para música o podcasts,
   y node sdk/init.mjs --help para un plugin que usa o abre puertas de otros plugins, una tienda o
   un juego. Usa "Use this template" en GitHub.

Lo que quiero:
- Fuente: <<< el sitio o la API, p. ej. https://example.com >>>
- Contenido: <<< películas / series / anime / TV en vivo / música / podcasts / un catálogo que no reproduce nada; idioma y país >>>
- Acceso: <<< ninguno / el usuario y la contraseña de cada persona / una clave de API mía que no quiero publicar / la dirección de un servidor que escribe cada persona >>>
- Nombre en Kino y una descripción corta: <<< p. ej. "Mi fuente": "Películas de …, en español" >>>
- Plataformas: <<< todas / solo TV / solo celular / celular y computador >>>
- Extras (borra los que no quieras; si no sabes, déjalo y pregúntame): <<< descargas para ver sin conexión /
  su propia pantalla (qué muestra) / botón Compartir en Kino Social / tráiler en la página del título /
  un hueco en el reproductor (reloj, marcador, botón) / recordar dónde quedé (capítulo, página) /
  usar los datos de otro plugin o darle los míos / archivos de mi aparato / scrapers de Nuvio (owner/repo) /
  una app resolutora aparte / sincronizar Kino entre mis aparatos / una tienda de plugins /
  identidad, bóveda o avisos en la campanita / un tema para toda la app >>>
- ¿Cada reproducción cuesta algo en la fuente? <<< nada / cuenta una reproducción / gasta un cupo o una prueba >>>
- Firmar el plugin con mi propia clave: <<< sí / no >>>
- Mi usuario de GitHub: <<< p. ej. mi-usuario >>>

Las reglas que más rompen un plugin (el detalle está en AGENTS.md):
- Declara en "hosts" cada host: los de la API y los del video, subtítulos, audio, segmentos y
  redirecciones (*.x no cubre x). Usa "streamHosts", "liveStreamHosts" o "fetchHosts" en "any" solo
  cuando los hosts cambian de verdad.
- En kino-plugin.json, "entry": "plugin.js" e "icon": "icon.png", nunca con "./" al principio.
- No es Node ni un navegador: nada de fetch, setTimeout, Buffer, process, require ni import; usa
  kino.fetch, kino.sleep, kino.crypto y kino.storage. Nunca lances un error antes del primer await.
- Usa kino.fetch para encontrar el video; el navegador oculto solo si el embed arma la dirección con
  sus propios scripts. Nunca intentes saltarte un captcha, un muro de pago, un login ajeno ni un DRM.
- Errores para la persona con kino.error("auth_required" | "not_found" | "geo_blocked" |
  "rate_limited" | "unavailable"), con un userMessage corto y sin pedir plata ni datos.
- Nada secreto en el código ni en el repositorio: las contraseñas de cada persona en un ajuste
  "password"; una clave mía sellada con node sdk/seal.mjs y leída con kino.secret.
- El apiVersion más bajo que funcione. Lo nuevo (pantallas, protocolo, tráiler, plataformas...) va en
  "enhancements" para que el plugin siga instalándose en un Kino anterior.
- Lo aditivo (sin apiVersion nuevo) compruébalo antes de usarlo y conserva una alternativa: AGENTS.md dice qué versión
  de Kino pide cada cosa.
- Una pantalla propia usa los componentes de Kino, con una sola barra compacta (AppBar con
  mergeWithKinoBar: true y dense: true) y se prueba en celular y en TV.
- En pantallas, los colores, la cursiva y una fuente propia son del autor (apiVersion 44, Kino 1.2.0 o posterior, con
  caps "drawing" y "fonts" y un aspecto de reserva con roles); que se lea, el foco y la escala de letra son de Kino.
  Dibuja letreros, etiquetas, barras y degradados con propiedades, no con imágenes pequeñas.
- Un plugin puede ser la IA de Kino (capacidad aiProvider, export aiAnswer, apiVersion 44, Kino 1.2.0, que aún no se ha
  publicado): si lo que pido es eso, responde con un request para que el texto llegue en vivo.
- Un plugin puede ofrecer secciones y portadas para el Inicio del teléfono (capacidad homeSections, export homeSection,
  apiVersion 44, Kino 1.2.0, sin publicar): márgenes propios, sin tu fuente, y un toque con go siempre que se pueda.
- Lo que lee la persona, en español de Bogotá con tuteo, nunca voseo; en inglés cuando kino.lang es
  "en-US". El contenido +18 lleva adult: true.
- Nada de "debug": true en un plugin publicado; "telemetry" solo si yo lo acepto.

Trabaja paso a paso: primero explora la fuente con peticiones reales, luego el manifiesto, luego
cada función. Después de cada paso corre `node sdk/validate.mjs .` y `node sdk/run.mjs . <función> …`
(con pantalla, también --device tv) y arregla todo lo que Kino descartaría. Graba fixtures con
--record y haz que `node --test test/` pase sin conexión. Si tengo Kino 1.1.0 o posterior con el
Modo desarrollador de plugins y adb, instálamelo con `node sdk/dev.mjs push --watch` (o kino_push)
para probarlo en mi aparato (https://kinotvapp.github.io/kino-plugins/dev-mode/).

Antes de entregármelo, recorre la lista de chequeo de la sección 5 de AGENTS.md y dime el resultado
de cada línea que aplique, como mínimo:
- `node sdk/validate.mjs .` sale con 0 y sin ningún ✗;
- "version" subida, apiVersion el más bajo que funciona, ningún host sin declarar;
- `node sdk/run.mjs` no imprime ninguna línea [dropped by Kino];
- si se firma: la firma se hizo DESPUÉS del último cambio y ningún .pem está en git;
- el repositorio es público, no es un fork, tiene el topic kino-plugin, y el manifiesto un "name" y
  una "description" en español.

Al final, llévame de la mano:
1. Publicarlo: el repositorio público con los archivos en la raíz, el topic kino-plugin y una
   descripción en GitHub (About → ⚙, o `gh repo edit USUARIO/REPO --add-topic kino-plugin`).
2. Instalarlo en Kino: en el celular, menú ☰ → Plugins → botón +; en el televisor, Ajustes →
   Plugins → Agregar. Escribir USUARIO/REPO → Agregar → leer la hoja → Instalar (y Configurar si
   pide datos).
3. Qué probar a mano en Kino y qué hacer si algo falla.
```

## Un ejemplo lleno { #example }

Así queda la parte "Lo que quiero" para una fuente pública y sencilla. Cópiala en lugar de la del
prompt si quieres ensayar el camino completo antes de hacer el tuyo:

```text
Lo que quiero:
- Fuente: https://archive.org, solo la colección de cine negro (https://archive.org/details/Film_Noir)
- Contenido: películas; en inglés
- Acceso: ninguno
- Qué le pregunta Kino a la persona al configurarlo: nada
- Descargas para ver sin conexión: sí
- Nombre en Kino y una descripción corta: "Cine negro": "Películas clásicas de cine negro de archive.org, de dominio público. No pide cuenta."
- Mi usuario de GitHub: mi-usuario
```

## Prompt corto: un plugin con scrapers de Nuvio { #nuvio-prompt }

Si lo único que quieres es un plugin cuyo catálogo es tuyo y cuyos enlaces los buscan los scrapers de un
repositorio de Nuvio, este prompt es más corto (el asistente igual lee `AGENTS.md`):

```text
Vas a escribir un plugin de Kino que busca sus enlaces con los scrapers de un repositorio de Nuvio.

Puede que yo no sepa programar: explícame cada paso en español sencillo, ejecuta tú los comandos
(antes dime cuál y para qué) y pregúntame antes de cualquier cosa que no se pueda deshacer.

Lee, en este orden:
1. https://kinotvapp.github.io/kino-plugins/AGENTS.md (tus instrucciones).
2. https://kinotvapp.github.io/kino-plugins/nuvio-plugins/ (kino.nuvio: el manifiesto, las cuatro
   llamadas, los límites y un ejemplo completo que debes seguir).
3. https://kinotvapp.github.io/kino-plugins/llms-full.txt (la guía completa, contract.json y kino.d.ts):
   pesa cerca de 3 MB, así que no lo leas entero; busca en él lo que necesites.

Lo que quiero:
- Repositorio de Nuvio: <<< owner/repo, o la dirección https de su manifest.json >>>
- Catálogo: <<< películas / series / anime; de dónde sale (p. ej. TMDB con kino.tmdb) >>>
- Qué scrapers preguntar primero: <<< p. ej. los que hablan español / los de anime solo para animación / lo decide el plugin >>>
- Nombre en Kino y una descripción corta: <<< p. ej. "Mi todo en uno": "Películas y series, enlaces de Nuvio" >>>
- Mi usuario de GitHub: <<< p. ej. mi-usuario >>>

Reglas: "apiVersion": 11, "nuvio" en "capabilities", "nuvioRepos" con ese repositorio, y
"streamHosts": "any". Llama a kino.nuvio solo dentro de tus funciones y detrás de
`typeof kino.nuvio === "object"`. Pregunta pocos scrapers a la vez (empieza con 4 a 6), baja
timeoutMs para que uno colgado no gaste los 75 s del resolve, y recuerda en kino.storage cuáles
funcionaron. Un scraper que falla es una entrada con ok: false, no un error. Devuelve un solo Stream
con la mejor copia y el resto en alternatives. Todo texto para la persona en español de Bogotá, con tuteo.

El kit de Node (el actual) conoce "nuvio": `node sdk/validate.mjs .` revisa nuvioRepos y `node sdk/run.mjs`
responde kino.nuvio desde una fixture que escribes tú (KINO_NUVIO_FIXTURE; ejemplo en
https://github.com/kinotvapp/kino-plugin-sdk/blob/main/fixtures/nuvio.json), así que pruébalo así. Si
validate dice `Unknown capability: "nuvio"`, mi copia del kit es vieja: dime que copie otra vez sdk/,
contract.json y kino.d.ts desde kinotvapp/kino-plugin-sdk (no quites la capacidad). Al terminar, dime cómo
probar los scrapers de verdad instalando el plugin en Kino 0.9.71 o más nuevo, con los clics exactos.
```


## Prompt corto: plugins que se usan entre sí { #protocol-prompt }

Para un plugin que **usa** la puerta de otro plugin (un consumidor) o que **abre** una para otros plugins (un proveedor).
El [protocolo entre plugins](protocol.md) llega con Kino 0.9.81: el plugin solo se instalará,
o solo abrirá su puerta, en Kino 0.9.81 o más nuevo. Llena la parte que te toca y borra la otra:

```text
Vas a escribir un plugin de Kino que usa el protocolo entre plugins (apiVersion 20, Kino 0.9.81):
plugins que se usan entre sí a través de Kino.

Puede que yo no sepa programar: explícame cada paso en español sencillo, ejecuta tú los comandos
(antes dime cuál y para qué) y pregúntame antes de cualquier cosa que no se pueda deshacer.

Lee, en este orden:
1. https://kinotvapp.github.io/kino-plugins/protocol-quick/ (el protocolo en una página: formas, una pantalla
   mínima, los comandos de prueba, las cinco trampas), y después https://kinotvapp.github.io/kino-plugins/AGENTS.md
   (tus instrucciones; su tabla de contenido al principio dice en qué línea empieza cada parte; la sección 4,
   "apiVersion 20: the plugin protocol", es la que más importa aquí).
2. https://kinotvapp.github.io/kino-plugins/protocol/ (provides, consumes, kino.plugins.call, los tipos,
   los siete códigos de error, los límites, los flujos, la puerta de instalación y el ejemplo de TMDB + Cine Trivia).
3. https://kinotvapp.github.io/kino-plugins/llms-full.txt (la guía completa, contract.json y kino.d.ts:
   la sección "protocol" de contract.json tiene cada número). Pesa cerca de 3 MB: no lo leas entero,
   busca en él lo que necesites.
Estudia los dos plugins de referencia antes de escribir nada: https://github.com/kinotvapp/kino-plugin-cine-trivia
(un consumidor) y https://github.com/kinotvapp/kino-plugin-tmdb (un proveedor, TMDB 1.3.0 y posteriores).

Lo que quiero:
- Papel: <<< consumidor (usa la puerta de otro plugin) / proveedor (abre una puerta para otros) / los dos >>>
- Si es consumidor: el repositorio del proveedor y su puerta: <<< p. ej. kinotvapp/kino-plugin-tmdb, puerta "movies" >>>
  y qué hace mi plugin con esos datos: <<< p. ej. un quiz de cine / una pantalla de "película al azar para hoy" >>>
- Si es proveedor: qué podrían pedirle otros plugins: <<< p. ej. "la letra de una canción por título y artista", "los partidos de hoy" >>>
  y de dónde salen esos datos: <<< p. ej. kino.tmdb / mi sitio https://example.org/api >>>
- ¿Mi plugin se debe seguir instalando en Kino anteriores? <<< sí (usa enhancements["20"]) / no (apiVersion 20) >>>
- Nombre en Kino y una descripción corta: <<< p. ej. "Cine Trivia": "Preguntas de cine con películas de TMDB" >>>
- Mi usuario de GitHub: <<< p. ej. mi-usuario >>>

Reglas:
- Kino es el único intermediario: nunca importes, consultes ni copies el otro plugin; un consumidor solo usa
  `await kino.plugins.call(alias, llamada, arg)` con una entrada de "consumes"; un proveedor solo responde con
  exportaciones que se llaman exactamente proto_<puerta>_<llamada>(arg) y proto_<puerta>_<flujo>(cursor) -> { items, cursor }.
- Nombres de puertas, llamadas, flujos y alias: letras y dígitos, empiezan con letra, máximo 32. Tipos solo del
  lenguaje cerrado (string, number, boolean, T?, T[], un tipo de la puerta, un objeto en línea).
- Consumidor: declara en "consumes" solo las llamadas y los flujos que usa, pon el mismo repositorio en "recommends",
  y mientras installed["owner/name"] no sea true dibuja SOLO una pantalla de instalación con un botón
  { go: { installPlugin: { repo: "owner/name" } } }; nunca instales nada tú. Cada kino.plugins.call va en
  try/catch y muestra un mensaje corto por código (provider_missing, not_declared, bad_input, bad_output,
  rate_limited, timeout, provider_failed); nada de reintentos en bucle ni de llamadas desde un trabajo en segundo
  plano. Los argumentos nunca llevan tokens, contraseñas ni nada privado: le llegan al proveedor.
- Proveedor: responde solo lo que la puerta declara, nada privado en las respuestas ni en los errores, nunca un
  secreto sellado; un "summary" corto que la persona entienda; una vez publicada, una puerta solo crece (llamadas
  nuevas, campos opcionales).
- Límites: 64 KB por petición y por respuesta, 10 s por llamada, 30 llamadas en cualquier ventana de 10 s por puerta,
  4 puertas por plugin, 16 llamadas y 8 flujos por puerta, 8 entradas en consumes, flujos consultados cada 30 s como mínimo.
- Todo texto para la persona en español (neutro, con tuteo, nunca voseo) y en inglés (text + textEn).
- Un consumidor solo de pantalla (apiVersion 20, un "consumes" no vacío, "capabilities" exactamente ["screen"])
  declara "hosts": [] (una Image no necesita declarar su host; sin host su propio kino.fetch se rechaza salvo que
  declare fetchHosts "any" o un ajuste url). Cualquier otra capacidad trae de vuelta "al menos un host": entonces pon
  solo los hosts reales a los que llega su kino.fetch. Nunca example.com ni uno inventado (validate avisa si es de
  relleno). Mira https://kinotvapp.github.io/kino-plugins/protocol/#consumer-hosts. Un plugin que solo provee
  (apiVersion 20, provides, sin capacidades ni ajustes) también puede tener "hosts": []; no existe un campo
  "providesOnly".
- Árboles de pantalla: un Scaffold cuyo appBar es { "type": "AppBar", ... }; SingleChildScrollView lleva
  "children" (una lista), nunca "child"; los botones son ElevatedButton/TextButton con labelText + labelTextEn y
  onPressed (FilledButton no existe). Copia la pantalla mínima de consumidor de la sección 4 de AGENTS.md.

Parte de la plantilla del kit, no de un archivo en blanco: `node sdk/init.mjs mi-plugin --kind provider` o
`node sdk/init.mjs mi-plugin --kind consumer --repo dueño/nombre --door <puerta> --call <llamada>` (`"hosts": []`)
(`node sdk/init.mjs --help`), cambia su `test/provider` de reemplazo por una copia del proveedor real, y después copia
junto a él `sdk/` sin `sdk/test/` y `contract.json` (`kino.d.ts` es opcional, solo para los tipos del editor). Pruébalo sin conexión antes que nada:
`node sdk/validate.mjs .` (ningún ✗, y lee cada línea !); para un proveedor
`node sdk/run.mjs . proto <puerta>.<llamada> '<json>'` y `node sdk/run.mjs . proto <puerta>.<flujo> ['<cursor>']`;
para un consumidor `node sdk/run.mjs --context '{"installed":{"dueño/nombre":true}}' --provider <carpeta del proveedor> . screen`
(también con false, con --lang en y con --device tv: ninguna línea "dropped" en stderr), el mismo --context y
--provider con `screenEvent <evento>`, y `screenEvent protocol <alias>.<flujo>` (con --cursor '<json>' para probar
ítems repetidos). El kit ignora "repo" (usa el primer proveedor que tenga la puerta): revísalo a mano. Si run.mjs
no conoce --provider ni proto, o init.mjs no conoce --kind, dime cómo conseguir un kit más nuevo en vez de darle
la vuelta. El kit no revisa la regla 18+, los secretos sellados en las respuestas ni las llamadas a sí mismo: al
terminar, dime cómo probarlo en Kino 0.9.81 o más nuevo con los dos plugins instalados, y después con el
proveedor apagado y quitado, con los clics exactos.
```

## Prompt corto: un juego de Kino Juegos { #game-prompt }

Para un juego que se juega dentro de Kino ([Kino Juegos](games-start.md), `screen.web`, apiVersion 41): el juego solo se
instalará en Kino 1.1.0 o más nuevo. Llena lo que va entre `<<< >>>`:

```text
Vas a hacer un juego de Kino Juegos: un plugin de Kino con screen.web (apiVersion 41, Kino 1.1.0),
una página HTML local que Kino abre a pantalla completa y sin internet, en la TV y en el celular.

Puede que yo no sepa programar: explícame cada paso en español sencillo, ejecuta tú los comandos
(antes dime cuál y para qué) y pregúntame antes de cualquier cosa que no se pueda deshacer.

Lee, en este orden:
1. https://kinotvapp.github.io/kino-plugins/AGENTS.md (tus instrucciones, sobre todo su sección "Kino Games").
2. https://kinotvapp.github.io/kino-plugins/games-start/ (lo que se puede y lo que no, y la ruta recomendada).
3. https://kinotvapp.github.io/kino-plugins/games/, https://kinotvapp.github.io/kino-plugins/games-canvas/ y
   https://kinotvapp.github.io/kino-plugins/games-limits/ (el manifiesto, el puente kino y el kit, los límites,
   las reglas de la página y el muro de red).
4. https://kinotvapp.github.io/kino-plugins/games-tools/ (cómo entran los sprites, los mapas y los modelos al kit).

Lo que quiero:
- El juego: <<< p. ej. un plataformas de pixel art donde una gata salta entre tejados >>>
- 2D o 3D: <<< 2D con el kit de juegos / 3D con three.js >>>
- Dónde se juega: <<< la TV con el control remoto / el celular con el dedo / los dos >>>
- El arte: <<< lo dibujas tú con el MCP de Piskel / te paso mis PNG / cuadrados de color por ahora >>>
- Con otras personas: <<< no / salas para comparar puntajes >>>
- Nombre en el menú de Kino (máximo 20 caracteres): <<< p. ej. "Gata en los tejados" >>>
- Mi usuario de GitHub: <<< p. ej. mi-usuario >>>

Reglas:
- Parte de la plantilla, nunca de un archivo en blanco: `node sdk/init.mjs mi-juego --kind game --id mi-juego
  --name "Mi juego"` (`--with rigid`, `--with raycast` o `--with rigid,raycast` si hacen falta; `--devices tv` o
  `--devices phone` si es para una sola plataforma), y copia junto a él sdk/ sin sdk/test/ y contract.json. Con el
  servidor MCP del kit es kino_create_plugin con kind "game".
- La página no tiene red: nada de fetch, XMLHttpRequest ni WebSocket a otro sitio, nada de CDN ni de scripts de
  otro host, nada de <iframe>, <frame>, <object>, <embed>, <link>, onclick="...", javascript: ni document.write.
  Cada biblioteca, sprite, sonido y fuente va copiado en game/. Lo que necesite internet lo hace plugin.js con sus
  hosts, y la página se lo pide con kino.script.
- "hosts": [] con "capabilities": ["screen"]; cualquier otra capacidad (una sala necesita "room") vuelve a pedir hosts.
- Usa el kit de juegos (loop, input, fitScreen, loadAssets, Sheet, loadTiled, menu...) y pasa cada texto visible por
  t({ es, en }).
- En la TV todo se juega con las flechas y OK; en el celular, con el dedo. Atrás es de Kino: pausa en kino.app.onPause.
- Guarda con kino.storage; nunca declares storageLarge.
- Topes: 200 archivos, 64 MB por archivo, 128 MB en total. Mapas de Tiled ortogonales en .tmj. Un .wasm, sin hilos.
- En una sala, el código lo escribe la persona en el diálogo de Kino: kino.room.join solo recibe { words }.
- Después de cada cambio en game/: `npm run build` y `node sdk/validate.mjs .` (ningún ✗, y lee cada !).
- Cada recurso de terceros con su licencia y su crédito en CREDITS.md.

Para verlo en mi aparato, dime cómo encender el Modo desarrollador de plugins
(https://kinotvapp.github.io/kino-plugins/dev-mode/#step-by-step); yo dejo corriendo `npm run push -- --watch`
en una terminal, y tú puedes hacer un empuje con kino_push. Al terminar, dime cómo publicarlo
(https://kinotvapp.github.io/kino-plugins/games-limits/#publish).
```

**Con los servidores MCP, sin pegar nada.** Si tu asistente tiene el [servidor MCP del kit](mcp.md), pídele «haz un juego
de Kino Juegos: …» y él crea la carpeta con `kino_create_plugin` (`kind: "game"`), la valida y la instala con
`kino_push`. El prompt **`new-game`** del servidor guía al asistente paso a paso, desde la idea hasta
`kino_push`: elígelo en la lista de prompts de tu cliente y dale la `idea` (y si quieres `genre` y `dimension`, `2D` o `3D`). Para el arte, agrega los servidores de
[Herramientas y servidores MCP](games-tools.md#mcp): Piskel MCP dibuja los sprites (`export_atlas`), TiledMCP o `tiled-mcp`
arman los niveles (`.tmj`), y los de three.js consultan la API y buscan modelos 3D (revisa la licencia de cada uno). El
flujo completo, paso a paso: [Un flujo con IA](games-tools.md#ai-workflow).

## Que Kino encuentre tu plugin { #listed }

Instalarlo escribiendo la dirección funciona desde el primer momento. Para que además salga solo en
Kino, en la pestaña "De la comunidad" de la pantalla de Plugins, el repositorio tiene que:

1. ser **público** y **no un fork** (créalo con "Use this template");
2. tener `kino-plugin.json` en la raíz, válido para `node sdk/validate.mjs .`, con un `name` y una
   `description` en español (es lo que muestra la tarjeta);
3. tener el topic **`kino-plugin`** (About → ⚙ → Topics) y, mejor, una descripción en GitHub;
4. en Kino 0.9.53 y anteriores, estar entre los 30 con más estrellas del topic.

Desde Kino 0.9.54 la app lee los resultados de a 100, en el orden que elige la persona ("Populares" o
"Recientes"), "Cargar más" lee los 100 siguientes y "Buscar en GitHub" encuentra un plugin por el
nombre y la descripción de su repositorio, así que también se encuentra un plugin sin estrellas. Cada
dispositivo busca de nuevo cada 12 horas, o al tocar "Actualizar". Los clics exactos y cómo
comprobarlo: [Aparecer en Kino](listed.md).

Con Kino 0.9.77 (apiVersion 15) la app ya no busca en GitHub por su cuenta: la pestaña
«De la comunidad» de la vista de la tienda (junto a «De Kino» e «Instalados») la llena Kino Plugins, cuyo índice diario se
construye con los repositorios que tienen el topic `kino-plugin`; las reglas de arriba siguen valiendo. Hay un plugin por `id`
en todas las tiendas y un ícono de recargar termina con un aviso («Se actualizaron N plugins» o «Tus plugins están al día»).

## Plugins firmados { #signed }

Si quieres que la gente sepa que cada actualización viene de ti, pide un [plugin firmado](signed.md)
(`"apiVersion": 5`, Kino 0.9.45+): creas una clave una vez, el asistente firma `plugin.js` con ella
después de cada cambio, y Kino comprueba la firma al instalar y en cada actualización. La clave
privada se queda en tu computador: **nunca** debe llegar a GitHub (`*.pem` en el `.gitignore`), y
conviene que hagas una copia de seguridad, porque si se pierde, todos los que instalaron el plugin
tienen que desinstalarlo y reinstalarlo. Es opcional: un plugin sin firma funciona igual.
[Lee la página completa](signed.md).

## Si algo falla { #troubleshooting }

Pégale al asistente **el texto completo** que salió en la terminal (no un resumen) y dile qué
esperabas. Algunos casos comunes:

| Lo que ves | Qué hacer |
| --- | --- |
| `node: command not found`, "node no se reconoce…" | Node no está instalado, o abriste la terminal antes de instalarlo: instálalo y abre una terminal nueva. |
| `✗ kino-plugin.json: …` | El manifiesto rompe una regla; el mensaje es el mismo que da Kino. Pídele al asistente que lo arregle según AGENTS.md. |
| `[dropped by Kino] …` | Kino descartaría esos resultados. Pregúntale qué regla de [el contrato](contract.md) rompen, en vez de aceptar un parche a ciegas. |
| `[host_not_allowed] …` | Un host que falta en `hosts`: que lo declare. |
| `El campo "entry" debe ser una ruta relativa a un archivo .js` (Kino) o `Quita el "./" del campo "entry"` (kit) | `"entry"` (o `"icon"`) empieza con `./`. Escribe `"plugin.js"`: Kino 0.9.45 y anteriores rechazan el `./` ([por qué](manifest.md#entry-dot-slash)). |
| `La firma del autor no es válida…` | El plugin está [firmado](signed.md) y `plugin.js` o `version` cambiaron después de firmar: corre otra vez `node sdk/seal.mjs --sign --repo owner/repo`. |
| `[timeout] …` | La fuente es lenta o hay demasiadas peticiones: que haga menos peticiones por llamada. |
| Funciona en el kit pero falla en Kino | El kit de Node es más permisivo que la app ([lo que no reproduce](test-locally.md#differences)): globales que faltan, un `throw` antes del primer `await` (en Kino 0.9.49 y anteriores), `kino.html.select`. Dale al asistente el mensaje exacto que muestra Kino (o una foto de la pantalla). |
| Kino dice "Configura … en Ajustes ▸ Plugins" | El plugin necesita datos: toca el botón Configurar del mensaje, o ve a Plugins → Instalados → tu plugin → Configurar. |
| No sale en "De la comunidad" | Revisa [Aparecer en Kino](listed.md). |

**Registros de Kino** (para quien tenga un computador conectado al celular con `adb`):
`adb logcat -s KinoPlugin` muestra lo que escribe el plugin con `kino.log`. Nunca pegues contraseñas
ni claves en el chat.

## Consejos { #tips }

- **Dale una terminal al asistente.** El kit solo ayuda si el asistente puede ejecutar
  `node sdk/validate.mjs .` y `node sdk/run.mjs …` y leer lo que imprimen.
- **Pruébalo en la app.** El kit de Node es más permisivo que Kino
  ([lo que no reproduce](test-locally.md#differences)): instala el plugin y revisa que busque, liste
  capítulos, reproduzca (y descargue, si lo declaraste) antes de compartirlo.
- **Pide las razones.** Cuando el kit reporte un ítem descartado, pregúntale al asistente qué regla de
  [el contrato](contract.md) rompió, en vez de aceptar un parche.
- **Sube la versión en cada cambio.** Kino solo instala una actualización si `version` es mayor
  ([Publicar](publish.md#updates)).
- **Ojo con los derechos.** Un plugin solo puede llegar a lo que la persona igual podría ver; no le
  pidas a un asistente que se salte un muro de pago, un login o un DRM.
