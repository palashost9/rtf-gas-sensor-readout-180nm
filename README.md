# Wide-Range Resistance-to-Frequency (RTF) Readout for Resistive Gas Sensors — TSMC 180 nm

Schematic-level design and verification, in **Cadence Virtuoso / Spectre (ADE L)**, of a clockless, wide-range resistance-to-frequency readout for metal-oxide (MOX) gas sensors, plus its building blocks as stand-alone projects:

| # | Project | What it is | Status |
|---|---------|------------|--------|
| 1 | [Complete RTF chain](#project-1--complete-rtf-readout-chain-front_end_3) | Sensor clamp → regulated push-pull mirrors → integrator → dual comparators → SR latch | Closed loop verified 10 kΩ – 10 MΩ |
| 2 | [R-to-I sensor clamp](#project-2--r-to-i-sensor-clamp-independent-block) | Op-amp + NMOS pass device that holds the sensor at 0.4 V and outputs I = 0.4 V / R | Stable up to 100 MΩ with 20 pF sensor capacitance |
| 3 | [Two-stage OTA, PMOS input](#project-3--two-stage-miller-ota-pmos-input-pair-pmos_op) | Miller-compensated, nulling resistor; low input common mode | Used in clamp, NMOS mirror, low comparator |
| 4 | [Two-stage OTA, NMOS input](#project-4--two-stage-miller-ota-nmos-input-pair-opamp_tt--tsmcop1) | Miller-compensated, nulling resistor; mid/high input common mode | Used in integrator, PMOS mirror, high comparator |

The architecture follows **Cao et al., "A Wide-Range Resistance-To-Frequency Read-Out Circuit for Resistive Gas Sensors," *International Journal of Circuit Theory and Applications*, 2025**. All sizing, testbenches, debugging and results in this repository are my own work.

> **Scope of the results.** Everything here is pre-layout simulation at the typical corner, 27 °C, 1.8 V, with ideal voltage references (no bandgap yet) and ideal bias current sources. Power, PVT corners, Monte Carlo, layout and post-layout extraction are listed under [Roadmap](#roadmap). PDK files, model cards and netlists are not included.

**Author:** Palash Jain — M.Tech, IIT Bhilai · **Supervisor:** Dr. Vivek Raghuwanshi

**Tools:** Cadence Virtuoso, Spectre, ADE L, ViVA · TSMC 180 nm (1.8 V devices, MIM capacitors, poly resistors) · Python for post-processing

---

## Headline results

| Metric | Value (simulated) |
|---|---|
| Transfer function | T = 2·C_INT·ΔV·R / (δ·V_REF) = **60 ns/kΩ** (C_INT 10 pF, ΔV 0.6 V, δ 0.5, V_REF 0.4 V) |
| Verified sensor range | **10 kΩ – 10 MΩ** (3 decades), closed loop |
| Measured slope (40 kΩ → 10 MΩ) | 60.18 ns/kΩ |
| Resistance error, 3-point √R calibration | **≤ 0.20 %** from 40 kΩ to 10 MΩ; −1.73 % at 10 kΩ |
| Resistance error, 2-point linear calibration | ≤ 2.10 % from 40 kΩ to 10 MΩ |
| Sensor-node clamp accuracy | 399.984 – 399.996 mV for 10 kΩ – 10 MΩ (target 400 mV) |
| Clamp phase margin with sensor capacitance | 63° at 10 MΩ ∥ 20 pF; 24° at 100 MΩ ∥ 20 pF |
| Push-pull mirror ratio δ | 0.4980 – 0.5002 (P leg), 0.4999 – 0.5002 (N leg), 20 nA – 25 µA |
| Clock | None — continuous-time comparators and SR latch |

![RTF period and calibrated error versus sensor resistance](images/plots/rtf_period_vs_R.png)

(a) Simulated oscillation period against the ideal 60 ns/kΩ line, 10 kΩ to 10 MΩ. (b) Resistance error read back from the period: raw against the ideal slope, after a 2-point linear calibration (40 kΩ, 10 MΩ), and after a 3-point fit T = aR + b + c√R (40 kΩ, 1 MΩ, 10 MΩ). Data: `data/rtf_period_sweep.csv`.

---

## Architecture

```mermaid
flowchart LR
    RS["R_SENS<br/>(MOX sensor)"] --- RI["R-to-I clamp<br/>V_S = V_REF = 0.4 V"]
    RI -->|"I_S = 0.4 V / R"| PP["Regulated push-pull mirrors<br/>δ = 0.5, TG steering,<br/>dummy node 0.9 V"]
    PP -->|"+δ·I_S / −δ·I_S"| INT["Integrator<br/>C_INT = 10 pF, V_CM = 0.9 V"]
    INT --> CH["COMP_H<br/>V_H = 1.2 V"]
    INT --> CL["COMP_L<br/>V_L = 0.6 V"]
    CH -->|SET| SR["SR latch"]
    CL -->|RESET| SR
    SR -->|"Q → PHI1, PHI2′<br/>Q̄ → PHI1′, PHI2"| PP
    SR --> OUT(["f_out = 1/T"])
```

1. The **R-to-I clamp** forces the sensor node to V_REF = 0.4 V, so the sensor current is I_S = 0.4 V / R.
2. The **push-pull driver** mirrors I_S with ratio δ = 0.5. The PMOS mirror sources +δ·I_S and the NMOS mirror sinks −δ·I_S into the integrator; transmission gates driven by the latch phases pick the active leg, and the idle leg is parked on a dummy node held at V_dummy = 0.9 V (= V_CM) so its output devices never leave saturation.
3. The **integrator** turns the current into a triangular ramp of slope δ·I_S / C_INT around V_CM = 0.9 V.
4. **COMP_H** (1.2 V) and **COMP_L** (0.6 V) set the 0.6 V window and drive the **SR latch**, which swaps the current direction at each threshold.

One full period is two ramps across the window, so

$$T = \frac{2\,C_{INT}\,\Delta V}{\delta\, I_S} = \frac{2\,C_{INT}\,\Delta V}{\delta\, V_{REF}}\,R = 60\ \text{ns/k}\Omega \times R$$

---

## Project 1 — Complete RTF readout chain (`front_end_3`)

![Top-level schematic front_end_3](images/schematics/01_front_end_3_top_level.png)

Top level: sensor resistor `R0 = RSENS` (parametric), V_REF 0.4 V, VDD 1.8 V, V_CM 0.9 V, V_dummy 0.9 V, clamp bias 20 nA, mirror references Iref_P / Iref_N (sourced from VDD), thresholds 1.2 V / 0.6 V, separate 5 µA comparator biases T1 / T2, and an RST pulse (1.8 V → 0 V at 500 ns) that releases the integrator.

### Cells

| Cell | Role | Key design values |
|---|---|---|
| `R_to_I_LP` | Sensor clamp | `PMOS_op_LP` + nmos2v pass device 10 µm / 1 µm (bulk to gnd) |
| `PMOS_op_LP` | Clamp op-amp | `PMOS_op` transistors, Iref 20 nA, Cc 15 pF, Rz 600 kΩ |
| `Push_pull_drvr` | Current steering | `PMOS_Current_mirror` + `NMOS_Mr` + TGs + dummy path |
| `PMOS_Current_mirror` | P mirror, δ = 0.5 | 5 µm / 2 µm unit pch devices, cascodes, `tsmcop1` regulation, 5 µA bias |
| `NMOS_Mr` | N mirror, δ = 0.5 | 5 µm / 2 µm unit nch devices, cascode, `PMOS_op` regulation, 5 µA bias |
| `INT_2` | Integrator | `OPAMP_tt` (Iref 20 µA), C_INT 10 pF, T-switch reset |
| `COMP_H` | High comparator | `OPAMP_tt` without Rz/Cc + 2 inverters, Iref 5 µA, + input = INT_op, − input = 1.2 V |
| `COMP_L` | Low comparator | `PMOS_op` without Rz/Cc/CL + 2 inverters, Iref 5 µA, − input = INT_op, + input = 0.6 V |
| SR latch | Phase generator | SET ← COMP_H, RESET ← COMP_L; Q → PHI1, PHI2′; Q̄ → PHI1′, PHI2 |

### 1a. Push-pull current driver

![Push-pull driver: mirrors, transmission gates, dummy path](images/schematics/04_push_pull_driver.png)

| PMOS mirror (regulated, unit devices) | NMOS mirror (regulated, unit devices) |
|---|---|
| ![PMOS current mirror](images/schematics/05_PMOS_current_mirror_regulated.png) | ![NMOS current mirror](images/schematics/06_NMOS_current_mirror_regulated.png) |

- **Ratio by device count, not by width.** Every mirror device is the same 5 µm / 2 µm unit; the master is 2 units and the output is 1 unit, so δ = 0.5 does not depend on W-ratio edge effects.
- The PMOS mirror makes two copies of I_S: a 2-unit copy that feeds the NMOS mirror as its reference (`del_isen_N_ref`), and a 1-unit copy that is the P output (`del_isen_P`).
- **Regulated cascodes.** An op-amp forces the copy's drain to the master's drain voltage (`tsmcop1` on the PMOS side, `PMOS_op` on the NMOS side) and drives the cascode gates, so V_DS matching holds over the full current range.

![Mirror ratio versus input current for three design states](images/plots/mirror_ratio_vs_current.png)

DC sweep of the stand-alone driver (output held at 0.9 V), P leg and N leg. Data: `data/mirror_ratio_sweep.csv`.

| I_SENS | δ_P original | δ_N original | δ_P unit devices, regulator off | δ_P final | δ_N final |
|---|---|---|---|---|---|
| 20 nA | 0.5345 | 0.5430 | 0.5200 | 0.4997 | 0.5000 |
| 100 nA | 0.5293 | 0.5247 | 0.5143 | 0.5001 | 0.5002 |
| 1 µA | 0.5150 | 0.5038 | 0.5051 | 0.5002 | 0.5002 |
| 10 µA | 0.4994 | 0.4927 | 0.4961 | 0.5001 | 0.5002 |
| 20 µA | 0.4930 | 0.4872 | 0.4906 | 0.4988 | 0.5000 |
| 25 µA | 0.4829 | 0.4778 | 0.4813 | 0.4980 | 0.5000 |

Raw ViVA tables of the final design: [P leg](images/results/10_mirror_P_leg_final_table.png), [N leg](images/results/11_mirror_N_leg_final_table.png). Testbench: [`PUSH_PUll_TB`](images/schematics/17_push_pull_testbench.png).

### 1b. Integrator with T-switch reset (`INT_2`)

| Integrator | T-switch (DC operating point) |
|---|---|
| ![Integrator INT_2](images/schematics/07_integrator_INT_2.png) | ![T-switch DC operating point](images/schematics/08_T_switch_dc_op.png) |

- Inverting integrator on `OPAMP_tt`, C_INT = 10 pF, V_CM = 0.9 V.
- **T-switch reset:** Ma, Mb (nch 2 µm / 0.5 µm, gate RST) in series across C_INT, with Mc (nch 0.5 µm / 0.18 µm, gate RST_b) tying the middle node to V_CM when reset is off. Both outer switches then see almost zero V_DS, which cuts leakage into the capacitor at the 100 nA-level currents of high-R sensors.
- **Op-amp bias sized for the largest current.** At 10 kΩ the integrator receives ±20 µA. With Iref = 10 µA the virtual ground jumped by 350 mV at each switch-over; at 20 µA it stays within ±30 mV (30 µA is also clean).

![Integrator transient](images/results/07_integrator_transient.png)

Stand-alone integrator transient (testbench: [`INT_2` TB](images/schematics/18_integrator_testbench.png)).

### 1c. Continuous-time comparators and SR latch

| COMP_H (NMOS-input core) | COMP_L (PMOS-input core) |
|---|---|
| ![COMP_H](images/schematics/09_COMP_H.png) | ![COMP_L](images/schematics/10_COMP_L.png) |
| ![COMP_H DC transfer](images/results/08_COMP_H_dc_transfer.png) | ![COMP_L DC transfer](images/results/09_COMP_L_dc_transfer.png) |
| Output goes high when INT_op > 1.200 V | Output is high while INT_op < 0.600 V |

![Comparators to SR latch](images/schematics/11_comparators_to_SR_latch.png)

- Each comparator is an open-loop copy of one of the two OTAs (compensation removed) followed by two inverters. The high threshold (1.2 V) uses the NMOS-input core and the low threshold (0.6 V) the PMOS-input core, so each input pair works where its common-mode range is comfortable.
- They replaced an earlier clocked StrongARM design (50 MHz clock): with continuous-time comparators the period is not quantised to clock edges and the chain needs no clock at all.
- Each comparator has **its own 5 µA bias source** (T1, T2). A single shared source split about 10 : 1 between them because their bias diodes differ in size; separating them moved the 40 kΩ period from 2.95 µs to 2.75 µs. Testbench: [comparator TB](images/schematics/19_comparator_testbench.png).

### 1d. Closed-loop results

![Top-level transient](images/results/01_front_end_3_transient.png)

Top-level transient: integrator triangle between the thresholds, SET / RESET pulses from the comparators, and the latch output.

Parametric transient sweep of RSENS; period = 1 / frequency of the latch output V-q in ViVA ([raw table](images/results/02_period_table_final.png)):

| R_SENS | Ideal T (µs) | Simulated T (µs) | Raw error | 2-point cal. | 3-point √R cal. |
|---|---|---|---|---|---|
| 10 kΩ | 0.600 | 0.811 | +35.1 % | −19.4 % | −1.73 % |
| 40 kΩ | 2.400 | 2.733 | +13.9 % | 0 (cal. point) | 0 (cal. point) |
| 56.2 kΩ | 3.372 | 3.749 | +11.2 % | +1.22 % | +0.11 % |
| 100 kΩ | 6.000 | 6.470 | +7.83 % | +2.10 % | +0.20 % |
| 316 kΩ | 18.96 | 19.69 | +3.85 % | +1.83 % | +0.12 % |
| 400 kΩ | 24.00 | 24.80 | +3.33 % | +1.67 % | +0.11 % |
| 1 MΩ | 60.00 | 61.10 | +1.83 % | +0.99 % | 0 (cal. point) |
| 1.78 MΩ | 106.8 | 108.1 | +1.22 % | +0.61 % | −0.05 % |
| 4 MΩ | 240.0 | 241.7 | +0.71 % | +0.28 % | −0.02 % |
| 10 MΩ | 600.0 | 602.1 | +0.35 % | 0 (cal. point) | 0 (cal. point) |

**Why a √R term.** The excess period (T − 60 ns/kΩ·R) grows from 0.21 µs at 10 kΩ to 2.1 µs at 10 MΩ, but much more slowly than R. Each ramp has slope δ·I_S / C_INT ∝ 1/R, and a continuous-time comparator's delay on a ramp input scales roughly with 1/√slope, i.e. with √R; the logic and switch delays add a constant. The 3-point fit gives a = 59.83 ns/kΩ, b = 107.7 ns, c = 1.160 ns/√Ω and brings the error to ≤ 0.20 % from 40 kΩ to 10 MΩ.

**Effect of the mirror fix on the full loop** (same sweep before the regulation op-amp was repaired): period at 10 MΩ 565.4 µs (−5.77 %), worst 2-point error 5.97 %, period at 10 kΩ 1.312 µs. After the fix: 602.1 µs (+0.35 %), 2.10 %, 0.811 µs.

---

## Project 2 — R-to-I sensor clamp (independent block)

**Function:** hold the sensor at exactly V_REF = 0.4 V over many decades of resistance and deliver I_S = 0.4 V / R from the drain of the pass device. The key questions for this block are whether it really keeps 400 mV across the sensor at every resistance, and whether the loop stays stable with the sensor's own capacitance.

| Testbench | Clamp op-amp `PMOS_op_LP` |
|---|---|
| ![R-to-I testbench](images/schematics/02_R_to_I_testbench.png) | ![PMOS_op_LP](images/schematics/03_PMOS_op_LP_clamp_opamp.png) |

**Topology.** `PMOS_op_LP` (− input = sensor node, + input = V_REF) drives the gate of an nmos2v pass device (10 µm / 1 µm); the sensor sits between the source and ground, and the drain is the current output `Iout`. The testbench sweeps RSENS parametrically with Iout held at 1.8 V (it is shown with the original 5 µA bias; the final version runs at 20 nA).

### The stability problem

The clamp is a regulator loop, like an LDO with a load that spans five decades. The sensor node adds a pole at roughly (1 + V_REF/U_T) / (R·C_sens) when the pass device is in weak inversion, so a large R together with the sensor's capacitance pulls that pole down onto the op-amp's own dominant pole. With the original op-amp bias, true phase margin fell from 70° (no sensor capacitance) to as low as 2° across the swept cases, for example 18° at 1 MΩ ∥ 5 pF and about 6° at 10 MΩ ∥ 5 pF.

### The fix: a deliberately slow clamp op-amp

The loop only has to track a sensor whose resistance changes on a seconds-to-minutes timescale, so the clamp can be made very slow and very stable: `PMOS_op_LP` keeps the `PMOS_op` transistors but runs at **Iref = 20 nA** with **Cc = 15 pF** and **Rz = 600 kΩ**. Unity-gain bandwidth drops to about 9 kHz, and the op-amp's dominant pole stays well below the sensor pole across the range. Both components are realisable with the PDK's MIM capacitor and poly resistor; their area has to be confirmed in layout.

Phase margin of `PMOS_op_LP` from Spectre `stb` (iprobe in the loop, C_sens swept):

| R_SENS | C_sens = 0 | 5 pF | 10 pF | 20 pF |
|---|---|---|---|---|
| 10 MΩ | 95° | 85° | 76° | 63° |
| 100 MΩ | 95° | 45° | 33° | 24° |

| Before (`stb` sweep vs C_sens) | After |
|---|---|
| ![stb before fix](images/results/03_R_to_I_stb_before_fix.png) | ![stb after fix](images/results/04_R_to_I_stb_after_fix.png) |

### DC accuracy

| Before fix | After fix |
|---|---|
| ![R-to-I DC sweep before fix](images/results/05_R_to_I_dc_sweep_before_fix.png) | ![R-to-I DC sweep after fix](images/results/06_R_to_I_dc_sweep_after_fix.png) |

With `PMOS_op_LP` the sensor node stays at **399.984 – 399.996 mV** from 10 kΩ to 10 MΩ (at most 16 µV, 0.004 %, below target).

**Note on the phase readout:** the ADE calculator's `phaseMargin` on the `stb` loop gain came out 180° offset in this setup, so the true margin is the reported value + 180°. The `stb` result itself does not depend on the iprobe's orientation.

---

## Project 3 — Two-stage Miller OTA, PMOS input pair (`PMOS_op`)

| Schematic | DC operating point |
|---|---|
| ![PMOS_op schematic](images/schematics/12_PMOS_op_two_stage_pmos_input.png) | ![PMOS_op DC operating point](images/schematics/13_PMOS_op_dc_op.png) |

**Why PMOS input:** the clamp's inputs sit at 0.4 V and COMP_L's threshold at 0.6 V, which is too close to ground for an NMOS pair in 1.8 V 180 nm.

| Device | Type | W / L | Role |
|---|---|---|---|
| M4, M5 | pch | 20 µm / 2 µm | Input pair (In1 = −, In2 = +) |
| M2 | pch | 16 µm / 2 µm | Tail current source |
| M3 | pch | 4 µm / 2 µm | Diode, generates Vbias |
| M0, M1 | nch | 2 µm / 2 µm | Mirror of Iref into M3 |
| M6, M7 | nch | 4 µm / 2 µm | First-stage mirror load |
| M9 | nch | 8 µm / 2 µm | Second-stage common-source driver |
| M8 | pch | 16 µm / 2 µm | Second-stage current-source load |
| R0, C0 | — | 4 kΩ, 2 pF | Nulling resistor + Miller capacitor |
| CL | — | 1 pF | Test load |

**Bias (DC operating point, Iref = 15 µA, unity-gain follower at 0.4 V):** M1/M3 15 µA, tail 59 µA (29.5 µA per input device), second stage 60.2 µA, total supply 149 µA ([testbench](images/schematics/14_PMOS_op_testbench.png)). The current ratios follow the widths: M3 : M2 : M8 = 4 : 16 : 16.

**AC open loop (1 pF load):** about 85 dB DC gain, about 4.7 MHz unity-gain bandwidth.

**Where it is used:** `PMOS_op_LP` (clamp, rebiased to 20 nA with Cc 15 pF and Rz 600 kΩ), regulation amplifier of `NMOS_Mr` (5 µA), and core of `COMP_L` (5 µA, compensation removed).

---

## Project 4 — Two-stage Miller OTA, NMOS input pair (`OPAMP_tt` / `tsmcop1`)

| Schematic | DC operating point |
|---|---|
| ![OPAMP_tt schematic](images/schematics/15_OPAMP_tt_two_stage_nmos_input.png) | ![OPAMP_tt DC operating point](images/schematics/16_OPAMP_tt_dc_op.png) |

**Why NMOS input:** the integrator's virtual ground sits at V_CM = 0.9 V, COMP_H's threshold at 1.2 V and the PMOS mirror's regulated node about one V_SG below VDD, where an NMOS pair has the headroom.

Every device has multiplier m = 10:

| Device | Type | W / L (× 10) | Role |
|---|---|---|---|
| M0, M1 | nch | 8 µm / 1 µm | Input pair (In1 = −, In2 = +) |
| M2, M3 | pch | 6 µm / 2 µm | First-stage mirror load (M2 diode) |
| M5 | nch | 4 µm / 2 µm | Tail current source |
| M8 | nch | 2 µm / 2 µm | Bias diode fed by Iref |
| M4 | pch | 9 µm / 1 µm | Second-stage common-source driver |
| M7 | nch | 6 µm / 2 µm | Second-stage current-source load |
| R0, C0 | — | 3 kΩ, 3 pF | Nulling resistor + Miller capacitor |

**Bias:** M8 : M5 : M7 = 2 : 4 : 6, so Iref = 10 µA gives a 20 µA tail and a 30 µA second stage (sink limit about 31.6 µA). The integrator, which must absorb ±20 µA at 10 kΩ, therefore runs at Iref = 20 µA (see 1b).

**AC characterisation** (gain, UGB, phase margin vs load) for this OTA is still to be added.

**Where it is used:** `INT_2` (Iref 20 µA), regulation amplifier of `PMOS_Current_mirror` as `tsmcop1` (5 µA), core of `COMP_H` (5 µA, compensation removed).

---

## Debugging log (what actually went wrong, and the fix)

| # | Symptom | Root cause | Fix |
|---|---|---|---|
| 1 | Period did not follow R | Open-loop testbench with ideal clocks; no comparator feedback | Closed the loop with comparators + SR latch |
| 2 | Period quantised, clock-dependent | Clocked StrongARM comparators at 50 MHz | Continuous-time comparators (`COMP_H`, `COMP_L`) |
| 3 | Clamp oscillation at high R / sensor capacitance | Sensor-node pole moves down with R·C_sens onto the op-amp pole | `PMOS_op_LP`: 20 nA, Cc 15 pF, Rz 600 kΩ |
| 4 | `stb` loop gain meaningless | Same net label on both sides of the iprobe shorted it | Renamed the nets |
| 5 | Netlist errors in parametric runs | Copied cells not Check & Saved; shared library cell modified | Check & Save; copies in my own library |
| 6 | Integrator would not reset | T-switch Mc gate on RST instead of RST_b; inverter output left unconnected | Rewired to RST_b |
| 7 | Integrator output = input | Testbench output label identical to the input net | Renamed the label |
| 8 | 350 mV virtual-ground jumps at 10 kΩ | Integrator op-amp starved at ±20 µA (Iref 10 µA) | Iref 20 µA (±30 mV) |
| 9 | Wrong period at 40 kΩ (2.95 µs) | Both comparators on one 5 µA source, split ≈ 10 : 1 | Separate sources T1, T2 (2.75 µs) |
| 10 | Every RSENS gave the same period | Sensor resistor hard-coded `r = 40k` | `r = RSENS` |
| 11 | Integrator re-reset mid-sweep | RST pulse period 2 ms | Width 1 s, period 2 s |
| 12 | N-leg current halved in DC test | One phase source still a pulse, PHI2′ stuck high | DC phase sources |
| 13 | δ far from 0.5 after resizing | Unit devices drawn at L = 1 µm instead of 2 µm | L = 2 µm everywhere |
| 14 | δ drifted 0.535 → 0.483 over the range | Regulation op-amp `tsmcop1` dead: reference current sinking instead of sourcing, supply label `vdd` vs `Vdd`, inputs swapped (positive feedback), copy drains labelled as the gate net (diodes) | Fixed all four → δ 0.4980 – 0.5002 |
| 15 | Adaptive comparator bias made mid/high R worse | Bias tracking I_S starved the comparators at high R | Reverted to fixed 5 µA bias |

---

## Comparison with the reference design

| | Cao et al. 2025 (reported) | This work (simulated, pre-layout) |
|---|---|---|
| Sensitivity | 80 ns/kΩ (0.8 V window) | 60 ns/kΩ (0.6 V window) |
| Range | 4 kΩ – 1 GΩ | 10 kΩ – 10 MΩ verified so far |
| Accuracy | 0.1 % | ≤ 0.20 % (3-point cal., 40 kΩ – 10 MΩ) |
| Power | 4 mW | Not yet characterised |
| Area | 0.413 mm² | Layout not done |

---

## Roadmap

- [ ] Power breakdown per block and figure of merit
- [ ] PVT corners (process, −40 °C to 125 °C, ±10 % supply) and Monte Carlo mismatch on δ, thresholds and clamp offset
- [ ] Extend the verified range to the paper's ends (4 kΩ low end; 100 MΩ and 1 GΩ high end: leakage, start-up floor)
- [ ] Replace ideal references: on-chip reference (the PDK has no bandgap cell) and V_CM / threshold generation
- [ ] Replace ideal bias currents with an on-chip bias generator
- [ ] Layout, DRC / LVS, parasitic extraction and post-layout re-verification
- [ ] Tape-out preparation
- [ ] A circuit-level extension of this readout, in progress for a journal submission

---

## Repository structure

```
rtf-gas-sensor-readout-180nm/
├── README.md
├── data/
│   ├── rtf_period_sweep.csv        # period vs RSENS, errors raw / 2-point / 3-point, and the pre-fix sweep
│   └── mirror_ratio_sweep.csv      # δ_P, δ_N vs I_SENS for three design states
└── images/
    ├── plots/                      # figures made from the CSVs
    ├── schematics/                 # Virtuoso schematics and testbenches
    └── results/                    # ADE / ViVA waveforms and tables
```

## How the results were produced

- **Closed-loop period:** transient on `front_end_3`, parametric sweep of `RSENS`; period = `1/frequency(clip(VT("/V-q") …))` in ViVA.
- **Mirror ratio:** DC sweep of `isen` (20 nA – 25 µA, log) on `PUSH_PUll_TB` with the output held at 0.9 V, P leg (`ph = 1.8`) and N leg (`ph = 0`).
- **Clamp stability:** `stb` with an iprobe in the clamp loop, sweeping C_sens at fixed RSENS.
- **Calibration:** 2-point linear fit and 3-point T = aR + b + c√R fit, inverted for R (values in `data/rtf_period_sweep.csv`).

## Skills demonstrated

Two-stage Miller OTA design with nulling resistor (PMOS and NMOS input) · loop-stability analysis with `stb` / iprobe · regulated-cascode current mirrors and unit-device matching · switched integrator with low-leakage T-switch · continuous-time comparators · mixed-signal closed-loop debugging · delay modelling and multi-point calibration · Cadence Virtuoso / Spectre / ADE L / ViVA
