# Curado del romset

Menú **Curado › Reglas de curado (análisis)…**. Análisis de solo lectura sobre todos los sistemas visibles: marcas qué quieres descartar y la herramienta te dice qué ROMs saldrían como **candidatas**, con el motivo, el espacio que liberarías y el desglose por sistema.

- **Categorías** de tu colección y **supracategorías** editables (juegos de mesa japoneses, deportes mayoritarios o minoritarios, novelas visuales, estrategia, quiz, educativos…). Se editan en el formulario de supracategorías.
- **Idiomas**: se eligen los idiomas que entiendes; los de cada ROM se traen de ScreenScraper (opción *Idiomas* de la descarga masiva), con apoyo de las etiquetas del nombre del archivo.
- **Exclusiones a mano**: doble clic sobre una candidata para excluirla (aparece tachada).
- **Perfiles**: guarda y recupera tus selecciones, exclusiones y supracategorías.
- **Exportar CSV** de las candidatas.
- **Eliminar candidatas**: pide confirmación y usa el mismo flujo de borrado seguro que la ventana principal.

## Borrado seguro

El borrado es **permanente** (no pasa por la Papelera). Primero se genera un plan con todo lo que se tocaría (ROMs, archivos accesorios, medios, gamelists) y se comprueba, justo antes de ejecutar, que nada ha cambiado; si algo cambió, no se borra nada. Todas las rutas se validan dentro de la carpeta de su sistema y se rechazan enlaces simbólicos y uniones.
