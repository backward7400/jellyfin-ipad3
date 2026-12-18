# Jellyfin · iPad 3 (iOS 8.4.1)

Cliente web **ligero y autónomo** para ver películas de Jellyfin en un iPad 3 (A1430 / iPad3,3) con iOS 8.4.1.

La web oficial de Jellyfin no funciona en iOS 8: usa JavaScript moderno y APIs que Safari 8 no tiene. Esta app evita todo eso:

- **ES5 puro** (sin `let`, `const`, flechas, promesas ni `fetch`).
- **HLS nativo** de Safari → el vídeo H.264 lo decodifica el hardware del iPad 3 (no hay decodificación por software).
- **Subtítulos superpuestos (overlay HTML)**: la app descarga el SRT desde la API de Jellyfin y lo muestra sobre el vídeo, sincronizado con `timeupdate`. Amarillo con sombra negra, sin recodificar el vídeo y sin coste de CPU en el NAS. Solo texto (SRT/ASS/SSA/MOV_TEXT/VTT). Se eligen en la ficha de cada título y por defecto están desactivados. En **pantalla completa nativa** se activa automáticamente una pista WebVTT nativa equivalente para que iOS muestre los subtítulos.
- **Reproducción directa** de MP4/M4V/MOV compatibles (con o sin subtítulos superpuestos).
- **Remux HLS** cuando el contenedor no es compatible o el archivo no admite reproducción directa: se copian las pistas y solo se empaqueta el contenedor.
- **Transcodificación** solo cuando el códec no es compatible (HEVC, AV1, audio AC-3/DTS, 10 bits, 4K…).
- Login, bibliotecas, búsqueda, “Continuar viendo”, series/episodios, reanudar y sincronización de progreso con Jellyfin.

Archivo único: `index.html`. No necesita build, npm ni servidor propio más allá de servirlo por HTTP/HTTPS.

> Para retomar el desarrollo, consulta también [`ESTADO_PROYECTO.md`](ESTADO_PROYECTO.md): contiene el diagnóstico completo, las pruebas realizadas, el estado actual y los problemas pendientes. El registro cronológico de cambios está en [`CHANGELOG.md`](CHANGELOG.md). Para desplegar en el NAS y la prueba del certificado TLS, consulta [`DESPLIEGUE_NAS.md`](DESPLIEGUE_NAS.md).

---

## 1. Requisitos

- Jellyfin **10.8 o superior**, incluida la **12.4.0** de tu servidor. La app detecta la versión en `/System/Info/Public` y usa `/UserViews` + `/UserItems` en 12.x, o las rutas clásicas en 10.x.
- El iPad y el servidor en la misma red (o VPN), con **HTTPS** funcionando en el iPad.
- Usuario y contraseña de Jellyfin (no se guarda la contraseña; solo el token de sesión). No hace falta crear claves API.
- Para transcodificar: CPU suficiente en el NAS. El remux HLS (vídeo ya H.264) apenas consume CPU; la transcodificación real sí.

---

## 2. Desplegar la webapp

### Opción A — Servirla desde el propio Jellyfin (recomendado)

Así la página y la API comparten origen: no hay CORS, ni certificados distintos, ni problemas de contenido mixto.

Copia `index.html` a la carpeta `jellyfin-web` del servidor:

**Docker**

```bash
docker cp index.html <contenedor-jellyfin>:/jellyfin/jellyfin-web/ipad3.html
```

Luego abre:

```
https://jellyfin.example.com/web/ipad3.html
```

(El cliente trae `https://jellyfin.example.com` como marcador de ejemplo: escribe tu dominio real.)

Si Jellyfin está detrás de una subcarpeta (por ejemplo `/jellyfin`):

```
https://TU-DOMINIO/jellyfin/web/ipad3.html
```

> `docker cp` no sobrevive a recrear el contenedor. Vuelve a copiarlo tras actualizar la imagen, o guarda el archivo en un volumen y cópialo al arrancar.

**Linux nativo (paquete .deb/.rpm)**

```bash
sudo cp index.html /usr/share/jellyfin/web/ipad3.html
sudo chown jellyfin:jellyfin /usr/share/jellyfin/web/ipad3.html
```

**Windows**

Copia a `C:\Program Files\Jellyfin\Server\jellyfin-web\ipad3.html`.

**Synology (paquete Jellyfin)**

La ruta suele ser `/var/packages/Jellyfin/target/jellyfin-web/`. Si usas Docker en Synology, usa `docker cp` como arriba. Para localizar la carpeta exacta dentro del contenedor:

```bash
docker exec <contenedor-jellyfin> find / -maxdepth 6 -type d -name jellyfin-web 2>/dev/null
```

### Opción B — Web Station / servidor estático del NAS

Sirve `index.html` desde una carpeta publicada por HTTPS (Synology Web Station, nginx, Caddy, etc.). La app funciona porque Jellyfin permite CORS por defecto (`CorsHosts = *`). Si en Jellyfin has restringido CORS, añade el origen de la página.

### Opción C — Hosting estático externo

GitHub Pages, Netlify, Cloudflare Pages… siempre que sea **HTTPS**. La URL del servidor Jellyfin se guarda solo en el `localStorage` del iPad; no se envía a terceros.

### Opción D — Proxy HTTP local (fallo de vídeo con TLS/TLSFix)

Si la web y el inicio de sesión por HTTPS funcionan, pero AVFoundation rechaza todos los MP4/HLS, usa `proxy_server.py` en una máquina de la misma red que el iPad (PC, NAS o servidor). El iPad habla HTTP con el proxy y este habla HTTPS con Jellyfin:

```bash
python3 proxy_server.py
```

Opciones configurables (también por variables de entorno `PROXY_HOST`, `PROXY_PORT`, `JELLYFIN_UPSTREAM`, `JELLYFIN_PREFIX`, `UPSTREAM_TIMEOUT`):

- `--host` (por defecto `0.0.0.0`)
- `--port` (por defecto `8080`)
- `--upstream` (por defecto `jellyfin.example.com`): acepta un host, `https://host` o una URL completa `http://host:8096`
- `--prefix` (por defecto `/jellyfin`)
- `--timeout` (por defecto `180` segundos)
- `--index` (por defecto el `index.html` junto al script)

Ejemplo para el NAS hablando con Jellyfin por HTTP local (sin abrir el 8096 al exterior):

```bash
python3 /ruta/a/jellyfin-ipad3/proxy_server.py --host 0.0.0.0 --port 8080 \
  --upstream http://127.0.0.1:8096
```

Para que el proxy llegue a `127.0.0.1:8096` debe ejecutarse en el propio NAS (o en un contenedor con `--network host`). El único puerto que hay que permitir en el firewall es el `8080` para la red local; el 8096 sigue cerrado.

Abre en el iPad `http://IP-DEL-PROXY:8080/` (o `...?proxy=1`, equivalente). El proxy inyecta una marca en la página para que la app use `http://IP-DEL-PROXY:8080/jellyfin` como servidor aunque se abra desde un icono de pantalla de inicio o sin query, y conserva la sesión existente. El proxy:

- Reenvía `/jellyfin/...` a Jellyfin por HTTPS, transmitiendo por bloques de 64 KiB, admitiendo rangos HTTP (`206`, `Content-Range`) y sin almacenar las películas.
- Sirve **únicamente** `/` e `/index.html`; el resto de archivos del proyecto (código, documentación, `.git`…) devuelven `404`.
- Oculta `ApiKey`, `api_key` y `token` en los registros.

El proxy debe permanecer ejecutándose en una máquina encendida y accesible por el iPad. Usa esta opción solo en una red local de confianza: el tramo iPad–proxy va por HTTP; el tramo proxy–Jellyfin sigue cifrado con HTTPS. Para volver a la conexión directa, cambia el servidor en Ajustes a `https://jellyfin.example.com`.

> Si publicas `index.html` en un hosting HTTPS externo (Opción C) no podrás usar el proxy HTTP local desde esa página por contenido mixto; para este iPad, abre la página servida por el propio proxy en `http://IP-DEL-PROXY:8080/` o resuelve antes el fallo TLS directo.

---

## 3. Uso en el iPad

1. Abre la URL en **Safari**.
2. Escribe la URL base de tu Jellyfin (el campo muestra `https://jellyfin.example.com` como ejemplo). Si usas una subcarpeta, añádela, por ejemplo `https://tu-dominio/jellyfin`.
3. Usuario y contraseña → **Entrar**.
4. Recomendado: **Compartir → Añadir a pantalla de inicio**. Se abrirá a pantalla completa como una app.

### Reproducción

- Toca una carátula → ficha → elige **Subtítulos** (**Desactivados** por defecto, o una pista) → **Reproducir** o **Reanudar**.
- Los controles son los nativos de iOS (play, pausa, barra, AirPlay, pantalla completa). El título inferior se oculta al empezar a reproducir.
- En modo normal los subtítulos se muestran como overlay HTML amarillo sobre el vídeo. En pantalla completa nativa de iOS el overlay HTML no es visible, así que se activa automáticamente una pista WebVTT nativa con reglas `::cue`/`::-webkit-media-text-track-*` para quitar el fondo; si el estilo de subtítulos del sistema lo impone, pueden verse blancos con fondo.
- Si un archivo “raro” no arranca, pulsa **Modo compatible** en la barra superior del reproductor: fuerza una conversión completa H.264/AAC.
- En **Ajustes** puedes elegir la calidad de conversión y activar “Forzar conversión completa”.

El progreso, “Continuar viendo” y “visto” se guardan en Jellyfin, así que también los verás en la app oficial.

---

## 4. HTTPS y certificados (importante en iOS 8.4)

Tu Jellyfin va por HTTPS, así que revisa esto:

**Comprobado en un servidor real (dominio sustituido aquí por `jellyfin.example.com`)**: certificado Let's Encrypt válido con SAN `*.example.com`, TLS 1.2 operativo (`ECDHE-ECDSA-AES128-GCM-SHA256`), fallback a HTTP/1.1 y CORS `*`. El servidor presenta actualmente una cadena ECDSA moderna (`example.com → YE2 → Root YE → ISRG Root X2 → ISRG Root X1`) y no ofrece cadena RSA. En este iPad 3 (iOS 8.4.1) la API funciona por HTTPS, pero AVFoundation falla al reproducir vídeo directo con esa cadena; las raíces del iPad ya están actualizadas y la prueba recomendada es servir un certificado RSA 2048 con cadena clásica a `ISRG Root X1`. Detalles y pasos en [`DESPLIEGUE_NAS.md`](DESPLIEGUE_NAS.md).

Si cambias de servidor o de certificado, revisa:

1. **Certificado de confianza.** Si es autofirmado:
   - Exporta el certificado/CA (Synology: Panel de control → Seguridad → Certificado → Exportar).
   - Pásalo al iPad (correo, Archivos, o abriéndolo desde una URL) e instálalo en **Ajustes → General → Perfiles**.
   - En iOS 8.4 queda confiado al instalar el perfil (la pantalla “Confianza de certificados” es de iOS 10.3+).
   - Si no lo confías, la app mostrará “No se pudo conectar” (Safari devuelve error de red, no un 401).
2. **El certificado debe incluir el nombre que usas.** Si entras por `https://192.168.1.50:8920`, el certificado debe tener esa IP en `subjectAltName`. Si entras por dominio, debe incluir el dominio.
3. **TLS 1.2.** iOS 8.4 no soporta TLS 1.3. En el NAS/reverse proxy deja habilitado TLS 1.2 (y 1.1 si hace falta), con cifrados compatibles (AES-GCM, RSA 2048). Evita perfiles “solo TLS 1.3”.
4. **HTTP/1.1.** iOS 8 no negocia HTTP/2; el proxy debe seguir sirviendo HTTP/1.1 a clientes antiguos (lo normal).
5. **Sin contenido mixto.** Si publicas la página por HTTPS, Jellyfin también debe ser HTTPS. (Al revés, página HTTP → API HTTPS, sí funciona, pero no es recomendable).
6. **Fecha y hora correctas** en el iPad (afecta a la validación TLS).

Si usas un certificado Let's Encrypt real en un dominio, no hay que instalar nada.

---

## 5. Cómo decide el reproductor

| Archivo | Comportamiento | Coste en el NAS |
|---|---|---|
| MP4/M4V/MOV, H.264 ≤1080p, AAC/MP3 estéreo, con o sin subtítulos | Reproducción directa del archivo + overlay HTML | Nulo |
| Contenedor o códecs no compatibles, sin necesidad de recodificar vídeo | HLS remux (`DirectStream`) + overlay HTML | Bajo |
| HEVC, AV1, VP9, 10 bits, HDR, 4K, audio no compatible | Transcode a H.264 ≤1080p + AAC estéreo + overlay HTML | Alto |

El perfil está limitado a **H.264 High ≤ 4.1, 1920×1080, 8 bits, AAC/MP3 estéreo**, que es lo que decodifica por hardware el A5X del iPad 3.

Los subtítulos en modo normal son overlay HTML; en pantalla completa nativa se usa una pista WebVTT nativa generada a partir del mismo SRT (`<track>` con Blob URL).

Sin subtítulos, los MP4/M4V/MOV compatibles usan **reproducción directa** (`EnableDirectPlay=true`). Los subtítulos **no cambian el plan del servidor**: se descargan aparte y se superponen en HTML. Si el MP4 directo falla, la app prueba HLS antes de recurrir a la conversión completa.

La decisión de copiar o recodificar la sigue tomando el servidor: la app envía el perfil del iPad a `POST /Items/{id}/PlaybackInfo`. El perfil declara `SubtitleProfiles: [{ Format: 'vtt', Method: 'Drop' }]` y `EnableSubtitlesInManifest: false`; la app elimina `SubtitleStreamIndex`/`SubtitleMethod` de la URL del flujo. El servidor no envía ni quema subtítulos.

---

## 6. Limitaciones conocidas

- **Subtítulos solo de texto** (SRT, ASS, SSA, MOV_TEXT, WebVTT…). Los de imagen (PGS, VobSub) no se ofrecen; si una película solo tiene esos, no aparece selector.
- Los subtítulos se muestran como **overlay HTML** (texto amarillo con sombra negra; el color no es configurable desde la interfaz). No se queman en el vídeo ni se pueden cambiar o desactivar durante la reproducción: para cambiar de pista hay que volver a la ficha y reiniciar.
- La reproducción directa MP4 se usa cuando el servidor la concede; al cambiar de título, la elección de subtítulos vuelve a **Desactivados**.
- Solo usa la **primera fuente** de vídeo si un título tiene varias versiones.
- No reproduce música, audiolibros ni fotos; está enfocado a vídeo.
- No hay descarga offline ni cast directo (AirPlay funciona desde los controles nativos del vídeo).
- El token se guarda en `localStorage`. No se guardan contraseñas ni claves API. Usa HTTPS y “Cerrar sesión” si el iPad es compartido.
- Si el servidor Jellyfin está detrás de un proxy que exige autenticación Basic, la cabecera `Authorization` de la app puede interferir. En ese caso, sirve la página desde el propio Jellyfin o quita el Basic auth del proxy.

---

## 7. Solución de problemas

**“No se pudo conectar” al iniciar sesión**
- Certificado no confiado o sin SAN → instálalo/confíalo y usa el mismo nombre del certificado.
- TLS 1.3-only o cifrados no soportados → habilita TLS 1.2.
- URL incorrecta o falta la subcarpeta (`/jellyfin`).
- Página HTTPS llamando a Jellyfin HTTP → contenido mixto bloqueado.

**Error 401**
- Usuario/contraseña incorrectos, o el usuario tiene login deshabilitado.
- Si usas un proxy con Basic auth, revisa el punto anterior.

**Carátulas en blanco**
- El token ha caducado: vuelve a iniciar sesión.
- Proxy que filtra el parámetro `ApiKey` en las URLs de imagen.

**No aparecen los subtítulos**
- En la ficha de la película, comprueba que **Subtítulos** no está en "Desactivados" y elige la pista correcta. Por defecto están desactivados.
- Solo se ofrecen pistas de texto. Si la película solo tiene PGS/VobSub, no habrá selector.
- La app descarga el SRT desde `/Videos/{id}/{msid}/Subtitles/{index}/Stream.srt`. Si el proxy elimina `ApiKey` o bloquea esa ruta, el overlay no tendrá texto y se mostrará “Subtítulos no disponibles”.
- Los subtítulos no se queman ni pasan por el transcodificador; si el vídeo va a tirones, revisa la CPU del NAS por la conversión del vídeo, no por los subtítulos.

**El vídeo no arranca**
- Pulsa **Modo compatible** (fuerza conversión completa H.264/AAC).
- Comprueba en Jellyfin que el usuario puede reproducir y que el transcode no está deshabilitado.
- Si todos los vídeos fallan por HTTPS pero una prueba HLS local por HTTP sí funciona, puede ser un problema de AVFoundation con la cadena de certificados/TLSFix. Prueba la **opción D: proxy HTTP local**.
- Revisa los logs de Jellyfin: aparecerá la sesión “Jellyfin iPad 3”.

**Se corta o va a tirones**
- Baja la calidad en Ajustes (solo si está transcodificando).
- El iPad 3 va a 802.11n; usa 5 GHz y evita bitrates muy altos.
- Si el archivo es HEVC/HDR/10 bits, se transcode; si el NAS va justo, convierte la película a H.264/AAC.

**Tras actualizar Jellyfin desaparece la página**
- Las actualizaciones de Jellyfin pueden reemplazar `jellyfin-web`. Vuelve a copiar `index.html`.

---

## 8. Detalles técnicos

- Endpoints usados: `/Users/AuthenticateByName`, `/System/Info/Public`, `/UserViews`, `/UserItems/Resume`, `/Items`, `/Items/Latest`, `/Items/{id}`, `/Items/{id}/PlaybackInfo`, `/UserPlayedItems/{id}`, `/Shows/{id}/Episodes`, `/Sessions/Playing*`, `/Videos/{id}/stream` (reproducción directa). En Jellyfin 10.x se usan las variantes clásicas `/Users/{id}/Views`, `/Users/{id}/Items...`; la versión se detecta al iniciar sesión.
- Autenticación: cabecera `Authorization: MediaBrowser ... Token=...` + compatibilidad con `X-Emby-Authorization` / `X-Emby-Token`; en las URLs de imagen/vídeo se usa el parámetro `ApiKey` (compatible con 10.8–12.x).
- HLS: contenedor `ts`, vídeo `h264`, audio `aac`. La URL base la genera el servidor en `TranscodingUrl`; la app elimina `SubtitleStreamIndex`, `SubtitleMethod` y `EnableSubtitlesInManifest` para que Jellyfin no incluya subtítulos en el flujo.
- Subtítulos: el `DeviceProfile` declara `SubtitleProfiles: [{ Format: 'vtt', Method: 'Drop' }]` y `EnableSubtitlesInManifest: false`. La app descarga el SRT por la API (`parseSrt()`), lo sincroniza con `timeupdate` (`updateSubOverlay()`) y lo pinta en `#subOverlay`. No hay pistas `EXT-X-MEDIA:TYPE=SUBTITLES`, así que Safari 8/AVPlayer no se confunde y los controles nativos funcionan. Para la pantalla completa nativa de iOS, `cuesToVtt()`/`attachNativeTrack()` crean una pista `<track>` WebVTT mediante Blob URL; se mantiene en modo `hidden` en modo normal y se activa con `webkitbeginfullscreen` / se desactiva con `webkitendfullscreen`.
- Reanudación: se hace `seek` en el cliente (`currentTime`), sin doble offset en el transcode.
- Progreso: `POST /Sessions/Playing`, `/Progress` cada 10 s y `/Stopped` al cerrar o terminar.

---

## 9. Licencia

MIT. Ver [`LICENSE`](LICENSE).
