# Estructura de la colección

La aplicación trabaja sobre una carpeta raíz con la estructura de ES-DE:

```text
Roms/<sistema>/...                              ROMs (archivos o carpetas)
ES-DE/gamelists/<sistema>/gamelist.xml          listas de juegos
ES-DE/downloaded_media/<sistema>/<tipo>/...     imágenes, vídeos, manuales…
```

## Crear la estructura

Si la ruta está vacía, no existe o le falta algo, la aplicación te lo explica y, si aceptas, crea la estructura **completa y vacía** según los sistemas oficiales de ES-DE (195):

- `Roms\<sistema>` con un `systeminfo.txt` que lista las extensiones que admite cada sistema.
- `ES-DE\gamelists\<sistema>`.
- `ES-DE\downloaded_media\<sistema>\` con las 12 carpetas de medios (`3dboxes`, `backcovers`, `covers`, `custom`, `fanart`, `manuals`, `marquees`, `miximages`, `physicalmedia`, `screenshots`, `titlescreens`, `videos`).
- `ES-DE\collections`, `custom_systems`, `scripts` y `themes`.

Solo se crean las carpetas que faltan; nunca se toca lo que ya existe.

## Crear o ampliar los gamelists

El análisis solo lista los juegos que figuran en un `gamelist.xml`. Si copias ROMs a `Roms\<sistema>`, al pulsar **Analizar colección** (o desde *Opciones › Crear gamelists desde las ROMs…*) la aplicación detecta las que faltan y te muestra, por sistema, cuántas se añadirían:

- Sistema sin gamelist: se crea uno nuevo.
- Sistema con gamelist: solo se añaden las ROMs que no figuran, sin tocar el resto del archivo (escritura atómica y, si lo tienes activado, copia de seguridad).
- Cada juego nuevo lleva solo su ruta y su nombre; el resto (categoría, descripción, medios…) se rellena con el [[scrapeo|Scrapeo con ScreenScraper]].

Qué cuenta como ROM se decide con las extensiones de cada sistema (las de `es_systems.xml` de ES-DE). Los `.cue`, `.gdi` y `.m3u` agrupan sus pistas y discos.

## ROMs excluidas

Los juegos marcados como **Excluir del contador** o **Excluir del multi-scraper** en el `gamelist.xml` no se cuentan, ni se listan, ni se scrapean, ni entran en el curado.
