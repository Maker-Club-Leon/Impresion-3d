# Flashforge Adventurer 5M Pro (Maker Club León)

Impresora con firmware Flashforge 3.1.3 + mod **Forge-X 1.4.1** (Klipper + Moonraker).

- Interfaz web: http://192.168.10.104 (Mainsail por defecto; Fluidd sigue instalado en `/fluidd/`)
- API Moonraker: http://192.168.10.104:7125

## Contenido de esta carpeta

| Ruta | Qué es |
|---|---|
| `config/` | Copia de la configuración de la impresora (`/opt/config`), tal como está en la máquina |
| `config/printer.cfg` | Config principal + bloque `SAVE_CONFIG` (PID, input shaper, malla) |
| `config/printer.base.cfg` | Hardware base de Flashforge |
| `config/mod/tuning.cfg` | Ajustes de Forge-X (se cargan al final y pisan a printer.cfg) |
| `config/mod_data/` | Parámetros del mod (`variables.cfg`), interfaz web (`web.conf`), cámara, etc. |
| `backups/` | Copias de configuraciones anteriores a cada cambio |

Para restaurar un fichero: súbelo desde Mainsail → Machine (editor de config) a la misma ruta y reinicia Klipper.

## Registro de cambios

### 2026-12-21

- **Diagnosis inicial.** Tres apagados por «Heater extruder not heating at expected rate» a 240 °C.
- **Boquilla 0,4 averiada.** Prueba PID a 240 °C con ventilador de capa al 100 %: la de 0,4 cae a ~212 °C a plena potencia; la de 0,25 aguanta. En el AD5M el calentador va dentro de la boquilla, así que la 0,4 tiene el calentador defectuoso. Pendiente reponerla.
- **Boquilla 0,25 instalada.** `nozzle_diameter: 0.250` en `printer.cfg`. Copia previa en `backups/printer.cfg.antes-boquilla-0.25`.
- **PID extrusor nuevo** (240 °C, ventilador al 100 %): Kp 35.846, Ki 6.289, Kd 51.080.
- **Tara de la célula de carga** desde la pantalla Stock (ⓘ → pulsación larga en «Información del dispositivo» → «Interruptor de nivelación» → H1 tara, H2 con 500 g, H3 guardar). Lectura en reposo: de 931 a ~60. La lectura varía con la temperatura de la cama (la tara se hizo a 65 °C).
- **Mainsail por defecto**: `mod_data/web.conf` → `CLIENT=mainsail` (se aplica al reiniciar).
- **Borrado** `firmwareExe.core` (volcado de 800 MB de un fallo del programa de Flashforge) de `/data/logFiles`. Copia guardada fuera del repo (no cabe en GitHub).

- **Pantalla Guppy** (`display = 'GUPPY'`). El software de Flashforge ya no arranca: RAM libre de ~27 MB a ~41-48 MB. Archivos por Moonraker/Mainsail; malla con perfil `auto`.
- **Brillo**: 100 % en uso, 30 % en reposo (`backlight`, `backlight_eco`).
- **Cámara de Forge-X activada** (`camera = 1`), 640x480 a 15 fps (`mod_data/camera.conf`). La de serie dependía de la pantalla Stock.
- **Boquilla 0,6**: pasa la prueba a 240 °C con ventilador al 100 %. PID: Kp 30.812, Ki 3.950, Kd 60.083. `nozzle_diameter: 0.600`.
- **Boquilla 0,4 recolocada**: segunda prueba a 240 °C con ventilador pasa (baja a 234 °C y recupera). PID guardado: Kp 49.906, Ki 5.119, Kd 121.645. Es la más débil de las tres: vigilar con PETG.
- **Malla `auto` con boquilla 0,6** a 60 °C: 5x5, desnivel 0,345 mm, repetibilidad entre muestras < 0,01 mm. La cama está más alta hacia un lado → mejorar con BED_LEVEL_SCREWS_TUNE.

### PID por boquilla (cada boquilla lleva su calentador)

| Boquilla | Estado | Kp | Ki | Kd |
|---|---|---|---|---|
| 0,25 | OK | 35.846 | 6.289 | 51.080 |
| 0,4 | Justa (en uso). 1.ª prueba falló (212 °C); 2.ª pasó tras recolocarla, bajando a 234 °C | 49.906 | 5.119 | 121.645 |
| 0,6 | OK | 30.812 | 3.950 | 60.083 |

### Cambiar de boquilla

1. Con la impresora fría y parada, cambiar la boquilla (el calentador y el termistor van dentro de ella).
2. En `printer.cfg`: poner `nozzle_diameter` y, en el bloque `#*#` del final, `pid_kp`, `pid_ki` y `pid_kd` con los valores de la tabla.
3. `FIRMWARE_RESTART`.
4. Malla nueva: `AUTO_FULL_BED_LEVEL EXTRUDER_TEMP=220 BED_TEMP=60 PROFILE=auto` y `SAVE_CONFIG` (o imprimir con `FORCE_LEVELING=1`). Como la cama se palpa con la propia boquilla, la malla absorbe la diferencia de longitud entre boquillas.
5. En Orca, el perfil de impresora del diámetro correcto.

## Estado al cierre (2026-12-21)

- Montada la boquilla **0,4** con su PID y `nozzle_diameter: 0.400`.
- La malla `auto` guardada es la de la boquilla **0,6**: rehacerla con la 0,4 antes de imprimir.
- Pantalla Guppy, Mainsail por defecto, cámara activada.

## Pendiente (siguiente sesión)

1. Malla `auto` con la boquilla 0,4.
2. Z-offset: cuadrado de una capa, ajuste en vivo desde Mainsail y `load_zoffset=1`.
3. Opcional: comando `BOQUILLA D=…` que cambie diámetro y PID automáticamente.
4. Perfiles de Orca por boquilla (0,25 / 0,4 / 0,6).
5. Calibración mecánica: tornillos de la cama (desnivel 0,345 mm), rotation_distance del extrusor, dimensiones X/Y/Z, skew.
6. Calibración por filamento: temperatura, flujo, pressure advance, velocidad volumétrica, retracción.
7. Restringir `trusted_clients` de Moonraker a la red local.
8. Reservar en el router la IP 192.168.10.104 para la MAC `48:8f:4c:d8:20:b2`.
9. Reponer o vigilar la boquilla 0,4 (calentador justo).
