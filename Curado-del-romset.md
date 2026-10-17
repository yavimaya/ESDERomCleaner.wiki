# Curado del romset

Menú **Curado › Reglas de curado (análisis)…**. Análisis de solo lectura sobre todos los sistemas visibles: marcas qué quieres descartar y la herramienta te dice qué ROMs saldrían como **candidatas**, con el motivo, el espacio que liberarías y el desglose por sistema.

- **Categorías** de tu colección y **supracategorías** editables (juegos de mesa japoneses, deportes mayoritarios o minoritarios, novelas visuales, estrategia, quiz, educativos…). Se editan en el formulario de supracategorías.
- **Idiomas**: se eligen los idiomas que entiendes; los de cada ROM se traen de ScreenScraper (opción *Idiomas* de la descarga masiva), con apoyo de las etiquetas del nombre del archivo.
- **Sin logros (RetroAchievements)**: señala las ROMs de los sistemas ya cotejados que no tienen logros. Antes hay que cotejar: ver [[RetroAchievements]].
- **Una por juego (regiones)**: para ROMs de consola. Los DAT de libretro no traen padres y clones, así que se agrupan por título base (el nombre sin las etiquetas entre paréntesis) y de cada grupo se conserva la mejor versión según tu orden de regiones; las demás salen como candidatas. Las versiones beta, prototipo, demo, sin licencia y pirata van siempre por detrás de una versión normal. El orden se cambia en **Opciones › Orden de regiones del curado…**.
- **Marcar todo**: la cabecera de la primera columna de las listas de supracategorías y de categorías lleva una casilla **Todos** de tres estados; en las categorías actúa sobre las que deja ver el filtro. El doble clic en una fila de esas listas la marca o la desmarca.
- **Exclusiones a mano**: doble clic sobre una candidata para excluirla (aparece tachada).
- **Excluir de la colección**: con el menú contextual (o el botón) sobre las candidatas seleccionadas se marcan `nogamecount` y `nomultiscrape` en su gamelist y desaparecen de la lista y de la ventana principal; no se borra nada.
- **Perfiles**: guarda y recupera tus selecciones, exclusiones y supracategorías.
- **Exportar CSV** de las candidatas.
- **Eliminar candidatas**: el botón actúa sobre todo lo marcado y el menú contextual, solo sobre las candidatas seleccionadas. Hacen todo **dentro del formulario de curado**: un solo aviso con las cifras exactas (ROMs, accesorios, media de ES-DE, gamelists y espacio) con **BORRAR** / **Cancelar**, el avance en la línea inferior y el resultado sobre el propio curado. El re-listado de la ventana principal se lanza en segundo plano y sin avisos, y las ROMs borradas desaparecen de las reglas al instante. Usan el mismo flujo de borrado seguro que la ventana principal.

## Borrado seguro

El borrado es **permanente** (no pasa por la Papelera). Primero se genera un plan con todo lo que se tocaría (ROMs, archivos accesorios, medios, gamelists) y se comprueba, justo antes de ejecutar, que nada ha cambiado; si algo cambió, no se borra nada. Todas las rutas se validan dentro de la carpeta de su sistema y se rechazan enlaces simbólicos y uniones.
