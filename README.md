# Consola Retro & Kiosko Multimedia (Raspberry Pi)

Sistema embebido para Raspberry Pi que integra un lanzador de emulación con **Mednafen** (NES, SNES y GBA), un modo **Kiosko Multimedia** automático/manual e importación automática de juegos y medios desde memorias **USB**.

---

## Características principales

**Interfaz de consola 
** Menú ligero en Pygame escalado dinámicamente a la resolución de pantalla, controlado exclusivamente con cruceta, palanca y botones de mando tipo Xbox.
**Emulación sin entorno de escritorio. Ejecución directa sobre framebuffer/DRM (`kmsdrm`) con configuración centralizada en `/opt/consola/.mednafen/mednafen.cfg`.
* **Importación automática por USB (`usb_roms.py`):**
  * Detecta memorias USB al instante mediante `pyudev`.
  * Copia ROMs nuevas (`.nes`, `.sfc`, `.smc`, `.gba`) a `/opt/consola/roms/`.
  * Importa imágenes (`.jpg`, `.jpeg`, `.png`) y videos (`.mp4`, `.mkv`, `.avi`, `.mov`) ubicados dentro de subcarpetas con ROMs hacia el Kiosko.
  * Si hay una partida en curso, guarda el estado automáticamente (`F5`), cierra Mednafen de forma limpia, importa los archivos y permite reanudar la partida (`F7`) desde el menú.
* **Modo Kiosko / Salva pantallas:** Se activa tras 60 segundos de inactividad o manualmente con el botón **Select**.
* **Frozar Menú o Apagado:**
  * **Pulsación corta (`< 1 s`) del botón Guía/Xbox:** Sale del emulador y regresa al menú principal.
  * **Pulsación larga (`≥ 3 s`) del botón Guía/Xbox:** Apaga la Raspberry Pi de forma segura
---

## Estructura del paquete

```
src/
|-- install.sh                 # Instalador automático (modo online y offline)
|-- README.md                  # Documentación y licencia
|-- systemd/
|   |-- consola.service        # Servicio de arranque automático en tty1
|-- opt/
    |-- consola/
        |-- .mednafen/
        |   |-- mednafen.cfg   # Configuración de controles y video/audio
        |-- assets/            # Recursos gráficos y sonoros (logo, intro, arranque)
        |-- bin/
        |--   |-- arranque.sh    # Script maestro de inicio de procesos
        |-- kiosko/            # Almacenamiento de fotos y videos del reel
        |-- src/               # Código fuente en Python (main, ui, kiosko, usb_roms, atajos)
	      |--atajos.py
	      |--kiosko.py
              |--main.py
              |--ui.py
              |--usb_roms.py
	
```

---

## Instalación

El instalador detecta automáticamente si hay conexión a internet para descargar dependencias (`python3-pygame`, `python3-evdev`, `python3-pyudev`, `mednafen`, `mpv`, `alsa-utils`) o procede directamente en modo **offline** desde una memoria USB.

##Usando una memoria USB con los archivos:
```bash
sudo mkdir -p /mnt/usb
sudo mount /dev/sda1 /mnt/usb
cd /mnt/usb/paquete_emulador
sudo bash install.sh
```

## Controles
| Acción | Botón / Entrada |
| :--- | :--- |
| **Navegar juegos / opciones** | Cruceta o Palanca Izquierda |
| **Cambiar de consola (NES / SNES / GBA)** | `LB` / `RB` o Izquierda / Derecha |
| **Iniciar juego / Confirmar** | `A` |
| **Cancelar / Volver** | `B` |
| **Abrir Kiosko (Reel)** | `Select` |
| **Menú de apagado** | `Menu` / `Start` |
| **Salir del juego (en partida)** | Botón Xbox (pulsación corta `< 1 s`) |
| **Apagar consola (global)** | Botón Xbox (mantener `3 s`) |

---

##Licencia

**MIT License**

Copyright (c) 2026 Ariadna Osiris Sánchez Meza y Luis Eduardo Zuñiga Salgado

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
