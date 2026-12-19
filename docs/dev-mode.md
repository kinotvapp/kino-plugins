# Modo desarrollador de plugins: probar en el aparato { #dev-mode }

!!! note "Disponible desde Kino 1.1.0"
    El modo desarrollador llega con Kino 1.1.0 y funciona con el Kino normal (la versión de la comunidad y la de Play Store),
    sin compilar nada. No depende del `apiVersion` de tu plugin.

El [kit de Node](test-locally.md) corre tu código en Node. Para verlo **dentro de Kino**, en un teléfono o una TV de verdad,
sin publicar una versión ni abrir un archivo a mano, empújalo desde tu computador por **adb**: un comando empaqueta el plugin,
lo copia al aparato y le pide a Kino que lo instale; con `--watch` lo vuelve a empujar cada vez que guardas, y si la
pantalla o el juego del plugin están abiertos se recargan solos.

```
node sdk/dev.mjs push --watch  # o, si tu package.json trae el script: npm run push -- --watch
```

¿Nunca usaste Node ni adb? Empieza por el [paso a paso](#step-by-step). Si ya los tienes, salta a [la referencia](#adb).

## Paso a paso: de cero a `--watch` corriendo { #step-by-step }

Para quien nunca ha usado Node ni adb. Al final tendrás una terminal abierta que instala tu plugin en el teléfono o la TV
cada vez que guardas un archivo. Los comandos se escriben en una terminal: **PowerShell** en Windows, **Terminal** en macOS,
la terminal de tu escritorio en Linux. Donde el comando cambia según el sistema, viene uno por sistema.

### Paso 1. Instala Node.js 20 o más nuevo { #sbs-node }

`--watch` necesita Node 20 o más nuevo (el resto del kit corre con Node 18). Instala la versión **LTS**:

- **Windows:** el instalador de [nodejs.org](https://nodejs.org/), o en PowerShell:

    ```
    winget install OpenJS.NodeJS.LTS
    ```

- **macOS:** el instalador de [nodejs.org](https://nodejs.org/), o con [Homebrew](https://brew.sh/):

    ```
    brew install node
    ```

- **Linux:** el paquete de tu distribución suele ser viejo; revisa la versión que trae. En Debian o Ubuntu, el repositorio
  de [NodeSource](https://github.com/nodesource/distributions) da la LTS:

    ```
    curl -fsSL https://deb.nodesource.com/setup_lts.x | sudo -E bash -
    sudo apt install -y nodejs
    ```

Cierra la terminal, abre una nueva (para que encuentre lo que acabas de instalar) y revisa:

```
node -v
```

Debe decir `v20` o un número mayor (por ejemplo `v22.12.0`).

### Paso 2. Instala adb { #sbs-adb }

adb viene en las **Android SDK Platform-Tools** de Google. No hace falta Android Studio.

- **Windows:**

    ```
    winget install Google.PlatformTools
    ```

- **macOS:**

    ```
    brew install --cask android-platform-tools
    ```

- **Linux (Debian o Ubuntu):**

    ```
    sudo apt install adb
    ```

- **Sin gestor de paquetes (cualquier sistema):** descarga el ZIP de
  [developer.android.com/tools/releases/platform-tools](https://developer.android.com/tools/releases/platform-tools),
  descomprímelo (por ejemplo en `C:\platform-tools` o en `~/platform-tools`) y agrega esa carpeta al `PATH`. En Windows:
  **Editar las variables de entorno del sistema ▸ Variables de entorno ▸ Path ▸ Nuevo**. En macOS o Linux, agrega
  `export PATH="$HOME/platform-tools:$PATH"` al final de `~/.zshrc` o `~/.bashrc`.

Abre una terminal nueva y revisa:

```
adb version
```

Debe decir `Android Debug Bridge version …`. Si prefieres no tocar el `PATH`, el kit acepta la ruta completa con
`--adb <ruta>` o en la variable `ADB` (por ejemplo `--adb C:\platform-tools\adb.exe`).

### Paso 3. Consigue un plugin { #sbs-plugin }

El comando se corre **dentro de la carpeta del plugin**, que debe tener `kino-plugin.json` y la carpeta `sdk/` del kit. Lo
más fácil es partir de una plantilla, que ya trae el kit:

- [kinotvapp/kino-plugin-archive](https://github.com/kinotvapp/kino-plugin-archive): la más simple (búsqueda y videos de
  archive.org).
- [kinotvapp/kino-plugin-own-server](https://github.com/kinotvapp/kino-plugin-own-server): el ejemplo completo.

```
git clone https://github.com/kinotvapp/kino-plugin-archive.git
cd kino-plugin-archive
```

`git clone` necesita [Git](https://git-scm.com/downloads). Sin Git, en la página de la plantilla oprime **Code ▸ Download
ZIP**, descomprímelo y entra a esa carpeta con `cd`. Para un plugin tuyo de verdad, crea tu propio repositorio desde la
plantilla con **Use this template** ([De dónde sale el `sdk/`](first-plugin.md#get-the-sdk)). También puedes pedirle el
esqueleto al kit con `node sdk/init.mjs mi-plugin` y copiar adentro `sdk/` y `contract.json` ([Tu primer
plugin](first-plugin.md)).

Las plantillas no traen `package.json`, así que en ellas el comando es siempre `node sdk/dev.mjs push`. `npm run push`
solo existe donde un `package.json` define el script `push` (los esqueletos de juego y de paquete de `init.mjs` lo traen).

### Paso 4. Prepara el aparato { #sbs-device }

Primero enciende las **Opciones de desarrollador** de Android: en **Ajustes ▸ Acerca del teléfono** (o **Información del
dispositivo**; en una TV, **Ajustes ▸ Sistema ▸ Acerca de**), toca **Número de compilación** siete veces seguidas. El
nombre exacto cambia según la marca.

- **Teléfono, por cable:**
    1. **Opciones de desarrollador ▸ Depuración por USB**: actívala.
    2. Conecta el teléfono al computador con un cable USB que pase datos.
    3. En el teléfono aparece **¿Permitir la depuración por USB?**: marca **Permitir siempre desde este computador** y toca
       **Permitir**.
- **TV o TV box, por la red:**
    1. **Opciones de desarrollador ▸ Depuración de red** (o «Depuración por ADB», o «Depuración por USB» en Google TV):
       actívala.
    2. Busca la IP de la TV en sus ajustes de red (algo como `192.168.1.50`). La TV y el computador deben estar en la misma
       red.
    3. En el computador:

        ```
        adb connect 192.168.1.50:5555
        ```

    4. En la TV aparece **¿Permitir la depuración?**: marca **Permitir siempre** y acepta. Si `adb connect` dijo
       `failed to authenticate`, acepta en la TV y corre `adb connect` otra vez.

Revisa que adb lo ve:

```
adb devices
```

El aparato debe salir con la palabra `device` al lado (por ejemplo `R58M123ABC  device` o `192.168.1.50:5555  device`).
Si dice `unauthorized`, falta aceptar el aviso en el aparato; si no sale nada, revisa el cable o la IP.

### Paso 5. Enciende el interruptor en Kino { #sbs-switch }

Necesitas **Kino 1.1.0 o más nuevo** en el aparato (el de la comunidad o el de Play Store). En Kino:
**Ajustes ▸ Ajustes de todos los perfiles ▸ Plugins ▸ Modo desarrollador de plugins**, y enciéndelo. Aparece una marca
**DEV** en todas las pantallas mientras está encendido. [Más sobre el interruptor](#switch).

### Paso 6. Primer empuje, sin `--watch` { #sbs-first-push }

Desde la carpeta del plugin:

```
node sdk/dev.mjs push
```

Con el Kino de Play Store agrega `--play` (`node sdk/dev.mjs push --play`). El kit empaqueta el plugin, lo copia al
aparato y escribe una línea con la respuesta de Kino:

- La primera vez sale `needs consent on the device: archive-org 1.6.4`: en el aparato se abre la hoja de instalación de
  siempre; toca **Instalar**. Pasa con el primer empuje de cada plugin y cuando el plugin pide algo nuevo
  ([Cuándo pregunta Kino](#consent)).
- Corre `node sdk/dev.mjs push` otra vez: ahora sale `installed: archive-org 1.6.4`, sin preguntar nada. El plugin ya está en
  Kino, marcado **DEV** en Plugins.

Cualquier otra línea está en [la tabla de respuestas](#what-it-does) y en [Errores comunes](#troubleshooting).

Si usas un asistente de IA con el [servidor MCP del kit](mcp.md), él puede hacer este empuje único por ti (la herramienta
`kino_push`, ver [Servidor MCP](mcp.md#kino-push)); `--watch` siempre corre en tu terminal.

### Paso 7. Déjalo corriendo con `--watch` { #sbs-watch }

```
node sdk/dev.mjs push --watch
```

(`npm run push -- --watch` solo si tu `package.json` define el script `push`.) Hace un empuje enseguida y luego escribe
`watching <carpeta> (Ctrl+C to stop)` y se queda esperando. Deja esa terminal abierta y trabaja en tu editor: cada vez que
guardas un archivo que cambió, unos 0,4 s después vuelve a empujar y escribe otra línea `installed: …`. Si la pantalla o el
juego del plugin están abiertos en Kino, se recargan solos; si no, ábrelo para ver el cambio. Un error no detiene la
vigilancia: corrige y guarda otra vez.

- **Varios aparatos conectados:** di a cuál con `--device` y el nombre que muestra `adb devices`:
  `node sdk/dev.mjs push --watch --device 192.168.1.50:5555`. Para dos aparatos a la vez, abre una terminal por aparato.
- **El Kino de Play Store:** agrega `--play`.
- **Tus registros:** en otra terminal, `adb logcat -s KinoPlugin/archive-org KinoDev` (cambia `archive-org` por el `id` de
  tu plugin; [más](#logcat)).

### Paso 8. Detenlo { #sbs-stop }

En la terminal de `--watch`, oprime **Ctrl+C**. Cuando termines de probar, apaga **Modo desarrollador de plugins** en Kino.

### Paso 9. Si algo falla { #sbs-problems }

| Lo que ves | Qué hacer |
| --- | --- |
| `node` no se reconoce / `command not found` | Node no está instalado o la terminal es anterior a la instalación: abre una nueva ([paso 1](#sbs-node)). |
| `spawnSync adb ENOENT` | El kit no encuentra adb: agrégalo al `PATH` o pásalo con `--adb <ruta>` ([paso 2](#sbs-adb)). |
| `no kino-plugin.json in <carpeta>` | No estás dentro de la carpeta del plugin: entra con `cd` ([paso 3](#sbs-plugin)). |
| `Command failed: adb … shell mkdir …` | adb no llegó al aparato. Corre `adb devices`: si no sale nada, conéctalo ([paso 4](#sbs-device)); si dice `unauthorized`, acepta el aviso en el aparato; si salen varios, usa `--device <serial>`. |
| `devmode off` | Enciende el interruptor ([paso 5](#sbs-switch)). |
| `no answer from Kino in 60 s …` | Ese Kino no está instalado o es anterior a 1.1.0; con el Kino de Play Store usa `--play`. |
| `refused: <motivo>` | Kino rechazó el plugin; el motivo dice qué arreglar. Corre `node sdk/validate.mjs .` ([la tabla de respuestas](#what-it-does)). |
| `--watch` no hace nada al guardar | Revisa `node -v` (necesita 20 o más nuevo), que guardas dentro de esa carpeta y no en `node_modules/`, `.git/` ni `packs/`, y que el archivo de verdad cambió. |

El resto está en [Errores comunes](#troubleshooting).

## 1. Activa la depuración por adb en el aparato { #adb }

- **Teléfono:** Opciones de desarrollador de Android ▸ **Depuración por USB** (y conéctalo por cable), o **Depuración
  inalámbrica** (`adb pair <ip>:<puerto>` y luego `adb connect <ip>:<puerto>`).
- **TV o TV box:** Opciones de desarrollador ▸ **Depuración de red** (o «Depuración por ADB»), y `adb connect <ip>:5555`.

`adb devices` debe listarlo. Usa el `adb` de las *platform-tools* de Android (o pásale otro con `--adb` o la variable `ADB`).

## 2. Enciende el interruptor en Kino { #switch }

**Ajustes ▸ Ajustes de todos los perfiles ▸ Plugins ▸ Modo desarrollador de plugins** (*Plugin developer mode*).

- Viene **apagado**.
- Es solo de **este aparato**: nunca se sincroniza con los otros aparatos de la persona ni se restaura desde una copia de
  seguridad.
- Mientras está encendido, Kino muestra una pequeña marca **DEV** en todas las pantallas, para que no se te olvide.

## 3. Empuja el plugin { #push }

Desde la carpeta del plugin (con `sdk/` copiada dentro, como siempre):

```
npm run push                   # las plantillas de juego y de paquete lo traen; si no: node sdk/dev.mjs push
npm run push -- --watch        # vuelve a empujar cada vez que guardas (npm necesita el -- antes de las opciones del kit)
node sdk/dev.mjs push mi-plugin --device R58M123 --watch
```

Si tu `package.json` no tiene el script, agrégalo:

```json
{ "scripts": { "push": "node sdk/dev.mjs push" } }
```

| Opción | Qué hace |
| --- | --- |
| `[carpeta]` | La carpeta del plugin (la actual por defecto). |
| `--device <serial>` (o `-s`) | El aparato de `adb devices` al que empujar (hace falta cuando hay más de uno conectado). |
| `--watch` | Vigila la carpeta (no `node_modules/`, `.git/` ni `packs/`) y vuelve a empujar 0,4 s después del último guardado que cambió el contenido de un archivo (Node 20 o más nuevo). Un error no detiene la vigilancia: se dice y el siguiente guardado lo intenta otra vez. |
| `--package <id>` / `--play` | El Kino al que empujar: `com.arkiv.player.light` por defecto (el APK de la comunidad); `--play` para la versión de Play Store (`app.kinoverse`). |
| `--dest app` / `--dest download` | Dónde queda el archivo: la carpeta propia de Kino (`/sdcard/Android/data/<paquete>/files/kino-dev/`, por defecto, que Kino lee sin ningún permiso) o `/sdcard/Download/kino-dev/` (Kino la lee solo donde Android lo deja: «Acceso a todos los archivos» en Android 11 y posteriores). |
| `--build "<comando>"` | Corre un comando antes de cada empuje (el `npm run push` de la plantilla de paquete pasa `--build "npm run build"`). |
| `--adb <ruta>` | El `adb` que se usa (o la variable `ADB`); si no, `adb` del `PATH`. |

### Qué hace el kit { #what-it-does }

1. Empaqueta el plugin en un `.kinoplugin` con exactamente los archivos que tiene la exportación propia de Kino
   ([Exportar e importar un plugin](plugin-files.md)): el manifiesto, su entrada, sus íconos y, para un juego, `kino-files.json`
   y cada archivo de `game/`; nunca `packs/`. Antes refresca la lista de archivos de un juego, como `npm run build`.
2. Lo copia al aparato con `adb push`.
3. Le pide a Kino que lo instale (enviando el sha256 del archivo).
4. Imprime la respuesta de Kino:

| Respuesta | Qué significa |
| --- | --- |
| `installed: <id> <versión>` | Instalado. Si la pantalla o el juego del plugin están abiertos, se recargan en su sitio: un juego empieza de nuevo con los archivos nuevos y conserva su `localStorage` y su `kino.storage`; una pantalla le vuelve a pedir el árbol a tu código. |
| `needs consent on the device: <id> <versión>` | Kino abrió Plugins con la hoja de consentimiento normal: toca **Instalar** en el aparato. Todavía no se instaló nada. |
| `refused: <motivo>` | Los mismos rechazos que al abrir un `.kinoplugin` (un manifiesto inválido, un archivo que el manifiesto no nombra, un id que es de otro autor…), un archivo fuera de las dos carpetas de arriba, o un archivo cuyo sha256 no es el enviado. |
| `devmode off` | El interruptor está apagado en el aparato: no se leyó nada. |

Con `refused` y `devmode off` el kit borra la copia que empujó, así que no queda nada en la carpeta. Sin `--watch`, el comando
termina con código 0 solo si la respuesta fue `installed`; sin respuesta de Kino en 60 s dice `no answer from Kino in 60 s`.

## 4. Lee tus registros { #logcat }

```
adb logcat -s KinoPlugin/<id> KinoDev
```

- `KinoPlugin/<id>`: tus líneas de `kino.log`, que un plugin empujado escribe **siempre** con su propia etiqueta (no hace
  falta encender «Modo debug»), y los errores de la página de un juego empujado, con su mensaje cortado a 300 caracteres.
- `KinoDev`: las respuestas de cada empuje.

## Cuándo pregunta Kino { #consent }

- **El primer empuje de un id** siempre muestra la hoja de consentimiento en el aparato, igual que un empuje sobre un plugin
  con ese id que **no** instaló el modo desarrollador (uno de una tienda, de un repositorio o de un archivo que abriste).
- Después, un empuje que **no pide nada nuevo** se instala sin preguntar, como una actualización aprobada.
- Uno que **pide algo nuevo** (un host, un permiso, una capacidad, el acceso a cualquier host, la telemetría…) vuelve a
  mostrar la hoja.

Un plugin instalado así es un **plugin local** marcado **DEV** en Plugins: no tiene dirección, nunca busca actualizaciones y se
queda solo en este aparato (nunca se ofrece a los otros aparatos de la persona). **Las firmas no se comprueban en un
empuje**: para probar la firma, publica e instala desde tu repositorio ([Plugins firmados](signed.md)).

## Seguridad: quién puede empujar { #security }

- El receptor de Kino está protegido por el permiso `DUMP` de Android, así que un empuje solo puede venir de **adb**, o de una
  app a la que alguien le dio `DUMP` con adb (`pm grant`).
- Aun así: el interruptor tiene que estar encendido (viene apagado, y con él apagado Kino ignora todo empuje sin leer nada); el
  primer empuje de un id y todo lo nuevo se preguntan en el aparato; y Kino solo instala un archivo de las dos carpetas de
  arriba cuyo sha256 es el que el kit envió por adb con el empuje (el archivo se borra en cuanto se lee).
- **Apágalo cuando termines.**

## Errores comunes { #troubleshooting }

| Lo que ves | Qué revisar |
| --- | --- |
| `devmode off` | Enciende **Modo desarrollador de plugins** en el aparato (paso 2). |
| `Command failed: <adb> shell mkdir -p …` | Conecta el aparato o pasa `--device <serial>` con uno de `adb devices`. |
| `no answer from Kino in 60 s (is <paquete> installed and up to date?)` | El Kino al que empujas no está instalado o es anterior a 1.1.0. Con la versión de Play Store usa `--play`. |
| `refused: …` con `--dest download` | Puede que Kino no tenga «Acceso a todos los archivos»: usa el destino por defecto (`--dest app`). |
| `needs consent on the device` en cada empuje | Tu cambio pide algo nuevo (un host, una capacidad…): toca **Instalar** en el aparato. |
| `--watch` no reacciona | Necesita Node 20 o más nuevo, y no vigila `node_modules/`, `.git/` ni `packs/`. |

Para todo lo que se puede probar sin aparato (cada función, las fixtures grabadas, las pantallas en el visor), sigue usando
[el kit de Node](test-locally.md).
