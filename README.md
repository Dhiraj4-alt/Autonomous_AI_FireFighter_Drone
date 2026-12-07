<h1 align="center">🔥 AI-Based Autonomous UAV for Early Fire Detection and Response</h1>

<p align="center">
  <em>A drone that waits on a "watchtower", spots fire with AI running on the drone itself, and acts on it.<br>
  No pilot near the fire. No ground computer in the loop.</em>
</p>

<p align="center">
  <img alt="Python" src="https://img.shields.io/badge/Python-3-3776AB?logo=python&logoColor=white">
  <img alt="Raspberry Pi" src="https://img.shields.io/badge/Raspberry%20Pi-3B%2B-C51A4A?logo=raspberrypi&logoColor=white">
  <img alt="ArduPilot" src="https://img.shields.io/badge/ArduPilot-ArduCopter-1E90FF">
  <img alt="ONNX Runtime" src="https://img.shields.io/badge/ONNX%20Runtime-edge%20inference-005CED">
  <img alt="Status" src="https://img.shields.io/badge/status-flight--tested%20prototype-orange">
  <img alt="License" src="https://img.shields.io/badge/license-MIT-green">
</p>

<table align="center">
  <tr>
    <td align="center"><img src="docs/images/uav_on_platform.jpg" height="300" alt="The UAV resting on the elevated platform"><br><sub>The UAV on its elevated "watchtower" platform</sub></td>
    <td align="center"><img src="docs/images/live_view.png" height="300" alt="Live view: scanning, then fire detected"><br><sub>Live view: <b>scanning</b> at a total angle of 90°, then <b>fire detected</b></sub></td>
  </tr>
</table>

---

## At a glance

| 0.66 | 0.68 | 0.60 | 11.7 MB | about 37 min |
|:---:|:---:|:---:|:---:|:---:|
| mAP@0.5 | Precision | Recall | ONNX model size | Training time on a laptop GPU |

*Validation set of 80 images with 156 labelled fires. See [Results](#results) for what these numbers do and don't mean.*

**Exhibited at INNOVEX-2026**, the college-level project exhibition at Rajarajeswari College of Engineering, 3 November 2026.

## Contents

[The problem](#the-problem) · [The idea](#the-idea) · [How it works](#how-it-works) · [Hardware](#hardware) · [Software](#software) · [The AI model](#the-ai-model) · [Results](#results) · [Field testing](#field-testing) · [Run it yourself](#run-it-yourself) · [Repository layout](#repository-layout) · [Lessons learned](#lessons-learned) · [Safety](#safety) · [Roadmap](#roadmap) · [Limitations](#limitations) · [Related work](#related-work) · [Team](#team) · [Citation](#citation)

---

## The problem

A forest fire is easiest to stop in its first minutes, but it is usually noticed late. Today's tools each leave a gap:

* **Watchtowers and patrols** have blind spots, tired observers and slow response.
* **Sensor drones** often need a pilot to fly near the fire.
* **Patrol drones** stop watching when the battery runs out, after one or two hours.
* **Detection-only systems** raise an alarm but leave the suppression to people.

## The idea

Put the whole *sense, decide, act* chain on one small, low-cost drone:

1. The UAV **rests on an elevated platform that emulates a forest watchtower**, which gives its camera a wide view.
2. A **Raspberry Pi flies with the drone** as a *companion computer* and runs a CNN-based YOLO fire detector on the live camera feed.
3. When it sees fire, it commands the **Pixhawk flight controller** (ArduPilot) over MAVLink and triggers a **servo-operated payload release**.

Because the detector runs on the drone, the decision does not depend on a radio link to a ground computer.

## How it works

```mermaid
flowchart LR
    subgraph UAV["Onboard the UAV"]
        CAM["Pi camera<br/>on stacked pan servos"] --> PI["Raspberry Pi 3B+<br/>ONNX Runtime + YOLO model"]
        PI -->|"MAVLink over UART"| FC["Pixhawk 2.4.8<br/>ArduPilot"]
        GPS["NEO-M8N GPS"] --> FC
        FC --> ESC["4 x 30 A ESC"] --> MOT["4 x BLDC motors"]
        PI -->|"PWM"| SRV["Pan servos<br/>and payload servo"]
    end
    RC["FlySky transmitter<br/>manual override"] -.-> FC
```

The mission logic is a small state machine:

```mermaid
stateDiagram-v2
    [*] --> Standby
    Standby --> Scan: mission start
    Scan --> Scan: next 45 degree step
    Scan --> Detect: fire above threshold
    Detect --> Scan: not confirmed
    Detect --> Respond: confirmed
    Respond --> Release: at fire location
    Release --> Return: payload dropped
    Return --> [*]
```

**Grid-based scanning.** Two stacked pan servos (a base servo and a top servo) add up to a **total scan angle from 0° to 360°**, in 45° steps. The camera looks at each step in turn, so no direction is skipped or repeated, and scanning stops as soon as a fire is confirmed.

**Live view.** The Raspberry Pi serves a small web page (Flask, port 5000) that shows the camera feed with the current status, for example `SCANNING cycle 1 total angle 90 deg`, and `FIRE DETECTED at total angle 90 deg - confidence 0.50` when the detector triggers.

<p align="center">
  <img src="docs/images/block_diagram.png" width="62%" alt="Block diagram">
  <img src="docs/images/flowchart.png" width="30%" alt="Flowchart of the operation">
  <br><sub>Block diagram (input, onboard processing and control, output) and the flowchart of the operation</sub>
</p>

## Hardware

| Part | Role |
|---|---|
| Raspberry Pi 3B+ with 5 MP camera (Picamera2) | Companion computer: detection and mission logic |
| Pixhawk 2.4.8 | Flight controller running ArduPilot (ArduCopter) |
| NEO-M8N GPS | Positioning |
| 4 x A2212 1000KV motors, 4 x 30 A ESCs | Propulsion |
| 3S LiPo battery, high-C-rated | Power for the motors and, through a 5 V buck converter, the Raspberry Pi |
| Two stacked pan servos and a payload-release servo | Camera scan and payload drop |
| FlySky FS-i6 with receiver | Manual control, mode switch and motor emergency stop |
| F450-class frame | Airframe |

<p align="center">
  <img src="docs/images/hardware.jpg" width="70%" alt="Hardware components">
  <br><sub>Components (representative product photos, not our exact units)</sub>
</p>

<p align="center">
  <img src="docs/images/prototype_top.jpg" height="260" alt="Prototype, top view">
  <img src="docs/images/prototype_side.jpg" height="260" alt="Prototype, side view">
  <img src="docs/images/payload_release.jpg" height="260" alt="Payload-release mechanism">
  <br><sub>The assembled prototype (top and side) and the payload-release mechanism</sub>
</p>

Wiring and pin map: [`docs/hardware.md`](docs/hardware.md).

## Software

| Tool | Runs on | Use |
|---|---|---|
| Python 3 and OpenCV | Raspberry Pi, laptop | Frame capture and processing |
| ONNX Runtime | Raspberry Pi | Runs the exported detection model |
| PyTorch (CUDA) and a training library | Laptop | Training and ONNX export |
| pymavlink | Raspberry Pi | MAVLink link to the Pixhawk |
| ArduPilot (ArduCopter) | Pixhawk | Flight control and failsafes |
| Mission Planner | Laptop | Calibration, parameters, telemetry |
| Flask | Raspberry Pi | Live video view on port 5000 |

## The AI model

**Task.** Single-class object detection (`fire`). Images without fire are included as background examples so the model learns what *isn't* fire (sunsets, street lights, orange objects, people).

**Data.** 401 smartphone images from small controlled burns on two days in September 2026: 350 with fire and 51 background. The split is 321 training and 80 validation images, with 769 labelled fires in total. The raw images are not included in this repository.

<p align="center">
  <img src="docs/images/fire_sample.jpg" height="230" alt="A fire image from the dataset">
  <img src="docs/images/annotated_detection.jpg" height="230" alt="A detected fire with its confidence">
  <br><sub>A dataset image and a detection with its confidence score</sub>
</p>

**Labels.** Boxes were first generated by an earlier detector, then merged to one box per fire and checked by eye. The validation labels were verified manually.

**Training.** 50 epochs at 640 x 640, batch size 16, from pre-trained weights, about 37 minutes on an RTX 3050 laptop GPU. The best weights are exported to ONNX (input `1x3x640x640`, output `1x5x8400`).

**What changed between versions**

| Version | Data | Classes | mAP@0.5 (fire) |
|---|---|---|:---:|
| First model | Several overlapping boxes per fire, no background images | Fire and smoke | about 0.33 |
| **Final model** | One box per fire, 51 background images | Fire only | **0.66** |

*The two runs used different data splits, so read this as a trend and not an exact comparison.*

## Results

| Model | Precision | Recall | F1 (peak) | mAP@0.5 | mAP@0.5:0.95 |
|---|:---:|:---:|:---:|:---:|:---:|
| YOLOv8n, fire only | 0.68 | 0.60 | 0.63 at confidence 0.43 | 0.66 | 0.41 |

<p align="center">
  <img src="training/results/pr_curve.png" width="32%" alt="Precision-recall curve">
  <img src="training/results/f1_curve.png" width="32%" alt="F1-confidence curve">
  <img src="training/results/confusion_matrix.png" width="32%" alt="Confusion matrix">
</p>
<p align="center">
  <img src="training/results/training_curves.png" width="40%" alt="Training and validation curves">
  <img src="training/results/epoch_metrics.png" width="40%" alt="Precision, recall and mAP over the epochs">
</p>
<p align="center">
  <img src="training/results/sample_detections.jpg" width="75%" alt="Sample detections on validation images">
  <br><sub>Detections on validation images, with confidence scores</sub>
</p>

**How to read these numbers**

* **The threshold matters.** The F1 curve peaks at a confidence of **0.43**, which is the operating point. At the default threshold of 0.25 the model finds 117 of the 156 fires (75 %) but also raises 144 false detections. At confidence 0.945 precision reaches 1.00, so very confident detections were all correct.
* **Large, clear flames score about 0.8 to 1.0.** Small, distant or smoky fires score about 0.3 to 0.5, and some are missed. That is where recall is lost.
* **The dataset is small.** The validation set has only 80 images from one site, so treat the metrics as indicative and not conclusive.
* **Speed.** 2.3 ms per image on the laptop GPU. <!-- TODO: add the measured frame rate on the Raspberry Pi here. -->

## Field testing

<p align="center">
  <img src="docs/images/flight_test_1.jpg" height="260" alt="Flight test">
  <img src="docs/images/flight_test_2.jpg" height="260" alt="Flight with the payload mounted">
  <img src="docs/images/mission_planner.png" height="260" alt="Mission Planner telemetry during a flight">
  <br><sub>Flight tests, a flight with the payload mounted, and the Mission Planner telemetry view</sub>
</p>

* The prototype was **flight-tested with GPS positioning**, with Mission Planner used to monitor the flight.
* A **final flight with the payload mounted** was carried out.
* The **payload-release mechanism** was tested by commanding the servo and observing the fall of the ball.
* The sub-systems were first tested one at a time, then joined in order: flight controller, MAVLink link, camera, detector, pan servos, release servo. The pilot kept the transmitter in hand throughout.

<!-- TODO: add a small table of flights here: date, battery, payload weight, flight time, outcome. -->

## Run it yourself

### 1. Train (laptop with an NVIDIA GPU)

```powershell
python -m venv venv
.\venv\Scripts\activate
pip install -r requirements-train.txt     # install the CUDA build of PyTorch first for GPU training
python training/train.py                  # trains and exports best.onnx
```

### 2. Check the model on one image (Raspberry Pi)

```bash
python3 -m venv venv && source venv/bin/activate
pip install -r requirements-pi.txt
python pi/test_onnx.py test.jpg           # prints each detection and the inference time
```

### 3. Bench-test the mission without flying

```bash
python pi/final_code.py --no-fly          # scan and detect only; check the flags in your script
```

Then open `http://<raspberry-pi-ip>:5000` in a browser on the same network to see the live view.

### 4. Flight controller

Set the Pixhawk telemetry port wired to the Raspberry Pi to MAVLink2 at 57600 baud (`SERIALx_PROTOCOL = 2`, `SERIALx_BAUD = 57`). Calibrate the sensors and radio in Mission Planner before any flight, and **remove the propellers for all bench tests**.

## Repository layout

```
.
├── README.md
├── LICENSE
├── CITATION.cff
├── requirements-train.txt
├── requirements-pi.txt
├── setup-repo.ps1         one-time helper that copies your files into place (Windows)
├── docs/
│   ├── images/            photos, diagrams, screenshots
│   └── hardware.md        wiring and pin map
├── training/
│   ├── prep_dataset.py    auto-labelling and train/validation split
│   ├── train.py           training and ONNX export
│   ├── data.yaml          dataset configuration
│   └── results/           curves and sample detections
├── models/
│   └── best.onnx          trained fire-detection model
├── pi/
│   ├── final_code.py      mission script
│   ├── detect_pi.py       camera detection loop
│   ├── test_onnx.py       single-image model check
│   └── zero_servos.py     servo zeroing before the camera is mounted
└── flight/
    └── params/            ArduPilot parameter file from Mission Planner
```

## Lessons learned

These cost us time, and they may save yours.

* **Label quality mattered more than model tuning.** Merging to one box per fire, dropping the smoke class and adding background images roughly doubled the mAP for fire.
* **The battery's C rating, not its capacity, decided whether the drone could fly.** A lower-C pack could not hold a stable hover with the added load, and a 75C pack flew with a stable position hold for minutes.
* **Weight is a budget.** A 10,000 mAh power bank for the Raspberry Pi was too heavy. Powering the Pi from the flight battery through a 5 V buck converter solved it.
* **Always keep a hardware override.** A mode switch and a motor emergency-stop switch on the transmitter, configured before the first armed test, are not optional.
* **Choose the detection threshold from the F1 curve** instead of leaving the default.

## Safety

* Propellers off for bench tests. Transmitter in hand for every flight, with a switch that overrides the script.
* Fire tests only with small, supervised fires on bare ground, with extinguishing arrangements ready.
* Fly in an open area, away from people, and check the battery before each flight.

## Roadmap

| Objective | Status |
|---|---|
| Camera-based fire detection with a CNN-based YOLO model | Done: mAP@0.5 of 0.66 |
| Elevated watchtower-style platform with grid-based scanning | Done |
| Raspberry Pi and Pixhawk integrated over MAVLink | Done |
| GPS-supported flight | Done: flight-tested |
| Pan servos and servo payload release | Done |
| Measure and publish the Raspberry Pi frame rate | Next |
| Larger, more varied dataset and a held-out test site | Next |
| **Automatic charging and docking on the watchtower** | Next: the main goal |
| Smoke detection, thermal camera, obstacle sensing, ground alerts | Later |
| Several towers for larger areas | Later |

## Limitations

* The dataset is small and comes from controlled burns at one site.
* False alarms rise at low confidence thresholds, so the threshold has to be chosen deliberately.
* The elevated platform emulates a watchtower and has no charging facility yet.
* Results are from a prototype in controlled tests, not a real forest.

## Related work

1. N. Jahan et al., "Development of an IoT-based firefighting drone for enhanced safety and efficiency in fire suppression," *Measurement and Control*, vol. 57, no. 10, 2024.
2. M. Mugnai et al., "Towards autonomous firefighting UAVs: Online planners for obstacle avoidance and payload delivery," *J. Intell. Robot. Syst.*, vol. 110, Art. 10, 2024.
3. J. M. D'Souza, A. Bondada, and V. G. Nair, "Design and optimization of drone assisted wildfire fighting system," *J. Robotics and Control*, vol. 6, no. 5, 2025.
4. I. Shamta and B. E. Demir, "Development of a deep learning-based surveillance system for forest fire detection and monitoring using UAV," *PLOS ONE*, vol. 19, no. 3, 2024, doi: 10.1371/journal.pone.0299058.
5. J. Redmon et al., "You only look once: Unified, real-time object detection," *CVPR*, 2016.

## Team

**Abdul Azeem · Charan R A · Dhiraj Sharma M S · Harsha M**
Mentor: Dr. Sunitha R, Department of Electronics and Communication Engineering, Rajarajeswari College of Engineering (VTU), 2026-27.

## Citation

If this project helps your work, please cite it using [`CITATION.cff`](CITATION.cff) (GitHub shows a "Cite this repository" button).

## License

Released under the [MIT License](LICENSE).
