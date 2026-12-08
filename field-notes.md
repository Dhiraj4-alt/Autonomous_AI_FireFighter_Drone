# Engineering Field Notes & Troubleshooting Log

Living record of hardware, power, propulsion, and flight-controller lessons from building and testing the prototype. Add new entries as more test notes come to mind.

## Entry 01 — Removing 5 V BEC Pins From Four 30 A SimonK ESCs
* **Issue:** Each 30 A SimonK ESC carried a 5 V regulator output on its signal lead while the Pixhawk was already powered via its Power Module.
* **Fix:** Removed the red 5 V pins from all four ESC signal connectors so only signal and ground connect to the flight controller rail.

## Entry 02 — 3S LiPo Cell Imbalance & 30C vs. 70C Burst Current
* **Issue:** Using a non-balancing charger caused severe cell imbalance on 3S packs (one cell drained while others reached around 4.1 V, ruining two packs), and a budget 30C replacement pack could not sustain full payload climb without heavy sag.
* **Fix:** Switched to an iMAX balance charger and moved back to a 70C burst 3S pack.

## Entry 03 — Replacing 10,000 mAh Power Bank With 800 mAh LiPo + Buck Converter
* **Issue:** A 10,000 mAh power bank powering the Raspberry Pi added too much weight and hurt climb performance.
* **Fix:** Switched to a compact 800 mAh LiPo with a 5 V buck converter.

## Entry 04 — Running Without GPS/Compass vs. Adding NEO-M8N Mast
* **Issue:** Building and testing for 1-2 months without the GPS module left the Pixhawk without the external compass's heading support and caused stabilization trouble.
* **Fix:** Added the u-blox NEO-M8N GPS/compass on a mast.

## Entry 05 — Sponge Mount vs. Anti-Vibration Mount
* **Issue:** Using only a sponge under the Pixhawk let motor/frame vibrations interfere with stabilization.
* **Fix:** Mounted the Pixhawk on a proper anti-vibration stand.

## Entry 06 — `+` (Plus) vs. `X` Frame Configuration
* **Issue:** The flight controller was initially set to `+` (Plus) frame geometry, causing forward commands to push 45 degrees off-axis relative to the legs.
* **Fix:** Reconfigured the frame setup to `X` mode.

## Entry 07 — Motor Spin Direction & Propeller Pairing
* **Issue:** Mismatched clockwise/counter-clockwise motor directions and propeller ordering caused spinning on takeoff or strong downward air without lifting.
* **Fix:** Corrected motor spin directions and matched CW/CCW propellers properly.

## Entry 08 — `TELEM 1` vs. `TELEM 2` Port Selection
* **Issue:** `TELEM 2` had port/compatibility issues for the Raspberry Pi link.
* **Fix:** Used `TELEM 1` for Raspberry Pi MAVLink communication.

## Entry 09 — Transmitter Mode Switches & Emergency Motor Kill Switch
* **Issue:** Changing flight modes with a rotary knob was unreliable, and default RTL climb behavior (such as climbing toward 15 m) risked losing power on a low battery.
* **Fix:** Assigned modes to A/B/C/D switches and set up a dedicated motor emergency-stop switch.

## Entry 10 — EKF3/Compass Pre-Arm Tuning, SD Log Cleanup & Full Parameter Reset
* **Issue:** Strict EKF3, compass, and satellite pre-arm thresholds blocked arming in test conditions (even around 8 satellites), and Pixhawk SD card logs filled up during manual flight tests.
* **Fix:** Tuned pre-arm/EKF parameters in Mission Planner's full parameter list, cleared full SD card logs, and did a full parameter reset and clean reconfiguration when needed.