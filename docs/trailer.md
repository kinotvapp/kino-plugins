# Tráiler del título (`trailer`, apiVersion 40) { #trailer }

!!! note "Disponible desde Kino 1.0.0"
    `trailer` es de `apiVersion` 40 y llega con Kino 1.0.0. Puedes declarar `"apiVersion": 40` (un Kino anterior rechaza el
    plugin con «Este plugin necesita una versión más nueva de Kino») o, mejor, conservar tu `apiVersion` y ofrecerlo con
    [`enhancements["40"]`](enhancements.md): un Kino anterior lo ignora y tu plugin sigue funcionando igual.

`trailer` deja que tu plugin le entregue a Kino un **tráiler para la página de un título**. Cuando la persona abre una
película o una serie de tu plugin, Kino le pregunta `trailer(ref)` en segundo plano, junto a todo lo demás que pide para esa
página; si respondes con al menos una fuente válida, la página muestra un botón **Ver tráiler** que lo reproduce en una ventana
encima de la página (en el teléfono y en la TV). Al cerrarla («Cerrar tráiler») la persona sigue en la misma página.

- No tiene línea de consentimiento ni pide aprobación: solo responde direcciones de tus propios `hosts`.
- Es una capacidad con export: declararla exige exportar `trailer` del archivo de entrada.
- Va junto a las capacidades de un plugin cuyos títulos tienen página (los que lista con `search`, `home` o `browse`).

## Declararla { #declare }

Con tu `apiVersion` de siempre, en un bloque de `enhancements` (recomendado):

```json
{
  "id": "mi-catalogo",
  "name": "Mi catálogo",
  "version": "1.4.0",
  "apiVersion": 14,
  "entry": "plugin.js",
  "hosts": ["api.example.com", "cdn.example.com"],
  "capabilities": ["search", "home", "episodes", "resolve"],
  "enhancements": { "40": { "capabilities": ["trailer"] } }
}
```

O subiendo tu `apiVersion`:

```json
"apiVersion": 40,
"capabilities": ["search", "home", "episodes", "resolve", "trailer"]
```

## El export { #export }

```ts
export async function trailer(ref: string): Promise<KinoTrailer | null>
```

`ref` es **el ref propio del título**, el mismo que Kino le pasa a `details` (una película) o a `episodes` (una serie). Se
pregunta **una vez por película o por serie, nunca por episodio**.

```js
export async function trailer(ref) {
  const t = await kino.fetch(`https://api.example.com/title/${encodeURIComponent(ref)}/trailer`).then((r) => r.json());
  if (!t.videos?.length) return null;                     // sin tráiler: no hay botón, y nada más cambia
  return {
    sources: t.videos.map((v) => ({ url: v.url, height: v.height })), // varias alturas: Kino elige
    title: t.name,                                         // lo leen los lectores de pantalla («Ver tráiler: …»)
    thumbnail: t.poster,                                   // opcional
    durationMs: t.seconds * 1000,                          // opcional
    expiresInSeconds: 3600,                                // las direcciones firmadas caducan: Kino no reutiliza la respuesta después
  };
}
```

## Tráilers para títulos de otros plugins (`trailerByIds`) { #by-ids }

!!! note "Kino 1.2.0, que aún no se ha publicado"
    Sin `apiVersion` propio: un Kino anterior ignora el campo y solo te pregunta por tus títulos.

Un plugin que encuentra tráilers por id puede recibir preguntas sobre cualquier título, lo haya listado quien lo haya listado.
Di en el manifiesto, en el nivel superior, con qué ids los encuentra (`"imdb"`, `"tmdb"` o ambos):

```json
"enhancements": { "40": { "capabilities": ["trailer"] } },
"trailerByIds": ["imdb"]
```

El mismo export recibe entonces una de dos cosas: el `ref` de un título tuyo, siempre un texto, o `{ type, ids }` para un
título que listó otro plugin.

```js
export async function trailer(title) {
  // Another plugin's: { type: "movie", ids: { imdb: "tt0133093" } }
  const id = typeof title === "string" ? title : title.ids.imdb;
  const t = await kino.fetch(`https://api.example.com/title/${id}/trailer`).then((r) => r.json());
  return t.videos?.length ? { sources: t.videos.map((v) => ({ url: v.url, height: v.height })) } : null;
}
```

- **Cuándo.** En Inicio del celular, cuando la persona toca "Tráiler" en un título cuyo plugin no tiene tráiler o cuyo tráiler
  no se reprodujo (a API KIMDb se le pregunta antes que a ese plugin). No se pregunta nada por adelantado. La página de un título solo le pregunta al plugin que lo listó.
- **Qué recibes.** `type` (`movie` o `series`) y, en `ids`, solo los de tu lista que Kino conoce para el título (`imdb` es el
  `tt…` que trae su tarjeta o, si no, el de TMDB; `tmdb` un número). Siempre hay al menos uno, y nada sobre la persona.
- **A quién le pregunta.** A los plugins que declaran el campo, encendidos, configurados y no +18, salvo al que listó el
  título, en [el mismo orden que para todo lo demás](contract.md#whom-kino-believes), uno por uno, **8 s para todos juntos**. Un error, `null` o ninguna fuente válida pasan el
  turno y, tras el último, a YouTube. Responde `null` si no conoces el título.
- **La misma respuesta**, revisada igual: cada `url` en tus propios `hosts`. La ventana te nombra, o dice lo que diga el `from` de tu respuesta.
- El campo va con la capacidad `trailer` y nunca dentro de `enhancements`. Es una pista: nunca rechaza el plugin (Kino deja
  fuera un id que no conoce o algo que no es una lista, y `sdk/validate.mjs` avisa). No tiene línea de consentimiento.

## La respuesta { #answer }

`{ sources, headers?, thumbnail?, durationMs?, expiresInSeconds?, title?, from? }`. Los campos desconocidos se ignoran.

| Campo | Regla |
| --- | --- |
| `sources` | Obligatorio. De **1 a 8** entradas (las que sobran se descartan), cada una `{ url, mime?, height? }`. |
| `sources[].url` | Una dirección mp4 o HLS. Se revisa como la de un stream contra los `hosts` de tu plugin; una fuente mala se descarta y queda en el registro. |
| `sources[].mime` | Opcional. Por defecto sale de la dirección: `.m3u8` es HLS, cualquier otra cosa mp4. |
| `sources[].height` | Opcional. La altura en píxeles (`1080`, `720`, `480`…). |
| `headers` | Opcional. Las mismas reglas que los `headers` de un stream. |
| `thumbnail` | Opcional. Se revisa como la dirección de una imagen; si es mala, se descarta (el tráiler igual se ofrece). |
| `durationMs` | Opcional. La duración. |
| `expiresInSeconds` | Opcional. Kino no reutiliza la respuesta pasado ese tiempo: al pulsar **Ver tráiler** después, vuelve a preguntar una vez (y si eso falla, el botón desaparece). |
| `title` | Opcional. Lo leen los lectores de pantalla («Ver tráiler: &lt;title&gt;»). |
| `from` | Opcional (Kino 1.2.0, aún sin publicar; uno anterior lo ignora). De dónde sale el video, en una línea de máximo **24** caracteres. La ventana del Inicio del teléfono lo dice en lugar del nombre de tu plugin: `from: "IMDb"` se lee «Tráiler en IMDb». Cualquier otra cosa se ignora, con una línea en el registro. |

Los tipos están en [`kino.d.ts`](reference/index.md) (`KinoTrailer`, `KinoTrailerSource`) y el contrato en `contract.json`
(`trailer`, `timeoutsMs.trailer`).

## Cómo elige Kino la fuente { #pick }

Kino elige por tamaño:

- **720 px** de alto en la ventana del teléfono, **1080** en una TV y **480** en una red medida;
- nunca por encima de la altura de la pantalla;
- **HLS primero** cuando le das una fuente HLS.

Por eso conviene que des varias alturas: con una sola, Kino usa esa.

## Tiempos y fallos { #timing }

- Límite de **10 s** (`timeoutsMs.trailer`), en su **propio carril**: la llamada corre en un runtime aparte de tu plugin, así
  que nunca espera a tus otras llamadas (`details`, `episodes`, el `resolve` de la persona) ni las retrasa.
- **Un fallo no es nada**: un error, un tiempo agotado, `null` o ninguna fuente válida solo significan que no hay botón. La
  página del título queda como estaba, y Kino nunca dice «No responde» ni muestra un error por esto.
- Mientras suena el tráiler **no se registra nada**: ni progreso, ni historial, ni «Seguir viendo», ni kinos, ni el
  [`tracking`](contract.md#tracking) de ningún plugin.

## Buenas prácticas { #tips }

- Responde rápido. Si tu sitio necesita varias peticiones para encontrar el tráiler, guarda en `kino.storage` el resultado
  por `ref` para la próxima vez.
- Tus `sources` deben estar en tus propios `hosts`: una dirección de otro host se descarta.
- Si tu fuente de tráileres caduca (direcciones firmadas), di cuánto duran con `expiresInSeconds`.
- No hay comando del kit para `trailer` todavía: pruébalo en el aparato con el
  [modo desarrollador de plugins](dev-mode.md) y mira el registro con `adb logcat -s KinoPlugin/<id>`.
