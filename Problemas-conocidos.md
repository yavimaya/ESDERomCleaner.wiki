# Problemas conocidos y límites (versión alpha)

El programa es una **versión alpha**: puede fallar de formas que aún no se han visto. Estos son los límites conocidos.

## Sin probar contra datos reales

- La búsqueda por nombre en ScreenScraper (incluidas las **aproximaciones por nombre** y la lectura de sus resultados), la lectura de la cuenta y los idiomas de las ROMs.
- Toda la integración con [[RetroAchievements]]: ids de consola, hashes de algunos sistemas (sobre todo discos), progreso del usuario y los campos de cada logro. Los `.chd` con `cdfl`, `zstd` o `huff`, o con padre, no se pueden leer para el hash.
- La descarga de todos los DAT, la importación de DAT de GoodTools y los DAT XML de emuladores distintos de MAME y FBNeo.
- Los flujos de *Añadir ROMs* con colecciones muy grandes.

## ScreenScraper lento

A veces ScreenScraper tarda muchísimo en contestar (de 60 a 90 s) a varias consultas a la vez; las que superan los 90 s se anotan como error y esa ROM se omite. La CPU se queda al 0 % porque la aplicación solo espera la red. Vuelve a lanzar la descarga (se reanuda) o prueba con menos hilos. El **Registro…** de la descarga masiva indica qué consulta está esperando y cuánto tarda.

## Identificación de ROMs

- Los `.chd`, `.rvz`, `.gcz` y `.wbfs` no se identifican por hash (el hash interno no coincide con los DAT): solo por extensión.
- Las traducciones, hacks y sets de GoodTools no están en No-Intro ni Redump: aparecerán en "Sin decidir" salvo que importes un DAT que los incluya.
- Un zip con muchos archivos de ROM sueltos (sin comprimidos dentro) se trata como un solo juego, no como un pack.
- Algunos sistemas no tienen carpeta oficial en ES-DE (por ejemplo GP32): hay que elegir la carpeta a mano.

## Errores inesperados

Si ocurre un error que no estaba previsto, la aplicación no se cierra: lo anota en la trazabilidad (`unhandled_exception`), muestra un aviso y sigue funcionando. Si algo no se ve bien después, vuelve a analizar la colección.

## Otros

- El ejecutable no está firmado: Windows SmartScreen muestra un aviso.
- Pendiente: visor de imágenes y vídeos a pantalla completa, más acciones para las candidatas del curado (ocultarlas o generar una copia depurada) y un "rebuild" de la colección existente (recomprimir y validar contra los DAT).

Si encuentras un fallo, abre una [incidencia](https://github.com/yavimaya/ESDERomCleaner/issues) indicando qué hacías y, si puedes, el contenido de *Trazabilidad › Ver registro de trazas* (sin credenciales: nunca se escriben).
