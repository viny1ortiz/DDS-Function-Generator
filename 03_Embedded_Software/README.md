
# 03 | Embedded Software

[← Back to Project Overview](../README.md)

## Overview

The embedded firmware was developed in C and is responsible
for coordinating the digital and analog subsystems of the
function generator.

The firmware provides an interface between user-defined
waveform parameters and the corresponding hardware
configurations, allowing the instrument to operate
independently without requiring an external computer.

The main areas of firmware development include:

- Microcontroller peripheral configuration
- Digital communication interfaces
- DDS frequency and waveform control
- Programmable analog parameter control
- User input processing
- Graphical user interface development
- Parameter mapping and calibration
- Operating range management

## Software Architecture

![Software Architecture](images/software_architecture.png)

The firmware architecture separates user interface
management, waveform parameter processing, and hardware
peripheral control into distinct functional tasks.

This organization facilitates firmware maintenance,
debugging, and future functionality extensions.

## Hardware Communication

Communication between the microcontroller and external
hardware peripherals is implemented through standard
serial communication interfaces and digital control
signals.

| Interface | Application |
|---|---|
| SPI | Configuration of programmable hardware peripherals |
| I2C | OLED display communication |
| GPIO | Signal routing and peripheral control |
| External interrupts | Rotary encoder input processing |

Peripheral communication routines were developed to
allow the microcontroller to configure the instrument
according to the parameters selected by the user.

## Waveform Parameter Control

The firmware manages the following waveform parameters:

| Parameter | Functionality |
|---|---|
| Waveform | Sine, triangle, and square |
| Frequency | Adjustable from 1 Hz to 100 kHz |
| Amplitude | Programmable output amplitude |
| DC offset | Programmable output voltage offset |
| Duty cycle | Adjustable in square-wave mode |

The selected parameters are translated into the
corresponding digital hardware configurations.

Operating limits are implemented in firmware to prevent
the selection of unsupported parameter values.

Waveform-specific functionalities are enabled according
to the selected operating mode. For example, duty-cycle
adjustment is available exclusively during square-wave
operation.

## User Interface

The user interface consists of an OLED display and a
rotary encoder with an integrated push button.

The interface was designed to provide intuitive control
of waveform parameters while maintaining a compact
physical implementation.

Two main interaction modes are implemented:

### Navigation Mode

Allows the user to navigate between the available
waveform parameters.

### Editing Mode

Allows the selected parameter to be modified through
the rotary encoder.

The graphical interface provides visual feedback of
the selected parameter and its current value.

<p align="center">
  <img src="images/ui_waveform.jpg" width="30%" />
  <img src="images/ui_frequency.jpg" width="30%" />
  <img src="images/ui_amplitude.jpg" width="30%" />
</p>

<p align="center">
  <img src="images/ui_offset.jpg" width="30%" />
  <img src="images/ui_duty_cycle.jpg" width="30%" />
</p>

<p align="center">
  <em>Graphical user interface and waveform parameter adjustment.</em>
</p>

## User Interface Development

Several user interface iterations were developed
throughout the project.

The main design considerations include:

- Readability on a compact OLED display
- Intuitive navigation between parameters
- Efficient adjustment of numerical values
- Clear representation of waveform types
- Consistent interaction between operating modes
- Accessibility for students with limited experience
  using laboratory instrumentation

User interaction and usability are also considered
during the experimental evaluation of the instrument.

## Parameter Mapping and Calibration

The programmable analog circuitry requires a
relationship between user-defined physical quantities
and the corresponding digital control values.

Experimental characterization was therefore performed
to establish the relationship between digital hardware
settings and measured waveform parameters.

The calibration process includes:

1. Configuration of digital control values.
2. Automated acquisition of oscilloscope measurements.
3. Statistical processing of experimental data.
4. Characterization of the hardware response.
5. Integration of parameter mappings into the firmware.

This methodology allows the user to configure waveform
parameters directly in physical units, rather than
interacting with internal digital hardware values.

The detailed calibration algorithms and numerical
mapping tables are not publicly distributed.

## Firmware Development Workflow

```mermaid
flowchart TD
    A[System Initialization] --> B[Initialize Hardware Peripherals]
    B --> C[Load Default Parameters]
    C --> D[Update Hardware and Display]
    D --> E[Process User Input]
    E --> F{User Interaction?}
    F -->|No| E
    F -->|Yes| G{Interaction Mode}
    G -->|Navigation| H[Select Parameter]
    G -->|Editing| I[Modify Parameter]
    I --> J[Check Operating Limits]
    J --> K[Translate Parameter to Hardware Settings]
    K --> L[Update Hardware]
    H --> M[Update Display]
    L --> M
    M --> E
```

## Engineering Challenges

### Hardware and Software Integration

The firmware coordinates multiple hardware peripherals
responsible for signal generation, analog parameter
adjustment, waveform routing, and visual feedback.

Reliable communication and consistent hardware
configuration are essential to ensure correct
instrument operation.

### Frequency Adjustment

The wide operating frequency range requires an
adjustment mechanism that balances numerical
resolution with ease of operation.

Different user interaction approaches were evaluated
to improve frequency adjustment using a single
rotary encoder.

### Analog Parameter Accuracy

The relationship between digital control values and
analog output parameters is influenced by component
tolerances and circuit characteristics.

Experimental calibration was implemented to improve
the accuracy of user-defined waveform parameters.

### Waveform-Dependent Functionality

Different waveform types require different hardware
configurations and available user parameters.

The firmware manages these differences automatically
to maintain consistent operation across all supported
waveforms.

## Development Tools

| Category | Tools and technologies |
|---|---|
| Programming language | Embedded C |
| Microcontroller architecture | AVR |
| Communication interfaces | SPI, I2C, GPIO |
| User interface | OLED display, rotary encoder |
| Automated measurements | Python, SCPI |
| Hardware debugging | Oscilloscope, multimeter |
| Version control | Git |

## Technical Disclosure

This section presents the embedded software architecture,
development methodology, and implemented functionality.

Firmware source code, peripheral register configurations,
hardware pin assignments, communication routines,
calibration algorithms, and numerical mapping tables
are intentionally not publicly distributed.

---

[← Hardware Development](../02_Hardware_Development/README.md) |
[Mechanical Design →](../04_Mechanical_Design/README.md)
