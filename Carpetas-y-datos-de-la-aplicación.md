# Carpetas y datos de la aplicación

## Carpeta de datos

Por defecto `%LOCALAPPDATA%\ESDERomCleaner`. Se cambia en **Opciones › Carpeta de datos…** (aparece la actual, con *Examinar…* y *Valor por defecto*). Contiene:

- `settings.json`, `database.csv` (caché del análisis) y `traceability.jsonl` (trazas).
- Credenciales cifradas, caché de sistemas y cuotas de ScreenScraper, `media_cache\` y `media_backups\`.
- `language.txt` (idioma de la interfaz: `system`, `es` o `en`) y `screenscraper_genres.json` (nombres de género en inglés, descargados la primera vez que usas la interfaz en inglés).
- `rom_languages.json` y `curation*.json` (reglas, supracategorías, perfiles, idiomas).
- `dats\` (bases de datos de hashes, importadas e índice), `dat_settings.json`, `dat_imports.json` y `storage_options.json`.

Al cambiarla **no se mueven** los datos actuales. Si la nueva está vacía, la aplicación pide confirmación y crea los archivos mínimos de trabajo (carpetas `dats`, `media_cache`, `media_backups` y los ajustes actuales). Si ya contiene datos de la aplicación, los usa y conviene reiniciar para cargar sus ajustes. El archivo `folders.json` (donde se guarda esta elección) siempre vive en la carpeta por defecto.

## Carpeta temporal

Por defecto `%TEMP%\ESDERomCleaner`. Se cambia en **Opciones › Carpeta temporal…**. Se usa para lo que se extrae de los packs al añadir ROMs y para preparar archivos antes de comprimirlos. Se vacía sola al terminar cada acción; conviene que tenga espacio libre suficiente.

## Seguridad de las escrituras

- Los gamelists se leen y escriben conservando el resto del archivo tal cual (escritura atómica: archivo temporal, validación y sustitución).
- Las copias de seguridad de gamelists y de medios sustituidos son opcionales.
