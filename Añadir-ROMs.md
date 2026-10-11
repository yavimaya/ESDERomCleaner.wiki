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
