# FollowTune electronics and perfboard parts

This is the circuit parts inventory for the robot and the RipStik beacon. The complete, priced bill of materials is [BOM.csv](../BOM.csv). Prices below are the listed unit prices in USD used on the Half Life project page; supplier prices were checked in INR and converted at approximately ₹93/USD.

| Part | Qty | Unit (USD) | Purpose | Exact product |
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
| L9110S dual DC motor driver board | 1 | $0.62 | Two drive motor channels | [Robocraze](https://robocraze.com/products/l9110s-h-bridge-stepper-motor-dual-dc-driver-controller-module-for-arduino) |
| 38kHz infrared receiver module 1838 | 3 | $0.31 | Three tracking receiver positions on robot | [Robu](https://robu.in/product/infrared-receiver-module-arduino/) |
| 5V red laser module | 1 | $0.45 | Ripstik center-lock beam | [Robocraze](https://robocraze.com/products/laser-module) |
| TowerPro SG90 9g servo | 1 | $1.02 | Pans ultrasonic sensor | [Robocraze](https://robocraze.com/products/sg90-micro-servo-motor) |
| HC-SR04 ultrasonic distance sensor | 1 | $0.74 | Obstacle sensing | [Robocraze](https://robocraze.com/products/hc-sr-04-ultrasonic-sensor) |
| Vero board 3x4 inch perfboard | 1 | $0.30 | Beacon circuit prototyping | [Robocraze](https://robocraze.com/products/vero-board-3-x4) |
| 220 ohm 1/4W resistors pack of 10 | 1 | $0.06 | Three current-limiting resistors for IR LEDs; ten in purchased pack | [Rytronics](https://www.rytronics.in/product/220-ohm-resistor-1-4-watt-pack-of-10pcs/) |

## Wiring and board status

The circuit is planned on the listed 3 × 4 inch perfboard; there is no custom fabricated PCB design. The existing [no.circ](no.circ) is an empty placeholder, **not an electrical schematic**. See [pinouts.md](../pinouts.md) for the earlier wiring plan. It must be reconciled with the firmware before assembly: that plan names an L9110S driver, while [finalfirmware.ino](../Production/finalfirmware.ino) uses six L298N-style motor-control pins. The 12 V motor battery also needs a suitable regulated 5 V supply for 5 V electronics; a regulator and its wiring are not yet specified in this BOM. Do not connect the 12 V pack directly to 5 V modules.
