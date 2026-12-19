# Identidad: saber quién es la persona sin un registro { #identity }

!!! note "Disponible con Kino 0.9.77"
    `identity` es de `apiVersion` 15 y llega con Kino 0.9.77. Una versión anterior
    rechaza estos plugins con «Este plugin necesita una versión más nueva de Kino».

`identity` deja que el servidor de tu plugin sepa **quién es la persona sin pedirle un usuario ni una contraseña**. Es una
capacidad **declarativa** (no exportas nada nuevo), no puede ir sola (la usa una [pantalla](screens.md) o una acción del
[panel](player-panel.md)) y no se ofrece con [`enhancements`](enhancements.md): el plugin declara `apiVersion` 15 él mismo.

!!! warning "El token solo va a las llaves de autor en las que Kino confía"
    **Solo los plugins firmados con una de las llaves de autor de `contract.json` `kinoIdentity.tokenAuthors` reciben el
    `token`**: `07DA-B67F-2ACF-B4D3` (la de Kino) y, desde Kino 0.9.88, `E04E-EA25-1A34-290E` (una segunda llave de autor en
    la que Kino confía como en la suya); Kino 0.9.87 y anteriores se lo dan solo a `07DA-B67F-2ACF-B4D3`. Una compilación de
    depuración de Kino se lo da a cualquier autor, para desarrollar. El token sirve como inicio de sesión en cualquier
    servidor que confíe en el bot de Kino y su contenido nombra la cuenta de Telegram, así que cualquier otro autor (un plugin
    de la comunidad) nunca lo recibe, aunque la persona lo haya aprobado: desde Kino 0.9.88 igual recibe `id` y, con un
    desafío, la [atestación](#challenge); Kino 0.9.87 y anteriores lo rechazan con `permission_denied`. Un token por plugin
    desde el bot levantaría esta restricción.

```json
"capabilities": ["screen", "identity"]
```

## La llamada { #call }

```js
const { id, token } = await kino.identity.telegram(); // token solo para las llaves de autor de arriba
```

- **`id`** es un **seudónimo de la persona para tu plugin**: los primeros 32 caracteres hex de SHA-256 sobre
  `"kino-identity-v1\n" + idDeTuPlugin + "\n" + idDeCuentaDeTelegram`. Es el mismo en todas las instalaciones y aparatos de la
  persona y **distinto en cada plugin**. Nunca recibes el id de Telegram ni el nombre de usuario.
- **`token`** es el token que el bot de Kino firmó para este aparato (`base64url(carga).base64url(firma Ed25519)`). Tu
  servidor lo verifica con la llave pública del bot. Todavía nombra la cuenta de Telegram, así que trátalo como una
  credencial: **nunca lo registres ni lo muestres**. Es opcional en `kino.d.ts`: un plugin de cualquier otro autor no recibe
  `token`, y sin él tu servidor no puede comprobar el `id` contra el bot, así que trata ese `id` como un seudónimo que
  informa tu plugin y usa la [atestación](#challenge) para ligar una sesión a esta instalación y a tu propio código.

## Con un desafío: ligar la sesión a este aparato y a tu código { #challenge }

```js
const who = await kino.identity.telegram({ challenge }); // el nonce que emitió tu servidor
// who = { id, token?, deviceKey, signature, author, codeHash }
```

`challenge` es un nonce de tu servidor: de 16 a 128 caracteres de `A-Z a-z 0-9 _ -`. Con él, Kino además **firma** (SHA256withECDSA,
curva P-256, con una llave propia no exportable de **tu plugin en esta instalación**, guardada en el Android Keystore, creada
al primer uso y que no se sincroniza ni se respalda) los bytes UTF-8 de:

```
"kino-identity-v2\n" + idDeTuPlugin + "\n" + challenge + "\n" + author + "\n" + codeHash
```

| Campo | Qué es |
| --- | --- |
| `deviceKey` | La llave pública (X.509 SubjectPublicKeyInfo DER), base64url sin relleno. |
| `signature` | La firma DER, base64url sin relleno. |
| `author` | La huella de la llave de autor que Kino verificó y fijó al instalar tu plugin firmado (por ejemplo `07DA-B67F-2ACF-B4D3`), o `""` en un plugin sin firma. |
| `codeHash` | El SHA-256 en hex minúscula del archivo de entrada que Kino corre (el motor rechaza un script cuyos bytes difieran). |

`author` y `codeHash` salen del registro que Kino tiene del plugin instalado, **nunca de tu código**. Por eso tu servidor puede:

1. emitir un `challenge` de un solo uso;
2. verificar el `token` con la llave pública del bot;
3. verificar la `signature` con `deviceKey` sobre los bytes de arriba;
4. **exigir su propia huella en `author`** (y, si quiere, un `codeHash` conocido): una copia modificada de tu plugin no puede
   iniciar sesión;
5. ligar la sesión a `deviceKey` y rechazar un token repetido.

Las llaves son por plugin: dos plugins no pueden reconocer a la misma persona por su llave. Una reinstalación crea una llave
nueva.

## Cuándo se puede llamar { #when }

Solo dentro de una llamada **que la persona inició**: lo que abre una `screen`, un `screenEvent` o un `panelAction`. Nunca
desde un temporizador de pantalla, un [trabajo en segundo plano](jobs-and-shared.md#jobs), Inicio, la búsqueda, reproducir
o la sincronización. Hasta **10 llamadas por minuto** por plugin.

## Errores { #errors }

`kino.identity.telegram` se rechaza con un error que lleva uno de estos `code`:

| `code` | Cuándo |
| --- | --- |
| `permission_denied` | La persona no la aprobó o la apagó, el plugin está desactivado, el interruptor del dueño, o la llamada no es de las permitidas; en Kino 0.9.87 y anteriores también un plugin que no está firmado con la llave de Kino. |
| `not_available` | Este aparato no tiene token (la persona todavía no vinculó Telegram en este aparato: desde Kino 1.1.0 Kino se lo ofrece encima de tu pantalla, mira [Vincular Telegram](#linking)) o la llave no pudo firmar. Desde apiVersion 29 tu pantalla puede responder `go.relinkTelegram`, que abre la pantalla «Reautenticar Telegram» de Kino. |
| `rate_limited` | Más de 10 llamadas en un minuto. |
| `bad_request` | Opciones que no son un objeto, una clave desconocida o un `challenge` que no cumple el patrón. |

Detéctala con `typeof kino.identity === "object"` y **aun así** atrapa los errores. Ten siempre otra forma de entrar sin ella
(o muestra qué falta): la persona puede apagarla cuando quiera.

## Vincular Telegram: cuándo lo pide Kino (Kino 1.1.0) { #linking }

!!! note "Cambio de Kino 1.1.0"
    Es un cambio de Kino, no del contrato: tu plugin no declara nada nuevo. Lo que sí cambia es **cuándo** la persona tiene
    un token de Telegram en el aparato.

Hasta Kino 1.0.0, Kino pedía validar Telegram al abrirse. **Desde Kino 1.1.0 ya no lo pide al abrir la app**: la persona
vincula Telegram (se une al grupo de Kino en Telegram; el bot le da la invitación y la vincula, una sola vez por aparato) solo
cuando lo necesita un plugin que declara `identity` o [`vault`](vault.md). Kino lo pide en tres lugares:

1. **Al instalar.** Si el plugin, o uno que trae en [`bundles`](manifest.md#bundles), declara `identity` o `vault` y este
   aparato no tiene un token que nombre una cuenta de Telegram, la instalación se detiene en una hoja de Kino antes de
   instalar nada, venga de donde venga el plugin (una tienda, un repositorio, una URL, un archivo):
    - el plugin mismo: «Para usar este plugin debes unirte al grupo de Kino en Telegram» — «Solo una vez en este aparato: el
      bot te da la invitación y te vincula.»;
    - solo un incluido: «Para usar &lt;nombre&gt; debes unirte al grupo de Kino en Telegram» — «Lo necesita &lt;nombre&gt;, que
      también se instala.», con la opción **Instalar sin &lt;nombre&gt;**, que instala el resto sin ese plugin;
    - Cancelar no instala nada.

    Una actualización solo lo pide si **agrega** `identity` o `vault` (la del plugin o la de un incluido); una que ya los tenía
    no vuelve a preguntar.
2. **Encima de tu pantalla abierta.** Un plugin ya instalado que llega a un aparato sin token (sincronizado desde otro
   aparato, con un token viejo, o instalado antes de Kino 1.1.0) y llama `kino.identity.telegram()` o `kino.vault.get()` desde
   una llamada que la persona inició: la llamada rechaza con `not_available` como siempre, y Kino muestra su hoja de Telegram
   **encima de la pantalla abierta de ese plugin** (teléfono, TV, lienzo o página web). **Nunca sobre el reproductor**: desde
   un `panelAction` no se muestra nada. Cuando la persona vincula, Kino **recarga tu pantalla**, así que tu `screen` vuelve a
   preguntar y esta vez recibe la identidad. «Ahora no» o Atrás: Kino no vuelve a preguntar por tu plugin hasta que su pantalla
   se abra otra vez, aunque lo pidas en cada pulsación.
3. **En Ajustes ▸ App ▸ Comunidad ▸ Grupo de Kino.** «Únete al grupo de Kino en Telegram», o «Vinculado como @usuario» cuando ya lo
   está. [`go.relinkTelegram`](screen-forms.md#go-relink-telegram) (apiVersion 29) abre esa misma pantalla de Kino.

Lo que conviene hacer en tu plugin:

- **Sigue atrapando `not_available`** y muestra qué falta («Vincula Telegram para guardar tu progreso»): la hoja de Kino sale
  sola encima, y tras vincular tu pantalla se recarga. No necesitas un botón propio, aunque un `go.relinkTelegram` en tu
  mensaje sigue siendo útil si la persona dijo «Ahora no».
- **Llama `kino.identity` desde la pantalla** (`screen`, `screenEvent`), no solo desde un `panelAction`: sobre el reproductor
  Kino nunca muestra la hoja.
- Un plugin **sin** `identity` ni `vault` nunca hace que Kino pida Telegram.

## Consentimiento { #consent }

La persona lee, **en rojo**, en la hoja de instalación y en la actualización que la agrega (Kino nunca la aprueba sola; en
una importación de kit viene sin marcar):

- «Podrá saber tu usuario de Telegram y enviarlo a sus servicios» (EN: "Can know your Telegram user and send it to its
  services").

Y en la pestaña de tu plugin en Ajustes tiene un interruptor, para todo el aparato y sus aparatos sincronizados: «Dejar que
sepa mi usuario de Telegram» ("Let it know my Telegram user").

## Probar con el kit { #kit }

El kit responde con una cuenta de mentira:

| Variable | Qué hace |
| --- | --- |
| `KINO_IDENTITY_TG=<id\|none>` | El id de la cuenta de Telegram falsa; `none` simula un aparato sin token (`not_available`). |
| `KINO_IDENTITY_TOKEN=<texto>` | El token que devuelve. |
| `KINO_IDENTITY_AUTHOR=<huella>` | El `author` que atesta (vacío por defecto: el kit no verifica ninguna firma de autor). |
| `KINO_IDENTITY_REVOKED=1` | La persona la apagó (`permission_denied`). |

```
KINO_IDENTITY_TG=401234567 node sdk/run.mjs --device phone . screenEvent open
```

El kit aplica las mismas puertas que la app (la capacidad, que la llamada sea de la persona, `bad_request`, 10 por minuto) pero
**no** la regla del token: el kit le da el `token` a cualquier autor, como una compilación de depuración de Kino, así que
pruébalo en la app, con un plugin firmado, antes de depender de ella.

El contrato está en `contract.json` (`kinoIdentity`) y los tipos en `kino.d.ts`.

## Ejemplo trabajado: Kino Social { #example }

**Kino Social** (un experimento de Kino: un feed para contar lo que ves) es un plugin de pantalla que inicia sesión así,
sin pedir nada. Su servidor es propio (el plugin no guarda ninguna llave: todo lo firma Kino):

```js
// 1. Cuando la persona abre la pantalla: el desafío de un solo uso del servidor
const { challenge } = await post("/session/challenge", {});
// 2. Kino firma el desafío con la llave de este aparato y atesta quién pregunta
const who = await kino.identity.telegram({ challenge });
// 3. El servidor verifica token, firma, huella del autor y hash del código, y devuelve su propia sesión
const body = await post("/session", {
  token: who.token, challenge, deviceKey: who.deviceKey, signature: who.signature,
  author: who.author || "", codeHash: who.codeHash || "",
});
kino.storage.set("session", body.session, { ttlMs: SESSION_TTL_MS }); // la sesión es del servidor, no el token
```

Si `kino.identity` no existe o la llamada falla, la pantalla muestra que no se puede entrar en vez de romperse. La sesión es
la del servidor: el token de Telegram no se guarda ni se vuelve a enviar.
