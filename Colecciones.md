# Colecciones

Menú **Colecciones**. Para analizar una carpeta hace falta una **colección**: un nombre, la carpeta raíz (la que contiene `Roms` y `ES-DE`) y un comentario. Al arrancar no hay ninguna cargada: hasta que cargues o crees una, **Listar colección** está desactivado y el título de las ventanas dice «Crea o selecciona una colección».

## Crear, cargar y editar

- **Crear colección…**: eliges la carpeta con *Examinar…* (puedes crear una nueva), un nombre (por defecto el de la carpeta) y un comentario. La carpeta **no se puede cambiar después**. Al crearla se pregunta si quieres cambiar a ella.
- **Lista de colecciones**: aparecen en un panel con una tarjeta por colección (icono de carpeta, nombre y cifras); la cargada se resalta. Pulsa una para cargarla. Cada una muestra sus sistemas, ROMs y tamaño del último análisis (o «sin analizar»); el comentario aparece al pasar el ratón.
- **Editar nombre y comentario…**: sobre la colección cargada.
- **Guardar colección**: solo está activa con una colección cargada.
- **Eliminar colección**: siempre la quita de la lista y borra sus datos de la aplicación (caché del análisis y temporales). Por defecto **no borra ningún archivo de la colección**; ver [Eliminar una colección](#eliminar-una-colección).

## Qué pasa al cambiar de colección

La colección anterior se «descarga»: se vacía el formulario y la memoria y se borran los temporales. Su análisis queda guardado en su propia caché (`collections\<huella>` dentro de la carpeta de datos), así que:

- Si la colección ya se había analizado, se muestra al instante desde su caché (el estado indica la fecha). Pulsa **Re-listar colección** si cambiaste ROMs fuera del programa.
- Si es nueva, el primer **Listar colección** lo prepara todo (incluida la estructura de ES-DE si falta).

La caché guarda el análisis de cada colección y se actualiza cada vez que analizas o excluyes/borras ROMs.

## Resumen y clonado

- **Resumen de la colección…**: una tarjeta con las cifras principales y todos los sistemas (con su icono), más las pestañas *General*, *Sistemas* y *Categorías*. *Copiar imagen* la copia al portapapeles; *Copiar texto* copia un resumen con emojis, listo para compartir.
- **Clonar colección…**: ver [[Clonar a otra carpeta o SD]].

El título de todas las ventanas muestra la colección cargada y su ruta.

## Eliminar una colección

**Colecciones › Eliminar colección** abre una confirmación con la colección y su ruta, y dos casillas:

- **Borrar también la carpeta de ROMs**: borra `Roms` con todos sus sistemas.
- **Borrar también la estructura de ES-DE**: borra la carpeta `ES-DE` (gamelists y medios descargados).

Con las dos marcadas se borra todo. Al marcar cualquiera de ellas se pide una segunda confirmación («¿Estás seguro?»). El borrado **no pasa por la Papelera** y se hace archivo a archivo con barra de progreso: la cabecera pasa a «Eliminando…» con una animación y, al terminar, muestra cuántos archivos y cuánto espacio se han borrado (o los errores, si los hubo).

Por seguridad no se borra desde la raíz de una unidad, ni si otra colección guardada comparte o contiene esa carpeta, ni si hay enlaces simbólicos o uniones.

## Eliminar un sistema completo

El botón junto al desplegable de sistemas de la ventana principal (también el clic derecho en ese panel, en la lista de sistemas y en la pestaña *Sistemas* del resumen) borra **un sistema entero**: `Roms\<sistema>`, `ES-DE\gamelists\<sistema>` y `ES-DE\downloaded_media\<sistema>`. La confirmación lista las carpetas con sus recuentos y exige **escribir el nombre del sistema**; el botón de borrar solo se activa cuando coincide y el predeterminado (Intro) es *Cancelar*. En `Roms\<sistema>` la carpeta no se borra nunca (guarda `systeminfo.txt`): se borran los archivos de su raíz y, si lo marcas, sus subcarpetas; en los sistemas de arcade las subcarpetas (bios, cfg, CHDs…) se conservan. La casilla de medios viene desmarcada por defecto.

## Limpiar huérfanos

**Colecciones › Limpiar huérfanos** busca lo que quedó sin correspondencia con una ROM real de `Roms\<sistema>`: **medios** sueltos, **entradas `<game>`** de los gamelists y **carpetas de medios** de sistemas que ya no tienen ROMs. Las reglas son conservadoras: un medio solo es huérfano si ningún archivo ni carpeta del sistema comparte su ruta (sin extensión) y solo se miran las carpetas de medios que lee ES-DE. Un gamelist que se queda sin juegos se elimina entero. Se marca lo que se quiere borrar y hay que escribir **BORRAR**; al cerrar, se recalculan tamaños, contadores y huecos.

## Una carpeta, una colección

Dos colecciones no pueden usar la misma carpeta ni compartir la carpeta con la estructura ES-DE (se mezclarían al analizar, scrapear o borrar). Se comparan las rutas ya resueltas, así que dos rutas distintas a la misma carpeta también se detectan. Un nombre repetido tampoco se admite.
