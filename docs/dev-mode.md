# Modo desarrollador de plugins: probar en el aparato { #dev-mode }

!!! note "Disponible desde Kino 1.1.0"
    El modo desarrollador llega con Kino 1.1.0 y funciona con el Kino normal (la versión de la comunidad y la de Play Store),
    sin compilar nada. No depende del `apiVersion` de tu plugin.

El [kit de Node](test-locally.md) corre tu código en Node. Para verlo **dentro de Kino**, en un teléfono o una TV de verdad,
sin publicar una versión ni abrir un archivo a mano, empújalo desde tu computador por **adb**: un comando empaqueta el plugin,
lo copia al aparato y le pide a Kino que lo instale; con `--watch` lo vuelve a empujar cada vez que guardas, y si la
pantalla o el juego del plugin están abiertos se recargan solos.

```
npm run push -- --watch        # o: node sdk/dev.mjs push --watch
```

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
| `adb: no devices/emulators found` o `more than one device` | Conecta el aparato o pasa `--device <serial>` con uno de `adb devices`. |
| `no answer from Kino in 60 s (is <paquete> installed and up to date?)` | El Kino al que empujas no está instalado o es anterior a 1.1.0. Con la versión de Play Store usa `--play`. |
| `refused: …` con `--dest download` | Puede que Kino no tenga «Acceso a todos los archivos»: usa el destino por defecto (`--dest app`). |
| `needs consent on the device` en cada empuje | Tu cambio pide algo nuevo (un host, una capacidad…): toca **Instalar** en el aparato. |
| `--watch` no reacciona | Necesita Node 20 o más nuevo, y no vigila `node_modules/`, `.git/` ni `packs/`. |

Para todo lo que se puede probar sin aparato (cada función, las fixtures grabadas, las pantallas en el visor), sigue usando
[el kit de Node](test-locally.md).
