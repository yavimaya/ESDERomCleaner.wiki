# Scrapeo con ScreenScraper

Menú **Scrapeo** (la descarga masiva). Hace falta una cuenta de [ScreenScraper](https://www.screenscraper.fr/) y las credenciales de desarrollador: **Credenciales › Credenciales de ScreenScraper…** (o **Alta en ScreenScraper…** si todavía no tienes cuenta). Las credenciales se guardan cifradas y nunca se escriben en trazas.

## Una ROM

Clic derecho sobre una ROM › *Scrapear con ScreenScraper…*. Consulta por hash (también dentro de `.zip`, `.7z` y `.rar`), muestra los metadatos y todos los medios disponibles, permite descargarlos para **compararlos** (imágenes, vídeos con sonido opcional) y elegir cuáles guardar en `downloaded_media`. Nada viene marcado de antemano y lo que se sustituye va a una copia de seguridad.

En la pestaña **Elegir y guardar en la colección** cada medio (el de tu colección y el candidato) va en su panel con marco, con el casillero de sonido encima (solo se habilita con un vídeo); un medio idéntico al de la colección (mismo MD5) se omite y se muestra ese mismo archivo. **Doble clic** sobre un medio abre una ventana grande con solo ese medio, y doble clic en el candidato lo descarga para compararlo. Se abre con la primera fila seleccionada; **Ctrl o Mayús + clic** seleccionan varias filas y **Espacio** (o la casilla, o el menú contextual) las marca o desmarca todas; **doble clic** en una fila la marca o desmarca; **Marcar todas** y **Limpiar** actúan sobre todas. **Scrapear** (solo activo con algo marcado) descarga y guarda lo marcado y **Cerrar** cierra el formulario. Si la región de la ROM es desconocida, los medios se ordenan wor, eu, us y jp.

### Aproximaciones por nombre

Si ScreenScraper no reconoce la ROM ni por hash ni por el nombre exacto, aparece la pestaña **Aproximaciones por nombre** y busca juegos parecidos (prueba el nombre, con «&» por «and» y sin las últimas palabras; puedes escribir otro nombre y pulsar *Buscar aproximaciones*). Cada resultado muestra su **miximage**, su nombre y su descripción. Al elegir uno:

- **Descargar todo (imágenes, vídeo y metadatos)**: baja los medios de todas las carpetas de ES-DE, escribe los metadatos en el `gamelist.xml` y guarda los idiomas.
- **Elegir qué descargar…**: casillas para metadatos, idiomas y cada carpeta de medios, con el **tipo de vídeo** (normalizado u original).

Antes de descargar pide confirmación: lo que la ROM ya tenga se sustituye (con copia de seguridad en `media_backups`) y los metadatos se reescriben. Si se escribieron metadatos, la colección se vuelve a analizar al cerrar el formulario.

## Descarga masiva

**Scrapeo › Descarga masiva de medios…**: elige sistemas, carpetas de medios, vídeo normalizado u original, **metadatos** (nombre, descripción, valoración, fecha, desarrollador, editor, categoría, jugadores) e **idiomas** (para el curado). Junto a cada elemento (menos los idiomas) eliges qué hacer si ya existe en destino: **Siempre** sustituir, **Nuevo es menor** (por defecto: solo si el nuevo pesa menos) o **Nuevo es mayor**; en los metadatos se compara la longitud de la descripción. Lo sustituido no se copia aparte. Las opciones de cada elemento solo están activas si el elemento está marcado, y al pulsar el cuadro **Sobrescribir** se cambian todas a la vez en este orden: No, Siempre, Nuevo es menor, Nuevo es mayor. La cabecera de la lista de sistemas lleva una casilla **Todos** de tres estados (marcada, vacía o parcial) que marca o desmarca todos los sistemas, y la casilla **Todos** de los medios funciona igual. Al abrir la ventana con muchos sistemas aparece un aviso «Preparando…» hasta que se muestra.

- Casilla para aplicarlo solo a las ROMs **sin imagen o vídeo**. En cada sistema aparece su icono.
- Usa tantos hilos como permita tu membresía de ScreenScraper.
- Se puede reanudar: sin sobrescribir, no vuelve a consultar lo que ya está completo.
- Se detiene ante errores de cuota o bloqueo.
- Muestra el porcentaje total y, al terminar, el espacio ahorrado o añadido por tipo de medio. El **tiempo** y el **tiempo restante** van en la barra inferior, tras la hora de la última lectura del servidor, y el uso de **CPU** del proceso queda solo en la esquina derecha.
- La lista de incidencias recoge también los medios que ScreenScraper no tiene para una ROM («Medio no disponible»). **Doble clic en una incidencia** abre el scrapeo de esa ROM sin cerrar la descarga masiva (solo cuando no hay una descarga en marcha); al volver se quitan las incidencias que ya se han resuelto.
- El botón **Registro…** abre una ventana con todo lo que hace el proceso en directo (qué existe en destino, qué se pide, el cálculo de cada hash, cada consulta a ScreenScraper con su duración y aviso si es lenta, las esperas por límite de peticiones, qué se descarga o se omite y el resultado de cada ROM, incluidas las que acaban en error). Se filtra con expresiones regulares (por ejemplo `guardados [1-9]` para ver solo las ROMs de las que se descargó algo), «Live» sigue el final o congela la vista, y se puede copiar o guardar.
- Un solo botón: **Scrapear** empieza la descarga y, mientras está en marcha, pasa a ser **Detener** (con su confirmación).
- **Progreso por tipo de medio**: una tabla en vivo (la misma del resumen final) con una fila por cada carpeta marcada y el **TOTAL** siempre visible al final; las columnas Guardados, Sustituidos y Ya estaban van centradas y Antes, Ahora y Diferencia, a la derecha. **Ampliar** (flecha arriba junto al título del panel) oculta las opciones para que la tabla ocupe su sitio y **Restaurar** las devuelve; se recuerda la última elección.
- La tabla de incidencias está oculta por defecto: el botón **?** muestra cuántas hay y la despliega.
- **Arcade**: se consulta primero por el **nombre del archivo** (ScreenScraper conoce los sets por el nombre del zip; un 7z o rar se consulta como `nombre.zip`), sin leer ni descomprimir la ROM. Los demás sistemas empiezan por hash y, si tras 20 consultas falla el 90 % o más, pasan también al nombre del archivo.
- Con **Categorizar** en carpetas de arcade, la categoría sale de la lista local (`catver.ini`) del romset con el que se crearon (se guarda al añadir ROMs; si no se sabe, se pregunta entre los DAT de arcade seleccionados) y no se hace ninguna petición a ScreenScraper para esas ROMs.
- Al cerrar la ventana, si hubo cambios, se vuelve a analizar la colección para ver las categorías y medios nuevos.

Para saber qué ROMs tienen logros, mira [[RetroAchievements]] (menú **RetroAchievements**).

En la pestaña **Elegir y guardar en la colección**, la cabecera de la columna *Scrapear* lleva una casilla de tres estados que marca o desmarca todas las carpetas.

Los formularios de Categorizar y de la descarga masiva muestran las **peticiones de hoy** a ScreenScraper frente al límite diario de tu cuenta, actualizadas con cada petición.

Tras analizar, si hay sistemas con ROMs sin categoría, la aplicación te ofrece **Categorizar** (descarga solo la categoría de las ROMs sin ella (aunque ya tengan descripción, que no se toca) en una ventana con barra de progreso y, si alguna no se encuentra o viene sin categoría, muestra un resumen) o **Categorizar y scrapear** (abre la descarga masiva).
