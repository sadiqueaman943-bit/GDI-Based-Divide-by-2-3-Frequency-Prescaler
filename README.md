# GDI-Based Divide-by-2/3 Frequency Prescaler

A transistor-level design and transient simulation of a **GDI-based divide-by-2/3 frequency prescaler** using Cadence Virtuoso and 180 nm CMOS technology.

## Project Overview

The prescaler generates two frequency-divided outputs from a common 100 MHz input clock:

- **DIV2:** 50 MHz output with 50% duty cycle.
- **DIV3:** Approximately 33.3 MHz output with 33.3% duty cycle.

The design uses Gate Diffusion Input (GDI) logic to implement the basic logic gates, multiplexers, and master–slave D flip-flops.

## Technology and Simulation Parameters

| Parameter | Value |
|---|---|
| Technology | 180 nm CMOS |
| Supply voltage | 1.8 V |
| Input clock | 100 MHz |
| Simulation tool | Cadence Virtuoso |
| Logic style | Gate Diffusion Input (GDI) |

## Circuit Architecture

The prescaler consists of:

- Three GDI-based D flip-flops.
- One GDI AND gate.
- One GDI inverter.

The GDI D flip-flop is a positive-edge-triggered master–slave design implemented using two GDI multiplexers and five GDI inverters.

**Total transistor count: 46**

## Simulation Results

| Metric | DIV2 | DIV3 |
|---|---:|---:|
| Output frequency | 50 MHz | 33.3 MHz |
| Duty cycle | 50% | 33.3% |
| Average propagation delay | 518.65 ps | 459.45 ps |

**Average power consumption:** 73.27 µW

The delays are based on clock-to-output transition measurements from transient simulations.

## Repository Structure

- `docs/` – Circuit architecture, working principle and performance analysis.
- `images/` – Cadence schematics and simulation waveforms.
- `resume/` – Resume-ready project description.

## Tools Used

- Cadence Virtuoso
- Spectre Simulator
- 180 nm CMOS technology

## Scope and Future Work

This repository documents the GDI implementation and its transient simulation results. Physical layout, DRC/LVS verification, parasitic extraction and post-layout simulation are not included in the completed work.

## Author

**Md Sadique Aman**

Electronics and Communication Engineering
