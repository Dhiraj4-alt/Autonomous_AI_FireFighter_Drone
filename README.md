# Building an Autonomous Watchtower Drone That Spots Fires and Drops Extinguishers

[![Platform](https://img.shields.io/badge/Airframe-F450%20Quadcopter-blue)](#what-we-actually-built)
[![Flight Controller](https://img.shields.io/badge/Flight%20Controller-Pixhawk%202.4.8%20%7C%20ArduPilot-orange)](#what-we-actually-built)
[![Edge AI](https://img.shields.io/badge/Edge%20AI-Raspberry%20Pi%203B%2B%20%7C%20YOLOv8n%20ONNX-green)](#teaching-a-tiny-computer-to-spot-fire)
[![Award](https://img.shields.io/badge/Innovex--2026-3rd%20Place-gold)](#the-team)

> **Note: This repository focuses on hardware architecture, integration, and field-testing documentation rather than raw flight or inference source code. It documents how we designed, debugged, and flight-tested an autonomous AI-guided firefighting quadcopter from scratch.**

---

## Why We Built This: The Problem With "Patrol" Drones

When most people picture a firefighting drone, they imagine a quadcopter flying back and forth over a forest looking for smoke. That sounds great on paper—until you look at real battery physics. A typical multirotor drone only stays in the air for 15 to 30 minutes (or an hour or two for expensive industrial rigs). Once the battery dies, nobody is watching the forest.

We asked a simple question: **Why waste battery flying around when there's no fire yet?**

Instead of a patrol drone, we decided to build an **autonomous watchtower drone**:
1. **Wait, don't fly:** The drone sits in low-power standby on an elevated watchtower platform with a clear 360° view above surrounding trees.
2. **Scan continuously:** A motorized pan-tilt camera sweeps the horizon in a full circle while an onboard computer watches the live feed for flames—with **no internet or ground-station laptop needed** to make decisions.
3. **Launch and respond:** The moment it spots a fire with high confidence, it takes off, navigates toward the fire using GPS, and drops a fire-suppressant ball directly onto the flames before a small brush fire can turn into a disaster.

*(In this prototype, our elevated stand represents the watchtower vantage point; automated solar/contact charging on the tower is the natural next step.)*

![The UAV resting on its elevated watchtower stand](docs/images/uav_on_platform.jpg)

---

## How the System Works (Even If You've Never Touched Drone Hardware)

If you've never built a drone before, it helps to think of our aircraft as having **two separate brains** that talk to each other over a wire:

* **The Reflex Brain (`Pixhawk 2.4.8` Flight Controller):** Keeps the drone balanced in mid-air. It reads gyroscopes, accelerometers, a barometer, and a GPS/compass hundreds of times a second to adjust all four motor speeds so the drone doesn't flip over in the wind. It is great at flying, but it cannot run an AI vision model.
* **The Thinking Brain (`Raspberry Pi 3B+` Companion Computer):** A credit-card-sized Linux computer mounted on top of the drone. It controls the pan-tilt camera, runs our AI fire-detection model on every video frame, and sends simple navigation commands (`"fly here"`, `"drop payload"`) to the Pixhawk over a serial cable (`MAVLink`).

![System Block Diagram](docs/images/block_diagram.png)

---

## What We Actually Built (Hardware Overview)

We assembled everything onto an **F450 quadcopter frame** with four brushless motors and a custom underslung mechanical claw that drops a fire-suppressant ball when triggered by a servo motor.

| Subsystem | Part Used | Why It's There (In Plain English) |
|---|---|---|
| **Frame & Motors** | F450 Frame + 4× A2212 Brushless Motors + 4× 30 A SimonK ESCs | The body and muscle of the drone; ESCs (Electronic Speed Controllers) translate flight controller signals into three-phase motor power |
| **Flight Controller** | Pixhawk 2.4.8 (running ArduPilot) | The stabilizer and autopilot that keeps the quadcopter level and follows GPS coordinates |
| **GPS & Compass** | u-blox NEO-M8N (on a raised mast) | Tells the drone where it is in the sky and which way is North, lifted away from noisy motor wires |
| **Onboard AI Computer** | Raspberry Pi 3B+ (1 GB RAM) | Runs Python, OpenCV, and our exported ONNX fire detector completely offline |
| **360° Scanning Eye** | 5 MP Pi Camera + 2-Axis Pan-Tilt Servos | Lets the drone look around in a full circle without spinning the whole aircraft |
| **Fire Extinguisher Drop** | TowerPro MG995 Servo Release Claw | Mounted right under the center of gravity so dropping the fire-suppressant ball doesn't unbalance the drone |
| **Main Battery** | 3S LiPo (11.1 V, **70C burst**) + Power Distribution Board | High-discharge battery capable of feeding sudden current spikes to all four motors at once |
| **Pi Dedicated Power** | **800 mAh LiPo** + 5 V Buck Converter | Keeps the Raspberry Pi powered cleanly without dragging down the main flight battery or adding heavy weight |
| **Pilot Safety Link** | FlySky FS-i6 2.4 GHz Transmitter | Lets a human pilot override the AI instantly—including an emergency motor-kill switch |

| Assembled Drone (Top & Side) | Flight Test & Payload Drop | Live Edge AI & Mission Planner |
|---|---|---|
| ![Prototype Top](docs/images/prototype_top.jpg) | ![Flight Test](docs/images/flight_test_1.jpg) | ![Live View](docs/images/live_view.png) |
| ![Prototype Side](docs/images/prototype_side.jpg) | ![Payload Release](docs/images/payload_release.jpg) | ![Mission Planner](docs/images/mission_planner.png) |

If you want exact pinouts, baud rates, switch channels, and power rail details, check out **[`docs/hardware.md`](docs/hardware.md)**.

---

## Teaching a Tiny Computer to Spot Fire

You can't easily run a heavy neural network on a 1 GB Raspberry Pi 3B+ without a GPU, so we needed a fast, lightweight detector. We chose **YOLOv8n (Nano)** and exported it to **ONNX Runtime** for fast CPU inference.

More importantly, **we didn't download a generic fire dataset from the internet.** In September 2026, we ran two controlled outdoor burns of dry twigs and wood on bare ground (with extinguishers on standby) and photographed the flames from different distances, angles, and lighting conditions. We also added "trick" background photos—orange objects, streetlights, sky, and trees—so the drone wouldn't panic and drop an extinguisher on a bright orange t-shirt or sunset.

* **First attempt (`mAP@0.5 ≈ 0.33`):** We tried detecting both `fire` and `smoke` with multiple overlapping boxes per flame. The smoke labels were messy and confused the model.
* **Final model (`mAP@0.5 = 0.66`):** We removed the noisy smoke class, drew one clean bounding box per fire, added 51 hard-negative background images, and trained for 50 epochs on an RTX 3050 laptop GPU.

| Metric | Result | What It Means in Practice |
|---|---|---|
| **Precision** | **0.68** (1.00 at conf ≥ 0.945) | High-confidence detections on the validation set had zero false alarms |
| **Recall** | **0.60** | Catches clear fires reliably across 80 unseen test images (156 fire instances) |
| **Best Confidence Threshold** | **0.43** (Peak F1 = 0.63) | Sweet spot between catching early flames and ignoring orange background clutter |
| **mAP@0.5** | **0.66** | Doubled from our first iteration (`0.33 → 0.66`) |

| Precision-Recall & F1 Curves | 16-Image Fire Detection Batch | Controlled Burn Sample |
| :---: | :---: | :---: |
| ![Precision-Recall and F1 Curves](docs/images/detection_metrics.png) | ![16-Image Fire Detection Batch](docs/images/fire_batch_16.jpeg) | ![Controlled Burn Sample](docs/images/controlled_burn.jpg) |

---

## Things That Broke (And What Hardware Actually Taught Us)

Textbooks make drone integration look like plugging five wires together. In reality, we spent months breaking things on the ground and figuring out why. A few of our favorite hard-earned lessons:

* **We accidentally wired four 5 V power supplies into the same rail:** Our 30 A SimonK ESCs each had a built-in 5 V regulator sending power *back* through their signal wires, while the Pixhawk was already powered by its own Power Module. We physically pulled the red 5 V pins out of all four ESC connectors so only signal and ground reached the flight controller.
* **Two ruined batteries and a C-rating lesson:** Early on, charging our 3S LiPo packs with a cheap non-balancing charger caused the three internal cells to drift—one cell drained to 0 V while the other two hit ~4.1 V, killing two batteries. After switching to an iMAX balance charger, we tried a cheaper **30C** battery that simply couldn't supply enough burst current to lift the drone with payload. Going back to a **70C burst** battery solved the climb sag immediately.
* **The 10,000 mAh power bank mistake:** We initially strapped a 10,000 mAh power bank onto the frame to power the Raspberry Pi. The drone could barely climb. Swapping it for a tiny **800 mAh LiPo + 5 V buck converter** cut dead weight and gave us our thrust margin back.
* **Flying 45° sideways (`+` vs. `X` frame):** We accidentally configured the Pixhawk for a `+` (Plus) quadcopter instead of an `X` frame. Every time we pushed forward on the stick, the drone flew 45° diagonally toward one arm instead of straight ahead.
* **Spinning like a top on takeoff:** Early test flights ended with the drone spinning wildly on the ground or blowing massive air downward without lifting—all because two motors were spinning the wrong way and propellers were paired to the wrong arms.
* **Why a ₹200 anti-vibration mount and a GPS compass matter:** For the first two months, we mounted the Pixhawk on a plain piece of sponge without the GPS puck attached. Vibration noise and the missing external compass made stabilization a nightmare until we installed a proper damping mount and raised the NEO-M8N GPS/compass on a mast.
* **Adding a "Kill Motors Now" switch:** ArduPilot's default Return-to-Launch failsafe tries to climb to 15 meters first. If a battery is already dying, climbing 15 meters guarantees a mid-air power loss. We moved flight modes off a finicky rotary knob onto physical A/B/C/D switches and wired a dedicated emergency motor-kill switch.

Want the full chronological breakdown? Read **[`docs/field-notes.md`](docs/field-notes.md)**—it's our living hardware troubleshooting log.

---
## Proof Videos (External Links)

Click on below links to watch the recorded process of demonstration 

- **Video 1 (Bench / Terminal / Detection Proof):** [Watch on YouTube](https://youtu.be/XP8k_sLQmmc)
- **Video 2 (Field / Flight / Integration Proof):** [Watch on YouTube](https://youtu.be/ukBRpGLWUnY)
---

## Explore the Technical Docs

* **[`docs/hardware.md`](docs/hardware.md)** — Exact electrical wiring table, power rail isolation, UART MAVLink settings, FlySky switch setup, and ArduPilot EKF3/failsafe notes.
* **[`docs/field-notes.md`](docs/field-notes.md)** — Detailed entry-by-entry log of every hardware failure, parameter reset, and bench fix we encountered.
> **Status:** Completed and flight-tested prototype. In the field demo video below, the full mission loop—fire detection, autonomous takeoff, GPS navigation, and payload release—runs onboard without pilot stick input (the FlySky transmitter is strictly on standby as a safety override).
---

## The Team

Built in the **Department of Electronics and Communication Engineering, Rajarajeswari College of Engineering (VTU)**, Bengaluru (2026–2027), under the guidance of **Dr. Sunitha R** (Associate Professor, Dept. of ECE):
* **Dhiraj Sharma M S** (`1RR23EC031`)
* **Abdul Azeem** (`1RR23EC002`)
* **Charan R A** (`1RR23EC016`)
* **Harsha M** (`1RR23EC040`)

*Won 3rd Place at **Innovex-2026** College-Level Project Exhibition (November 2026).*
