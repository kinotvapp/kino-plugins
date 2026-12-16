# Avisos push de tu plugin { #push-notices }

!!! note "Disponible con Kino 1.0.0"
    Un **aviso de plugin** es una notificación push que envías a las personas que tienen tu plugin instalado. No es lo mismo que
    los [avisos en la campanita](notifications.md), que tu plugin publica desde dentro de la app. Aquí envías desde **fuera**:
    un panel, tu servidor o tu CI.

## Qué es y quién lo recibe { #what }

Escribes un aviso corto (título y texto, en español, en inglés o en ambos) y Kino lo muestra como una notificación de Android.

Llega a un aparato solo si se cumple **todo** esto:

- la persona tiene **tu plugin instalado**;
- usa **Kino 1.0.0 o más nuevo**;
- el aparato tiene **servicios de Google Play** (Fire TV no los tiene, así que no recibe push);
- las notificaciones de Kino están **activadas**.

Cómo se ve: el aviso siempre usa el **ícono y el nombre de tu plugin instalado** (lo que venga dentro del mensaje se ignora),
en **su propio canal de Android** agrupado bajo **"Avisos de plugins"**. La gente puede **silenciar tu canal** en los ajustes de
Android. Los avisos de un plugin +18 **no se muestran mientras el bloqueo de adultos esté activo**. El mismo aviso llega a
todos: no puedes dirigirlo a una persona y no hay estadísticas de lectura ni de entrega.

## Requisitos { #requirements }

- Un **repositorio público de GitHub** con el topic **`kino-plugin`**.
- Eres **admin** de él (propietario, colaborador o miembro de la organización con permiso de admin). Se comprueba en cada llamada.
- Un `kino-plugin.json` con **`id`** en la rama por defecto. Para los avisos **no** hace falta firma (para la
  [bóveda de secretos](secrets-vault.md) sí).

## Paso 1: entra al panel { #panel }

1. Abre **<https://secrets.kinoverse.app/admin>** y pulsa **"Entrar con GitHub"** (permiso `public_repo`; la sesión dura 8 h y
   **"Salir"** la cierra).
2. Verás tus repositorios donde eres admin y que tienen el topic `kino-plugin`. Haz clic en tu plugin.
3. Se abre una ventana con dos pestañas, **"Secreto"** y **"Avisos"**. Abre en "Secreto": pasa a **"Avisos"**.

Si el repo no tiene `id`, el panel dice "El repo no tiene un kino-plugin.json con id.".

![Lista de tus plugins en el panel, después de entrar con GitHub](assets/push-notices/panel-plugins.png)

## Paso 2: envía uno a mano { #by-hand }

La pestaña empieza con "Avisos a quienes tienen tu plugin instalado · 1 al día y 3 por semana". Rellena:

- **"Título (español)"** y **"Texto (español)"**;
- **"Title (English, opcional)"** y **"Text (English, opcional)"**;
- el campo de **destino** (por defecto `home`): al tocar el aviso, Kino abre tu plugin y le pasa este valor; tu plugin decide a
  dónde llevar a la persona (mira el [paso 5](#tap)). `home` es el inicio del plugin.

Con un solo idioma, ese texto les llega a todos. Límites: título hasta **65** caracteres, texto hasta **240**.

Una línea te dice tu cupo: "Te queda N aviso hoy (llevas M esta semana)." o "Sin cupo: N hoy, M esta semana.". Pulsa
**"Enviar aviso"**; el botón responde "Enviado ✓" o el error. Más abajo, **"Últimos avisos"** lista tus últimos 10 envíos con
fecha, título y resultado: "enviado (es + en)", "enviado en es, falló en en" o "no salió (...)".

![La pestaña Avisos con un aviso listo para enviar, el cupo, los últimos avisos y la sección de la llave](assets/push-notices/panel-avisos.png)

## Paso 3: genera tu llave { #key }

Para enviar desde un servidor o un CI necesitas una llave. En la misma pestaña, sección **"Llave para tu servidor o tu CI"**:

1. Pulsa **"Generar llave"** y confirma ("¿Generar una llave nueva? La anterior deja de funcionar.").
2. La llave (`kpn_` + 43 caracteres) se muestra **una sola vez**: "Cópiala ahora: no se vuelve a mostrar." Usa **"Copiar"**. Kino
   guarda solo su hash.
3. Guárdala como **secreto de tu CI** (por ejemplo un secreto de GitHub Actions llamado `KINO_PUSH_KEY`) o en tu servidor.
   **Nunca la pongas en el código de tu plugin**: los repositorios de plugins son públicos.

Hay **una llave activa por plugin**. **Rota** con "Generar llave" (la anterior deja de funcionar al instante). **"Revocar"** la
desactiva sin reemplazarla ("Llave revocada."). La llave recuerda el `id`, el nombre y el ícono de tu plugin **en el momento de
generarla**: si cambias el `id` en `kino-plugin.json`, genera una llave nueva. Los envíos desde el panel siempre leen el archivo actual.

![La llave recién generada: se muestra una sola vez](assets/push-notices/panel-llave.png)

## Paso 4: envía desde tu servidor o tu CI { #api }

`POST https://secrets.kinoverse.app/push/plugin`, con las cabeceras `Authorization: Bearer kpn_...` y
`Content-Type: application/json`. El cuerpo pesa como máximo 8 KB:

```json
{
  "es": { "title": "Nuevo capítulo", "body": "Ya está el capítulo 5 de Mi Serie" },
  "en": { "title": "New episode", "body": "Episode 5 of My Show is out" },
  "dest": "series:mi-serie"
}
```

- Al menos uno de `es` / `en`. Dentro de cada uno, `title` **y** `body` son obligatorios (se recortan los extremos y se quitan
  los caracteres de control antes de contar; vacío cuenta como ausente).
- `title` hasta 65 caracteres, `body` hasta 240.
- Con un solo idioma, el mismo texto va a los dos; con ambos, cada uno al suyo.
- `dest` es opcional (por defecto `"home"`): cualquier valor sin espacios ni caracteres de control, hasta 200 caracteres. Kino se
  lo pasa a tu plugin tal cual.

```sh
curl -sS -X POST https://secrets.kinoverse.app/push/plugin \
  -H "Authorization: Bearer $KINO_PUSH_KEY" -H "Content-Type: application/json" \
  -d '{"es":{"title":"Nuevo capítulo","body":"Ya está el capítulo 5 de Mi Serie"},"en":{"title":"New episode","body":"Episode 5 of My Show is out"},"dest":"series:mi-serie"}'
```

### Respuestas

| Código | Cuerpo | Significado |
|---|---|---|
| 200 | `{"send_id":"9f1c...","sent":{"es":{"topic":"plugin.demo.es","ok":true},"en":{"topic":"plugin.demo.en","ok":true}},"quota":{"day":1,"week":1,"left":0}}` | Enviado. Si Google falla en un idioma, ese trae `{"ok":false,"error":"fcm_failed"}` y sigue siendo 200. Un aviso que no salió en ningún idioma no cuenta para el cupo. |
| 400 | `{"error":"<código>","message":"..."}` | `missing_text` (sin texto en ningún idioma, o falta o está vacío un título o cuerpo), `too_long`, `bad_text` (un idioma que no es un objeto), `bad_dest`. |
| 400 | `{"detail":"invalid_json"}` | El cuerpo no es un objeto JSON. |
| 401 | `{"detail":"bad_key"}` | Llave ausente, desconocida o revocada. |
| 413 | `{"detail":"too_large"}` | Más de 8 KB. |
| 429 | `{"error":"rate_limited","message":"..."}` | El plugin ya usó su cupo. |
| 503 / 502 | `{"error":"push_not_configured"}` / `{"error":"token_failed"}` | El servidor no puede enviar. No es culpa tuya: reintenta más tarde. |

### Cupo

Ventanas **móviles**: como máximo **1 aviso en las últimas 24 horas** y **3 en los últimos 7x24 horas**. Cuenta avisos (español +
inglés es uno) y solo los que salieron en al menos un idioma. El panel y la API **comparten** el cupo del plugin.

### Desde GitHub Actions

Que falle con calma: un aviso que no sale no debería romper tu publicación.

```yaml
- name: Avisar a quienes lo tienen instalado
  run: |
    curl -sS -X POST https://secrets.kinoverse.app/push/plugin \
      -H "Authorization: Bearer ${{ secrets.KINO_PUSH_KEY }}" -H "Content-Type: application/json" \
      -d '{"es":{"title":"Nuevo capítulo","body":"Ya está el capítulo 5"},"en":{"title":"New episode","body":"Episode 5 is out"},"dest":"series:mi-serie"}' \
      || echo "aviso no enviado"
```

## Paso 5: atiende el toque en tu plugin { #tap }

Cuando la persona toca el aviso, Kino abre la pantalla de tu plugin en su **ruta de inicio** con `route.args = { dest }`
(**sin args** si es `"home"`). Llega en `screen({ state, route })` en el primer dibujo y en el evento reservado `open` de
`screenEvent` si la pantalla ya está viva. Si el toque ocurre mientras se reproduce un video, el plugin se abre cuando se cierra el reproductor.

Tu plugin decide a dónde ir: un `dest` conocido (por ejemplo `series:mi-serie`) muestra ese elemento; sin `dest` muestra tu
inicio; un `dest` **desconocido** también debe **mostrar tu inicio**, nunca una pantalla en blanco (el plugin puede ser más
viejo que el aviso).

Hay un ejemplo funcionando en el kit: **el ejemplo `notice-dest` del kit**, en
[`docs/plugins/examples/notice-dest`](https://github.com/kinotvapp/kino-plugin-sdk/tree/main/docs/plugins/examples/notice-dest)
de `kinotvapp/kino-plugin-sdk`. Para las pantallas en sí, mira [Pantallas del plugin](screens.md).

## Buenas prácticas y privacidad { #practice }

- Envía solo **noticias reales**: contenido nuevo, un arreglo importante. Nada de recordatorios de "vuelve a la app": la gente
  silencia los canales rápido.
- Mantén la llave en secreto y rótala si se filtra.
- **La entrega es de mejor esfuerzo**: Google puede entregar tarde, por ejemplo si el teléfono está dormido. No dependas de
  esto para nada crítico.
- **Privacidad:** para recibir avisos, el aparato se suscribe a temas con el nombre de los plugins que tiene instalados
  (`plugin.<id>.<es|en>`), así que **Google se entera de qué plugins tiene un aparato**. El servidor guarda solo la hora, el plugin,
  el canal, el tema, el título y el resultado de cada envío, nunca llaves ni tokens. No hay API para listar envíos pasados: usa
  "Últimos avisos".
