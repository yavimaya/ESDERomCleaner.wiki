# Clonar a otra carpeta o SD

Botón **Clonar** (junto a la ruta raíz). Copia toda la estructura de ES-DE (`Roms`, `ES-DE\gamelists` y `ES-DE\downloaded_media`) a otra carpeta o unidad, por ejemplo la tarjeta SD de un dispositivo Android, donde ES-DE suele usarse.

- Usa `robocopy /MIR` con tolerancia de marcas de tiempo para FAT32/exFAT; las siguientes veces solo copia lo que cambió.
- **El destino queda como espejo exacto del origen: lo que haya en el destino y no esté en el origen se elimina.** Elige una carpeta de destino vacía o dedicada. Pide confirmación antes de empezar.
- Comprueba que origen y destino no se solapan y muestra un resumen.

Flujo recomendado: depurar la colección (curado, vídeos normalizados, que ocupan menos) y clonar después con el tamaño final.
