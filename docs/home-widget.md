# Widget de la pantalla de inicio (`homeWidget`) { #home-widget }

!!! note "Kino 0.9.94, apiVersion 35"
    `homeWidget` es una capacidad de `"apiVersion": 35` (también vale en `enhancements["35"]`). No lleva línea de consentimiento:
    solo responde una lista de tus propios títulos.

Tu plugin puede alimentar el **único widget genérico** de Kino para la pantalla de inicio de Android (solo celulares, nunca una
TV). La persona agrega el widget desde el launcher y, en la pantalla de configuración de Kino, elige uno de sus plugins
instalados, activos y configurados que declaren `homeWidget`.

Declara la capacidad en el manifiesto y exporta `widget()`:

```js
export async function widget() {
  const hot = await kino.fetch("https://api.example.com/new").then((r) => r.json());
  return {
    title: "Nuevos capítulos",
    items: hot.slice(0, 6).map((t) => ({ title: t.name, subtitle: t.when, image: t.poster, backdrop: t.banner, ref: t.id, kind: "series" })),
  };
}
```

- `title`: el encabezado, de 1 a 40 caracteres (si falta o es más largo, Kino pone el nombre de tu plugin).
- `items`: **como máximo 6**. Cada uno lleva `title` (1 a 60), `ref` (1 a 4096, tu propio `ref`) y `kind` (`movie`, `series`,
  `live`, `music` o `podcast`); opcionales: `subtitle` (1 a 60), `image` (dirección **https** de hasta 2048 caracteres en un host que
  ya declaras en `hosts`), `backdrop` (imagen ancha 16:9 con las mismas reglas; sin ella se usa `image`) e `id`.
- Los textos son planos y cortos. **Nunca +18**: un ítem con `adult: true` se descarta siempre, y un plugin +18 no se ofrece para
  el widget («Plugin no disponible»).
- Kino llama `widget()` en segundo plano, como un job (20 s, nunca «No responde»): cada 2 horas con red y batería no baja, al
  abrir Kino (no más de cada 15 minutos) y cuando la persona toca el botón de actualizar. Un error o una respuesta vacía
  conserva la última buena. Cada imagen baja con las reglas de hosts de tu plugin (hasta 3 MB) y se reduce a 240 x 360 px (el
  `backdrop` a 640 x 360 px).
- Tocar un título lo abre en tu plugin como un `go.title` con el mismo `ref` y `kind`. Tocar el encabezado abre la pantalla de
  tu plugin, igual que el acceso directo de [`go.addShortcut`](screen-forms.md#go-add-shortcut). Si desinstalas el plugin, lo
  apagas, deja de declarar `homeWidget` o es +18, el widget dice «Plugin no disponible».

Pruébalo con `node sdk/run.mjs <carpeta del plugin> widget`: dice qué conservaría y qué descartaría Kino.
