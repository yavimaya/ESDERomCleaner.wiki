# Primeros pasos

## Requisitos

- Windows 10/11 de 64 bits.
- Para scrapear: una cuenta de [ScreenScraper](https://www.screenscraper.fr/) y las credenciales de desarrollador (ID y contraseña) que su API exige. Se piden desde la propia aplicación y se guardan cifradas (DPAPI).

- Opcional, para ver los logros: una cuenta de [RetroAchievements](https://retroachievements.org/) y su **clave de la Web API** (ver [[RetroAchievements]]).

## Instalación

1. Descarga `ESDERomCleaner-<versión>-win-x64.exe` desde [Releases](https://github.com/yavimaya/ESDERomCleaner/releases). No hace falta instalar .NET ni 7-Zip: el ejecutable lo lleva todo.
2. Ábrelo. La primera vez tarda unos segundos más (se extrae a una carpeta temporal).
3. Windows SmartScreen puede avisar de «editor desconocido» porque el ejecutable no está firmado: *Más información › Ejecutar de todas formas*.

## Primer uso

1. Crea una [[colección|Colecciones]] en **Colecciones › Crear colección…**: un nombre, la **carpeta raíz** (la que contiene `Roms` y `ES-DE`) y un comentario. Si la carpeta no tiene la estructura, el primer análisis te ofrece [[crearla|Estructura de la colección]]. Al arrancar el programa no hay ninguna colección cargada: elige una del menú.
2. Pulsa **Listar colección**. Si hay ROMs que no figuran en ningún `gamelist.xml`, te ofrece añadirlas.
3. Explora por sistema y categoría (ver [[Ventana principal]]), y usa los menús: *Opciones*, *Colecciones*, *Añadir ROMs*, *Curado*, *Scrapeo*, *RetroAchievements*, *Credenciales*, *Trazabilidad* y *Ayuda*.
4. El idioma de la interfaz se elige en **Opciones › Idioma**: *Predeterminado del sistema* (el idioma de Windows si es español, inglés, francés, italiano o portugués, y inglés en cualquier otro caso), *Español*, *English*, *Français*, *Italiano* o *Português*. Las traducciones al francés, italiano y portugués son automáticas y no las ha revisado ningún nativo. El cambio es inmediato. Los gamelists existentes no se modifican; los metadatos que descargues después llegan en el idioma elegido.

> Prueba siempre con una copia de la colección: el borrado y los cambios en gamelists son reales.
