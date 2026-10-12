# Colecciones

Menú **Colecciones**. Para analizar una carpeta hace falta una **colección**: un nombre, la carpeta raíz (la que contiene `Roms` y `ES-DE`) y un comentario. Al arrancar no hay ninguna cargada: hasta que cargues o crees una, **Analizar colección** está desactivado y el título de las ventanas dice «Crea o selecciona una colección».

## Crear, cargar y editar

- **Crear colección…**: eliges la carpeta con *Examinar…* (puedes crear una nueva), un nombre (por defecto el de la carpeta) y un comentario. La carpeta **no se puede cambiar después**. Al crearla se pregunta si quieres cambiar a ella.
- **Lista de colecciones**: pulsa una para cargarla. Cada una muestra sus sistemas, ROMs y tamaño del último análisis (o «sin analizar»); el comentario aparece al pasar el ratón.
- **Editar nombre y comentario…**: sobre la colección cargada.
- **Guardar colección**: solo está activa con una colección cargada.
- **Eliminar colección**: la quita de la lista y borra su caché de análisis. **No borra ningún archivo de la colección.**

## Qué pasa al cambiar de colección

La colección anterior se «descarga»: se vacía el formulario y la memoria y se borran los temporales. Su análisis queda guardado en su propia caché (`collections\<huella>` dentro de la carpeta de datos), así que:

- Si la colección ya se había analizado, se muestra al instante desde su caché (el estado indica la fecha). Pulsa **Re-analizar colección** si cambiaste ROMs fuera del programa.
- Si es nueva, el primer **Analizar colección** lo prepara todo (incluida la estructura de ES-DE si falta).

La caché guarda el análisis de cada colección y se actualiza cada vez que analizas o excluyes/borras ROMs.

## Resumen y clonado

- **Resumen de la colección…**: una tarjeta con las cifras principales y todos los sistemas (con su icono), más las pestañas *General*, *Sistemas* y *Categorías*. *Copiar imagen* la copia al portapapeles; *Copiar texto* copia un resumen con emojis, listo para compartir.
- **Clonar colección…**: ver [[Clonar a otra carpeta o SD]].

El título de todas las ventanas muestra la colección cargada y su ruta.