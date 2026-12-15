# GDI-Based Divide-by-2/3 Frequency Prescaler

A transistor-level implementation of a dual-output frequency prescaler using **Gate Diffusion Input (GDI) logic** in 180 nm CMOS technology.

## Overview

This project implements divide-by-2 and divide-by-3 frequency dividers using GDI-based logic. Both outputs are generated from a common 100 MHz input clock.

- **Technology:** 180 nm CMOS
- **Supply voltage:** 1.8 V
- **Input clock:** 100 MHz
- **Design tool:** Cadence Virtuoso

## Key Features

- GDI-based logic implementation.
- Positive-edge-triggered master–slave D flip-flop.
- Simultaneous DIV2 and DIV3 outputs.
- Transistor-level schematic design and transient simulation.

## Design Architecture

The prescaler consists of three GDI D flip-flops, one GDI AND gate and one GDI inverter.

| Component | Quantity | Transistors |
|---|---:|---:|
| GDI D flip-flop | 3 | 42 |
| GDI AND gate | 1 | 2 |
| GDI inverter | 1 | 2 |
| **Total** | **5** | **46** |

Each D flip-flop uses two GDI multiplexers and five GDI inverters, giving a total of 14 transistors.

## Simulation Results

| Parameter | DIV2 | DIV3 |
|---|---:|---:|
| Input frequency | 100 MHz | 100 MHz |
| Output frequency | 50 MHz | 33.3 MHz |
| Output period | 20 ns | 30 ns |
| Duty cycle | 50% | 33.3% |
| Average clock-to-output delay | 518.65 ps | 459.45 ps |

**Average power consumption:** 73.27 µW

## Project Structure

```text
GDI-Based-Divide-by-2-3-Frequency-Prescaler/
│
├── README.md
│
├── docs/
│   ├── architecture-and-working.md
│   ├── performance-analysis.md
│   └── source-and-verification-notes.md
│
└── images/
    ├── gdi_and_gate.png
    ├── gdi_dff_schematic.png
    ├── gdi_dff_waveform.png
    ├── gdi_div2_div3_waveforms.png
    ├── gdi_mux.png
    ├── gdi_not_gate.png
    ├── gdi_prescaler_schematic.png
    └── gdi_prescaler_symbol.png
```

## Design Images

### 1. GDI Logic Gates

**GDI AND Gate**

![GDI AND Gate](images/gdi_and_gate.png)

**GDI Inverter**

![GDI Inverter](images/gdi_not_gate.png)

**GDI Multiplexer**

![GDI MUX](images/gdi_mux.png)

### 2. GDI D Flip-Flop

**D Flip-Flop Schematic**

![D Flip-Flop Schematic](images/gdi_dff_schematic.png)

**D Flip-Flop Simulation Waveform**

![D Flip-Flop Waveform](images/gdi_dff_waveform.png)

### 3. Frequency Prescaler

**Prescaler Schematic**

![Prescaler Schematic](images/gdi_prescaler_schematic.png)

**Prescaler Symbol**

![Prescaler Symbol](images/gdi_prescaler_symbol.png)

**DIV2 and DIV3 Simulation Waveforms**

![DIV2 and DIV3 Waveforms](images/gdi_div2_div3_waveforms.png)

## Scope and Limitations

The current work covers transistor-level circuit design and simulation. Physical layout, DRC/LVS verification, parasitic extraction and post-layout simulation have not been completed.

## Tools and Technology

- Cadence Virtuoso
- Spectre Simulator
- 180 nm CMOS Technology