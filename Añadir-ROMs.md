# Añadir ROMs

Menú **Añadir ROMs › Añadir ROMs…**. Sirve para meter ROMs nuevas en la colección: las identifica, las coloca en la carpeta de su sistema y solo pregunta cuando hay dudas.

## Cómo se usa

1. Arrastra archivos o carpetas sobre el formulario, o pulsa **Examinar…** (archivos o carpeta). De las carpetas se recorren como máximo **2 niveles** de subcarpetas.
2. La aplicación avanza por pasos (con barra de progreso): buscar archivos, cargar las [[bases de datos|Bases de datos de ROMs]], examinar los comprimidos e identificar.
3. Las ROMs aparecen en dos listas:
   - **Identificadas**: con su carpeta de destino ya decidida.
   - **Sin decidir**: elige su carpeta en el desplegable y pasan a la lista de arriba.
4. Pulsa **Añadir a la colección**. Al cerrar el formulario se ofrece añadirlas a los gamelists (y, si quieres, categorizar y descargar sus medios).

## Cómo se identifica una ROM

1. **Hash** (CRC32 + tamaño) con los DAT: incluso dentro de `.zip`, `.7z` y `.rar` y, si no coincide, **sin la cabecera** (NES, FDS, Lynx, Atari 7800, SNES).
2. **Nombre**: arcade (MAME, FBNeo) por el nombre del archivo, y sets de TOSEC o No-Intro cuyo nombre coincide con el del juego.
3. **Extensión**: si es de un solo sistema, o si solo uno de los posibles tiene carpeta en tu colección. Las extensiones genéricas (`.zip`, `.7z`, `.bin`, `.iso`, `.chd`…) no deciden nada.

Cuando hay varias carpetas posibles (`megadrive`, `genesis`, `megadrivejp`…) se usa siempre la **genérica** del sistema (la primera). Lo que no es una ROM (xml, imágenes, vídeos, partidas guardadas, textos…) se descarta sin más.

## Duplicadas

Las ROMs que **ya existen en la colección** no se añaden: se apartan en una tercera lista, oculta por defecto. El botón **⛔** de la barra inferior la muestra u oculta y, a su lado, aparece cuántas hay. Es una lista de solo lectura que indica, para cada una, con qué archivo coincide y **por qué**:

- **Nombre de fichero**: el mismo nombre en la carpeta del sistema (aunque cambie la extensión).
- **Nombre de ROM**: el mismo nombre de juego, comparando con los archivos de la carpeta y con los nombres de su `gamelist.xml`.

## Después de añadir

Al terminar de añadir, el formulario pregunta si quieres **scrapear justo esas ROMs**. Si aceptas, se incorporan a sus `gamelist.xml` en segundo plano y se abre directamente la descarga masiva solo con las ROMs añadidas, que pueden ser de varios sistemas. Si no, al cerrar el formulario se incorporan igualmente a los gamelists.

## Rendimiento

La búsqueda de archivos, el examen de packs, la identificación, la copia, la extracción y la compresión trabajan **en paralelo** (varios archivos a la vez según los núcleos del equipo), y el CRC32 usa instrucciones de hardware.

## Packs

Un comprimido que lleva dentro otros comprimidos se **extrae recursivamente** (hasta 6 niveles) hasta llegar a los archivos finales, que se identifican uno a uno. Lo extraído va a la carpeta temporal y se borra al vaciar las listas, al cerrar y al abrir el formulario.

## Cómo se guardan

Se elige en **Opciones › Cómo guardar las ROMs…** (menú superior del formulario; se recuerda). En el formulario solo se muestra el resumen de lo elegido:

| Opción | Qué hace |
| --- | --- |
| Como llegan | Copia el archivo tal cual |
| Sin comprimir | Extrae el contenido a la carpeta del sistema |
| ZIP | Crea un zip (recomprime si venía en 7z o rar) |
| 7z | Crea un 7z con el 7-Zip incorporado en la aplicación |

Niveles: sin compresión (almacenar), rápida, normal y máxima. El formato se ajusta a lo que admita el sistema según su `systeminfo.txt`: si no admite 7z, se guarda en zip; si no admite zip, sin comprimir. La fila lo indica. Con **Mover** se borran los originales; no se sobrescribe nada que ya exista.

## Manejar las listas

- Selecciona varias filas (Ctrl o Mayús) y pulsa **Supr**, haz doble clic, usa **Quitar seleccionadas** o el menú contextual.
- Menú contextual (clic derecho): **Asignar a carpeta** (todas las carpetas, o *Buscar carpeta…*) y **Quitar de la lista**. Solo afecta a las filas seleccionadas de la lista donde pulsas.
- **Vaciar listas** pide confirmación y limpia los temporales.

## Curar y añadir

El botón **Curar y añadir** (naranja) abre el formulario de [[curado|Curado del romset]] pero **solo sobre las ROMs identificadas** del formulario, antes de meterlas en la colección. Como las ROMs nuevas aún no tienen categoría, la aplicación las **categoriza de forma temporal** consultando a ScreenScraper por el hash de cada archivo (con una ventana de progreso y un papiro que se va escribiendo). Ese resultado **no se escribe en ningún gamelist**: queda en memoria y se reutiliza si vuelves a abrir el curado. Lo que descartes en el curado se quita de la lista y el resto se añade con **Añadir a la colección**. Hacen falta las credenciales de ScreenScraper.

## Comprobaciones previas

Las acciones que necesitan algo que quizá falte lo comprueban antes de abrir el formulario o de empezar: bases de datos de ROMs descargadas, credenciales de ScreenScraper o de RetroAchievements y conexión a internet. Si falta algo, un aviso naranja explica qué ocurre y qué puedes hacer (descargar las bases de datos, registrar las credenciales o darte de alta, reintentar o continuar de todos modos si la comprobación de la red falla pero tienes conexión).

## Aspecto

El formulario lleva la cabecera común con el chip de la aplicación y un «+» verde: el icono está quieto y el «+» late como un corazón solo mientras se están añadiendo las ROMs. Las tablas llevan marco, filas alternas y la columna **Destino** con el icono de cada sistema; abajo se muestran las peticiones del día a ScreenScraper y el uso de CPU.
