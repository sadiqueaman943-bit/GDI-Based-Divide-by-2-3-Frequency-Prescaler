# Implementation and Verification Notes

## 1. Design Environment

The frequency prescaler was designed and simulated at transistor level using:

| Item | Details |
|---|---|
| Design tool | Cadence Virtuoso |
| Simulation | Transient analysis |
| Technology | 180 nm CMOS |
| Supply voltage | 1.8 V |
| Input clock frequency | 100 MHz |
| Input clock period | 10 ns |
| Logic style | Gate Diffusion Input (GDI) |

## 2. Circuit Implementation

The design is implemented using individual PMOS and NMOS transistors configured as GDI cells.

The main circuit blocks are:

- Two-transistor GDI multiplexer.
- Two-transistor GDI inverter.
- Two-transistor GDI AND gate.
- Fourteen-transistor master–slave D flip-flop.
- MOD-2 and MOD-3 frequency-divider sections.

The complete prescaler contains 46 transistors.

The GDI D flip-flop uses an internally generated complementary clock phase. It operates as a positive-edge-triggered master–slave flip-flop and requires a single external clock input.

## 3. Simulation Approach

Transient analysis is used to observe the time-domain behaviour of the circuit.

The input clock is configured with:

- Frequency: 100 MHz.
- Period: 10 ns.
- Voltage supply: 1.8 V.

The simulation waveforms are examined to verify the operation of the individual D flip-flop and the complete prescaler.

## 4. Functional Verification

The circuit operation is evaluated using the following checks:

### 4.1 D Flip-Flop

- Verify that the master stage is transparent during the LOW clock phase.
- Verify that the slave stage is transparent during the HIGH clock phase.
- Confirm that the output updates at the rising edge of the clock.
- Check the complementary output Q̅.

### 4.2 MOD-2 Counter

- Verify that the output toggles at every triggering edge of the inverted clock.
- Confirm an output frequency of 50 MHz for a 100 MHz input.
- Check for a 50% output duty cycle.

### 4.3 MOD-3 Counter

- Verify the state sequence 00 → 01 → 10 → 00.
- Check the DIV3 output at Q2.
- Confirm an output frequency of approximately 33.3 MHz.
- Check for a duty cycle of approximately 33.3%.

### 4.4 Combined Prescaler

- Verify simultaneous generation of DIV2 and DIV3.
- Confirm the expected output frequencies and duty cycles.
- Observe the output voltage waveforms.
- Measure clock-to-output propagation delays.

## 5. Verification Results

The transient simulation results demonstrate the intended frequency-division behaviour.

| Verification item | Expected result |
|---|---|
| D flip-flop triggering | Positive edge |
| MOD-2 output | 50 MHz |
| MOD-2 duty cycle | 50% |
| MOD-3 output | Approximately 33.3 MHz |
| MOD-3 duty cycle | Approximately 33.3% |
| Average power | 73.27 µW |
| Average DIV2 delay | 518.65 ps |
| Average DIV3 delay | 459.45 ps |

## 6. Design Scope and Limitations

The current implementation covers transistor-level circuit design and transient simulation.

The following activities are outside the completed scope:

- Physical layout design.
- Design Rule Check (DRC).
- Layout Versus Schematic (LVS).
- Parasitic extraction.
- Post-layout simulation.
- Maximum operating-frequency characterisation.

These can be considered as further development steps.

## 7. Future Improvements

Possible extensions to the design include:

1. Developing the physical layout of the complete prescaler.
2. Performing DRC and LVS verification.
3. Extracting parasitic capacitances and resistances.
4. Evaluating post-layout power and delay.
5. Characterising the maximum operating frequency.
6. Exploring additional programmable division ratios.