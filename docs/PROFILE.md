# Perfil de OrcaSlicer
> Configuración de OrcaSlicer necesaria para imprimir en la impresora de la asociación.

## ¿Qué es?
Perfil ya ajustado para la Creality CR-10 V2 con Klipper: velocidades, temperaturas y código de inicio. Si todos laminan con él, las impresiones salen igual y se evitan fallos. **Lamina siempre con este perfil antes de enviar un archivo.**

## Requisitos
- OrcaSlicer 
- Filamento: Por ahora PLA

## Contenido
- `CrealityV2Profile.orca_printer`  perfil de impresora, filamento y proceso

## Cómo importarlo
1. Abre OrcaSlicer.
2. Ve a `File > Import > Import Configs...`
3. Elige `CrealityV2Profile.orca_printer`.
4. Selecciona la impresora, el filamento y el proceso importados.

## Cómo usarlo
1. Carga tu modelo y lamínalo (`Slice plate`).
2. Exporta el G-code (`Export G-code`). Tiene que ser `.gcode`.
3. Súbelo desde la web..

## Notas
- El código de inicio usa macros de Klipper (por ejemplo `BED_MESH_CALIBRATE`), que tienen que existir en el `printer.cfg` de la impresora.
- No cambies velocidades ni temperaturas sin avisar al responsable.