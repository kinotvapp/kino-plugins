# Servidor MCP del SDK: tu asistente de IA con el kit { #mcp }

!!! note "Nuevo en el kit con Kino 1.1.0"
    El servidor vive en `sdk/mcp/` del [kit del SDK](https://github.com/kinotvapp/kino-plugin-sdk). Se instala **desde un clon**:
    todavía no hay paquete de npm publicado.

Un servidor [MCP](https://modelcontextprotocol.io/) (Model Context Protocol) **sin dependencias** (stdio, Node 18 o más nuevo)
que le da a tu asistente de IA (Claude Code, Claude Desktop, Cursor, VS Code y cualquier cliente MCP) las herramientas del
kit: buscar y leer esta documentación, consultar el contrato, crear un plugin, validarlo, ejecutar sus funciones y firmarlo,
**sin que tú copies y pegues nada**. Es la forma más cómoda de [crear un plugin con IA](ai.md).

## Qué ofrece { #what }

### 9 herramientas { #tools }

| Herramienta | Qué hace | Argumentos |
| --- | --- | --- |
| `kino_docs_search` | Busca en esta documentación (el [`llms-full.txt`](https://kinotvapp.github.io/kino-plugins/llms-full.txt) del sitio, guardado un día) y devuelve las secciones que mejor coinciden, con su URL. | `query` (obligatorio), `limit` (1 a 20) |
| `kino_docs_read` | Lee una sección por su título o por su URL (la de una sección o la de una página entera). | `section` o `url` |
| `kino_contract` | El contrato (`contract.json`) del kit: sin `topic`, un resumen (el rango de `apiVersion`, las capacidades, los temas); con `topic`, ese bloque y las declaraciones de `kino.d.ts` que le corresponden (el tema `games`, o `screen.web`, devuelve los bloques de Kino Juegos: `manifest.screen.web` y `kinoWeb`). | `topic`, `folder` (usa el `sdk/` propio de ese plugin) |
| `kino_examples` | Lista los plugins de ejemplo del kit, o lee todos los archivos de uno. | `name` |
| `kino_create_plugin` | Crea un plugin nuevo con `init.mjs`, copia el kit dentro (`sdk/`, `contract.json`, `kino.d.ts`) sin sobrescribir nada, y lo valida. Con `kind: "game"` crea un juego de [Kino Juegos](games-start.md) (apiVersion 41; `with` acepta entonces `rigid` y `raycast`). | `folder` (obligatorio), `id`, `name`, `host`, `with`, `store`, `bundle`, `kind`… |
| `kino_validate` | Revisa un plugin como lo hace Kino (manifiesto, entrada, exports); opcionalmente ejecuta una función (`run`) con fixtures (`replay`) y ajustes (`config`). | `folder` (obligatorio), `run`, `args`, `config`, `replay`, `repo` |
| `kino_run` | Ejecuta una función del plugin en Node con la misma API `kino` que la app y muestra lo que Kino conservaría (cualquier comando de `run.mjs`: `search`, `home`, `browse`, `resolve`, `screen`, `job`, `proto`…). | `folder`, `fn` (obligatorios), `args`, `within`, `env` |
| `kino_sign` | Llave de autor, firma y secretos sellados: `keygen` crea la llave, `sign` firma la entrada del plugin para `owner/repo`, `seal` sella el secreto `name` para `owner/repo`. | `action` (obligatorio: `keygen`, `sign` o `seal`), `folder`, `key`, `repo`, `name`, `use`, `encoding` |
| `kino_push` | Instala el plugin en un teléfono o una TV con Kino por el [modo desarrollador](dev-mode.md#step-by-step): lo empaqueta, lo envía con adb y devuelve la salida del script, que termina con la línea de resultado de Kino. | `folder` (obligatorio), `device`, `package`, `play`, `dest` |

Las herramientas del kit (`kino_create_plugin`, `kino_validate`, `kino_run`, `kino_sign`) aceptan `timeoutMs` (120.000 por
defecto, 600.000 como máximo). `kino_validate` y `kino_run` usan los scripts del `sdk/` de la carpeta del plugin cuando la
tiene (igual que su `npm test`); `kino_sign` siempre usa el kit del propio servidor.

#### `kino_push`: probar el plugin en el aparato { #kino-push }

Hace **un solo empuje**, lo mismo que `node sdk/dev.mjs push` (la ruta la lee de `folder`, el kit de ese plugin).

- **Argumentos.** `folder` (obligatorio); `device` es el serial de `adb devices` cuando hay varios aparatos conectados;
  `package` es el applicationId de una versión de Kino distinta de la de por defecto (`com.arkiv.player.light`) y `play: true`
  apunta a la versión de Play Store (`app.kinoverse`), nunca los dos a la vez; `dest` es `app` (por defecto) o `download`.
- **Requisitos en el aparato.** Kino 1.1.0 o posterior, **Modo desarrollador de plugins** encendido, depuración por adb y adb
  en el `PATH` (o su ruta en la variable de entorno `ADB`). Los pasos están en el
  [paso a paso del modo desarrollador](dev-mode.md#step-by-step).
- **El primer empuje pide permiso en el aparato.** La herramienta devuelve `needs consent on the device`: acepta el aviso en
  el aparato y el asistente vuelve a empujar.
- **Resultado.** Termina con una sola línea de Kino: `installed`, `needs consent on the device`, `refused: <motivo>` o
  `devmode off`; si no se instaló, la respuesta es un error. Espera hasta 150 s.
- **Por qué no hay `--watch`.** Un proceso que no termina nunca no cabe en una llamada de herramienta, y `--build` y `--adb`
  ejecutan comandos arbitrarios, así que no se ofrecen. Para volver a empujar cada vez que guardas, corre
  `node sdk/dev.mjs push --watch` en una terminal dentro de la carpeta del plugin.

### 3 recursos { #resources }

| URI | Qué es |
| --- | --- |
| `kino://AGENTS.md` | Las reglas para asistentes de IA que escriben plugins de Kino (el [súper prompt](ai.md)). |
| `kino://contract.json` | El contrato de plugins del kit del servidor. |
| `kino://kino.d.ts` | Las declaraciones TypeScript de la API del runtime. |

### 4 prompts { #prompts }

| Prompt | Para qué | Argumentos |
| --- | --- | --- |
| `new-plugin` | Construir un plugin nuevo para un sitio, desde el esqueleto hasta validado y ejecutado. | `site` (obligatorio), `content` («movies and series», «live TV», «music» o «podcasts») |
| `debug-plugin` | Encontrar y arreglar por qué una función no devuelve nada o descarta entradas. | `folder`, `fn` (obligatorios) |
| `upgrade-api-version` | Llevar un plugin a un `apiVersion` más nuevo y aplicar lo que cambió (lee las [Novedades](changelog.md)). | `folder`, `target` (obligatorios) |
| `new-game` | Hacer un juego de [Kino Juegos](games-start.md), de la idea a probarlo en el aparato: lee la guía y el tema `games` del contrato, lo crea con `kino_create_plugin` (`kind: "game"`), usa los servidores MCP de arte si los tienes, y lo valida. | `idea` (obligatorio), `genre` (por ejemplo «platformer», «puzzle»), `dimension` (`2D`, por defecto, o `3D`) |

Cada prompt arma pasos numerados que nombran las herramientas de arriba, así que el asistente los sigue sin improvisar. `new-plugin`, `debug-plugin` y `new-game` terminan con un paso opcional: probar el plugin en el aparato con `kino_push`.

## Instalación (desde un clon) { #install }

```
git clone https://github.com/kinotvapp/kino-plugin-sdk
```

Reemplaza `/ruta/a` por la ruta de tu clon.

**Claude Code**

```
claude mcp add kino -- node /ruta/a/kino-plugin-sdk/sdk/mcp/server.mjs
```

Para pasar variables:

```
claude mcp add kino -e KINO_TMDB_KEY=… -- node /ruta/a/kino-plugin-sdk/sdk/mcp/server.mjs
```

**Claude Desktop y Cursor**

```json
{ "mcpServers": { "kino": { "command": "node", "args": ["/ruta/a/kino-plugin-sdk/sdk/mcp/server.mjs"] } } }
```

**VS Code (`.vscode/mcp.json`)**

```json
{ "servers": { "kino": { "type": "stdio", "command": "node", "args": ["/ruta/a/kino-plugin-sdk/sdk/mcp/server.mjs"] } } }
```

**La copia propia de un plugin.** Dentro de un plugin tuyo que ya trae `sdk/`, usa `node sdk/mcp/server.mjs` como comando.

**También como CLI:** `node sdk/mcp/cli.mjs mcp | init | validate | run | seal | push` (`mcp` sirve el servidor por stdio; los demás
pasan directo a los scripts del kit; `push` es `node sdk/dev.mjs push`, y acepta `--watch`).

## Secretos y llaves { #secrets }

!!! warning "Nunca le des un secreto al asistente"
    Los secretos van en el archivo **`.kino-secrets.json`** del plugin, que **escribes tú a mano**
    (`{ "<nombre>": "…" }`). `kino_sign` solo recibe el **nombre** del secreto y lee el valor de ese archivo; el servidor le
    dice al asistente que nunca te pida un valor ni lo escriba en una llamada.

- Tus llaves de autor viven en `~/.config/kino/` (por defecto `~/.config/kino/kino-author-key.pem`). `keygen` nunca sobrescribe
  una llave y solo devuelve su ruta y su huella; una llave dentro de un repositorio git se rechaza y el servidor nunca devuelve
  sus bytes.
- `KINO_TMDB_KEY` y `KINO_VAULT_SECRET` se ponen en el `env` de la configuración del cliente MCP, nunca en una llamada.
- `KINO_MCP_DOCS_FILE` apunta a un archivo local con la documentación (un `llms-full.txt` descargado) para trabajar sin conexión.

## Un ejemplo de conversación { #example }

> Crea un plugin de Kino para `https://example.com`, que tiene películas y series. Valídalo y prueba `search` y `resolve`.

El asistente lee `kino://AGENTS.md`, busca la guía con `kino_docs_search`, crea la carpeta con `kino_create_plugin`, escribe
`plugin.js` y `kino-plugin.json`, llama `kino_validate` y `kino_run` para cada export y corrige cada entrada descartada hasta
que no quede ninguna. Para probarlo en tu teléfono o tu TV, sigue con el [modo desarrollador](dev-mode.md):
`npm run push -- --watch` en una terminal, o pídele al asistente un empuje único con `kino_push`.

## Un juego de Kino Juegos { #games }

Para un juego, usa el prompt `new-game` (`idea`, y si quieres `genre` y `dimension`), o pídele al asistente que lo cree con
`kino_create_plugin` y `kind: "game"` (lo mismo que
`node sdk/init.mjs <carpeta> --kind game`; `with: ["rigid"]`, `["raycast"]` o los dos agregan los módulos opcionales del kit).
Deja corriendo `npm run push -- --watch` en una terminal dentro de la carpeta del juego: cada archivo que el asistente guarda
recarga el juego en tu TV o tu celular. Para el arte, los niveles y los modelos 3D, junta este servidor con los servidores MCP
de [Herramientas y servidores MCP](games-tools.md#mcp) (Piskel, Tiled, three.js); todo lo demás de los juegos está en
[Kino Juegos](games-start.md).
