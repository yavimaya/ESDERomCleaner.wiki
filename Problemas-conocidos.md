# Problemas conocidos y límites (versión alpha)

El programa es una **versión alpha**: puede fallar de formas que aún no se han visto. Estos son los límites conocidos.

## Sin probar contra datos reales

- La búsqueda por nombre en ScreenScraper (incluidas las **aproximaciones por nombre** y la lectura de sus resultados), la lectura de la cuenta y los idiomas de las ROMs.
- Toda la integración con [[RetroAchievements]]: ids de consola, hashes de algunos sistemas (sobre todo discos), progreso del usuario y los campos de cada logro. Los `.chd` con `cdfl`, `zstd` o `huff`, o con padre, no se pueden leer para el hash.
- La descarga de todos los DAT, la importación de DAT de GoodTools y los DAT XML de emuladores distintos de MAME y FBNeo.
- Los flujos de *Añadir ROMs* con colecciones muy grandes.

## ScreenScraper lento

A veces ScreenScraper tarda muchísimo en contestar (de 60 a 90 s) a varias consultas a la vez; las que superan los 90 s se anotan como error y esa ROM se omite. La CPU se queda al 0 % porque la aplicación solo espera la red. Vuelve a lanzar la descarga (se reanuda) o prueba con menos hilos. El **Registro…** de la descarga masiva indica qué consulta está esperando y cuánto tarda.

## Sistemas custom y temas de ES-DE

- ES-DE solo muestra el título y la imagen de una colección personalizada si el **tema** que usas tiene una carpeta para ella. Con temas como *art-book-next-es-de* una colección nueva (por ejemplo la de RetroAchievements) puede verse sin título ni fondo hasta que el tema la incluya; la aplicación todavía **no crea esa carpeta de tema**.
- El `.cfg` de una colección personalizada es solo una lista de rutas; no admite texto añadido al nombre de cada juego (por ejemplo el sistema de origen entre paréntesis).
- No todas las versiones de ES-DE conocen todos los sistemas: por ejemplo `gamecom` (Tiger Game.com) se añadió en la 3.0.3 y solo para Android. Si una carpeta de la colección no aparece en tu ES-DE, comprueba que tu versión la reconoce.

## Identificación de ROMs

- Los `.chd`, `.rvz`, `.gcz` y `.wbfs` no se identifican por hash (el hash interno no coincide con los DAT): solo por extensión.
- Las traducciones, hacks y sets de GoodTools no están en No-Intro ni Redump: aparecerán en "Sin decidir" salvo que importes un DAT que los incluya.
- Un zip con muchos archivos de ROM sueltos (sin comprimidos dentro) se trata como un solo juego, no como un pack.
- Algunos sistemas no tienen carpeta oficial en ES-DE (por ejemplo GP32): hay que elegir la carpeta a mano.

- Las **categorías de arcade** salen de una lista externa (catver.ini) y su traducción a los géneros de ScreenScraper es aproximada: revisa las del curado si ves algo raro. Los juegos más nuevos que ese catver se consultan a ScreenScraper.
- Reemplazar un duplicado distinto **borra el archivo anterior sin copia de seguridad**. Un resultado *Parcial* puede ser solo una diferencia de empaquetado (set merged o split), no una versión nueva.
- Un clon omitido porque su padre estaba en la lista **no vuelve solo** a Identificadas si luego quitas el padre: usa *Añadir a identificadas* en la pestaña Clones.

## Errores inesperados

Si ocurre un error que no estaba previsto, la aplicación no se cierra: lo anota en la trazabilidad (`unhandled_exception`), muestra un aviso y sigue funcionando. Si algo no se ve bien después, vuelve a analizar la colección.

## Otros

- El ejecutable no está firmado: Windows SmartScreen muestra un aviso.
- Pendiente: visor de imágenes y vídeos a pantalla completa, más acciones para las candidatas del curado (ocultarlas o generar una copia depurada) y un "rebuild" de la colección existente (recomprimir y validar contra los DAT).

Si encuentras un fallo, abre una [incidencia](https://github.com/yavimaya/ESDERomCleaner/issues) indicando qué hacías y, si puedes, el contenido de *Trazabilidad › Ver registro de trazas* (sin credenciales: nunca se escriben).
