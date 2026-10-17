# Añadir ROMs

Menú **Añadir ROMs › Añadir ROMs…**. Sirve para meter ROMs nuevas en la colección: las identifica, las coloca en la carpeta de su sistema y solo pregunta cuando hay dudas.

## Cómo se usa

1. Arrastra archivos o carpetas sobre el formulario, o pulsa **Examinar…** (archivos o carpeta). De las carpetas se recorren como máximo **2 niveles** de subcarpetas.
2. La aplicación avanza en **tres pasos** (con barra de progreso, tiempo transcurrido y tiempo estimado en la barra inferior): buscar archivos, cargar las [[bases de datos|Bases de datos de ROMs]] y, por último, **examinar e identificar a la vez** cada archivo (los packs se extraen y se identifican en el mismo paso, con varios archivos en paralelo).
3. Las ROMs se reparten en **pestañas**, cada una con su contador:
   - **Identificadas**: con su carpeta de destino ya decidida.
   - **❓ Desconocidas**: sin carpeta clara; elige la carpeta en el desplegable y pasan a Identificadas.
   - **⛔ Duplicadas**: ya existen en la colección (ver más abajo).
   - **Clones**: solo se ve con la opción *No añadir clones* marcada (ver más abajo).
4. Pulsa **Añadir a la colección**. Al cerrar el formulario se ofrece añadirlas a los gamelists (y, si quieres, categorizar y descargar sus medios).

**Parar y pausar:** mientras hay un proceso en marcha (identificar, re-identificar o copiar), el botón **Examinar…** pasa a **Detener**. Al pulsarlo el proceso **se pausa** y un aviso pregunta si de verdad quieres cancelar la operación concreta; con *Seguir* se reanuda y con *Sí, cancelar* se para (lo ya hecho se conserva y el resultado se marca como parcial en naranja). Una ROM que ya estaba a medias termina su copia.

## Cómo se identifica una ROM

1. **Hash** (CRC32 + tamaño) con los DAT: incluso dentro de `.zip`, `.7z` y `.rar` y, si no coincide, **sin la cabecera** (NES, FDS, Lynx, Atari 7800, SNES).
2. **Nombre**: arcade (MAME, FBNeo) por el nombre del archivo, y sets de TOSEC o No-Intro cuyo nombre coincide con el del juego.
3. **Extensión**: si es de un solo sistema, o si solo uno de los posibles tiene carpeta en tu colección. Las extensiones genéricas (`.zip`, `.7z`, `.bin`, `.iso`, `.chd`…) no deciden nada.

4. **Contenido (arcade)**: si un set de MAME o FBNeo tiene otro nombre (renombrado), se lee solo la cabecera del zip o 7z y se cuenta, para cada juego de los DAT, cuántas de sus ROMs lleva el archivo (por CRC y tamaño, sin descomprimir). Gana el que más reúne y, a igualdad, el que menos ROMs de más tiene y el padre antes que un clon. **Solo se acepta con el 100 %**; si no, la ROM queda en *Desconocidas* con la mejor coincidencia y su porcentaje en la columna del método.

Cuando hay varias carpetas posibles (`megadrive`, `genesis`, `megadrivejp`…) se usa siempre la **genérica** del sistema (la primera). Lo que no es una ROM (xml, imágenes, vídeos, partidas guardadas, textos…) se descarta sin más.

**Nombre en arcade:** al guardar una ROM de arcade, el archivo toma el **nombre del juego en el DAT** con el que se identificó (el nombre corto que esperan los emuladores y ScreenScraper), siempre que sea un nombre de set válido (sin espacios) y difiera del original; si no, se conserva el original.

## Duplicadas

Las ROMs que **ya existen en la colección** no se añaden: se apartan en la pestaña **⛔ Duplicadas**, que indica para cada una con qué archivo coincide y **por qué**:

- **Nombre de fichero**: el mismo nombre en la carpeta del sistema (aunque cambie la extensión). Solo cuentan los archivos con una extensión válida del sistema (`.hi`, `.nv`, `.cfg` o los guardados ya no dan duplicadas falsas).
- **Nombre de ROM**: el mismo nombre de juego, comparando con los archivos de la carpeta y con los nombres de su `gamelist.xml`.

La columna **Contenido** compara además el contenido (CRC32 y tamaño de los archivos de dentro, sin descomprimir): **Igual**, **Distinto**, **Parcial (uno incluye al otro)** o **No comprobado**. Entre versiones de un emulador (MAME 2003, 2010…) el mismo nombre puede llevar ROMs distintas. La cabecera indica cuántas difieren.

- **Doble clic** en una duplicada (o el menú contextual *Comparar con el existente…*) abre un formulario con **dos grupos**, *Nuevo* y *Existente*, con las filas alineadas: qué archivos internos coinciden, cuáles difieren y cuáles solo están en uno. Debajo de cada grupo, su botón: **Reemplazar por el nuevo** (verde) o **Mantener el existente** (azul).
- **Añadir a identificadas (reemplaza el existente)** en el menú contextual (admite varias filas): al añadirlas a la colección, el archivo existente se sustituye por el nuevo y el anterior **se borra, sin copia de seguridad**. Por seguridad se aparta primero y solo se borra cuando el nuevo se ha guardado bien.
- **Opciones › Añadir las nuevas cuando el duplicado es distinto** (*Add new on different duplicates*): pasa solas a Identificadas las duplicadas **Distintas o Parciales**. Está desmarcada por defecto.

## Clones de arcade

**Opciones › No añadir clones (si su padre ya está)** muestra la pestaña **Clones** y omite los clones de MAME/FBNeo (según el `cloneof` de los DAT activos) **solo si su padre ya está** en el lote, en la lista de identificadas o en **esa misma carpeta de destino** de la colección. Si el padre no está, el clon se **conserva** y se anota. La pestaña dice para cada clon quién es su padre, en qué situación está y el resultado (*Omitido* o *Conservado*; la cabecera suma los conservados). Al terminar cada tanda se **vuelven a revisar** los conservados por si su padre ha llegado después. Con la opción desmarcada la pestaña no se ve y los clones se tratan como cualquier otra ROM. En el menú contextual de la pestaña, **Añadir a identificadas** devuelve un clon omitido a la lista.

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

**Carpetas de MAME (`mame`, `mame-advmame`…):** nunca se crea un 7z, aunque lo hayas pedido, porque los cores de MAME (MAME 2003-Plus, MAME 2010…) solo leen **zip**: con un `.7z` el core no encuentra ninguna ROM y dice «Required files are missing». Las demás carpetas de arcade (FBNeo…) admiten 7z.

## Manejar las listas

- Selecciona varias filas (Ctrl o Mayús, o **Ctrl+A** para toda la lista de la pestaña activa) y pulsa **Supr**, haz doble clic, usa **Quitar seleccionadas** o el menú contextual.
- Menú contextual (clic derecho): **Asignar a carpeta** (todas las carpetas, o *Buscar carpeta…*), **Re-identificar** y **Quitar de la lista**. Para pasar todas las desconocidas a una carpeta de golpe: Ctrl+A en *Desconocidas*, clic derecho y *Asignar N a carpeta*.
- Los cartuchos de PICO-8 con nombre `juego.p8.png` se reconocen como ROMs de `pico8` (el resto de `.png` se sigue ignorando como imagen).
- **Asignar a carpeta** agrupa las carpetas por bloques (las candidatas de las ROMs elegidas, las que ya existen en la colección y el resto de sistemas de ES-DE) y se monta al desplegarlo, así que el menú aparece al instante. Con el botón derecho sobre la columna **Destino**, *Destino para todas* asigna la carpeta elegida a toda la lista, no solo a las seleccionadas.
- **Ver ficheros**: abre el contenido del comprimido de la ROM elegida frente a los DAT (cada archivo con su tamaño y CRC, y la mejor coincidencia de arcade con cuántas de sus ROMs están). Solo se lee la cabecera del zip o 7z.
- Los dos botones principales llevan una ayuda emergente que explica qué hace cada uno.
- **Vaciar listas** pide confirmación y limpia los temporales.
- Menú **Opciones**: *Cómo guardar las ROMs…*, *Bases de datos de ROMs…* (no se puede abrir mientras hay un proceso en marcha), *No añadir clones…*, *Añadir las nuevas cuando el duplicado es distinto* y *Mover los archivos en lugar de copiarlos*.

## Curar y añadir

El botón **Curar y añadir** (naranja) abre el formulario de [[curado|Curado del romset]] pero **solo sobre las ROMs identificadas** del formulario, antes de meterlas en la colección. Como las ROMs nuevas aún no tienen categoría, la aplicación las **categoriza de forma temporal** (con una ventana de progreso y un papiro que se va escribiendo). Las ROMs de **arcade** identificadas con un DAT de MAME se categorizan **sin consultar a ScreenScraper**, con el `catver.ini` de libretro de esa misma versión de MAME (MAME 2000, 2003, 2003-Plus, 2010, 2015 o actual), que se descarga la primera vez y se renueva cada 6 meses; sus categorías se traducen a los géneros de ScreenScraper. El resto va a ScreenScraper por hash (y en arcade, por nombre, y los clones heredan la categoría de su padre). El texto de la ventana indica cuántas fueron *locales*, *consultadas*, *heredadas* y *pendientes*. Ese resultado **no se escribe en ningún gamelist**: queda en memoria y se reutiliza si vuelves a abrir el curado. Lo que descartes en el curado se quita de la lista y el resto se añade con **Añadir a la colección**. Hacen falta las credenciales de ScreenScraper.

## Comprobaciones previas

Las acciones que necesitan algo que quizá falte lo comprueban antes de abrir el formulario o de empezar: bases de datos de ROMs descargadas, credenciales de ScreenScraper o de RetroAchievements y conexión a internet. Si falta algo, un aviso naranja explica qué ocurre y qué puedes hacer (descargar las bases de datos, registrar las credenciales o darte de alta, reintentar o continuar de todos modos si la comprobación de la red falla pero tienes conexión).

## Aspecto

El formulario lleva la cabecera común con el chip de la aplicación: mientras **analiza** (identificar y re-identificar) una **lupa recorre el chip** haciendo círculos concéntricos, y mientras **copia** a la colección late el «+» verde; parado, el chip está quieto. Las pestañas son planas (la activa en blanco con un filete dorado) y, bajo ellas, las tablas llevan marco, filas alternas y la columna **Destino** con el icono de cada sistema. Si la lista de identificadas está vacía, indica que puedes arrastrar ahí las ROMs. Abajo se muestran el estado, las bases de datos con las que se identifica, el tiempo transcurrido y estimado, y el uso de CPU.
