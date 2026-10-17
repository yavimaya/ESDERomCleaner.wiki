# Ventana principal

## Menús

Opciones · Colecciones · Añadir ROMs · Curado · Scrapeo · RetroAchievements · Credenciales · Trazabilidad · Ayuda.

- **Sin colección cargada** solo se ve el menú y un mensaje centrado («Seleccione o cree una nueva colección»). **Añadir ROMs, Curado, Scrapeo y RetroAchievements** no se muestran hasta que haya una colección cargada, y en *Opciones* se deshabilitan *Crear gamelists desde las ROMs…* y *Mostrar sistemas accesorios*.
- **Credenciales** reúne las de ScreenScraper (y el alta) y, tras una línea, las de RetroAchievements.
- **Scrapeo** contiene la descarga masiva y **RetroAchievements** sus opciones (buscar logros, mostrar solo ROMs con logros).
- El botón principal se llama **Listar colección** (y **Re-listar colección** cuando ya está listada). Mientras confirmas si cancelar una operación (análisis, descarga masiva, cotejo de RetroAchievements), esa operación se queda en pausa hasta que decides.

## Panel «Sistema»

El desplegable de sistemas va acompañado del icono del sistema (iconos pixel art de libretro, licencia CC BY 4.0), el número de ROMs encontradas y los **huecos**: cuántos juegos no tienen **categoría**, **imagen** (ninguna de las imágenes que lee ES-DE) o **vídeo**, en el sistema y, más abajo, en toda la colección. Lo que es distinto de 0 sale en rojo y negrita. Pulsa cualquiera de las dos líneas para scrapear justo lo que falta (metadatos, imagen y vídeo, solo imagen o solo vídeo).

La imagen que se muestra en el panel la eliges en **Opciones › Imagen por defecto** (miximage, carátulas, caja 3D, capturas, etc.). Si una ROM no la tiene, el panel prueba por orden: carátula frontal, caja 3D, pantalla de título, captura de pantalla, soporte físico, logo, carátula trasera, fan art e imagen personalizada, y muestra la primera que encuentre.

Tras listar, si hay huecos, un aviso (**Huecos de la colección**) los resume por sistema con su icono; al dejar el ratón unos instantes sobre un número aparece una ventanita con los archivos que lo forman.

## Buscar

Escribe al menos 3 caracteres. Se busca en el nombre del juego, el del archivo y la categoría, siempre como **expresión regular** (si no es válida se busca como texto). Los botones a la derecha eligen el ámbito: **el sistema seleccionado** (por defecto) o **Todos**. En «Todos», cada ROM sale con su sistema delante. Si el texto solo aparece en el nombre del archivo, se muestra entre paréntesis.

## Imagen y vídeo

Un clic sobre la imagen o el vídeo pasa al siguiente medio de la ROM (la imagen por defecto, el resto de imágenes y al final el vídeo). Un doble clic lo abre en una ventana grande (flechas para cambiar, espacio para pausar el vídeo, Esc para cerrar). El vídeo se pinta en un control propio (la miniatura de la barra de tareas muestra todo el formulario). El vídeo salta tras 4 segundos y va sin sonido mientras haya otra ventana de la aplicación abierta.

## Seleccionar, excluir y eliminar

- **Seleccionar** y **Deseleccionar** marcan o desmarcan las ROMs visibles.
- **Excluir seleccionados** pone `nogamecount` y `nomultiscrape` en `true` en el gamelist de esas ROMs: ES-DE las deja fuera de su contador y del multiscrapeo, y esta aplicación tampoco las lista ni las cuenta. Se pueden revertir editando el `gamelist.xml`.
- **Eliminar Seleccionadas** pide una confirmación con el resumen de lo que se borrará (ROMs, accesorios, medios y gamelists) y es **permanente**.

## Cabecera y cifras

La ventana lleva una cabecera con el chip de la aplicación, el nombre y, debajo, la colección cargada, su ruta y la versión (o la invitación a crear o elegir una). El título de la ventana de Windows queda solo con el nombre. Encima de la línea de estado, los **sistemas** y las **ROMs** de la colección aparecen destacados con cifras grandes y un subrayado dorado; debajo siguen las ambiguas, los ficheros, el tamaño de las ROMs y el de los medios.

## ROMs seleccionadas y eliminación

- El cuadro **ROMs seleccionadas** abre una tabla con todas las marcadas, ordenada por sistema, con su icono, el tamaño de la ROM y el de sus medios y una casilla para desmarcar. Al desmarcar, la ROM sale de la selección al instante pero la fila se queda hasta que cierras la ventana; el doble clic marca o desmarca. Solo se cierra con *Cerrar*.
- **Eliminar Seleccionadas** (el botón se ve en rojo suave cuando está activo) abre la confirmación con el resumen de lo que se borrará. El botón **Ver ficheros** abre esa misma tabla para desmarcar ROMs; al cerrarla, el borrado se recalcula con las que quedan.
- Al pulsar **BORRAR** la confirmación no se cierra: se queda con la cabecera «Eliminando…» y una papelera animada (caen un cartucho, una hoja, una imagen y un vídeo) mientras se borra. Al terminar muestra el resumen del resultado.

## Barra inferior

Muestra las cuentas con las que trabaja la aplicación, cada una con su logo y el usuario: **ScreenScraper** (o *Invitado* si no hay usuario guardado) y **RetroAchievements** (o *Sin conectar*), y a la derecha el uso de CPU. Con la cuenta de invitado de ScreenScraper, las peticiones del día llevan el añadido «(Invitado)».

## Mientras se analiza

Al terminar de listar las ROMs la lista ya se ve, pero aún se calculan los tamaños y los huecos (sin categoría, sin imagen y sin vídeo), que puede seguir un buen rato en segundo plano. Hasta que acaban, **toda la ventana principal queda bloqueada** (menús y buscador incluidos, salvo *Cancelar*) y se muestra un aviso, para que no parezca que ya se puede trabajar. Las ayudas emergentes de varias líneas se colocan dentro del área útil del monitor donde está el control.
