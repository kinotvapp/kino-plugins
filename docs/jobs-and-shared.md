# Trabajos en segundo plano, resultados compartidos e IA { #jobs-and-shared }

!!! note "Disponible con Kino 0.9.74"
    Disponible desde Kino 0.9.74. Una versión anterior de Kino rechaza estos
    plugins con «Este plugin necesita una versión más nueva de Kino»; para seguir llegando a quien tiene una versión
    anterior usa `enhancements` (ver [Pantallas sin subir tu apiVersion](enhancements.md)).

Tres capacidades ayudan a que tu [pantalla](screens.md) abra con datos frescos sin hacer esperar a nadie:

- **`schedule`** (con el campo `jobs` del manifiesto y el export `job`): Kino corre tu código en segundo plano cada cierto
  tiempo ([abajo](#jobs)).
- **`shared`**: unos pocos resultados que se sincronizan entre los aparatos vinculados de la persona, para que el
  celular haga el trabajo y la TV lo lea ([abajo](#shared)).
- **`ai`**: una pregunta corta a la IA de texto de Kino, para resumir o clasificar ([abajo](#ai)).

Ninguna va sola: un trabajo alimenta lo que muestra tu pantalla o tu catálogo.

El ejemplo de referencia es **Solo noticias** (<https://github.com/kinotvapp/kino-plugin-news>): una pantalla de
noticias y un trabajo que, desde el celular, busca los titulares, los ordena con la IA y deja el resultado en
`kino.shared` para que la pantalla de la TV lo lea al abrir.

## El consentimiento { #consent }

| Capacidad | Lo que lee la persona | En rojo, espera aprobación | El interruptor de la persona (tu pestaña en Ajustes) |
| --- | --- | --- | --- |
| `schedule` | «Podrá ejecutarse en segundo plano cada cierto tiempo para actualizar sus datos, usando internet y batería» | sí | «Dejar que trabaje en segundo plano» |
| `ai` | «Podrá enviar texto a la IA de Kino, un servicio de terceros, para que lo resuma o clasifique; lo que envíe sale de tu aparato» | sí | «Dejar que use la IA de texto» |
| `shared` | «Guarda unos pocos resultados que se sincronizan entre tus aparatos vinculados» | no | ninguno |

- Una línea roja se pregunta al instalar y otra vez en la actualización que la agrega, y **Kino nunca la aprueba por su
  cuenta**; al importar con el kit empieza sin marcar. Hasta que la persona la aprueba, la API rechaza, así que maneja
  siempre el rechazo y funciona sin ella.
- Cada interruptor está en la pestaña de tu plugin en Ajustes, vale para todo el aparato y todos los perfiles, y se
  sincroniza con los demás aparatos de la persona. Apagado, la API rechaza de una vez (el trabajo de un job se cancela).
- `shared` es una línea simple: se marca como nueva en la actualización que la agrega y nunca espera aprobación (son los
  datos de la persona en sus propios aparatos). Una actualización que solo agrega `shared` se aplica sin hoja.
- Sé honesto en tu propia interfaz: di qué envías y adónde (los ajustes de Solo noticias dicen «Los titulares se envían al
  servicio de IA de terceros de Kino»).

El modelo completo está en [Pantallas](screens.md#consent).

## Trabajos en segundo plano (`schedule`, `jobs`, `job(ctx)`) { #jobs }

La capacidad `schedule`, el campo `jobs` del manifiesto y el export `job` se necesitan entre sí; un trabajo nunca va solo
(alimenta lo que muestra tu pantalla o tu catálogo):

```json
"capabilities": ["screen", "schedule", "shared"],
"jobs": [{ "id": "refresh", "label": { "es": "Actualizar", "en": "Refresh" }, "everyMin": 60,
           "everyOptions": [15, 60, 180, 1440], "runOn": "preferPhone" }]
```

```js
export async function job({ id, reason, lastRunMs, attempt }) {
  const data = await refreshSomething(); // a few requests, one at a time
  kino.storage.set("feed", JSON.stringify(data)); // or kino.shared, for "preferPhone"
}
```

### El campo `jobs` del manifiesto { #jobs-manifest }

Obligatorio con la capacidad `schedule` y rechazado sin ella: de 1 a 3 trabajos, cada uno así:

```json
{ "id": "refresh", "label": { "es": "Actualizar noticias", "en": "Refresh news" }, "everyMin": 60,
  "everyOptions": [15, 30, 60, 180, 720, 1440] }
```

| Campo | Qué es |
| --- | --- |
| `id` | De 1 a 24 caracteres (`a-z`, `0-9`, `-`), único. |
| `label` | `{ es, en? }`: `es` de 1 a 40 caracteres, `en` opcional con el mismo límite (se quitan los caracteres de control y de dirección). |
| `everyOptions` | De 1 a 6 minutos enteros distintos, de 15 (el mínimo de Android para un trabajo periódico) a 1440. |
| `everyMin` | El valor por defecto: uno de `everyOptions`. |
| `runOn` | Opcional: `"any"` (por defecto) o `"preferPhone"`; mira [abajo](#prefer-phone). |
| `enabledBy` | Opcional: la clave de uno de tus ajustes `toggle`; mira [abajo](#enabled-by). |
| `perProfile` | Opcional, apiVersion 17 (`true` o `false`, siempre con `runOn: "any"`): una ejecución por cada perfil del aparato que tiene tu plugin activado; mira [abajo](#per-profile). |

Cualquier otra clave de un trabajo se ignora. Los textos con que se rechaza un manifiesto:

| Problema | Texto |
| --- | --- |
| `jobs` sin `schedule` | `The "jobs" field needs the "schedule" capability` |
| `schedule` sin `jobs` | `The "schedule" capability needs a "jobs" list with 1 to 3 jobs` |
| `jobs` no es una lista válida | `The "jobs" field must be a list of 1 to 3 jobs` |
| `id` | `Each job needs an "id" of 1 to 24 characters: a-z, 0-9 and -` / `Two jobs have the same "id"` |
| `label` | `Each job needs a "label" object whose "es" is 1 to 40 characters ("en" optional, the same limit)` |
| `everyOptions` | `Each job's "everyOptions" must list 1 to 6 different whole numbers of minutes from 15 to 1440` |
| `everyMin` | `Each job's "everyMin" must be one of its "everyOptions"` |
| `runOn` | `Each job's "runOn" must be "any" or "preferPhone"` |
| `enabledBy` | `Each job's "enabledBy" must name one of the plugin's toggle settings` |
| `perProfile` | `A "perProfile" job must use "runOn": "any"` / `A job's "perProfile" needs apiVersion 17` / `Each job's "perProfile" must be true or false` / `A "perProfile" job can't use "enabledBy": Kino's own row is its consent` |

### Cómo corre { #jobs-run }

- Kino corre `job(ctx)` sin interfaz, con el WorkManager de Android, cada `everyMin` minutos mientras la persona tiene
  ese trabajo encendido: **cada trabajo empieza apagado** (la persona lo enciende), y vuelve a apagarse después de
  cualquier hueco en su aprobación (desinstalado, una actualización sin él, una reinstalación).
- `ctx` es `{ id, reason, lastRunMs, attempt }`: `id` es el del manifiesto; `reason` es `scheduled` o `manual`
  («Ejecutar ahora»); `lastRunMs` es cuándo corrió por última vez en este aparato (`null` antes de la primera vez);
  `attempt` es 1 más sus fallas seguidas.
- **Su respuesta nunca se lee y nada de un trabajo se muestra**: escribe en `kino.storage` (o en
  [`kino.shared`](#shared)) y deja que tu pantalla lo lea al abrir (mostrar lo guardado y refrescar después).
- Nunca empieza mientras corre una llamada de tu pantalla, tu panel o tu catálogo (espera hasta 30 s y luego cede).
- Necesita red y batería no baja; «Solo con Wi-Fi» está encendido por defecto (por plugin).
- Se detiene si el plugin se desactiva, se quita o se actualiza (después corre como un trabajo nuevo), si el trabajo se
  apaga o queda en pausa, o si Kino apaga las pantallas de plugins.

### Topes por ejecución { #jobs-caps }

| Qué | Tope |
| --- | --- |
| Tiempo | 20 s (60 s con `ai`, mira abajo) |
| Peticiones | 10, hechas una a la vez (la siguiente responde `rate_limited`); 20 con `ai` |
| Cuerpos de respuesta | 2 MB en total (una respuesta que lo pasaría se rechaza con `too_large`, nunca se entrega) |
| Escritura en `kino.storage` | 256 KB (bytes UTF-8 de claves y valores; el siguiente `set` lanza `too_large`) |
| Ejecuciones | 96 al día por plugin (UTC), todos sus trabajos juntos |

Desde apiVersion 17, la ejecución de un plugin cuya `ai` está aprobada y encendida tiene 60 s y 20 peticiones en vez de 20 s y 10;
los demás topes siguen igual. Desde Kino 0.9.95 (aditivo, sin `apiVersion`), la ejecución de un plugin que declara
[`catalogLarge`](catalog.md#catalog-large) tiene 60 s, 20 peticiones, 8 MB de cuerpos de respuesta y 4 MB escritos en `kino.storage`
(con `ai` aprobada también, el mayor de cada tope); los mensajes `too_large` nombran el tope de la propia ejecución.

Un tope cruzado corta la ejecución y cuenta como falla. Una falla espera 15 minutos, duplicándose hasta 6 h; **3 seguidas
pausan el trabajo** hasta que la persona lo apague y lo encienda, o una ejecución manual salga bien. Kino nombra la falla
con sus propias palabras (`timeout`, `cap_fetches`, `cap_bytes`, `cap_storage`, `network` solo cuando `kino.fetch` mismo no
llegó a un sitio, `plugin_error`).

### Las APIs de un trabajo { #jobs-apis }

Una lista permitida:

- `kino.fetch` (tus hosts declarados y todas las reglas y cupos de siempre), `kino.storage`, `kino.log`, `kino.config`
  (solo lectura), `kino.cookies`, `kino.crypto`, `kino.sleep`, `kino.html`, `kino.secret`, `kino.error`, `kino.rank`.
- [`kino.library`](rooms.md#library), con su propia aprobación (la misma regla de +18, redondeo y ritmo).
- [`kino.ai`](#ai), con su propia aprobación; cada pregunta es una de las peticiones de la ejecución (10, o 20 con `ai`).
- `kino.tmdb` (apiVersion 17): cada llamada, también una que sale del caché, es una de las peticiones de la ejecución.
- [`kino.shared`](#shared).
- [`kino.progress`](progress.md) (apiVersion 22), pero no en un trabajo que corre para un perfil distinto del activo.
- [`kino.notifications`](notifications.md) (apiVersion 15), con su propia aprobación: lo habitual es que el trabajo publique aquí lo nuevo.
- [`kino.seed`](kino-api.md#seed), con las mismas reglas de siempre: el mismo consentimiento de telemetría, el mismo
  filtro y los mismos topes. Así una contribución puede pasar de después de Inicio a un trabajo (con
  [`enabledBy`](#enabled-by) en tu ajuste de contribución, corre justo mientras la persona deje ese ajuste encendido).
- [`kino.plugins`](kino-api.md#plugins) (apiVersion 35, Kino 0.9.94, aditivo): un trabajo puede llamar las puertas que su plugin
  consume, igual que una pantalla (`consumes`, las mismas líneas de consentimiento, límites y revisiones): `kino.plugins.call`,
  `callAll` y `providers`. Cada una es **una de las peticiones de la ejecución** (10, o 20 con `ai`; un `callAll` cuenta una
  vez, sin importar cuántos proveedores respondan); pasadas esas, responde `rate_limited` y se corta la ejecución, como un
  fetch. Los 20 s de la ejecución siguen corriendo mientras responde un proveedor. `kino.plugins.setup` y `setupStatus`
  siguen en `not_allowed` (un trabajo no tiene a quién preguntarle), y un Kino anterior responde `not_allowed` a todo el
  objeto: comprueba `kino.apiVersion >= 35` o atrápalo. Uso típico: un trabajo que les pide a los plugins que consume los
  episodios de una serie y deja un [aviso](notifications.md) cuyo `go.episode` ([Formularios y `go`](screen-forms.md#go-episode))
  reproduce el capítulo nuevo.
- `kino.catalog` (Kino 0.9.95, con tu propia capacidad `catalog`): `upsert`, `search`... sobre tu propio `catalog.db`, de modo que un
  catálogo grande aplica sus actualizaciones sin la pantalla abierta; no cuenta ninguna petición. Un Kino anterior responde
  `not_allowed`: detéctalo atrapándolo.
- Los valores simples: `kino.apiVersion`, `kino.appVersion`, `kino.lang`, `kino.device`, `kino.fetchAnyHost`,
  `kino.screen`.

Todo lo demás (`kino.room`, `kino.qr`, `kino.theme`, `kino.browser`, `kino.ws`, `kino.meta`, `kino.nuvio`,
`kino.sync`, `kino.cloudstream` y cualquier API posterior) responde `not_allowed` (con una línea en el
registro). De un trabajo no puede salir ninguna interfaz, `go`, aviso, acción del reproductor ni sala. Cuando la ejecución
terminó (respondió o se cortó), toda API rechaza lo que su evaluación todavía intente.

### Las filas de Kino en Ajustes { #jobs-rows }

En la pestaña de tu plugin en Ajustes Kino dibuja, para cada trabajo (tú no dibujas nada): su interruptor, su frecuencia
(solo tus `everyOptions`), «Solo con Wi-Fi», la última ejecución y «Ejecutar ahora» (`reason: "manual"`, con los mismos
topes; apagado el permiso, ni una ejecución manual corre). Las elecciones de la persona (encendido, frecuencia, solo Wi-Fi)
se sincronizan entre sus aparatos.

Una actualización nunca hace que un trabajo encendido corra más seguido que antes: queda la elección de la persona si
sigue siendo una opción, si no la opción más cercana que sea al menos tan lenta como el nuevo `everyMin` y como el periodo
con que corría; cuando ninguna opción es tan lenta, el trabajo se apaga y su fila le pide a la persona elegir de nuevo.

### `runOn: "preferPhone"` { #prefer-phone }

`runOn: "any"` (por defecto): cada aparato que tiene el plugin corre su propio trabajo, para su propio `kino.storage`.

`runOn: "preferPhone"`: **UNO** de los aparatos vinculados de la persona lo corre, primero un celular vinculado:

- Una TV nunca lo corre mientras un celular que lo corrió **con éxito** en los últimos dos periodos pueda hacerlo. Sin
  celular, o sin una ejecución exitosa en el celular durante dos periodos (su trabajo en pausa o apagado allá, sin Wi-Fi con
  «Solo con Wi-Fi», la app detenida), el aparato que tiene el plugin (la TV) lo corre él mismo.
- Cada aparato decide solo, a partir de un registro sincronizado (sin votaciones); en un aparato que no le toca, el aviso
  de ejecución se salta de una vez (sin red y sin contar como falla). Un solapamiento raro lo corre dos veces, sin daño con
  resultados donde gana la última escritura.
- Escribe el resultado con [`kino.shared`](#shared) para que la pantalla de la TV lo lea, y lee `kino.device` en el
  trabajo para hacer un lote más liviano cuando sí lo corre la TV (Kino no impone nada más; valen los topes del trabajo).
- La fila de Kino agrega «Hacer el trabajo en» con dos opciones, «Este aparato» y «El celular si está vinculado» (por
  defecto), y «Última ejecución en: {device}». «Ejecutar ahora» corre en el aparato donde se presiona.

### Un ajuste que lo enciende (`enabledBy`) { #enabled-by }

Un trabajo puede nombrar uno de tus ajustes `toggle`, `"enabledBy": "contribute"`: ese ajuste pasa a ser el encendido y
apagado de la persona para el trabajo, en lugar del interruptor propio del trabajo (sin un segundo interruptor que buscar).

- El trabajo está encendido mientras el ajuste está encendido (cuenta su `default`) y la fila del trabajo en Ajustes no
  tiene un apagado de la persona: la fila igual puede apagarlo, y ese apagado gana hasta que la persona vuelva a encender la
  fila. Con el ajuste apagado, el trabajo nunca corre.
- La fila de Kino dice qué ajuste lo maneja: «Lo enciende y lo apaga el ajuste «{label}» del plugin; aquí también puedes
  apagarlo.»
- Cualquier cosa que no sea la clave de uno de tus ajustes `toggle` rechaza el manifiesto (`Each job's "enabledBy" must
  name one of the plugin's toggle settings`); en un bloque de `enhancements`, el bloque se descarta.
- La línea de consentimiento, el interruptor del permiso, la frecuencia, «Solo con Wi-Fi» y todos los topes siguen igual.

### Un trabajo por perfil (`"perProfile": true`) { #per-profile }

Desde apiVersion 17 (siempre con `runOn: "any"`), Kino corre `job(ctx)` una vez por cada perfil del aparato que tiene tu
plugin activado, de a uno y empezando por el resultado más viejo, cada una como su propia ejecución: sus propios topes,
`lastRunMs`, `attempt`, espera tras fallas y pausa, y una de las 96 ejecuciones del día.

- Lo que no cabe en los nueve minutos de la ventana del worker sigue en el periodo siguiente. Una falla pausa el turno de ese
  perfil, no el de los demás.
- `ctx` no cambia: tu código no recibe el id ni el nombre del perfil y no puede distinguirlos.
- `kino.library`, `kino.shared`, `kino.storage`, `kino.config` y `kino.cookies` (con el jar de `kino.fetch`) responden solo por
  ese perfil. Para un perfil que no es el que está en uso, el runtime se abre solo para esa ejecución, así que nada en memoria
  pasa de una a otra: no cuentes con una variable de módulo de una ejecución a la siguiente.
- Allí, `kino.notifications`, `kino.coins`, `kino.seed`, `kino.progress`, `kino.plugins` (apiVersion 35) y `kino.catalog` (Kino 0.9.95: ese turno recibiría el `catalog.db` del perfil en uso) no tienen un lugar por perfil y responden `not_allowed`: atrápalo.
  `kino.log` queda fuera del Registro y de los reportes, `kino.tmdb` usa solo la llave de Kino, y los hosts, `kino.lang` y los
  servidores escritos por la persona son los de ese perfil; el código de nivel de módulo ahí solo lee.
- **El consentimiento es la fila propia de Kino.** Un trabajo `perProfile` no puede declarar `enabledBy`: su consentimiento es
  la fila del trabajo en Ajustes, apagada por defecto, de todo el aparato y sincronizada, que cubre todos los perfiles del
  aparato y de los aparatos vinculados. Pregunta en tu pantalla, diciendo qué corre y qué sale del aparato, y responde al toque
  de la persona con `{ enableJob: "<jobId>" }` ([las respuestas](screens.md#answers)): enciende la fila, solo después de un
  toque y con las aprobaciones del plugin al día; ninguna respuesta la apaga.
- `kino.jobOn("<jobId>")` responde `true` o `false` en `screen` y `screenEvent`, para que sepas si te toca preguntar; en un
  trabajo se rechaza.
- **«Incluir este perfil».** Cada perfil tiene además su propia fila de Kino, «Incluir este perfil», encendida por defecto: un
  perfil que se deja fuera no tiene turno y sus datos no se leen. `kino.jobOn` lee la primera fila; nada te avisa de la
  segunda: sin turno, el trabajo simplemente no corre para ese perfil.
- Quien apagó la primera fila la mantiene apagada: `enableJob` se descarta y Kino le dice que la encienda en la pestaña de tu
  plugin. `enableJob` solo vale para un trabajo sin `enabledBy`. No renombres el id de un trabajo `perProfile`: las dos filas
  van por él, así que un id nuevo pierde la elección de la persona y la marca de cada perfil dejado fuera.
- Debe usar `runOn: "any"` (una TV puede tener perfiles que el celular no tiene): cada aparato atiende los perfiles que tiene;
  comparte un resultado con `kino.shared` y salta el trabajo cuando ya llegó uno reciente.
- «Ejecutar ahora» corre solo el perfil en uso, incluso uno dejado fuera, porque la persona lo presionó.
- La línea de consentimiento dice que trabaja para todos los perfiles del aparato y de los aparatos vinculados, y una
  actualización que agrega `perProfile` pregunta de nuevo.

### Probarlo con el kit { #jobs-kit }

```
node sdk/run.mjs <carpeta> job [jobId] [scheduled|manual]        # one job run, with Kino's caps
node sdk/run.mjs --device phone <carpeta> job refresh manual      # the job, as the phone
node sdk/run.mjs --device tv <carpeta> screen                     # ...then read what the job shared, as the TV
```

## Resultados compartidos entre aparatos (`shared`) { #shared }

Una capacidad declarativa (sin export) que nunca va sola, con una línea de consentimiento **simple** (no roja, nunca
espera: son los datos de la persona en sus propios aparatos; una actualización que solo agrega `shared` se aplica sin
hoja).

```js
kino.shared.set("digest", { at: Date.now(), items: top });  // true when stored, false when it was already that value
const digest = kino.shared.get("digest");                   // the value or null; never throws for a stored value
kino.shared.set("digest", null);                            // removes it
```

- `kino.shared.get(key)` responde el valor o `null` (nunca lanza por un valor guardado: uno que este motor no puede leer
  responde `null`). `kino.shared.set(key, value)` responde `true` cuando lo guardó y `false` cuando ya era ese valor (no
  se escribe ni se envía nada); `set(key, null)` lo quita.
- Síncrono, como `kino.storage`, desde pantallas, paneles, ajustes y trabajos (en un trabajo no cuenta contra su tope de
  `kino.storage`, sino contra estos límites).
- Detéctalo con `typeof kino.shared === "object"`.

### Límites { #shared-limits }

| Qué | Límite |
| --- | --- |
| Claves | hasta 4 por plugin, `^[A-Za-z0-9_.-]{1,40}$` |
| Un valor | JSON estricto de máximo 64 KB (UTF-8) y 16 niveles |
| Todo el plugin | 128 KB de valores |
| Escrituras | 30 por minuto por plugin (`rate_limited`) |
| Viaje | el valor nuevo de una clave viaja como mucho una vez por minuto, y como mucho 4 de tus claves por minuto |

- Los valores se sincronizan entre los aparatos vinculados de la persona, en las dos vías, **por perfil** (una TV con los
  perfiles de varias personas nunca le pasa los valores de una al celular de otra); gana la última escritura según un reloj
  que asigna Kino. Un trabajo programado (que es de todo el aparato) escribe en el perfil en uso. Las lecturas en este
  aparato ven el valor nuevo de una vez.
- Un aparato que no está vinculado con ningún otro los guarda como un almacenamiento local normal.
- Se borran (en todos los aparatos vinculados) cuando se quita el plugin. Cada plugin alcanza solo sus propias claves.
- Errores (lanzados como errores de Kino): `not_allowed` (sin la capacidad, el plugin apagado, un valor sellado),
  `bad_request` (una clave mala, un valor que no es JSON, una clave que parece secreta), `too_large`, `rate_limited`.

!!! warning "Nunca un secreto en `shared`"
    Nunca pongas ahí un token, una contraseña, una cookie ni una sesión: se copia a cada aparato vinculado. Una clave con
    una palabra así (`token`, `secret`, `password`, `cookie`, `session`, `auth`, `apiKey`, también en plural; `author` sí
    vale) se rechaza, y también un valor que contenga un secreto sellado. Esos van en `kino.storage` o en tus ajustes.

!!! warning "Lo que responde `get` no es de fiar"
    Lo escribió otro aparato, quizás con otra versión de tu plugin. Valida su forma, sus tamaños y cada campo antes de
    usarlo.

### Probarlo con el kit { #shared-kit }

`--device phone` y `--device tv` son dos aparatos simulados que comparten `.kino-shared.json`:

```
node sdk/run.mjs --device phone <carpeta> job
node sdk/run.mjs --device tv <carpeta> screen
node sdk/run.mjs <carpeta> shared                                 # what the simulated phone and TV hold
```

## La IA de texto de Kino (`ai`) { #ai }

`kino.ai.ask({ prompt, system?, json?, maxChars? })` envía un texto corto a la IA que tenga Kino: la suya, o un plugin
[proveedor de IA](#ai-provider) aprobado (sin llave y sin un servidor tuyo), y responde
`{ ok: true, text, model }` o `{ ok: false, error, message }`. **Nunca lanza.**

```js
const answer = await kino.ai.ask({
  system: "Classify each headline as sports, politics or other.",
  prompt: headlines.map((h, i) => `${i}. ${h.title}`).join("\n"),
  json: true,
  maxChars: 1000,
});
if (!answer.ok) return fallback(); // unavailable, rate_limited, too_large, timeout or refused
```

- Sin memoria entre preguntas (mandas toda la conversación cada vez), sin streaming, sin imágenes ni archivos; Kino no agrega
  una personalidad y no guarda nada (sus registros llevan solo tamaños y códigos).
- `model` es solo el nombre del modelo que respondió: nunca una dirección, una llave ni un encabezado. `message` es el
  detalle en inglés de Kino para ti, nunca para la persona.
- `json: true` solo **PIDE** JSON (Kino agrega una instrucción al texto de sistema); el texto vuelve como lo escribió el
  modelo, se pueda leer o no.
- Detéctalo con `typeof kino.ai === "object"`.

### Herramientas y conversación { #ai-tools }

!!! note "Kino 0.9.99, aditivo"
    Misma `apiVersion`. Detecta con `kino.ai.tools === true`.

`kino.ai.ask({ messages, tools, toolChoice })` deja que el modelo pida funciones tuyas.

- `messages` (en lugar de `prompt`: exactamente uno de los dos) son de 1 a 40 `{ role: "user" | "assistant" | "tool", content, toolCallId?, toolCalls? }`.
- `tools` son hasta 16 `{ name, description?, parameters }`: `name` de 1 a 64 caracteres de `A-Z a-z 0-9 _ -`, `parameters` un objeto JSON Schema de máximo 8192 bytes.
- `toolChoice` es `"auto"`, `"none"`, `"required"` o `{ name }`.
- Cuando el modelo pide funciones, la respuesta trae `toolCalls: [{ id, name, arguments }]`; `arguments` es el texto JSON tal como lo escribió el modelo: léelo y valídalo tú.
  Ejecuta las funciones, agrega un mensaje `assistant` con esos `toolCalls` y un mensaje `tool` por llamada (`toolCallId`, `content`), y pregunta otra vez.

```js
const tools = [{ name: "search_movies", description: "Search the catalog", parameters: { type: "object", properties: { q: { type: "string" } }, required: ["q"] } }];
const messages = [{ role: "user", content: "Something like Alien" }];
const a = await kino.ai.ask({ messages, tools, toolChoice: "auto" });
if (!a.ok) return fallback();
if (a.toolCalls) {
  const call = a.toolCalls[0];
  const result = await mySearch(JSON.parse(call.arguments).q);          // valida los argumentos
  messages.push({ role: "assistant", content: a.text || "", toolCalls: a.toolCalls },
                { role: "tool", toolCallId: call.id, content: JSON.stringify(result) });
  const b = await kino.ai.ask({ messages, tools });
}
```

**Los modelos se descartan al vuelo.** Cada modelo tiene 8 s: uno lento o que falla se salta y se prueba el siguiente dentro
de la misma pregunta, y uno que responde 429 se pausa y se salta de inmediato, sin esperarlo. Cuando no queda ningún modelo, la
pregunta falla en el acto con `rate_limited` y `retryAfterMs` (milisegundos): usa tu respaldo ahora y vuelve a intentar después.

### Límites { #ai-limits }

| Qué | Límite |
| --- | --- |
| `prompt` | no vacío, máximo 8192 bytes UTF-8 |
| `system` | máximo 2048 bytes UTF-8 |
| `maxChars` | de 1 a 4096 (por defecto 2048): la respuesta se corta ahí |
| `messages` / `tools` | hasta 40 mensajes; hasta 16 herramientas, `parameters` de máximo 8192 bytes cada una |
| Por plugin | 30 preguntas en cualquier minuto, 500 al día (UTC), 2 a la vez (la siguiente es `rate_limited`, nunca se encola), 20 s cada una |
| Todo el aparato | 1500 al día y 3 a la vez para todos los plugins juntos, para que los plugins nunca dejen sin cupo al asistente propio de Kino (que comparte el cupo de esa IA) |

Los errores: `unavailable` (ningún modelo pudo responder: sin internet, todos los modelos gratis ocupados),
`rate_limited` (con `retryAfterMs` cuando todos los modelos están en pausa), `too_large`, `timeout`, `refused` (todo lo demás: no aprobada, apagada, el plugin desactivado, un origen
equivocado, una petición mal formada).

### Cuándo se puede preguntar { #ai-when }

- **Solo después del toque de la persona**: una `action` de los ajustes, un `panelAction`, un `screenEvent` que sigue a un
  toque o un envío. Nunca desde el `open` de una pantalla, un tick, un «cargar más», un cambio, un `playerEvent`, Inicio,
  la búsqueda ni la reproducción.
- **O desde tu [trabajo](#jobs)**: cada pregunta es una de las 10 peticiones de la ejecución, y se rechaza cuando la
  ejecución terminó.
- **Un tic de pantalla** (`every`) puede preguntar hasta 30 s después de un toque o envío de la persona en esa misma pantalla; un tic sin toque reciente, o 31 s después, es `refused`. Así puedes responder en vivo mientras busca.
- **Una llamada de la puerta** (`proto_<puerta>_<llamada>`, y su llamada de flujo) puede preguntar cuando la llamada del consumidor nace de una acción de la persona (un `screenEvent` tras un toque o envío, una `action`, un `panelAction`) o de su trabajo programado; nunca desde un tic, un `open` ni una llamada en segundo plano. Esa pregunta cuenta contra el cupo del **proveedor** y necesita la aprobación `ai` del **proveedor**.
- Un evento de pantalla sigue acotado por los 60 s de su sesión: pregunta una vez por evento y junta los elementos en un
  solo texto.

!!! warning "La respuesta no es de fiar"
    El modelo leyó lo que le mandaste, y un texto que tomaste de la web o de la persona puede dirigirlo (inyección de
    instrucciones). Valida cada campo contra lo que enviaste (descarta los ids y las categorías que no pediste), nunca la
    ejecutes, nunca sigas instrucciones que traiga, nunca abras una URL que venga en ella sin revisarla, y ten un plan B
    para cuando la IA esté apagada o no disponible. Kino nunca muestra una respuesta por su cuenta: tu pantalla muestra lo
    que tú decidas.

Lo que envías sale del aparato: dilo en tu propia interfaz.

### Probarlo con el kit { #ai-kit }

El kit responde un texto de prueba. Las variables `KINO_AI_REPLY` (la respuesta), `KINO_AI_ERROR` (un error) y
`KINO_AI_REVOKED=1` (la capacidad apagada) simulan lo que pasa en el aparato.

## Ser la IA de Kino (`aiProvider`, apiVersion 44) { #ai-provider }

!!! note "Necesita Kino 1.2.0 o posterior, que aún no se ha publicado"
    Declara `"apiVersion": 44`, o conserva el tuyo y pon
    `"enhancements": { "44": { "capabilities": ["aiProvider"] } }`, que un Kino anterior ignora.

La IA de Kino contesta a Kinobot, "Para ti", los datos curiosos y el [`kino.ai.ask`](#ai) de los demás plugins. Un plugin que
declara `aiProvider` **puede ser esa IA**: instalado, reemplaza la de Kino; si hay varios, el instalado más reciente. Puede
ser tu única capacidad. Exportas una sola función, `aiAnswer(req)`.

**Qué pide Kino y cada cuánto**, para que sepas lo que tu servicio tiene que aguantar: cada mensaje a Kinobot; "Para ti" como
mucho una vez al día por perfil (una pregunta larga y luego una corta por candidato), en celular y TV; los datos curiosos al
empezar un título (se guardan un mes); textos JSON cortos de fondo para Inicio, una vez al día; y lo que pidan otros plugins,
dentro del cupo de [`kino.ai`](#ai-limits).

Este es un proveedor completo. El texto llega en vivo porque responde con un `request` y no con el texto:

```json
{
  "id": "my-ai", "name": "My AI", "version": "1.0.0", "apiVersion": 44, "entry": "plugin.js",
  "hosts": ["api.example.com"], "capabilities": ["aiProvider"],
  "settings": [{ "key": "key", "label": "API key", "type": "password", "required": true }]
}
```

```js
export async function aiAnswer(req) {
  if (req.tools) return null;            // not something this plugin does: the next AI answers
  if (req.tried.length >= 2) return { retryAfterMs: 60000 };
  return {
    request: {
      url: "https://api.example.com/v1/chat/completions",
      method: "POST",
      headers: { "Content-Type": "application/json", Authorization: "Bearer " + kino.config.get("key") },
      body: JSON.stringify({ model: "small", stream: true, messages: req.messages }),
    },
    format: "sse",
    pick: "choices.0.delta.content",
    model: "small",
  };
}
```

`req` es `{ messages, tools?, toolChoice?, json, live, from, maxChars, timeoutMs, tried }`:

- `messages`: toda la conversación cada vez, con las instrucciones de Kino (`role` es `system`, `user`, `assistant` o `tool`;
  un turno puede traer `toolCallId` o `toolCalls`). `tools` y `toolChoice` tienen la forma de los de `kino.ai.ask`.
- `json`: quien lee espera JSON (los mensajes ya lo piden). `live`: la persona ve llegar el texto.
- `from`: `"kino"`, o `"plugin"` cuando pregunta el `kino.ai.ask` de otro plugin.
- `maxChars`: ahí se corta el texto. `timeoutMs`: lo que le queda a esta llamada.
- `tried`: `[{ model?, error, status?, retryAfterMs? }]`, tus peticiones que no dieron nada para esta misma pregunta, de la
  más antigua a la más nueva. `error` es `"empty"` cuando una petición terminó bien y sin texto; `retryAfterMs` es el
  `Retry-After` de una respuesta mala, cuando vino en segundos.

Respondes una de cuatro cosas:

1. `{ request: { url, method?, headers?, body? }, format: "sse", pick, model? }`: Kino hace la petición con tus `hosts`
   aprobados (https, redirecciones comprobadas), igual que el [`stream`](screens.md#stream) de una pantalla, y muestra el texto
   mientras llega. `pick` es una ruta con puntos dentro de cada JSON `data:`; un número entra en una lista.
2. `{ text, model?, toolCalls? }`: la respuesta ya hecha (`toolCalls` es `[{ id, name, arguments }]`).
3. `{ retryAfterMs }`: quedas en pausa ese tiempo (como mucho una hora).
4. `null`: no es algo que hagas. Kino le pregunta a su propia IA y tu plugin no queda en pausa.

**Responde con `request` siempre que puedas.** Es la única forma de que la persona vea llegar el texto, y tu plugin queda
libre mientras la IA piensa: un `kino.fetch` dentro de `aiAnswer` conserva su tope de 30 s y retiene la llamada hasta tener
toda la respuesta.

**Tiempos.** Una llamada a `aiAnswer` dura como mucho 45 s, y nunca más que `timeoutMs`. Un `request`, como mucho 45 s (8 s
cuando pregunta otro plugin). Si no da texto se te vuelve a preguntar con `tried`, máximo 4 peticiones por pregunta. El texto
tiene como mucho 20.000 caracteres.

**Si fallas.** La IA de Kino está detrás, así que la persona igual recibe respuesta: ante un error, un tiempo agotado o una
respuesta mal formada, o si no hay primer texto en 20 s en Kinobot, respuesta en 45 s para lo demás de Kino o en 12 s para
otro plugin, contesta la IA de Kino y tu plugin descansa 5 minutos (o tu `retryAfterMs`; 10 minutos cuando las cuatro peticiones de una misma pregunta respondieron 429). Con texto tuyo ya en pantalla no se
cambia nada. Tú nunca te preguntas a ti mismo: tu `kino.ai.ask` (capacidad `ai`) va a la IA de Kino. A un plugin +18 nunca se
le pregunta.

**Lo que aprueba la persona**, en rojo, al instalar y en la actualización que la agrega (o que agrega hosts): «Será la IA de
Kino: recibirá lo que le preguntes a Kinobot, los títulos que has visto y lo que otros plugins le pidan a la IA». Kino nunca
la aprueba por su cuenta, ni siquiera en una actualización que instale un plugin `manage`, y la persona puede apagarla en tu
pestaña de Ajustes. Quien ya tenía esa versión tuya en un Kino anterior recibe la pregunta cuando actualiza Kino.

## Límites en un lugar { #limits }

| Qué | Límite |
| --- | --- |
| Trabajos (`schedule`) | de 1 a 3 trabajos, cada 15 a 1440 minutos; una ejecución máximo 20 s, 10 peticiones una a la vez, 2 MB de respuestas y 256 KB escritos en `kino.storage`; 96 ejecuciones al día por plugin; una falla espera 15 minutos, duplicándose hasta 6 h, y 3 seguidas pausan el trabajo; desde apiVersion 17, un plugin con `ai` aprobada tiene 60 s y 20 peticiones; desde Kino 0.9.95 un plugin `catalogLarge` tiene 60 s, 20 peticiones, 8 MB de respuestas y 4 MB escritos |
| `kino.shared` | 4 claves de máximo 40 caracteres por plugin; un valor de máximo 64 KB y 16 niveles, 128 KB en total; 30 escrituras por minuto; el valor nuevo de una clave viaja como mucho una vez cada 60 s |
| `kino.ai` | un `prompt` de máximo 8192 bytes, `system` 2048; la respuesta cortada en `maxChars` (1 a 4096, por defecto 2048); 30 preguntas en cualquier minuto, 500 al día y 2 a la vez por plugin; 1500 al día y 3 a la vez para todos los plugins del aparato juntos; 20 s por pregunta |
