# Historial de cambios · Jellyfin iPad 3

Registro cronológico del proyecto. Complementa el historial de Git con las decisiones, fallos encontrados y pruebas realizadas.

> No incluir tokens, contraseñas, `localStorage` del iPad ni registros con `ApiKey` en este archivo ni en mensajes públicos.

---

## 26 de diciembre de 2026 · Repaso visual (solo CSS e iconos SVG)

- Objetivo: interfaz más cuidada sin añadir dependencias, recursos externos ni JS de peso (iOS 8 / iPad 3).
- `index.html`:
  - Tema oscuro más contrastado (`#07090e` de fondo, superficies `#0f1219`, bordes translúcidos) y azul Jellyfin (`#00a4dc`) como acento, con toque violeta en el icono del logo.
  - Barra superior con marca «Jellyfin» e iconos SVG en línea (Inicio, Buscar, Ajustes) y pestaña activa con subrayado azul.
  - Títulos de sección en mayúsculas con barra azul; bibliotecas como botones con icono según su tipo (`libIcon()`, solo añade SVG en línea al HTML generado).
  - Tarjetas con borde sutil y radio 10, barra de progreso sobre pista oscura; rejilla y carrusel sin cambios de lógica.
  - Ficha: póster con sombra, título 26 px, botón principal limitado a 420 px de ancho, botones secundarios más cómodos, sinopsis con ancho de lectura y episodios en tarjeta con filas separadas.
  - Login: tarjeta centrada y con más aire, logo con icono degradado, etiquetas en mayúsculas y campos con foco azul.
  - Ajustes en tarjeta; toast con borde; cargador giratorio CSS (`.loading:before`) y estilos de scrollbar (solo navegadores de escritorio).
  - El único degradado es el del icono del logo; el resto son colores planos.
- Sin cambios en `proxy_server.py`, en la API ni en la lógica de reproducción/subtítulos. Sin `var()` CSS (no existe en iOS 8) ni gradientes en elementos repetidos.
- Comprobado: `index.html` pasa `node --check` y sigue siendo ES5 puro (sin `let`/`const`/flechas/`fetch`/`Promise`); renderizado con un mock de Jellyfin en Chromium (login, inicio, biblioteca, ficha de serie y de película, ajustes; horizontal y vertical) sin errores de consola.

## 18 de diciembre de 2026 · Sesión de verificación y correcciones

### 1. Verificación de coherencia entre documentación, proxy y app

**Objetivo:** comprobar que `README.md` describía lo que realmente había en `proxy_server.py` e `index.html`.

**Comprobaciones realizadas:**

- `proxy_server.py` en ejecución en el PC (puerto `8080`).
- `GET /jellyfin/System/Info/Public` → `200 OK` con datos de Jellyfin `12.4.0` (`MI-JELLYFIN`).
- `POST /jellyfin/Users/AuthenticateByName` sin credenciales → llega a Jellyfin y responde `400`.
- Archivo estático `/` → `200 OK`.
- `python3 -m py_compile proxy_server.py` → correcto.
- Prueba unitaria de `filter_subtitle_track()` con un manifiesto de ejemplo → conserva la pista solicitada y la marca `DEFAULT=YES` / `AUTOSELECT=YES`.
- Comprobación de que `proxy_server.py` mantiene: streaming por bloques de 64 KiB, `Content-Range`, `Accept-Ranges`, `Content-Length`, respuestas `206`, cierre de conexión sin longitud, `Accept-Encoding: identity`, ocultación de `ApiKey` en logs y cabeceras `Cache-Control: no-store`.
- Carga de `index.html` en Chromium headless → sin errores de sintaxis ni de consola.
- Comprobación de que `index.html` no contenía `const`, `let`, flechas, backticks ni `fetch` (ES5).

**Resultado:**

- `proxy_server.py` coincidía con lo documentado.
- `README.md` estaba desactualizado: seguía describiendo subtítulos incrustados con `SubtitleMethod=Encode`, burn-in y menú CC nativo.
- El filtro de subtítulos del proxy se confirmó como **código heredado**: la app ya no envía `SubtitleStreamIndex`, porque los subtítulos se resuelven con overlay HTML.

### 2. Alineación de documentación y limpieza de ajuste muerto

Cambios realizados:

- **`README.md`:**
  - Sustituida la descripción de `SubtitleMethod=Encode` por overlay HTML con `SubtitleProfiles: [{ Format: 'vtt', Method: 'Drop' }]`.
  - Actualizado el flujo de reproducción: los subtítulos no cambian el plan del servidor ni recodifican el vídeo.
  - Actualizadas las tablas de decisión del reproductor, limitaciones, solución de problemas y detalles técnicos.
  - El filtro del proxy queda documentado como heredado y fuera del uso normal.
- **`index.html`:**
  - Eliminado el ajuste “Idioma preferido de subtítulos”, que había quedado sin efecto cuando `chosenSubIndex()` pasó a devolver `-1` por defecto.
  - Eliminados `state.subLang` y la función `languageMatches()`, ya sin uso.
  - Verificado con Chromium headless sin errores.

### 3. Fallo al elegir subtítulo tras una reproducción previa

**Síntoma reportado:**

1. Reproducir un vídeo sin subtítulos.
2. Salir al detalle.
3. Elegir un subtítulo y pulsar Reproducir.
4. El vídeo no arrancaba.
5. Salir a la biblioteca, volver a entrar en la ficha, elegir subtítulo y reproducir → entonces sí funcionaba.

**Causa:**

- El `onchange` del `<select>` de subtítulos vaciaba `playCache` y repetía `PlaybackInfo`.
- Después `fetchAndPlayWithSubtitles()` esperaba a que terminara la descarga del SRT antes de llamar a `startPlayback()`.
- En iOS 8, al quedar `video.play()` fuera del gesto del usuario (tras peticiones asíncronas), el autoplay se bloquea.
- Al volver a entrar en la ficha el plan ya estaba en caché y el flujo cambiaba lo suficiente para que el gesto se conservara.

**Corrección:**

- Elegir subtítulo ahora solo actualiza `subChoice[item.Id]`; no invalida `playCache` ni repite `PlaybackInfo`.
- `fetchAndPlayWithSubtitles()` llama a `startPlayback()` de inmediato (dentro del gesto del usuario) y descarga el SRT en paralelo.
- Cuando llega el SRT, se asignan los cues y se llama a `updateSubOverlay()`.
- Añadido `subLoadSeq` para descartar respuestas de subtítulos de una reproducción anterior.
- Eliminado el re-render innecesario del selector dentro de `playCurrent()`.
- `startPlayback()` deja siempre preparado el `<span>` de `#subOverlay` para poder pintar cues que lleguen después.
- `onVideoEnded`, `autoTranscodeFallback` y `forceCompatible` siguen usando el mismo flujo.

**Confirmación del usuario:** el fallo de no reproducir quedó corregido.

### 4. Subtítulos en pantalla completa nativa

**Síntoma reportado:** los subtítulos funcionaban en modo normal, pero no aparecían al entrar en pantalla completa.

**Causa:** en pantalla completa nativa, iOS 8 saca el vídeo a una capa del sistema (AVPlayer); el overlay HTML de `#subOverlay` no se dibuja en esa capa.

**Corrección:**

- Añadidas `vttTime()` y `cuesToVtt()` para convertir los cues ya parseados a WebVTT.
- Añadida `attachNativeTrack(video, cues)`:
  - Crea un `<track kind="subtitles">` con Blob URL (`text/vtt`) y fallback a `data:` URI.
  - La pista se mantiene en modo `hidden` en reproducción normal para seguir mostrando el overlay HTML amarillo.
  - En `webkitbeginfullscreen` se pone en modo `showing` (con reafirmación a los 150 ms).
  - En `webkitendfullscreen` vuelve a `hidden` y se refresca el overlay HTML.
- Añadidas `setNativeTracksMode()` y `removeNativeTracks()` para activar/desactivar y liberar pistas y Blob URLs.
- Las pistas se limpian al renovar el `<video>`, cerrar el player y ocultar overlays.
- `attachNativeTrack()` comprueba `video.webkitDisplayingFullscreen` para el caso de que el SRT llegue ya estando en pantalla completa.

**Confirmación del usuario:** los subtítulos aparecen también en pantalla completa.

### 5. Marco negro del subtítulo nativo y vídeo desplazado hacia abajo

**Síntomas reportados:**

1. En pantalla completa el subtítulo nativo aparecía en blanco con un marco negro semitransparente.
2. Al elegir subtítulo y reproducir, el vídeo aparecía desplazado hacia la parte baja de la pantalla; al arrastrar un poco con el dedo hacia arriba se recolocaba.
3. Al tocar el desplegable de subtítulos en la ficha, la página parecía hacer un scroll sola.

**Primer intento (insuficiente):**

- Añadidas reglas CSS `video::cue`, `video::-webkit-media-text-track-display`, `-display-backdrop` y `-container` para quitar el fondo y mantener texto amarillo con sombra.
- `renewVideoElement()` pasó de `cloneNode(false)` a `document.createElement('video')`, creando un `<video>` nuevo con los atributos `controls`, `playsinline`, `webkit-playsinline` y `preload="metadata"`.
- `#video` pasó a `position:absolute; top:0; left:0; width:100%; height:100%`.
- `#player` con `overflow:hidden` y `-webkit-overflow-scrolling:auto`.
- Reset de `dom.player.scrollTop` / `scrollLeft` al abrir.

**Causa restante identificada:**

- El documento seguía siendo desplazable en iOS 8; al enfocar el `<select>` nativo, Safari podía desplazar la página/vista.
- `#detail` y `#player` eran dos overlays `position:fixed` con scroll táctil (`-webkit-overflow-scrolling:touch`) superpuestos, lo que favorecía el desfase de capas fijas en iOS 8.
- El foco permanecía en el `<select>` después de elegir.

**Corrección final:**

- `html, body` con `height:100%; overflow:hidden`; el documento ya no hace scroll.
- `#main` (biblioteca) y `#login` tienen scroll interno propio con `overflow-y:auto` y `-webkit-overflow-scrolling:touch`.
- El `onchange` de `#subSelect` hace `this.blur()` para soltar el foco y evitar el scroll automático de iOS 8.
- `startPlayback()` oculta `#detail` (`overlay hidden`) antes de mostrar `#player`, deja una sola capa fija activa y ejecuta `window.scrollTo(0, 0)`.
- `closePlayer()` vuelve a poner `#detail` visible y llama a `renderDetail(currentItem)` antes de ocultar el player; se mantiene la transición sin parpadeo.
- Se mantiene la pista WebVTT nativa solo para pantalla completa y el overlay HTML amarillo para modo normal.

**Pruebas realizadas en PC:**

- `python3 -m py_compile proxy_server.py` → correcto.
- Chromium headless sobre `http://127.0.0.1:8080/` → sin errores de sintaxis ni de consola.
- Proxy sin cambios en esta fase; sigue sirviendo estáticos y reenviando `/jellyfin/...`.

**Confirmaciones del usuario en iPad:**

- Subtítulos correctos en todas las condiciones.
- Reproducción tras elegir subtítulo desde la ficha sin volver a la biblioteca: correcta.
- Vídeo ya colocado en su sitio, sin arrastrar el dedo.
- Desplegable de subtítulos sin scroll raro de la página.
- Funcionamiento general calificado como impecable.

---

## Estado de archivos tras estas sesiones

- `index.html`: cliente activo con overlay HTML, pista WebVTT nativa para pantalla completa, arranque de vídeo inmediato, scroll bloqueado y una sola capa fija durante la reproducción.
- `proxy_server.py`: upstream configurable (`host`, `https://host` o `http://host:8096`), caché solo en estáticos, sirve únicamente `/` e `/index.html`, oculta credenciales en logs y marca la página con `window.__JELLYFIN_PROXY__` para que el cliente use el proxy sin depender de `?proxy=1`.
- `README.md`: manual de uso y despliegue.
- `docker-compose.yml`: despliegue en contenedor con `--network host` y Jellyfin local por HTTP.
- `CHANGELOG.md`: este historial.

## Despliegue en el NAS y publicación (18 dic 2026)

- `proxy_server.py` acepta `--upstream` con esquema, host y puerto; se despliega en contenedor `python:3-alpine` con red del host y `--upstream http://127.0.0.1:8096`, de modo que el firewall no necesita abrir el 8096.
- `Cache-Control: no-store` se aplica solo a los estáticos; se respetan las cabeceras de caché de Jellyfin para medios.
- `index.html`: comprobación de sesión con `pViews()` (coherente con Jellyfin 12) y `hideOverlays()` detiene el envío de progreso y manda `Stopped`.
- El proxy inyecta una marca en la página servida para que la app detecte el proxy automáticamente aunque se abra sin `?proxy=1` o desde un icono de pantalla de inicio.
- Repositorio saneado y publicado como software libre bajo licencia GPL-3.0.

## Pendientes opcionales

- Investigar la causa exacta del fallo de AVFoundation por HTTPS directo (TLSFix / raíces instaladas / cadena ECDSA), sin cambios en el iPad.
- Implementar controles HTML propios si se quiere sustituir a los controles nativos.
- Probar el certificado RSA 2048 encadenado a `ISRG Root X1` para eliminar la dependencia del proxy.

---

## Preparación del repositorio para GitHub (misma fecha)

- `proxy_server.py` reescrito para producción/uso general:
  - Configuración por `--host`, `--port`, `--upstream`, `--prefix`, `--timeout`, `--index` o variables de entorno `PROXY_HOST`, `PROXY_PORT`, `JELLYFIN_UPSTREAM`, `JELLYFIN_PREFIX`, `UPSTREAM_TIMEOUT`.
  - Eliminado el filtro heredado `filter_subtitle_track()` y su rama en `_proxy()`.
  - El servidor estático sirve **solo** `/` e `/index.html`; el resto devuelve `404` (evita exponer código, documentación o `.git`).
  - Logs ocultan `ApiKey`, `api_key` y `token`.
  - Mantiene streaming por bloques de 64 KiB, rangos/206, cabeceras de longitud, `Accept-Encoding: identity`, cierre de conexión sin longitud y `Cache-Control: no-store`.
- Eliminados archivos de diagnóstico, copias antiguas y `__pycache__`.
- Añadido `.gitignore`.
- Probado en puerto temporal `8082`:
  - `GET /` → `200`, `index.html` idéntico byte a byte.
  - `/proxy_server.py`, `/README.md`, `/.git/config` → `404`.
  - `GET /jellyfin/System/Info/Public` → `200`; `POST /jellyfin/Users/AuthenticateByName` vacío → `400` desde Jellyfin.
  - Log de prueba con `ApiKey=SECRETO_DE_PRUEBA` mostrado como `<oculto>`.
- `python3 -m py_compile proxy_server.py` → correcto.
- Repositorio Git local inicializado (`main`) con el estado funcional y `.gitignore`.
- Proxy nuevo arrancado en el puerto `8080` (sustituye al anterior); `GET /` y `/jellyfin/System/Info/Public` → `200`, `/proxy_server.py` → `404`.
- Diagnóstico TLS preliminar en el iPad por SSH; sin cambios en el iPad.
- Eliminada la copia temporal `/tmp/opencode/ipad-http.localstorage` y los archivos temporales de inspección de certificados.
- Repositorio publicado en GitHub: `git@github.com:backward7400/jellyfin-ipad3.git`, rama `main`.

### Archivos del proyecto

- `index.html`: cliente web activo.
- `proxy_server.py`: proxy HTTP local configurable.
- `README.md`: manual de uso y despliegue.
- `CHANGELOG.md`: historial cronológico de cambios.
- `.gitignore`: exclusión de logs, `__pycache__` y temporales.

### Notas de despliegue y TLS

- Instrucciones para clonar y ejecutar `proxy_server.py` en un NAS (incluido ejemplo de servicio `systemd`).
- Comprobaciones `curl` esperadas y URL `?proxy=1` para el iPad.
- Observación del certificado ECDSA moderno de Let's Encrypt y de la limitación de AVFoundation en iOS 8; procedimiento recomendado para emitir un certificado RSA 2048 con cadena clásica a `ISRG Root X1`.
- Plan alternativo si el certificado RSA tampoco resuelve la reproducción directa.
