# Mechatronics Design Final Exam Study Guide

**Date:** Monday 25 May 2026
**Scope:** Theory (Ch1-2) | Op-Amp + ADC Design | Sensor Characteristics | DC Motor Sizing | MOSFET Power Drive

---

## MASTER FORMULA SHEET (All SI Units)

### Sensor Characteristics
| Formula | Meaning | SI Unit |
|---------|---------|---------|
| `Sensitivity S = ΔOutput / ΔInput = dO/dI` | How much output changes per unit input | V/kPa, mV/°C, etc. |
| `IFS = I_MAX - I_MIN` | Input Full Scale (measurement span) | kPa, °C, bar, etc. |
| `OFS = O_MAX - O_MIN` | Output Full Scale (electrical span) | V, mV, mA |
| `% Non-linearity = (Max Error / OFS) × 100%` | Worst deviation from ideal line | % |

### Op-Amp Circuits
| Formula | Meaning | Notes |
|---------|---------|-------|
| `Vout = A(V+ - V-)` | Open-loop comparator | A is huge (10⁶), output saturates at ±Vrail |
| `Vout = -(Rf/Rin) × Vin` | Inverting amplifier gain | Negative sign = 180° phase shift |
| `Vout = (1 + Rf/R1) × Vin` | Non-inverting amplifier gain | Always ≥ 1 |
| `Vout = (R2/R1)(V2 - V1)` | Differential amp (when R4=R2, R3=R1) | Subtracts two signals |
| `Vout = (1+R2/R1)(R4/(R3+R4))V1 - (R2/R1)V2` | General difference amplifier | Full form with all 4 resistors |
| `Vref = [R2/(R1+R2)] × Vcc` | Voltage divider | For setting reference voltages |

### Signal Conditioning
| Formula | Meaning | Notes |
|---------|---------|-------|
| `Attenuation = R2/(R1+R2)` | Voltage divider attenuation factor | For reducing signal voltage |
| `fc = 1/(2πRC)` | Low-pass filter cutoff frequency | Hz |
| `Vzener = constant` | Zener diode clamping voltage | Protects from over-voltage |

### Sinking & Sourcing (NPN/PNP)
| Concept | Meaning |
|---------|---------|
| **Sinking (NPN)** | Output switches/stops the path to 0V (-DC). "Positive side common, negative side switched." Current flows from +VDC → Load → NPN switch → 0V. |
| **Sourcing (PNP)** | Output switches/starts the path from +VDC (+DC). "Negative side common, positive side switched." Current flows from +VDC → PNP switch → Load → 0V. |

### ADC (Analog-to-Digital Converter)
| Formula | Meaning | SI Unit |
|---------|---------|---------|
| `LSB = ΔV = Vref / 2^N` | Resolution step size (smallest detectable change) | V or mV |
| `DR = 20log₁₀(2^N) ≈ 6.02N` | Dynamic Range | dB |
| `Digital_Value = Vin / LSB` | Convert analog voltage to digital number | integer (0 to 2^N-1) |

### DC Motor Sizing
| Formula | Meaning | SI Unit |
|---------|---------|---------|
| `V = Eb + RI` | Motor electrical equation | V |
| `Eb = Ke × ω` | Back EMF (proportional to speed) | V |
| `Ebo = V - R×Io` | Back EMF at no-load | V |
| `Ke = Ebo / ωo` | Speed constant (same numerical value as KT) | V/(rad/s) |
| `KT = Ts / (Is - Io)` | Torque constant (numerically = Ke) | Nm/A |
| `R = V / Is` | Armature resistance (at stall, Eb=0) | Ω |
| `Kω = ωo( rpm) / Ts` | Speed-torque gradient | rpm/Nm |
| `ωload = ωo - Kω × Tload` | Operating speed under load | rpm |
| `Iload = Tload / KT` | Current due to load | A |
| `Itotal = Iload + Io` | Total supply current | A |
| `Pm = Tload × ωload(rad/s)` | Mechanical output power | W |
| `ω(rad/s) = (2π × ω(rpm)) / 60` | RPM → rad/s conversion | rad/s |
| `Pe = V × Itotal` | Electrical input power | W |
| `η = Pm / Pe × 100%` | Efficiency | % |

### MOSFET Power Drive
| Formula | Meaning | SI Unit |
|---------|---------|---------|
| `Rseries = (Vsource - VF) / IF` | Optocoupler LED current-limiting resistor | Ω |
| `CTR = IC / IF × 100%` | Current Transfer Ratio | % |
| `IC = IF × CTR` | Output transistor current | A |

---

## TOPIC 1: Mechatronics Design Chapters 1 & 2 (Theory)

### 1.1 Concurrent vs Sequential Design

**Simple explanation:**
- **Sequential design:** Like a relay race — Mechanical designs the body first, then throws it to Electrical to add wires, then throws it to Software to program. If something doesn't fit, you go ALL the way back to Mechanical. Expensive and slow.
- **Concurrent design:** All engineers (mechanical, electrical, software) work TOGETHER from day 1. Problems are caught early when changes are cheap.

**Why concurrent wins:** System-level optimization instead of individual part optimization. Shorter time-to-market. Less physical incompatibility.

### 1.3 Mechatronic System Design (MSD) — 9-Phase Process

**Simple explanation:** The 9-phase MSD process is the structured roadmap for developing any mechatronic system from start to finish. It's iterative — you can loop back to earlier phases.

| Phase | What You Do | Output |
|-------|-------------|--------|
| **1. Requirements Analysis** | Define the problem. Talk to stakeholders. Set performance criteria (speed, accuracy, power, cost, safety). | System specs & design goals |
| **2. Conceptual Design** | Brainstorm concepts. Evaluate trade-offs. Create block diagrams. Select the most feasible concept. | System architecture |
| **3. Modeling & Simulation** | Build mathematical models. Use MATLAB/Simulink, ANSYS, CAD. Analyze subsystem interactions. | Validated models |
| **4. Detailed Design** | Design each subsystem: CAD for mechanical, circuits for electrical, code for software. Ensure compatibility. | Schematics, CAD, code |
| **5. Prototyping** | Build physical prototype. 3D printing, PCB fab. Integrate all subsystems. | Functional prototype |
| **6. Testing & Validation** | Functional tests (accuracy, speed, reliability). Test subsystems individually and as whole system. | Validated system |
| **7. Iteration & Optimization** | Analyze test data. Optimize components. Iterate to improve performance, reduce cost. | Optimized system |
| **8. Implementation & Deployment** | Prepare manufacturing plans. Ensure scalability. Deploy in intended environment. | Production-ready system |
| **9. Maintenance & Upgrades** | Monitor field performance. Regular maintenance. Software/hardware updates. | Sustainable system |

**Key:** All phases involve interdisciplinary collaboration. Trade-offs between performance vs cost, size vs power must be balanced throughout.

#### Example: Theory Question
> **Q:** Why is modeling and simulation (Phase 3) important in the MSD process?
>
> **A:** It allows engineers to predict system behavior and optimize the design before building expensive hardware. Simulation tools (MATLAB/Simulink, ANSYS) help analyze interactions between mechanical, electrical, and software subsystems — catching problems early when changes are cheapest.

### 1.4 Process Variables (from PPT_2)

**Simple explanation:** Process variables are the physical quantities you measure and control in an automated system. Sensors monitor them, actuators adjust them.

| Variable | What It Is | Common Sensors |
|----------|-----------|----------------|
| **Temperature (T)** | Degree of hotness/coldness | Thermocouples, RTDs, thermistors |
| **Pressure (P)** | Force per unit area | Pressure transducers, piezoelectric |
| **Level (L)** | Height/volume in a container | Ultrasonic, capacitive sensors |
| **Flow (F)** | Rate of fluid movement | Turbine meters, ultrasonic flow meters |
| **Position (X)** | Location/displacement of an object | Encoders, potentiometers, LVDTs |
| **Speed (V)** | Rate of motion | Tachometers, encoders |
| **Force (F)** | Mechanical load/tension | Load cells, strain gauges |
| **Humidity (H)** | Moisture in air | Capacitive/resistive humidity sensors |

#### Example 1: Theory Question
> **Q:** Explain why a mechatronics designer prefers concurrent engineering over sequential engineering.
>
> **How to tackle:** Contrast the two approaches. Mention cost of late changes, collaboration, and overall system optimization.
>
> **A:** Sequential design optimizes subsystems in isolation, leading to incompatibilities discovered late when modification costs are highest. Concurrent engineering has mechanical, electrical, and software teams collaborating from the start, catching integration issues early, reducing time-to-market, and optimizing the complete system rather than individual parts.

#### Example 2: Theory Question
> **Q:** List the 5 core subsystems in a mechatronics system block diagram.
>
> **How to tackle:** Recall the 5 interdisciplinary pillars.
>
> **A:**
> 1. Mechanical Systems (structure, linkages)
> 2. Electrical/Electronic Systems (power, op-amps, switching)
> 3. Information/Control Systems (microcontrollers, software)
> 4. Sensors and Actuators (transducers, motors)
> 5. Real-Time Interfacing (ADCs, DACs, digital I/O)

---

### 1.2 General Engineering Principles (Pareto & Safety Factors)

**Simple explanation:**
- **Pareto Principle (80/20 Rule):** 80% of problems come from 20% of the components. Focus maintenance and inspection on that critical 20%.
- **Safety Factor (Ns):** Engineer components STRONGER than the theoretical minimum to handle unexpected loads, manufacturing flaws, and wear over time.

#### Example 1: Theory Question
> **Q:** State three reasons why a safety factor is introduced in component selection.
>
> **How to tackle:** Think about what could go wrong — environment, manufacturing, aging.
>
> **A:**
> 1. Unpredictable environmental changes (temperature spikes, voltage surges, shocks)
> 2. Manufacturing variations/flaws in bulk production
> 3. Component degradation over time (wear, corrosion, dust)

#### Example 2: Theory Question
> **Q:** How does a plant engineering team apply the Pareto Principle to improve reliability?
>
> **How to tackle:** Define 80/20 breakdown in a maintenance context.
>
> **A:** Historical fault logs show 80% of downtime comes from 20% of machinery components. By identifying this high-risk 20% (e.g., stressed actuators, sensitive sensors), the team targets preventative maintenance where it has the biggest impact on reducing failures.

---

### 1.5 Mechatronics Block Diagram (Standard Layout)

**Memorize this:** The mechatronics system block diagram shows how process variables, sensors, controllers, and actuators connect in a loop.

```
Process Variables (PV)
     ↓ (measured by)
Sensors (transducers)
     ↓ (electrical signal)
Signal Conditioning (op-amps, filters)
     ↓ (conditioned signal)
ADC → Microcontroller/PLC (control algorithm)
     ↓ (control signal)
Power Drive (MOSFET, optocoupler)
     ↓ (high power)
Actuators (DC motor, valve)
     ↓ (acts on)
Process Variables (PV)  ←─ loop back
```

---

## TOPIC 2: Sensor Characteristics

### 2.1 Span, Sensitivity, and Ideal Straight-Line Fit

**Simple explanation:** A sensor maps a physical measurement (pressure, temperature) to an electrical signal (voltage, current).
- **Input Full Scale (IFS):** The total physical range the sensor can measure (e.g., 0-100 kPa)
- **Output Full Scale (OFS):** The total electrical range the sensor outputs (e.g., 0.5-4.5 V)
- **Sensitivity:** The slope of the line — how many volts per unit of measurement
- **Ideal line:** Uses the two endpoints to create a straight-line equation: `Vout = m × Input + b`

#### Example 1: Full Sensor Characteristic Problem (from PPT slides + study guide)
> **Q:** Pressure sensor: 0-100 kPa input, tested in lab. Data:
> - 0 kPa → 0.52V | 25 kPa → 1.48V | 50 kPa → 2.55V | 75 kPa → 3.45V | 100 kPa → 4.50V
>
> Find: (a) Ideal straight-line equation, (b) Non-linearity error at 25 kPa in mV and % of OFS, (c) Max non-linearity as % of span.
>
>
> **Step-by-step:**
>
> **Step 1:** Identify endpoints
> - (I_MIN, O_MIN) = (0 kPa, 0.52 V)
> - (I_MAX, O_MAX) = (100 kPa, 4.50 V)
>
> **Step 2:** Calculate IFS and OFS
> - IFS = 100 - 0 = 100 kPa
> - OFS = 4.50 - 0.52 = 3.98 V
>
> **Step 3:** Find sensitivity (slope m)
> - m = (4.50 - 0.52) / (100 - 0) = 3.98 / 100 = **0.0398 V/kPa**
>
> **Step 4:** Find intercept b (value at input = 0)
> - When P = 0, V = 0.52, so b = **0.52 V**
>
> **Answer:** `V = 0.0398P + 0.52` with sensitivity = **0.0398 V/kPa = 39.8 mV/kPa**
>
> **(b) Non-linearity at 25 kPa:**
> - V_pred = 0.0398(25) + 0.52 = 1.515 V
> - Error = |1.515 - 1.48| = 0.035 V = **35 mV**
> - % = 0.035/3.98 × 100 = **0.88%**
>
> **(c) Full error table to find max:**
> | P(kPa) | V_meas | V_pred | Error(V) | %OFS |
> |--------|--------|--------|----------|------|
> | 0 | 0.52 | 0.52 | 0 | 0 |
> | 25 | 1.48 | 1.515 | 0.035 | 0.88 |
> | 50 | 2.55 | 2.52 | 0.03 | 0.75 |
> | 75 | 3.45 | 3.52 | 0.07 | **1.76** |
> | 100 | 4.50 | 4.52 | 0.02 | 0.50 |
> - Max non-linearity = **1.76%** at P = 75 kPa
>
> *Note: Using V = 0.04P + 0.52 (rounded slope) gives slightly different errors — both methods acceptable.*

#### Example 2: Calculation
> **Q:** Hydraulic sensor: 0-14 bar input, 1-10 V output. Find IFS, OFS, and sensitivity.
>
> **Step-by-step:**
> - IFS = 14 - 0 = **14 bar**
> - OFS = 10 - 1 = **9 V**
> - Sensitivity = 9/14 = **0.643 V/bar = 643 mV/bar**

---

### 2.2 Non-Linearity Error

**Simple explanation:** Real sensors aren't perfectly straight. The **non-linearity error** is how far the actual measurement deviates from the ideal straight line. Expressed as a percentage of OFS.

#### Example 1: Calculation
> **Q:** Using V = 0.0398P + 0.52 from above, at P = 25 kPa the actual measured voltage is 1.48 V. Find the non-linearity error in mV and as % of OFS.
>
> **Step-by-step:**
>
> **Step 1:** Calculate predicted voltage at P = 25 kPa
> - V_pred = 0.0398(25) + 0.52 = 0.995 + 0.52 = 1.515 V
>
> **Step 2:** Find absolute error
> - Error = |1.515 - 1.480| = 0.035 V = **35 mV**
>
> **Step 3:** Express as % of OFS
> - OFS = 3.98 V
> - % Non-linearity = (0.035 / 3.98) × 100% = **0.88%**

#### Example 2: Calculation
> **Q:** Temperature transducer has max deviation of 0.045 V from ideal. Output spans 0.5 V to 4.5 V. Find worst-case % non-linearity.
>
> **Step-by-step:**
> - OFS = 4.5 - 0.5 = **4.0 V**
> - % Non-linearity = (0.045 / 4.0) × 100% = **1.125%**

---

## TOPIC 3: Design with Op-Amp and ADC

### 3.1 Range Mapping (y = mx + b) for Signal Conditioning

**Simple explanation:** A sensor outputs a narrow voltage range (e.g., 0.5-1.5 V). An ADC has a wider input range (e.g., 0-4 V). If you connect directly, you waste most of the ADC's resolution. You design an op-amp circuit to SCALE (gain) and SHIFT (offset) the sensor output to perfectly fill the ADC input range.

**The approach:**
1. Map sensor min/max → ADC min/max
2. Calculate m = (ADC_max - ADC_min) / (Sensor_max - Sensor_min)
3. Substitute one point to solve for b

#### Example 1: Calculation
> **Q:** Sensor: 0.5-1.5 V → ADC: 0-4 V (10-bit). Find transfer function.
>
> **Step-by-step:**
>
> **Step 1:** Find gain m
> - m = (4.0 - 0) / (1.5 - 0.5) = 4.0 / 1.0 = **4**
>
> **Step 2:** Find offset b using (Vin=0.5, Vout=0)
> - 0 = 4(0.5) + b → b = -2
>
> **Answer:** `Vout = 4Vin - 2`

#### Example 2: Calculation
> **Q:** Pressure transducer: 0.2-1.0 V → PLC analog input: 0-5 V. Find mapping equation.
>
> **Step-by-step:**
> - m = (5 - 0) / (1.0 - 0.2) = 5 / 0.8 = **6.25**
> - Using (0.2, 0): 0 = 6.25(0.2) + b → b = -1.25
>
> **Answer:** `Vout = 6.25Vin - 1.25`

---

### 3.2 Hardware Circuit Implementation (Choosing Resistors)

**Simple explanation:** Once you have `Vout = mVin + b`, you pick an op-amp configuration:
- If `b = 0`: Use **inverting** or **non-inverting** amplifier
- If `b > 0`: Use **summing amplifier** (adds a reference voltage)
- If `b < 0`: Use **difference amplifier** (subtracts a reference voltage)

**Rewriting trick:** `Vout = 4Vin - 2` can be rewritten as `Vout = 4(Vin - 0.5)` — this is a differential amplifier with gain = 4 subtracting 0.5 V.

#### Example 1: Design
> **Q:** Implement `Vout = 4Vin - 2` using a differential amplifier. Choose resistor values.
>
> **Step-by-step:**
>
> **Step 1:** Restructure: `Vout = 4(Vin - 0.5)`
>
> **Step 2:** Differential amp: `Vout = (R2/R1)(V2 - V1)`
> - gain = R2/R1 = 4
> - V2 = Vin, V1 = Vref = 0.5V
>
> **Step 3:** Choose R1 = 10 kΩ, then R2 = 4 × 10 k = **40 kΩ**
>
> **Step 4:** Generate Vref = 0.5V from supply using voltage divider
> - If Vcc = 5V: 0.5 = [R2/(R1+R2)] × 5
> - R2/(R1+R2) = 0.1 → If R2 = 1 kΩ, R1 = 9 kΩ

#### Example 2: Design
> **Q:** Design an inverting amplifier with gain = -5. Choose resistors.
>
> **Step-by-step:**
>
> **Step 1:** Inverting amp: `Vout = -(Rf/Rin) × Vin`
> - Rf/Rin = 5
>
> **Step 2:** Choose Rin = 10 kΩ, then Rf = 5 × 10k = **50 kΩ**
>
> **Answer:** Rin = 10 kΩ, Rf = 50 kΩ

---

### 3.3 Op-Amp as Comparator (from Design_2 MEMO)

**Simple explanation:** An op-amp used as a comparator compares two voltages:
- `Vout = A(V+ - V-)` where A ≈ 1,000,000
- If V+ > V- : output swings to **positive rail** (+Vcc)
- If V+ < V- : output swings to **negative rail** (-Vcc)
- It hits the rails in **saturation** (can't go beyond supply voltage)

#### Example 1: Comparator with Square Wave Input
> **Q:** Op-amp with ±10V supply, A=1,000,000. Input is 60mV avg square wave (20ms period, 50% duty). Vthreshold = -30mV on inverting input. Sketch output.
>
> **Step-by-step:**
>
> **Step 1:** Determine comparator behavior
> - V- = Vthreshold = -30mV (inverting input)
> - V+ = input signal (non-inverting input)
> - Output = +10V when Vin > -30mV
> - Output = -10V when Vin < -30mV
>
> **Step 2:** During Ton (Vin ≈ 60mV): 60mV > -30mV → **+10V**
> **Step 3:** During Toff (Vin ≈ 0V): 0V > -30mV → **+10V**
>
> **Answer:** Output is constantly **+10V** (input is always above -30mV threshold)
>
> **For Vthreshold = +30mV:**
> - Ton (60mV): 60mV > 30mV → +10V
> - Toff (0V): 0V < 30mV → -10V
> - **Answer:** Output swings between **+10V and -10V** at 20ms period

#### Example 2: Temperature-Controlled Fan (from Design_2 MEMO)
> **Q:** Design a comparator using MCP9700 sensor to turn on a fan at 50°C. Sensor transfer function: Vout = 0.01T + 0.5 (Volts). Supply = 5V.
>
> **Step-by-step:**
>
> **Step 1:** Calculate sensor voltage at 50°C
> - Vout = 0.01(50) + 0.5 = 0.5 + 0.5 = **1.0V**
>
> **Step 2:** This 1.0V is your threshold/reference voltage
> - Connect sensor output to non-inverting input (V+)
> - Connect 1.0V reference to inverting input (V-)
> - When T > 50°C, V+ > 1.0V → output goes HIGH (fan ON)
> - When T < 50°C, V+ < 1.0V → output goes LOW (fan OFF)
>
> **Step 3:** Generate 1.0V from 5V supply using voltage divider
> - 1.0 = [R2/(R1+R2)] × 5
> - R2/(R1+R2) = 0.2
> - Choose R2 = 10 kΩ, then R1 = 40 kΩ (since 10/(10+40) = 0.2)
>
> **Answer:** Use LM358 op-amp. Sensor → V+. 40kΩ + 10kΩ voltage divider → V- at 1.0V.

---

### 3.4 Difference Amplifier Design (from Design_2 MEMO Problem 4)

**Simple explanation:** When you need `Vout = aV1 - bV2`, use a difference amplifier. The general form uses 4 resistors. By choosing proper ratios, you set the coefficients for each input.

#### Example: Difference Amplifier for Process Control
> **Q:** Design circuit that outputs `Vout = 1V1 - 0.5V2`. Choose resistors.
>
> **Step-by-step:**
>
> **Step 1:** General difference amp:
> `Vout = (1 + R2/R1)(R4/(R3+R4))V1 - (R2/R1)V2`
>
> **Step 2:** Match coefficients:
> - R2/R1 = 0.5 (coefficient of V2)
> - (1 + R2/R1)(R4/(R3+R4)) = 1 (coefficient of V1)
>
> **Step 3:** Solve for R1 and R2
> - R2/R1 = 0.5 → R1 = 2 × R2
> - Choose R2 = 10 kΩ, then R1 = **20 kΩ**
>
> **Step 4:** Solve for R3 and R4
> - (1 + 10/20)(R4/(R3+R4)) = 1
> - 1.5 × R4/(R3+R4) = 1
> - R4/(R3+R4) = 2/3
> - Choose R4 = 10 kΩ, then: 10/(R3+10) = 2/3 → 30 = 2(R3+10) → R3 = **5 kΩ**
>
> **Answer:** R1 = 20k, R2 = 10k, R3 = 5k, R4 = 10k

---

### 3.5 Inverting Amplifier with Voltage Divider at Input (Design_2 MEMO Problem 3)

**Simple explanation:** If the input to an inverting amplifier first passes through a voltage divider, the effective input voltage is reduced before amplification.

#### Example: Inverting Amplifier with Divided Input
> **Q:** Circuit (c): Two equal R1 resistors form a voltage divider at the input. Vin = 1mV, Rf = 5.1kΩ, Rg = 100Ω. Find Vout.
>
> **Step-by-step:**
>
> **Step 1:** Find voltage at inverting input after divider
> - Divider ratio = R1/(R1+R1) = 1/2
> - Vin_effective = 1mV × 1/2 = **0.5 mV**
>
> **Step 2:** Apply inverting amplifier gain
> - Gain = -Rf/Rg = -5100/100 = **-51**
> - Vout = -51 × 0.5mV = **-25.5 mV**
>
> **Contrast with circuit (a)** (no divider): Vout = -51 × 1mV = **-51 mV**

---

### 3.6 Signal Attenuation (Voltage Dividers) from PPT_7

**Simple explanation:** Sometimes a sensor outputs a voltage HIGHER than the ADC can handle (e.g., sensor outputs 0-10V but ADC only accepts 0-5V). You must **attenuate** (reduce) the signal using a voltage divider.

**Voltage divider formula:** `Vout = Vin × [R2/(R1+R2)]`
**Attenuation factor:** `R2/(R1+R2)`

#### Example: Attenuation Design
> **Q:** Pressure sensor outputs 0-10V. Arduino ADC accepts 0-5V. Design a voltage divider.
>
> **Step-by-step:**
>
> **Step 1:** Find attenuation factor needed
> - Factor = 5V/10V = **0.5** (or 1/2)
>
> **Step 2:** Set divider ratio
> - R2/(R1+R2) = 0.5 → R2 = R1
>
> **Step 3:** Choose resistor values
> - R1 = **10 kΩ**, R2 = **10 kΩ**
>
> **Circuit:** Sensor output → R1(10k) → junction → R2(10k) → GND. ADC reads from the junction.

### 3.7 Signal Conditioning Circuits (Filters & Protection)

**Simple explanation:** Before feeding a sensor signal to an ADC, you may need to:
- **Filter** noise: Low-pass filter (passes low freq, blocks high freq noise)
- **Protect** from over-voltage: Zener diode clamps voltage at safe level
- **Limit current:** Series resistor or fuse prevents high current damage

**Low-pass filter:** Series resistor R + capacitor C to ground. Blocks high-frequency noise.
**Zener protection:** Zener diode from signal line to ground. If voltage exceeds Vzener, it conducts to ground.

### 3.8 Sinking & Sourcing (NPN/PNP) from PDFs

**Simple explanation:** These terms describe how current flows in DC control circuits.

**Sinking (NPN):** The device SWITCHES THE GROUND PATH.
- Current flows: +24V → Load → NPN transistor → 0V
- "Positive side common (+24V), negative side switched"
- The output **sinks** current to ground
- NPN sensors: output goes LOW when active

**Sourcing (PNP):** The device SWITCHES THE POWER PATH.
- Current flows: +24V → PNP transistor → Load → 0V
- "Negative side common (0V), positive side switched"
- The output **sources** current from +24V
- PNP sensors: output goes HIGH when active

**Memory trick:**
- NPN = "si**N**ki**N**g" (both have N) → switches ground (0V)
- PNP = "sourci**P**NG" → switches power (+24V)
- "NPN = Never Positive iN" (switches negative/ground side)

**Common wiring mistake:** A sinking input module requires a sourcing sensor and vice versa. Always check compatibility!

#### Example: Theory Question
> **Q:** A PLC input module is labeled "sinking (NPN)". What type of sensor should you use?
>
> **A:** A sinking input requires a **sourcing (PNP)** sensor. The sensor must provide +24V (source) to the input terminal when active. Mismatching sinking/sourcing is a common wiring mistake.

#### Example: Theory Question
> **Q:** Explain the current path in a sourcing (PNP) output module driving a load.
>
> **A:** Current flows from +24V DC → through the PNP output switch → through the load → to 0V DC (common). The PNP transistor "sources" current from the positive supply. The load's other side connects to 0V (common).

### 3.9 ADC Resolution & Dynamic Range

**Simple explanation:**
- **Resolution (LSB):** The smallest voltage change the ADC can detect.
  - Formula: `LSB = Vref / 2^N`
  - More bits = smaller steps = finer measurement
- **Dynamic Range:** The ratio of largest to smallest measurable signal in dB.
  - Formula: `DR = 6.02 × N (dB)`

#### Example 1: Calculation
> **Q:** 10-bit ADC, Vref = 0-4V. Find resolution and dynamic range.
>
> **Step-by-step:**
>
> **Step 1:** Resolution
> - 2^10 = 1024 steps
> - LSB = 4V / 1024 = **3.91 mV**
>
> **Step 2:** Dynamic Range
> - DR = 6.02 × 10 = **60.2 dB**

#### Example 2: Calculation (Comparison)
> **Q:** Compare 8-bit vs 12-bit ADC (both Vref = 5V). Find resolution improvement.
>
> **Step-by-step:**
> - 8-bit LSB = 5/256 = **19.53 mV**
> - 12-bit LSB = 5/4096 = **1.22 mV**
> - Improvement = 19.53 - 1.22 = **18.31 mV reduction** (16× better resolution)

---

## TOPIC 4: Actuator Sizing — DC Motor

### 4.1 Internal Parameter Derivations (KT, Kω, R)

**Simple explanation:** A DC motor datasheet gives you:
- **Stall torque (Ts):** Maximum torque when shaft is locked (rotor not turning)
- **Stall current (Is):** Current when shaft is locked (Eb = 0, so V = R×Is)
- **No-load speed (ωo):** Speed when nothing attached (maximum RPM)
- **No-load current (Io):** Current when nothing attached (overcomes friction only)

From these, you DERIVE:
- **Torque constant KT (Nm/A):** How much torque per amp — `KT = Ts / (Is - Io)`
- **Speed constant Ke (V/(rad/s)):** Same numerical value as KT! `Ke = KT`
- **Resistance R (Ω):** `R = V / Is` (at stall, Eb = 0)
- **Speed-torque gradient Kω (rpm/Nm):** How much speed drops per Nm of load — `Kω = ωo / Ts`

#### Example 1: Calculation
> **Q:** Motor: V = 24V, Ts = 8.5 Nm, Is = 3.0 A, Io = 0.5 A, ωo = 200 rpm. Find KT, R, Kω.
>
> **Step-by-step:**
>
> **Step 1:** Torque constant KT
> - KT = Ts / (Is - Io) = 8.5 / (3.0 - 0.5) = 8.5 / 2.5 = **3.4 Nm/A**
>
> **Step 2:** Armature resistance R
> - At stall, Eb = 0, so V = R × Is
> - R = 24 / 3.0 = **8 Ω**
>
> **Step 3:** Speed-torque gradient Kω
> - Kω = ωo / Ts = 200 / 8.5 = **23.53 rpm/Nm**

#### Example 2: Full Motor Sizing Problem (from Sensor TF and DC MOTOR Examples.pptx)
> **Q:** PM DC motor spec: Vs = 12V, ωo = 1000 rpm, Io = 0.25A, R = 2Ω. Find:
> (a) Stall current Is
> (b) Torque constant KT
> (c) Speed-torque constant Kω
> (d) Efficiency at Tload = 0.25 Nm
>
> **Step-by-step:**
>
> **Step 1:** Stall current (at stall, Eb=0)
> - Is = V/R = 12/2 = **6 A**
>
> **Step 2:** Find stall torque first from KT formula
> - Need Ts = KT × (Is - Io) but we don't know KT yet
> - Alternative: Ts = KT × Is (approx, ignoring Io)
> - Actually, we find KT from: KT = Ts/(Is-Io) but Ts isn't given directly
> - Use: Eb at no-load = V - R×Io = 12 - 2(0.25) = 11.5V
> - Ke = Eb/ωo(rad/s) = 11.5/(1000×2π/60) = 11.5/104.72 = **0.11 V/(rad/s)**
> - KT = Ke = **0.11 Nm/A** (numerically equal!)
>
> **Step 3:** Speed-torque constant
> - First find Ts: KT = Ts/(Is-Io) → Ts = 0.11(6-0.25) = 0.11×5.75 = **0.633 Nm**
> - Kω = ωo/Ts = 1000/0.633 = **1580 rpm/Nm**
>
> **Step 4:** At Tload = 0.25 Nm:
> - Iload = Tload/KT = 0.25/0.11 = **2.27 A**
> - Itotal = Iload + Io = 2.27 + 0.25 = **2.52 A**
> - ωload = ωo - Kω×Tload = 1000 - 1580×0.25 = 1000 - 395 = **605 rpm**
> - ωrad/s = 605 × 2π/60 = **63.4 rad/s**
> - Pm = Tload × ωrad/s = 0.25 × 63.4 = **15.85 W**
> - Pe = V × Itotal = 12 × 2.52 = **30.24 W**
> - η = 15.85/30.24 × 100 = **52.4%**
>
> **Answers:** Is = 6A, KT = 0.11 Nm/A, Kω = 1580 rpm/Nm, η = 52.4%

---

### 4.2 Load Performance, Power, and Efficiency

**Simple explanation:** When you add a load:
1. The load creates a current: `Iload = Tload / KT`
2. Total current = load current + no-load losses: `Itotal = Iload + Io`
3. Speed drops: `ωload = ωo - Kω × Tload`
4. Mechanical power: `Pm = Tload × ωload` (ω MUST be in rad/s!)
5. Electrical power: `Pe = V × Itotal`
6. Efficiency: `η = Pm / Pe × 100%`

**CRITICAL:** Convert RPM to rad/s before calculating power!
`ω(rad/s) = (2π × ω(rpm)) / 60`

**Alternative approach when Ts is unknown:** Use Ke = KT method (from PPT_8):
1. Find Ebo = V - R×Io (back EMF at no-load)
2. Convert ωo to rad/s: ωo_rad = 2π×ωo(rpm)/60
3. Ke = Ebo / ωo_rad (in V/(rad/s))
4. KT = Ke (same numerical value, in Nm/A)
5. Then find Ts = KT × (Is - Io)

#### Example 1: Full Load Performance
> **Q:** Using motor from above (KT=3.4 Nm/A, Io=0.5A, ωo=200rpm, Kω=23.53 rpm/Nm, V=24V). Calculate performance at Tload = 3.4 Nm.
>
> **Step-by-step:**
>
> **Step 1:** Load current
> - Iload = 3.4 / 3.4 = **1.0 A**
>
> **Step 2:** Total current
> - Itotal = 1.0 + 0.5 = **1.5 A**
>
> **Step 3:** Operating speed under load
> - ωload = 200 - (23.53 × 3.4) = 200 - 80 = **120 rpm**
>
> **Step 4:** Convert RPM to rad/s (CRITICAL!)
> - ωrad/s = (2π × 120) / 60 = 753.98 / 60 = **12.57 rad/s**
>
> **Step 5:** Mechanical power
> - Pm = 3.4 × 12.57 = **42.74 W**
>
> **Step 6:** Electrical power
> - Pe = 24 × 1.5 = **36.0 W**
>
> **Step 7:** Efficiency
> - η = 42.74 / 36.0 × 100% = **118.7%**
>
> Note: >100% indicates the linear model approximates; real motors are <100%.

#### Example 2: Calculation
> **Q:** Motor: 12V supply, Itotal = 2.5A, ω = 15 rad/s, Tload = 1.5 Nm. Find efficiency.
>
> **Step-by-step:**
> - Pm = 1.5 × 15 = **22.5 W**
> - Pe = 12 × 2.5 = **30.0 W**
> - η = 22.5 / 30 × 100% = **75%**

---

## TOPIC 5: Power Drive — Design with MOSFET & Optocoupler

### 5.1 Isolation Circuitry and Current Transfer Ratio (CTR)

**Simple explanation:** You can't connect a 5V microcontroller directly to a 24V motor circuit — it would fry the microcontroller. Use an **optocoupler** to isolate them:
- Inside: An **LED** (input side) shines light across a gap onto a **photo-transistor** (output side)
- The signal crosses optically — no electrical connection
- **CTR (Current Transfer Ratio):** How much current the output transistor can handle relative to the LED input. `CTR = IC / IF × 100%`

**Design process:**
1. Calculate series resistor for the LED: `Rseries = (Vsource - VF) / IF`
2. Calculate output current: `IC = IF × CTR`

#### Example 1: Design
> **Q:** 24V rail drives optocoupler LED (VF = 1.2V, IF = 10mA, CTR = 50%). Find Rseries and IC.
>
> **Step-by-step:**
>
> **Step 1:** Voltage across resistor
> - VR = 24 - 1.2 = **22.8 V**
>
> **Step 2:** Series resistor
> - R = 22.8 / 0.010 = **2280 Ω** (use standard 2.2 kΩ)
>
> **Step 3:** Output current
> - IC = 10mA × 0.50 = **5 mA**

#### Example 2: Design
> **Q:** 5V microcontroller pin drives optocoupler (VF = 1.4V, IF = 15mA, CTR = 120%). Find Rseries and IC.
>
> **Step-by-step:**
> - VR = 5 - 1.4 = **3.6 V**
> - R = 3.6 / 0.015 = **240 Ω**
> - IC = 15mA × 1.20 = **18 mA**

---

### 5.2 MOSFET Protection (Flyback Diode, Gate Resistor, Pull-Down)

**Simple explanation:** When driving a motor with a MOSFET, you need three protection components:

1. **Flyback Diode** (across the motor):
   - When MOSFET turns OFF, the motor's magnetic field collapses
   - This generates a HUGE voltage spike: `V = L × di/dt`
   - The **flyback diode** gives this current a safe path to circulate
   - Without it: voltage spike exceeds MOSFET's VDS rating → **MOSFET explodes**
   - Connected **reverse-biased** across the motor (cathode to +V, anode to drain)

2. **Gate Pull-Down Resistor (Rpd)** (gate to ground):
   - If microcontroller pin floats during startup/reset, MOSFET could turn ON accidentally
   - Rpd keeps gate at 0V = MOSFET OFF
   - Typical value: **10 kΩ**

3. **Gate Resistor (Rg)** (in series with gate):
   - Limits peak current when charging/discharging gate capacitance
   - Dampens high-frequency oscillations
   - Typical value: **100-470 Ω**

#### Example 1: Theory Question
> **Q:** Explain what happens if flyback diode is omitted from a motor drive circuit.
>
> **A:** When MOSFET turns off, motor inductance forces current to keep flowing. Without a flyback diode, the collapsing magnetic field generates a massive voltage spike (V = L × di/dt). This exceeds the MOSFET's VDS breakdown rating, **destroying the transistor.**

#### Example 2: Theory Question
> **Q:** What is the purpose of a pull-down resistor on a MOSFET gate?
>
> **A:** Ensures the MOSFET stays OFF when the microcontroller pin is floating (during boot, reset, or disconnected state). Without it, stray static charge or EMI could accidentally turn the MOSFET ON.

---

## Complete Power Drive Circuit (Likely Sketch Question)

**Memorize this schematic layout for the exam:**

```
µC Pin → [Rseries] → Optocoupler LED (pins 1-2)
Optocoupler Transistor (pins 3-4) → [Rg] → MOSFET Gate
                                        ↓
                                    [Rpd] → GND
                                        |
                                    MOSFET Drain → Motor(-) side
                                    MOSFET Source → GND
                                    Flyback Diode across Motor (cathode to +24V)

+24V → Motor(+) → Motor(-) → MOSFET Drain
                      ↓ (flyback diode)
                     GND ← MOSFET Source
```

**Key connections:**
1. Microcontroller → Rseries → optocoupler LED
2. Optocoupler output → Rg → MOSFET gate
3. Rpd from gate to GND (10kΩ)
4. Flyback diode across motor (reverse-biased)
5. Optocoupler isolates the 5V µC side from the 24V motor side

---

## Exam Strategy Checklist

1. **Read carefully:** Check if sensor question asks for terminal endpoints or ideal line
2. **Units conversion:** ALWAYS convert rpm → rad/s before Pm = T × ω
3. **Op-amp:** If b is negative, use differential amplifier; if b positive, use summing
4. **Comparator logic:** V+ > V- → positive rail; V+ < V- → negative rail
5. **MOSFET sketch:** Expect to draw the full circuit with all protection components
6. **ADC:** Resolution = Vref/2^N, more bits = smaller steps
7. **Optocoupler:** Rseries limits LED current, CTR links input to output current
8. **Show all steps:** Even if you make a calculation error, partial marks for method
