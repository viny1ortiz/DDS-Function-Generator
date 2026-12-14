
# 01 | System Architecture

[← Back to Project Overview](../README.md)

## Architecture Overview

The function generator is based on a mixed-signal 
architecture that combines Direct Digital Synthesis (DDS), 
analog signal processing, and microcontroller-based control.

The system is divided into individual functional blocks, 
allowing each subsystem to be independently developed, 
simulated, tested, and validated before integration into 
the complete instrument.

## System Block Diagram


```mermaid
flowchart TD
    UI[User Interface] <--> MCU[Microcontroller]

    MCU -.-> DDS[DDS]
    MCU -.-> SC[Analog Signal Conditioning]
    MCU -.-> WR[Waveform Routing]
    MCU -.-> OUT[Programmable Output Stage]

    DDS --> RF[Reconstruction Filter]
    RF --> SC
    SC --> WR

    WR -->|Sine / Triangle| OUT
    WR -->|Square| SQ[Square-Wave Generation]

    SQ --> OUT
    OUT --> SIG[Signal Output]

    PS[Power Supply and Voltage Regulation]

    classDef digital fill:#dbeafe,stroke:#2563eb,color:#172554
    classDef analog fill:#dcfce7,stroke:#16a34a,color:#14532d
    classDef power fill:#fef3c7,stroke:#d97706,color:#78350f

    class UI,MCU digital
    class DDS,RF,SC,WR,SQ,OUT,SIG analog
    class PS power
```


*Simplified functional block diagram of the developed 
function generator.*

## Functional Blocks

### Power Supply and Voltage Regulation

Provides the regulated supply voltages required by the 
analog and digital subsystems.

Particular attention was given to power supply filtering, 
noise reduction, and protection mechanisms to ensure 
reliable operation of the instrument.

### Microcontroller and User Interface

The microcontroller is responsible for coordinating the 
different hardware subsystems and processing user inputs.

The user interface allows the configuration of:

- Waveform type
- Frequency
- Amplitude
- DC offset
- Duty cycle (square-wave mode)

The selected parameters are displayed on an OLED screen 
and adjusted through a rotary encoder.

### Direct Digital Synthesis

The DDS stage is responsible for generating sinusoidal 
and triangular waveforms with digitally programmable 
frequency.

The implementation provides flexible frequency control 
while maintaining a compact hardware architecture.

### Reconstruction Filter

A reconstruction filter is implemented to attenuate 
unwanted high-frequency spectral components associated 
with the digital synthesis process.

### Analog Signal Conditioning

The generated waveform undergoes analog signal 
conditioning to establish the required amplitude and 
DC operating point before subsequent processing.

### Waveform Routing and Square-Wave Generation

A programmable signal-routing stage selects the 
appropriate signal path according to the waveform 
requested by the user.

Sinusoidal and triangular waveforms are routed towards 
the output stage, whereas square waves are generated 
through a dedicated analog conversion stage.

This approach also enables adjustable duty-cycle 
operation.

### Programmable Output Stage

The output stage provides adjustable signal amplitude 
and DC offset, allowing the instrument to generate 
bipolar waveforms suitable for educational laboratory 
experiments.

The stage incorporates output amplification, impedance 
matching, and short-circuit protection.

## Design Considerations

The main engineering considerations throughout the 
system development include:

- Signal integrity and waveform quality
- Analog bandwidth and dynamic response
- Digitally programmable waveform parameters
- Power supply stability and noise reduction
- Output impedance and load-driving capability
- Short-circuit protection
- Compact PCB integration
- User accessibility and ease of operation
- Maintainability and future system expansion

## Technical Disclosure

This section presents the functional architecture of 
the instrument at a system level.

Detailed circuit schematics, component values, PCB 
routing, firmware implementation, and calibration 
parameters are intentionally omitted.

---

[← Project Overview](../README.md) |
[Hardware Development →](../02_Hardware_Development/README.md)
