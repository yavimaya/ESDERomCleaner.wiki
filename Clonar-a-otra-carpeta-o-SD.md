# Clonar a otra carpeta o SD

Menú **Colecciones › Clonar colección…**. Copia toda la estructura de ES-DE (`Roms`, `ES-DE\gamelists` y `ES-DE\downloaded_media`) de la colección a otra carpeta o unidad, por ejemplo la tarjeta SD de un dispositivo Android, donde ES-DE suele usarse. En la ventana, el origen va arriba, el destino abajo y una flecha con un disquete indica el sentido; el disquete parpadea mientras se copia.

- Usa `robocopy /MIR` con tolerancia de marcas de tiempo para FAT32/exFAT; las siguientes veces solo copia lo que cambió.
- **Tarjeta SD**: marca la casilla «El destino es una tarjeta SD» y Robocopy usa un solo hilo (`/MT:1`); en cualquier otro medio usa 4 (`/MT:4`). Al elegir el destino, se marca sola si Windows lo ve como unidad extraíble, si el bus del dispositivo es SD/MMC o si el dispositivo declara soporte extraíble (muchos lectores de tarjetas se presentan como discos fijos USB); puedes cambiarlo a mano.
- **El destino queda como espejo exacto del origen: lo que haya en el destino y no esté en el origen se elimina, sin Papelera y sin posibilidad de recuperarlo.** Elige una carpeta de destino vacía o dedicada. Una ventana de confirmación lo explica antes de empezar, con aviso reforzado si el destino es la raíz de una unidad.
- Comprueba que origen y destino no se solapan. El panel de resumen muestra en directo lo importante: un avance cada 1.000 archivos copiados, los `*EXTRA` (lo que se borra del destino), los errores y el resumen final de Robocopy, y el botón **Parar** detiene la copia (el destino puede quedar a medias; vuelve a clonar para completarlo).

Flujo recomendado: depurar la colección (curado, vídeos normalizados, que ocupan menos) y clonar después con el tamaño final.