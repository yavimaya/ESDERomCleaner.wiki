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

## Elegir qué orígenes se usan

Las casillas **Usar** activan o desactivan cada origen. Solo se descarga e identifica con los marcados.

## Descargar

**Descargar las que faltan** y **Actualizar todas** descargan 4 DAT a la vez, con barra de progreso, porcentaje y velocidad (global y por DAT).

## Importar un DAT propio

**Importar DAT…** admite varios archivos. Para cada uno se indica nombre, origen, las carpetas de ES-DE a las que corresponde y si se identifica por el nombre del archivo (arcade) en lugar de por hash. Se leen el formato de texto de clrmamepro y los XML tipo Logiqx y `-listxml` de MAME. **Quitar importada** borra solo la copia de la aplicación.

## Índice

Con los DAT se construye un índice (se guarda en la carpeta de datos, `dats\index.cache`) que solo se rehace si cambian los DAT o los orígenes marcados. Al abrir el formulario *Añadir ROMs* se carga en segundo plano ("Base de datos de hashes OK!").
