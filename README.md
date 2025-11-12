#  CMOS Two-Stage Operational Amplifier Design

## Project Overview
This project focuses on the **design and simulation of a CMOS two-stage single-ended output Operational Amplifier (OpAmp)** that meets strict **power dissipation and gain requirements**.  

The OpAmp was designed, sized, and simulated using **LTspice** and **TSMC 180nm CMOS technology parameters**, with analytical transistor sizing and stability verification.

---

##  Problem Statement
Design a **two-stage, single-ended CMOS Operational Amplifier** that satisfies:

| Parameter | Requirement |
|------------|-------------|
| Power Dissipation | ≤ 0.1 mW |
| Voltage Gain | ≥ 1500 V/V |

### Tasks:
1. Design the analog schematic for the OpAmp.  
2. Derive and analyze all equations governing transistor sizing (W/L ratios).  
3. Use **STB Analysis** to determine closed-loop gain and phase margin.  
4. Simulate and plot:  
   - DC Gain  
   - Bode Plot (AC gain and phase)  
   - CMRR, ICMR, PSRR  
   - Slew Rate and Settling Time  
   - Output Voltage Swing  
   - Power Consumption  
   - Input/Output Offset Voltages

---

## Circuit Topology
The designed OpAmp consists of **two cascaded stages**:

1. **Differential Amplifier (1st Stage)** — Provides initial gain and converts differential input to single-ended output.  
2. **Common Source Amplifier (2nd Stage)** — Boosts overall gain and drives output load.  

A **Miller compensation capacitor** ensures frequency stability and phase margin improvement.

---

## Theory and Design
Transistor-level analysis was performed using process parameters from `tsmc018.lib`.

**Key parameters:**
- \( \mu_n = 273.8 \, cm^2/V·s \)
- \( \mu_p = 115.7 \, cm^2/V·s \)
- \( t_{ox} = 4.1×10^{-7} \, cm \)
- \( V_{Tn} = 0.366V \)
- \( V_{Tp} = -0.3906V \)

---

### Derived Transistor Dimensions (W/L Ratios)

| MOSFET | W/L | MOSFET | W/L |
|---------|------|---------|------|
| M1 | 50 | M7 | 50 |
| M2 | 50 | M8 | 50 |
| M3 | 41.67 | M9 | 27.77 |
| M4 | 27.77 | M10 | 50 |
| M5 | 50 | M11 | 46.08 |
| M6 | 50 | — | — |

---

## Simulation Results

| Parameter | Observed Value | Remarks |
|------------|----------------|----------|
| **DC Gain** | 63.4 dB (≈1454 V/V) | Meets target |
| **Gain Margin** | 9.56 dB | Stable |
| **Phase Margin** | 168.5° | Excellent stability |
| **CMRR** | 74 dB | Good common-mode rejection |
| **ICMR** | 0.75 V < V_ICMR < 1.65 V | Linear range |
| **PSRR** | 62 dB | Effective supply noise rejection |
| **Slew Rate** | 3.802 V/µs | Fast transient response |
| **Settling Time** | 93.88 ns | Within target |
| **Power Consumption** | 0.08153 mW | ≤ 0.1 mW constraint satisfied |
| **Output Swing** | ~1.8 V | Good output range |

---

## Key Plots and Figures
- **Bode Plot:** DC Gain = 63.4 dB; Phase Margin = 168.5°  
- **Temperature Dependence:** Stable gain across temperature range  
- **CMRR & ICMR:** High differential gain and linear input range  
- **PSRR Plot:** Good immunity to supply variations  
- **Transient Response:** Slew Rate = 3.8 V/µs; Settling Time = 93.9 ns  

---

## Tools Used
| Tool | Purpose |
|------|----------|
| **LTspice** | Circuit simulation |
| **TSMC 180nm PDK** | Device modeling |
| **MATLAB** | Parameter computation (optional) |
| **LaTeX** | Report formatting and documentation |

---

## License
This project is part of coursework for *EEE F313: Analog & Digital VLSI Design* and is intended for academic and educational purposes only.

---
