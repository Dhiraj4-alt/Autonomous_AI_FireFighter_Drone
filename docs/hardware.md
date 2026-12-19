# Hardware Architecture & Companion Workflow

Final hardware layout and companion-computer workflow for the F450 autonomous fire-detection and suppression UAV prototype.

## 1. Power Distribution & Rail Isolation

| Power Domain | Source | Regulation / Distribution | Loads Powered | Engineering Notes |
|---|---|---|---|---|
| Propulsion Bus | 3S LiPo (11.1 V nominal, 70C burst) | Power Distribution Board (PDB) | 4x 30 A SimonK ESCs -> 4x BLDC motors | Upgraded from 30C to 70C burst pack; balance-charged with an iMAX charger |
| Flight Controller Rail | 3S LiPo (via PDB) | Pixhawk Power Module (`POWER` port) | Pixhawk 2.4.8, NEO-M8N GPS/compass, FlySky receiver | Supplies regulated power plus voltage and current telemetry |
| ESC Signal Leads | Pixhawk `MAIN OUT 1-4` | Signal + Ground only | 4x 30 A SimonK ESCs | Red 5 V BEC pins removed from all four ESC signal connectors to prevent parallel BEC contention |
| Companion Computer Rail | Dedicated 800 mAh LiPo | 5 V Buck Converter (BEC) | Raspberry Pi 3B+ and CSI Camera | Replaced a heavy 10,000 mAh power bank to protect climb thrust margin |

## 2. Hardware Connections & Avionics

| From | To | Interface / Port | Purpose |
|---|---|---|---|
| Raspberry Pi 3B+ UART (`/dev/serial0`) | Pixhawk 2.4.8 `TELEM 1` | Serial UART, MAVLink2 (`57600` baud) | Companion-to-autopilot telemetry and commands (`TELEM 1` selected over `TELEM 2`) |
| Raspberry Pi CSI Port | Camera Module | MIPI CSI ribbon | Frame capture for onboard ONNX Runtime fire inference |
| Pan-Tilt & Release Servos | PWM & servo power rails | PWM signals | Camera scan and fire-suppressant payload release |
| u-blox NEO-M8N Module | Pixhawk `GPS` + `I2C` | GNSS UART + external compass I2C | Mast-mounted away from power wiring for heading/position stability |
| FlySky Receiver | Pixhawk `RCIN` | 2.4 GHz RC link | Pilot takeover, discrete mode switches, and emergency motor stop |
| Power Module | Pixhawk `POWER` | DF13 power connector | Flight controller feed and battery sensing |

> **ArduPilot Reference:** See `docs/images/ardupilot_config.png` (replace or adjust filename to match the exact screenshot you place in `docs/images/`).

## 3. Companion OS & Tooling Shift (1 GB RAM Constraints)

* **Stock Raspberry Pi OS -> Raspberry Pi OS Lite:** Running a full desktop environment alongside the inference runtime exceeded the Raspberry Pi 3B+'s 1 GB RAM headroom. We re-flashed **Raspberry Pi OS Lite** and rebuilt the environment from scratch.
* **Dropping VS Code on the Pi:** VS Code's background indexing and RAM overhead caused severe lag on the board.
* **PuTTY + WinSCP Workflow:** Moved terminal/SSH work to **PuTTY** and file/model transfers to **WinSCP** so CPU and memory stayed focused on inference and MAVLink comms.
