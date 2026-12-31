# Publicar tu plugin

## Para aparecer en la app, dos cosas { #appear-in-the-app }

La gente siempre puede instalar tu plugin escribiendo `usuario/repositorio`, o pegando la URL de su
`kino-plugin.json` ([más abajo](#manifest-url)). Para que **aparezca solo**
en la tienda de plugins de Kino, necesitas:

1. **El topic `kino-plugin` en el repositorio de GitHub.** Es la única forma en que la app descubre un
   plugin. Ponlo en el repositorio que tiene `kino-plugin.json` (About ▸ ⚙ ▸ Topics), y mantén el
   repositorio público y que no sea un fork.
2. **Una `description` en `kino-plugin.json`** (hasta 300 caracteres). Es el texto de tu tarjeta en la
   app; sin ella la tarjeta queda sin texto. (La descripción del repositorio de GitHub no la lee la
   app, pero ponla también, para quien abra tu repositorio.)

Un solo comando pone el topic y la descripción del repositorio:

```
gh repo edit OWNER/REPO --add-topic kino-plugin --description "Qué hace tu plugin, en una línea"
```

Paso a paso, con los clics exactos y cómo comprobarlo: [Aparecer en Kino](listed.md).

Después espera: la lista se rehace cada 10 minutos y Kino la lee como mucho una vez por hora, o al momento con «Actualizar mis
fuentes» ([Cuándo aparece](#discovery-search)). Si aun así no aparece, mira [«Mi plugin no aparece»](#troubleshooting).

1. **Crea un repositorio público de GitHub** y pon `kino-plugin.json` y tu archivo de entrada (por
   ejemplo `plugin.js`) en la raíz, más un `icon.png` opcional y un `README.md`. Agrega
   `.kino-storage.json` al `.gitignore`. (Un plugin también puede vivir en una subcarpeta; la gente
   escribe entonces `owner/repo/sub/dir`.)
2. **La gente lo instala** en Kino. En el celular: botón «Plugins» de la barra de abajo ▸ «Agregar plugins» ▸ «+». En el televisor:
   Ajustes ▸ Plugins ▸ «+». Ahí escriben `owner/repo` en el campo
   ("Escribe usuario/repositorio de GitHub o pega la URL del manifest (kino-plugin.json)") y tocando
   "Agregar". Para apuntar a una versión, escriben `owner/repo@v1.0.0`. Ponle tags a tus versiones para
   que la gente pueda fijarlas. También pueden pegar la URL de tu `kino-plugin.json` en GitHub, en
   raw.githubusercontent.com o en jsDelivr (`https://cdn.jsdelivr.net/gh/owner/repo@v1.0.0/kino-plugin.json`;
   jsDelivr necesita una ref exacta como `@main` o `@v1.0.0`, `@latest` es la rama por defecto y un
   rango como `@1` se rechaza): Kino convierte cualquiera de esas en la dirección del repositorio
   ([todas las direcciones que Kino acepta](index.md#what-a-plugin-is)).
3. **Un repositorio privado no se puede instalar.** Kino lee tus archivos desde
   `raw.githubusercontent.com` sin ninguna credencial, y GitHub responde "not found" para un
   repositorio privado. Haz público el repositorio, o el plugin no se puede instalar.
4. <span id="updates"></span>**Para sacar una actualización, sube `version`** (un `MAJOR.MINOR.PATCH`
   estrictamente mayor; un número igual o menor se toma como "ya está al día", así que un arreglo sin
   subir la versión nunca le llega a nadie). Kino busca actualizaciones máximo una vez al día por
   plugin, y cuando la persona toca "Buscar actualización". Desde Kino 0.9.50 también revisa todos los
   plugins instalados al abrir la app (máximo una vez cada 12 horas).
    - Si la versión nueva no agrega nada a `hosts`, `permissions`, `download`, `drm` ni un host
      `insecureHttp`, y necesita un `apiVersion` soportado, se instala en silencio.
    - Si `hosts` o `permissions` crecen, o el manifiesto declara por primera vez `download`, `drm`, o
      marca como `insecureHttp` un host ya aprobado, Kino **no** la aplica: el plugin muestra
      "Actualización disponible — requiere tu aprobación" y la persona ve lo nuevo (marcado "nuevo")
      antes de aceptar. Quitar cosas no necesita aprobación.
    - Un ajuste **obligatorio** nuevo no bloquea la actualización: se instala y el plugin muestra
      "Falta configurar" hasta que la persona lo llene.
    - Si la versión nueva necesita un `apiVersion` más alto del que soporta la app, la revisión dice
      "Este plugin necesita una versión más nueva de Kino" y la versión instalada sigue funcionando.
    - Mientras una actualización espera la aprobación, el botón «Plugins» (celular) y la entrada Plugins de Ajustes (TV) muestran una insignia con cuántas esperan, y una llamada fallida de ese plugin dice "Hay una
      versión nueva de &lt;nombre&gt;: actualízala en Ajustes ▸ Plugins" (en el celular, "… en Mis plugins (botón Plugins) ▸ Agregar
      plugins") en vez del error de siempre
      (le siguen ganando un host rechazado, tu [`userMessage`](contract.md#user-message) y
      `auth_required`). Kino nunca aprueba por la persona en esa revisión.
    - **Después de una actualización de Kino**, el primer arranque revisa de una vez cada plugin que
      estaba instalado y encendido. En esta versión (un interruptor de compilación que Kino apagará
      después), las actualizaciones que esperan aprobación se instalan entonces **sin preguntar**, una
      sola vez, y solo cuando se leen desde la dirección de instalación del propio plugin; un aviso de
      una sola vez, "Se actualizaron tus plugins", lista cada plugin y lo que puede hacer ahora (por
      ejemplo "Envía registros de errores a Kino"), con accesos a su pestaña en Ajustes, a desactivarlo
      y a desinstalarlo. Con el interruptor apagado, una hoja de una sola vez, "Hay actualizaciones de
      tus plugins", ofrece "Actualizar todos" y muestra cada hoja de consentimiento por turnos. Las
      actualizaciones siguientes de tu plugin siguen las reglas de arriba.
5. **Dale tiempo.** GitHub sirve los archivos raw con un caché de unos cinco minutos (medido:
   `cache-control: max-age=300`), así que un cambio que acabas de subir puede tardar eso en verse en
   una instalación o en una búsqueda de actualización.
6. **Conserva el `id` y la dirección.** Un `id` que ya está instalado desde otra dirección se rechaza
   ("Ya hay un plugin con ese id"), así que renombrar o mover tu repositorio lo vuelve otro plugin para
   la gente que lo instaló. Lo mismo vale para un plugin instalado desde la URL de su manifiesto: esa
   URL es su dirección.

La misma aprobación aplica a las otras adiciones que necesitan una línea en la hoja de
consentimiento: `channels` ([Canales en vivo](live-channels.md#en-vivo-tab)),
`"liveStreamHosts": "any"` ([Canales desde cualquier servidor](live-channels.md#live-stream-hosts)),
`"streamHosts": "any"` ([Reproducir desde cualquier servidor](manifest.md#stream-hosts)), `migrate`
([Pasar lo guardado](migrate.md)), `telemetry` o un paso de `true` a `"verbose"`
([Registro y telemetría](diagnostics.md#telemetry)), `"browser"` o un paso de `true` a `"pages"`
([Navegador oculto](browser.md#permission); también en la pasada automática después de actualizar
Kino) y `secrets` en un plugin que no tenía ([Secretos sellados](manifest.md#secrets); agregar, cambiar o quitar un
secreto después de eso no pregunta nada). Los hosts que la persona aprobó mientras tu plugin corría
([Un host que se te olvidó](contract.md#forgotten-host)) y el permiso amplio de video se conservan en
cada actualización. Un plugin con `secrets` solo se actualiza desde su rama principal, sin `@ref`.

### Compartirlo por la URL de su manifiesto { #manifest-url }

Desde la versión de Kino que sigue a la 0.9.49 también puedes compartir tu plugin como la URL `https` de su `kino-plugin.json`, en GitHub o en
cualquier otro servidor público (tu sitio, GitHub Pages, el `npm/` de jsDelivr); el archivo tiene que
llamarse exactamente `kino-plugin.json`, y `entry` e `icon` se leen a su lado. Un plugin alojado
**fuera de GitHub**:

- no puede usar [secretos sellados](manifest.md#secrets) (un manifiesto con `secrets` instalado desde
  una URL se rechaza) y siempre cuenta como **no firmado** (una [firma](signed.md) va amarrada a
  `owner/repo`);
- se actualiza igual (Kino vuelve a leer esa URL y aplica una `version` más alta, con las mismas
  aprobaciones), y esa URL es su identidad, así que no la muevas;
- **nunca sale en la tienda**: la lista solo busca repositorios de GitHub con el topic
  `kino-plugin`. Para que te encuentren, publica en GitHub con el topic.

Todas las reglas: [Instalar desde la URL del manifiesto](index.md#manifest-url).

## Antes de publicar { #checklist }

Revisa que:

- `node sdk/validate.mjs . --run <function> ...` pase con cada capacidad que declaras;
- `"entry"` (y `"icon"`) estén escritos **sin `./` al principio**: `"plugin.js"`, nunca `"./plugin.js"`.
  Kino 0.9.45 y anteriores lo rechazan y el plugin no se instala ([por qué](manifest.md#entry-dot-slash));
- si quieres que la gente sepa que es tuyo, [fírmalo](signed.md) (`apiVersion` 5, Kino 0.9.45+) y firma
  otra vez después de cada cambio en `plugin.js` o `version`; la clave privada nunca se sube;
- cada host con el que habla tu plugin (y cada host de stream y de subtítulos) esté en `hosts`,
  incluido el dominio pelado al lado de su forma `*.`;
- no haya ningún `throw` antes del primer `await` en una función que quien la llama envuelve en
  `try`/`catch` ([la trampa del rechazo](engine-limits.md#rejection-trap));
- tu archivo no use ninguno de los [globales que faltan](engine-limits.md#not-node);
- lo instalaste en Kino y busca, lista capítulos y reproduce.

## Hazte encontrar: aparece en la tienda { #get-found }

Kino trae una tienda integrada, **Kino Plugins** ([Tiendas de plugins](plugin-stores.md#kino-plugins)). Ella arma la lista con
todos los repositorios públicos de GitHub que tienen el topic `kino-plugin`; nadie los aprueba uno por uno. En el celular la tienda
es una sola, con las pestañas «Para ti», «Populares», «Categorías», «Instalados» y, cuando hay algo, «De terceros». El televisor
muestra «De Kino», «De la comunidad» e «Instalados».

> **Importante: sin el topic `kino-plugin`, Kino no encuentra tu plugin.** Ponlo en **el repositorio que contiene
> `kino-plugin.json`** (un error común: ponerlo en otro repositorio del mismo autor que solo guarda datos, como una lista `.m3u`).
> Compruébalo en 10 segundos:
>
> ```
> curl -s https://api.github.com/repos/OWNER/REPO | tr -d ' \n' | grep -o '"topics":\[[^]]*\]'
> ```
>
> Tiene que salir `"kino-plugin"` dentro de `topics`. Un `"topics":[]` vacío significa que Kino todavía no te ve.

!!! note "Kino 0.9.76 y anteriores"
    No usan la tienda: buscan en GitHub por su cuenta, ordenado por estrellas. Las reglas de abajo también les sirven.
    <span id="discovery-0954"></span>

### Cada requisito, uno por uno { #discovery-requirements }

| # | Requisito | La regla |
| --- | --- | --- |
| 1 | **Un repositorio público y que no sea un fork** | La búsqueda pide `fork:false`. Crea el tuyo con "Use this template" o desde cero, nunca con "Fork". |
| 2 | **El topic `kino-plugin`** | En el repositorio que tiene el `kino-plugin.json` (About ▸ ⚙ ▸ Topics, o `gh repo edit owner/repo --add-topic kino-plugin`). |
| 3 | **`kino-plugin.json` en la raíz, en la rama por defecto** | La lista lee `https://raw.githubusercontent.com/<owner>/<repo>/HEAD/kino-plugin.json`. Uno en una subcarpeta o en otra rama no se encuentra. |
| 4 | **Un manifiesto válido** | Máximo 16 KB, con `id` y `name`. La lista mira solo eso; al instalar Kino aplica [todas las reglas](manifest.md), así que pasa `node sdk/validate.mjs .`. |
| 5 | **Que no diga `"discoverable": false`** | Déjalo por fuera o ponlo en `true`. |
| 6 | **Un `id` tuyo** | Mira [Por qué un plugin válido igual puede quedar oculto](#discovery-hidden). |

La tarjeta muestra el `name` y la `description` (hasta 300 caracteres) de tu manifiesto, tu `icon` (un PNG cuadrado de máximo
128 KB) y, si las pones, tus [`screenshots`](listed.md#store-page). La descripción del repositorio en GitHub no la usa la tienda.

Un plugin cuyo `apiVersion` es más nuevo que el Kino de la persona puede aparecer, pero al instalarlo Kino responde «Este plugin
necesita una versión más nueva de Kino»: declara el número más bajo que te sirva.

### Cuándo aparece { #discovery-search }

- La lista (`index.json`) se rehace **cada 10 minutos**. GitHub tarda además unos 5 minutos en soltar la copia guardada del archivo.
- Kino la vuelve a leer **como mucho una vez por hora**, cuando sincroniza sus tiendas (por defecto cada 2 horas y solo con Wi-Fi)
  o al momento con «Actualizar mis fuentes».
- Entre una lectura y otra, cada sincronización también le pregunta a GitHub por los repositorios del topic con cambios recientes.
- GitHub indexa un topic nuevo, o un repositorio recién público, a su propio ritmo: normalmente minutos, sin plazo prometido.

### Si la lista no se puede leer o está vieja { #discovery-fallback }

Kino conserva lo que ya tenía (la primera vez, la lista que viene dentro de la app). En el celular, desde Kino 1.3.0, la persona
puede además tocar **«Buscar directo en GitHub»** (menú ⋮ de la tienda, o el aviso que sale cuando la lista tiene más de 24 horas
o no se pudo leer): la tienda recorre el topic entero, hasta los 1.000 resultados que entrega GitHub
([cómo funciona](plugin-stores.md#github)).

### En qué orden sale { #ranking }

- **Manda la fiabilidad.** La tienda ordena por cuánto les falla cada plugin a las personas que lo usan (los últimos días).
  **Las estrellas de GitHub solo desempatan.** Un plugin del que todavía no hay datos queda en la mitad, ni hundido ni arriba.
- **Los recomendados** por Kino tienen su propia sección («Recomendados por Kino») y en «Populares» y en las categorías van al final.
- Kino puede fijar algún plugin en los primeros puestos.
- «Recién actualizados» va por tu último push y «Últimos agregados», por la fecha en que creaste el repositorio.

### Por qué un plugin válido igual puede quedar oculto { #discovery-hidden }

- **El `id` de un recomendado.** Los ids del [catálogo de Kino](https://github.com/kinotvapp/kino-plugins/blob/main/catalog.json) son de sus dueños: si otro repositorio usa uno, se
  descarta. Son varias decenas y cambian, así que compruébalo antes de elegir el tuyo:

    ```
    curl -s https://raw.githubusercontent.com/kinotvapp/kino-plugins/main/catalog.json | grep -o '"id": *"[^"]*"'
    ```

- **Dos repositorios con el mismo `id`.** Sale uno solo: el recomendado y, si ninguno lo es, el primero por dirección
  (`owner/repo`, en orden alfabético). **Cambia siempre el `id` de la plantilla.**
- **El id `kino-plugins`** es de la tienda de Kino, y `live`, `local`, `unknown`, `plugin`, `own`, `subtitle-keys`,
  `subtitle-prefs`, `kino` y `kino-user` son nombres propios de Kino: con ellos el plugin no se instala.
- **Ya instalado desde otro repositorio con ese `id`:** la tienda lo muestra, pero no deja instalarlo.
- **Un repositorio retirado.** Los de [`community-blocklist.json`](claims.md) no salen.
- **+18:** solo se ve con el código +18 de la persona desbloqueado. **`devices`:** en una plataforma que dejas fuera, no se ve.

### "Mi plugin no aparece": qué revisar { #troubleshooting }

1. **¿GitHub ve el topic?** Usa el comando de arriba. Revisa también que el repositorio sea público y no un fork (debajo del nombre
   de un fork dice "forked from …").
2. **¿Está el manifiesto?** Abre `https://raw.githubusercontent.com/<owner>/<repo>/HEAD/kino-plugin.json`. Un 404 significa que no
   está en la raíz de la rama por defecto.
3. **¿Es válido?** `node sdk/validate.mjs .` debe salir con código 0 y sin la línea "No aparecerá en la búsqueda de Kino".
4. **¿El `id` es tuyo?** Compáralo con el catálogo (arriba) y no dejes el `archive-org` de la plantilla.
5. **¿Esperaste?** Unos 15 minutos para la lista, y luego «Actualizar mis fuentes» en Kino.
6. **¿Ese aparato lo puede ver?** Revisa [`devices`](manifest.md#devices) y, para instalarlo, el `apiVersion`.

## Si tu repositorio desaparece: el archivo del plugin { #plugin-files }

Desde Kino 0.9.74 la persona puede exportar cualquier plugin instalado como un
archivo `.kinoplugin` e instalarlo en otro celular como plugin local; tu firma se conserva y, si vuelves a publicar en un
repositorio nuevo firmado con la misma llave, se puede actualizar desde ahí. Todo en
[Exportar e importar un plugin como archivo](plugin-files.md).
