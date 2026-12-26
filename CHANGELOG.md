# Historial de cambios · Jellyfin iPad 3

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

## 19 de diciembre de 2026 · Revisión y publicación

- Revisión de coherencia entre documentación, proxy y app; correcciones en `index.html` y `proxy_server.py`:
  - El proxy inyecta `window.__JELLYFIN_PROXY__="/jellyfin"` en `<head>` y la app lo lee en `boot()`, para usar el proxy también al abrir `/` o un icono de pantalla de inicio sin query.
  - `Cache-Control: no-store` limitado a respuestas estáticas; las respuestas del proxy conservan las cabeceras de Jellyfin.
  - `loadAlbums(false)` comprueba carga/fin antes de incrementar `viewToken` (botón «Cargar más»).
  - Valores por defecto y placeholder genéricos (`https://jellyfin.example.com`); texto de Ajustes limpio.
- `proxy_server.py` para uso general: configuración por `--host`, `--port`, `--upstream`, `--prefix`, `--timeout`, `--index` o variables de entorno (`PROXY_HOST`, `PROXY_PORT`, `JELLYFIN_UPSTREAM`, `JELLYFIN_PREFIX`, `UPSTREAM_TIMEOUT`); sirve solo `/` e `/index.html`; oculta `ApiKey`, `api_key` y `token` en logs; streaming por bloques con rangos/`206`.
- Añadidos `docker-compose.yml`, `LICENSE` (GPL-3.0-or-later) y documentación de uso con Docker.
- Repositorio publicado en GitHub.

## 19 de diciembre de 2026 · Creación inicial

- Cliente ES5 de archivo único, tema oscuro con acento azul Jellyfin, sin dependencias ni build.
- Login con usuario y contraseña contra la API de Jellyfin (sesión guardada en `localStorage`; no se guarda la contraseña).
- Inicio («Continuar viendo», bibliotecas), álbumes/bibliotecas paginadas, ficha del título, series con episodios, búsqueda.
- Reproductor `<video>` nativo con HLS y reproducción directa de MP4/M4V/MOV compatibles; remux HLS cuando el contenedor no es compatible; transcodificación cuando el códec no lo es.
- **Subtítulos por overlay HTML**: la app descarga el SRT/VTT y lo superpone al vídeo sincronizado con `timeupdate`; sin recodificar el vídeo ni coste de CPU. Pista WebVTT nativa equivalente para pantalla completa; subtítulos desactivados por defecto y eligibles por título.
- Ajustes: servidor, calidad de conversión (original/alta/media/baja/móvil), forzar conversión y cerrar sesión.
- `proxy_server.py`: proxy HTTP local opcional (Python estándar) para iOS 8, que sirve `index.html` y reenvía `/jellyfin/...` a Jellyfin por HTTP local.
