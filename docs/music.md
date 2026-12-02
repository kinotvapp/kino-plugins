# Música y podcasts

Desde **`"apiVersion": 8` (Kino 0.9.54)** un plugin puede ofrecer audio junto al video (o en vez de
él): álbumes, listas y pistas, podcasts, audiolibros y programas de radio. Esta página es la versión
corta; cada regla, con sus valores exactos, está en el contrato:
[Música y podcasts](contract.md#music-podcasts).

## Los dos tipos { #kinds }

| `kind` | Qué es | Un "episodio" es |
| --- | --- | --- |
| `"music"` | un álbum, una lista o una sola pista | una pista |
| `"podcast"` | un programa (también de radio) o un audiolibro | un episodio o un capítulo |

Un ítem de audio va en `search`, `browse`, las filas de `home` y tu sección como cualquier otro ítem.
El campo opcional `artist` (solo en `music` y `podcast`, máximo 200 caracteres) es el artista, o quien
conduce o escribe: la página del álbum o del podcast lo muestra debajo del título.

## Cómo se reproduce { #play }

- **Con la capacidad `episodes`**, Kino llama `episodes(ref)` para **cada** ítem `music` y `podcast`:
  las pistas de un álbum, los capítulos de un audiolibro, los episodios de un programa, en tu orden.
  Tiene que responder por cada `ref` de audio, aunque sea una sola pista (una entrada): no hay forma de
  saltárselo ítem por ítem. El `ref` de cada entrada va a `resolve`.
- **Sin `episodes`**, el `ref` del propio ítem va directo a `resolve` y suena como una sola pista.
- El `Stream` es uno normal: audio progresivo (MP3, M4A, AAC, OGG) o un manifiesto HLS/DASH.

## Antes de declarar 8 { #version }

- Un Kino más viejo rechaza un plugin apiVersion 8 ("Este plugin necesita una versión más nueva de
  Kino"): declara 8 solo cuando devuelves ítems de audio o exportas [`details`](contract.md#details).
- Por debajo de apiVersion 8 un ítem `music` o `podcast` se descarta (con una línea en el registro); el
  resto de la respuesta se queda.
- Desde apiVersion 8, `details` es un nombre de export reservado: nunca exportes una función auxiliar
  llamada `details`.

## El plugin de audio de referencia { #reference }

[**Internet Archive Audio**](https://github.com/kinotvapp/kino-plugin-archive-audio)
(`kinotvapp/kino-plugin-archive-audio`, apiVersion 8): música libre, conciertos en vivo, audiolibros
y radio antigua de archive.org. Su `episodes` responde por cada álbum, audiolibro y programa (incluida
una sola cara de un disco de 78 rpm), y `resolve` ofrece cada formato de audio como una copia perezosa
con etiqueta. Parte de él para un plugin de audio; mira también [Plugins de ejemplo](examples.md).

Lo que recibe la persona en Kino 0.9.54 (portadas cuadradas, la página del álbum o del podcast, el
reproductor de audio, "Seguir escuchando", descargas y envío a la TV) está en
[el contrato](contract.md#music-podcasts).

## La cola de reproducción (`queue`) { #queue }

!!! note "Kino 0.9.93, apiVersion 32"
    `queue` es una capacidad declarativa de `"apiVersion": 32` (también vale en `enhancements["32"]`). Solo junto a `resolve`, así
    que solo un plugin que reproduce música o podcasts tiene cola.

Sin `queue`, tocar una canción reproduce esa canción y se acaba. Con ella, Kino lleva **una cola en memoria** para la sesión de
escucha (no se guarda al reiniciar ni se sincroniza), de la que es dueño el plugin cuya música suena: la pista que suena
(`current`), lo que viene (`upcoming`) y lo que ya sonó (`history`, la más vieja primero). Arranca con las pistas del álbum o del
podcast que suena, en tu orden. **Kino no dibuja la lista**: la muestras tú (tu panel, tu pantalla) y la editas con
`kino.player.queue`. Siguiente, anterior, la notificación y el fin de una pista siguen la cola.

Una pista en cola es una entrada de `episodes`: `{ ref, title?, artist?, still?, runtimeMinutes?, ids? }`. Kino le da a cada una un
`queueId`, que es lo que pasas a `remove`, `move` y `playAt`.

| Función de `kino.player.queue` | Qué hace |
| --- | --- |
| `list()` | `{ current, upcoming, history, upcomingTotal, historyTotal }`: una ventana de hasta 500 próximas y 100 ya sonadas |
| `add(tracks, { position })` | agrega pistas (hasta 50 por llamada); `position` es `"next"` o `"end"` (por defecto) |
| `remove(queueId)` | quita una pista próxima o ya sonada, no la que suena |
| `move(queueId, toIndex)` | mueve una pista próxima (0 suena después) |
| `playAt(queueId)` | reproduce esa pista ya |
| `clear()` | vacía lo que viene |

Cada escritura responde la cola nueva. Los errores son `not_allowed`, `not_playing`, `invalid_request`, `not_found` y `too_many`.
**Las escrituras solo valen dentro de una llamada que empezó la propia persona con una pulsación**: tu `screenEvent` (un toque o un
envío), tu `panelAction` o tu `playerSlotAction`; desde un job, un temporizador o un `playerEvent` se rechazan con `not_allowed`.

### `upNext({ current, queue })`: qué suena después { #up-next }

Cuando empieza la última pista y no queda nada próximo, Kino llama a tu export opcional `upNext` con `{ current, queue }` y agrega
al final lo que devuelvas; vuelve a preguntar cada vez que la cola se acaba, así un plugin puede ofrecer una radio sin fin:

```js
export async function upNext({ current }) {
  const r = await kino.fetch("https://api.example.com/similar/" + current.ref).then((x) => x.json());
  return { tracks: r.items.map((t) => ({ ref: t.id, title: t.name, artist: t.artist })) };
}
```

Kino conserva las primeras 50 pistas válidas. Una respuesta vacía (`null`, `{ tracks: [] }`) cuenta como vacía: tras 3 vacías o fallos
seguidos Kino deja de preguntar y la reproducción termina como sin cola. El plazo es de 20 s (`timeoutsMs.upNext` lo ajusta) y sus
fallos nunca marcan tu plugin como «No responde». Tu `playerEvent` también recibe `trackChanged` y `queueChanged`.

**Consentimiento.** La persona aprueba una línea simple («Podrá elegir qué suena después y añadir canciones a tu cola») al instalar,
y puede apagarlo en tu pestaña de Ajustes: sin él, `upNext` no se llama y `kino.player.queue` rechaza con `not_allowed`.
Prueba con `node sdk/run.mjs <carpeta> upNext <ref>`. El detalle completo y los límites: [`engine-limits`](engine-limits.md).
