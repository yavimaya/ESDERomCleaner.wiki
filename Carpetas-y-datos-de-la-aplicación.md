# Carpetas y datos de la aplicación

## Carpeta de datos

Por defecto `%LOCALAPPDATA%\ESDERomCleaner`. Se cambia en **Opciones › Carpeta de datos…** (aparece la actual, con *Examinar…* y *Valor por defecto*). Contiene:

- `settings.json`: **todas las preferencias en un único archivo** (opciones, idioma, imagen por defecto, almacenamiento de ROMs, bases de datos, descarga masiva, idiomas del curado y las **colecciones** guardadas con sus cifras). Los archivos sueltos de versiones anteriores se incorporan al arrancar y se borran.
- `collections\<huella>\`: la caché del análisis de cada colección (`analysis.json` y `database.csv`). La huella sale de la carpeta de la colección.
- `traceability.jsonl` (trazas).
- Credenciales cifradas (ScreenScraper y RetroAchievements), caché de sistemas y cuotas de ScreenScraper, `media_cache\` (con las insignias y avatares de RetroAchievements en `media_cache\retroachievements`) y `media_backups\`.
- `retroachievements.json`: resultado del cotejo con RetroAchievements (qué ROMs tienen logros, sistemas cotejados y tu progreso). No se escribe nada de esto en los gamelists.
- `screenscraper_genres.json` (nombres de género en inglés, descargados la primera vez que usas la interfaz en inglés).
- `rom_languages.json` y `curation*.json` (reglas, supracategorías, perfiles, idiomas).
- `dats\` (bases de datos de hashes, importadas e índice) y `dat_imports.json`.
- `catver\` (los `catver.ini` de MAME que se descargan para categorizar arcade sin ScreenScraper).

Al cambiarla **no se mueven** los datos actuales. Si la nueva está vacía, la aplicación pide confirmación y crea los archivos mínimos de trabajo (carpetas `dats`, `media_cache`, `media_backups` y los ajustes actuales). Si ya contiene datos de la aplicación, los usa y conviene reiniciar para cargar sus ajustes. El archivo `folders.json` (donde se guarda esta elección) siempre vive en la carpeta por defecto.

## Carpeta temporal

Por defecto `%TEMP%\ESDERomCleaner`. Se cambia en **Opciones › Carpeta temporal…**. Se usa para lo que se extrae de los packs al añadir ROMs y para preparar archivos antes de comprimirlos. Se vacía sola al terminar cada acción; conviene que tenga espacio libre suficiente.

## Seguridad de las escrituras

- Los gamelists se leen y escriben conservando el resto del archivo tal cual (escritura atómica: archivo temporal, validación y sustitución).
- Las copias de seguridad de gamelists y de medios sustituidos son opcionales.
