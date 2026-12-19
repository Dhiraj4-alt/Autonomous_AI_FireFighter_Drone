# Engineering Field Notes & Troubleshooting Log

Living record of hardware, OS, power, propulsion, and flight-controller lessons from building and testing the prototype.

## Entry 01 — Removing 5 V BEC Pins From Four 30 A SimonK ESCs
* **Issue:** Each 30 A SimonK ESC carried a 5 V regulator output on its signal lead while the Pixhawk was already powered via its Power Module.
* **Fix:** Removed the red 5 V pins from all four ESC signal connectors so only signal and ground connect to the flight controller rail.

## Entry 02 — 3S LiPo Cell Imbalance & 30C vs. 70C Burst Current
* **Issue:** Non-balance charging caused severe cell imbalance on 3S packs, and a 30C replacement pack sagged under payload climb.
* **Fix:** Switched to an iMAX balance charger and returned to a 70C burst 3S pack.

## Entry 03 — Replacing 10,000 mAh Power Bank With 800 mAh LiPo + Buck Converter
* **Issue:** A 10,000 mAh power bank on the Pi added excess weight and hurt climb margin.
* **Fix:** Switched to a compact 800 mAh LiPo with a 5 V buck converter.

## Entry 04 — Re-Flashing to Raspberry Pi OS Lite & Dropping VS Code
* **Issue:** Desktop Raspberry Pi OS + inference plus VS Code background processes saturated the Pi 3B+'s 1 GB RAM and caused lag.
* **Fix:** Reinstalled **Raspberry Pi OS Lite** and standardized on **PuTTY** (SSH/terminal) and **WinSCP** (file transfers).

## Entry 05 — Running Without GPS/Compass vs. Adding NEO-M8N Mast
* **Issue:** Early builds without the external GPS/compass lacked heading support and struggled with stabilization.
* **Fix:** Added the mast-mounted u-blox NEO-M8N GPS/compass.

## Entry 06 — Sponge Mount vs. Anti-Vibration Mount
* **Issue:** A plain sponge under the Pixhawk let frame/motor vibrations leak into stabilization.
* **Fix:** Mounted the Pixhawk on an anti-vibration stand.

## Entry 07 — `+` (Plus) vs. `X` Frame Configuration
* **Issue:** Plus-frame geometry pushed forward commands 45 degrees off-axis relative to the arms.
* **Fix:** Reconfigured to `X` frame geometry.

## Entry 08 — Motor Spin Direction & Propeller Pairing
* **Issue:** Mismatched motor directions and CW/CCW props caused spin or poor lift on takeoff.
* **Fix:** Corrected spin directions and paired CW/CCW propellers.

## Entry 09 — `TELEM 1` vs. `TELEM 2` Port Selection
* **Issue:** `TELEM 2` had link/compatibility issues for the Pi connection.
* **Fix:** Used `TELEM 1` for MAVLink communication.

## Entry 10 — Transmitter Mode Switches, Emergency Kill & Log/Param Reset
* **Issue:** Rotary mode switching was unreliable, default RTL climb risked low-battery brownouts, and tight pre-arm checks/full SD logs blocked testing.
* **Fix:** Mapped modes to A/B/C/D switches, added a dedicated emergency motor kill switch, cleared SD logs, and reset/re-baselined parameters when needed.

## Proof Videos (External Links)
* **Video 1 (Bench / Terminal / Detection Proof):** `<paste Drive/YouTube/Release link>`
* **Video 2 (Field / Flight / Integration Proof):** `<paste Drive/YouTube/Release link>`
