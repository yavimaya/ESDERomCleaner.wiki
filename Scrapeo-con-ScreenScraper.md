# Scrapeo con ScreenScraper

Menú **Scrapeo**. Hace falta una cuenta de [ScreenScraper](https://www.screenscraper.fr/) y las credenciales de desarrollador: **Scrapeo › Credenciales de ScreenScraper…** (o **Alta en ScreenScraper…** si todavía no tienes cuenta). Las credenciales se guardan cifradas y nunca se escriben en trazas.

## Una ROM

Clic derecho sobre una ROM › *Scrapear con ScreenScraper…*. Consulta por hash (también dentro de `.zip`, `.7z` y `.rar`), muestra los metadatos y todos los medios disponibles, permite descargarlos para **compararlos** (imágenes, vídeos con sonido opcional) y elegir cuáles guardar en `downloaded_media`. Nada viene marcado de antemano y lo que se sustituye va a una copia de seguridad.

En la pestaña **Elegir y guardar en la colección**: sin fila enfocada al abrirla; **Ctrl o Mayús + clic** seleccionan varias filas y **Espacio** (o la casilla, o el menú contextual) las marca o desmarca todas; **doble clic** en una fila la marca o desmarca; **Marcar todas** y **Limpiar** actúan sobre todas. **Scrapear** descarga y guarda lo marcado y **Cerrar** cierra el formulario.

### Aproximaciones por nombre

Si ScreenScraper no reconoce la ROM ni por hash ni por el nombre exacto, aparece la pestaña **Aproximaciones por nombre** y busca juegos parecidos (prueba el nombre, con «&» por «and» y sin las últimas palabras; puedes escribir otro nombre y pulsar *Buscar aproximaciones*). Cada resultado muestra su **miximage**, su nombre y su descripción. Al elegir uno:

- **Descargar todo (imágenes, vídeo y metadatos)**: baja los medios de todas las carpetas de ES-DE, escribe los metadatos en el `gamelist.xml` y guarda los idiomas.
- **Elegir qué descargar…**: casillas para metadatos, idiomas y cada carpeta de medios, con el **tipo de vídeo** (normalizado u original).

Antes de descargar pide confirmación: lo que la ROM ya tenga se sustituye (con copia de seguridad en `media_backups`) y los metadatos se reescriben. Si se escribieron metadatos, la colección se vuelve a analizar al cerrar el formulario.

## Descarga masiva

**Scrapeo › Descarga masiva de medios…**: elige sistemas, carpetas de medios, vídeo normalizado u original, qué hacer si ya existe (no tocar, sobrescribir siempre o solo si cambia el tamaño; con «no sobrescribir», los **metadatos** solo se piden y escriben para los juegos que aún no tienen descripción ni categoría), **metadatos** (nombre, descripción, valoración, fecha, desarrollador, editor, categoría, jugadores) e **idiomas** (para el curado).

- Casillas para aplicarlo solo a las ROMs **sin categoría** o **sin imagen o vídeo**.
- Usa tantos hilos como permita tu membresía de ScreenScraper.
- Se puede reanudar: sin sobrescribir, no vuelve a consultar lo que ya está completo.
- Se detiene ante errores de cuota o bloqueo.
- Muestra el porcentaje total, el tiempo restante y, al terminar, el espacio ahorrado o añadido por tipo de medio.
- La lista de incidencias recoge también los medios que ScreenScraper no tiene para una ROM («Medio no disponible»).
- El botón **Registro…** abre una ventana con todo lo que hace el proceso en directo (qué existe en destino, qué se pide, qué se descarga o se omite y el resultado de cada ROM). Se filtra con expresiones regulares (por ejemplo `guardados [1-9]` para ver solo las ROMs de las que se descargó algo), «Live» sigue el final o congela la vista, y se puede copiar o guardar.
- Al cerrar la ventana, si hubo cambios, se vuelve a analizar la colección para ver las categorías y medios nuevos.

Para saber qué ROMs tienen logros, mira [[RetroAchievements]] (también en el menú **Scrapeo**).

Los formularios de Categorizar y de la descarga masiva muestran las **peticiones de hoy** a ScreenScraper frente al límite diario de tu cuenta, actualizadas con cada petición.

Tras analizar, si hay sistemas con ROMs sin categoría, la aplicación te ofrece **Categorizar** (descarga solo los metadatos de esas ROMs en una ventana con barra de progreso y, si alguna no se encuentra o viene sin categoría, muestra un resumen) o **Categorizar y scrapear** (abre la descarga masiva).
