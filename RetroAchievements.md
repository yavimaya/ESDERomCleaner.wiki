# RetroAchievements

Integración con [RetroAchievements](https://retroachievements.org/) para saber **qué ROMs de tu colección tienen logros**, ver esos logros y tu progreso, y usarlo como criterio de [[curado|Curado del romset]].

> **Sin probar contra la API real de RetroAchievements.** Los ids de consola, los hashes de algunos sistemas y el formato de varias respuestas están escritos a partir de la documentación y pendientes de verificar. Si algo no coincide, abre una [incidencia](https://github.com/yavimaya/ESDERomCleaner/issues).

## Credenciales

Hace falta tu **usuario** de RetroAchievements y la **clave de la Web API** (no la contraseña de la cuenta: la API no la admite). La clave se copia de tu perfil: *retroachievements.org › Ajustes › Claves (Web API Key)*.

**Credenciales › Credenciales de RetroAchievements…** (el botón *Abrir mis claves* te lleva a esa página). Se guardan cifradas con DPAPI, solo en tu equipo, y nunca se escriben en trazas. En el diálogo aparecen tu avatar, tu nombre, tu puesto en la clasificación y tus puntos hardcore y softcore.

## Buscar logros (cotejo)

**RetroAchievements › Buscar logros de RetroAchievements…**: marca los sistemas que quieras cotejar. La aplicación descarga de RetroAchievements los juegos con logros de cada consola y los empareja con tus ROMs:

- **Por hash** (seguro), cuando se puede calcular el mismo hash que usa RetroAchievements:
  - cartuchos: NES, SNES, Mega Drive, Master System, Game Gear, Game Boy / Color / Advance, N64, PC Engine, Lynx, Atari 7800, Neo Geo Pocket, Virtual Boy, WonderSwan y otros;
  - recreativas (por el nombre del juego);
  - discos de **PlayStation, PlayStation 2, Sega CD y Saturn** en `.chd`, `.iso` o `.bin/.cue`, con lector propio de CHD (no hace falta `chdman` ni extraer el disco);
  - ROMs dentro de `.zip`, `.7z` o `.rar`.
- **Por nombre**, si no hay hash posible o no coincide: se marca como *por nombre; puede ser otra versión* y es menos fiable.

El resultado se guarda aparte (`retroachievements.json`): **no se escribe nada en los gamelists**. También descarga tu progreso por juego.

Límites del hash: los `.chd` con códecs `cdfl`, `zstd` o `huff`, o con padre, no se leen (se cotejan por nombre); no hay hash propio para DS, Dreamcast, PSP ni PC Engine CD.

## Dónde se ve

- **Panel de datos** de la ROM enfocada: *RETROACHIEVEMENTS: N logros · P puntos · conseguidos X*, o *sin logros*.
- **Clic derecho › Ver logros de RetroAchievements…**: lista con la insignia, el título, la descripción, los puntos, cuántos jugadores lo tienen, el modo en que lo conseguiste (**Hardcore** en dorado, **Softcore** en verde) y la fecha. Botones de opción **Todos / Conseguidos / Pendientes** con su recuento, tu avatar y tu puesto y puntos arriba.
  - Doble clic o menú contextual en un logro: detalle (insignia grande, rareza, tipo, autor, fechas) y enlace a su página.
- **RetroAchievements › Mostrar solo ROMs con logros**: filtra la lista principal (hay que haber cotejado antes).

## En el curado

Regla **Sin logros (RetroAchievements)** en [[Curado del romset]]: señala como candidatas las ROMs de los sistemas ya cotejados que no tienen ningún juego con logros. Las identificadas por nombre cuentan como que tienen logros, para no descartar por un posible error.

## Sistema custom «RetroAchievements»

**RetroAchievements › Crear sistema custom con las ROMs con logros…** crea una **colección personalizada de ES-DE** (`ES-DE\collections\custom-RetroAchievements.cfg`) con las ROMs cotejadas **por hash**. El archivo solo lista rutas (`%ROMPATH%/sistema/archivo`, una por línea): **no copia ni mueve** ROMs, gamelists ni medios, y ES-DE sigue leyendo todo de cada sistema.

- Antes de crearla se pregunta si quieres **repetir el cotejo** para descubrir ROMs nuevas (indicando la fecha del último análisis) o usar el último.
- Se mantiene al día: cada vez que terminas un cotejo, si el sistema custom existe se regenera.
- En esta aplicación aparece al final de la lista de sistemas, con una marca delante y el icono de RetroAchievements.
- En **ES-DE** hay que activarlo en *Ajustes de colecciones de juegos › Editar colecciones personalizadas*. Si tu tema no tiene una carpeta para la colección, ES-DE puede mostrarla sin título ni imagen (ver [[Problemas conocidos]]).
