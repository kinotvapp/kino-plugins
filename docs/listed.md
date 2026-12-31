# Aparecer en Kino

La gente consigue tu plugin de dos maneras:

- **Escribiendo su dirección.** En el celular: botón «Plugins» de la barra de abajo ▸ «Agregar plugins» ▸ **+**; en el televisor: Ajustes ▸
  Plugins ▸ **+**. Y ahí `usuario/repositorio`. Esto funciona siempre que el repositorio sea público.
- **Encontrándolo en la tienda, sin saber la dirección.** La tienda integrada, **Kino Plugins**, lista todos los repositorios de
  GitHub que tienen el topic `kino-plugin`. Esta página explica cómo entrar en esa lista.

Nadie aprueba los plugins uno por uno. Si cumples los cinco pasos, apareces. En el celular la tienda es una sola, con las pestañas
«Para ti», «Populares», «Categorías», «Instalados» y, cuando hay algo, «De terceros»; el televisor muestra «De Kino», «De la
comunidad» e «Instalados». También puedes publicar tu **propia tienda** con otra lista: [Tiendas de plugins](plugin-stores.md).

## Cómo se ve tu plugin en la tienda { #store-page }

En el celular, con Kino 1.3.0, cada plugin tiene **su página**: ícono, nombre y tipo; tres datos (firmado o sin firma, cuándo se
actualizó y la versión); el botón de instalar, que abre la hoja de permisos de siempre; tus fotos; la descripción; de qué
tienda viene; y «Parecidos».

- **Recomendados por Kino** tiene su propia sección. En «Populares» y en las categorías van al final.
- **La banda de arriba de «Para ti»** muestra hasta 6 plugins, entre los recomendados y los populares que tengan fotos propias
  (si no llegan a 3, se completa con carteles). Usa tu **primera** foto.
- **Sin fotos**, la tienda pone carteles de títulos del mismo tipo que traes. A un plugin que no trae títulos (radio,
  utilidades, temas) no le pone nada, y a uno +18 nunca se le muestran fotos, tampoco las suyas.

Para que las fotos se vean bien ([`screenshots`](manifest.md#screenshots)):

```json
"screenshots": ["previews/1.jpg", "previews/2.jpg"]
```

- **Verticales**: 1080 × 1350 funciona bien.
- **El título arriba.** La banda alinea la foto por arriba y tapa la parte de abajo con el nombre y el botón de tu plugin, así que
  lo importante va en el tercio de arriba.
- Hasta 8, idealmente de menos de 500 KB cada una: el teléfono las descarga mientras la persona mira la tienda.
- Una ruta es relativa a `kino-plugin.json` (letras, dígitos, `.`, `_`, `-` y `/`, con las mismas mayúsculas que el archivo); una
  dirección debe ser `https` de un sitio público, nunca una IP.
- Kino Plugins las lee al indexar tu repositorio: aparecen en su siguiente índice, sin subir de versión.
- Solo fotos que tengas derecho a publicar.

## Los cinco pasos { #steps }

### 1. Un repositorio público, creado con la plantilla (no un fork) { #public-not-fork }

- Crea el repositorio con el botón verde **Use this template → Create a new repository** de
  [kino-plugin-archive](https://github.com/kinotvapp/kino-plugin-archive) o
  [kino-plugin-own-server](https://github.com/kinotvapp/kino-plugin-own-server), y escoge **Public**.
  **Nunca uses el botón Fork**: Kino deja los forks por fuera de la lista. Un fork se reconoce porque
  debajo de su nombre dice "forked from …"; si el tuyo lo es, crea uno nuevo con la plantilla y pasa
  tus archivos.
- ¿Lo creaste privado? En tu repositorio: **Settings → General**, al final **Danger Zone → Change
  visibility → Change to public**. Un repositorio privado no se puede ni buscar ni instalar.

### 2. `kino-plugin.json` en la raíz y válido { #valid-manifest }

- Kino lee `https://raw.githubusercontent.com/<usuario>/<repositorio>/HEAD/kino-plugin.json`: el
  archivo tiene que estar en la **raíz** de la **rama principal** (un plugin en una subcarpeta se puede
  instalar escribiendo su dirección, pero no aparece en la lista).
- Revísalo con el kit: `node sdk/validate.mjs .` tiene que terminar en
  `✓ Kino would accept this plugin` y **sin** la línea "No aparecerá en la búsqueda de Kino" (esa línea
  sale cuando el manifiesto dice `"discoverable": false`).
- Declara el `apiVersion` más bajo que te sirva: con uno más nuevo que el Kino de la persona, no lo puede instalar.
- Un `id` tuyo: nunca el `archive-org` de la plantilla ni el de un plugin recomendado (son varias decenas:
  [cómo comprobarlo](publish.md#discovery-hidden)). Con un id ajeno tu plugin queda oculto.

### 3. Un buen nombre y una buena descripción, en el manifiesto { #name-description }

La tarjeta de tu plugin en Kino muestra el `name` y la `description` **de `kino-plugin.json`**, no los
de GitHub. Escríbelos en español, para la persona que va a escoger fuentes en su televisor:

- `name`: de 1 a 40 caracteres, corto y reconocible ("Cine clásico", no "my-plugin-v2").
- `description`: hasta 300 caracteres. Di qué hay (películas, series, anime, canales en vivo), de
  dónde sale y si pide algo (una cuenta, la dirección de un servidor). Sin descripción la tarjeta
  queda sin texto.

```json
"name": "Cine clásico",
"description": "Películas de dominio público de archive.org, con subtítulos en español cuando los hay. No pide cuenta."
```

Opcionales, pero ayudan a que la tarjeta se vea bien: `color` (`#RRGGBB`) e `icon` (un PNG cuadrado
de máximo 128 KB).

### 4. El topic `kino-plugin` y la descripción de GitHub { #topic }

El topic es **obligatorio**: es la única forma en que Kino encuentra un plugin. Ponlo en **el mismo
repositorio que tiene `kino-plugin.json`**.

**Con clics**, en la página de tu repositorio en GitHub:

1. A la derecha, en el recuadro **About**, toca el engranaje **⚙**.
2. En **Description**, escribe una línea que diga qué es ("Plugin de Kino: películas clásicas de
   archive.org").
3. En **Topics**, escribe `kino-plugin` y oprime Enter (queda como una etiqueta azul).
4. Toca **Save changes**.

**Con la terminal** (si tienes [GitHub CLI](https://cli.github.com/)):

```
gh repo edit USUARIO/REPOSITORIO --add-topic kino-plugin --description "Plugin de Kino: películas clásicas de archive.org"
```

Kino no lee la descripción de GitHub, pero ponla igual: es lo que ve quien llega a tu repositorio desde
[github.com/topics/kino-plugin](https://github.com/topics/kino-plugin) o desde una búsqueda de GitHub,
y una línea clara hace que más gente lo pruebe y le dé una estrella.

### 5. Compruébalo { #check }

1. **¿GitHub ve el topic?** Abre `https://api.github.com/repos/USUARIO/REPOSITORIO` en el navegador y
   busca `"topics"`: tiene que decir `"kino-plugin"`. También debe salir en
   [github.com/topics/kino-plugin](https://github.com/topics/kino-plugin).
2. **En la app.** Espera unos 15 minutos, abre la tienda (celular: botón «Plugins» ▸ «Agregar plugins»; TV: Ajustes ▸ Plugins),
   toca «Actualizar mis fuentes» y busca tu plugin por el nombre.

## Cuánto tarda y en qué orden sale { #timing }

La lista se rehace cada 10 minutos y Kino la lee como mucho una vez por hora, o al momento con «Actualizar mis fuentes»; detalle en
[Cuándo aparece](publish.md#discovery-search).

<span id="ranking"></span>El orden lo manda la **fiabilidad** (cuánto les falla a quienes lo usan); las estrellas de GitHub solo
desempatan, y los recomendados van en su propia sección ([En qué orden sale](publish.md#ranking)). Instalar cualquier plugin pasa
por la misma hoja de consentimiento: nada se instala solo.

## Si no aparece { #not-showing }

Recorre [«Mi plugin no aparece»: qué revisar](publish.md#troubleshooting); cada regla exacta, con sus
números, está en [Hazte encontrar](publish.md#get-found).
