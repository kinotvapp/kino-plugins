# Secciones y portadas del Inicio (`homeSections`, apiVersion 44) { #home-sections }

!!! note "Necesita Kino 1.2.0 o posterior, que aún no se ha publicado"
    `homeSections` es de `apiVersion` 44. Declara `"apiVersion": 44`, o conserva el tuyo y ponlo en
    [`enhancements["44"]`](enhancements.md): un Kino anterior ignora ese bloque.

El Inicio del teléfono es una página por pestaña (Para ti, Películas, Series, Anime, Manga, Doramas, Infantil) que cada persona
arma pieza por pieza. Un plugin que declara `homeSections` ofrece piezas propias: **secciones** (un top diez, una tarjeta que
cambia cada día, una fila) y **portadas** (lo primero que muestra una pestaña), dibujadas con los nodos de una
[pantalla](screens.md). Ninguna entra sola: la persona la agrega en el editor del Inicio, bajo el nombre de tu plugin, y la
mueve o la quita como las de Kino. Solo en el teléfono: no en la TV, el escritorio ni la web. (El
[widget de la pantalla de inicio de Android](home-widget.md) es otra cosa.)

Puede ser tu única capacidad, o sumarse a un plugin que conserva su `apiVersion`, con la lista en el mismo bloque:
`"enhancements": { "44": { "capabilities": ["homeSections"], "homeSections": [ … ] } }`. Exportas `homeSection(context)` y, cuando
algo dentro de una sección te llama, `homeSectionEvent(event)`. Cuando las secciones son lo único que traes, declara
[`"devices": ["phone"]`](manifest.md#devices); un plugin así no tiene ícono entre los plugins de la persona, porque no habría
nada detrás: aparece en Ajustes ▸ Plugins.

## Un plugin completo { #example }

Un top diez con un filtro para dos pestañas y una portada para una. No tiene títulos propios: un toque abre la página de Kino
del título, con todas las fuentes que tenga la persona.

```json
{
  "id": "my-top", "name": "My top", "version": "1.0.0", "apiVersion": 44, "entry": "plugin.js",
  "hosts": ["api.example.com"], "capabilities": ["homeSections"],
  "homeSections": [
    { "id": "top", "title": "Top 10", "icon": "star", "tabs": ["movies", "series"] },
    { "id": "premiere", "kind": "cover", "title": "Estreno de la semana", "titleEn": "Premiere of the week", "tabs": ["movies"] }
  ]
}
```

```js
const api = (path) => kino.fetch(`https://api.example.com/${path}`).then((r) => r.json());
// A go never wakes your plugin: Kino opens the title by itself.
const open = (t) => ({ go: { titleByIds: { tmdb: t.tmdb, kind: t.kind, title: t.title } } });

export async function homeSection({ id, tab, state, lang }) {
  if (id === "premiere") {
    const [t] = await api(`premiere?lang=${lang}`);
    if (!t) return null;                                      // nothing this week: Kino's own cover is there
    return { ttlMinutes: 1440, root: { type: "heroCard", title: t.title, text: t.tagline, image: t.backdrop, height: 480, onTap: open(t) } };
  }
  const when = state.when ?? "today";
  const titles = await api(`top?kind=${tab === "series" ? "series" : "movie"}&when=${when}&lang=${lang}`);
  if (!titles.length) return null;                            // nothing today: the section is not there
  return {
    ttlMinutes: 180,                                          // good for three hours
    root: { type: "Column", gap: 12, children: [
      { type: "Column", padding: { x: 16 }, children: [
        { type: "Chips", key: "filter", value: when, onChanged: "filter", options: [
          { value: "today", label: "Hoy", labelEn: "Today" }, { value: "week", label: "Semana", labelEn: "Week" },
        ] },
      ] },
      // The margin inside what scrolls: the row starts where the rest does and leaves by the edge of the phone.
      { type: "SingleChildScrollView", direction: "horizontal", children: [
        { type: "Row", padding: { x: 16 }, gap: 12, crossAxisAlignment: "start", children: titles.slice(0, 10).map((t, i) => (
          { type: "Column", width: 120, gap: 4, onTap: open(t), children: [
            { type: "Image", url: t.poster, aspect: "2:3", radius: "medium", alt: t.title },
            { type: "Text", text: `${i + 1}. ${t.title}`, style: "caption", maxLines: 2 },
          ] })) },
      ] },
    ] },
  };
}

export async function homeSectionEvent({ name, value }) {
  return name === "filter" ? { state: { when: value } } : null; // a new state: Kino asks homeSection again
}
```

```sh
node sdk/validate.mjs .
node sdk/run.mjs . homeSection top --tab series
node sdk/run.mjs --state '{"when":"week"}' . homeSection top
node sdk/run.mjs . homeSection premiere --light
```

`run.mjs homeSection` imprime el árbol que Kino conserva, cada nodo y campo que descartó con su motivo y cuánto mide más o
menos de alto. Cambia `api.example.com` por tu servidor.

## El manifiesto { #manifest }

`homeSections` es una lista de 1 a 8 entradas. Va con la capacidad `homeSections`: cada una necesita a la otra.

| Campo | Regla |
| --- | --- |
| `id` | De 1 a 16 caracteres `a-z`, `0-9` y `-`, distintos entre sí. El arreglo de la persona lo recuerda: si lo cambias, la sección que tenía desaparece. |
| `title`, `titleEn` | De 1 a 40 caracteres; se muestra sobre la sección y en el editor. `titleEn` (opcional) cuando Kino está en inglés. |
| `tabs` | Dónde puede ir: al menos una de `foryou`, `movies`, `series`, `anime`, `manga`, `doramas`, `kids`. Una que este Kino no tiene se ignora; una sección que se queda sin ninguna no se ofrece. En `kids` Kino solo ofrece las de plugins para niños (`kids` o `infantil` en `categories`). |
| `kind` | `"section"` (por defecto) o `"cover"`, que ocupa el lugar de la portada de una pestaña. |
| `icon` | Opcional, uno de los nombres de [`screen.icon`](screens.md#manifest); representa la sección en el editor. |
| `header` | `false` cuando dibujas tu propio título (por defecto `true`: Kino escribe el tuyo, con su letra). Una portada nunca lo tiene. |
| `theme` | `"own"` la dibuja con los colores de tu [`theme`](section-theme.md); sin él, con los de la pestaña. |

Una entrada mala rechaza el plugin; una pestaña o un ícono que solo tiene un Kino más nuevo se deja fuera
(`sdk/validate.mjs` avisa). No pide aprobación ni agrega líneas a la hoja de instalación.

**Los márgenes son tuyos.** La sección se dibuja de borde a borde del teléfono, bajo un título que empieza a 18 dp como todo lo de
Kino. Pon `padding: { x: 16 }` en lo que deba alinearse con él y deja que una imagen o una fila que se desplaza de lado llegue al
borde. Un `titleRail` trae su propio margen: déjalo fuera de un `Column` con padding. El espacio entre una sección y la
siguiente lo pone Kino.

## Las dos llamadas { #exports }

**`homeSection(context)`** recibe `{ id, tab, state, lang, light, size, device }`: qué sección, en qué pestaña, su estado (lo guarda
Kino, como el de una [pantalla](screens.md#state)), `"es"` o `"en"`, si la página es clara (Manga lo es; elige tu imagen con eso),
las clases de ancho y alto y `"phone"`. Responde:

- `{ root, ttlMinutes }`: el árbol y por cuánto tiempo vale (de 15 a 1440 minutos; 60 si no lo dices). Hasta entonces Kino dibuja
  el que tiene.
- `null`: hoy no hay nada. La sección no aparece hasta la próxima vez (una portada le devuelve el lugar a la de Kino).

**`homeSectionEvent(event)`** recibe lo mismo que [`screenEvent`](screens.md#exports), más `id`, `tab` y `light`, y responde igual:
`state`, `toast`, `go`, un `dialog`... Con un `state` nuevo, Kino vuelve a llamar a `homeSection` y dibuja el árbol nuevo en su
lugar. `config` y `share` no hacen nada aquí. Un `toast` sale como aviso del Inicio, con tu ícono y tu nombre. El export es
opcional: un toque que es un `go` o una operación `ui` nunca llama a tu plugin y es lo más rápido. Prefiérelo.

**Adónde puede llevar un toque.** A todos los [`go`](screens.md#go) del panel del reproductor: un título (`titleByIds`, `title`,
`play`, `episode`), una búsqueda, una página tuya (`browse`, `section`, `categories`, `screen`), un enlace (`url`), `copy`, un canal
en vivo. Lo que cambia Kino o sus plugins se reserva para una pulsación en tu propia pantalla y aquí se descarta, con una línea en
el registro: `useTheme`, `setExperience`, `applyImageTheme`, `installPlugin`, `uninstallPlugin`, `plugin`, `addShortcut`,
`adultUnlock` y `updateResolver`. Mantener el dedo sobre una sección abre el editor del Inicio, así que un `onLongPress` nunca se
dispara.

**Lo que no recibe.** Nada de la persona: ni qué perfil usa, ni lo que vio o guardó, ni qué más muestra su Inicio, y no se entera
cuando agrega o quita una sección. En estas dos funciones `kino.library`, `kino.identity`, `kino.vault`, `kino.notifications` y
`kino.coins` rechazan con `permission_denied` y `kino.ai.ask` responde `refused`. Si la persona ya le dio uno de esos permisos al
plugin, úsalo donde siempre pudo (`home`, `screen`, un `job`), guarda el resultado en
[`kino.storage`](kino-api.md) y léelo aquí.

## Lo que cambia respecto a una pantalla { #differences }

- Las [propiedades de Dibujo](screen-reference.md#drawing) también funcionan, y no hay `caps` que consultar: todo Kino con
  secciones las tiene. Tu [fuente](screen-reference.md#own-font) no: una sección escribe con la letra de Kino.
- Es una pieza de una página que ya se desplaza, así que mide lo que mide su contenido, hasta el límite: lo que en una pantalla se
  desplaza hacia abajo (un desplazamiento, un `ListView`, un `titleGrid`) aquí se dibuja entero.
- Se descartan, con una línea en el registro (lo demás queda): `video`, `settings`, campos de texto (un `NumberStepper` conserva
  sus botones), ventanas declaradas (`AlertDialog`, `BottomSheet`, `PopupMenuButton`; el `dialog`, `sheet` o `menu` de una respuesta
  sí), `Scaffold` y `FloatingActionButton`. Todo eso es de tu pantalla, a un `go.screen` de distancia.
- Nada despierta tu plugin solo: el `every`, `lifecycle` y `layout` de la raíz no se leen, un `PageView` que gira solo
  (`autoPlayMs`) pierde su `onPageChanged` y no se envía el `onExpire` de un `QrImage`. Deja la carga de más
  (`onEndReached`) para un `titleRail`, cuyo final la persona alcanza desplazándose.

```json
{ "type": "Column", "gap": 8, "children": [
  { "type": "Row", "gap": 12, "crossAxisAlignment": "center", "onTap": { "go": { "titleByIds": { "tmdb": 10378, "kind": "movie", "title": "Big Buck Bunny" } } }, "children": [
    { "type": "Text", "text": "1", "style": "h1", "color": "primary" },
    { "type": "Image", "url": "https://peach.blender.org/wp-content/uploads/title_anouncement.jpg", "width": 120, "aspect": "16:9", "radius": "small", "alt": "Big Buck Bunny" },
    { "type": "Column", "flex": 1, "gap": 4, "children": [
      { "type": "Text", "text": "Big Buck Bunny", "style": "h4", "maxLines": 2 },
      { "type": "Text", "text": "Animación · 2008", "textEn": "Animation · 2008", "style": "caption", "color": "muted" }
    ] }
  ] }
] }
```

## Límites { #limits }

| Qué | Límite |
| --- | --- |
| Árbol | 150 nodos, 8 niveles |
| Títulos en un `titleRail` o `titleGrid` | 30 |
| Imágenes (`Image`, las dos de un `heroCard`, `CircleAvatar`; no el póster de un título) | 24 |
| Nodos que se animan (`animate`) | 6 |
| Respuesta, como JSON | 200.000 caracteres |
| Tiempo | 8 s por llamada |
| Alto | 640 dp, una portada 620; lo demás se corta, con «Ver más» para abrir la página de tu plugin cuando tiene una |

## Cuándo te llama Kino { #when }

El Inicio dibuja lo último que respondiste, guardado en el aparato, antes de llamar a nadie. Vuelve a preguntar cuando eso ya no
vale y la persona está cerca de la sección: en segundo plano (nunca dice "No responde"), de dos en dos y nunca antes de que la
portada esté. Un árbol nuevo no mueve lo que la persona está leyendo: entra cuando la sección está fuera de la vista, o de una vez
cuando responde a su propio toque. También vuelve a preguntar cuando cambian el idioma, el tema o tus ajustes. Después de `null`
pregunta otra vez en una hora.

**Cuando fallas** (un error, 8 s sin respuesta, un árbol sin nada que dibujar) la sección se queda como estaba, o no aparece si no
había nada guardado, y Kino reintenta a los 5 minutos y luego a los 10. Tras 3 fallas seguidas la deja quieta 24 horas. Mientras no tiene nada que dibujar, el editor dice que no respondió. Quedarse sin conexión no es una falla, ni responder `null`. Un toque que no respondes deja la sección como
estaba y lo dice con el nombre de tu plugin.

**Lo que se guarda.** Solo el árbol pedido con el estado vacío: lo que la persona cambió dentro dura mientras Kino está abierto. Las
secciones de un plugin +18 solo se ven con el código +18 abierto, nunca en `kids`, y nunca se guardan en el aparato.
