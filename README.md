# 555 Timer – Adjustable LED Blinker

## Project Overview

Designed and implemented a PCB-Based LED blinking circuit using the NE555 timer IC in astable mode. The blinking frequency can be adjusted by varying the resistance using a potentiometer.

## Objective

- Generate continuous clock pulses using the NE555 timer.
- Implement an LED blinking circuit without external triggering.
- Control the blinking frequency using variable resistance.
- Compare theoretical and practical results.

## Components Used

- NE555 Timer IC
- Resistors (47 kΩ)
- Potentiometer
- Capacitor (10 µF)
- Capacitor (10 nF)
- LED
- 9V Battery
- PCB
- Breadboard
- Connecting wires

## Working Principle

The NE555 timer operates in astable mode, continuously switching its output between HIGH and LOW states.

The timing capacitor repeatedly charges and discharges through the resistor network, generating a rectangular waveform at the output pin.

Adjusting the potentiometer changes the effective resistance, thereby controlling the time period and blinking frequency of the LED.


## Circuit Diagram

![Circuit Diagram](circuit_diagram.jpeg)

## NE555 Internal Block Diagram

![NE555 Internal Block Diagram](NE555_internal_block_diagram.jpeg)

## Hardware Implementation

![Hardware Implementation](Hardware_Implementation.jpg)


## Theoretical Calculations

Time period:

T = 0.693 × (R1 + 2R2) × C

Frequency:

f = 1/T

For the nominal design:

- R1 = 47 kΩ
- R2 = 47 kΩ
- C = 10 µF

Calculated time period = 0.977 seconds

Calculated frequency = 1.02 Hz

## Results

| Parameter | Value |
|---|----|
| Operating Mode | Astable |
| Supply Voltage | 9 V |
| Theoretical Frequency | 1.02 Hz |
| Practical Frequency | Approx. 1 Hz |
| Nominal Duty Cycle | 66.7% |
| Output Waveform | Rectangular |

The circuit successfully generated continuous pulses and demonstrated adjustable LED blinking through resistance variation.

## Skills Demonstrated

- PCB Assembly and Soldering
- Analog Circuit Design
- Hardware Prototyping
- Electronic Components
- Circuit Analysis
- Frequency and Timing Calculations
- Practical Circuit Testing

## Applications

- Clock Pulse Generation
- LED Flashers
- Timing Circuits
- Oscillator Circuits
- Pulse Generation
