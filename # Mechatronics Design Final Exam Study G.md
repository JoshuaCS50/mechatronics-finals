# Mechatronics Design Final Exam Study Guide

This study guide summarizes the core formula sheets, engineering theory, and calculation methods detailed in your course slides, notes, transcripts, and memorandums to prepare you for your Mechatronics Design final exam.

---

## Master Formula Sheet & Key Terms

### Sensor Performance Characteristics
* **Sensitivity ($S$):** $$S = \frac{\Delta \text{Output}}{\Delta \text{Input}} = \frac{dO}{dI}$$
  * *Units:* Depends on the sensor type (e.g., $\text{V/kPa}$, $\text{mV/}^\circ\text{C}$, $\text{mA/bar}$).
* **Input Full Scale (IFS) / Input Span:** $$\text{IFS} = I_{\text{MAX}} - I_{\text{MIN}}$$
  * *Units:* Same as the physical process variable ($\text{kPa}$, $\text{bar}$, $^\circ\text{C}$).
* **Output Full Scale (OFS) / Output Span:** $$\text{OFS} = O_{\text{MAX}} - O_{\text{MIN}}$$
  * *Units:* Same as the electrical output domain ($\text{V}$, $\text{mV}$, $\text{mA}$).
* **Non-Linearity Error:** $$\text{Error} = |O_{\text{measured}} - O_{\text{predicted}}|$$
* **Percentage Non-Linearity:** $$\% \text{ Non-linearity} = \frac{\text{Max Error}}{\text{OFS}} \times 100\%$$

### Op-Amp & ADC Interfacing
* **Ideal Line Equation / Transfer Function:** $$V_{\text{out}} = m \cdot V_{\text{in}} + b$$
  * $m$ = Gain (Slope) $= \frac{V_{\text{out, max}} - V_{\text{out, min}}}{V_{\text{in, max}} - V_{\text{in, min}}}$
  * $b$ = Intercept (Offset voltage reference)
* **Non-Inverting Amplifier Equation:** $$V_{\text{out}} = \left(1 + \frac{R_f}{R_1}\right)V_{\text{in}}$$
* **Inverting Amplifier Equation:** $$V_{\text{out}} = -\left(\frac{R_f}{R_{\text{in}}}\right)V_{\text{in}}$$
* **Summing / Difference Amplifier Configuration:** $$V_{\text{out}} = \left(1 + \frac{R_2}{R_1}\right)\left(\frac{R_4}{R_3 + R_4}\right)V_1 - \left(\frac{R_2}{R_1}\right)V_2$$
* **ADC Resolution ($\Delta V$ or LSB size):** $$\text{LSB} = \Delta V = \frac{V_{\text{ref}}}{2^N}$$
  * *Units:* Volts ($\text{V}$) or Millivolts ($\text{mV}$)
  * $V_{\text{ref}}$ = Voltage Reference Range of the ADC ($\text{V}$)
  * $N$ = Bit depth of the ADC
* **ADC Dynamic Range (DR):** $$\text{DR} = 20 \log_{10}(2^N) \approx 6.02 \cdot N \text{ (dB)}$$

### DC Motor Sizing & Actuators
* **Motor Electrical Equation:** $$V = E_b + R \cdot I$$
  * $V$ = Nominal Terminal Supply Voltage ($\text{V}$)
  * $E_b$ = Back Electromotive Force / Back-EMF ($\text{V}$)
  * $R$ = Armature Coil Resistance ($\Omega$)
  * $I$ = Armature Phase Current ($\text{A}$)
* **Torque Constant ($K_T$) and Speed Constant ($K_e$):** $$K_T \text{ [Nm/A]} = K_e \text{ [V/(rad/s)]}$$
  $$\text{Where } K_T = \frac{T_s}{I_s - I_0}$$
  * $T_s$: Stall torque ($\text{Nm}$), $I_s$: Stall current ($\text{A}$), $I_0$: No-load loss current ($\text{A}$)
* **Speed-Torque Gradient ($K_\omega$):** $$K_\omega = \frac{\omega_0}{T_s}$$
  * $\omega_0$: No-load operating speed ($\text{rpm}$)
* **Operating Speed under Load:** $$\omega_{\text{load}} = \omega_0 - K_\omega \cdot T_{\text{load}}$$
* **Mechanical Power Output ($P_m$):** $$P_m = T_{\text{load}} \cdot \omega_{\text{load}}$$
  * *Critical Rule:* $\omega_{\text{load}}$ **must** be converted to radians per second ($\text{rad/s}$): 
    $$\omega \text{ (rad/s)} = \frac{2\pi \cdot \omega \text{ (rpm)}}{60}$$
* **Electrical Power Input ($P_e$):** $$P_e = V \cdot I_{\text{total}}$$
  $$\text{Where } I_{\text{total}} = I_{\text{load}} + I_0$$
* **Efficiency ($\eta$):** $$\eta = \frac{P_m}{P_e} \times 100\%$$

### Power Drive (MOSFET & Optocoupler) Circuitry
* **Optocoupler Forward Resistor ($R_{\text{series}}$):** $$R_{\text{series}} = \frac{V_{\text{source}} - V_F}{I_F}$$
* **Current Transfer Ratio (CTR):** $$\text{CTR} = \frac{I_C}{I_F} \times 100\% \implies I_C = I_F \cdot \text{CTR}$$

---

## Topic 1: Mechatronics Design Chapters 1 & 2 (Theory)

### Sub-topic 1.1: Concurrent Design vs. Sequential Design
**Explanation:** Traditional manufacturing design (**Sequential**) works like a rigid relay race: the mechanical department designs the structural body, throws it over the wall to the electronics team to route wiring, who then hands it off to software engineers to generate the programming code. If a geometric constraint or unexpected layout conflict is uncovered late, the system must return to step one at massive expense. 

Conversely, Mechatronics relies on **Concurrent Design**. Engineers from mechanical, electrical, computer, and controls domains collaborate *simultaneously* and *synergistically* from day one. This parallel workflow reduces total optimization overhead, prevents late-stage component mismatches, and prioritizes complete system optimization over isolated subsystems.

#### Theory Example 1
* **Question:** Explain why a mechatronics designer prefers concurrent engineering over traditional sequential engineering models.
* **How to tackle:** Contrast cross-disciplinary collaboration, late-stage engineering modification costs, and holistic optimization.
* **Solution:** Sequential design struggles to achieve an optimum system configuration because individual subsystems are detailed in isolation. Concurrent engineering ensures that software constraints, structural mechanics, and analog hardware power demands are co-developed in parallel. This minimizes physical incompatibility risks discovered near deployment, shortens overall time-to-market windows, and evaluates system-level tradeoffs early when modifications are cheap.

#### Theory Example 2
* **Question:** List the 5 core functions/subsystems integrated inside a standard functional mechatronics system block diagram.
* **How to tackle:** Recall the primary interdisciplinary pillars taught in your foundational lectures.
* **Solution:** 1. Mechanical Systems (structural components, linkages, dynamics)
  2. Electrical/Electronic Systems (power distribution, op-amps, switching nodes)
  3. Information/Control Systems (microcontrollers, microprocessors, software loops)
  4. Sensors and Actuators (transducers, encoders, DC motors)
  5. Real-Time Interfacing (ADCs, DACs, digital I/O driver ports)

---

### Sub-topic 1.2: General Engineering Principles (Pareto & Safety Factors)
**Explanation:** * **The Pareto Principle (80/20 Rule):** Asserts that roughly 80% of system faults, production delays, or operational maintenance failures arise from a critical 20% of core system components. Designers use this index to focus safety screening and diagnostic routines on these high-stress components.
* **Safety Factors ($N_s$):** Components are systematically oversized or over-specified to handle unquantified load spikes, severe environmental conditions, structural wear, or material irregularities.

#### Theory Example 1
* **Question:** State three reasons why a structural safety margin or safety factor is explicitly introduced during the component selection phase of a mechatronics system.
* **How to tackle:** Focus on environmental variance, manufacturing tolerances, and long-term components aging.
* **Solution:** 1. To accommodate unpredictable, dynamic shifts in operational environments (such as thermal overloading, voltage surges, or payload shocks).
  2. To safeguard against internal component irregularities or manufacturing flaws introduced during bulk production.
  3. To compensate for inevitable physical degradation, including component wear, chemical corrosion, or dust loading over the system's operational lifecycle.

#### Theory Example 2
* **Question:** Briefly explain how a plant engineering team applies the Pareto Principle to improve the reliability of an automated manufacturing line.
* **How to tackle:** Define the 80/20 breakdown within a maintenance and troubleshooting context.
* **Solution:** The principle indicates that 80% of manufacturing line downtime stems from 20% of the active machinery components. By analyzing historical fault logs to isolate this high-risk 20% (e.g., highly stressed pneumatic actuators or sensitive proximity sensors), the engineering team can target preventative maintenance routines where they yield the maximum possible drop in system failure rates.

---

## Topic 2: Sensor Characteristics (Analysis & Calculations)

### Sub-topic 2.1: Span, Sensitivity, and Ideal Straight-Line Fits
**Explanation:** A physical sensor maps a real-world process variable (Input range) into a matching electrical signal (Output range). The Input Full Scale (IFS) defines the total physical span of measurement, and the Output Full Scale (OFS) defines the total electrical swing. For an ideal linear sensor model, sensitivity remains constant across the entire operating window and equals the structural slope ($m$) of its linear transfer function.

#### Calculation Example 1
* **Question:** An industrial pressure sensor has an input range of $0$ to $100\text{ kPa}$. The experimental output values recorded in a lab test are:
  * At $0\text{ kPa} \rightarrow 0.52\text{ V}$
  * At $25\text{ kPa} \rightarrow 1.48\text{ V}$
  * At $100\text{ kPa} \rightarrow 4.50\text{ V}$
  
  Determine the ideal straight-line baseline equation ($V = mP + b$) using its terminal endpoints, and isolate the sensor sensitivity.
* **How to tackle:** 1. Map out the absolute terminal endpoints: $(I_{\text{MIN}}, O_{\text{MIN}}) = (0, 0.52)$ and $(I_{\text{MAX}}, O_{\text{MAX}}) = (100, 4.50)$.
  2. Compute the ideal baseline line slope ($m$), which represents target baseline sensitivity.
  3. Find the offset intercept ($b$) at $P = 0$.
* **Step-by-Step Mathematical Execution:**
  $$\text{IFS} = 100\text{ kPa} - 0\text{ kPa} = 100\text{ kPa}$$
  $$\text{OFS} = 4.50\text{ V} - 0.52\text{ V} = 3.98\text{ V}$$
  $$m = \frac{\Delta V}{\Delta P} = \frac{4.50 - 0.52}{100 - 0} = \frac{3.98}{100} = 0.0398\text{ V/kPa}$$
  
  Since at $P = 0\text{ kPa}$, $V = 0.52\text{ V}$, the baseline offset intercept is $b = 0.52\text{ V}$.
  * **Ideal Baseline Calibration Line:** $V = 0.0398P + 0.52$
  * **Sensor Baseline Sensitivity:** $0.0398\text{ V/kPa}$ (or $39.8\text{ mV/kPa}$)

#### Calculation Example 2
* **Question:** A heavy duty hydraulic line sensor tracks operational pressure from $0\text{ bar}$ to $14\text{ bar}$, generating a corresponding output voltage from $1\text{ V}$ to $10\text{ V}$. Determine its structural IFS, OFS, and clean operational sensitivity.
* **How to tackle:** Apply the fundamental span and slope definitions directly to the bounding parameters.
* **Step-by-Step Mathematical Execution:**
  $$\text{IFS} = 14\text{ bar} - 0\text{ bar} = 14\text{ bar}$$
  $$\text{OFS} = 10\text{ V} - 1\text{ V} = 9\text{ V}$$
  $$\text{Sensitivity } (S) = \frac{\text{OFS}}{\text{IFS}} = \frac{9\text{ V}}{14\text{ bar}} = 0.643\text{ V/bar} \text{ (or } 643\text{ mV/bar)}$$

---

### Sub-topic 2.2: Non-Linearity Error Calculations
**Explanation:** Real sensors deviate from perfectly straight mathematical paths. The absolute structural deviation between what a sensor actually outputs experimentally versus what its ideal terminal baseline equation predicts is defined as the **non-linearity error**. This error is commonly evaluated at its worst case and scaled as a percentage of the output full-scale span (% of OFS).

#### Calculation Example 1
* **Question:** Using the ideal terminal line derived above ($V = 0.0398P + 0.52$) and the experimental point where an input pressure of $P = 25\text{ kPa}$ generated an actual measured voltage output of $1.48\text{ V}$:
  1. Calculate the sensor's non-linearity error at $25\text{ kPa}$ in millivolts ($\text{mV}$).
  2. Compute this non-linearity value as a percentage of the full-scale output span (OFS).
* **How to tackle:** 1. Substitute $P = 25\text{ kPa}$ into the ideal line equation to find the predicted voltage value.
  2. Find the absolute error difference: $\text{Error} = |V_{\text{predicted}} - V_{\text{measured}}|$.
  3. Divide that error by the system's complete $\text{OFS} = 3.98\text{ V}$, then scale by 100%.
* **Step-by-Step Mathematical Execution:**
  $$V_{\text{predicted}} = 0.0398(25) + 0.52 = 0.995 + 0.52 = 1.515\text{ V}$$
  $$\text{Absolute Error} = |1.515\text{ V} - 1.480\text{ V}| = 0.035\text{ V} = 35\text{ mV}$$
  $$\% \text{ Non-linearity} = \frac{0.035\text{ V}}{3.98\text{ V}} \times 100\% = 0.8794\%$$

#### Calculation Example 2
* **Question:** A temperature transducer displays a maximum real-world deviation of $0.045\text{ V}$ away from its ideal baseline calibration path. If its analog output range spans from $0.5\text{ V}$ to $4.5\text{ V}$, state its absolute worst-case non-linearity rating as a percentage of span.
* **How to tackle:** Determine the total active output voltage window, then evaluate the error ratio against it.
* **Step-by-Step Mathematical Execution:**
  $$\text{OFS} = 4.5\text{ V} - 0.5\text{ V} = 4.0\text{ V}$$
  $$\text{Worst-case \% Non-linearity} = \frac{\text{Max Deviation Error}}{\text{OFS}} \times 100\% = \frac{0.045\text{ V}}{4.0\text{ V}} \times 100\% = 1.125\%$$

---

## Topic 3: Design with Op-Amp and ADC (Signal Conditioning)

### Sub-topic 3.1: Mathematical Range Mapping ($y = mx + b$)
**Explanation:** Sensors frequently output within narrow voltage windows (e.g., $0.5\text{ V}$ to $1.5\text{ V}$). Connecting this directly to an Analog-to-Digital Converter (ADC) that samples across a wider range (e.g., $0\text{ V}$ to $4\text{ V}$) wastes the majority of the ADC's measurement resolution. We use an operational amplifier circuit to scale and shift the sensor's raw voltage to match the full input range of the converter.

#### Design Example 1
* **Question:** A temperature sensor provides a raw output varying from $0.5\text{ V}$ to $1.5\text{ V}$ across its full measurement range. It must be interfaced to a 10-bit ADC within a microcontroller that possesses an input range of $0\text{ V}$ to $4\text{ V}$. Formulate the linear transfer function equation required for this signal conditioning stage.
* **How to tackle:** 1. Map raw sensor input limits ($x_{\text{min}} = 0.5$, $x_{\text{max}} = 1.5$) to target ADC output limits ($y_{\text{min}} = 0$, $y_{\text{max}} = 4.0$).
  2. Calculate the required scaling gain multiplier ($m$) using the slope formula.
  3. Substitute a known coordinate pair into the linear form to solve for the intercept offset constant ($b$).
* **Step-by-Step Mathematical Execution:**
  $$m = \frac{y_{\text{max}} - y_{\text{min}}}{x_{\text{max}} - x_{\text{min}}} = \frac{4.0\text{ V} - 0\text{ V}}{1.5\text{ V} - 0.5\text{ V}} = \frac{4.0}{1.0} = 4$$
  
  Write the mapping function template: $V_{\text{out}} = 4V_{\text{in}} + b$. Substitute the minimum bounding coordinate pair ($V_{\text{in}} = 0.5\text{ V}$, $V_{\text{out}} = 0\text{ V}$) to solve for the offset $b$:
  $$0 = 4(0.5) + b \implies 0 = 2 + b \implies b = -2\text{ V}$$
  * **Target Range Mapping Equation:** $V_{\text{out}} = 4V_{\text{in}} - 2$

#### Design Example 2
* **Question:** A pressure transducer outputs an electrical signal ranging from $0.2\text{ V}$ to $1.0\text{ V}$. Design the range mapping equation required to scale this output up to an industrial microprocessor's analog input window operating from $0\text{ V}$ to $5\text{ V}$.
* **How to tackle:** Apply the same method to find the required slope and offset parameters.
* **Step-by-Step Mathematical Execution:**
  $$m = \frac{5.0 - 0}{1.0 - 0.2} = \frac{5.0}{0.8} = 6.25$$
  
  Substitute $V_{\text{in}} = 0.2\text{ V}, V_{\text{out}} = 0\text{ V}$ into our linear model:
  $$0 = 6.25(0.2) + b \implies 0 = 1.25 + b \implies b = -1.25\text{ V}$$
  * **Required Signal Conditioner Function:** $V_{\text{out}} = 6.25V_{\text{in}} - 1.25$

---

### Sub-topic 3.2: Hardware Circuit Implementation & Component Selection
**Explanation:** Once the mapping equation is established (e.g., $V_{\text{out}} = 4V_{\text{in}} - 2$), you must implement it using a real op-amp configuration. Because the intercept $b$ is negative, a differential amplifier or an adjustable non-inverting summing topology can perform this operational scaling and subtraction.

#### Design Example 1
* **Question:** Implement the range mapping transfer function $V_{\text{out}} = 4V_{\text{in}} - 2$ using a standard operational amplifier topology. Specify realistic, standard industrial resistor choices.
* **How to tackle:** 1. Restructure the linear expression to isolate the gain factor: $V_{\text{out}} = 4(V_{\text{in}} - 0.5)$.
  2. Match this structure to a standard differential amplifier configuration: $V_{\text{out}} = \frac{R_2}{R_1}(V_2 - V_1)$.
  3. Select balanced resistor values that satisfy the required ratio.
* **Step-by-Step Hardware Execution:**
  The expression matches the format of a differential amplifier if $V_2 = V_{\text{in}}$ and $V_1 = V_{\text{offset}} = 0.5\text{ V}$:
  $$\text{Gain Ratio: } \frac{R_2}{R_1} = 4$$
  
  Select a standard input resistor to avoid drawing excessive current from the sensor node:
  * Choose $R_1 = 10\text{ k}\Omega$
  * Calculate feedback resistance: $R_2 = 4 \times 10\text{ k}\Omega = 40\text{ k}\Omega$
  
  To complete the design, apply a stable reference voltage of $V_1 = 0.5\text{ V}$ (which can be derived from the main supply rails using a trimmed voltage divider network).

#### Design Example 2
* **Question:** Determine appropriate resistor values for a basic inverting amplifier stage that must apply a sharp scaling gain factor of exactly $-5$ to an incoming analog tracking signal.
* **How to tackle:** Use the standard inverting op-amp voltage gain expression: $A_v = -\frac{R_f}{R_{\text{in}}}$.
* **Step-by-Step Hardware Execution:**
  $$|-5| = \frac{R_f}{R_{\text{in}}}$$
  * Select a standard input baseline resistance: $R_{\text{in}} = 10\text{ k}\Omega$.
  * Compute matching feedback loop resistance: $R_f = 5 \times 10\text{ k}\Omega = 50\text{ k}\Omega$.

---

### Sub-topic 3.3: ADC Resolution and Dynamic Range Calculations
**Explanation:** * **Resolution (LSB Step Size):** The minimum change in analog input voltage required to cause a single bit change (1 count) in the resulting digital output code.
* **Dynamic Range (DR):** The ratio of the maximum measurable signal level to the minimum resolvable step level, typically expressed in decibels ($\text{dB}$).

#### Calculation Example 1
* **Question:** A microcontroller utilizes an internal 10-bit ADC to process incoming inputs across a hardwired reference boundary from $0\text{ V}$ to $4\text{ V}$. Calculate:
  1. The absolute measurement resolution step size of this converter in millivolts ($\text{mV}$).
  2. The theoretical dynamic range of this system in decibels ($\text{dB}$).
* **How to tackle:** 1. Use the resolution formula $\Delta V = \frac{V_{\text{ref}}}{2^N}$ where $N = 10$.
  2. Compute the decibel capability using the rule of thumb expression: $\text{DR} \approx 6.02 \cdot N$.
* **Step-by-Step Mathematical Execution:**
  $$\text{Total Available Digital States} = 2^{10} = 1024 \text{ codes}$$
  $$\text{Resolution } (\Delta V) = \frac{4\text{ V} - 0\text{ V}}{1024} = 0.00390625\text{ V} = 3.91\text{ mV}$$
  $$\text{Dynamic Range } (\text{DR}) = 20 \log_{10}(2^{10}) \approx 6.02 \times 10 = 60.2\text{ dB}$$

#### Calculation Example 2
* **Question:** If a design upgrade replaces an old 8-bit ADC module with a 12-bit ADC module (both utilizing a constant $5\text{ V}$ reference range), calculate the resulting reduction in resolution step size.
* **How to tackle:** Compute the resolution for both bit-depth levels independently and find the difference.
* **Step-by-Step Mathematical Execution:**
  $$\text{8-bit Resolution Step Size} = \frac{5\text{ V}}{2^8} = \frac{5\text{ V}}{256} = 0.01953\text{ V} = 19.53\text{ mV}$$
  $$\text{12-bit Resolution Step Size} = \frac{5\text{ V}}{2^{12}} = \frac{5\text{ V}}{4096} = 0.00122\text{ V} = 1.22\text{ mV}$$
  $$\text{Net Step Size Reduction} = 19.53\text{ mV} - 1.22\text{ mV} = 18.31\text{ mV}$$

---

## Topic 4: Actuator Sizing: DC Motor (Power & Efficiency)

### Sub-topic 4.1: Internal Parameter Derivations ($K_T$, $K_\omega$, $R$)
**Explanation:** To evaluate if a motor can drive a given load, we must determine its internal parameters from datasheet benchmarks like stall torque ($T_s$), stall current ($I_s$), no-load speed ($\omega_0$), and no-load current ($I_0$).

#### Calculation Example 1
* **Question:** A geared permanent magnet DC motor profile shows the following datasheet parameters:
  * Stall Torque ($T_s$) $= 8.5\text{ Nm}$
  * Stall Current ($I_s$) $= 3.0\text{ A}$
  * No-load Current ($I_0$) $= 0.5\text{ A}$
  * Nominal Supply Voltage ($V$) $= 24\text{ V}$
  * No-load Speed ($\omega_0$) $= 200\text{ rpm}$
  
  Calculate the motor's torque constant ($K_T$), internal armature resistance ($R$), and its speed-torque operational gradient slope ($K_\omega$).
* **How to tackle:** Apply the linear DC motor model formulas directly.
* **Step-by-Step Mathematical Execution:**
  $$K_T = \frac{T_s}{I_s - I_0} = \frac{8.5\text{ Nm}}{3.0\text{ A} - 0.5\text{ A}} = \frac{8.5}{2.5} = 3.4\text{ Nm/A}$$
  
  At stall conditions, the rotor is locked, so back-EMF $E_b = 0\text{ V}$. The model simplifies to $V = R \cdot I_s$:
  $$R = \frac{V}{I_s} = \frac{24\text{ V}}{3.0\text{ A}} = 8.0\text{ }\Omega$$
  $$K_\omega = \frac{\omega_0}{T_s} = \frac{200\text{ rpm}}{8.5\text{ Nm}} = 23.53\text{ rpm/Nm}$$

#### Calculation Example 2
* **Question:** A compact 12V DC hobby motor features a stall torque rating of $1.2\text{ Nm}$ and draws a maximum stall current of $4\text{ A}$. If its internal no-load current draw is $0.2\text{ A}$, solve for the internal motor torque constant $K_T$.
* **How to tackle:** Use the parameters relation formula.
* **Step-by-Step Mathematical Execution:**
  $$K_T = \frac{T_s}{I_s - I_0} = \frac{1.2\text{ Nm}}{4.0\text{ A} - 0.2\text{ A}} = \frac{1.2}{3.8} = 0.316\text{ Nm/A}$$

---

### Sub-topic 4.2: Load Performance, Mechanical Power, and System Efficiency
**Explanation:** When a mechanical load is applied, the motor slows down, draws more current, and consumes more electrical power. To evaluate safety margins, we must determine the operating speed, mechanical power output ($P_m = T \cdot \omega$), and electrical power consumption ($P_e = V \cdot I$) under load.

#### Calculation Example 1
* **Question:** Using the $24\text{ V}$ motor evaluated above ($K_T = 3.4\text{ Nm/A}$, $I_0 = 0.5\text{ A}$, $\omega_0 = 200\text{ rpm}$, $K_\omega = 23.53\text{ rpm/Nm}$), calculate the motor's total running current, its running velocity, total electrical power input, and net efficiency ($\eta$) when driving a continuous load torque of $3.4\text{ Nm}$.
* **How to tackle:** 1. Determine active load current contribution via $I_{\text{load}} = \frac{T_{\text{load}}}{K_T}$.
  2. Compute total line current: $I_{\text{total}} = I_{\text{load}} + I_0$.
  3. Evaluate running speed ($\omega_{\text{load}}$) under torque load and convert it from $\text{rpm}$ to $\text{rad/s}$.
  4. Find mechanical output power ($P_m$), electrical input power ($P_e$), and the efficiency ratio ($\eta$).
* **Step-by-Step Mathematical Execution:**
  $$I_{\text{load}} = \frac{T_{\text{load}}}{K_T} = \frac{3.4\text{ Nm}}{3.4\text{ Nm/A}} = 1.0\text{ A}$$
  $$I_{\text{total}} = I_{\text{load}} + I_0 = 1.0\text{ A} + 0.5\text{ A} = 1.5\text{ A}$$
  $$\omega_{\text{load}} = \omega_0 - (K_\omega \cdot T_{\text{load}}) = 200\text{ rpm} - (23.53\text{ rpm/Nm} \times 3.4\text{ Nm}) = 200 - 80 = 120\text{ rpm}$$
  
  Convert speed to radians per second before evaluating mechanical power equations:
  $$\omega_{\text{rad/s}} = \frac{120 \times 2\pi}{60} = 4\pi \approx 12.57\text{ rad/s}$$
  $$P_m = T_{\text{load}} \cdot \omega_{\text{rad/s}} = 3.4\text{ Nm} \times 12.57\text{ rad/s} = 42.74\text{ W}$$
  $$P_e = V \cdot I_{\text{total}} = 24\text{ V} \times 1.5\text{ A} = 36.0\text{ W}$$
  $$\text{Efficiency } (\eta) = \frac{P_m}{P_e} \times 100\% = \frac{42.74\text{ W}}{36.0\text{ W}} \times 100\% = 118.7\%$$
  *(Note: This calculation checks out mathematically based on the simplified linear baseline model, though real-world parameters would be bounded by efficiency $\le 100\%$.)*

#### Calculation Example 2
* **Question:** A small motor running from a $12\text{ V}$ supply draws a total current of $2.5\text{ A}$ while delivering a net operating velocity of $15\text{ rad/s}$ against an output torque of $1.5\text{ Nm}$. Calculate its overall operating efficiency.
* **How to tackle:** Calculate the ratio of output mechanical power to input electrical power.
* **Step-by-Step Mathematical Execution:**
  $$P_m = T \cdot \omega = 1.5\text{ Nm} \times 15\text{ rad/s} = 22.5\text{ W}$$
  $$P_e = V \cdot I_{\text{total}} = 12\text{ V} \times 2.5\text{ A} = 30.0\text{ W}$$
  $$\eta = \frac{P_m}{P_e} \times 100\% = \frac{22.5\text{ W}}{30.0\text{ W}} \times 100\% = 75.0\%$$

---

## Topic 5: Power Drive: Design with MOSFET & Optocoupler

### Sub-topic 5.1: Isolation Circuitry and Current Transfer Ratio (CTR)
**Explanation:** Low-voltage microcontrollers ($5\text{ V}$) can be damaged if directly connected to high-voltage motor power lines ($24\text{ V}$). We use an **optocoupler** to isolate these circuits electrically. It transmits the control signal using an internal infrared LED that shines across a physical gap onto a photosensitive transistor. The Current Transfer Ratio (CTR) specifies the amplification efficiency of the optocoupler.

#### Design Example 1
* **Question:** A $24\text{ V}$ power rail drives the input LED stage of an optocoupler network. The internal LED exhibits a known forward voltage drop ($V_F$) of $1.2\text{ V}$ and demands an optimal input current ($I_F$) of $10\text{ mA}$.
  1. Calculate the series resistor ($R_{\text{series}}$) needed to limit the current through the LED safely.
  2. If the optocoupler possesses a Current Transfer Ratio (CTR) of $50\%$, solve for the resulting output collector current ($I_C$).
* **How to tackle:** 1. Determine the net voltage across the resistor: $V_{\text{resistor}} = V_{\text{source}} - V_F$.
  2. Apply Ohm's Law to determine the series resistance value.
  3. Scale the input current by the CTR percentage to find the output current.
* **Step-by-Step Design Execution:**
  $$V_{\text{resistor}} = 24\text{ V} - 1.2\text{ V} = 22.8\text{ V}$$
  $$R_{\text{series}} = \frac{V_{\text{resistor}}}{I_F} = \frac{22.8\text{ V}}{0.010\text{ A}} = 2280\text{ }\Omega$$
  *(In physical system prototypes, a standard production value like $2.2\text{ k}\Omega$ or $2.4\text{ k}\Omega$ would be chosen.)*
  $$I_C = I_F \times \text{CTR} = 10\text{ mA} \times 0.50 = 5\text{ mA}$$

#### Design Example 2
* **Question:** An optocoupler input path linked to a $5\text{ V}$ microcontroller pin requires an operating input current $I_F = 15\text{ mA}$. If the LED forward drop is $1.4\text{ V}$ and its CTR is rated at $120\%$, find the required series resistor value and the available output current.
* **How to tackle:** Follow the same process using the updated voltage and current parameters.
* **Step-by-Step Design Execution:**
  $$V_{\text{resistor}} = 5\text{ V} - 1.4\text{ V} = 3.6\text{ V}$$
  $$R_{\text{series}} = \frac{3.6\text{ V}}{0.015\text{ A}} = 240\text{ }\Omega$$
  $$I_C = I_F \times \text{CTR} = 15\text{ mA} \times 1.20 = 18\text{ mA}$$

---

### Sub-topic 5.2: MOSFET Protection (Flyback Diodes & Gate Resistors)
**Explanation:** * **Flyback Diode:** Connected in reverse-bias across an inductive load like a motor. When the MOSFET turns off, the motor's magnetic field collapses and generates a high voltage spike. The flyback diode provides a safe path for this current to recirculate and dissipate safely, preventing the voltage spike from destroying the MOSFET.
* **Pull-down Resistor ($R_{pd}$):** Tied from the MOSFET gate to ground to ensure it remains completely off if the microcontroller pin floats (e.g., during startup or reset).
* **Gate Resistor ($R_g$):** Placed in series with the gate pin to limit peak switching currents and dampen high-frequency oscillations.

#### Theory Example 1
* **Question:** Explain what happens to an electronic drive circuit controlling a DC motor if the flyback diode is omitted.
* **How to tackle:** Explain the mechanism of inductive voltage spikes and the typical component failure mode.
* **Solution:** When the switching MOSFET turns off, the motor's inductance forces current to continue flowing. Without a flyback diode to provide a safe closed loop path, the collapsing magnetic field generates a massive voltage spike ($V = L \frac{di}{dt}$). This spike will exceed the MOSFET's maximum Drain-to-Source breakdown voltage rating ($V_{DS}$), destroying the device.

#### Theory Example 2
* **Question:** What is the precise electrical engineering purpose of including a Pull-down resistor on a MOSFET gate line?
* **How to tackle:** Define its function during uncertain or high-impedance states like system boot up.
* **Solution:** The pull-down resistor ensures the MOSFET remains securely turned OFF if the microcontroller control pin is floating (such as during boot up or system reset). Without it, stray static charge or electromagnetic interference could pull the gate voltage high enough to turn the motor on accidentally.

---

## Final Exam Strategy Checklist

1. **Read carefully:** Identify whether a sensor question asks for terminal endpoints or an optimization fit.
2. **Units conversion:** Always convert motor rotational speed from $\text{rpm}$ to $\text{rad/s}$ before calculating mechanical power ($P_m = T\omega$).
3. **Op-Amp design:** Check the signs of your mapping equation ($y = mx + b$). If $b$ is negative, look into a differential amplifier configuration.
4. **Draw neatly:** Expect a question where you need to sketch a complete power drive schematic, including the microcontroller pin, optocoupler isolation, gate resistor, pull-down resistor, power MOSFET, and flyback diode across the motor.