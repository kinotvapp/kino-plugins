# Pantalla inmersiva, `insets`, `caps` y detalle de foco { #screen-immersive }

!!! note "Kino 0.9.94, apiVersion 35, aditivo"
    Todo lo de esta página es aditivo: una pantalla que no lo use sigue igual, y un Kino más viejo lo ignora. Antes de usarlo,
    pregunta a `caps` qué dibuja el Kino que corre tu plugin y, si falta, dibuja el diseño de siempre.

## `insets` y `caps` en el contexto { #insets-caps }

`screen` y `screenEvent` reciben dos campos nuevos:

- **`insets`**: `{ top, bottom, left, right }` en dp, el área segura (barra de estado, muesca, barra de gestos) que una pantalla
  de borde a borde debe dejar libre de controles. Siempre 0 en una TV, y `left` y `right` son siempre 0 en 0.9.94. Solo cuentan
  mientras tu raíz es inmersiva. Kino vuelve a llamar `screen` cuando cambian.
- **`caps`**: la lista de lo que este Kino dibuja, en este orden, cualquiera de `"immersive"`, `"focusDetails"`, `"searchHere"`,
  `"focusLogo"`, `"steadyTimers"` (Kino 0.9.97), `"stream"`, `"lifecycle"`, `"doorStream"` (Kino 0.9.99), `"adultUnlock"`
  (Kino 1.0.0) y `"updateResolver"` (Kino 1.2.0); un plugin de apiVersion 44 recibe además `"drawing"` ([Dibujo](screen-reference.md#drawing)) y `"fonts"`
  ([Tu propia fuente](screen-reference.md#own-font)), desde Kino 1.2.0. Detecta con `caps?.includes("immersive")`; en un Kino viejo el campo no existe.
- **`adultsUnlocked`** (Kino 1.0.0): si el candado +18 propio de Kino está abierto ahora para el perfil. Léelo como
  `adultsUnlocked === true` y pide el código con [`go.adultUnlock`](screen-forms.md#go-adult-unlock).

En el kit, `insets` es todo 0 y `caps` es `[]` hasta que pasas `--context '{"caps":["immersive"],"insets":{"top":37,"bottom":24,"left":0,"right":0}}'`.

## Pantalla inmersiva (`Scaffold.immersive`) { #immersive }

```json
{ "type": "Scaffold", "immersive": true, "body": { "type": "Column", "padding": 16, "children": [ ... ] } }
```

Solo en el `Scaffold` raíz (en otro lugar se ignora, con registro). Kino no dibuja su barra de título y tu árbol va de borde a borde:

- En un celular queda bajo la barra de estado y la de gestos: deja tus controles fuera de `insets`.
- Kino **siempre** dibuja su propio botón Cerrar flotante (40 dp, translúcido, arriba al final): no dibujes uno y deja libre esa
  esquina (unos 56 dp en un celular, unos 64 dp desde el borde derecho en una TV). En una TV es la última parada del D-pad.
- Kino fuerza los iconos claros de la barra de estado: mantén oscura la franja de arriba.
- Se oculta la campanita de avisos de la pantalla, `AppBar.mergeWithKinoBar` se ignora y Atrás cierra como siempre.

Si `caps` no lo incluye, dibuja un `AppBar` con `mergeWithKinoBar` ([una sola barra compacta](screen-components.md#one-compact-bar)).

## Detalle de foco en la TV (`focusData` y `focusSlot`) { #focus-details }

Con `caps` que incluye `"focusDetails"`, en una TV la pantalla sigue el D-pad **sin llamarte**. Da a cada nodo que toma foco un
`focusData` y marca con `focusSlot` los nodos que lo muestran:

```json
{ "type": "Column", "children": [
  { "type": "Image", "focusSlot": "backdrop", "fit": "cover" },
  { "type": "Image", "focusSlot": "logo" },
  { "type": "Text", "focusSlot": "title" },
  { "type": "Text", "focusSlot": "subtitle" },
  { "type": "ElevatedButton", "labelText": "Ver", "labelTextEn": "Watch", "focusSlot": "play" },
  { "type": "Row", "children": [
    { "type": "titleCard", "key": "a", "ref": "movie/1", "kind": "movie", "title": "Uno",
      "focusData": { "backdrop": "https://img.example.org/1.jpg", "logo": "https://img.example.org/1-logo.png",
                     "title": "Uno", "subtitle": "2024", "ref": "movie/1", "kind": "movie", "id": "m1" } } ] }
] }
```

- `focusData`: `{ backdrop?, logo?, title?, titleEn?, subtitle?, subtitleEn?, ref?, kind?, id?, adult? }`. Título hasta 200 y
  subtítulo hasta 300 caracteres.
- `focusSlot`: un `Image` `"backdrop"` o `"logo"`, un `Text` `"title"` o `"subtitle"`, y un botón `"play"` que manda
  `go.play` con el `ref`, `kind` e `id` del nodo con foco (sin `ref` y `kind` se dibuja apagado, y **reemplaza** su `onTap`).
- El fondo nuevo se carga primero y se funde en 250 ms; si falla se queda el último bueno. Un campo que omites conserva lo que
  mostraba el hueco; un nodo sin `focusData` no cambia nada. Los huecos empiezan con el primer `focusData` en el árbol, y eso es
  lo único que ve un celular.
- **Logo** (aditivo, `caps` con `"focusLogo"`): con `focusData.logo` el texto `"title"` no se dibuja; sin logo, el hueco no ocupa
  espacio y se ve el texto.
- `adult: true` se rechaza mientras el código +18 está bloqueado. Los elementos de un `titleRail` o `titleGrid` no llevan
  `focusData`: arma las filas de TV con nodos `titleCard`.

Sin `caps`, dibuja fijos el fondo y el texto del primer título, sin `focusData`.
