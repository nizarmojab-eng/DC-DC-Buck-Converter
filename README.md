# LM2596 Adjustable DC-DC Buck Converter

## Overview

An adjustable DC-DC step-down converter based on the LM2596S-ADJ switching voltage regulator. The circuit converts a DC input voltage into a lower, adjustable DC output voltage.

The schematic and PCB are designed using KiCad.

## Key Features

- LM2596S-ADJ switching voltage regulator
- Adjustable output voltage
- 150 kHz switching frequency
- Input reverse-polarity protection using an SB560 diode
- Adjustable feedback using a 3296W potentiometer
- Schottky freewheeling diode
- Inductive energy storage
- Input and output filtering capacitors
- Output voltage LED indicator
- Input and output test points

## Technical Specifications

| Parameter | Specification |
|---|---|
| Converter topology | Buck (Step-Down) |
| Voltage regulator | LM2596S-ADJ |
| Switching frequency | 150 kHz |
| IC maximum rated input voltage | 40 V |
| IC nominal output current capability | 3 A |
| Minimum adjustable output voltage | 1.23 V |
| Output voltage control | Adjustable potentiometer |
| Design software | KiCad |

Actual board voltage and current limits depend on component ratings, PCB layout, thermal conditions, and operating conditions.

## Circuit Architecture

The circuit consists of the following functional blocks:

- Input power supply
- Reverse-polarity protection
- Switching voltage regulator
- Inductor and freewheeling diode
- Output filtering
- Feedback and voltage adjustment
- Output voltage indication

## Operating Principle

The LM2596 regulates the output voltage by controlling the duty cycle of its internal switching transistor. The inductor and output capacitor filter the switching waveform to produce a DC output voltage.

The feedback network allows the output voltage to be adjusted using a potentiometer.

## Applications

- Embedded systems power supplies
- Microcontroller development boards
- Adjustable DC power supplies
- Battery-powered electronic systems
- Industrial electronic circuits
- Electronic prototyping

## Project Files

| File | Description |
|---|---|
| `LM2596-Adjustable-Regulator-PCB.kicad_sch` | Electronic schematic |
| `LM2596-Adjustable-Regulator-PCB.kicad_pcb` | PCB layout |
| `LICENSE` | Project license |
| `README.md` | Project documentation |
| `.gitignore` | Git exclusion rules |

## Design Verification

- Schematic review: Pending
- Electrical Rule Check (ERC): Pending
- Design Rule Check (DRC): Pending
- Thermal validation: Pending
- Physical prototype testing: Pending

## Original Design

Based on the open-source [LM2596 Adjustable Regulator PCB](https://github.com/egekabasakal/LM2596-Adjustable-Regulator-PCB) developed by egekabasakal.

## License

This project is distributed under the MIT License. See the LICENSE file for details.