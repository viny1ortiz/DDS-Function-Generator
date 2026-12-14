
# DDS-Based Function Generator for Educational Laboratories

![Status](https://img.shields.io/badge/Status-In_Development-orange)
![Hardware](https://img.shields.io/badge/Hardware-Mixed_Signal-blue)
![Firmware](https://img.shields.io/badge/Firmware-Embedded_C-green)
![Project](https://img.shields.io/badge/Project-Bachelor's_Thesis-purple)

## Project Overview

Design and development of a standalone DDS-based function 
generator intended for use in educational electronics 
laboratories at Hochschule Rhein-Waal, Germany.

The project encompasses the complete development cycle of 
an electronic measurement instrument, from the definition 
of system requirements and circuit simulations to PCB 
development, embedded firmware, mechanical integration, 
and experimental validation.

The developed instrument is intended to provide a compact, 
cost-effective, and maintainable solution for laboratory 
experiments and future educational projects.

**Project status:** Functional prototype developed. Final 
characterization, validation, and documentation are ongoing.

**Expected completion:** February 2027

<!-- Add a photograph of the assembled device here -->

## Target Technical Specifications

| Parameter | Specification |
|---|---|
| Signal generation | Direct Digital Synthesis (DDS) |
| Waveforms | Sine, Triangle, Square |
| Frequency range | 1 Hz - 100 kHz |
| Output voltage | Bipolar, up to +/-10 V |
| Amplitude | Adjustable |
| DC offset | Adjustable |
| Duty cycle | Adjustable in square-wave mode |
| Output impedance | 50 Ohm nominal |
| Minimum load impedance | 1 kOhm |
| Output protection | Short-circuit protection |
| User interface | OLED display and rotary encoder |
| PCB dimensions | Maximum 100 x 100 mm |

The specifications above represent the system design 
targets. Experimentally validated performance will be 
documented in the testing and validation section.

## System Architecture

The system combines digital signal generation with analog 
signal conditioning and a programmable output stage.

The main functional blocks include:

- Power supply and voltage regulation
- Microcontroller-based system control
- Direct Digital Synthesis
- Reconstruction filtering
- Analog signal conditioning
- Square-wave generation
- Programmable amplitude and DC offset control
- Output amplification and protection
- User interface

<!-- Insert a simplified system block diagram here -->

[Explore System Architecture](01_System_Architecture/README.md)

## Development Scope

### Hardware Development

- Analog and digital circuit design
- Mixed-signal PCB development
- Signal conditioning and amplification
- Power supply design
- Output protection circuits
- Circuit simulation and hardware troubleshooting

[Explore Hardware Development](02_Hardware_Development/README.md)

### Embedded Software

- Embedded C programming
- Peripheral and communication interface configuration
- Digital waveform parameter control
- OLED-based graphical user interface
- Rotary encoder input processing
- Calibration and parameter mapping

[Explore Embedded Software](03_Embedded_Software/README.md)

### Mechanical Design

- Enclosure integration
- Front and rear panel design
- Additive manufacturing
- Ergonomic design
- Prototype assembly

[Explore Mechanical Design](04_Mechanical_Design/README.md)

### Testing and Validation

- Oscilloscope-based waveform characterization
- Automated measurements using Python and SCPI
- Frequency accuracy evaluation
- Amplitude and DC offset characterization
- Duty-cycle characterization
- Rise and fall time measurements
- Short-circuit protection testing

[Explore Testing and Validation](05_Testing_and_Validation/README.md)

## Engineering Tools

| Category | Tools and Technologies |
|---|---|
| Circuit simulation | LTspice |
| Embedded development | C, AVR |
| Communication interfaces | SPI, I2C |
| Test automation | Python, SCPI |
| Laboratory instrumentation | Keysight oscilloscope |
| Mechanical development | 3D CAD, additive manufacturing |
| Version control | Git, GitHub |

## Development Status

- [x] System requirements definition
- [x] Circuit design and simulation
- [x] PCB design and manufacturing
- [x] Hardware assembly and debugging
- [x] Embedded firmware development
- [x] Functional prototype
- [ ] Final mechanical integration
- [ ] Complete experimental characterization
- [ ] Final system validation
- [ ] Thesis submission

## Demonstration

Selected photographs and demonstrations of the instrument 
and its functionality.

[Explore Project Demonstration](06_Demonstration/README.md)

## Author

**Vinicius Ourcilleon Ortiz**

B.Sc. Electrical and Electronics Engineering

Hochschule Rhein-Waal, Germany

[LinkedIn](https://www.linkedin.com/in/vini-ortiz/)

## Intellectual Property and Disclosure

This repository is intended exclusively as an engineering 
project portfolio.

Detailed circuit schematics, PCB manufacturing files, 
firmware source code, calibration algorithms, mechanical 
design files, and complete technical documentation are 
not publicly distributed.

No open-source license is granted through this repository.
