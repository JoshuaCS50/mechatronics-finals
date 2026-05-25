# Mechatronics Design Final Exam - Master Class

> **Exam:** Monday 25 May 2026
> **Scope:** Mechatronics Design Ch1-2 (Theory) | Sensor Characteristics | Op-Amp + ADC Design | DC Motor Sizing | MOSFET Power Drive

---

## MASTER FORMULA SHEET

### Sensor Characteristics
| Formula | Meaning | SI Unit |
|---------|---------|---------|
| `Sensitivity S = ΔOutput / ΔInput` | How much output changes per unit input | V/kPa, mV/°C, mA/bar |
| `IFS = I_MAX - I_MIN` | Input Full Scale (measurement span) | kPa, °C, bar, etc. |
| `OFS = O_MAX - O_MIN` | Output Full Scale (electrical span) | V, mV, mA |
| `% Non-linearity = (Max Error / OFS) × 100%` | Worst deviation from ideal line | % |

### Op-Amp Circuits
| Formula | Meaning | Notes |
|---------|---------|-------|
| `Vout = A(V+ - V-)` | Open-loop comparator | A is huge (10^6), output saturates |
| `Vout = -(Rf/Rin) × Vin` | Inverting amplifier | Negative sign = 180° phase shift |
| `Vout = (1 + Rf/R1) × Vin` | Non-inverting amplifier | Gain always >= 1 |
| `Vout = (R2/R1)(V2 - V1)` | Differential amp (matched resistors) | Subtracts two signals |
| `Vref = [R2/(R1+R2)] × Vcc` | Voltage divider | For setting reference voltages |

### ADC (Analog-to-Digital Converter)
| Formula | Meaning | SI Unit |
|---------|---------|---------|
| `LSB = Vref / 2^N` | Resolution step size | V or mV |
| `DR ≈ 6.02 × N` | Dynamic Range | dB |
| `Digital_Value = Vin / LSB` | Convert analog to digital | integer (0 to 2^N-1) |

### DC Motor Sizing
| Formula | Meaning | SI Unit |
|---------|---------|---------|
| `V = Eb + RI` | Motor electrical equation | V |
| `KT = Ts / (Is - Io)` | Torque constant (= Ke numerically) | Nm/A |
| `Ke = Eb / ω` | Speed constant (= KT numerically) | V/(rad/s) |
| `R = V / Is` | Armature resistance (at stall, Eb=0) | Ω |
| `Kω = ωo / Ts` | Speed-torque gradient | rpm/Nm |
| `ωload = ωo - Kω × Tload` | Operating speed under load | rpm |
| `Iload = Tload / KT` | Current due to load | A |
| `Itotal = Iload + Io` | Total supply current | A |
| `Pm = Tload × ωload(rad/s)` | Mechanical output power | W |
| `ω(rad/s) = (2π × ω(rpm)) / 60` | RPM → rad/s | rad/s |
| `Pe = V × Itotal` | Electrical input power | W |
| `η = Pm / Pe × 100%` | Efficiency | % |

### MOSFET Power Drive
| Formula | Meaning | SI Unit |
|---------|---------|---------|
| `Rseries = (Vsource - VF) / IF` | Optocoupler LED resistor | Ω |
| `CTR = IC / IF × 100%` | Current Transfer Ratio | % |
| `IC = IF × CTR` | Output transistor current | A |
| `V = L × di/dt` | Inductive voltage spike | V |

---

## TOPIC 1: Mechatronics Design Chapters 1 & 2 (Theory)

### 1.1 Concurrent vs Sequential Design

**Simple Explanation:**
- **Sequential design:** Like a relay race — Mechanical designs first, then Electrical, then Software. Problems found late require going ALL the way back. Expensive and slow.
- **Concurrent design:** All engineers work TOGETHER from day 1. Problems caught early when changes are cheap.

**Why concurrent wins:** System-level optimization, shorter time-to-market, less physical incompatibility.

---

**How to tackle these questions:**
When asked about concurrent vs sequential:
1. Identify what they're asking — usually compare the two approaches
2. Contrast the key differences:
   - Sequential: Step-by-step, isolated optimization, late problem discovery, expensive rework
   - Concurrent: Parallel teamwork, system optimization, early problem catching, cheap changes
3. List benefits of concurrent: Shorter time-to-market, better integration, cost savings

---

**Example 1:**
> **Q:** Explain why a mechatronics designer prefers concurrent engineering over sequential engineering.
>
> **A:** Sequential design optimizes subsystems in isolation, leading to incompatibilities discovered late when modification costs are highest. Concurrent engineering has mechanical, electrical, and software teams collaborating from the start, catching integration issues early, reducing time-to-market, and optimizing the complete system rather than individual parts.

**Example 2:**
> **Q:** List the 5 core subsystems integrated in a standard mechatronics system block diagram.
>
> **A:**
> 1. Mechanical Systems (structure, linkages, dynamics)
> 2. Electrical/Electronic Systems (power, op-amps, switching)
> 3. Information/Control Systems (microcontrollers, software)
> 4. Sensors and Actuators (transducers, motors)
> 5. Real-Time Interfacing (ADCs, DACs, digital I/O)

---

### 1.2 General Engineering Principles (Pareto & Safety Factors)

**Simple Explanation:**
- **Pareto Principle (80/20 Rule):** 80% of problems come from 20% of components. Focus maintenance on that critical 20%.
- **Safety Factor (Ns):** Engineer components STRONGER than needed to handle unexpected loads, flaws, and wear.

**Memory trick:** "80% of downtime from 20% of parts" — find the 20% and fix it first.

---

**How to tackle:**
- For safety factors: Think environment, manufacturing, aging (3 categories of things that can go wrong)
- For Pareto: Focus on identifying the critical 20% of components causing the most failures

---

**Example 1:**
> **Q:** State three reasons why a safety factor is introduced in component selection.
>
> **How to tackle:** Think about what could go wrong — environment, manufacturing, aging.
>
> **A:**
> 1. Unpredictable environmental changes (temperature spikes, voltage surges, shocks)
> 2. Manufacturing variations/flaws in bulk production
> 3. Component degradation over time (wear, corrosion, dust)

**Example 2:**
> **Q:** How does a plant engineering team apply the Pareto Principle to improve reliability?
>
> **How to tackle:** Define 80/20 breakdown in a maintenance context.
>
> **A:** Historical fault logs show 80% of downtime comes from 20% of machinery components. By identifying this high-risk 20% (e.g., stressed actuators, sensitive sensors), the team targets preventative maintenance where it has the biggest impact on reducing failures.

---

### 1.3 Mechatronic System Design (MSD) — 9-Phase Process

**Simple Explanation:** The 9-phase MSD process is the structured roadmap for developing any mechatronic system from start to finish. It's iterative — you can loop back to earlier phases.

| Phase | What You Do | Output |
|-------|-------------|--------|
| **1. Requirements Analysis** | Define problem, talk to stakeholders, set criteria | System specs & goals |
| **2. Conceptual Design** | Brainstorm, evaluate trade-offs, block diagrams | System architecture |
| **3. Modeling & Simulation** | Build math models, MATLAB/Simulink, ANSYS | Validated models |
| **4. Detailed Design** | CAD for mechanical, circuits for electrical, code | Schematics, CAD, code |
| **5. Prototyping** | Build physical prototype, 3D printing, PCB fab | Functional prototype |
| **6. Testing & Validation** | Functional tests, subsystem & system testing | Validated system |
| **7. Iteration & Optimization** | Analyze data, optimize, iterate | Optimized system |
| **8. Implementation & Deployment** | Manufacturing plans, deploy | Production-ready system |
| **9. Maintenance & Upgrades** | Monitor, maintain, update | Sustainable system |

**Key:** All phases involve interdisciplinary collaboration. Trade-offs between performance vs cost, size vs power must be balanced.

---

**How to tackle:**
- For questions about specific phases, recall WHAT is done IN that phase and WHAT comes OUT
- For comparison questions, relate back to concurrent design principles

---

**Example 1:**
> **Q:** Why is modeling and simulation (Phase 3) important in the MSD process?
>
> **A:** It allows engineers to predict system behavior and optimize the design before building expensive hardware. Simulation tools (MATLAB/Simulink, ANSYS) help analyze interactions between mechanical, electrical, and software subsystems — catching problems early when changes are cheapest.

**Example 2:**
> **Q:** What is the difference between Phase 4 (Detailed Design) and Phase 5 (Prototyping)?
>
> **A:** Phase 4 is where you create the actual design documents (CAD models, circuit schematics, code). Phase 5 is where you BUILD a physical working version of those designs. You need the detailed design FIRST before you can create a prototype.

---

### 1.4 Process Variables

**Simple Explanation:** Process variables are the physical quantities you measure and control in an automated system. Sensors monitor them, actuators adjust them.

| Variable | What It Is | Common Sensors |
|----------|-----------|----------------|
| **Temperature (T)** | Degree of hotness/coldness | Thermocouples, RTDs, thermistors |
| **Pressure (P)** | Force per unit area | Pressure transducers, piezoelectric |
| **Level (L)** | Height/volume | Ultrasonic, capacitive sensors |
| **Flow (F)** | Rate of fluid movement | Turbine meters, ultrasonic |
| **Position (X)** | Location/displacement | Encoders, potentiometers, LVDTs |
| **Speed (V)** | Rate of motion | Tachometers, encoders |
| **Force (F)** | Mechanical load/tension | Load cells, strain gauges |
| **Humidity (H)** | Moisture in air | Capacitive/resistive sensors |

**Memory trick:** "TPLFSFPH" — Temperature, Pressure, Level, Flow, Speed, Force, Position, Humidity

---

**How to tackle:**
- For naming questions: Recall the 8 main process variables
- For sensor matching: Match each variable to its common sensor type
- Relate process variables back to the block diagram (they are the inputs to sensors)

---

**Example 1:**
> **Q:** Name four common process variables and the sensors used to measure them.
>
> **A:**
> 1. Temperature — Thermocouple/RTD
> 2. Pressure — Pressure transducer
> 3. Level — Ultrasonic sensor
> 4. Flow — Turbine meter

**Example 2:**
> **Q:** A mechatronics system needs to control the temperature of a chemical reactor. What sensor would you use?
>
> **A:** A thermocouple or RTD would measure the temperature. The sensor output (voltage) would be conditioned by an op-amp circuit, converted to digital by an ADC, and read by the microcontroller to adjust heating/cooling actuators.

---

### 1.5 Mechatronics Block Diagram (Standard Layout)

**Memorize this:** The mechatronics system block diagram shows how everything connects in a loop.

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

**Key flow:** PV → Sensor → Signal Conditioning → ADC → Controller → Power Drive → Actuator → PV

---

**How to tackle:**
- For "draw the block diagram" questions: Start with Process Variables at top, work DOWN through each block
- For "explain the flow" questions: Trace the signal from measurement through control back to the process
- Memorize the order: PV → Sensor → Conditioning → ADC → Controller → Power Drive → Actuator → PV

---

**Example 1:**
> **Q:** Draw and explain the standard mechatronics system block diagram.
>
> **A:** [Draw the diagram above]. Starting from process variables→sensors measure them→signal conditioning prepares the signal→ADC digitizes it→microcontroller runs control algorithm→power drive amplifies the control signal→actuator acts on the process→loop repeats.

**Example 2:**
> **Q:** Where does an op-amp fit in the mechatronics block diagram?
>
> **A:** The op-amp is part of the Signal Conditioning block. It scales and shifts sensor voltages to match the ADC's input range. Without proper signal conditioning, the ADC would waste resolution or the signal would be too weak to measure accurately.

---

## TOPIC 2: Sensor Characteristics

### 2.1 Span, Sensitivity, and Ideal Straight-Line Fit

**Simple Explanation:** A sensor maps a physical measurement (pressure, temperature) to an electrical signal (voltage, current).
- **Input Full Scale (IFS):** Total physical range the sensor can measure (e.g., 0-100 kPa)
- **Output Full Scale (OFS):** Total electrical range the sensor outputs (e.g., 0.5-4.5 V)
- **Sensitivity:** The slope — how many volts per unit of measurement
- **Ideal line:** Uses two endpoints to create Vout = m × Input + b

---

**Key Formulas with SI Units:**

1. **Sensitivity (S) = ΔOutput / ΔInput**
   - Meaning: How much output changes per unit input
   - SI Unit: V/kPa, mV/°C, mA/bar (depends on sensor type)

2. **Input Full Scale: IFS = I_MAX - I_MIN**
   - Meaning: The total measurement span
   - SI Unit: kPa, °C, bar (same as process variable)

3. **Output Full Scale: OFS = O_MAX - O_MIN**
   - Meaning: The total electrical span
   - SI Unit: V, mV, mA

4. **Ideal Line Equation: Vout = m × Input + b**
   - m = Slope = (O_MAX - O_MIN) / (I_MAX - I_MIN) = OFS / IFS
   - b = Intercept = value of Vout when Input = 0

---

**How to tackle:**
1. Identify the two endpoints: (I_MIN, O_MIN) and (I_MAX, O_MAX)
2. Calculate IFS and OFS
3. Calculate m (sensitivity) using slope formula
4. Find b (intercept) by plugging in one endpoint
5. Write the full equation: Vout = m × Input + b

---

**Example 1: Full Sensor Characteristic Problem**
> **Q:** Pressure sensor: 0-100 kPa input. Test data: 0kPa→0.52V, 25kPa→1.48V, 50kPa→2.55V, 75kPa→3.45V, 100kPa→4.50V.
>
> Find: (a) Ideal straight-line equation, (b) Non-linearity at 25kPa in mV and %OFS.

**Step-by-Step:**

**Step 1:** Identify endpoints
- (I_MIN, O_MIN) = (0 kPa, 0.52 V)
- (I_MAX, O_MAX) = (100 kPa, 4.50 V)

**Step 2:** Calculate IFS and OFS
- IFS = 100 - 0 = 100 kPa
- OFS = 4.50 - 0.52 = 3.98 V

**Step 3:** Find sensitivity (slope m)
```
m = (4.50 V - 0.52 V) / (100 kPa - 0 kPa)
m = 3.98 V / 100 kPa
m = 0.0398 V/kPa = 39.8 mV/kPa
```

**Step 4:** Find intercept b
- When P = 0 kPa, V = 0.52 V, so b = 0.52 V

**Answer:** `V = 0.0398P + 0.52` with sensitivity = **0.0398 V/kPa**

**(b) Non-linearity at 25 kPa:**
```
V_pred = 0.0398(25) + 0.52 = 1.515 V
Error = |1.515 - 1.48| = 0.035 V = 35 mV
% = 0.035/3.98 × 100 = 0.88%
```

**Example 2:**
> **Q:** Hydraulic sensor: 0-14 bar input, 1-10 V output. Find IFS, OFS, and sensitivity.

**Step-by-Step:**
- IFS = 14 - 0 = **14 bar**
- OFS = 10 - 1 = **9 V**
- Sensitivity = 9/14 = **0.643 V/bar = 643 mV/bar**

**Common Mistakes:**
- Using wrong endpoints (not min and max)
- Forgetting to subtract I_MIN from I_MAX
- Confusing IFS with a single value (it's a range)

---

### 2.2 Non-Linearity Error Calculations

**Simple Explanation:** Real sensors aren't perfectly straight. The **non-linearity error** is how far the actual measurement deviates from the ideal straight line. Expressed as a percentage of OFS.

---

**Key Formulas with SI Units:**
1. **Absolute Error = |V_predicted - V_measured|**
   - SI Unit: V or mV

2. **% Non-linearity = (Absolute Error / OFS) × 100%**
   - SI Unit: %
   - OFS = Output Full Scale

---

**How to tackle:**
1. Calculate the predicted voltage using the ideal line equation
2. Find the absolute difference: |Predicted - Measured|
3. Convert to mV if needed (×1000)
4. Divide by OFS and multiply by 100 to get %

---

**Example 1:**
> **Q:** Using V = 0.0398P + 0.52, at P = 25 kPa actual voltage is 1.48 V. Find non-linearity error in mV and % of OFS.

**Step-by-Step:**

**Step 1:** Calculate predicted voltage
```
V_pred = 0.0398(25) + 0.52
       = 0.995 + 0.52
       = 1.515 V
```

**Step 2:** Find absolute error
```
Error = |1.515 V - 1.480 V|
      = 0.035 V
      = 35 mV
```

**Step 3:** Express as % of OFS
```
% = 0.035 V / 3.98 V × 100%
  = 0.88%
```

**Example 2:**
> **Q:** Temperature transducer has max deviation of 0.045 V from ideal. Output spans 0.5 V to 4.5 V. Find worst-case % non-linearity.

**Step-by-Step:**
```
OFS = 4.5 V - 0.5 V = 4.0 V

% Non-linearity = (0.045 V / 4.0 V) × 100% = 1.125%
```

**Common Mistakes:**
- Using wrong OFS value (must be O_MAX - O_MIN)
- Forgetting to take absolute value
- Mixing up % and decimal form (0.88% not 0.88)

---

## TOPIC 3: Design with Op-Amp and ADC

### 3.1 Range Mapping (y = mx + b) for Signal Conditioning

**Simple Explanation:** A sensor outputs a narrow voltage range (e.g., 0.5-1.5 V). An ADC has a wider input range (e.g., 0-4 V). Direct connection wastes ADC resolution. Design an op-amp circuit to SCALE and SHIFT the sensor output to fill the ADC input range.

---

**Key Formulas with SI Units:**
1. **Gain: m = (ADC_max - ADC_min) / (Sensor_max - Sensor_min)**
   - Meaning: Scaling factor
   - SI Unit: unitless (V/V)

2. **Offset: b = ADC_min - m × Sensor_min**
   - Meaning: Voltage shift needed
   - SI Unit: V

3. **Transfer function: Vout = m × Vin + b**
   - SI Unit: V

---

**How to tackle:**
1. Map sensor min/max → ADC min/max
2. Calculate m = (ADC_max - ADC_min) / (Sensor_max - Sensor_min)
3. Use coordinate pair to solve for b
4. Write Vout = m × Vin + b

---

**Example 1:**
> **Q:** Sensor: 0.5-1.5 V → ADC: 0-4 V (10-bit). Find transfer function.

**Step-by-Step:**

**Step 1:** Find gain m
```
m = (4.0 - 0) / (1.5 - 0.5)
  = 4.0 / 1.0
  = 4
```

**Step 2:** Find offset b using (Vin = 0.5, Vout = 0)
```
0 = 4(0.5) + b
0 = 2 + b
b = -2 V
```

**Answer:** `Vout = 4Vin - 2`

**Example 2:**
> **Q:** Pressure transducer: 0.2-1.0 V → PLC analog input: 0-5 V. Find mapping equation.

**Step-by-Step:**
```
m = (5.0 - 0) / (1.0 - 0.2)
  = 5.0 / 0.8
  = 6.25

0 = 6.25(0.2) + b
0 = 1.25 + b
b = -1.25 V
```

**Answer:** `Vout = 6.25Vin - 1.25`

**Common Mistakes:**
- Forgetting to use ADC range as output (y) and sensor range as input (x)
- Sign of b: if b is negative, you need an offset subtraction circuit; if b is positive, you need an offset addition circuit

---

### 3.2 Hardware Circuit Implementation (Choosing Resistors)

**Simple Explanation:** Once you have `Vout = mVin + b`, pick an op-amp configuration:
- If `b = 0`: Use inverting or non-inverting amplifier
- If `b > 0`: Use summing amplifier (add reference voltage)
- If `b < 0`: Use difference amplifier (subtract reference voltage)

**Rewriting trick:** `Vout = 4Vin - 2` = `4(Vin - 0.5)` → differential amplifier with gain = 4 subtracting 0.5 V.

---

**Key Formulas:**
1. **Inverting amp: Vout = -(Rf/Rin) × Vin**
2. **Non-inverting amp: Vout = (1 + Rf/R1) × Vin**
3. **Differential amp: Vout = (R2/R1)(V2 - V1)**
4. **Voltage divider: Vout = Vin × [R2/(R1+R2)]**

---

**How to tackle:**
1. Rewrite Vout = m(Vin - Vref) if b is negative
2. This gives gain = m and reference voltage = Vref = b/m (in absolute value)
3. For differential amp: R2/R1 = m
4. Choose a standard resistor value for R1 (e.g., 10 kΩ)
5. Calculate R2 = m × R1
6. Generate Vref with voltage divider if needed

---

**Example 1:**
> **Q:** Implement Vout = 4Vin - 2 using a differential amplifier. Choose resistor values.

**Step-by-Step:**

**Step 1:** Restructure: `Vout = 4(Vin - 0.5)`

**Step 2:** Differential amp: `Vout = (R2/R1)(V2 - V1)`
- Gain = R2/R1 = 4
- V2 = Vin, V1 = Vref = 0.5 V

**Step 3:** Choose R1 = 10 kΩ
- R2 = 4 × 10 kΩ = **40 kΩ**

**Step 4:** Generate Vref = 0.5 V using voltage divider
- If Vcc = 5 V: 0.5 = [R2/(R1+R2)] × 5
- R2/(R1+R2) = 0.1 → If R2 = 1 kΩ, R1 = 9 kΩ

**Answer:** R1 = 10 kΩ, R2 = 40 kΩ, Vref = 0.5 V

**Example 2:**
> **Q:** Design an inverting amplifier with gain = -5. Choose resistors.

**Step-by-Step:**

**Step 1:** Inverting amp: `Vout = -(Rf/Rin) × Vin`
- Rf/Rin = 5

**Step 2:** Choose Rin = 10 kΩ
- Rf = 5 × 10 kΩ = **50 kΩ**

**Answer:** Rin = 10 kΩ, Rf = 50 kΩ

**Common Mistakes:**
- Using the wrong amplifier type for the sign of b
- Not rewriting Vout = m(Vin - Vref) first
- Choosing resistor values that don't exist in standard ranges

---

### 3.3 Op-Amp as Comparator

**Simple Explanation:** An op-amp as a comparator compares two voltages:
- `Vout = A(V+ - V-)` where A ≈ 1,000,000
- V+ > V- : Output swings to **positive rail** (+Vcc)
- V+ < V- : Output swings to **negative rail** (-Vcc)
- Output saturates at the supply rails

---

**Key Formulas:**
1. **When V+ > V- : Vout = +Vcc (saturated high)**
2. **When V+ < V- : Vout = -Vcc (saturated low)**
3. **No negative feedback — operates in open loop**

---

**How to tackle:**
1. Identify which input gets the signal and which gets the threshold
2. Determine: when Vin > Vthreshold, output goes to one rail; when Vin < Vthreshold, output goes to the other rail
3. Sketch the output based on the input signal crossing the threshold

---

**Example 1: Comparator with Square Wave Input**
> **Q:** Op-amp ±10V supply, A = 1,000,000. Input: 60mV avg square wave (20ms period, 50% duty). Vthreshold = -30mV on inverting input. Sketch output.

**Step-by-Step:**

**Step 1:** Determine behavior
- V- = Vthreshold = -30mV (inverting input)
- V+ = input signal (non-inverting input)
- Output = +10V when Vin > -30mV
- Output = -10V when Vin < -30mV

**Step 2:** Analyze signal
- During Ton (Vin ≈ 60mV): 60mV > -30mV → +10V
- During Toff (Vin ≈ 0V): 0V > -30mV → +10V

**Answer:** Output is constantly **+10V** (input always above -30mV)

**For Vthreshold = +30mV:**
- Ton (60mV): 60mV > 30mV → +10V
- Toff (0V): 0V < 30mV → -10V
- Output swings between +10V and -10V at 20ms period

**Example 2: Temperature-Controlled Fan**
> **Q:** Design a comparator using MCP9700 to turn on a fan at 50°C. Sensor: Vout = 0.01T + 0.5 (V). Supply = 5V.

**Step-by-Step:**

**Step 1:** Calculate sensor voltage at 50°C
```
Vout = 0.01(50) + 0.5
     = 0.5 + 0.5
     = 1.0 V
```

**Step 2:** Design comparator
- Sensor → V+ (non-inverting)
- 1.0V reference → V- (inverting)
- T > 50°C: V+ > 1.0V → output HIGH (fan ON)
- T < 50°C: V+ < 1.0V → output LOW (fan OFF)

**Step 3:** Generate 1.0V from 5V supply
```
1.0 = [R2/(R1+R2)] × 5
R2/(R1+R2) = 0.2
Choose R2 = 10 kΩ, R1 = 40 kΩ
```

**Answer:** LM358 op-amp. Sensor → V+. 40kΩ + 10kΩ voltage divider → V- at 1.0V.

**Common Mistakes:**
- Confusing which input is inverting vs non-inverting
- Forgetting that the output saturates at the supply rails (±Vcc)
- Not checking if the input actually crosses the threshold before concluding a change in output

---

### 3.4 Difference Amplifier Design

**Simple Explanation:** When you need `Vout = aV1 - bV2`, use a difference amplifier. The general form uses 4 resistors to set the coefficients.

**General equation:** `Vout = (1 + R2/R1)[R4/(R3+R4)]V1 - (R2/R1)V2`

When R4/R3 = R2/R1 (matched resistors), simplifies to: `Vout = (R2/R1)(V1 - V2)`

---

**How to tackle:**
1. Write the general equation
2. Match coefficients: coefficient of V2 = R2/R1, coefficient of V1 = (1 + R2/R1)[R4/(R3+R4)]
3. Solve resistor ratios step by step
4. Choose standard resistor values

---

**Example:**
> **Q:** Design circuit: Vout = 1V1 - 0.5V2. Choose resistors.

**Step-by-Step:**

**Step 1:** Match coefficients
```
Coefficient of V2: R2/R1 = 0.5
Coefficient of V1: (1 + R2/R1)[R4/(R3+R4)] = 1
```

**Step 2:** Solve for R1, R2
```
R2/R1 = 0.5 → R1 = 2 × R2
Choose R2 = 10 kΩ, then R1 = 20 kΩ
```

**Step 3:** Solve for R3, R4
```
(1 + 10/20)[R4/(R3+R4)] = 1
1.5 × R4/(R3+R4) = 1
R4/(R3+R4) = 2/3
Choose R4 = 10 kΩ
10/(R3 + 10) = 2/3
30 = 2(R3 + 10)
R3 = 5 kΩ
```

**Answer:** R1 = 20k, R2 = 10k, R3 = 5k, R4 = 10k

---

### 3.5 Inverting Amplifier with Voltage Divider at Input

**Simple Explanation:** If the input to an inverting amplifier first passes through a voltage divider, the effective input voltage is reduced before amplification.

**Combined formula:** Vout = -(Rf/Rg) × [R2/(R1+R2)] × Vin

---

**How to tackle:**
1. Calculate the voltage divider ratio: R2/(R1+R2)
2. Multiply the input voltage by this ratio to get effective input
3. Apply the inverting amplifier gain to the effective input

---

**Example:**
> **Q:** Two equal R1 resistors form a voltage divider at input. Vin = 1mV, Rf = 5.1kΩ, Rg = 100Ω. Find Vout.

**Step-by-Step:**

**Step 1:** Find effective input voltage after divider
```
Divider ratio = R1/(R1+R1) = 1/2
Vin_effective = 1mV × 1/2 = 0.5 mV
```

**Step 2:** Apply inverting amplifier gain
```
Gain = -Rf/Rg = -5100/100 = -51
Vout = -51 × 0.5mV = -25.5 mV
```

**Compare with no divider:** Vout = -51 × 1mV = -51 mV

The voltage divider reduces the output by half because the input is halved.

---

### 3.6 Signal Attenuation (Voltage Dividers)

**Simple Explanation:** Sometimes a sensor outputs a voltage HIGHER than the ADC can handle. Use a voltage divider to **attenuate** (reduce) the signal.

**Voltage divider formula:** Vout = Vin × [R2/(R1+R2)]
**Attenuation factor:** R2/(R1+R2)

---

**How to tackle:**
1. Find the attenuation factor needed: ADC_max / Sensor_max
2. Set R2/(R1+R2) = attenuation factor
3. Choose standard resistor values

---

**Example:**
> **Q:** Pressure sensor outputs 0-10V. Arduino ADC accepts 0-5V. Design a voltage divider.

**Step-by-Step:**

**Step 1:** Find attenuation factor
```
Factor = 5V / 10V = 0.5
```

**Step 2:** Set divider ratio
```
R2/(R1+R2) = 0.5 → R2 = R1
```

**Step 3:** Choose resistors
- R1 = **10 kΩ**, R2 = **10 kΩ**

**Circuit:** Sensor → R1(10k) → junction → R2(10k) → GND. ADC reads from the junction.

---

### 3.7 Signal Conditioning Circuits (Filters & Protection)

**Simple Explanation:** Before feeding a sensor signal to an ADC, you may need:
- **Low-pass filter:** Series R + capacitor C to ground — blocks high-frequency noise
- **Zener protection:** Zener diode from signal line to ground — clamps over-voltage
- **Current limiting:** Series resistor to prevent high current damage

**Key Formulas:**
1. **LPF cutoff frequency: fc = 1/(2πRC)** — frequencies above fc are filtered out
2. **Zener clamping:** Voltage cannot exceed Vz (e.g., 5.1V zener protects 5V ADC)

---

**How to tackle:**
- For filter design: Given fc, calculate R and C using fc = 1/(2πRC)
- For protection: Choose zener voltage slightly above ADC max input voltage

---

**Example 1:**
> **Q:** You need a low-pass filter with cutoff at 100 Hz. Choose R and C.

**Step-by-Step:**
```
fc = 1/(2πRC) = 100 Hz
If C = 1 µF:
R = 1/(2π × 100 × 10^-6)
R = 1592 Ω ≈ 1.6 kΩ
```

**Example 2:**
> **Q:** A sensor output can occasionally spike to 12V. The ADC accepts 0-5V. How do you protect it?

**A:** Place a 5.1V zener diode from the signal line to ground. Normal signals (0-5V) pass through. If a spike exceeds 5.1V, the zener conducts to ground, protecting the ADC.

---

### 3.8 Sinking & Sourcing (NPN/PNP)

**Simple Explanation:** These describe how current flows in DC control circuits.

**Sinking (NPN):** The device switches the GROUND path.
- Current: +24V → Load → NPN → 0V
- "Positive common, negative switched"
- NPN sensors: output goes LOW when active

**Sourcing (PNP):** The device switches the POWER path.
- Current: +24V → PNP → Load → 0V
- "Negative common, positive switched"
- PNP sensors: output goes HIGH when active

**Memory trick:**
- NPN = "si**N**ki**N**g" (both have N) → switches ground
- PNP = "sourci**P**NG" → switches power
- "NPN = Never Positive iN" (switches negative/ground)

**CRITICAL:** A sinking input requires a sourcing sensor (and vice versa).

---

**How to tackle:**
1. Read the label: "sinking" = NPN type, "sourcing" = PNP type
2. Sinking input needs sourcing (PNP) sensor — they must be opposite
3. Trace current flow: from +24V through the load/switch to 0V

---

**Example 1:**
> **Q:** A PLC input module is "sinking (NPN)". What type of sensor should you use?

**A:** A sinking input requires a **sourcing (PNP)** sensor. The sensor must provide +24V (source) to the input when active.

**Example 2:**
> **Q:** Explain the current path in a sourcing (PNP) output module driving a load.

**A:** Current flows: +24V DC → PNP output switch → load → 0V DC (common). The PNP "sources" current from positive supply.

---

### 3.9 ADC Resolution & Dynamic Range

**Simple Explanation:**
- **Resolution (LSB):** Smallest voltage change the ADC can detect
- **Dynamic Range:** Ratio of largest to smallest measurable signal (in dB)

---

**Key Formulas with SI Units:**
1. **LSB = Vref / 2^N**
   - Meaning: Resolution step size
   - SI Unit: V or mV
   - More bits = smaller steps = finer measurement

2. **DR ≈ 6.02 × N (dB)**
   - Meaning: Dynamic range
   - SI Unit: dB
   - More bits = greater dynamic range

---

**How to tackle:**
1. Calculate number of steps: 2^N
2. Divide the voltage reference by steps to get LSB
3. For dynamic range: multiply number of bits by 6.02

---

**Example 1:**
> **Q:** 10-bit ADC, Vref = 0-4V. Find resolution and dynamic range.

**Step-by-Step:**
```
Steps = 2^10 = 1024
LSB = 4V / 1024 = 3.91 mV
DR = 6.02 × 10 = 60.2 dB
```

**Example 2:**
> **Q:** Compare 8-bit vs 12-bit ADC (both Vref = 5V).

**Step-by-Step:**
```
8-bit: LSB = 5/256 = 19.53 mV
12-bit: LSB = 5/4096 = 1.22 mV
Improvement = 19.53 - 1.22 = 18.31 mV reduction (16× better)
```

**Common Mistakes:**
- Forgetting squared: 2^N, not 2 × N
- Confusing LSB with a percentage — it's an actual voltage (Vref/2^N)

---

## TOPIC 4: Actuator Sizing — DC Motor

### 4.1 Internal Parameter Derivations (K_T, K_ω, R)

**Simple Explanation:** A DC motor datasheet gives:
- **Stall torque (Ts):** Maximum torque when shaft is locked
- **Stall current (Is):** Current when shaft is locked (Eb = 0)
- **No-load speed (ωo):** Maximum RPM with nothing attached
- **No-load current (Io):** Current when nothing attached (overcomes friction)

From these, DERIVE:
- **Torque constant KT (Nm/A):** How much torque per amp
- **Speed constant Ke (V/(rad/s)):** Same numerical value as KT!
- **Resistance R (Ω):** V/Is (at stall, Eb = 0)
- **Speed-torque gradient Kω (rpm/Nm):** Speed drop per Nm of load

---

**Key Formulas with SI Units:**
1. **KT = Ts / (Is - Io)**
   - Meaning: Torque constant — torque per unit current
   - SI Unit: Nm/A

2. **Ke = Eb / ω** (in rad/s)
   - Meaning: Speed constant — voltage per unit speed
   - SI Unit: V/(rad/s)
   - CRITICAL: KT = Ke (same numerical value!)

3. **R = V / Is**
   - Meaning: Armature resistance
   - SI Unit: Ω

4. **Kω = ωo / Ts**
   - Meaning: Speed-torque gradient
   - SI Unit: rpm/Nm

---

**How to tackle:**
1. Calculate R first (easiest): R = V/Is
2. Calculate KT: KT = Ts/(Is - Io)
3. Calculate Kω: Kω = ωo/Ts
4. Remember: Ke = KT (numerically equal)

**Alternative approach when Ts is unknown:**
1. Find Ebo = V - R × Io (back EMF at no-load)
2. Convert ωo to rad/s: ωo_rad = 2π × ωo/60
3. Ke = Ebo / ωo_rad (in V/(rad/s))
4. KT = Ke (same value)
5. Then find Ts = KT × (Is - Io)

---

**Example 1:**
> **Q:** Motor: V = 24V, Ts = 8.5 Nm, Is = 3.0 A, Io = 0.5 A, ωo = 200 rpm. Find KT, R, Kω.

**Step-by-Step:**

**Step 1 — Torque constant KT:**
```
KT = Ts / (Is - Io)
   = 8.5 / (3.0 - 0.5)
   = 8.5 / 2.5
   = 3.4 Nm/A
```

**Step 2 — Armature resistance (at stall, Eb=0):**
```
R = V / Is
  = 24 / 3.0
  = 8 Ω
```

**Step 3 — Speed-torque gradient:**
```
Kω = ωo / Ts
   = 200 / 8.5
   = 23.53 rpm/Nm
```

**Example 2:**
> **Q:** PM DC motor: Vs = 12V, ωo = 1000 rpm, Io = 0.25A, R = 2Ω. Find Is, KT, Kω.

**Step-by-Step:**

**Step 1 — Stall current:**
```
Is = V/R = 12/2 = 6 A
```

**Step 2 — Find KT using no-load back EMF:**
```
Ebo = V - R×Io = 12 - 2(0.25) = 11.5 V
ωo(rad/s) = (1000 × 2π) / 60 = 104.72 rad/s
Ke = Ebo / ωo = 11.5 / 104.72 = 0.11 V/(rad/s)
KT = Ke = 0.11 Nm/A
```

**Step 3 — Speed-torque constant:**
```
Ts = KT × (Is - Io) = 0.11(6 - 0.25) = 0.633 Nm
Kω = ωo / Ts = 1000 / 0.633 = 1580 rpm/Nm
```

**Common Mistakes:**
- Forgetting that KT = Ke numerically (but units differ!)
- Using Is instead of (Is - Io) in KT formula
- Not converting to rad/s when using Ke formula

---

### 4.2 Load Performance, Mechanical Power, and System Efficiency

**Simple Explanation:** When you add a load to a DC motor:
1. Load current increases: Iload = Tload / KT
2. Speed decreases: ωload = ωo - Kω × Tload
3. Mechanical power: Pm = Tload × ωload (MUST use rad/s!)
4. Electrical power: Pe = V × Itotal
5. Efficiency: η = Pm / Pe × 100%

---

**Key Formulas with SI Units:**
1. **Iload = Tload / KT** (SI: A)
2. **Itotal = Iload + Io** (SI: A)
3. **ωload = ωo - Kω × Tload** (SI: rpm)
4. **ω(rad/s) = 2π × ω(rpm) / 60** (SI: rad/s)
5. **Pm = Tload × ωload(rad/s)** (SI: W)
6. **Pe = V × Itotal** (SI: W)
7. **η = Pm / Pe × 100%** (SI: %)

---

**How to tackle:**
1. Calculate Iload = Tload/KT
2. Calculate Itotal = Iload + Io
3. Calculate ωload = ωo - Kω × Tload (in rpm)
4. CRITICAL: Convert rpm to rad/s before calculating power!
5. Calculate Pm = Tload × ω(rad/s)
6. Calculate Pe = V × Itotal
7. Calculate η = Pm/Pe × 100%

---

**Example 1: Full Load Performance**
> **Q:** Motor: KT=3.4 Nm/A, Io=0.5A, ωo=200rpm, Kω=23.53 rpm/Nm, V=24V. Calculate performance at Tload = 3.4 Nm.

**Step-by-Step:**

**Step 1 — Load current:**
```
Iload = 3.4 / 3.4 = 1.0 A
```

**Step 2 — Total current:**
```
Itotal = 1.0 + 0.5 = 1.5 A
```

**Step 3 — Operating speed under load:**
```
ωload = 200 - (23.53 × 3.4)
      = 200 - 80
      = 120 rpm
```

**Step 4 — Convert RPM to rad/s (CRITICAL!):**
```
ω(rad/s) = (2π × 120) / 60
         = 753.98 / 60
         = 12.57 rad/s
```

**Step 5 — Mechanical power:**
```
Pm = 3.4 × 12.57 = 42.74 W
```

**Step 6 — Electrical power:**
```
Pe = 24 × 1.5 = 36.0 W
```

**Step 7 — Efficiency:**
```
η = 42.74 / 36.0 × 100% = 118.7%
```

*Note: >100% shows this is a simplified linear model. Real motors are always <100%.*

**Example 2:**
> **Q:** Motor: 12V supply, Itotal = 2.5A, ω = 15 rad/s, Tload = 1.5 Nm. Find efficiency.

**Step-by-Step:**
```
Pm = 1.5 × 15 = 22.5 W
Pe = 12 × 2.5 = 30.0 W
η = 22.5 / 30 × 100% = 75%
```

**Common Mistakes:**
- **NOT converting rpm to rad/s** — this is the #1 exam error!
- Forgetting to add I0 when calculating Itotal
- Using ω in rpm for Pm formula (Pm = T × ω requires rad/s)

---

## TOPIC 5: Power Drive — Design with MOSFET & Optocoupler

### 5.1 Isolation Circuitry and Current Transfer Ratio (CTR)

**Simple Explanation:** You cannot connect a 5V microcontroller directly to a 24V motor circuit — it would be destroyed. An **optocoupler** isolates them:
- **Inside:** An LED shines light across a gap onto a photo-transistor
- **The signal crosses optically** — no electrical connection
- **CTR (Current Transfer Ratio):** IC/IF × 100% — links input current to output current

---

**Key Formulas with SI Units:**
1. **Rseries = (Vsource - VF) / IF**
   - Meaning: Current-limiting resistor for optocoupler LED
   - SI Unit: Ω

2. **CTR = IC / IF × 100%**
   - Meaning: Current Transfer Ratio
   - SI Unit: %

3. **IC = IF × CTR**
   - Meaning: Output collector current
   - SI Unit: A (or mA)

---

**How to tackle:**
1. Calculate voltage across resistor: VR = Vsource - VF
2. Calculate series resistor using Ohm's Law: R = VR / IF
3. Round to nearest standard resistor value (e.g., 2.2 kΩ instead of 2280 Ω)
4. Calculate output current: IC = IF × CTR

---

**Example 1:**
> **Q:** 24V rail drives optocoupler LED (VF = 1.2V, IF = 10mA, CTR = 50%). Find Rseries and IC.

**Step-by-Step:**

**Step 1 — Voltage across resistor:**
```
VR = 24 - 1.2 = 22.8 V
```

**Step 2 — Series resistor:**
```
Rseries = 22.8 / 0.010 = 2280 Ω
Use standard value: 2.2 kΩ
```

**Step 3 — Output current:**
```
IC = 10mA × 0.50 = 5 mA
```

**Example 2:**
> **Q:** 5V microcontroller pin drives optocoupler (VF = 1.4V, IF = 15mA, CTR = 120%). Find Rseries and IC.

**Step-by-Step:**
```
VR = 5 - 1.4 = 3.6 V
Rseries = 3.6 / 0.015 = 240 Ω
IC = 15mA × 1.20 = 18 mA
```

**Common Mistakes:**
- Forgetting to subtract VF from Vsource
- Using CTR as a decimal instead of percentage (CTR 50% = 0.50, not 50)
- Not rounding to standard resistor values

---

### 5.2 MOSFET Protection (Flyback Diode, Gate Resistor, Pull-Down)

**Simple Explanation:** When driving a motor with a MOSFET, you need three protection components:

**1. Flyback Diode (across the motor):**
- When MOSFET turns OFF, motor inductance generates a voltage spike: V = L × di/dt
- The flyback diode gives this current a safe path to circulate
- **Without it: MOSFET is destroyed by the voltage spike!**
- Connected **reverse-biased** (cathode to +V, anode to drain)

**2. Gate Pull-Down Resistor (Rpd = 10 kΩ):**
- Ensures MOSFET stays OFF when microcontroller pin floats (startup/reset)
- Typical value: **10 kΩ**

**3. Gate Resistor (Rg = 100-470 Ω):**
- Limits peak switching current
- Dampens high-frequency oscillations
- Typical value: **100-470 Ω**

---

**How to tackle:**
- For theory questions: Explain WHAT each component does and WHAT happens if it's missing
- For sketch questions: Draw the COMPLETE circuit with all components labeled
- Remember the flow: µC → optocoupler → Rg → MOSFET gate (with Rpd to GND)

---

**Example 1:**
> **Q:** Explain what happens if the flyback diode is omitted from a motor drive circuit.

**A:** When the MOSFET turns off, the motor's inductance forces current to keep flowing. Without a flyback diode, the collapsing magnetic field generates a massive voltage spike (V = L × di/dt). This exceeds the MOSFET's VDS breakdown rating, **destroying the transistor.**

**Example 2:**
> **Q:** What is the purpose of a pull-down resistor on a MOSFET gate?

**A:** The pull-down resistor ensures the MOSFET stays OFF when the microcontroller pin is floating (during boot, reset, or disconnected state). Without it, stray static charge or EMI could accidentally turn the MOSFET ON.

---

### 5.3 Complete Power Drive Circuit (Sketch Question)

**Memorize this schematic for the exam:**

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
3. Rpd from gate to GND (10 kΩ)
4. Flyback diode across motor (reverse-biased)
5. Optocoupler isolates 5V µC side from 24V motor side

---

**How to tackle the sketch question:**
1. Start with the microcontroller GPIO pin on the left
2. Draw a resistor (Rseries) in series with the optocoupler's LED (pins 1-2)
3. Connect the optocoupler's transistor (pins 3-4) to a gate resistor (Rg)
4. Draw a pull-down resistor (Rpd) from gate to ground (10 kΩ)
5. Connect the MOSFET: gate→Rg, drain→motor(-), source→GND
6. Connect +24V to motor(+) and motor(-) to drain
7. Add flyback diode across the motor (cathode to +24V, anode to drain)
8. Label ALL components and values

---

## Exam Strategy Checklist

### Topic-by-Topic Quick Reference:

| Topic | Key Point | Watch Out For |
|-------|-----------|---------------|
| **Theory** | Concurrent = teamwork, Sequential = relay race | 5 subsystems memorization |
| **Sensor** | Endpoints → slope → equation → errors | Wrong endpoint identification |
| **Op-Amp** | y = mx + b, signal conditioning equation | Sign of b (positive or negative) |
| **Comparator** | V+ > V- → positive rail | Which input is which |
| **ADC** | Resolution = Vref/2^N | Forgetting it's 2^N, not 2×N |
| **DC Motor** | KT = Ke, P = T × ω | **RPM → rad/s conversion!** |
| **Power Drive** | Rseries, CTR, flyback, Rpd, Rg | Forgetting flyback diode |

### Common Mistakes Table:
| Mistake | Topic | Correct Approach |
|---------|-------|------------------|
| Using wrong endpoints | Sensors | Use ONLY min and max endpoints |
| Forgetting rpm→rad/s | Motor | ALWAYS convert before power calc |
| Confusing sinking/sourcing | Op-Amp | NPN = sink, PNP = source |
| Using inline fractions | All | Use vertical fraction layout (3+ lines) |
| Missing flyback diode | Power Drive | Always include in sketch questions |
| Not showing work | All | Partial marks for correct method even if calc wrong |

### Memory Triggers:
- **"NPN = Never Positive iN"** — switches ground (sinking)
- **"siNkiNg has N"** — NPN = sinking
- **"b negative → differential amp"** — subtracts reference voltage
- **"b positive → summing amp"** — adds reference voltage
- **"KT = Ke"** — torque constant equals speed constant numerically

### Time Management on the Exam:
1. Scan all questions first — allocate time proportionally
2. Theory questions: 2-3 minutes each (concise bullet points)
3. Calculation questions: 8-10 minutes each (show ALL steps)
4. Sketch questions: 5-8 minutes (label all components)
5. Leave 5 minutes at end to review and check units

**Good luck on Monday! You've got this! 💪**
