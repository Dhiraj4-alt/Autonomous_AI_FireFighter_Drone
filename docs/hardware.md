# Hardware Architecture, Wiring & Avionics Configuration

Final verified hardware configuration of the F450 autonomous fire-detection and suppression UAV prototype.

## Power Distribution & Rail Isolation

| Power Domain | Source | Regulation / Distribution | Loads Powered | Engineering Notes |
|---|---|---|---|---|
| Propulsion Bus | 3S LiPo (11.1 V nominal, 70C burst) | Power Distribution Board (PDB) | 4x 30 A SimonK ESCs -> 4x A2212 BLDC motors | Upgraded from 30C to 70C burst pack; balance-charged with an iMAX charger |
| Flight Controller Rail | 3S LiPo (via PDB) | Pixhawk Power Module (`POWER` port) | Pixhawk 2.4.8, NEO-M8N GPS/compass, FlySky receiver | Supplies regulated power plus voltage and current telemetry to ArduPilot |
| ESC Signal Leads | Pixhawk `MAIN OUT 1-4` | Signal + Ground only | 4x 30 A SimonK ESCs | Red 5 V BEC power pins removed from all four ESC signal connectors to prevent parallel BEC contention |
| Companion Computer Rail | Dedicated 800 mAh LiPo | 5 V Buck Converter (BEC), set near 5.1 V | Raspberry Pi 3B+ and 5 MP CSI Camera | Replaced a heavy 10,000 mAh power bank to recover climb thrust margin |

## Subsystem Connections

| From | To | Interface / Port | Purpose |
|---|---|---|---|
| Raspberry Pi 3B+ UART (`/dev/serial0`) | Pixhawk 2.4.8 `TELEM 1` | Serial UART, MAVLink2 (`57600` baud) | Companion-to-autopilot commands and telemetry (`TELEM 1` selected over `TELEM 2`) |
| Raspberry Pi CSI Port | 5 MP Camera Module | 15-pin MIPI CSI ribbon | Live frame capture for onboard ONNX Runtime fire detection |
| Pan-Tilt & Release Servos | PWM & servo power rails | PWM signals (2-axis camera pan/tilt + MG995 payload release) | 360-degree camera scan and fire-suppressant ball release |
| u-blox NEO-M8N Module | Pixhawk `GPS` + `I2C` | GNSS UART + external compass I2C | Mast-mounted away from power wiring for position and heading stability |
| FlySky Receiver | Pixhawk `RCIN` | 2.4 GHz RC link | Pilot takeover, discrete flight modes, and emergency motor stop |
| Power Module | Pixhawk `POWER` | DF13 power connector | Flight controller supply and battery voltage/current sensing |

## Flight Controller, Radio & Failsafe Setup

* **Frame Geometry:** Quadcopter `X` frame (reconfigured from an initial `+` Plus layout after 45-degree diagonal forward motion).
* **Vibration & Compass:** Mounted Pixhawk on an anti-vibration mount (replacing a plain sponge) and added the mast-mounted NEO-M8N GPS/compass.
* **Serial Telemetry:** Configured `TELEM 1` for MAVLink2 at `57600` baud.
* **Parameter & Log Maintenance:** Adjusted restrictive EKF3/compass/GPS pre-arm checks in Mission Planner for small-UAV field testing, cleared full microSD flight logs, and performed a full parameter reset when re-baselining.
* **RC & Motor Kill:** Moved flight mode selection off a rotary knob onto discrete A/B/C/D switches and added a dedicated motor emergency-stop switch to avoid climbing into a low-battery brownout during default RTL.
