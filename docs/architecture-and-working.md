# Architecture and Working Principle

## 1. Project Overview

This project presents the transistor-level design and simulation of a **GDI-based divide-by-2/3 frequency prescaler** using 180 nm CMOS technology.

The circuit generates two frequency-divided outputs, DIV2 and DIV3, simultaneously from a common input clock. It uses Gate Diffusion Input (GDI) logic to implement the basic logic cells and master–slave D flip-flops.

The complete design consists of three GDI-based D flip-flops, one GDI AND gate and one GDI inverter.

## 2. Gate Diffusion Input (GDI) Logic

Gate Diffusion Input is a logic design technique that uses a compact two-transistor cell to implement different logic functions.

A basic GDI cell consists of four terminals:

- **G:** Common gate input of PMOS and NMOS.
- **P:** PMOS source/diffusion input.
- **N:** NMOS source/diffusion input.
- **F:** Common drain output.

The output function is:

\[
F=\overline{G}P+GN
\]

By changing the input configuration, the same basic cell can implement different logic functions.

### 2.1 GDI Multiplexer

The GDI multiplexer consists of one PMOS and one NMOS transistor with their gates connected together to form the select input.

Its operation is:

- When G = 0, the PMOS conducts and passes P to the output.
- When G = 1, the NMOS conducts and passes N to the output.

The multiplexer requires only two transistors.

**Transistor sizing:**

| Transistor | W/L |
|---|---|
| PMOS | 0.9/0.18 µm |
| NMOS | 0.6/0.18 µm |

The PMOS bulk is connected to VDD, while the NMOS bulk is connected to ground.

### 2.2 GDI Inverter

The GDI inverter is configured by connecting P to VDD and N to ground.

The output is the complement of the input:

\[
F=\overline{G}
\]

It uses two transistors and provides a full-swing inverted output.

### 2.3 GDI AND Gate

The GDI AND gate is configured using:

- G = A
- P = 0
- N = B

Its output is:

\[
F=A\cdot B
\]

It is implemented using two transistors.

### 2.4 Voltage-Level Consideration

One limitation of GDI logic is voltage-level degradation.

An NMOS transistor does not pass a strong logic HIGH, while a PMOS transistor does not pass a strong logic LOW. Consequently, the output of a GDI multiplexer or AND gate may not reach the full supply rails.

In the proposed circuit, the inverters following the GDI multiplexers restore the signal levels.

## 3. GDI Master–Slave D Flip-Flop

The D flip-flop is the fundamental storage element used in the prescaler.

The proposed master–slave D flip-flop is constructed using:

- Two GDI multiplexers.
- Five GDI inverters.
- Total transistor count: **14**.

An internal inverter generates the complementary clock phase, so the flip-flop requires only one external clock input.

### 3.1 Master Stage

The first GDI multiplexer controls the master stage.

- **CLK = 0:** The master stage is transparent and follows the input data D.
- **CLK = 1:** The master stage enters the hold condition and retains the sampled data through its feedback path.

Two inverters in the feedback loop help maintain the stored logic state.

### 3.2 Slave Stage

The second GDI multiplexer controls the slave stage.

- **CLK = 1:** The slave stage is transparent and transfers the stored master output to the output stage.
- **CLK = 0:** The slave stage holds its previous value through feedback.

The master is transparent during the LOW clock phase, while the slave is transparent during the HIGH clock phase.

Therefore, the complete master–slave flip-flop is **positive-edge triggered**.

The output stage provides complementary outputs Q and Q̅.

## 4. Overall Prescaler Architecture

The complete frequency prescaler consists of three GDI D flip-flops, one GDI AND gate and one GDI inverter.

| Component | Quantity | Transistors per cell | Total transistors |
|---|---:|---:|---:|
| GDI D flip-flop | 3 | 14 | 42 |
| GDI AND gate | 1 | 2 | 2 |
| GDI inverter | 1 | 2 | 2 |
| **Total** | | | **46** |

The circuit contains two synchronous frequency-divider sections:

1. MOD-2 counter for DIV2 generation.
2. MOD-3 counter for DIV3 generation.

Both sections operate concurrently from the common input clock.

## 5. Divide-by-2 Operation (MOD-2)

A divide-by-2 circuit toggles its output state at every triggering clock edge.

For a D flip-flop:

\[
Q_{\text{next}}=D
\]

The complementary output is fed back to the D input:

\[
D=\overline{Q}
\]

This causes the output to alternate between logic 0 and logic 1 at successive triggering edges.

The resulting output has:

- Output frequency: \(f_{CLK}/2\)
- Duty cycle: 50%

In this implementation, the clock input of the DIV2 flip-flop is driven through a GDI inverter. Therefore, it responds to the falling edge of the original input clock.

## 6. Divide-by-3 Operation (MOD-3)

The divide-by-3 section is implemented using two synchronous GDI D flip-flops.

Let:

- Q1 represent the LSB output of FF1.
- Q2 represent the MSB output of FF2.

The counter follows a three-state sequence:

\[
00\rightarrow01\rightarrow10\rightarrow00
\]

The state transition table is:

| Present state (Q2 Q1) | Next state (Q2 Q1) |
|---|---|
| 00 | 01 |
| 01 | 10 |
| 10 | 00 |
| 11 (unused) | 10 |

The unused state 11 transitions to 10, allowing the counter to return to its valid operating sequence.

A GDI AND gate and direct flip-flop feedback connections implement the required next-state logic.

The two flip-flops are positive-edge triggered. The DIV3 output is taken from Q2.

The resulting output has:

- Output frequency: \(f_{CLK}/3\)
- Duty cycle: 33.3%

The output remains HIGH for one input-clock period and LOW for the following two input-clock periods.

## 7. Combined DIV2 and DIV3 Operation

The MOD-2 and MOD-3 sections operate concurrently using the same input clock.

For an input clock frequency of 100 MHz:

| Signal | Output frequency | Duty cycle |
|---|---:|---:|
| Input CLK | 100 MHz | 50% |
| DIV2 | 50 MHz | 50% |
| DIV3 | Approximately 33.3 MHz | 33.3% |

The DIV2 output responds to falling edges of the original clock, whereas DIV3 responds to rising edges.

Thus, the circuit generates both frequency-divided outputs without external clock-gating logic.

## 8. Design Summary

The GDI-based prescaler combines compact transistor-level logic with master–slave flip-flops to implement simultaneous divide-by-2 and divide-by-3 operation.

Key implementation details:

- 180 nm CMOS technology.
- 1.8 V supply voltage.
- 100 MHz input clock.
- Positive-edge-triggered GDI master–slave D flip-flops.
- 46 transistors in the complete prescaler.
- Concurrent DIV2 and DIV3 outputs.

The design is evaluated through transistor-level transient simulation in Cadence Virtuoso.