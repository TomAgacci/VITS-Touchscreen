# MicroResistors™

A transistor accepting ohm-level resistor chip which calculates to an accumulation like an abacus within the resistor array to a quantity relay.

(C) Maximillian C Smith

Licensed under Creative Commons Attribution-NonCommercial 4.0 International (CC BY-NC 4.0).

https://creativecommons.org/licenses/by-nc/4.0/

------------------------------------------

# VITS-Touchscreen
Vibtration Interrupt Touch Screens.
# MicroResistors™ VITS Encyclopedia

# VITS-OFFICAL STYLUS/UTENCIL
www.thingiverse.com/thing:6210580

## Vibration Interrupt Touch Screen
## Ultra-Low-Power Quantitative Stepper Driver

Revision: 0.9
Model: VITS-09
Technology: MicroResistors™
Architecture: Single-Transistor Resistive Array
Mathematics: Zero-Circle Quantitative Mathematics
License: CC BY-NC 4.0 International
Development Status: Experimental Engineering Reference

---

# TABLE OF CONTENTS

1. README
2. Technology Definition
3. Development History
4. Operating Principles
5. Generic Vibration Motor
6. Directional Touch Architecture
7. Internal Chip Architecture
8. MicroResistors™ Array
9. Electrical Specifications
10. Chip Pin Configuration
11. Quantity Relay
12. Zero-Circle Mathematics
13. Touch Parameters
14. Coordinate Accumulation
15. Reduction ROM
16. Frequency Stepper
17. Power Management
18. Semiconductor Geometry
19. Command-Line Engineering Engine
20. Electrical Simulation
21. Repository Structure
22. Fabrication Requirements
23. Manufacturing Instructions
24. Acceptance Testing
25. Engineering Limitations
26. Future Development
27. Terminology
28. References
29. Creative Commons License

---

# 1. README

MicroResistors™ VITS is an experimental electronic
architecture designed to interpret interruptions in
mechanical vibration and transfer quantitative
measurements to an external processor or controller.

VITS stands for:

    Vibration Interrupt Touch Screen

The architecture uses a generic piezoelectric motor
to generate mechanical vibration.

Directional vibration receivers measure changes
introduced by physical contact with the surface.

The MicroResistors™ chip provides:

- Single-transistor excitation control.
- Resistive quantitative arrays.
- Frequency stepping.
- Passive directional Quantity Relays.
- Low-power peripheral operation.
- External processor accumulation.
- Compatibility with calibrated acoustic sensing.

The VITS chip does not require an internal CPU,
arithmetic processor, RAM, ROM or ADC.

The host processor is responsible for:

- Timing.
- Receiver conditioning.
- Interrupt detection.
- Quantity accumulation.
- Coordinate calculation.
- Calibration.
- Reduction ROM operations.

The fundamental design principle is:

    THE CHIP RELAYS THE QUANTITY.
    THE PROCESSOR ACCUMULATES THE QUANTITY.

The semiconductor architecture is intended to operate
as a low-power peripheral below the overall system's
power budget.

The fabrication scope of this repository is limited
to the VITS semiconductor driver.

It does not include manufacturing of:

- Glass.
- Touchscreen housings.
- Mechanical frames.
- Display panels.
- External vibration motors.
- External receiver assemblies.

A generic piezoelectric vibration motor is specified
for electrical compatibility.

---

# 2. TECHNOLOGY DEFINITION

MicroResistors™ is a proposed family of quantitative
electronic circuits utilizing resistive elements
to represent, accumulate, transform and relay
numerical quantities.

A MicroResistors™ implementation may contain:

- A single shared transistor.
- Multiple transistors.
- Resistive arrays.
- Conductance arrays.
- Quantity Relays.
- Quantitative registers.
- External accumulators.
- Reduction ROM interfaces.
- Analog or digital interfaces.

The fundamental architecture can utilize one
transistor for an entire resistor array.

However, the MicroResistors™ technology designation
is not restricted to single-transistor circuits.

Individual resistor selection requires a connection,
mask strap, switch or other selection mechanism.

A shared transistor does not independently select
individual resistors without additional circuitry.

## 2.1 Resistive quantity

Electrical resistance:

    R = V / I

Electrical conductance:

    G = 1 / R

Electrical current:

    I = V * G

## 2.2 Parallel accumulation

For a parallel resistor array:

    G_TOTAL = G1 + G2 + G3 + ... + Gn

Equivalent resistance:

    R_TOTAL = 1 / G_TOTAL

Total current:

    I_TOTAL = V * G_TOTAL

Conductance may be used to represent numerical
quantities.

## 2.3 Quantitative resistor encoding

An illustrative encoding is:

    R(n) = 100 / n

At a reference voltage of 10 millivolts:

| Quantity | Resistance | Current |
|----------|-----------:|--------:|
| 0 | Open | 0 mA |
| 1 | 100 Ω | 0.1 mA |
| 2 | 50 Ω | 0.2 mA |
| 3 | 33.333 Ω | 0.3 mA |
| 4 | 25 Ω | 0.4 mA |
| 5 | 20 Ω | 0.5 mA |
| 6 | 16.667 Ω | 0.6 mA |
| 7 | 14.286 Ω | 0.7 mA |
| 8 | 12.5 Ω | 0.8 mA |
| 9 | 11.111 Ω | 0.9 mA |
| 10 | 10 Ω | 1.0 mA |

These values illustrate resistive arithmetic.

They are not the resistor values used in the
ultra-low-power VITS-09 driver.

Low resistance by itself does not imply low
power consumption.

---

# 3. DEVELOPMENT HISTORY

## VITS-01

Initial integrated touchscreen processor.

- Internal coordinate processing.
- Internal ADC.
- Internal memory.
- Four receiver channels.
- Initial 20 mW active power target.

## VITS-02 UL

External accumulation architecture.

- Removed internal processor.
- Removed internal coordinate accumulation.
- Introduced external Reduction ROM.
- Initial 50 µW active core target.

## VITS-03 ULP

Subthreshold low-power architecture.

- Nominal 0.5 V core target.
- 2.5 µW active core target.
- 10 nW standby target.

These targets were not physically validated.

## VITS-04 NLP

Nano-low-power passive architecture.

- Removed internal oscillator.
- Removed continuous clock generation.
- Passive Quantity Relay.
- 30 nW relay-only stretch target.
- 300 pW standby stretch target.

These targets remain unverified.

## VITS-05

Single-transistor motor driver prototype.

- Generic PZT vibration motor.
- Shared NMOS transistor.
- Eight resistive elements.
- Host-controlled frequency stepping.

## VITS-06

Chip-only engineering specification.

- Eight-terminal package.
- External motor interface.
- Semiconductor fabrication requirements.
- Electrical schematic.
- Manufacturing acceptance tests.

## VITS-07

Engineering repository.

- Editable SVG schematic.
- SPICE reference circuit.
- Resistor array specification.
- Host interface code.
- Sixteen ideal RC electrical test cases.

## VITS-08

Zero-Circle command-line engineering edition.

- Custom Python engineering engine.
- Rectilinear semiconductor placement.
- Abstract GDSII generation.
- Rational numerical simulation.
- 144 ideal electrical test cases.

## VITS-09

Four-directional Quantity Relay architecture.

- X− receiver.
- X+ receiver.
- Y− receiver.
- Y+ receiver.
- Twelve-terminal package.
- Independent directional outputs.
- Corrected coordinate orientation.
- External quantitative accumulation.

VITS-09 supersedes conflicting specifications
from previous revisions.

---

# 4. OPERATING PRINCIPLES

The VITS driver supplies a stepped-frequency
electrical signal to a piezoelectric actuator.

The actuator produces mechanical vibrations.

Contact with the vibrating surface changes its
acoustic response.

Possible measurable changes include:

- Vibration amplitude.
- Signal phase.
- Mechanical damping.
- Resonance frequency.
- Transmission response.
- Reflected acoustic energy.

Directional receivers transfer these changes to
the MicroResistors™ Quantity Relay channels.

The host processor accumulates the measurements
and estimates the contact position.

## 4.1 System architecture

```text

           HOST CLOCK
                |
      MICRORESISTORS ARRAY
                |
         SHARED TRANSISTOR
                |
        VIBRATION DRIVER
                |
          GENERIC PZT
                |
        VIBRATION RESPONSE
                |
          CONTACT EVENT
                |
       DIRECTIONAL RECEIVERS
                |
          QUANTITY RELAYS
                |
          HOST PROCESSOR
                |
      QUANTITY ACCUMULATOR
                |
          REDUCTION ROM
                |
          X/Y POSITION

```

---

# 5. GENERIC VIBRATION MOTOR

## 5.1 Motor classification

Motor Type:

    Piezoelectric Ultrasonic Actuator

Designation:

    MR-PZT-0303

The actuator is not a conventional rotating motor.

It contains no required:

- Rotating shaft.
- Bearings.
- Gearbox.
- Rotor.
- Electromagnetic commutator.

Electrical excitation causes microscopic mechanical
deformation of the piezoelectric material.

## 5.2 Proposed motor parameters

| Parameter | Specification |
|-----------|---------------|
| Material | PZT ceramic |
| Length | 3.00 mm target |
| Width | 3.00 mm target |
| Thickness | 0.30 mm target |
| Terminals | 2 |
| Capacitance | 100–500 pF nominal model |
| Frequency | 20–55 kHz experimental |
| Excitation | 0.3–3.3 V initial test range |
| Motor type | Solid-state vibration actuator |
| Moving assembly | None |
| Drive method | Pulsed excitation |

Actual motor compatibility depends on measured
impedance, resonance, mechanical loading and
manufacturer voltage ratings.

The generic motor is external to the VITS chip.

---

# 6. DIRECTIONAL TOUCH ARCHITECTURE

The proposed directional architecture preserves
the orientation of the original VITS drawing.

```text

                         X-
                        RX1
                         |
            =========================
           |                         |
           |                         |
 Y+ RX4 ---|          TOUCH          |--- RX3 Y-
           |                         |       |
           |                         |      PZT
            =========================        |
                         |                VITS-09
                        RX2                  |
                         X+              PROCESSOR

```

Directional assignments:

- X− is the upper direction.
- X+ is the lower direction.
- Y+ is the left direction.
- Y− is the right direction.

The two opposing rails represent mechanical
vibration transmission regions.

The four receiver channels are independent
measurement inputs.

A single vibration measurement alone does not
normally provide enough information to uniquely
calculate two-dimensional contact coordinates.

Actual directional responses require calibration.

---

# 7. INTERNAL CHIP ARCHITECTURE

```text

      MICRORESISTORS(TM) VITS-09
     ___________________________________
    |                                   |
    |       RESISTOR ARRAY              |
    |                                   |
    | R1 R2 R3 R4 R5 R6 R7 R8          |
    |  |  |  |  |  |  |  |  |          |
    |  +--+--+--+--+--+--+--+          |
    |              |                    |
    |             TX                    |
    |              |                    |
    |            RDIS                   |
    |              |                    |
STEP|--RG-------- Q1                    |
    |              |                    |
    |             GND                   |
    |                                   |
 RX1|--------R9--------------------QX- |
 RX2|--------R10-------------------QX+ |
 RX3|--------R11-------------------QY- |
 RX4|--------R12-------------------QY+ |
    |___________________________________|

```

Functional components:

- Eight excitation array resistors.
- Four passive directional relay resistors.
- Three auxiliary bias and control resistors.
- One shared excitation transistor.

Total functional resistors:

    15

Process-required ESD protection and semiconductor
support circuitry are additional to this count.

---

# 8. MICRORESISTORS ARRAY

## 8.1 Excitation array

The resistor array is connected between VEXC and TX.

```text

 VEXC
   |
   +-- STRAP 1 -- R1  8000 Ω --+
   +-- STRAP 2 -- R2  4000 Ω --+
   +-- STRAP 3 -- R3  2667 Ω --+
   +-- STRAP 4 -- R4  2000 Ω --+
   +-- STRAP 5 -- R5  1600 Ω --+
   +-- STRAP 6 -- R6  1333 Ω --+
   +-- STRAP 7 -- R7  1143 Ω --+
   +-- STRAP 8 -- R8  1000 Ω --+
                               |
                              TX
                               |
                             RDIS
                               |
                              Q1
                               |
                              GND

```

The standard low-power configuration enables R1
only.

R2 through R8 are optional manufacturing
configuration branches.

| Reference | Resistance | Relative Weight |
|-----------|-----------:|----------------:|
| R1 | 8000 Ω | 1 |
| R2 | 4000 Ω | 2 |
| R3 | 2667 Ω | 3 |
| R4 | 2000 Ω | 4 |
| R5 | 1600 Ω | 5 |
| R6 | 1333 Ω | 6 |
| R7 | 1143 Ω | 7 |
| R8 | 1000 Ω | 8 |

Maximum nominal conductance quantity:

    Q_TOTAL = 36

Approximate resistance with all branches enabled:

    R_TOTAL = 222.2 Ω

Enabling additional branches increases available
charging current but also increases power.

The manufacturing straps are fixed after
fabrication unless runtime switching circuitry
is added.

## 8.2 Auxiliary resistors

| Reference | Resistance | Function |
|-----------|-----------:|----------|
| R9 | 1000 Ω | X− relay |
| R10 | 1000 Ω | X+ relay |
| R11 | 1000 Ω | Y− relay |
| R12 | 1000 Ω | Y+ relay |
| RDIS | 100 Ω | Discharge limiting |
| RG | 1000 Ω | Gate limiting |
| RPD | 10 MΩ | Gate pull-down |

---

# 9. ELECTRICAL SPECIFICATIONS

| Parameter | Proposed Specification |
|-----------|------------------------|
| Chip model | VITS-09 |
| Semiconductor process | Mature mixed-signal CMOS |
| Initial process target | 180 nm or equivalent |
| Package target | 2 × 2 mm |
| Terminal count | 12 |
| Shared excitation transistor | 1 |
| Excitation resistors | 8 |
| Directional relay resistors | 4 |
| Auxiliary resistors | 3 |
| Total resistors | 15 |
| Excitation voltage | 0.3–3.3 V |
| Host gate voltage | 0–3.3 V |
| Excitation frequency | 20–55 kHz |
| Frequency steps | 8 |
| Internal oscillator | None |
| Internal RAM | None |
| Internal ROM | None |
| Internal CPU | None |
| Internal ADC | None |
| Internal accumulator | None |
| Quantity Relay | Passive analog |
| Coordinate processor | External |
| Relay power target | 30 nW, unverified |

The proposed package and process parameters are
engineering targets rather than approved
manufacturing dimensions.

---

# 10. CHIP PIN CONFIGURATION

```text

                 TOP VIEW

            __________________
           |                  |
    VEXC  1|*               12| GND
    STEP  2|                11| QY+
      TX  3| MicroResistors 10| QY-
     RX1  4|    VITS-09      9| QX+
     RX2  5|                 8| QX-
     RX3  6|_________________7| RX4

```

| Pin | Name | Function |
|----:|------|----------|
| 1 | VEXC | Switched excitation supply |
| 2 | STEP | Host frequency signal |
| 3 | TX | Motor excitation output |
| 4 | RX1 | X− receiver |
| 5 | RX2 | X+ receiver |
| 6 | RX3 | Y− receiver |
| 7 | RX4 | Y+ receiver |
| 8 | QX− | X− Quantity Relay |
| 9 | QX+ | X+ Quantity Relay |
| 10 | QY− | Y− Quantity Relay |
| 11 | QY+ | Y+ Quantity Relay |
| 12 | GND | Common ground |

This pin assignment is logical.

Final pad dimensions, package pitch, ESD structures
and supply-domain requirements must be determined
during semiconductor engineering.

---

# 11. QUANTITY RELAY

The Quantity Relay is a passive electrical signal
transfer mechanism.

It connects each conditioned directional receiver
to its corresponding host input.

```text

 RX1 ---- R9  ---- QX-
 RX2 ---- R10 ---- QX+
 RX3 ---- R11 ---- QY-
 RX4 ---- R12 ---- QY+

```

Each channel is independent.

The Quantity Relay does not independently:

- Calculate coordinates.
- Detect digital interrupts.
- Store numerical values.
- Perform arithmetic.
- Amplify the input signal.

These functions are provided by the host.

## 11.1 Ideal relay transfer

For a series relay resistor and host input load:

    GAIN = R_HOST / (R_HOST + R_RELAY)

Example:

    R_HOST  = 10,000,000 Ω
    R_RELAY =      1,000 Ω

    GAIN = 0.999900009999

Ideal DC voltage transfer:

    99.990%

Actual AC transfer also depends on source
impedance, input capacitance and pad leakage.

---

# 12. ZERO-CIRCLE MATHEMATICS

For this implementation, Zero-Circle Mathematics
is defined as a rectilinear numerical engineering
method utilizing:

- Addition.
- Subtraction.
- Multiplication.
- Division.
- Rational arithmetic.
- Integer-grid geometry.
- Discrete numerical time steps.

The custom simulation engine does not require:

- Circular geometry.
- Trigonometric functions.
- Exponential functions.
- Commercial semiconductor design software.

## 12.1 Coordinate quantities

    QX = X_PLUS + X_MINUS

    QY = Y_PLUS + Y_MINUS

## 12.2 Differential quantities

    DX = (X_PLUS - X_MINUS) / QX

    DY = (Y_PLUS - Y_MINUS) / QY

Ideal differential ranges:

    -1 <= DX <= +1

    -1 <= DY <= +1

Zero denominators indicate an invalid coordinate
estimate.

## 12.3 Display coordinate conversion

For a 640 by 480 logical coordinate system:

    U = ROUND(639 * (1 - DY) / 2)

    V = ROUND(479 * (1 + DX) / 2)

Where:

    U = Horizontal display coordinate
    V = Vertical display coordinate

The inversion of DY preserves the original
directional drawing.

## 12.4 Direct quantity reduction

The equations may also be reduced to:

    U = ROUND(639 * Y_MINUS / QY)

    V = ROUND(479 * X_PLUS / QX)

This reduces the number of arithmetic operations.

These equations assume calibrated directional
weights proportional to the intended coordinate.

Raw acoustic measurements do not automatically
satisfy that assumption.

---

# 13. TOUCH PARAMETERS

| Parameter | Proposed Target |
|-----------|-----------------|
| Contact type | Finger or passive utensil |
| Contact force test range | 0.1–3 N |
| Contact diameter test range | 1–15 mm |
| Measurement directions | 4 |
| Detection threshold | 5× baseline noise |
| Release threshold | 3× baseline noise |
| Detection confirmation | 2 scans |
| Release confirmation | 2 scans |
| Initial accuracy goal | 5 mm RMS |
| Extended accuracy goal | 1 mm RMS |
| Coordinate format | 16-bit per axis |
| Logical display format | 640×480 |
| Multi-touch | Not validated |
| Pressure measurement | Not validated |

The contact force and diameter values are
experimental test ranges, not guaranteed
detection specifications.

Finger and utensil materials can have different
mechanical effects on vibration propagation.

Each supported contact type requires validation.

---

# 14. COORDINATE ACCUMULATION

The processor receives four directional quantities
at each excitation frequency.

For eight frequencies:

    4 directions * 8 frequencies = 32 measurements

The host may accumulate normalized disturbance
measurements.

For each receiver and frequency:

    D = ABS(MEASURED - BASELINE)

The total disturbance quantity is:

    Q_TOTAL = SUM(D)

For a complete measurement scan:

    Q_TOTAL = SUM(DIRECTION, FREQUENCY)

The host compares the measured disturbance against
its calibrated noise and touch thresholds.

## 14.1 Host reference implementation

```python
def coordinates(xminus, xplus, yminus, yplus):
    from math import isfinite

    values = (xminus, xplus, yminus, yplus)

    if any(not isfinite(v) or v < 0
           for v in values):
        return None

    qx = xminus + xplus
    qy = yminus + yplus

    if qx <= 0 or qy <= 0:
        return None

    u = round(639 * yminus / qy)
    v = round(479 * xplus / qx)

    return u, v
```

This is an ideal directional interpolation
implementation.

A production implementation requires measured
acoustic calibration and ambiguity rejection.

---

# 15. REDUCTION ROM

Reduction ROM is located on the host processor
or controller.

Its purpose is to interpret and reduce the
directional measurements.

Potential Reduction ROM contents:

- Baseline vibration measurements.
- Frequency response profiles.
- Contact calibration maps.
- Directional correction values.
- Temperature correction values.
- Coordinate lookup tables.
- Noise thresholds.
- Contact rejection parameters.

## 15.1 Calibration procedure

1. Capture untouched vibration measurements.
2. Record measurements at known touch locations.
3. Repeat with multiple contact sizes.
4. Repeat with multiple contact forces.
5. Repeat using supported utensil materials.
6. Store normalized directional fingerprints.
7. Compare unknown contacts with stored data.
8. Reject ambiguous or low-confidence matches.
9. Validate against independent test locations.
10. Calculate measured position error.

One possible fingerprint comparison is:

    ERROR = SUM(ABS(MEASURED - REFERENCE))

The reference with the smallest acceptable error
becomes the estimated location.

This method does not require trigonometry.

Reduction ROM data must originate from actual
measurements of the intended sensing assembly.

---

# 16. FREQUENCY STEPPER

The host supplies the stepped-frequency signal.

| Step | Frequency | Period |
|-----:|----------:|-------:|
| 0 | 20 kHz | 50.000 µs |
| 1 | 25 kHz | 40.000 µs |
| 2 | 30 kHz | 33.333 µs |
| 3 | 35 kHz | 28.571 µs |
| 4 | 40 kHz | 25.000 µs |
| 5 | 45 kHz | 22.222 µs |
| 6 | 50 kHz | 20.000 µs |
| 7 | 55 kHz | 18.182 µs |

Initial burst length:

    16 cycles per frequency

Complete sweep:

    Approximately 3.797 ms

This excludes receiver settling, acquisition,
frequency transitions and processing overhead.

The resistor array regulates current and charging.

It does not independently generate the stepping
frequency in VITS-09.

---

# 17. POWER MANAGEMENT

## 17.1 Operating modes

### Sleep

- Excitation supply disconnected.
- STEP held low.
- Passive relay available if host conditions permit.
- Power depends on leakage and pad architecture.

### Standby

- Short periodic vibration scans.
- Initial 1% excitation duty target.
- Reduced average excitation power.
- Increased contact detection latency.

### Tracking

- Increased scan frequency.
- Initial 25–50% excitation duty target.
- Continuous host coordinate processing.

## 17.2 Duty-cycle limitations

At 1% duty:

    Scan interval approximately 380 ms

Two-scan detection confirmation may take
approximately 760 ms in the worst case,
before additional processing overhead.

At 25% duty:

    Maximum theoretical rate approximately 66 Hz

At 50% duty:

    Maximum theoretical rate approximately 132 Hz

A 120 Hz report rate cannot be maintained with
the specified full sweep at 1% excitation duty.

## 17.3 Resistive power

Electrical power:

    P = V * I

Resistor power:

    P = V * V / R

For 0.3 V and 8000 Ω:

    P = 0.09 / 8000

    P = 11.25 µW

At approximately 50% conducting duty:

    P_AVERAGE_ACTIVE = 5.625 µW

At 1% excitation burst duty:

    P_AVERAGE = 56.25 nW

This is an approximate resistive contribution,
not complete system consumption.

## 17.4 Capacitive excitation

Approximate full-swing capacitive switching power:

    P = C * V * V * F

For:

    C = 500 pF
    V = 0.3 V
    F = 40,000 Hz

Estimated power rate:

    P = 1.8 µW

Actual consumption depends on the driver waveform
and actuator impedance.

Do not double-count this contribution when the
total supply energy is already measured.

## 17.5 Power objectives

| Function | Status |
|----------|--------|
| Passive relay | Minimal loading objective |
| Relay-only 30 nW | Unverified stretch target |
| Standby 300 pW | Unverified historical target |
| Excitation power | Load and voltage dependent |
| Host power | External |
| Total chip power | Requires physical measurement |

The design does not claim that the entire motor
driver operates at 30 nW.

---

# 18. SEMICONDUCTOR GEOMETRY

Proposed package envelope:

    2000 µm × 2000 µm

The initial geometric representation uses:

- Rectangular resistor regions.
- Orthogonal conductors.
- Rectangular transistor placement.
- Rectangular terminal regions.
- Integer-grid coordinates.

## 18.1 Conceptual floorplan

```text

 +---------------------------------------+
 |            VITS-09                    |
 |                                       |
 |   +-------------------------------+   |
 |   | MICRORESISTORS ARRAY          |   |
 |   | R1 R2 R3 R4 R5 R6 R7 R8       |   |
 |   +-------------------------------+   |
 |                                       |
 |          +----------------+           |
 |          | SHARED NMOS Q1 |           |
 |          +----------------+           |
 |                                       |
 |   +-------------------------------+   |
 |   | QX-  QX+  QY-  QY+           |   |
 |   | FOUR QUANTITY RELAYS         |   |
 |   +-------------------------------+   |
 |                                       |
 +---------------------------------------+

```

This floorplan is an abstract component placement.

It is not a routed semiconductor layout.

## 18.2 Abstract geometry layers

| Layer | Conceptual Function |
|------:|---------------------|
| 1 | Terminal regions |
| 2 | Conductive routing regions |
| 3 | Resistive component regions |
| 4 | Transistor placement region |

These layer numbers are arbitrary engineering
reference identifiers.

They are NOT approved foundry mask layer numbers.

Real manufacturing requires the selected process
layer definitions.

---

# 19. COMMAND-LINE ENGINEERING ENGINE

The VITS engineering engine is designed to run
from a standard command-line environment.

No external electronic design automation package
is required for the simplified numerical model.

## 19.1 Windows command file

Filename:

    build.cmd

```bat
@echo off
cd /d "%~dp0"

py -3 build.py

if errorlevel 1 exit /b 1

py -3 host\coordinates.py

exit /b %errorlevel%
```

## 19.2 Numerical method

The custom engine uses discrete time-step
integration.

For a switched resistor-capacitor circuit:

    C * (V_NEXT - V_PREVIOUS) / DT
        =
    (VEXC - V_NEXT) / RARRAY
        -
    V_NEXT * GDIS

Rearranged:

    V_NEXT =
    (
        (C / DT) * V_PREVIOUS
        +
        VEXC / RARRAY
    )
    /
    (
        C / DT
        +
        1 / RARRAY
        +
        GDIS
    )

Where:

    GDIS = 1 / RDIS when conducting

    GDIS = 0 when disconnected

The model uses rational arithmetic and discrete
voltage quantization.

---

# 20. ELECTRICAL SIMULATION

## 20.1 Simulation configuration

| Parameter | Value |
|-----------|-------|
| Frequencies | 8 |
| Capacitance values | 100 and 500 pF |
| Excitation voltages | 0.3, 1.0, 3.3 V |
| Discharge resistance | 100, 300, 600 Ω |
| Steps per cycle | 256 |
| Cycles per measurement | 16 |
| Total test combinations | 144 |

## 20.2 Executed results

| Test | Result |
|------|--------|
| Electrical cases | 144 |
| Passed | 144 |
| Failed | 0 |
| Minimum ideal output swing | 83.246% |
| Ideal coordinate convention | Passed |
| Reference relay DC transfer | 99.990% |

Pass criterion:

    Minimum output swing >= 80% of VEXC

These results apply exclusively to the simplified
ideal switched-RC model.

They do not establish:

- Semiconductor transistor performance.
- Actual acoustic vibration amplitude.
- Touch detection sensitivity.
- Physical coordinate accuracy.
- Nanowatt leakage.
- Foundry compatibility.

---

# 21. REPOSITORY STRUCTURE

```text

VITS09_Encyclopedia/
|
|-- ENCYCLOPEDIA.md
|-- build.cmd
|-- build.py
|
|-- fabrication/
|   |
|   |-- README.md
|   |-- array.svg
|   |-- floorplan.svg
|   |-- pins.csv
|   |-- resistors.csv
|   |-- vits09.lib
|   |-- bench.cir
|
|-- host/
|   |
|   |-- coordinates.py
|
|-- output/
|   |
|   |-- report.json
|   |-- sweep.csv
|
|-- archive/
    |
    |-- MicroResistors_VITS07_Repository.zip
    |-- MicroResistors_VITS08_CMD.zip

```

## 21.1 File descriptions

| File | Purpose |
|------|---------|
| ENCYCLOPEDIA.md | Master engineering documentation |
| build.cmd | Windows command launcher |
| build.py | Mathematical simulation engine |
| array.svg | Editable electrical schematic |
| floorplan.svg | Abstract chip placement |
| pins.csv | Terminal assignments |
| resistors.csv | Resistor specifications |
| vits09.lib | Generic electrical netlist |
| bench.cir | Reference SPICE testbench |
| coordinates.py | Host coordinate calculations |
| report.json | Numerical verification report |
| sweep.csv | Electrical simulation results |

---

# 22. FABRICATION REQUIREMENTS

The proposed VITS-09 chip requires semiconductor
manufacturing rather than conventional machining.

The initial process target is a mature
low-leakage mixed-signal CMOS process.

Nominal process:

    180 nm or equivalent

A fabricator must determine:

- Semiconductor substrate.
- Transistor channel dimensions.
- Oxide thickness.
- Well structures.
- Implant regions.
- Resistor sheet resistance.
- Conductive layer dimensions.
- Contact structures.
- Via structures.
- Metal interconnections.
- Electrical isolation.
- ESD protection.
- Bonding pad dimensions.
- Package terminal arrangement.

The mathematical layout can be generated using
custom software.

However, actual manufacturing dimensions must
come from the selected fabrication process.

## 22.1 Resistor geometry equation

For a simplified uniform resistive film:

    R = R_SHEET * LENGTH / WIDTH

Rearranged:

    LENGTH = R * WIDTH / R_SHEET

Where:

    R_SHEET = Resistance per square
    LENGTH  = Resistive region length
    WIDTH   = Resistive region width

Actual implementation must account for contact
resistance, end effects, process tolerances and
temperature coefficients.

## 22.2 Transistor geometry

The shared transistor must be sized according to:

- Required discharge current.
- Maximum on-resistance.
- Gate voltage.
- Leakage current.
- Gate capacitance.
- Operating temperature.
- Process-specific device models.

The transistor must not be fabricated using
arbitrary abstract rectangle dimensions.

## 22.3 Required final manufacturing files

| File | Description |
|------|-------------|
| vits09.gds | Final verified silicon layout |
| vits09.spice | Process-specific electrical netlist |
| vits09_extracted.spice | Extracted parasitic netlist |
| bonding_map | Final package bonding instructions |
| layer_map | Approved foundry mask layer definitions |
| drc_report | Design rule verification |
| lvs_report | Layout-versus-schematic verification |
| erc_report | Electrical rule verification |
| power_report | Process-specific power simulation |
| fabrication_manifest | Manufacturing file inventory |

These are required final deliverables.

They are not claimed to exist as verified,
fabrication-ready files in Revision 0.9.

Historical abstract GDSII files must not be
used directly for mask production.

---

# 23. MANUFACTURING INSTRUCTIONS

## Stage 1: Process selection

Select a compatible low-leakage CMOS process.

Obtain its electrical device models, resistor
specifications and physical design rules.

## Stage 2: Electrical implementation

Implement:

- One shared NMOS excitation transistor.
- Eight resistive array branches.
- Four passive Quantity Relays.
- Three auxiliary resistors.
- Required pad and isolation structures.

## Stage 3: Semiconductor layout

Translate the circuit into:

- Physical transistor regions.
- Physical resistor regions.
- Contacts.
- Vias.
- Metal interconnections.
- Bonding pads.

## Stage 4: Electrical verification

Verify:

- Transistor conduction.
- Resistor tolerance.
- Switching response.
- Supply-domain compatibility.
- Receiver loading.
- Gate energy.
- Standby leakage.
- Pad protection.
- Operating temperature.

## Stage 5: Physical verification

Complete:

- Design Rule Checking.
- Layout Versus Schematic verification.
- Electrical Rule Checking.
- Parasitic extraction.
- Process-corner simulation.

## Stage 6: Wafer fabrication

Release the verified process-specific masks
to the semiconductor manufacturer.

## Stage 7: Packaging

Package the fabricated die using an approved
terminal configuration.

Initial package target:

    12 terminals
    2 mm × 2 mm

## Stage 8: Electrical testing

Measure packaged samples.

Verify functionality before production release.

---

# 24. ACCEPTANCE TESTING

| Test | Acceptance Objective |
|------|----------------------|
| Frequency stepping | All eight frequencies correct |
| TX switching | Repeatable output waveform |
| Output swing | Initial 80% target |
| Resistor array | Within approved process tolerance |
| Directional outputs | Independent signal transfer |
| Relay loading | Within host input requirements |
| Crosstalk | Measured and acceptable |
| Standby leakage | Measured |
| Excitation power | Measured |
| Gate power | Measured |
| Motor compatibility | Verified with actual actuator |
| Touch detection | Verified against baseline noise |
| Coordinate accuracy | Initial 5 mm RMS target |
| DRC | Pass required |
| LVS | Pass required |
| ERC | Pass required |

Physical manufacturing acceptance requires
measured semiconductor samples.

---

# 25. ENGINEERING LIMITATIONS

The MicroResistors™ VITS architecture is an
experimental engineering design.

It is not currently represented as:

- A commercially released semiconductor.
- A physically validated nanowatt driver.
- A fabrication-approved integrated circuit.
- A guaranteed exact-coordinate touchscreen.
- A validated multi-touch sensor.
- A patented technology.

The numerical engine demonstrates idealized
electrical behavior.

Physical semiconductor performance requires
actual manufacturing-process parameters.

A conventional machinist cannot manufacture
a working CMOS transistor solely by milling
the conceptual chip geometry.

The abstract geometry is intended for
engineering development, not direct fabrication.

---

# 26. FUTURE DEVELOPMENT

Potential future MicroResistors™ implementations:

## VITS-10

Process-specific transistor and resistor layout.

## VITS-11

Low-leakage directional relay optimization.

## VITS-12

Calibrated acoustic fingerprint processing.

## VITS-16

Expanded directional receiver architecture.

## VITS-Q

Quantitative peripheral interface for external
Reduction ROM systems.

## MR-QPU

MicroResistors™ Quantitative Processing Unit.

These designations represent proposed future
development concepts, not existing products.

---

# 27. TERMINOLOGY

## MicroResistors™

Proposed resistive quantitative electronic
technology family.

## VITS

Vibration Interrupt Touch Screen.

## PZT

Lead zirconate titanate piezoelectric material.

## Quantity Relay

Passive or active circuitry that transfers a
measured electrical quantity.

## Quantity Accumulator

External arithmetic mechanism that combines
measured quantities.

## Reduction ROM

External lookup, calibration and numerical
reduction mechanism.

## Zero-Circle Mathematics

The rectilinear and rational numerical approach
used by this implementation.

## Stepper Driver

A frequency-stepping excitation driver.

It does not refer to a conventional rotary
stepper motor driver.

## VEXC

External switched excitation supply.

## GDSII

A geometric semiconductor layout exchange format.

## DRC

Design Rule Checking.

## LVS

Layout Versus Schematic verification.

## ERC

Electrical Rule Checking.

## PDK

Process Design Kit.

---

# 28. REFERENCES

## Acoustic touch sensing

Adaptability of Ultrasonic Lamb Wave Touchscreen
to the Variations in Touch Force and Touch Area.

Sensors, 2021.

https://www.mdpi.com/1424-8220/21/5/1736

## Reference discrete NMOS

Nexperia 2N7002 MOSFET datasheet.

https://assets.nexperia.com/documents/data-sheet/2N7002.pdf

The discrete reference is not a process-qualified
integrated transistor model.

## Electrical simulation reference

ngspice documentation.

https://ngspice.sourceforge.io/docs.html

The custom Zero-Circle numerical engine does
not require ngspice for its simplified RC model.

## Engineering principles

- Ohm's law.
- Kirchhoff's current law.
- Resistive conductance.
- Capacitive charging.
- Piezoelectric transduction.
- Differential signal measurement.
- Rational numerical integration.
- Rectilinear semiconductor geometry.

---

# 29. CREATIVE COMMONS LICENSE

## Creative Commons Attribution-NonCommercial
## 4.0 International

SPDX-License-Identifier: CC-BY-NC-4.0

Copyright © 2026 [Rights Holder]

MicroResistors™ VITS Engineering Encyclopedia

Except where otherwise indicated, the original
documentation, diagrams and other eligible
original materials in this work are licensed
under the Creative Commons Attribution-
NonCommercial 4.0 International License.

## You are free to:

### Share

Copy and redistribute the material in any
medium or format.

### Adapt

Remix, transform and build upon the material.

These freedoms are subject to the terms of
the applicable Creative Commons license.

## License conditions

### Attribution

Appropriate credit must be provided.

A link to the license must be included.

Changes to the original material must be
identified.

Attribution must not imply endorsement by
the original rights holder.

### NonCommercial

The licensed material may not be used for
commercial purposes as defined by the license.

Commercial permissions may be obtained
separately from the applicable rights holder.

### No additional restrictions

Additional legal terms or technological
restrictions must not prevent recipients from
exercising the rights granted by the license.

## Trademark and patent notice

The Creative Commons license does not grant
trademark or patent rights.

The MicroResistors™ designation is retained
as a proposed technology identifier.

Use of the trademark designation does not
establish registration or patent protection.

## Third-party materials

Third-party specifications, components,
datasheets and referenced works remain subject
to their respective ownership and license terms.

## Software and hardware notice

Creative Commons licenses are primarily intended
for creative works and documentation.

Separate software or hardware licensing terms
may be appropriate for source code, executable
programs and semiconductor design files.

The license applies only to rights that the
licensor is authorized to grant.

## Disclaimer

The engineering material is experimental.

No guarantee of manufacturing compatibility,
commercial suitability, electrical performance,
touch accuracy or fitness for a particular
purpose is provided.

The applicable Creative Commons legal code
governs licensing rights and obligations.

## Official license

License designation:

    CC BY-NC 4.0

Official license summary:

https://creativecommons.org/licenses/by-nc/4.0/

Official legal code:

https://creativecommons.org/licenses/by-nc/4.0/legalcode

This notice is a summary and identification
of the selected license, not a replacement
for its official legal code.

---

# END OF ENCYCLOPEDIA

MicroResistors™ VITS-09

Single-Transistor Resistive Excitation
Directional Quantity Relay
External Quantitative Accumulation
Zero-Circle Mathematical Engineering

Creative Commons Attribution-NonCommercial
4.0 International

CC BY-NC 4.0

---
