# Ventana principal

## Panel «Sistema»

El desplegable de sistemas va acompañado del icono del sistema (iconos pixel art de libretro, licencia CC BY 4.0), el número de ROMs encontradas y los **huecos**: cuántos juegos no tienen **categoría**, **imagen** o **vídeo**, en el sistema y, más abajo, en toda la colección. Lo que es distinto de 0 sale en rojo y negrita. Pulsa cualquiera de las dos líneas para scrapear justo lo que falta (metadatos, imagen y vídeo, solo imagen o solo vídeo).

La imagen que se comprueba y se muestra la eliges en **Opciones › Imagen por defecto** (miximage, carátulas, caja 3D, capturas, etc.).

## Buscar

Escribe al menos 3 caracteres. Se busca en el nombre del juego, el del archivo y la categoría, siempre como **expresión regular** (si no es válida se busca como texto). Los botones a la derecha eligen el ámbito: **el sistema seleccionado** (por defecto) o **Todos**. En «Todos», cada ROM sale con su sistema delante. Si el texto solo aparece en el nombre del archivo, se muestra entre paréntesis.

## Imagen y vídeo

Un clic sobre la imagen o el vídeo pasa al siguiente medio de la ROM (la imagen por defecto, el resto de imágenes y al final el vídeo). Un doble clic lo abre en una ventana grande (flechas para cambiar, espacio para pausar el vídeo, Esc para cerrar). El vídeo salta tras 4 segundos y va sin sonido mientras haya otra ventana de la aplicación abierta.

## Seleccionar, excluir y eliminar

- **Seleccionar** y **Deseleccionar** marcan o desmarcan las ROMs visibles.
- **Excluir seleccionados** pone `nogamecount` y `nomultiscrape` en `true` en el gamelist de esas ROMs: ES-DE las deja fuera de su contador y del multiscrapeo, y esta aplicación tampoco las lista ni las cuenta. Se pueden revertir editando el `gamelist.xml`.
- **Eliminar Seleccionadas** pide una confirmación con el resumen de lo que se borrará (ROMs, accesorios, medios y gamelists) y es **permanente**.