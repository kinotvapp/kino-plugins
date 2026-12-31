# Protocolo entre plugins: plugins que se usan entre sí { #protocol }

!!! note "Disponible desde Kino 0.9.81"
    El protocolo entre plugins es el `apiVersion` 20 y llega con Kino 0.9.81. Todo Kino anterior rechaza un manifiesto con
    `"apiVersion": 20` («Este plugin necesita una versión más nueva de Kino»), pero un plugin que se queda en un `apiVersion`
    más bajo igual puede abrir sus puertas con [`enhancements["20"]`](#versions), que un Kino anterior ignora. Cada número de
    esta página está en `contract.json`, sección `protocol` ([Referencia](reference/index.md)).

Un plugin de Kino puede **apoyarse en otro plugin**. Un plugin, el **proveedor**, abre **puertas** con nombre en su
manifiesto: unas cuantas llamadas (pregunta y respuesta) y flujos (novedades que publica cada tanto), cada una con la forma
de lo que recibe y de lo que devuelve. Otro plugin, el **consumidor**, declara las puertas que usa y les pregunta con
`await kino.plugins.call(alias, llamada, arg)`. **Kino es el único intermediario**: los dos plugins nunca se ven, nunca
comparten memoria y nunca se llaman directamente. Kino encuentra al proveedor, revisa cada petición y cada respuesta contra
los tipos que declaró el proveedor, limita el ritmo y devuelve un código de error claro cuando falta algo.

Para qué existe: para que el trabajo hecho una vez lo reúsen todos. Un plugin que sabe hablar con un servicio (TMDB, un
catálogo de música, un feed de deportes) puede ofrecer ese conocimiento como una puerta, y otros plugins (un juego, un
widget, una pantalla de recomendaciones) lo usan sin copiar su código, sus hosts ni sus llaves.

La primera pareja real, el ejemplo de toda esta página:

| Plugin | Papel | Repositorio |
| --- | --- | --- |
| **TMDB** | Proveedor: abre la puerta `movies` (buscar una película por id, una al azar, buscar por texto y un flujo `trending`) | [kinotvapp/kino-plugin-tmdb](https://github.com/kinotvapp/kino-plugin-tmdb) (TMDB 1.3.0 y posteriores) |
| **Cine Trivia** | Consumidor: una trivia de cine de cinco preguntas que saca cada película de la puerta de TMDB | [kinotvapp/kino-plugin-cine-trivia](https://github.com/kinotvapp/kino-plugin-cine-trivia) |

!!! info "TMDB 1.3.0 y posteriores, Kino 0.9.81 o más nuevo"
    La puerta `movies` llega en TMDB 1.3.0 y posteriores. Va dentro de `enhancements["20"]`, así que TMDB conserva su
    `apiVersion` y se sigue instalando en los Kino anteriores, pero **solo Kino 0.9.81 o más nuevo abre la puerta**: en un
    Kino anterior, TMDB es el mismo plugin de catálogo de siempre y Cine Trivia (que declara `apiVersion` 20) no se instala.

## En un minuto { #summary }

- **Proveedor:** declara `provides` en `kino-plugin.json` y exporta una función por llamada, `proto_<puerta>_<llamada>(arg)`,
  y una por flujo, `proto_<puerta>_<flujo>(cursor)`.
- **Consumidor:** declara `consumes` (un alias, el `repo` del proveedor, la `door`, las llamadas y los flujos que usa) y además
  pone al proveedor en `recommends`, para poder ofrecer instalarlo.
- **La llamada:** `const movie = await kino.plugins.call("tmdb", "random", { fromYear: 1990 })`. Se resuelve con la respuesta
  del proveedor, ya revisada contra el tipo declarado, o se rechaza con un `Error` cuyo `code` es uno de siete.
- **Un flujo:** la pantalla del consumidor pone `state.protocol.<alias>.<flujo> = true`; Kino consulta al proveedor y entrega
  lo nuevo a `screenEvent` como el evento `protocol`.
- **Nada se instala solo.** Mientras falta el proveedor, el consumidor dibuja solo una pantalla de instalación con un botón
  [`go.installPlugin`](screen-forms.md#go-install-plugin). Kino abre su hoja de instalación de siempre; la persona decide.
- **Kino lo revisa todo:** las peticiones con rigor, las respuestas con holgura (los campos no declarados se descartan), 64 KB
  en cada sentido, 10 s por llamada, 30 llamadas en cualquier ventana de 10 s por puerta. El contenido 18+ nunca pasa a un
  plugin que no es 18+, y los secretos sellados no pasan nunca.
- **Compartir en Kino Social** es un consumidor de este protocolo: la puerta `wall` de Kino Social y su llamada `share`. Mira
  [Compartir](share.md).

## El modelo mental { #model }

Kino está en medio de cada intercambio. Ningún plugin sabe dónde vive el otro; solo conocen el nombre de una puerta y los
tipos escritos en el manifiesto del proveedor.

```mermaid
sequenceDiagram
    autonumber
    participant C as Cine Trivia (consumidor)
    participant K as Kino
    participant T as TMDB (proveedor)
    C->>K: kino.plugins.call("tmdb", "random", { fromYear: 1990 })
    Note over K: ¿alias en consumes? ¿llamada declarada?<br/>¿proveedor instalado y activo? ¿regla 18+?<br/>¿menos de 30 llamadas / 10 s a esta puerta?
    Note over K: argumento revisado contra "in" (estricto)
    K->>T: proto_movies_random({ fromYear: 1990 })
    T-->>K: { id, title, year, director, internalScore }
    Note over K: respuesta revisada contra "out" (holgada):<br/>se descarta internalScore, ningún secreto sellado
    K-->>C: { id, title, year, director }
```

| Quién | Hace | Nunca hace |
| --- | --- | --- |
| **El proveedor** | Declara sus puertas y sus tipos; responde cada llamada con JSON; decide en código qué comparte | Saber qué plugin preguntó antes de Kino 0.9.84 (desde ahí lo dice [`ctx.caller`](share.md#ctx-caller)); llegar al consumidor; mandar algo que no declaró (Kino lo descarta) |
| **El consumidor** | Declara lo que usa; llama con un argumento que cumple `in`; maneja los códigos de error; invita a la persona a instalar al proveedor | Llamar a una puerta que no declaró; instalar algo; leer el almacenamiento, los ajustes o los secretos del proveedor |
| **Kino** | Encuentra al proveedor por repositorio, valida en los dos sentidos, limita el ritmo y el tiempo, corre los flujos mientras hay una pantalla abierta, muestra la línea de consentimiento | Guardar algo del intercambio (no hay nada nuevo que sincronizar); preguntarle a la persona en cada llamada |
| **La persona** | Ve «Usa datos de TMDB (Movie records from TMDB)» en la hoja de instalación del consumidor; instala al proveedor con su propio toque | Recibir un plugin instalado sin tocar Instalar |

Una puerta no es una capacidad. Un proveedor conserva las capacidades del tipo de plugin que es (TMDB sigue siendo un
catálogo con `search`, `home`, `meta`...) y un consumidor conserva las suyas (Cine Trivia es un plugin con `screen`).
`provides` y `consumes` son dos bloques más del manifiesto, al lado de esas capacidades.

## Un ejemplo completo: TMDB y Cine Trivia { #example }

### El proveedor: TMDB abre la puerta `movies` { #example-provider }

TMDB es un plugin de catálogo que ya existe, con `apiVersion` 7. Para abrir su puerta **sin subir su `apiVersion`** (y
seguir instalándose en todos los Kino que ya soporta) pone `provides` dentro de `enhancements["20"]`. Esta es la parte de
`kino-plugin.json` que agrega TMDB 1.3.0 (el resto del manifiesto, sus capacidades y ajustes, no cambia):

```json
{
  "id": "tmdb",
  "name": "TMDB",
  "version": "1.3.0",
  "apiVersion": 7,
  "entry": "plugin.js",
  "hosts": ["image.tmdb.org"],
  "capabilities": ["search", "home", "browse", "episodes", "resolve", "meta"],
  "enhancements": {
    "20": {
      "provides": {
        "movies": {
          "summary": "Movie records from TMDB",
          "calls": {
            "byId":   { "in": { "id": "number" }, "out": "Movie" },
            "random": { "in": { "fromYear": "number?", "toYear": "number?" }, "out": "Movie" },
            "search": { "in": { "q": "string" }, "out": "Movie[]" }
          },
          "streams": {
            "trending": { "out": "Movie", "everySeconds": 60 }
          },
          "types": {
            "Movie": { "id": "number", "title": "string", "year": "number", "director": "string?", "overview": "string?", "posterUrl": "string?" }
          }
        }
      }
    }
  }
}
```

Léelo como la documentación de la puerta: `byId` recibe `{ id }` y responde una `Movie`; `random` recibe un rango de años
opcional y responde una `Movie`; `search` recibe `{ q }` y responde una lista de `Movie`; `trending` es un flujo de `Movie`
que se consulta como mucho una vez por minuto. Una `Movie` siempre trae `id`, `title` y `year`, y puede traer `director`,
`overview` y `posterUrl`.

Cada llamada y cada flujo es una exportación del archivo de entrada que se llama `proto_<puerta>_<nombre>`. TMDB responde a
través del servicio propio de Kino, [`kino.tmdb`](kino-api.md#tmdb), así que para esto no necesita ni host ni llave propia:

```js
// La puerta "movies". Kino revisa cada argumento contra "in" antes de llamar, y cada respuesta contra "out" después.
export async function proto_movies_byId(arg) {
  return movieById(arg && arg.id);                 // una petición a kino.tmdb (con los créditos, para el director)
}

export async function proto_movies_random(arg) {
  const { fromYear, toYear } = arg || {};          // los dos opcionales: Kino pasa {} cuando el consumidor no manda nada
  const params = { include_adult: false, sort_by: "popularity.desc", "vote_count.gte": 100 };
  if (Number.isInteger(fromYear)) params["primary_release_date.gte"] = `${fromYear}-01-01`;
  if (Number.isInteger(toYear)) params["primary_release_date.lte"] = `${toYear}-12-31`;
  const pool = await discoverPool({ ...params, page: 1 + Math.floor(Math.random() * 10) });
  if (!pool.length) throw new Error("not_found");  // un throw le llega al consumidor como provider_failed
  return movieById(pool[Math.floor(Math.random() * pool.length)].id);
}

export async function proto_movies_search(arg) {
  const q = String(arg.q).trim().slice(0, 200);
  return q ? moviesOf(await kino.tmdb("/search/movie", { query: q, include_adult: false })) : [];
}

// Un flujo: el argumento es el cursor que devolvió esta función la vez anterior (null la primera vez).
export async function proto_movies_trending(cursor) {
  const seen = Array.isArray(cursor) ? cursor : [];
  const fresh = moviesOf(await kino.tmdb("/trending/movie/week", {})).filter((m) => !seen.includes(m.id));
  return { items: fresh, cursor: seen.concat(fresh.map((m) => m.id)).slice(-200) };
}
```

`movieById`, `discoverPool` y `moviesOf` son ayudantes propios de TMDB: convierten las filas de TMDB en la `Movie` declarada
(`{ id, title, year, director?, overview?, posterUrl? }`) y dejan fuera las filas para adultos. El código completo está en
el repositorio de TMDB.

### El consumidor: Cine Trivia { #example-consumer }

Cine Trivia no sirve sin TMDB, así que declara `apiVersion` 20 directamente. Su manifiesto:

```json
{
  "id": "cine-trivia",
  "name": "Cine Trivia",
  "version": "1.0.1",
  "apiVersion": 20,
  "entry": "plugin.js",
  "description": "Cinco preguntas de cine, quince segundos cada una: las películas llegan del plugin TMDB",
  "hosts": [],
  "capabilities": ["screen"],
  "screen": { "label": "Cine Trivia", "labelEn": "Cine Trivia", "icon": "movie", "menuOpens": "screen" },
  "recommends": ["kinotvapp/kino-plugin-tmdb"],
  "consumes": {
    "tmdb": {
      "repo": "kinotvapp/kino-plugin-tmdb",
      "door": "movies",
      "calls": ["random", "byId"],
      "streams": ["trending"]
    }
  }
}
```

- `consumes.tmdb`: `tmdb` es un **alias local**, el primer argumento de `kino.plugins.call`. `repo` es el repositorio de
  GitHub del proveedor, `door` el nombre de la puerta, `calls` y `streams` exactamente los nombres que usa Cine Trivia (nunca
  llama a `search`, así que no lo declara).
- `recommends` nombra el mismo repositorio, así `screen` y `screenEvent` reciben `installed["kinotvapp/kino-plugin-tmdb"]`
  (mira [la puerta de instalación](#install-gate)).
- `hosts` es `[]`: Cine Trivia es un [consumidor solo de pantalla](#consumer-hosts). Los datos de las películas no llegan por
  la red (llegan por Kino, desde el proveedor), y los pósters que dibuja (el `posterUrl` de TMDB) son imágenes públicas, que no
  necesitan declarar su host.

### La puerta de instalación { #install-gate }

Kino nunca instala nada por su cuenta. Hasta que TMDB esté instalado, Cine Trivia muestra **solo** una pantalla de
instalación con un botón. El `go` del botón es [`installPlugin`](screen-forms.md#go-install-plugin): Kino abre su hoja de
instalación de siempre encima de la pantalla, y la persona toca Instalar (o Cancelar).

```js
const TMDB_REPO = "kinotvapp/kino-plugin-tmdb";
const gateOpen = (installed) => !!installed && installed[TMDB_REPO] === true;

export async function screen({ state = {}, installed } = {}) {
  if (!gateOpen(installed)) return installView();        // no se dibuja ni se puede tocar nada más
  return gameView(state);
}

function installView() {
  return {
    type: "Column", padding: 24, gap: 16, crossAxisAlignment: "center", children: [
      { type: "Text", text: "Cine Trivia", textEn: "Cine Trivia", style: "h1", textAlign: "center" },
      { type: "Text", text: "Para jugar necesitas el plugin TMDB: de ahí salen las películas de cada pregunta.",
        textEn: "To play you need the TMDB plugin: every question's movies come from it.", textAlign: "center" },
      { type: "ElevatedButton", key: "install", labelText: "Instalar TMDB", labelTextEn: "Install TMDB", autofocus: true,
        onPressed: { go: { installPlugin: { repo: TMDB_REPO } } } },
    ],
  };
}

export async function screenEvent({ name, installed } = {}) {
  if (!gateOpen(installed)) return null;                  // ningún evento hace nada hasta que TMDB esté
  // ... el juego
}
```

```mermaid
flowchart TD
    A[La persona abre Cine Trivia] --> B{"¿installed[TMDB]?"}
    B -- false --> C[Pantalla de instalación:<br/>un botón]
    C -- "go.installPlugin" --> D[Hoja de instalación<br/>de Kino para TMDB]
    D -- Instalar --> E[installed pasa a true;<br/>Kino vuelve a llamar a screen]
    D -- Cancelar --> C
    B -- true --> F[El juego]
    E --> F
```

Cuando la persona instala TMDB, `installed` cambia y Kino vuelve a llamar a `screen` con la pantalla abierta: el juego
aparece en su lugar, sin volver a abrir el plugin. Desde ahí carga directo. Si más adelante la persona quita TMDB, a Cine
Trivia no le pasa nada: la puerta vuelve a mostrar la pantalla de instalación, y una llamada que estuviera en curso responde
`provider_missing`.

**Qué dice `installed`, exactamente.** `installed["<dueño/nombre>"]` es `true` mientras haya en el aparato un plugin instalado
desde ese repositorio, **aunque la persona lo haya apagado o le falte configurarse**; es `false` solo cuando no hay ningún plugin
de ese repositorio instalado (nunca se instaló, o se quitó). Por eso la puerta sola no basta: con `installed` en `true` una
llamada todavía puede responder `provider_missing` (el proveedor está apagado, le falta configurarse, o es 18+ y tu plugin no).
Guarda ese código en tu estado y dibuja una frase para él, como «TMDB está apagado o le falta configurarse: revísalo en
Plugins», con un botón para reintentar, no el de instalar (un `go.installPlugin` de un plugin que ya está instalado solo
busca su actualización desde Kino 1.2.0; uno anterior solo muestra «Ese plugin ya está instalado»). `recommends` no hace nada más: Kino no le muestra a la persona una
lista ni una marca por él, solo llena `installed` (un Kino anterior ignora el campo).

### Preguntarle a una puerta { #calling }

Cada ronda le pide a TMDB una película al azar de una época al azar. Kino guarda el estado de la pantalla, así que el
manejador llama, responde con el `state` nuevo y no mantiene nada vivo entre eventos:

```js
async function round(game) {
  try {
    const movie = await kino.plugins.call("tmdb", "random", eraArg(Math.random));   // p. ej. { fromYear: 1990, toYear: 1999 }
    const q = buildQuestion(movie);                                                  // movie es una Movie ya revisada
    return { state: { game: { ...game, phase: "question", q, error: null } }, focus: "opt0" };
  } catch (e) {
    const code = e && typeof e.code === "string" ? e.code : "provider_failed";
    return { state: { game: { ...game, phase: "error", error: code } }, focus: "retry" };   // la vista ofrece "Reintentar"
  }
}
```

La respuesta es exactamente la `Movie` declarada: si TMDB hubiera agregado un campo que la puerta no declara, Kino lo habría
descartado antes de que Cine Trivia lo viera. Si TMDB hubiera respondido sin `title`, la llamada se habría rechazado con
`bad_output`.

### Novedades en vivo con un flujo { #stream-example }

Cine Trivia tiene un interruptor «Tendencias en vivo». Al encenderlo pone una marca en el estado; desde ahí Kino consulta el
flujo `trending` de TMDB mientras la pantalla está abierta y entrega las películas nuevas como el evento `protocol`:

```js
export async function screenEvent({ name, arg, value, state = {}, installed } = {}) {
  if (!gateOpen(installed)) return null;
  switch (name) {
    case "trending":                                  // el onChanged del Switch
      return { state: { protocol: { tmdb: { trending: value === true } }, trendingTitle: null } };
    case "protocol": {                                // arg: { alias: "tmdb", stream: "trending", items: [Movie, ...] }
      if (arg.alias !== "tmdb" || arg.stream !== "trending") return null;
      const movie = arg.items.find((m) => typeof m.title === "string" && m.title.trim());
      return movie ? { state: { trendingTitle: movie.title.slice(0, 120) } } : null;
    }
    // ...
  }
}
```

### Qué pasa en una llamada, paso a paso { #steps }

1. El `screenEvent` de Cine Trivia ejecuta `kino.plugins.call("tmdb", "random", { fromYear: 1990 })`.
2. Kino busca el alias `tmdb` en el `consumes` de Cine Trivia y revisa que `random` esté ahí (si no, `not_declared`).
3. Kino busca el plugin instalado cuyo repositorio es `kinotvapp/kino-plugin-tmdb` (un fork no cuenta). Si no hay ninguno, o
   está apagado, o le falta configurarse, o es 18+ y Cine Trivia no, la llamada es `provider_missing`.
4. Kino revisa que la puerta `movies` de TMDB siga declarando `random` (si no, `not_declared`) y que Cine Trivia haya hecho
   menos de 30 llamadas a esa puerta en los últimos 10 s (si no, `rate_limited`).
5. Kino revisa el argumento contra el `in` de `random`, con rigor (si no cumple, `bad_input`).
6. Kino llama a la exportación `proto_movies_random` de TMDB como llamada en segundo plano, como mucho 10 s (si no, `timeout`;
   un throw o una exportación que falta es `provider_failed`).
7. Kino revisa la respuesta contra el `out` de `random`, con holgura: descarta los campos no declarados y rechaza un campo
   obligatorio que falta o tiene otro tipo, cualquier cosa de más de 64 KB y cualquier respuesta que lleve uno de los secretos
   sellados de TMDB (todo eso es `bad_output`).
8. La promesa de Cine Trivia se resuelve con la `Movie` revisada.

## El proveedor en detalle { #provider }

### El bloque `provides` { #provides }

`provides` asocia el nombre de una puerta con su declaración. Un plugin abre **como mucho 4 puertas**.

| Campo de una puerta | Qué es | Reglas |
| --- | --- | --- |
| `summary` | Una frase para la persona: aparece en la línea de consentimiento del consumidor, después del nombre de tu plugin | Opcional, máximo 120 caracteres. Un solo texto para los dos idiomas (no hay `summaryEn`): que sea corto y claro |
| `calls` | `{ "<llamada>": { "in"?, "out" } }`, pregunta y respuesta | Máximo 16. `out` es obligatorio; `in` puede faltar en una llamada sin argumento |
| `streams` | `{ "<flujo>": { "out", "everySeconds"? } }`, suscripciones | Máximo 8. `out` es el tipo de **un ítem**; `everySeconds` se ajusta entre 30 y 86.400 (60 si falta) |
| `types` | `{ "<Tipo>": { "<campo>": "<tipo>" } }`, tipos de objeto con nombre | Los nombres empiezan con mayúscula (`^[A-Z][A-Za-z0-9]{0,31}$`) y son locales a la puerta |

Los nombres de puerta, llamada, flujo (y, del lado del consumidor, alias) son letras y dígitos que empiezan con letra, máximo
32 (`^[A-Za-z][A-Za-z0-9]{0,31}$`). Una llamada y un flujo de la misma puerta no pueden compartir nombre. Un bloque mal formado
rechaza todo el manifiesto con un mensaje que nombra la puerta y el campo (por ejemplo `door "movies": call "random" needs an
"out"`); dentro de `enhancements["20"]` solo se descarta ese bloque.

### Las exportaciones { #exports }

| Declarado | Exportación | Recibe | Devuelve |
| --- | --- | --- | --- |
| una llamada `random` de la puerta `movies` | `proto_movies_random` | el argumento del consumidor, ya revisado contra `in` (`{}` cuando el consumidor no mandó nada y todos los campos de `in` son opcionales) | JSON que cumple `out` (un valor o una promesa de uno) |
| un flujo `trending` de la puerta `movies` | `proto_movies_trending` | el `cursor` que devolviste la vez anterior, `null` la primera vez | `{ items: [...], cursor }`: `items` son lo nuevo desde ese cursor, cada uno un `out`; `cursor` es un JSON pequeño que quieras recibir la próxima vez: viaja dentro de esta respuesta, como mucho 64 KB junto con los ítems |

- **Quién llama (`ctx`, Kino 0.9.84).** Cada exportación `proto_` recibe además un segundo argumento, `ctx`, que llena Kino y
  que el consumidor no puede mandar ni cambiar: `ctx.caller` es `{ id, repo, name, adult }` del plugin que llama. Úsalo para
  responder distinto según quién pregunta; un proveedor que solo declara `(arg)` sigue funcionando, y un Kino anterior no
  manda `ctx`. Quita el `@ref` de `repo` antes de usarlo en un `go.plugin`. [`ctx.caller`](share.md#ctx-caller).
- **Para fallar, lanza un error.** Un error lanzado le llega al consumidor como `provider_failed` (el mensaje no viaja, así que
  no pongas nada privado ahí). Una exportación que falta también es `provider_failed`.
- **Tú decides qué compartes.** La exportación es código normal: responde lo que quieras dar y nada más. Kino pone una red de
  seguridad (descarta los campos no declarados y rechaza los secretos sellados), pero el primer filtro es tuyo.
- **Corre como llamada en segundo plano.** Un proveedor que tarda más de 10 s hace fallar esa llamada con `timeout`, pero Kino
  no lo marca «No responde» por eso, y una falla del proveedor nunca toca el resto del trabajo del consumidor ni a otros
  plugins.
- **Tus propios límites siguen valiendo.** El `kino.fetch` del proveedor sigue limitado a sus `hosts`, y los servicios de Kino
  mantienen sus límites ([`kino.tmdb`](kino-api.md#tmdb): 20 llamadas cada 10 s por plugin con la llave de Kino). Diseña
  llamadas que cuesten una o dos peticiones (el `byId` de TMDB pide los créditos en la misma petición; `random` cuesta dos).
- **Tu manifiesto es la documentación.** Quien escribe un consumidor lee tu `provides` para saber qué mandar y qué vuelve.
  Describe la puerta también en tu README: qué hace cada llamada, sus errores, cada cuánto cambia un flujo.

### Cambiar una puerta después { #evolving }

Kino vuelve a leer la puerta del proveedor en **cada llamada**, nunca al instalar el consumidor, así que un cambio vale de
inmediato:

| Cambio en una actualización del proveedor | Lo que ven los consumidores |
| --- | --- |
| Una llamada, un flujo o una puerta nuevos | Nada, hasta que un consumidor lo declare en su propio `consumes` |
| Un campo **opcional** nuevo en un tipo (`"rating": "number?"`) | Los consumidores viejos siguen funcionando; Kino deja pasar el campo una vez declarado |
| Un campo **obligatorio** nuevo en un `in` | Los consumidores viejos que no lo mandan reciben `bad_input`: evítalo, agrega uno opcional |
| Una llamada o un flujo quitado o renombrado | Todo consumidor que lo usa recibe `not_declared` |
| Un campo quitado de un tipo de `out`, o con otro tipo | Los consumidores que lo leen se rompen en silencio o reciben `bad_output` |

Así que trata una puerta publicada como una API pública: solo agrega, y solo campos opcionales. Cuando tengas que romperla,
abre una **puerta nueva** (`movies2`) al lado de la vieja y mantén las dos un tiempo. Una actualización del proveedor que
amplía una puerta no vuelve a mostrar la línea de consentimiento a quien ya tiene el consumidor.

## El lenguaje de tipos { #types }

Un lenguaje pequeño y cerrado, el mismo para `in`, `out` y `types`:

| Tipo | Significa | Ejemplo |
| --- | --- | --- |
| `string`, `number`, `boolean` | el primitivo de JSON (`number` es un número finito) | `"id": "number"` |
| `T?` | opcional: ausente o `null` | `"director": "string?"` |
| `T[]` | una lista de `T` | `"out": "Movie[]"` |
| `Nombre` | un tipo declarado en los `types` de la puerta | `"out": "Movie"` |
| `{ ... }` | un objeto en línea de campo a tipo | `"in": { "q": "string" }` |

Los sufijos se combinan (`"string[]?"`: una lista de textos opcional; `"Movie?[]"`: una lista cuyos ítems pueden ser null).
No hay `any`, ni uniones, ni enumeraciones, ni mapas: si necesitas un valor libre, mándalo como `string` (JSON dentro de un
texto, si no queda otra) y documéntalo.

| | Peticiones (`in`) | Respuestas (`out`, ítems de un flujo) |
| --- | --- | --- |
| Se revisan | **con rigor** | **con holgura** |
| Un campo no declarado | se rechaza: `bad_input` | se descarta en silencio |
| Falta un campo obligatorio | `bad_input` | `bad_output` |
| Un tipo equivocado | `bad_input`, nunca se convierte (`"1990"` no es un `number`) | `bad_output`, nunca se convierte |
| Sin argumento | se lee como `{}` cuando todos los campos de `in` son opcionales; si no, `bad_input` | — |
| Tamaño | máximo 64 KB de JSON (bytes UTF-8) | máximo 64 KB de JSON (bytes UTF-8) |

Solo el argumento mismo se lee como `{}` cuando falta: un `null` metido dentro de él (un elemento de un `Opts[]`, por
ejemplo) sigue siendo `bad_input`.

## El consumidor en detalle { #consumer }

### El bloque `consumes` { #consumes }

`consumes` asocia un alias local con la puerta que representa. **Máximo 8 entradas.**

| Campo | Reglas |
| --- | --- |
| *clave* (el alias) | Letras y dígitos, empieza con letra, máximo 32. Solo lo ve tu código |
| `repo` | Obligatorio (o `author` o `role`, mira [`author`](#author) y [`resolver`](#resolver)). El `owner/name` de GitHub del proveedor, sin más (sin URL, sin subcarpeta, sin `@ref`), el mismo tipo de texto que `recommends`. Un fork con otro repositorio **no** lo cumple |
| `door` | Obligatorio. El nombre de la puerta en el `provides` del proveedor |
| `calls` | Los nombres de las llamadas que usas, máximo 16. Una llamada que no está aquí responde `not_declared` aunque la puerta la tenga |
| `streams` | Los nombres de los flujos que usas, máximo 8 |

Dos alias pueden apuntar a la misma puerta (casi nunca sirve): el límite de ritmo es por **puerta del proveedor**, sin importar
qué alias llega a ella. Un proveedor que se instala después del consumidor simplemente empieza a funcionar: nada se resuelve
al instalar.

### Los `hosts` del consumidor { #consumer-hosts }

Los datos que llegan por una puerta no necesitan host: `hosts` es solo para lo que **tu** plugin carga por su cuenta con
`kino.fetch`. Un consumidor cuyo único propósito es una pantalla que muestra lo que le dan sus proveedores es un **consumidor solo
de pantalla**: `apiVersion` 20 o mayor, un `consumes` no vacío y `capabilities` exactamente `["screen"]`. Declara
**`"hosts": []`** (`contract.json`, `protocol.screenOnlyConsumer`), como hace Cine Trivia.

- Sin host, sus propias llamadas a `kino.fetch` se rechazan, salvo que declare `"fetchHosts": "any"` (entonces pueden llegar a
  cualquier host https público, y su hoja de instalación lo dice en rojo) o tenga un ajuste `url`, solo o como campo de una
  `list` (los servidores que escribe la persona). Sin una capacidad de fuente, no es una fuente.
- Dibujar una imagen **no** necesita declarar su host: una `Image` acepta cualquier dirección https pública, y desde Kino
  0.9.88 una http pública donde `kino.screen.httpImages` es true ([Image](screen-components.md#image): no hace falta declarar
  el host, como con toda imagen en Kino). Los pósters que te da un
  proveedor (el `posterUrl` de TMDB) se dibujan sin `image.tmdb.org` en tu manifiesto.
- Con `"hosts": []` **y ningún ajuste**, su tarjeta en Plugins dice que no se conecta a internet. Cualquier ajuste lo descarta
  (una dirección escrita es un servidor, y lo que escribe la persona podría salir con la dirección de una imagen). Sigue siendo
  un consumidor: su hoja de instalación trae la línea «Usa datos de …» de cada puerta que usa.
- Si tu pantalla sí descarga algo propio, declara ese host real: el plugin conserva la condición de solo pantalla y la hoja de
  instalación muestra el host, así que tiene que ser verdad.
- Si agregas cualquier otra capacidad (un catálogo, `tracking`, el `playerPanelTab` de un panel...), dejas `consumes` vacío o te
  quedas por debajo de `apiVersion` 20 (con `consumes` solo en `enhancements["20"]`), vuelve la regla de siempre: **al menos un
  host**, salvo que tenga un ajuste `url` (`The "hosts" field can only be empty if the plugin has a setting of type "url"`).
- Nunca publiques un relleno (`example.com`, un nombre `.test` o `.invalid`, un dominio que nadie maneja): la persona leería un
  host que no es cierto. `node sdk/init.mjs … --kind consumer` escribe `"hosts": []` (o el host que le pases con `--host`), y
  `node sdk/validate.mjs .` avisa (`!`, igual lo acepta) con `example.com`, `*.example.com`, `example.org`, `example.net` y todo
  lo que termine en `.test`, `.invalid` o `.example`. A un consumidor solo de pantalla el aviso le dice `hosts: "example.com" is
  a placeholder host; a screen-only consumer needs no host: declare none ("hosts": []); its pictures from public addresses
  (https, and http where kino.screen.httpImages) need no declaration (see …)`; a cualquier otro plugin, `… is a placeholder host; declare a host the plugin really
  loads from`.

### Un consumidor que solo muestra texto { #text-only-consumer }

Una pantalla que solo muestra texto (o imágenes de direcciones públicas: https, y http donde `kino.screen.httpImages`) y no
carga nada propio es un consumidor solo de
pantalla como cualquier otro: declara **`"hosts": []`**. No hay nada que inventar ni que reemplazar:

```json
{ "apiVersion": 20, "hosts": [], "capabilities": ["screen"], "consumes": { "recetas": { "repo": "tu-usuario/kino-plugin-recetas", "door": "recipes", "calls": ["byId"] } } }
```

El manifiesto vuelve a necesitar hosts reales apenas el plugin declara **cualquier capacidad además de `screen`** (entonces pon
cada host al que llega de verdad su propio `kino.fetch`). Un ajuste `url` (solo o en una `list`) o `"fetchHosts": "any"`
mantienen válido `"hosts": []` pero abren la red: el primero llega a los servidores que escribe la persona, el segundo a cualquier
host https público (en rojo en la hoja), y con cualquier ajuste la tarjeta ya no dice que no se conecta. Las imágenes nunca
necesitan host.

### Una pantalla de consumidor mínima que se dibuja limpia { #minimal-consumer }

El consumidor más pequeño que hace todo bien: la puerta de instalación, un `Scaffold` con un `AppBar` compacto, un scroll, un
botón que llama a la puerta, una frase de error por código y un interruptor de flujo. Está probado con el kit: con el
proveedor de ejemplo, `node sdk/run.mjs --context '{"installed":{"kinotvapp/kino-plugin-tmdb":true}}' --provider <carpeta del
proveedor> . screen` no imprime ninguna línea `dropped`, con `installed` en `true` y en `false`, con `--lang en` y con
`--device tv`. `node sdk/init.mjs mi-consumidor --kind consumer` crea uno más grande con sus propias pruebas.

```json
{
  "id": "mini-trivia",
  "name": "Mini Trivia",
  "version": "0.1.0",
  "apiVersion": 20,
  "entry": "plugin.js",
  "description": "Una pregunta de cine con las películas del plugin TMDB",
  "hosts": [],
  "capabilities": ["screen"],
  "screen": { "label": "Trivia", "labelEn": "Trivia" },
  "recommends": ["kinotvapp/kino-plugin-tmdb"],
  "consumes": { "tmdb": { "repo": "kinotvapp/kino-plugin-tmdb", "door": "movies", "calls": ["random"], "streams": ["trending"] } }
}
```

```js
const TMDB = "kinotvapp/kino-plugin-tmdb"; // tal como está escrito en "recommends"

const ERRORS = {
  provider_missing: ["TMDB está apagado o le falta configurarse: revísalo en Plugins.", "TMDB is off or needs setting up: check it in Plugins."],
  rate_limited: ["Demasiadas preguntas seguidas. Espera un momento.", "Too many questions in a row. Wait a moment."],
};
const OTHER = ["No se pudo traer la película. Intenta otra vez.", "Could not get the movie. Try again."];

const text = (es, en, more = {}) => ({ type: "Text", text: es, textEn: en, ...more });
const page = (children) => ({
  type: "Scaffold",
  appBar: {
    type: "AppBar", title: "Mini Trivia", titleEn: "Mini Trivia", mergeWithKinoBar: true, dense: true,
    leading: { type: "IconButton", icon: "close", labelText: "Cerrar", labelTextEn: "Close", onPressed: { close: true } },
  },
  body: { type: "SingleChildScrollView", children: [{ type: "Column", padding: 16, gap: 12, children }] },
});

export async function screen({ state = {}, installed = {} }) {
  if (installed[TMDB] !== true) {
    return page([
      text("Para jugar necesitas el plugin TMDB.", "To play you need the TMDB plugin."),
      { type: "ElevatedButton", key: "install", labelText: "Instalar TMDB", labelTextEn: "Install TMDB",
        onPressed: { go: { installPlugin: { repo: TMDB } } }, autofocus: true },
    ]);
  }
  const kids = [];
  if (state.movie) {
    if (state.movie.poster) kids.push({ type: "Image", url: state.movie.poster, aspect: "2:3", width: 160 }); // image.tmdb.org
    kids.push(text(`¿De qué año es ${state.movie.title}?`, `What year is ${state.movie.title} from?`, { style: "h3" }));
  }
  if (state.error) kids.push(text(...(ERRORS[state.error] || OTHER), { color: "error" }));
  kids.push({ type: "ElevatedButton", key: "play", labelText: "Otra película", labelTextEn: "Another movie", onPressed: "play", autofocus: true });
  kids.push({ type: "Switch", key: "live", labelText: "Tendencias en vivo", labelTextEn: "Live trending",
    value: state.protocol?.tmdb?.trending === true, onChanged: "live" });
  if (state.trending) kids.push(text(state.trending, state.trending, { style: "caption" }));
  return page(kids);
}

export async function screenEvent({ name, value, arg, state = {}, installed = {} }) {
  if (installed[TMDB] !== true) return null; // la puerta: nada funciona hasta que el proveedor esté instalado
  if (name === "play") {
    try {
      const m = await kino.plugins.call("tmdb", "random", {});
      return { state: { movie: { title: m.title, year: m.year, poster: m.posterUrl ?? null }, error: null } };
    } catch (e) {
      return { state: { error: e.code || "provider_failed" } }; // provider_missing, rate_limited, timeout...
    }
  }
  if (name === "live") return { state: { protocol: { tmdb: { trending: value === true } } } };
  if (name === "protocol" && Array.isArray(arg?.items)) {
    return { state: { trending: arg.items.map((m) => m.title).slice(0, 5).join(", ") } };
  }
  return null;
}
```

Tres trampas en las que cae la costumbre de Flutter, y que ni el kit ni Kino dibujan:

| Escribes | Qué pasa | Escribe en cambio |
| --- | --- | --- |
| `{ type: "SingleChildScrollView", child: { … } }` | un scroll **vacío**, y **ninguna** línea `dropped` te avisa | `children: [ … ]`, una lista, aunque sea de un solo hijo |
| `appBar: { title: "…" }` (sin `type`) | `dropped: screen: scaffold appBar must be AppBar`: se pierde la barra entera | `appBar: { type: "AppBar", title, titleEn, … }` |
| `{ type: "FilledButton", … }` | `unknown widget "FilledButton"`: el botón se descarta | `ElevatedButton` (o `TextButton`) con `labelText` + `labelTextEn` y `onPressed` |

Un `Text` cuyo `text` es `""` también se descarta (`text is empty`): mejor no pongas el nodo.

### `kino.plugins.call(alias, llamada, arg?)` { #call }

```js
const movie = await kino.plugins.call("tmdb", "byId", { id: 603 });
```

- `alias` es una clave de tu `consumes`, `llamada` un nombre declarado ahí, `arg` JSON que cumple el `in` de la llamada
  (omítelo, o pasa `{}`, cuando todos los campos son opcionales).
- Se resuelve con la respuesta del proveedor, revisada contra `out`, o se rechaza con un `Error` cuyo `code` es uno de los
  siete [códigos de error](#errors).
- **Dónde:** en `screen`, `screenEvent` y las demás exportaciones que pueden usar los servicios de Kino (también las de un
  panel del reproductor). **No** en un `job` en segundo plano (se rechaza con `not_allowed`) ni en `sign()`.
- **Detectarlo:** `typeof kino.plugins === "object"`. Sirve cuando un consumidor ofrece el protocolo con `enhancements["20"]` y
  se queda en un `apiVersion` más bajo (mira [Kino anteriores](#versions)).
- Cada llamada es independiente: el estado de una pantalla vive en Kino, así que un manejador llama, responde con el `state`
  nuevo y nada tiene que seguir vivo entre eventos. No guardes respuestas en variables globales esperando que sobrevivan; pon
  lo que necesitas en `state`, `kino.storage` o [`kino.shared`](jobs-and-shared.md#shared).

### Recetas cortas para un consumidor { #consumer-recipes }

**El evento reservado `open`.** Es el primer `screenEvent` de cada apertura. Mientras `installed[repo]` no sea `true`, responde
`null`, como a cualquier otro evento: la respuesta a `open` no puede llevar `go.installPlugin` (solo lo puede el toque o el
envío de la persona), y `open` descarta todo `go` salvo `go.screen`. Con el proveedor instalado, `open` puede cargar los
primeros datos (llamar a la puerta y responder un parche de `state`) o responder `null` y esperar un toque. Cuando la persona
instala el proveedor, Kino vuelve a llamar a `screen` con el `installed` nuevo; **no** manda otro `open`, así que la vista
principal tiene que funcionar con el `state` vacío (un botón, o un `Skeleton` y una carga con el primer toque).

**Una caja de búsqueda** (tres líneas): un `TextField` con `kind: "search"` y `onSubmitted`; el evento trae el texto escrito en
su `value` (no en `arg`).

```js
{ type: "TextField", key: "q", kind: "search", labelText: "Buscar", labelTextEn: "Search", onSubmitted: "search" }
// screenEvent({ name: "search", value }) -> value es el texto escrito: kino.plugins.call("recipes", "search", { q: value })
// kit: node sdk/run.mjs --context "$I" --provider <proveedor> . screenEvent search "" '"tomate"' --trigger submit
```

En `run.mjs` el valor es la **tercera** palabra después de `screenEvent` (`<nombre> [arg] [valor]`, `""` si no hay `arg`) y
tiene que ser JSON: `'"tomate"'` con las comillas de adentro, nunca `tomate` (`the value must be JSON`). `state.inputs.q`
también tiene lo que muestra el campo; el campo completo está en [formularios](screen-forms.md).

**Una ruta de detalle.** Responde `{ route: { push: "detail", params: { id } } }` al toque; `screen` recibe entonces
`route = { name: "detail", params: { id } }`; el `leading` de su `AppBar` es un botón de atrás cuyo evento responde
`{ route: { pop: true } }`. Prueba la pantalla de detalle en el kit pasando la ruta en `--context`:

```sh
node sdk/run.mjs --context '{"installed":{"tu-usuario/kino-plugin-recipes":true},"route":{"name":"detail","params":{"id":1}}}' --state '{"item":{"id":1,"text":"Hola"}}' . screen
```

**Un código que no esperabas.** Ten una frase por defecto para cualquier `code` que tu `switch` no nombre (la de
`provider_failed`, por ejemplo): un Kino más nuevo puede agregar un código, y un caso que falta no puede lanzar un error fuera
de `screenEvent`.

**`focus` en una clave dentro de un ítem de `ListView`.** El `focus` de una respuesta mueve el foco al nodo con esa clave **solo
si en ese momento está dibujado un nodo enfocable con ella**; si no, se ignora sin dejar registro. `ListView` dibuja sus ítems a
medida que aparecen, así que un ítem fuera de la pantalla no está dibujado y el `focus` no hace nada; un ítem en pantalla con
`onTap` sí lo recibe. El kit acepta cualquier clave y no lo puede saber: **no está garantizado**. Mejor pon `focus` en una
clave fuera de la lista (un botón) o en un ítem que sabes que se ve.

## Todos los plugins de un autor (`author`, apiVersion 31) { #author }

Kino 0.9.93 deja que un consumidor use **todos** los plugins de un mismo dueño de GitHub que abren una puerta, sin nombrar
cada repositorio:

```json
"consumes": { "mine": { "author": "tu-usuario-de-github", "door": "catalog", "calls": ["search"] } }
```

Una entrada nombra exactamente una de `repo` y `author`; `author` necesita apiVersion 31. La persona da un solo
consentimiento («Usa datos de todos tus plugins de <autor>, también los que instales después»): un plugin de ese dueño
instalado más tarde se suma sin otra pregunta. Solo cuentan los repositorios de ese dueño, nunca un fork.

- `kino.plugins.callAll(alias, llamada, arg, { only })` los llama a todos a la vez (máximo 32) y se resuelve con una entrada por
  plugin, en orden de nombre: `{ repo, id, name, ok: true, value }` o `{ repo, id, name, ok: false, code }`. Un plugin que
  falla nunca hace fallar a los demás; cada uno conserva sus límites. `only` pide solo los repositorios que listes (para
  llenar una página plugin por plugin).
- `kino.plugins.providers(alias)` los lista (`{ repo, id, name, version }`) sin llamar a ninguno.
- `kino.plugins.call` sobre una entrada `author` se rechaza con `bad_input`: no hay un proveedor único que escoger.

```js
const all = await kino.plugins.callAll("mine", "search", { q });
const rows = all.filter((r) => r.ok).flatMap((r) => r.value.items.map((it) => ({ ...it, origin: r.repo })));
```

Una tarjeta de título en una pantalla de un plugin de apiVersion 31 puede llevar `origin` (un `owner/name` sin más, por
ejemplo el `repo` que te dio una entrada de `callAll`). Kino abre entonces su detalle y lo reproduce **en ese plugin**, con
su propio `resolve`, siempre que una de tus entradas de `consumes` lo cubra y esté instalado, encendido y configurado; si no,
la tarjeta dice que no puede abrirse. Para probar con el kit, `run.mjs` acepta varios `--provider <carpeta>` (el repositorio
de una carpeta es su origin de git).

### Mantener al día los plugins de un autor (`manage`) { #manage }

!!! note "Una excepción (Kino 1.2.0)"
    Una actualización que pide por primera vez ser la IA de Kino (`aiProvider`) no se instala sola: espera a la persona.

Un plugin con la capacidad `manage` (apiVersion 31, aprobación una vez con una línea en rojo), fijado a una llave de autor e
instalado desde un repositorio de GitHub, mantiene al día los demás plugins de la persona de ese mismo dueño y esa misma
llave: `kino.manage.updates()` los lista con la actualización que halló la última revisión, y
`kino.manage.updateAll({ only })` inicia una pasada del lado de Kino (como mucho una cada 10 minutos; un `job` puede
llamarla y la pasada no cuenta contra su ejecución). Una actualización firmada con la llave del gestor se instala sin hoja de
consentimiento, también con hosts y permisos nuevos (la persona lo aprobó una vez con la línea en rojo del gestor); una sin
firmar solo cuando no pide nada nuevo; nunca una versión anterior, otra dirección ni una llave que cambió. Nada se instala
mientras se reproduce un video ni con las actualizaciones automáticas de plugins apagadas (`auto_update_off`). Firma cada
plugin con la misma llave (`node sdk/seal.mjs --sign`): uno que todavía no está fijado toma la llave del gestor con su primera
actualización firmada. Los trabajos del gestor y de cada plugin que gestiona quedan encendidos. Para quitar uno, la pantalla
del gestor responde [`go.uninstallPlugin`](screen-forms.md#go-uninstall-plugin) (la pregunta de desinstalar es de Kino y nada se quita sin el
Desinstalar de la persona).

Un manifiesto también puede traer [`bundles`](manifest.md#bundles): otros plugins, de cualquier dueño, que se instalan junto con
el tuyo (y se ofrecen también en una actualización) en la misma hoja de consentimiento («También instala <nombre>, de <dueño>, con estos permisos:»).
Un consumidor que necesita un proveedor (por ejemplo `role: "resolver"`) lo pone ahí, y con [`bundleVersions`](manifest.md#bundleversions) pide una versión mínima de él.

## Cualquier resolutor (`role: "resolver"` y `embed`, apiVersion 34) { #resolver }

Kino 0.9.93 conoce un **rol**: un plugin es un *resolutor* cuando su `provides` abre la puerta `resolver` con la llamada
`resolve` (exportada como `proto_resolver_resolve`). Recibe `{ url, referer? }` (la página de un servidor de video) y responde
`{ streams: [{ url, kind?, quality?, lang?, server?, referer?, headers? }], error? }`. Cualquier plugin que abra esa puerta lo
es. **Un resolutor debe responder `streams: []` de inmediato para una página que no conoce** (sin hacer fetch): Kino cuenta
con eso para probar varias páginas barato.

Tres usos del rol, todos con los límites del protocolo (10 s por llamada, el cupo de ritmo, la validación):

- **Por rol en `consumes`.** En vez de nombrar un repositorio, pide el resolutor que la persona haya instalado:

  ```json
  "consumes": { "resolver": { "role": "resolver", "calls": ["resolve"] } }
  ```

  `door` es `resolver` (o falta), `calls` solo puede listar `resolve` y una entrada de rol no tiene flujos.
  `kino.plugins.call("resolver", "resolve", { url, referer })` pregunta a los resolutores instalados en orden de nombre
  (máximo 3) y se resuelve con la primera respuesta que traiga streams, o si no con la última; `provider_missing` si no hay
  ninguno. La hoja de consentimiento dice «Usa el resolutor de video que tienes instalado para abrir servidores de video».
  Otras llamadas de un resolutor concreto siguen necesitando una entrada con `repo`.
- **`embed` en vez de `url`.** Una respuesta de `resolve()` puede entregarle a Kino la página de un servidor de video y dejar
  que el resolutor haga el resto:

  ```js
  return { embed: "https://voe.example/e/abc123", referer: "https://mi-sitio.example/movie/42", subtitles };
  ```

  Kino le da la página a los resolutores instalados y reproduce el primer stream que encuentren, conservando tus `subtitles`,
  `audioTracks`, `durationMs`, `skip`, `label` y `media`. Con `url` y `embed` a la vez se reproduce la `url`. Sin resolutor
  instalado la reproducción falla con «<plugin> needs a video resolver plugin to open this server»; si ninguno la abrió,
  «No video resolver could open the server <plugin> gave». El host de la página no se revisa contra tus `hosts` (tu llamada
  nunca la descarga). También vale dentro de `enhancements["34"]`: un Kino anterior lo ignora (y falla ese stream como uno
  sin `url`).
- **El rescate de Kino (sin apiVersion: todos los plugins).** Cuando la reproducción de un plugin falla (lanzó un error, se
  pasó del tiempo o rompió el contrato; nunca un host rechazado, `auth_required`, `geo_blocked` ni `rate_limited`) o respondió
  una página web que abrió él mismo, Kino ofrece a los resolutores las páginas que esa misma llamada a `resolve()` abrió
  (GET, 2xx, HTML, las más nuevas primero, máximo 6, en 25 s). Solo mientras la persona espera en el reproductor y solo
  mientras su interruptor «Ayudar a otros plugins con el resolutor» (en la pantalla Plugins, encendido por defecto, sincronizado)
  esté encendido. Un plugin que ya funciona nunca se toca.

El stream de un resolutor se revisa contra **los hosts del resolutor** (cualquier host público si se aprobó su
`fetchHosts: "any"`) y luego se reproduce bajo cualquier host público solo para esa reproducción; la etiqueta gana « ·
<nombre del resolutor>». Kino nunca nombra, incluye ni supone un hoster: lo que un resolutor conoce es asunto de su autor.

Si tu plugin consume al resolutor, puede agregar a un error de `resolve` el campo `tried: [{ url, referer?, state }]`
(`state` es `dead`, `failed` o `timeout`, máximo 12) para decir qué copias probó antes de rendirse; Kino los reporta con la
reproducción fallida cuando la persona comparte datos del catálogo y ignora una lista mal formada. Solo lo lleva el `resolve`
en primer plano del título en pantalla. Aditivo, sin apiVersion nuevo.

## Configurar otro plugin (`kino.plugins.setup`, apiVersion 30) { #setup }

Un plugin que necesita un trabajo único antes de servir (bajar un catálogo, por ejemplo) declara un bloque `setup`
([manifiesto](manifest.md#setup)). Otro plugin puede pedirle a Kino que lo configure, con el visto bueno de la persona, solo
con las `inputs` que el segundo declara. No hace falta `consumes` ni capacidad: Kino es el intermediario y ningún plugin
alcanza a otro.

```js
// Desde un toque de la persona (screenEvent), por ejemplo un botón «Preparar todo»:
const started = await kino.plugins.setup("alguien/kino-plugin-ejemplo", { audio: "L" });   // { state: "SETTING_UP" } o { state: "READY" }
// Después, por ejemplo desde un temporizador de la pantalla:
const s = await kino.plugins.setupStatus("alguien/kino-plugin-ejemplo");                    // { ready, running, progress?, label? }
```

- `repo` es el `owner/name` de GitHub del destino (cualquier mayúscula; un fork no lo reemplaza); nunca tu propio repositorio.
- `inputs` (opcional) lleva solo claves del `setup.inputs` del destino: de un `select`, un valor entre sus opciones; de un
  `toggle`, un booleano; de un `text`, un texto dentro de los límites de ese ajuste. Un ajuste con `unlockWith` nunca se
  puede fijar así.
- Kino le pregunta a la persona en su propio diálogo, «<tu plugin> quiere configurar <destino>», con ambos nombres y cada
  `input` con las etiquetas del destino. Con su OK escribe las `inputs` en los ajustes del destino (los del perfil activo) e
  inicia su configuración, y `setup` se resuelve de inmediato con `{ state: "SETTING_UP" }`: una descarga dura más que
  cualquier llamada, así que síguela con `setupStatus`. La configuración sigue bajo Kino si tu pantalla se cierra. Un destino
  ya listo y sin `inputs` se resuelve con `{ state: "READY" }` sin preguntar.
- Solo desde una llamada que la persona inició: `screen`, `screenEvent` o `panelAction`; nunca el tic de un temporizador,
  Inicio, la búsqueda, un `job` ni tu propio `setupRun`. Un destino 18+ se configura solo con el bloqueo 18+ abierto.
- `setupStatus` responde `{ ready, running, progress?, label? }` desde cualquier llamada (un temporizador también), con lo
  último que Kino supo del destino (sin llamarlo). `!ready && !running` significa que su configuración se detuvo sin terminar
  (falló o el destino se apagó): ofrece iniciarla de nuevo.
- La persona tiene 120 s para responder; esos segundos no cuentan contra el límite de tu llamada (los 20 s de un
  `screenEvent`), y tu código tiene al menos 10 s después para seguir.
- Máximo 4 llamadas `setup` (cada intento cuenta) y 30 `setupStatus` en cualquier ventana de 10 s por plugin. Detecta con
  `typeof kino.plugins.setup === "function"`.

| `code` | Cuándo |
| --- | --- |
| `not_installed` | No hay un plugin de ese repositorio instalado, está apagado, o es 18+ y el tuyo no |
| `no_setup` | El destino no declara un bloque `setup` |
| `bad_request` | Una `input` que el destino no declara (o sobre un ajuste con `unlockWith`), un valor que no permite, `inputs` que no son un objeto, o tu propio repositorio |
| `refused` | La persona dijo que no |
| `permission_denied` | No es una llamada que la persona inició, o el destino es 18+ con el bloqueo 18+ cerrado |
| `busy` | Hay otra de estas preguntas en pantalla, o la configuración del destino ya corre y diste `inputs` |
| `rate_limited` | Más de 4 llamadas `setup` (o 30 `setupStatus`) en cualquier ventana de 10 s |
| `timeout` | Nadie respondió en 120 s, o tu llamada terminó mientras la pregunta estaba abierta |

## Flujos { #streams }

Un flujo es una suscripción **que es de Kino y depende de una de tus pantallas**. Nada corre en segundo plano cuando no hay
ninguna pantalla tuya abierta.

1. **Enciéndelo** con una marca de estado en tu respuesta: `{ state: { protocol: { tmdb: { trending: true } } } }`, es decir
   `state.protocol.<alias>.<flujo> = true`. `false` lo apaga. La clave `protocol` se reemplaza entera como cualquier otra
   clave del estado, así que manda todas tus marcas juntas cuando tienes más de una.
2. Mientras esa pantalla está **abierta, visible y con Kino al frente**, Kino llama a `proto_<puerta>_<flujo>(cursor)` del
   proveedor cada `everySeconds` (30 como mínimo, 60 si el proveedor no lo dijo), con el último cursor (`null` la primera vez).
3. Kino revisa cada ítem contra el `out` del flujo y descarta los que no cumplen.
4. Si hay ítems nuevos, tu `screenEvent` recibe el evento **`protocol`** con `arg` `{ alias, stream, items }`. Su respuesta se
   trata como la de un [tic de un temporizador `every`](screens.md#timers): solo se conservan `state`, `toast`, `close` y
   `config`.
5. Tres fallas seguidas apagan esa suscripción durante esta apertura de la pantalla. Nunca cuenta para «No responde».

| Regla | Número |
| --- | --- |
| Suscripciones vivas por plugin | 4 |
| Marcas que se leen de `state.protocol` | 16 |
| Consultas por puerta del proveedor | 8 en cualquier ventana de 10 s, compartidas por todos sus suscriptores (aparte de las 30 llamadas, así tus llamadas nunca dejan sin consultas a tus flujos) |
| Intervalo de consulta | `everySeconds` de 30 a 86.400; 60 por defecto |

Bueno saberlo:

- Cerrar la pantalla termina la suscripción; nada se guarda. Cuando Kino deja de estar al frente, se detienen todas.
- El cursor de un flujo se pierde cuando se va su último suscriptor: al volver, el proveedor se consulta otra vez desde
  `null`, y un lote ya entregado **puede volver a llegar**. Haz que tu manejador de `protocol` tolere repetidos (Cine Trivia
  solo muestra el título más nuevo).
- Un suscriptor que se suma a un flujo que otros ya comparten recibe solo lo consultado después de sumarse.
- Los flujos son para las pantallas de un plugin, no para una sesión del panel del reproductor.
- El cursor es asunto del proveedor: un desplazamiento, una fecha, la lista de ids ya entregados (TMDB guarda hasta 200 ids).
  Tiene que ser JSON, y pequeño: es parte de la respuesta del proveedor, que puede medir como mucho 64 KB **junto con los
  ítems**, y vuelve en cada consulta. Nunca guardes ahí los ítems mismos.

## Llamadas de texto en vivo: `"out": "stream"` { #stream-calls }

!!! note "Disponible desde Kino 0.9.99, aditivo"
    Sin `apiVersion` nueva. El consumidor lo detecta con `caps?.includes("doorStream")`.

Un proveedor puede declarar una llamada con `"out": "stream"` (el literal), por ejemplo
`"askStream": { "in": { "prompt": "string" }, "out": "stream" }`. Su exportación `proto_<puerta>_<llamada>(arg, ctx)` no responde
el texto sino **la petición** de un texto en vivo:

```js
export async function proto_ai_askStream({ prompt }) {
  return {
    request: { url: "https://api.example.com/chat", method: "POST",
      headers: { authorization: "Bearer " + key, "content-type": "application/json" }, body: JSON.stringify({ prompt }) },
    format: "sse",
    pick: "data.content",      // una ruta con puntos o una lista de nombres
  };
}
```

Las reglas son las del [`stream` de una pantalla](screens.md#stream) (https, GET o POST, cabeceras de texto). El consumidor **nunca**
la llama con `kino.plugins.call` (responde `not_declared`): la pantalla del consumidor la pide con
[`stream.door`](screens.md#stream-door) y Kino ejecuta la petición, con los `hosts` y el presupuesto de peticiones **del
proveedor**, pintando el texto en vivo. **La petición (url, cabeceras, cuerpo) nunca llega al consumidor** y Kino no la escribe
en el registro, así que el proveedor puede poner su propia llave en una cabecera. Siguen valiendo las demás reglas de una llamada:
`consumes`, proveedor instalado, nunca uno mismo, regla 18+, `in` revisado, 30 llamadas cada 10 s y 10 s para responder.

Un `kino.ai.ask` desde esta exportación cuenta contra el cupo del proveedor y necesita su aprobación `ai`
([cuándo se puede preguntar](jobs-and-shared.md#ai-when)).

## Errores { #errors }

`kino.plugins.call` se rechaza con un `Error` cuyo `code` es exactamente uno de estos:

| `code` | Cuándo | Qué debería hacer el consumidor |
| --- | --- | --- |
| `provider_missing` | El proveedor (el plugin de ese repositorio) no está instalado, está apagado o le falta configurarse, o es 18+ y tu plugin no | Mostrar la [puerta de instalación](#install-gate) (o «enciende TMDB») |
| `not_declared` | El alias no está en tu `consumes`, la llamada o el flujo no está declarado ahí, la puerta del proveedor no lo tiene, o la puerta es de tu propio plugin | Un error de tu manifiesto, o el proveedor quitó la llamada: regístralo, di «no disponible» |
| `bad_input` | Tu argumento no cumple el `in` de la llamada, no es JSON o pasa de 64 KB | Un error de tu código: revisa los tipos del proveedor |
| `bad_output` | La respuesta del proveedor no cumple `out`, no es JSON, pasa de 64 KB o lleva uno de sus secretos sellados | Un error del proveedor: muestra un error corto con «Reintentar» |
| `rate_limited` | Más de 30 llamadas en cualquier ventana de 10 s de tu plugin a una puerta de un proveedor (con el alias que sea) | Baja el ritmo; nunca reintentes en bucle |
| `timeout` | El proveedor tardó más de 10 s | Ofrece «Reintentar» |
| `provider_failed` | El proveedor lanzó un error, o no exporta `proto_<puerta>_<llamada>` | Ofrece «Reintentar»; si sigue fallando, el problema es del proveedor |

En un `job` en segundo plano, `kino.plugins.call` se rechaza con `not_allowed` en un Kino anterior a 0.9.94 (apiVersion 35, que lo permite) y siempre en un `job` por perfil de un perfil que no es el activo. El rechazo es un `Error` normal: espera
siempre la llamada con `await` dentro de `try`/`catch`, y muéstrale a la persona una frase tuya, en español y en inglés, nunca
el código pelado.

```js
try {
  const list = await kino.plugins.call("tmdb", "search", { q });
  return { state: { results: list } };
} catch (e) {
  if (e.code === "provider_missing") return { state: { needsTmdb: true } };      // la pantalla dibuja el botón de instalar
  return { toast: { text: "TMDB no respondió, intenta otra vez", textEn: "TMDB did not answer, try again" } };
}
```

## Límites { #limits }

| Qué | Límite |
| --- | --- |
| Puertas por proveedor | 4 |
| Llamadas / flujos por puerta | 16 / 8 |
| `summary` de una puerta | 120 caracteres |
| Nombres (puerta, llamada, flujo, alias) | `^[A-Za-z][A-Za-z0-9]{0,31}$` |
| Nombres de tipo | `^[A-Z][A-Za-z0-9]{0,31}$` |
| Entradas de `consumes` | 8; cada una declara como mucho 16 llamadas y 8 flujos |
| Petición y respuesta | JSON, máximo 64 KB (65.536 bytes UTF-8) cada una |
| Tiempo por llamada | 10 s |
| Llamadas | 30 en cualquier ventana de 10 s, por consumidor y puerta del proveedor |
| Intervalo de un flujo | `everySeconds` de 30 a 86.400, 60 por defecto |
| Suscripciones vivas | 4 por consumidor; se leen 16 marcas del estado |
| Consultas | 8 en cualquier ventana de 10 s por puerta del proveedor |
| Dónde | pantallas y las demás exportaciones; un `job` en segundo plano solo desde Kino 0.9.94 (apiVersion 35: cada `call`, `callAll` y `providers` es una de las peticiones de la ejecución; un Kino anterior responde `not_allowed`); nunca `sign()` |

Los mismos números están en [Límites y trampas del motor](engine-limits.md#limits).

## Un plugin que solo provee { #provides-only }

Un plugin cuyo **único** propósito es abrir puertas no necesita nada más: `apiVersion` 20, un `provides` no vacío, ninguna
capacidad (el campo `capabilities` puede faltar) y ningún ajuste. Ese plugin **solo provee** y puede declarar `"hosts": []`.
No reproduce nada, no es una fuente y no aparece en la búsqueda ni en Inicio. Con `"hosts": []` su hoja de consentimiento no
reclama red ni papel alguno, y su tarjeta de instalado dice que no se conecta a internet: llega al mundo solo a través de los
servicios de Kino, como [`kino.tmdb`](kino-api.md#tmdb). `node sdk/init.mjs mi-proveedor --kind provider` crea uno, con su
prueba.

**No existe un campo `providesOnly`**: Kino lo deduce de esas condiciones, y `node sdk/validate.mjs` avisa si escribes uno.

```json
{
  "id": "movie-facts",
  "name": "Movie Facts",
  "version": "1.0.0",
  "apiVersion": 20,
  "entry": "plugin.js",
  "hosts": [],
  "provides": {
    "facts": {
      "summary": "Datos cortos de una película",
      "calls": { "forMovie": { "in": { "tmdbId": "number" }, "out": "string[]" } }
    }
  }
}
```

- **Un proveedor que necesita `kino.fetch`** (su propia API en vez de un servicio de Kino) pone esos hosts en `hosts`, como
  cualquier plugin. Eso no le quita la condición: sin capacidades ni ajustes sigue siendo un plugin que solo provee (no tiene
  que escribir `resolve`, `search` ni `home`), pero su hoja de consentimiento ahora muestra esos hosts.
- Si declaras cualquier capacidad o cualquier ajuste, o pones `provides` por debajo de `apiVersion` 20, vuelven las reglas de
  siempre (`resolve` y `search` o `home`, al menos un host...).
- El otro lado tiene la misma libertad: un [consumidor solo de pantalla](#consumer-hosts) (un `consumes` no vacío,
  `capabilities` exactamente `["screen"]`) también puede declarar `"hosts": []`.

## Kino anteriores: `apiVersion` 20 o `enhancements["20"]` { #versions }

| Cómo lo declaras | En Kino 0.9.81 o más nuevo | En un Kino anterior |
| --- | --- | --- |
| `"apiVersion": 20` con `provides` / `consumes` en el nivel principal | Funciona | El plugin no se instala («Este plugin necesita una versión más nueva de Kino») |
| Un `apiVersion` más bajo con `provides` / `consumes` en el nivel principal | **Se rechaza**: `The "provides" block needs apiVersion 20` | Se ignora |
| Un `apiVersion` más bajo con `"enhancements": { "20": { "provides": … } }` | Funciona: el bloque se mezcla y se revisa como `apiVersion` 20 | El bloque se ignora; el plugin se instala y funciona como antes |

- Un **proveedor** que ya tiene usuarios debería usar `enhancements["20"]` (como TMDB): nadie se queda sin el plugin.
- Un **consumidor** que solo tiene sentido con su proveedor puede declarar `apiVersion` 20 (como Cine Trivia). Un consumidor
  que tiene otros usos puede poner `consumes` en `enhancements["20"]` y esconder la función con
  `typeof kino.plugins === "object"`.
- `recommends` e `installed` no tienen `apiVersion` propio (Kino 0.9.81 los lee con cualquier `apiVersion`, un Kino anterior
  los ignora); `go.installPlugin` vale desde `apiVersion` 19 (por debajo, Kino lo descarta y lo registra).
- Un bloque dentro de `enhancements` que rompe una regla se descarta y se registra, nunca rechaza tu plugin: corre
  `node sdk/validate.mjs .`, que lista cada descarte. Más en [Pantallas sin subir tu apiVersion](enhancements.md).

## Lo que ve la persona { #what-people-see }

- **En la hoja de instalación del consumidor**, una línea informativa normal por cada puerta que usa, sin rojo y sin
  interruptor: «Usa datos de TMDB (Movie records from TMDB)» («Uses data from TMDB (Movie records from TMDB)» en inglés): el
  `name` del proveedor y el `summary` de la puerta. Si el proveedor todavía no está instalado, la línea nombra su repositorio
  («Usa datos de kinotvapp/kino-plugin-tmdb»).
- **En una actualización** que agrega una puerta a `consumes`, la línea sale marcada como nueva (también en el aviso de una
  actualización que Kino aplicó por su cuenta).
- **No hay pregunta por llamada.** Tener el proveedor instalado es el consentimiento.
- **Nada se instala en silencio.** Un consumidor solo puede mostrar un botón [`go.installPlugin`](screen-forms.md#go-install-plugin);
  Kino abre su propia hoja de instalación con las líneas de consentimiento del proveedor, y solo el Instalar de la persona lo
  instala.
- **En su tarjeta de Plugins**, un consumidor solo de pantalla con `"hosts": []` y sin ajustes dice que no se conecta a
  internet; con cualquier ajuste, no.
- **Quitar al proveedor** solo hace que sus puertas respondan `provider_missing`; los consumidores no cambian ni se desinstalan.
- **No hay nada nuevo que sincronizar**: el protocolo no guarda nada. Guarda tu propio estado en `kino.storage` o `kino.shared`
  como siempre.

## Seguridad y privacidad { #security }

!!! warning "Tus argumentos le llegan al proveedor"
    La línea de consentimiento dice que el consumidor usa los datos del proveedor; no dice nada de lo que el consumidor
    **manda**. Cada argumento de cada llamada le llega al proveedor, que puede mandarlo a sus propios `hosts` (o a cualquier
    host público, con `"fetchHosts": "any"`). Nunca pongas en un argumento lo que no le darías al autor del proveedor: ni
    tokens, ni contraseñas, ni nada que la persona escribió en un campo privado.

- **18+:** un proveedor 18+ solo le responde a un consumidor 18+. Para cualquier otro plugin sus puertas responden
  `provider_missing`, así el contenido 18+ nunca pasa a un plugin que se muestra con el candado 18+ cerrado.
- **Los secretos sellados nunca pasan.** Una respuesta (o una consulta de un flujo) que lleva uno de los
  [secretos sellados](manifest.md#secrets) del proveedor, en cualquier forma, o una marca de secreto, es `bad_output`: la misma
  regla que aplica `kino.shared`.
- **Nada de llamarse a sí mismo.** Un plugin no puede usar su propia puerta: responde `not_declared` (la llamada se esperaría a
  sí misma hasta el tiempo límite). Dos plugins que usan las puertas del otro no deben llamar de vuelta desde dentro de una
  respuesta: la segunda llamada puede esperar a la primera hasta `timeout`.
- **No se amplían los hosts.** Recibir datos de un proveedor no le da al consumidor ningún host nuevo: lo que pide sigue
  limitado a sus propios `hosts` aprobados.
- **Solo sale lo declarado.** El proveedor decide en código qué responde; Kino descarta todo campo que la puerta no declara.
- **Repositorio, no id.** Un consumidor nombra a su proveedor por repositorio. Un plugin que copia el `id` del proveedor desde
  otro repositorio (o un fork) no es ese proveedor.

## Probar sin conexión con el kit { #kit }

**Empieza con una plantilla.** Las dos traen las formas correctas desde la primera línea y una prueba que pasa tal como salen:

```sh
node sdk/init.mjs mi-proveedor --kind provider
#   solo provee (apiVersion 20, "hosts": [], sin capacidades), puerta "quotes" con una llamada y un flujo, test/plugin.test.mjs
node sdk/init.mjs mi-consumidor --kind consumer --repo tu-usuario/kino-plugin-quotes --door quotes --call byId
#   un consumidor solo de pantalla con "hosts": [] (--host <un host del que de verdad descarga> agrega uno), la puerta de instalación, una sola barra compacta (mergeWithKinoBar + dense, un leading que cierra), una
#   ruta de detalle con atrás, un error por código, un interruptor de flujo y el foco de TV; test/provider es un proveedor
#   DE REEMPLAZO con los mismos nombres de puerta y llamada
node sdk/init.mjs --help
```

`--door`, `--call` y `--stream` (por defecto `quotes`, `byId`, `latest`) reciben **los nombres de la puerta real**, también
para un proveedor, para que el consumidor, su reemplazo y el proveedor coincidan. `test/provider` es un **reemplazo**, no el
proveedor real (su `README.md` lo dice): cámbialo por una copia del proveedor real (los mismos nombres de puerta, llamada y
flujo, y los mismos tipos), y después ajusta el argumento y los campos que lee tu código, y la prueba de la plantilla. La
`description` del consumidor sale como un `TODO:` en español para reescribir, y `screen.labelEn` como una etiqueta en inglés (el
nombre de la puerta: revísala).

Después copia el kit junto al plugin nuevo: `sdk/` **sin `sdk/test/`** y `contract.json` (los dos obligatorios; `kino.d.ts` es
opcional, solo para los tipos de tu editor: el kit nunca lo lee; mira [Probar en local](test-locally.md#copy-the-kit)), y
cambia el relleno `your-user/...` de la plantilla por el repositorio real del proveedor. El `"hosts": []` del consumidor no es
un relleno: déjalo vacío salvo que la pantalla descargue algo propio.

**Un proveedor solo**, sin consumidor: `proto` manda una llamada o una consulta por las revisiones de la app (el argumento,
estricto contra `in`; la respuesta, flexible contra `out`) y con sus códigos de error:

```sh
node sdk/run.mjs ./mi-proveedor proto quotes.byId '{"id":1}'    # una llamada: imprime la respuesta revisada
node sdk/run.mjs ./mi-proveedor proto quotes.byId '{"id":"1"}'  # ✗ bad_input: $.id: expected number
node sdk/run.mjs ./mi-proveedor proto quotes.latest             # la primera consulta de un flujo (cursor null): imprime { items, cursor }
node sdk/run.mjs ./mi-proveedor proto quotes.latest '2'         # la siguiente, desde el cursor que imprimió la anterior
```

Código de salida 0 con la respuesta en stdout; 1 con `✗ <código>: <mensaje>` en stderr cuando Kino rechazaría la llamada (si tu
exportación lanzó un error, su propio mensaje sigue en una línea `·`: el consumidor nunca lo ve); 2 para un comando mal escrito
(una puerta o llamada que no existe, y las lista; un JSON que no se puede leer; una carpeta sin `provides`).

**Un consumidor con su proveedor.** `--provider <carpeta>` (se puede repetir) carga el proveedor en su propio sandbox y responde
cada `kino.plugins.call` con sus exportaciones; sin él, toda llamada se rechaza con `provider_missing`. Pásale `installed`
también a `screenEvent`: un consumidor con puerta de instalación no hace nada mientras está en `false`.

```sh
I='{"installed":{"kinotvapp/kino-plugin-tmdb":true}}'
node sdk/run.mjs ./cine-trivia screen                                    # la puerta de instalación: cada entrada de recommends es false
node sdk/run.mjs --context "$I" --provider ../kino-plugin-tmdb ./cine-trivia screen
node sdk/run.mjs --context "$I" --lang en --provider ../kino-plugin-tmdb ./cine-trivia screen   # los textos en inglés
node sdk/run.mjs --context "$I" --device tv --provider ../kino-plugin-tmdb ./cine-trivia screen
node sdk/run.mjs --context "$I" --provider ../kino-plugin-tmdb ./cine-trivia screenEvent play
# un flujo: una consulta, enviada como el evento "protocol" { alias, stream, items }; --cursor consulta desde un cursor dado
node sdk/run.mjs --context "$I" --state '{"protocol":{"tmdb":{"trending":true}}}' --provider ../kino-plugin-tmdb ./cine-trivia screenEvent protocol tmdb.trending
node sdk/run.mjs --context "$I" --cursor '[603]' --provider ../kino-plugin-tmdb ./cine-trivia screenEvent protocol tmdb.trending
```

- **Lee stderr.** Una línea `· dropped: …` es un nodo que Kino no dibujaría. El código de salida sigue en 0 aunque se descarten
  nodos, así que una corrida limpia es una sin líneas `dropped`. `node sdk/run.mjs` sin argumentos imprime todos los comandos.
- **`--cursor`** te deja mandar un cursor que el proveedor ya devolvió, para ver qué hace tu manejador de `protocol` con un lote
  que quizá ya vio (Kino puede reenviar ítems después de volver).
- **Qué códigos de error puede provocar el kit.** Con una carpeta de proveedor real, solo dos: `provider_missing` (corre sin
  `--provider`) y `provider_failed` (una llamada en la que el proveedor lanza un error, como un id que no tiene); `proto` también
  muestra `bad_input` con un argumento equivocado. `not_declared`, `bad_output`, `rate_limited` y `timeout` necesitan un
  manifiesto roto, un proveedor roto o tiempo real, así que prueba que tu pantalla **dibuja** cada uno poniendo el código en el
  estado: `node sdk/run.mjs --context "$I" --state '{"error":"rate_limited"}' . screen` (y un código inventado, para tu frase por
  defecto).
- **Revisar que una propiedad se acepta.** El árbol que se imprime es el revisado y no repite cada bandera (el `dense: true` de
  un `AppBar`, por ejemplo, no sale). Un valor equivocado sí: `dense: "yes"` imprime
  `· dropped: screen: appBar dense "yes" is not true or false, ignored`. Así que una corrida sin líneas `dropped` quiere decir que
  se aceptaron todas las propiedades; `--raw` imprime el árbol tal como lo devolvió tu plugin. La app dibuja `dense` en un
  teléfono (4 dp arriba y abajo de la fila de la barra) y lo ignora en la TV y en un panel del reproductor ([Una sola barra
  compacta](screen-components.md#one-compact-bar)).
- **El kit ignora `repo`.** No tiene repositorios, así que atiende cada entrada de `consumes` con el **primer proveedor que tiene
  esa puerta**; la app compara el `repo` de la entrada. Revisa a mano que `repo` sea el `dueño/nombre` exacto del repositorio de
  GitHub del proveedor (abre `https://github.com/<dueño/nombre>`), el mismo texto en `recommends` y en la clave que tu código
  lee de `installed`.
- Los servicios propios del proveedor funcionan como siempre en el kit: TMDB necesita `KINO_TMDB_KEY` o un
  `KINO_TMDB_FIXTURE` para `kino.tmdb` ([Probar en local](test-locally.md#kino-services)).
- **`node sdk/validate.mjs <carpeta>`** lee `provides` y `consumes` (en el nivel principal y en `enhancements`) igual que la
  app. **Falla** (`✗`, salida 1) cuando una llamada o un flujo declarado no tiene su exportación `proto_<puerta>_<nombre>` (Kino
  lo instala, pero toda llamada de un consumidor a eso responde `provider_failed`; el nombre distingue mayúsculas). **Avisa**
  (`!`, salida 0: lee cada aviso) cuando un repositorio consumido no está en `recommends` (la puerta de instalación nunca se
  abriría), cuando el `everySeconds` de un flujo está fuera de 30..86.400 (dice el valor que usa Kino), cuando el manifiesto
  tiene un campo `providesOnly` (no existe) y cuando una entrada de `hosts` es un relleno (`example.com`, `*.example.com`,
  `example.org`, `.test`, `.invalid`, `.example`; a un consumidor solo de pantalla le dice que no declare ninguno, mira [los
  `hosts` del consumidor](#consumer-hosts)).
- En tus propias pruebas, `createProtocolCaller` y `createKino(manifest, { protocol })` de `sdk/protocol.mjs` te dan el mismo
  intermediario.
- `--provider` y `sdk/protocol.mjs` son del kit de Kino 0.9.81, y `proto`, `--cursor`, `--lang` e `init.mjs --kind` de sus
  copias más recientes. Si `run.mjs` o `init.mjs` no conoce alguno, o `validate.mjs` no conoce `provides`, tu copia de `sdk/`,
  `contract.json` y `kino.d.ts` es más vieja: reemplaza las tres desde
  [kinotvapp/kino-plugin-sdk](https://github.com/kinotvapp/kino-plugin-sdk) (nunca calles el error quitando los bloques).

!!! warning "Lo que solo revisa la app"
    El kit **no** aplica la regla 18+, ni el rechazo de secretos sellados en las respuestas, ni el rechazo de llamarse a sí
    mismo, y no compara `repo`: eso necesita los plugins instalados, y solo Kino los tiene. Antes de publicar, instala los dos
    plugins en Kino 0.9.81 o más nuevo y prueba el flujo real: la puerta de instalación, una llamada, el interruptor del flujo
    y quitar al proveedor. Más en [Lo que el kit no puede copiar](engine-limits.md#kit-protocol).

## Listas de revisión { #checklists }

**Proveedor**

- `provides` en el nivel principal con `"apiVersion": 20`, o en `enhancements["20"]` para conservar tu `apiVersion`.
- Una exportación por llamada y por flujo: `proto_<puerta>_<nombre>`, escrita exactamente como en el manifiesto (mayúsculas
  incluidas).
- Cada respuesta cumple `out`; un flujo responde `{ items, cursor }`.
- Nada privado en las respuestas ni en los mensajes de error; ningún secreto sellado en ninguna respuesta.
- Un `summary` corto que la persona entienda; la puerta descrita en tu README.
- Después de publicar, los cambios solo agregan (llamadas nuevas, campos opcionales); un cambio que rompe va en una puerta
  nueva.
- `node sdk/validate.mjs .` no muestra ningún `✗` (falta una exportación `proto_` = falla) y leíste cada `!`.
- Cada llamada probada con `node sdk/run.mjs . proto <puerta>.<llamada> '<json>'` (también con un argumento malo), cada flujo
  con `proto <puerta>.<flujo>` y otra vez desde el cursor que imprimió.
- Un plugin que solo provee no tiene capacidades, ni ajustes, ni un campo `providesOnly`; sus `hosts` son `[]` o los reales que
  necesita su `kino.fetch`.

**Consumidor**

- `consumes` con el `repo` exacto del proveedor, la `door` y solo las llamadas y los flujos que usas.
- El mismo repositorio en `recommends`, y una pantalla de instalación con `go.installPlugin` mientras `installed[repo]` no
  sea `true`.
- Cada `kino.plugins.call` dentro de `try`/`catch`, con un mensaje en español y en inglés por caso; nada de reintentos en
  bucle.
- Los argumentos no llevan nada que el autor del proveedor no deba ver.
- Ninguna llamada desde un `job` en segundo plano.
- Un manejador de `protocol` que tolera ítems repetidos (pruébalo con `--cursor`).
- `hosts` es `[]` en un consumidor solo de pantalla (solo `screen`, un `consumes` no vacío), o los hosts reales a los que llega
  su propio `kino.fetch`; nunca `example.com` ni otro relleno.
- `node sdk/validate.mjs .` no muestra ningún `!` sobre `recommends`; tu `repo` revisado a mano (el kit lo ignora).
- La pantalla dibujada con `installed` en `true` y en `false`, con `--lang en` y con `--device tv`, sin líneas `dropped`.
- Probado con `--provider` en el kit, y en la app con el proveedor real instalado, apagado y quitado.
