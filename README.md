# Analog Function Generator (±15V, TL081-Based)

Discrete analog function generator designed using TL081 op-amps and diode-based waveform shaping.

The circuit generates multiple waveform outputs:

- Sine  
- Triangle  
- Rectangular (Square)

Designed in KiCad 9.0 and implemented as a 2-layer PCB.

---

## Overview

This project implements a classical analog oscillator architecture:

1. Triangle wave oscillator core  
2. Nonlinear diode shaping network to approximate a sine waveform  
3. Buffering and amplitude conditioning stages  
4. Multiple output taps (Sine / Triangle / Rectangular)

The system is powered from a dual ±15V supply.

---

## Architecture

### Triangle / Rectangular Oscillator Block

- TL081 op-amps configured as comparator + integrator
- Comparator generates square wave
- Integrator converts square wave into triangle
- Feedback loop determines oscillation frequency

Outputs:
- Triangle waveform
- Rectangular waveform

---

### Sine Shaping Block

The triangle waveform is passed through a nonlinear diode network:

- 1N4007 diode array
- Resistor ladder for piecewise-linear shaping
- Progressive conduction near waveform peaks

This classical technique compresses high-amplitude regions of the triangle wave to approximate a sinusoidal transfer curve and reduce harmonic distortion.

Output:
- Approximate sine waveform

---

## Key Design Details

- Op-amps: TL081 (JFET input)
- Supply: ±15V dual rail
- Discrete diode shaping network
- Two-layer PCB
- Manual routing (no autorouter)
- Adjustable components for tuning

---

## PCB Design

Designed using **KiCad 9.0**.

Highlights:

- 2-layer board
- Manual routing
- Analog signal flow grouped by func tional blocks
- Separate oscillator and shaping sections
- Through-hole output connectors

### Sine Block Schematic
![Sine Block](docs/sine_block.png)

### Triangle / Rectangular Block Schematic
![Triangle Rectangle Block](docs/tri_rect_block.png)

### PCB Top View
![PCB Top](docs/pcb_top.png)

### 3D View
![3D View](docs/pcb_3d.png)

---

## What This Project Demonstrates

- Analog oscillator design fundamentals
- Integrator and comparator op-amp configurations
- Nonlinear waveform shaping using diodes
- Dual-rail power design
- Analog PCB layout practices
- Functional block separation in hardware design

---

## Limitations

- No calibrated frequency sweep implemented
- No THD measurements included
- No enclosure or front-panel design

---

## Tools Used

- KiCad 9.0
- TL081 datasheet reference
- Manual PCB routing

---

## Engineering Notes

The sine shaping network uses a piecewise-linear approximation based on diode conduction thresholds. As waveform amplitude increases, additional diode branches conduct, compressing the waveform peaks and reducing odd harmonics relative to the original triangle signal.

This approach provides a simple and fully analog method for generating multiple waveform outputs from a single oscillator core.
