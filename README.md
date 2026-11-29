# FollowTune
### By Ridith Shetty

FollowTune is a custom robot car that actively tracks your moving Ripstik using dual IR sensors, a laser center-lock, and sweeping obstacle avoidance. It doubles as a kinetic motion synth that turns your carving sways into live audio when Bluetooth is disconnected. You can also stream music directly using Bluetooth.
![Alt text](images/followtune.png)
---

## Overview

FollowTune is an autonomous mobile tracking platform designed to follow a rider on a Ripstik or caster board. By pairing an active transmitter mounted underneath the board with a differential-drive robot car behind it, the system maintains target tracking through a combination of infrared beaconing, optical laser alignment, and dynamic steering calculations. When active tracking is paused or Bluetooth audio is disconnected, the car converts your physical carving sways directly into synthesized audio output through an onboard speaker.

---

## Core Features

* **Active IR Tracking:** The robot uses multiple infrared receivers to read modulated signals emitted from the transmitter beacon. It compares signal strength across sensors to calculate real-time steering corrections.
* **Laser Center-Lock Alignment:** A focused laser module on the board targets a light-dependent sensor on the car. Detecting the laser beam confirms dead-center alignment, allowing the bot to boost forward speed along straight paths.
* **Sweeping Obstacle Avoidance:** An ultrasonic distance sensor mounted on a micro servo continuously sweeps left and right to monitor the path ahead. If an obstacle comes within range, the robot pauses tracking, executes an evasion routine, and scans for a clear alternative route.
* **Kinetic Motion Synthesizer (Theremin Mode):** When Bluetooth is disconnected, the robot translates physical carving angles into real-time audio frequencies. Swerving left or right alters the tone pitch, while laser contact triggers higher frequency accents.
* **Bluetooth Audio Playback:** Pairs with mobile devices to stream music or sound effects directly through an integrated audio amplifier and speaker setup during standard operation.

---

## System Mechanism & Architecture

### 1. Transmitter Beacon (Ripstik Side)
* **Power Source:** Powered by a compact rechargeable battery pack mounted under the board.
* **Signal Modulation:** Uses a timer circuit to pulse infrared LEDs, preventing ambient room light or outdoor sunlight from interfering with tracking.
* **Optical Beacon & Laser Assembly:** Fires three infrared emitters in a wide fan pattern to cover carving angles, alongside an active centered laser beam module pointing straight back at the robot to establish lock-on tracking.

### 2. Receiver & Drivetrain (Robot Side)
* **Perception Array:** Features left, center, and right infrared receivers alongside a center-mounted light sensor to detect both broad signals and narrow laser hits.
* **Safety Processing:** A micro servo pans the ultrasonic sensor across left, forward, and right angles to evaluate spatial clearance before moving forward.
* **Proportional Steering Control:** Uses differential motor speed mapping to slow down inner wheels and accelerate outer wheels, creating smooth carving maneuvers that match the motion of the Ripstik.
* **Audio System:** Features an onboard amplifier board connected to a mini speaker driver for both synth tone generation and Bluetooth streaming.
![FollowTune wiring schematic (design draft)](pcb/schematic.svg)
---

## Operational Modes

| Mode | Trigger Condition | Robot Action | Audio Behavior |
| :--- | :--- | :--- | :--- |
| **Active Tracking** | Bluetooth Connected + Path Clear | Calculates directional error and follows Ripstik using proportional motor control | Streams wireless Bluetooth audio |
| **Kinetic Synth** | Bluetooth Disconnected + Path Clear | Tracks Ripstik movements while calculating sway differentials | Converts carving angles into dynamic synth frequencies |
| **Obstacle Evasion** | Ultrasonic Sensor Clearance Warning | Halts forward motion, backs up, and scans left/right for open paths | Emits a short hazard warning tone |


## Design files and wiring

- [Editable Onshape CAD model](https://cad.onshape.com/documents/92516f863198c0a8dbf18a76/w/024fea320) (the STEP is an export).
- [PCB and electronics parts inventory](pcb/README.md), [pinout plan](pcb/pinouts.md), and [wiring schematic image](pcb/schematic.svg). The SVG is an editable diagram.
- This is a design draft. The existing no.circ is a blank placeholder, and the 555 timing network, audio input path, and power wiring need validation before assembly. The LM2596 must be adjusted and measured at 5 V before connecting modules.

## Bill of materials

Prices are the USD amounts on the Half Life project page (supplier listings in INR converted at about ₹93 per USD). The chassis kit already includes two motors. See [BOM.csv](BOM.csv) for the platform list.

| Part | Qty | Unit price (USD) | Purpose | Buy link |
| --- | ---: | ---: | --- | --- |
| NeuroFLY 12V 1200mAh Li-ion pack with BMS | 1 | $3.98 | Robot motor and controller power | [Robocraze](https://robocraze.com/products/neurofly-12v-1200mah-3s1p-18650-rechargeable-li-ion-battery-pack-with-bms) |
| PATOYS 4.8V 1000mAh Ni-Cd 4-cell pack | 1 | $3.75 | Ripstik beacon power; listing was sold out when checked | [PATOYS](https://www.patoys.in/products/patoys-1000mah-4-8v-battery-4-cell-pack-cl-ni-cd-aa) |
| 2WD acrylic smart robot car chassis kit with motors and wheels | 1 | $3.06 | Chassis and two drive motors; no separate motor charge | [Robocraze](https://robocraze.com/products/2wd-two-wheel-drive-diy-kit-a-smart-robot-car-with-chassis) |
| LM393 LDR light sensor module with AO and DO | 1 | $0.34 | Laser center-lock sensing | [Robocraze](https://robocraze.com/products/lm393-photosensitive-ldr-light-dependent-control-sensor-module) |
| 5mm IR emitter and receiver pair | 3 | $0.16 | Three 940nm emitter positions on beacon; receiver halves are unused spares | [Robocraze](https://robocraze.com/products/5mm-ir-transmitter-receiver-pair) |
| Arduino Nano R3 ATmega328P CH340 | 1 | $2.40 | Robot controller | [Robocraze](https://robocraze.com/products/nano-development-board-compatible-with-arduino) |
| NE555 timer IC DIP-8 | 1 | $0.11 | Beacon oscillator | [Robocraze](https://robocraze.com/products/555-timer-ic) |
| 1.5 inch 4 ohm 3W speaker | 1 | $0.96 | Robot audio output | [MaDDy Electronics](https://maddyelectronics.com/product/1-5-inch-4-ohm-3w-neodymium-magnetic-speaker-woofer/) |
| 5V stereo Bluetooth speaker amplifier module | 1 | $1.06 | Bluetooth audio receiver and speaker amplifier | [MaDDy Electronics](https://maddyelectronics.com/product/5v-dual-digital-bluetooth-speaker-module-stereo-audio-amplifier-board/) |
| L298N 2A dual motor driver module | 1 | $1.41 | Two drive motor channels; ENA D5, IN1 D6, IN2 D7, IN3 D8, IN4 D9, ENB D10 in finalfirmware.ino | [Robu](https://robu.in/product/l298-based-motor-driver-module-2a/) |
| 38kHz infrared receiver module 1838 | 3 | $0.31 | Three tracking receiver positions on robot | [Robu](https://robu.in/product/infrared-receiver-module-arduino/) |
| 5V red laser module | 1 | $0.45 | Ripstik center-lock beam | [Robocraze](https://robocraze.com/products/laser-module) |
| TowerPro SG90 9g servo | 1 | $1.02 | Pans ultrasonic sensor | [Robocraze](https://robocraze.com/products/sg90-micro-servo-motor) |
| HC-SR04 ultrasonic distance sensor | 1 | $0.74 | Obstacle sensing | [Robocraze](https://robocraze.com/products/hc-sr-04-ultrasonic-sensor) |
| Vero board 3x4 inch perfboard | 1 | $0.30 | Beacon circuit prototyping | [Robocraze](https://robocraze.com/products/vero-board-3-x4) |
| 220 ohm 1/4W resistors pack of 10 | 1 | $0.06 | Three current-limiting resistors for IR LEDs; ten in purchased pack | [Rytronics](https://www.rytronics.in/product/220-ohm-resistor-1-4-watt-pack-of-10pcs/) |
| LM2596 adjustable DC-DC buck converter module | 1 | $0.65 | Regulated 5 V from robot 12 V pack; set and measure output first | [Robocraze](https://robocraze.com/products/lm2596-dc-dc-buck-module) |
