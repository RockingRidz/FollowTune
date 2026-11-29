# FollowTune pinout plan

This is the wiring plan for the [schematic overview](schematic.svg), [priced components](README.md), and [robot firmware](../Production/finalfirmware.ino). Verify module pin labels, voltages and current before assembly.

## Robot (Arduino Nano)

| Module signal | Nano pin | Connection |
| --- | --- | --- |
| Left, centre, right IR receiver outputs | A0, A1, A2 | Tracking inputs; sensor module output type must match firmware sampling |
| LM393 LDR analogue output | A4 | Laser alignment input |
| HC-SR04 TRIG, ECHO | D2, D4 | Distance measurement |
| SG90 signal | D3 | Sonar pan servo |
| L298N ENA, IN1, IN2 | D5, D6, D7 | Left drive PWM and direction |
| L298N IN3, IN4, ENB | D8, D9, D10 | Right drive direction and PWM |
| Tone signal | D11 | Audio input path is not yet validated for the chosen Bluetooth amplifier |
| Bluetooth status | D12 | Only if the exact module exposes a compatible STATE output; confirm before use |

Connect the 12 V battery to the L298N motor supply and to the LM2596 input. Adjust and measure the LM2596 output to 5 V before connecting the Nano 5 V pin, receiver modules, LDR, sonar, servo and audio board. Share a common ground. The chassis kit includes both drive motors; attach them to the L298N motor outputs. Observe the buck's continuous current rating and servo startup current. Do not apply 12 V to any 5 V module.

## RipStik beacon

| Part | Planned connection | Open detail |
| --- | --- | --- |
| 4.8 V Ni-Cd battery | Beacon supply and ground | Check laser module's specified operating voltage |
| NE555 pin 1; pins 4 and 8 | Ground; positive rail | 38 kHz RC timing network values and decoupling still need design |
| NE555 pins 2 and 6 | Timing network | Component values and pin 7 connection still need design |
| NE555 pin 3 | IR emitter driver stage | Output current and driver need validation; do not assume direct drive of three LEDs |
| Three IR emitters | Current-limited fan array | One suitable resistor per branch; validate actual LED forward voltage |
| Red laser module | Beacon supply through suitable regulation/switching | Confirm required voltage and mounting; do not aim at people |

The historical no.circ is blank and is not an electrical schematic. This document and the SVG are a design overview, not verified assembly instructions.
