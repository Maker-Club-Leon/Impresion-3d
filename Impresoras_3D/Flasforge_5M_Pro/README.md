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

## Pendiente

1. Pasar a pantalla Guppy (`SET_MOD PARAM="display" VALUE="GUPPY"`). Implica malla con perfil `auto` y Z-offset gestionado desde Klipper (`load_zoffset=1`).
2. Malla y Z-offset nuevos para la boquilla 0,25.
3. Perfil de Orca para boquilla 0,25.
4. Calibración mecánica: tornillos de la cama, rotation_distance del extrusor, dimensiones X/Y/Z, skew.
5. Calibración por filamento: temperatura, flujo, pressure advance, velocidad volumétrica, retracción.
6. Restringir `trusted_clients` de Moonraker a la red local.
