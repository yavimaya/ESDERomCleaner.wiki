# Bases de datos de ROMs

Menú **Añadir ROMs › Bases de datos de ROMs…** (también en *Opciones* dentro del formulario *Añadir ROMs*).

Las ROMs se identifican con DAT (listas de hashes). Orígenes:

| Origen | Para qué | Cómo se obtiene |
| --- | --- | --- |
| No-Intro | Cartuchos | Descarga desde la aplicación |
| Redump | Discos | Descarga desde la aplicación |
| TOSEC | Muchos sistemas, incluidos ordenadores clásicos | Descarga desde la aplicación |
| MAME | Arcade (2000, 2003, 2003-Plus, 2010, 2015, actual y BIOS) | Descarga desde la aplicación |
| FBNeo | Arcade | Descarga desde la aplicación |
| Otras | GoodTools, clrmamepro, DAT de emuladores… | **Importar DAT…** |

Los DAT descargables vienen del repositorio [libretro-database](https://github.com/libretro/libretro-database). No hay un origen oficial y estable para descargar los de GoodTools: se importan desde un archivo.

## Elegir qué DAT se usan

La tabla está **agrupada por origen**: una fila por clase (No-Intro, Redump, TOSEC, MAME, FBNeo, Otras) con cuántos de sus DAT están en uso (*N de M*) y debajo cada DAT con su casilla.

- Marca o desmarca un **DAT concreto** con su casilla, con doble clic en la fila o con el menú contextual (*Activar seleccionadas* / *Desactivar seleccionadas*, para una o varias filas).
- La casilla de una clase queda **a medias** si solo están activos algunos de sus DAT; un clic la deja completa.
- Doble clic en una fila de clase la pliega o despliega. Los DAT desactivados se ven en gris y no se descargan ni se usan para identificar.
- Al abrir, los grupos sin ningún DAT en uso salen **contraídos** y los que tienen alguno marcado, desplegados; después se respeta lo que despliegues o contraigas.
- En *Añadir ROMs* se indica cuántos DAT se usan (y cuál, si solo hay uno). Con un proceso en marcha no se pueden cambiar.

## Descargar

**Descargar las que faltan** (solo los DAT activados que no están) y **Actualizar todas** (todos los descargables, estén activados o no; los importados no se pueden bajar) descargan 4 DAT a la vez, con barra de progreso, porcentaje y velocidad (global y por DAT).

## Importar un DAT propio

**Importar DAT…** admite varios archivos. Para cada uno se indica nombre, origen, las carpetas de ES-DE a las que corresponde y si se identifica por el nombre del archivo (arcade) en lugar de por hash. Se leen el formato de texto de clrmamepro y los XML tipo Logiqx y `-listxml` de MAME. **Quitar importada** borra solo la copia de la aplicación.

## Categorías de MAME

Cada DAT de MAME tiene su `catver.ini` (de los repositorios de libretro de su versión) para categorizar las ROMs de arcade sin consultar a ScreenScraper al *Curar y añadir*. Solo se descarga si ese DAT está seleccionado (carpeta `catver\` de los datos de la aplicación).

## Índice

Con los DAT se construye un índice (se guarda en la carpeta de datos, `dats\index.cache`) que solo se rehace si cambian los DAT o los orígenes marcados. Al abrir el formulario *Añadir ROMs* se carga en segundo plano ("Base de datos de hashes OK!").
