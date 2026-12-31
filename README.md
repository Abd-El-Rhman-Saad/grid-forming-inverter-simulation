# ⚡ Grid-Forming Inverter: Droop Control and Power Management

<p align="left">
  <img src="https://img.shields.io/badge/MATLAB-Simulink_R2024b-0076A8?style=for-the-badge&logo=mathworks&logoColor=white" alt="MATLAB/Simulink" />
  <img src="https://img.shields.io/badge/Simscape-Specialized_Power_Systems-blue?style=for-the-badge" alt="Simscape Electrical" />
  <img src="https://img.shields.io/badge/Control-Droop_%26_dq0_Multi--Loop-success?style=for-the-badge" alt="Control Systems" />
  <img src="https://img.shields.io/badge/Domain-Grid--Forming_Inverters-critical?style=for-the-badge" alt="Power Electronics" />
  <img src="https://img.shields.io/badge/License-MIT-green?style=for-the-badge" alt="MIT License" />
  <img src="https://img.shields.io/badge/Alexandria_University-Faculty_of_Engineering-003366?style=for-the-badge" alt="Institution" />
</p>

**Evidence level:** Simulation Results (grid-connected). Islanded grid-forming operation: Design Intent, not simulated.

> **Project Engineer:** Abd El-Rhman Muhammad Saad  
> **Academic Institution:** Faculty of Engineering, Alexandria University — Department of Electrical Engineering  
> **Attribution:** Course Project — Electrical Engineering Department, Alexandria University  
> **Course:** Microgrid Control Systems  
> **Core Focus:** Grid-Forming VSI · P-ω / Q-V Droop Control · dq0 Cascaded Multi-Loop · LCL Harmonic Filtering  
> **Documentation & Model:** [Technical Report (PDF)](Docs/grid-forming-inverter-control.pdf) | [Simulink Model](Simulation/Grid_Forming.slx)

---

## Key Simulation Results

| Metric (`Simulation Results`) | Value | Scope / Basis |
| :--- | :---: | :--- |
| **Active Power Setpoint ($P^{\ast}$)** | **20.0 kW** | `Constant = 20000` in `.slx` XML; settles at `~20 kW` in `Scope 1` |
| **Transient Peak / Overshoot** | **~21.5 kW (~7.5%)** | Supplied `Scope 1` (`t ≈ 0.5 s`), settling around `t ≈ 1 s` |
| **Nominal Grid Voltage / Freq.** | **400 V (LL RMS) / 50 Hz** | Stiff three-phase source with `0.8929 Ω + 16.58 mH` impedance |
| **DC-Link Voltage ($V_{\text{DC}}$)** | **800 V** | Ideal DC source (`V* = 326.7 V` peak phase reference) |
| **Waveform Quality (LCL)** | **Qualitative sinusoidal** | Visual scope observation (`Scope 4`); no numeric THD reported |

---

## 📌 Executive Summary

This repository contains the analytical design, mathematical modeling, control synthesis, and MATLAB/Simulink discrete-network model ($T_s = 5\ \mu\text{s}$) of a **Single-Unit Three-Phase Grid-Forming Voltage Source Inverter (GFM-VSI)** interfaced with a stiff **400 V / 50 Hz** three-phase source through an **LCL** filter and series line impedance.

Unlike conventional **Grid-Following (GFL)** inverters that inject current synchronized to an existing grid voltage via a Phase-Locked Loop (PLL), a **Grid-Forming (GFM)** inverter regulates its internal voltage magnitude ($V$) and angular frequency ($\omega$) via $P\text{-}\omega$ and $Q\text{-}V$ droop loops followed by cascaded $dq0$ voltage and current controllers. In the supplied simulation scopes, active power tracks the **20 kW** setpoint in steady state (`t ≈ 1 s`) with a transient peak of approximately **21.5 kW** (~7.5% overshoot at `t ≈ 0.5 s`).

*(Sources: `Docs/grid-forming-inverter-control.pdf` and static XML inspection of `Simulation/Grid_Forming.slx`)*

<p align="center">
  <img src="images/System_00_Root_Grid_Forming_Full_Overview.png" width="95%" alt="Overall Architecture of the Grid-Forming Inverter System" />
</p>

---

## ⚙️ Key Specifications & Parameters

| Parameter | Symbol | Value | Source |
| :--- | :---: | :---: | :--- |
| Nominal AC Source Voltage | $V_{\text{LL}}$ | **400 V (RMS)** | Report Table 1; `.slx` XML |
| Peak Phase Voltage Reference | $V^{\ast}$ | **326.7 V** | Report Table 1; `.slx` XML (`Constant5`) |
| Nominal Frequency | $f^*$ | **50 Hz** | Report Table 1; `Three-Phase Source` |
| Nominal Angular Frequency | $\omega^*$ | **100π rad/s** | Report Table 1; `.slx` XML (`Constant1`) |
| DC-Link Voltage | $V_{\text{DC}}$ | **800 V** | Report Table 1; `DC Voltage Source` |
| Active Power Setpoint | $P^{\ast}$ | **20 kW** | Report Table 1; `.slx` XML (`Constant = 20000`) |
| Frequency Droop Coefficient | $m_p$ | **5 × 10⁻⁵ rad/(s·W)** | Report Table 1; `.slx` XML (`Gain2`) |
| Voltage Droop Coefficient | $n_q$ | **5 × 10⁻⁶ V/VAR** | Report Table 1; `.slx` XML (`Gain3`) |
| LPF Cutoff Transfer Function | $G_{\text{LPF}}(s)$ | **30 / (s + 30)** | Report §2.1; `.slx` XML |
| Outer Voltage PI Gains | $K_{p,v},\ K_{i,v}$ | **0.5, 50** | `.slx` XML (`PID Controller`) |
| Inner Current PI Gains | $K_{p,i},\ K_{i,i}$ | **100, 20,000** | Report §2.2.1; `.slx` XML (`PID1` limit ±326, `PID2` unlimited) |
| Decoupling / Feedforward Gains | $\omega L_{\text{dec}}$ | **2π·50·10⁻³** (`1 mH`), cap. `220 µF`, gain `0.6` | `.slx` XML (`Gain4`–`Gain9`) |
| LCL Inverter-Side Inductance | $L_1$ | **3 mH** | Report Table 1; `.slx` XML (`3000e-6`) |
| LCL Filter Capacitance | $C_f$ | **220 µF** | Report Table 1; `.slx` XML (`220e-6`) |
| LCL Grid-Side Branch | $R_g + L_g$ | **0.2 Ω + 1 mH** | Report Table 1; `.slx` XML (`0.2`, `1000e-6`) |
| Switching (Carrier) Frequency | $f_{\text{sw}}$ | **~5 kHz** (`Fc = 5005 Hz` in `.slx`) | Report Table 1; `PWM Generator` |
| Solver & Sample Time | $T_s$ | **powergui Discrete `Ts = 5 µs`; Simulink `ode23s`** | `.slx` XML (`configSet0.xml`, `powergui`) |
| Source Impedance | $R_s + j\omega L_s$ | **0.8929 Ω + 16.58 mH** | Report §1; `Three-Phase Source` |

---

## 🧠 Control Strategy & Mathematical Derivations

```text
  Measured (v_abc, i_abc)
           │
           ▼
  ┌─────────────────┐       ┌──────────────────────┐   P, Q    ┌─────────────────────────┐   ω, V_ref
  │ abc → dq0 Trans │──────►│  Power Calculation   │──────────►│      Droop Control      │────────┐
  └─────────────────┘       │ Instantaneous P & Q  │           │   P-ω and Q-V Laws      │        │
                            └──────────────────────┘           └─────────────────────────┘        │
                                                                                                  ▼
  Final SPWM Pulses         ┌──────────────────────┐   u_dq*   ┌─────────────────────────┐  i_dq* ┌────────────────┐
  ◄─────────────────────────│ dq0 → abc & Carrier  │◄──────────│   Inner Current Loop    │◄───────│  Outer Voltage │
                            │  ~5 kHz (Fc=5005 Hz) │           │  Decoupled PI (Kp=100)  │        │  Loop (Kp=0.5) │
                            └──────────────────────┘           └─────────────────────────┘        └────────────────┘
```

### 1. Instantaneous Power Calculation & Low-Pass Filtering

$$P = \frac{3}{2}(v_d i_d + v_q i_q), \quad Q = \frac{3}{2}(v_q i_d - v_d i_q), \qquad G_{\text{LPF}}(s) = \frac{30}{s + 30}$$

<p align="center">
  <img src="images/System_02_L1_Power_Droop_Control.png" width="90%" alt="Power Calculation and Droop Control Subsystem" />
</p>

### 2. Droop Control Laws ($P\text{-}\omega$ and $Q\text{-}V$) & Cascaded $dq0$ Loops

$$\omega = \omega^{\ast} - m_p\ (P - P^{\ast}), \qquad \theta = \int \omega\  dt, \qquad V_{\text{ref}} = V^{\ast} - n_q\ Q \quad (V^{\ast} = 326.7\ \text{V})$$

<p align="center">
  <img src="images/System_01_L1_Inner_Control_Loops.png" width="90%" alt="Cascaded dq0 Inner Control Loops with Decoupling" />
</p>

The outer voltage PI (`Kp,v = 0.5, Ki,v = 50`) tracks $V_{\text{ref}}$ on the $d$-axis ($v_q^{\ast} = 0$) and generates $i_d^{\ast}, i_q^{\ast}$. The inner current PI controllers (`Kp,i = 100, Ki,i = 20,000`) incorporate feedforward decoupling terms (`2π·50·1000e-6` in `Gain8/9`, corresponding to `1 mH` in the model) and capacitor-current compensation (`220 µF` in `Gain5/6`). Decoupled commands are transformed back to $abc$ via $\theta$ and compared against a **5005 Hz** (~5 kHz) triangular carrier.

<p align="center">
  <img src="images/System_03_L1_Signal_Transformation.png" width="85%" alt="Signal Coordinate Transformation Subsystem" />
</p>

---

## 📊 Simulation Results

> [!IMPORTANT]
> All values are Simulation Results from Simulink R2024b; no hardware measurements.

### 1. Active Power Tracking — Mean & Instantaneous Response

In the supplied `Scope 1` (`images/Scope_1_Mean.png`), mean active power rises to a transient peak of **~21.5 kW** (~7.5% overshoot) near `t ≈ 0.5 s` and tracks the **20.0 kW** setpoint closely in steady state (`t ≈ 1 s`), with no steady-state offset visible in the supplied scope.

<p align="center">
  <img src="images/Scope_1_Mean.png" width="48%" alt="Mean Active Power Tracking — Scope 1" />
  &nbsp;&nbsp;
  <img src="images/Scope_2_Power_3ph_Instantaneous.png" width="48%" alt="Instantaneous Three-Phase Power Response — Scope 2" />
</p>

### 2. Output Voltage, Current & SPWM Waveforms

Under the third-order LCL filter ($L_1 = 3\ \text{mH}$, $C_f = 220\ \mu\text{F}$, $L_g = 1\ \text{mH}$), switching harmonics around `~5 kHz` are attenuated in the supplied scope waveforms (`Scope 4`), and `Scope 3` illustrates linear PWM modulation without overmodulation saturation. **No numeric THD figure was reported in the simulation.**

<p align="center">
  <img src="images/Scope_4_Three_Phase_V_I_Measurement1_Zoomed.png" width="48%" alt="Three-Phase V & I Zoomed — Scope 4" />
  &nbsp;&nbsp;
  <img src="images/Scope_3_Rref_Duty_Ratio_Zoomed.png" width="48%" alt="SPWM Duty-Ratio — Scope 3" />
</p>

---

## ⚠️ Scope & Limitations

- **Single-unit grid-connected scenario only:** The simulation connects one inverter to a stiff **400 V / 50 Hz** three-phase source (`BusType = swing`) through a fixed series impedance (`0.8929 Ω + 16.58 mH`). **No islanded operation, multi-inverter parallel power sharing, or load-step response was simulated.**
- **Power setpoint vs. swing-source load flow:** The inverter active-power setpoint is **$P^{\ast} = 20\ \text{kW}$**. The model also contains `Pref = 10e3` in the `Three-Phase Source` load-flow configuration (`BusType = swing`), likely a load-flow initial guess that should be confirmed in a future MATLAB run.
- **Model configuration notes (`powergui` / `PWM`):** While the AC source and `Mean` block operate at `50 Hz`, `powergui` (`frequency = 60`, `fundamental = 60`, `Frange = [0:2:500]`) and the `PWM Generator` block (`Freq = 60`, `Fc = 5005 Hz`) retain `60 Hz` / `5005 Hz` settings. Leftover 60 Hz block settings; their effect on the results has not been checked by a rerun. `powergui` discretizes the electrical network at `Ts = 5 µs` while the Simulink solver is `ode23s`.
- **LCL filter capacitance sizing note (`220 µF`):** If connected in wye at `50 Hz` (`400 V LL RMS`), $C_f = 220\ \mu\text{F}$ draws approximately **11 kvar** (`Calculated`, ~55% of the `20 kW` setpoint vs. the typical ~5% guideline) — flagged for review/justification in a future revision.
- **No harmonic spectrum / THD measurement:** No FFT or THD metric appears in the report; LCL filtering is shown qualitatively via scope waveforms only.
- **Simulation-only — no hardware prototype:** Idealized switches (`Ron = 1e-3`, zero forward voltage drops) are used, and no physical hardware or oscilloscope measurements exist.

---

## 📂 Repository Structure & How to Run

```text
grid-forming-inverter-simulation/
├── Docs/
│   ├── grid-forming-inverter-control.pdf       # 9-page technical report
│   └── LaTeX_Source/
│       ├── grid-forming-inverter-control.tex
│       └── Images/                             # Vector & scope assets for report
├── Simulation/
│   └── Grid_Forming.slx                        # Simulink model (R2024b)
├── images/                                     # 8 PNG exports used in README
├── LICENSE                                     # MIT License
├── .gitignore                                  # MATLAB, Simulink & LaTeX ignore rules
└── README.md
```

### How to Run

1. **MATLAB / Simulink (R2024b, Simscape Electrical — Specialized Power Systems):**
```matlab
open('Simulation/Grid_Forming.slx')
sim('Grid_Forming')
```

2. **Rebuild Technical Report PDF** (3 passes from `Docs/LaTeX_Source/`):
```bash
cd Docs/LaTeX_Source
pdflatex -interaction=nonstopmode -output-directory=.. grid-forming-inverter-control.tex
pdflatex -interaction=nonstopmode -output-directory=.. grid-forming-inverter-control.tex
pdflatex -interaction=nonstopmode -output-directory=.. grid-forming-inverter-control.tex
```

---

## 👤 Author & Contact

**Abd El-Rhman Muhammad Saad**  
*Faculty of Engineering, Alexandria University — Department of Electrical Engineering*  
*Specialization: Power Electronics, Microgrids & Autonomous Inverter Control*

<p align="left">
  <a href="https://linkedin.com/in/Abd-El-Rhman-Saad">
    <img src="https://img.shields.io/badge/LinkedIn-Abd_El--Rhman_Saad-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/>
  </a>
  <a href="https://github.com/Abd-El-Rhman-Saad">
    <img src="https://img.shields.io/badge/GitHub-Abd--El--Rhman--Saad-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub"/>
  </a>
  <a href="mailto:abdelrhmanmsaad22@gmail.com">
    <img src="https://img.shields.io/badge/Email-abdelrhmanmsaad22%40gmail.com-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/>
  </a>
</p>
