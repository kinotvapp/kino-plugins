# Lo que ve la persona

- **La hoja de consentimiento.** Cuando alguien escribe tu dirección, Kino muestra "Instalar
  &lt;name&gt;", tu versión y tu autor, la descripción (dos líneas en un teléfono, con "Ver más"), las líneas rojas, la nota "Es de la comunidad: instálalo si confías en quien lo creó." y "Ver detalles", con "Instalar" y "Cancelar" (así desde Kino 1.1.2). Tres líneas rojas salen cortas ahí y completas, primeras, en "Ver detalles": el alcance a cualquier sitio (una sola línea, "Se conecta a cualquier sitio de internet"), `schedule` sin una tarea por perfil ("Se actualiza solo en segundo plano") y el navegador oculto ("Abre páginas web ocultas para encontrar el video"). Una actualización que no pide nada nuevo dice solo "No pide permisos nuevos" (más la línea de 18+). En "Ver detalles" van las demás líneas y la lista de hosts bajo "Se conectará a:" (no sale cuando `hosts` está vacío).
  Si tu manifiesto tiene un ajuste `password` agrega "Este plugin usa tu usuario y contraseña"; un
  ajuste `url` agrega "Se conectará a los servidores que escribas en su configuración". Declarar
  `download` agrega "Puede descargar videos para verlos sin conexión", `drm` agrega "Reproduce video
  protegido (DRM)", `channels` agrega "Agrega canales en vivo a la pestaña En vivo", cada host
  `insecureHttp` agrega, en rojo, "Conexión sin cifrar con &lt;host&gt;", y `liveStreamHosts: "any"`
  agrega, en rojo, "Puede reproducir canales desde cualquier servidor que indique su lista",
  `streamHosts: "any"` agrega, en rojo, "Puede reproducir video desde cualquier servidor que indique",
  y `secrets` agrega "Usa datos sellados por su autor". La capacidad `subtitles` agrega "Agrega subtítulos a
  tus películas y series". Desde apiVersion 6, `migrate` agrega "Revisar lo
  que tienes guardado (biblioteca, historial, favoritos) para pasarlo a este plugin", `telemetry: true`
  agrega "Comparte registros de errores con Kino para corregir fallas" y `telemetry: "verbose"` agrega
  "Comparte registros detallados de reproducción y errores con Kino para corregir fallas"; `"browser": true`
  agrega, en rojo, "Puede abrir páginas web ocultas para encontrar el video" y `"browser": "pages"`, en
  rojo, "Puede abrir páginas web ocultas para mostrar contenido y encontrar el video"
  ([Navegador oculto](browser.md#permission)). Desde apiVersion 7, `tracking` agrega, en rojo, "Le
  contará a &lt;tus hosts&gt; qué ves y cuándo lo terminas" ([Contarle a un servicio de
  seguimiento](contract.md#tracking)) y `segments` agrega "Agrega el botón para saltar la intro y los
  créditos" ([Dónde están la intro y los créditos](contract.md#segments)). En una actualización, lo nuevo lleva un chip
  "nuevo". Nada tuyo corre antes de que acepten.
- **Una lista larga de hosts se pliega.** La lista completa va dentro de "Ver detalles", bajo "Se conectará a N sitios:";
  con más de 3 direcciones muestra las 3 primeras (en una actualización, primero las nuevas) y "y N más (M nuevos)", con un
  botón "Ver todos" / "Ver menos". En una actualización, los sitios nuevos no quedan escondidos: salen a la vista en el
  bloque "Nuevo en esta actualización" ("N sitios nuevos:", los 3 primeros y el resto tras "Ver todos"); lo que ya habías
  aprobado queda en "Ver detalles". "Cancelar" e "Instalar" o "Actualizar" quedan fijos abajo mientras el cuerpo se desplaza. Una lista corta se lee mejor igual: declara lo que usas, no cada
  espejo que alguna vez viste.
- **Diálogos de host.** Un `kino.fetch` a un host no declarado durante `resolve`/`episodes`, y un host
  no declarado del video que el reproductor abre o se encuentra en plena reproducción, le preguntan a
  la persona ("Rechazar" / "Permitir"; el foco empieza en "Rechazar"). Para el video, los subtítulos o
  el audio de una película o un episodio, el diálogo también ofrece "Permitir video de cualquier
  servidor" ([el permiso amplio de video](contract.md#broad-video)); una vez elegido, los detalles del
  plugin dicen "Puede reproducir video desde cualquier servidor" junto a "Quitar permiso de video
  amplio". Un plugin con rechazos recordados también muestra "Olvidar rechazos de host".
- **Mientras corre `resolve`** el reproductor muestra "Resolviendo el video de &lt;name&gt;…", y después
  de 5 s "… buscando enlaces (N s)".
- **Cuando un stream no se puede reproducir**, el reproductor dice por qué en español, nunca con el
  inglés del propio reproductor: por ejemplo "Este aparato no puede reproducir este formato de video
  (4K/HEVC)", "El servidor del video respondió con un error" o "No se pudo reproducir este video".
- **Configurar.** Un plugin con `settings` tiene un botón "Configurar" en la pantalla Plugins y, desde
  Kino 0.9.50, su propia pestaña en Ajustes con el mismo formulario ([Formulario de
  ajustes](settings-form.md)). Mientras algún ajuste obligatorio no tenga valor, su estado es "Falta
  configurar" y nada de él corre.
- **Ver más.** Una fila de Inicio con `ref` termina en una tarjeta "Ver más", y una página de búsqueda
  con `next` muestra "Ver más resultados de &lt;name&gt;": las dos abren una cuadrícula que te pide la
  página siguiente a medida que la persona baja.
- **Búsqueda, Inicio y la biblioteca.** Tus resultados salen en la búsqueda bajo el nombre de tu
  plugin (con tu `color`), al lado de las fuentes propias de la app; tus filas de `home` salen en
  Inicio después de las de la app; tus títulos se reproducen en el reproductor de Kino y aparecen en
  "Continuar viendo" y en la biblioteca. Los títulos de un plugin que declara `download` se pueden
  guardar para verlos sin conexión ([Descargas](manifest.md#downloads)); los títulos de plugins se pueden enviar a una TV (Chromecast y DLNA, mira [Enviar a la TV](#cast) abajo). La tarjeta de un ítem `live` dice "EN VIVO" y se
  reproduce al tocarla, sin página de información; un canal nunca entra a "Continuar viendo" ni a la
  biblioteca ([Canales en vivo](live-channels.md#live-items)). En la búsqueda, un canal en vivo
  cuyo nombre no tiene nada que ver con lo que se escribió se deja por fuera
  ([la regla](contract.md#validation)); las películas y series siempre se quedan.
- **Estado de cada plugin** en la pantalla Plugins: "Activo", "Desactivado", "Falta configurar", "No
  responde — actívalo para volver a intentar" (tres tiempos agotados seguidos; la persona lo puede
  volver a activar), "Actualización disponible — requiere tu aprobación" y "Archivos dañados,
  reinstálalo" (el archivo instalado ya no coincide con lo que se instaló).
- **Desactivar y desinstalar.** Un plugin desactivado desaparece de la búsqueda y de Inicio; sus
  títulos se quedan en la biblioteca y dicen "Activa el plugin &lt;name&gt; para ver esto".
  Desinstalar borra de inmediato los archivos del plugin, su almacenamiento y sus filas de Inicio
  guardadas, pero conserva los títulos y el progreso de la persona en la biblioteca: al abrir uno dice
  "Esto venía del plugin &lt;name&gt;, que ya no está instalado", e instalar el plugin otra vez los
  recupera. Esa es una razón más para mantener estable el manejo de `id` y `ref`. Los títulos ya
  descargados se siguen reproduciendo sin conexión y se pueden quitar en Descargas. Desde Kino 0.9.87 cada tarjeta de
  Instalados tiene su propio botón para desinstalar (los plugins que vienen con Kino y los obligatorios no lo tienen).

- **Plugins firmados.** Un plugin firmado ([Plugins firmados](signed.md)) muestra la línea "Firmado
  por su autor" en la hoja de consentimiento, una insignia "Firmado" en las tarjetas del catálogo y
  de la comunidad ("Activo · Firmado" en una instalada), y "Clave del autor: ABCD-EF01-2345-6789" en
  sus detalles (celular: Gestionar; TV: las acciones del plugin instalado). Kino 0.9.45 y posteriores.

## Enviar a la TV (Chromecast y DLNA) { #cast }

Los títulos de plugins se pueden enviar a una TV desde el reproductor. Nada en el manifiesto lo
activa: Kino decide por cada stream según lo que devuelve tu `resolve` (`url`, `mime`, `headers`,
`drm`):

| Tu stream | Qué hace Kino |
| --- | --- |
| mp4/webm (u otro archivo progresivo) **sin `headers`**, en un host que tu plugin puede usar | La TV pide la URL ella misma; el celular no mueve bytes. Si la TV no puede con ella, se pasa por el celular. |
| HLS (`.m3u8`) | Por el celular (un Chromecast necesita CORS en él): las listas se reescriben para que cada segmento y cada clave pasen por el celular. |
| Cualquier archivo **con `headers`** (Referer, cookies, tokens en headers) | Por el celular: él pide con tus headers y la TV solo ve una dirección local. |
| Un stream [firmado por petición](signed-streams.md#cast) (Kino 0.9.50) | Por el celular, que llama `sign()` para cada playlist y segmento que pide la TV. |
| DRM (Widevine o ClearKey), DASH, MPEG-TS progresivo, o un formato que nada permite identificar | No se envía: la persona lee "Este título no se puede enviar a la TV" (los protegidos: "Este título está protegido y no se puede enviar a la TV"). |

Lo que ayuda a quien escribe plugins: devuelve un `mime` real (`video/mp4`,
`application/vnd.apple.mpegurl`) o una URL que termine en la extensión correcta; Kino prueba los
primeros bytes de un stream que nada describe (una lectura de 1 KB, 2 s), pero eso cuesta una
petición. Prefiere enlaces que no necesiten `headers` (la ruta más liviana); cada host involucrado
tiene que ser uno al que tu plugin puede llegar (declarado, escrito por la persona, o cubierto por un
permiso "any"), por https. Mientras se envía, el celular se queda en silencio.

Desde Kino 0.9.54, una pista [`music` o `podcast`](contract.md#music-podcasts) de
apiVersion 8 va a un Chromecast como música, con su título, artista, álbum y portada, y a una TV DLNA como
ítem de audio; una pista +18 solo envía el nombre de la app.

## Aplicaciones resolutoras externas (Kino 0.9.66) { #resolver }

Cuando un plugin responde `external` en vez de una `url` ([Aplicaciones resolutoras externas](resolver.md)):

- **La primera vez**, un diálogo pregunta: "<plugin>" quiere usar "<app>" para resolver contenido de tipo
  "<protocolo>". / Esta aplicación no es de Kino y actúa por su cuenta. ("Permitir" / "No permitir"). Con varias
  apps para el protocolo, "Elige qué aplicación usar"; la elección se recuerda.
- **Mientras la app trabaja**: "Abriendo con "<app>"" con su progreso en vivo (su propio texto corto, o
  "Buscando...") y un botón "Cancelar".
- **Cuando falla**: "No se pudo resolver este contenido (<código>): <la frase corta de la propia app>."; sin
  ninguna app instalada, "Este contenido necesita una aplicación externa que no tienes instalada." (o, cuando el
  plugin nombra una, una hoja que ofrece descargarla de GitHub); después de un "no", "No autorizaste resolver este
  contenido con ...". Un error de reproducción posterior que la app explicó dice "La aplicación que ofrece este
  video dijo: ...".
- **Sus decisiones** viven en Ajustes, en la sección "Fuentes externas", donde cada una se puede revocar. Un
  título así solo se puede reproducir, nunca descargar.
- **Enviarlo a una TV** pasa por el celular como cualquier título de un plugin; se probó con un Chromecast real (y DLNA en una TV LG
  webOS, con una respuesta HLS) ([Enviar a la TV un título de un resolutor](resolver.md#cast)).

## Proveedores de sincronización (Kino 0.9.74) { #sync-provider }

Cuando un plugin declara `syncProvider` ([Proveedores de sincronización](sync-providers.md)):

- **La hoja de consentimiento** dice, en rojo, "Sincronizará tus datos a través de su servicio: el plugin
  y su servicio podrán leerlos". Una actualización que agrega la capacidad espera la aprobación.
- **Ajustes de todos los perfiles ▸ Sincronización ▸ Proveedor** lista "Red local" y cada proveedor
  instalado, cada uno con un interruptor; solo uno a la vez, o ninguno. Encender uno pregunta
  "¿Sincronizar con &lt;nombre&gt;?" ("La sincronización por red local se apaga mientras uses
  &lt;nombre&gt;"; "Si &lt;nombre&gt; ya guarda datos de otro aparato, se combinan con los de este. Nunca se
  borra nada de ningún lado.") con "Combinar con este aparato".
- **La fila del proveedor** muestra "Sincronizado hace 3 min", "Esperando la primera sincronización",
  "Falló la última sincronización: &lt;razón&gt;", "Falta el token: escríbelo en Configurar" o "El token
  no coincide o los datos guardados no son de Kino", la línea de `syncStatus` del propio plugin, y los
  botones Configurar, Sincronizar ahora, Restablecer sincronización, Enviar configuración y Recibir
  configuración (en un aparato al que todavía le faltan los ajustes, "Recibir configuración" va primero y
  "Configurar" queda discreto).
- **Recibir en un segundo aparato**: un QR, una dirección y un código de 6 dígitos durante 3 minutos (y,
  cuando abre el túnel rápido de Cloudflare, las palabras para "Otra red"), y después "Recibido para &lt;plugin&gt;: ¿aplicar?" con las
  etiquetas de los ajustes que llegaron, nunca sus valores, y "Aplicar".

## Kino 1.2.0 { #v120 }

- **Secciones de plugins en el Inicio del teléfono.** Se agregan en el editor del Inicio, bajo el nombre del plugin, y se mueven
  o se quitan como las de Kino; ninguna entra sola y no agregan líneas a la hoja de instalación.
  [Secciones y portadas del Inicio](home-sections.md).
- **Un plugin que solo completa títulos no tiene ícono** entre los plugins; aparece en la pantalla Plugins.
- **Las fichas y el Inicio les creen a los plugins `meta` antes que a TMDB.** [A quién le cree Kino](contract.md#whom-kino-believes).
- **La IA de Kino puede ser un plugin.** Uno con la capacidad `aiProvider` lo pide en rojo al instalar y en la actualización
  que la agrega: «Será la IA de Kino: recibirá lo que le preguntes a Kinobot, los títulos que has visto y lo que otros plugins
  le pidan a la IA». En su pestaña de Ajustes está el interruptor «Usarlo como la IA de Kino». Un plugin `manage` no la puede
  activar con una actualización. [Ser la IA de Kino](jobs-and-shared.md#ai-provider).
- **Tráiler de otro plugin.** En Inicio del celular, «Tráiler» puede venir de un plugin distinto al que listó el título; la
  ventana lo nombra. [Tráiler del título](trailer.md#by-ids).

## Kino 0.9.88 { #v0988 }

- **"Continuar viendo" abre la página del título.** Una tarjeta de "Continuar viendo" abre la página del título (una serie,
  en el episodio por el que va) en lugar del reproductor; su botón de reproducir lo empieza.
- **La página del título deja listo el video.** Mientras la persona lee la página de uno de tus títulos, Kino puede ya
  resolverlo ([`resolveAhead`](contract.md#resolve-ahead)) o dejar que tu plugin se prepare ([`prepare`](contract.md#prepare)),
  así el video arranca antes. La persona no ve nada de eso, y nada cambia si se va de la página.
- **"Abrir &lt;name&gt;".** Después de instalar, el botón principal de la confirmación dice "Abrir &lt;name&gt;" cuando abre la
  pantalla propia de tu plugin; un plugin que solo agrega una pantalla con su entrada en el menú también recibe ese botón.

## Pantallas y apiVersion 14 (Kino 0.9.74) { #v14 }

!!! note "Disponible con Kino 0.9.74"
    Disponible desde Kino 0.9.74. Una versión anterior de Kino rechaza estos
    plugins con «Este plugin necesita una versión más nueva de Kino»; para seguir llegando a quien tiene una versión
    anterior usa `enhancements` (ver [Pantallas sin subir tu apiVersion](enhancements.md)).

- **Pantallas.** Un plugin con una [pantalla](screens.md) tiene una entrada en la barra lateral del TV (las primeras tres
  pantallas de plugins directamente, las demás bajo «Más pantallas») y un chip en la franja de Inicio del celular, o un
  botón arriba en su página de ajustes; la pantalla se abre con la barra de título de Kino (el nombre del plugin y un
  botón para cerrar).
- **Líneas en rojo nuevas.** `library`, `playerPanelTab`, `playerControl`, `room`, `schedule` y `ai` muestran cada una
  su línea en rojo en la hoja de consentimiento y se piden en la instalación y en la actualización que las agrega; `shared`
  muestra una línea normal. La persona puede apagar cada una en la pestaña del plugin en Ajustes
  ([Salas, biblioteca y control del reproductor](rooms.md), [Trabajos, resultados compartidos e IA](jobs-and-shared.md)).
- **El hueco del reproductor.** Un plugin con un elemento `fixed` en el [hueco del reproductor](player-slot.md) muestra
  «Mostrará algo suyo de forma permanente en el reproductor mientras ves un video» en rojo, y se pregunta en cada aparato; su
  interruptor es «Dejar que muestre algo en el reproductor». En la TV sus elementos van en la esquina superior derecha del
  reproductor.
- **Actualizaciones.** Una actualización que agrega una línea en rojo o un host nuevo lo muestra primero, abierto, bajo
  «Nuevo en esta actualización».
- **Pestañas en el panel del reproductor.** Un plugin con `playerPanelTab` agrega una pestaña al panel del reproductor de
  cualquier título; la persona puede ocultarla («Mostrar en el reproductor») u ordenarla (Ajustes, «Paneles del
  reproductor»). [Panel del reproductor](player-panel.md#contributed-tab).
- **Exportar un plugin.** Plugins ▸ Instalados ▸ Gestionar ▸ "Exportar plugin" comparte un archivo `.kinoplugin` que se
  instala en otro celular como plugin local. [Exportar e importar un plugin](plugin-files.md).

## Kino 0.9.77 (apiVersion 15) { #v15 }

!!! note "Disponible con Kino 0.9.77"
    Una versión anterior de Kino rechaza estos plugins con «Este plugin necesita una versión más nueva
    de Kino».

- **La campanita de Inicio.** Un plugin con [`notifications`](notifications.md) deja avisos cortos: la campanita muestra una
  insignia con los sin leer y las actualizaciones de plugins que esperan aprobación; tocar un aviso lleva a la pantalla del
  plugin y lo marca leído. Cada aparato guarda los suyos.
- **Líneas nuevas en la hoja de consentimiento.** `identity` muestra, en rojo, «Podrá saber tu usuario de Telegram y enviarlo
  a sus servicios»; `notifications`, «Podrá mostrarte avisos en la campanita»; una tienda (`pluginStore`), «Agrega plugins de
  sus servidores a tu tienda» y, si es en vivo, también en rojo «Lo que busques en la tienda llegará a sus servidores». La
  persona puede apagar `identity` y `notifications` en la pestaña del plugin en Ajustes.
- **La tienda de plugins.** Plugins muestra una sola tienda armada con las tiendas activas (Kino Plugins viene con la app):
  las pestañas «De Kino» (la lista por defecto de Kino Plugins), «De la comunidad» (todo lo demás, de todas las tiendas, con el orden «Populares»/«Recientes») e «Instalados», un filtro de tiendas y, en cada tarjeta, «de &lt;tienda&gt;». Un ícono de recargar sincroniza las tiendas y termina con un aviso, «Se actualizaron N plugins» o «Tus plugins están al día». Desde Kino 1.3.0 el celular cambia esas pestañas por «Para ti», «Populares», «Categorías», «Instalados» y «De terceros», con una página para cada plugin; el televisor sigue igual. Buscar, filtrar y paginar son locales; Kino aplica su lista de bloqueo y el código +18 a todo lo que listan las tiendas, y deja un plugin por `id` en todas las tiendas. Un plugin que una tienda deja
  de listar sigue instalado y en Instalados dice «Ya no está en ninguna tienda». [Tiendas de plugins](plugin-stores.md).

## Kino 0.9.78 (apiVersion 16 y 17) { #v16 }

!!! note "Disponible desde Kino 0.9.78"
    `kino.coins` y `kino.sync.setActive` llegan con Kino 0.9.78; `kino.library.stats` y `"perProfile"` son de apiVersion 17, en
    Kino 0.9.81. Una versión anterior rechaza esos plugins con «Este plugin necesita una
    versión más nueva de Kino».

- **Kinos.** `coins` muestra, en rojo, «Podrá ver tu saldo de kinos y regalar tus kinos». No tiene interruptor propio: la
  persona la revoca al desactivar o quitar el plugin, y si apaga los kinos en los Ajustes de Kino el plugin no debe mostrar
  nada de kinos ([`kino.coins`](kino-api.md#coins)).
- **La línea de `library` creció.** Ahora dice «Podrá leer lo que has visto y guardado en Kino, cuánto lo ves y a qué hora, y
  enviarlo a sus servicios», porque con apiVersion 17 el plugin puede leer los agregados de un mes
  ([`kino.library.stats`](kino-api.md#library-stats)). Una actualización que sube a apiVersion 17 un plugin que ya tenía
  `library` le pregunta de nuevo a la persona.
- **Cambiar de proveedor de sincronización desde el plugin.** Un proveedor puede ofrecer su propio botón; Kino hace siempre su
  propia pregunta con el nombre del plugin ([`kino.sync.setActive`](kino-api.md#sync-active)).
- **Trabajos por perfil.** Un trabajo `perProfile` tiene en la pestaña del plugin en Ajustes la fila de siempre del trabajo
  (apagada por defecto, vale para todos los perfiles) y, por cada perfil, «Incluir este perfil», encendida por defecto
  ([Trabajos en segundo plano](jobs-and-shared.md#per-profile)).

## Kino 0.9.81 (apiVersion 20): plugins que se usan entre sí { #v20 }

!!! note "Disponible desde Kino 0.9.81"
    El [protocolo entre plugins](protocol.md) es el apiVersion 20, que llega con Kino 0.9.81.

- **Una línea normal por puerta** en la hoja de instalación de un plugin que usa las puertas de otro: «Usa datos de TMDB
  (Movie records from TMDB)», el nombre del proveedor y el resumen de la puerta (el repositorio, «Usa datos de
  kinotvapp/kino-plugin-tmdb», mientras el proveedor no está instalado). Sin rojo, sin interruptor y sin aprobación propia; en
  una actualización que agrega una puerta, la línea sale marcada como nueva. Nunca hay una pregunta por llamada.
- **Un botón de instalar dentro del plugin.** Mientras falta el proveedor, el consumidor muestra su propia pantalla con un
  botón; el botón abre la hoja de instalación de siempre de Kino para el proveedor, con las líneas de consentimiento del
  proveedor, y nada se instala hasta que la persona toca Instalar. Si ya está instalado, desde Kino 1.2.0 busca su actualización (lo que no pide nada nuevo se aplica, lo que pide más abre la hoja de consentimiento); uno anterior dice «Ese plugin ya está instalado».
- **Quitar al proveedor** deja instalado al consumidor; simplemente vuelve a mostrar su pantalla de instalación.
- **Un plugin que solo provee** (sin capacidades, sin hosts) dice en su tarjeta que no se conecta a internet, y no aparece
  como fuente en la búsqueda ni en Inicio.
- **Un consumidor solo de pantalla** (solo `screen`, `"hosts": []`) dice en su tarjeta que no se conecta a internet solo cuando
  no tiene ningún ajuste; su hoja de instalación igual muestra la línea «Usa datos de …» de cada puerta que usa.

## Kino 0.9.81 (apiVersion 18): temas de la app { #v18 }

!!! note "Disponible desde Kino 0.9.81"
    Los temas de la app son apiVersion 18, que llega con Kino 0.9.81. Una versión anterior rechaza un plugin que declare
    `appThemes` con «Este plugin necesita una versión más nueva de Kino».

- **Ajustes ▸ Apariencia.** Lista el tema propio de Kino y cada tema de los plugins instalados, con el plugin de donde viene.
  La persona abre una vista previa (tarjetas, un diálogo, los controles del reproductor) y luego lo activa; hay un tema activo a
  la vez, por perfil, y la elección se sincroniza entre sus aparatos. «Personalizar» cambia solo lo que el autor permite.
- **Sin línea de consentimiento.** Un tema es solo datos: sin red, sin código, sin capacidades. Nunca restiliza lo que Kino le
  pide decidir a la persona: Apariencia, las preguntas de compra y de experiencia, el acceso y la pantalla de inicio conservan el
  aspecto de Kino.
- **Un tema puede costar kinos.** En la lista la fila dice «Gran Tesoro · 50 kinos»; en la vista previa el botón dice «Comprar
  por 50 kinos» y encima «Tienes N kinos.» (su saldo). Al pulsarlo se abre la hoja de Kino con el precio y el saldo; «Comprar
  por N kinos» solo se activa si el saldo alcanza (si no, «Te faltan N kinos…»). Se compra una vez por cuenta y vale en todos
  los aparatos; una compra fallida no cobra. La misma hoja aparece cuando la pantalla del plugin pide activar el tema. Un tema
  gratis no muestra nada de esto ([Temas de la app](themes.md#price)).
- **La experiencia.** Un tema puede sugerir la experiencia ligera o la completa de toda la app; Kino pregunta antes a la persona
  («Experiencia para “…”», «Dejar la actual» / «Usar la ligera» o «Usar la completa»), y la pantalla de un plugin puede pedir lo
  mismo con `go.setExperience` ([Temas de la app](themes.md#experience)).
- **El logo.** Un tema puede dibujar su propio logo en el menú lateral, el riel de la TV y el encabezado.
- **Dónde cobra el autor.** Ajustes ▸ App ▸ «Tu cuenta de kinos» muestra la cuenta de la persona (primeros y últimos 8
  caracteres) y copia los 64 al tocarla: el `payTo` del `price` de un tema.
- **Un regalo.** Kino anuncia «Te regalamos 100 kinos» en la campana de Inicio, una vez, como aviso propio (no de un plugin).

## Kino 0.9.74 (apiVersion 13) { #v13 }

Con las capacidades de apiVersion 13 ([Novedades](changelog.md#v13)):

- **Ninguna línea de consentimiento nueva**: `socket`, `byteSource`, `storageLarge`, `catalog`, `qrScan` e `imageSource`
  no le agregan nada a la hoja de consentimiento (un socket solo llega a los hosts que la hoja ya muestra).
- **Un stream de bytes se reproduce como cualquier video**, y se envía a un Chromecast o a un televisor DLNA desde el
  teléfono por la red de la casa. Cuando tu `read` falla la persona lee tu error, o "El plugin no entregó los datos del
  video" si la respuesta está mal. Con `download`, un video así se puede guardar desde Kino 1.2.0: queda cifrado y solo se reproduce en Kino, en ese aparato (antes, la descarga falla).
- **El lector de QR**: la cámara en pantalla completa con "&lt;nombre del plugin&gt; quiere leer un código QR", tu
  `title`, "Apunta la cámara al código QR" y un botón de cerrar; un código demasiado largo dice "Este código no es
  válido para &lt;plugin&gt;". Sin el permiso de la cámara Kino lo pide, y si la persona lo niega explica por qué, con
  Reintentar y Cancelar.
- **Un ajuste `qr`** es un código QR en el formulario de ajustes del plugin, que se redibuja cada `refreshMs`; sin texto
  dice "Sin información".
- **Las imágenes del plugin** aparecen tarjeta por tarjeta a medida que llegan a la pantalla; una imagen que falla, o un
  título guardado con una en otro aparato, muestra la imagen de relleno de siempre. La persona nunca ve un error por una
  imagen.

## Desde Kino 0.9.54 { #v0954 }

Sin nada nuevo en tu manifiesto, salvo donde se diga:

- **Kino en español o en inglés.** La persona elige el idioma de la app en Ajustes ▸ App ▸ Idioma
  ("Automático" sigue al aparato: español en un aparato en español, inglés en cualquier otro). Los textos
  propios de Kino lo siguen, incluidos la hoja de consentimiento y los mensajes con los que Kino cuenta las
  fallas de tu plugin. Lo que devuelve tu plugin (títulos, nombres de filas, etiquetas de ajustes, un
  `userMessage`) se muestra tal como lo escribiste: lee [`kino.lang`](kino-api.md#lang), ahora `"es-CO"`
  o `"en-US"`, para escribirlo en el idioma de la persona.
- **Plugins de solo catálogo.** Con [`"catalogOnly": true`](contract.md#catalog-only) la hoja de
  consentimiento agrega "Solo catálogo: no reproduce videos", el botón de la página del título dice
  "Buscar dónde verlo" y el plugin nunca se ofrece como fuente de un título.
- **Música y podcasts** (apiVersion 8, [el contrato](contract.md#music-podcasts)): portadas cuadradas
  en filas propias, páginas de álbum y de podcast con "Reproducir" y "Aleatorio", un reproductor de
  audio, una fila "Seguir escuchando" para podcasts en el Inicio, descargas de audio y envío de audio a
  la TV.
- **La página del título es la misma sin importar en qué orden respondan sus fuentes.** TMDB va primero
  para la sinopsis, el año, los géneros, la nota y la duración (hasta Kino 1.2.0, ver arriba); tu ítem y el nuevo export
  [`details`](contract.md#details) van antes que AniList y los plugins `meta` para la sinopsis y el arte.
- **Una copia más liviana después de varias pausas.** Cuando la reproducción se sigue deteniendo para
  cargar, el reproductor puede avisar que la conexión está lenta y, una vez, pasar por su cuenta a una
  copia claramente más liviana entre tus [alternativas](contract.md#stream) cuando sus etiquetas
  nombran la resolución.
- **Encontrar plugins** (hasta Kino 0.9.76; después lo hace la [tienda](publish.md#get-found)). "De la comunidad" lista 100 plugins por
  página, ordenados por "Populares" o "Recientes", con "Cargar más" y "Buscar en GitHub".
- **Plugins de CloudStream.** La persona puede agregar un repositorio de CloudStream e instalar sus
  plugins a través de una app complemento aparte ([Plugins de CloudStream](cloudstream.md)).

## Desde Kino 0.9.50 { #v0950 }

Sin nada nuevo en tu manifiesto, salvo donde se dice:

- **Reproducir en el TV desde el celular.** Con dos aparatos emparejados, "Reproducir en el TV" funciona
  para un título de cualquier plugin: el TV lo abre con **su propia copia** del plugin. Si el TV no
  puede, el celular dice por qué: "Instala el plugin &lt;nombre&gt; en el TV para verlo allí", "Activa
  …", "Configura …", "Actualiza …", "Reinstala …", "En el TV hay otro plugin con ese nombre; instala el
  mismo desde su repositorio", "Desbloquea el contenido 18+ en el TV para verlo allí" o, con un TV que
  tiene una versión de Kino más vieja, "Actualiza Kino en el TV para verlo allí". Por eso conviene que
  tu `id` y tus refs sean los mismos en todos los aparatos.
- **Capítulos nuevos de las series que la persona sigue.** Kino revisa de vez en cuando (máximo cada
  6 horas) las series guardadas de cualquier plugin utilizable que declare `episodes`, llamando a tu
  `episodes(ref)` con el `ref` guardado, y agrega los capítulos que faltan. Una falla deja esa serie
  igual y sigue con la siguiente. Mantén tus refs de series estables.
- **"Para ti".** Una recomendación que viene del catálogo de un plugin se guarda por su `ref`: una
  película como película, una serie con su primera temporada (llamando a `episodes`).
- **Contenido +18.** Las entradas `adult: true` de un plugin apiVersion 6 se ven solo con el código +18
  desbloqueado ([Contenido +18](contract.md#adult)).
- **Canales en Inicio.** Un plugin apiVersion 6 puede poner canales en sus filas de Inicio
  ([Canales en tus filas de Inicio](live-channels.md#home-rows)).
- **Una sección propia** en la barra lateral del TV o en la franja de Inicio del celular, y un grupo en
  Categorías, para un plugin que declare `section` o exporte `categories`
  ([Sección, categorías y colores](section-theme.md)).
- **Buscar dentro de un "Ver más".** Toda página "Ver más" tiene "Buscar en esta categoría"
  ([`scopedSearch`](contract.md#scoped-search)).
- **Tu propia pestaña en Ajustes.** Un plugin con `settings` tiene una pestaña con su nombre, con su
  formulario, sus líneas de estado y sus botones, pintada con los colores de su
  [`theme`](section-theme.md#theme) ([Formulario de ajustes](settings-form.md)).
- **El menú Servidor.** Cuando un Stream tiene dos copias o más, el menú "Audio y subtítulos" del
  reproductor empieza con una sección **Servidor** que las lista por su `label` ("Opción 2", "Opción 3"…
  si no tienen); la persona cambia y sigue viendo desde el mismo punto
  ([Copias con etiqueta y perezosas](contract.md#lazy-copies)).
- **Tu propia frase en un error.** Un `userMessage` válido sale como "Mensaje de &lt;nombre&gt;: …" en
  lugar de la línea de Kino ([Tu propia frase](contract.md#user-message)).
- **Subtítulos de tu plugin.** Un plugin que exporta `subtitles` aparece, con su nombre, en "Buscar
  subtítulos en línea" del reproductor para cualquier título que Kino conozca por su id de IMDb o TMDB
  ([Subtítulos para cualquier título](contract.md#subtitles)).
- **Fichas completadas por tu plugin.** Un plugin con `meta` llena lo que TMDB y AniList dejaron vacío en
  la ficha de cualquier título (hasta Kino 1.2.0, ver arriba) ([Describir otros títulos](contract.md#meta)).
- **Páginas ocultas.** La página de un plugin con `"browser"` nunca sale en pantalla: el reproductor
  muestra su carga de siempre mientras corre ([Navegador oculto](browser.md)).
- **Actualizaciones.** Una insignia (en el botón «Plugins» del celular; en Ajustes ▸ Plugins en la TV) cuenta las actualizaciones que esperan
  aprobación, y una llamada fallida de un plugin con una actualización pendiente lo dice
  ([Actualizaciones](publish.md#updates)).
- **Plugins de la comunidad.** Un plugin instalado que fue retirado del índice dice "Retirado del
  índice de la comunidad." ([Reclamos y retiro de plugins](claims.md)).

## Plugins en los otros aparatos de la persona { #sync }

Kino mantiene los plugins de una persona al día entre sus propios aparatos (por ejemplo celular y
TV): una instalación, un encendido o apagado, una desinstalación, una aprobación o un ajuste guardado
en un aparato se envía a los otros, y las contraseñas viajan cifradas de punta a punta. Nada cambia
en tu plugin. Lo que hace el otro aparato: **instala tu plugin de nuevo desde la misma dirección**,
en silencio cuando lo que descarga no pide nada más de lo que la persona aprobó en el primero; si una
actualización agrega algo (un host, una capacidad), espera en "Plugins de tus otros aparatos" a que la
persona la apruebe allá. Así que mantén tu repositorio público y tu dirección estable.
