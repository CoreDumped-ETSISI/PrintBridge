# PrintBridge
> Permite a los miembros de la asociación imprimir en 3D de forma remota, sin tener que estar presentes.

**Estado:** Activo · No busca miembros · https://github.com/CoreDumped-ETSISI/project-catalog/issues/18
**Área:** Computadores

## ¿Qué es?
Una impresora 3D Creality CR-10 V2 conectada a una Raspberry Pi 3B con Klipper, y una página web para usarla. Un miembro sube un archivo `.gcode` desde la web y la impresora lo imprime; si está ocupada, el archivo espera en una cola. Solo pueden usarla los miembros de la asociación.

La web se comunica con la impresora mediante un script en Python que usa la API de Moonraker.

## Requisitos
- Python 3.13.5 y la librería `requests`
- Raspberry Pi 3B con MainsailOS (Klipper + Moonraker + Mainsail)
- Impresora conectada a la Raspberry Pi por USB, y esta a la red por ethernet

## Cómo usarla
Hay dos formas:

- **Desde la página web** (en desarrollo): <enlace de la web no disponible>. Inicia sesión como miembro, sube tu `.gcode` y envíalo a imprimir.
- **Desde la red Wi-Fi local:** (temporal, se ira) entra en `http://creality.local` desde cualquier dispositivo conectado a esa red. Se abre Mainsail, la interfaz de la impresora, donde puedes subir archivos, imprimir y ver las temperaturas.
-Antes de enviar un archivo, lamínalo con el perfil de OrcaSlicer que está en `docs/` (el README de esa carpeta explica cómo importarlo).

## Instalación y uso del script
    git clone https://github.com/CoreDumped-ETSISI/print-bridge
    cd print-bridge
    pip install requests

Para probar solo el script de la impresora, sin la web:

    python3 src/impresora.py --cabezal                    # temperatura del hotend
    python3 src/impresora.py --subir pieza.gcode
    python3 src/impresora.py --imprimir pieza.gcode

La dirección de la impresora (`http://creality.local`) está al principio de `src/impresora.py`.

## Estructura
- src/   script que controla la impresora y código de la web
- docs/  perfil de OrcaSlicer necesario para imprimir, con su README

## Cómo contribuir
Lee CONTRIBUTING.md y busca issues con la etiqueta good first issue.

## Equipo
- Responsable: @hlperez73
- Miembros: @hlperez73 @adriansantor @Thetigri

## Licencia
GPL-3.0 · ver LICENSE · Proyecto de Core Dumped (ETSISI, UPM)

## Requisitos
- Python 3.13.5 y la librería `requests`
- <(Proximamente) Requisitos de la web: Node, framework, etc.>
- Raspberry Pi 3B con MainsailOS (Klipper + Moonraker + Mainsail)
- Impresora conectada a la Raspberry Pi por USB, y esta a la red por Wi-Fi

