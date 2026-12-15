# Performance Analysis

## 1. Simulation Setup

The GDI-based divide-by-2/3 frequency prescaler was evaluated using transient simulation in Cadence Virtuoso.

The simulation parameters are:

| Parameter | Value |
|---|---|
| Technology | 180 nm CMOS |
| Supply voltage (VDD) | 1.8 V |
| Input clock frequency | 100 MHz |
| Input clock period | 10 ns |
| Logic implementation | GDI |
| Simulation type | Transient analysis |

## 2. Frequency Division Results

The prescaler generates two outputs simultaneously from the 100 MHz input clock.

| Signal | Output frequency | Output period | Duty cycle |
|---|---:|---:|---:|
| CLK | 100 MHz | 10 ns | 50% |
| DIV2 | 50 MHz | 20 ns | 50% |
| DIV3 | Approximately 33.3 MHz | 30 ns | 33.3% |

### DIV2 Output

The MOD-2 section toggles its output at every triggering edge, producing an output frequency equal to half the input clock frequency.

\[
f_{DIV2}=\frac{f_{CLK}}{2}
\]

For a 100 MHz input:

\[
f_{DIV2}=50\text{ MHz}
\]

The output has a 50% duty cycle.

### DIV3 Output

The MOD-3 section follows a three-state sequence and produces one complete output cycle for every three input-clock cycles.

\[
f_{DIV3}=\frac{f_{CLK}}{3}
\]

For a 100 MHz input:

\[
f_{DIV3}\approx33.3\text{ MHz}
\]

The output remains HIGH for one input-clock period and LOW for two input-clock periods, giving a duty cycle of approximately 33.3%.

## 3. Power Consumption

The average power consumption measured during transient simulation is:

**Average power = 73.27 µW**

The GDI implementation uses no continuous bias-current branch. Its power consumption is associated with circuit switching and charging or discharging of internal capacitances.

## 4. Propagation Delay

The clock-to-output propagation delays were measured from the triggering clock edge to the corresponding output transition.

Two transition delays were considered:

- \(t_{pLH}\): Low-to-high output transition delay.
- \(t_{pHL}\): High-to-low output transition delay.

The average propagation delay is calculated as:

\[
t_p=\frac{t_{pLH}+t_{pHL}}{2}
\]

### DIV2 Delay

| Measurement | Delay |
|---|---:|
| \(t_{pLH}\) | 860.6 ps |
| \(t_{pHL}\) | 176.7 ps |
| Average delay | 518.65 ps |

Calculation:

\[
t_{p,DIV2}=\frac{860.6+176.7}{2}
\]

\[
\boxed{t_{p,DIV2}=518.65\text{ ps}}
\]

### DIV3 Delay

| Measurement | Delay |
|---|---:|
| \(t_{pLH}\) | 798.7 ps |
| \(t_{pHL}\) | 120.2 ps |
| Average delay | 459.45 ps |

Calculation:

\[
t_{p,DIV3}=\frac{798.7+120.2}{2}
\]

\[
\boxed{t_{p,DIV3}=459.45\text{ ps}}
\]

## 5. Transistor Count

The complete prescaler uses 46 transistors.

| Circuit block | Transistor count |
|---|---:|
| Three GDI D flip-flops | 42 |
| One GDI AND gate | 2 |
| One GDI inverter | 2 |
| **Total** | **46** |

Each GDI D flip-flop contains 14 transistors, implemented using two GDI multiplexers and five GDI inverters.

## 6. Consolidated Performance Summary

| Parameter | Measured / Simulated Value |
|---|---:|
| Technology | 180 nm CMOS |
| Supply voltage | 1.8 V |
| Input frequency | 100 MHz |
| DIV2 frequency | 50 MHz |
| DIV2 duty cycle | 50% |
| DIV3 frequency | 33.3 MHz |
| DIV3 duty cycle | 33.3% |
| Total transistor count | 46 |
| Average power consumption | 73.27 µW |
| Average DIV2 propagation delay | 518.65 ps |
| Average DIV3 propagation delay | 459.45 ps |

## 7. Observations

- Both DIV2 and DIV3 outputs are generated concurrently from the common input clock.
- The MOD-2 section produces a 50% duty-cycle output.
- The MOD-3 section produces an approximately 33.3% duty-cycle output.
- Both measured average clock-to-output propagation delays are below 1 ns.
- The complete GDI prescaler uses 46 transistors.
- The measured average power consumption is 73.27 µW.

## 8. Scope of Evaluation

The reported results correspond to transistor-level transient simulation.

Physical layout, parasitic extraction and post-layout simulation are not included in these results.