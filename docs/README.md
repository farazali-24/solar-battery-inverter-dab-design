# Solar-Battery Inverter and DAB Converter Design — Documentation

Every model, controller design and simulation result from the project, in the order of the design flow.

Models and plots come from PLECS Standalone; controller designs come from MATLAB SISOTOOL.

---

## 1. Inverter — Average Model and Controller Design

### Current-Loop Design (SISOTOOL)

<img src="inverter-current-loop-sisotool.png" width="500" alt="Current-Loop Design (SISOTOOL)">

Open-loop Bode plot with margins, root locus with closed-loop poles, and closed-loop step response. Crossover 466 Hz, phase margin 65.5°.

### Cascaded Average Model

<img src="inverter-average-model.png" width="500" alt="Cascaded Average Model">

Plant and power measurement, current loop, the DC-link model 2/(sC) and the V_DC² controller, with a PV power disturbance.

### Current Response: 0 to +3 kW

<img src="inverter-current-step-0-to-3kw.png" width="500" alt="Current Response: 0 to +3 kW">

Grid voltage (red) with the current reference and measured current overlaid. Current is in phase with the grid voltage when exporting.

### Current Response: +3 kW to −3 kW

<img src="inverter-current-step-3kw-to-minus-3kw.png" width="500" alt="Current Response: +3 kW to −3 kW">

The current reverses into antiphase with the grid voltage and follows the reference within a few cycles.

### Voltage-Loop Design (SISOTOOL)

<img src="inverter-voltage-loop-sisotool.png" width="500" alt="Voltage-Loop Design (SISOTOOL)">

Open-loop Bode plot, root locus and closed-loop step response of the V_DC² loop. Crossover 15.5 Hz, phase margin 65.5°.

### DC-Link Voltage Regulation

<img src="inverter-average-dc-link-voltage.png" width="500" alt="DC-Link Voltage Regulation">

P_PV steps from 0 to +3 kW at 0.1 s and from +3 kW to −3 kW at 0.6 s. The DC link peaks at about 413.5 V, dips to about 374 V and returns to 400 V in both directions.

---

## 2. Inverter — Switching Model

### Switching Model

<img src="inverter-switching-model.png" width="500" alt="Switching Model">

Full bridge, LR filter and grid, a unipolar PWM modulator with Saturation blocks clamping m between 0 and 1, the current and voltage controllers, and PV current-source emulation.

### DC-Link Voltage: 0 → 1.5 kW → 3 kW

<img src="inverter-switching-dc-link-voltage.png" width="500" alt="DC-Link Voltage: 0 → 1.5 kW → 3 kW">

Power steps at 0.2 s and 0.5 s. The 100 Hz ripple grows to 5.0 V pk-pk at 3 kW, meeting the specification.

### Grid Current: 0 → 1.5 kW → 3 kW

<img src="inverter-switching-grid-current.png" width="500" alt="Grid Current: 0 → 1.5 kW → 3 kW">

Grid voltage (red) with the current reference and measured grid current overlaid, peaking at about 19 A at 3 kW.

### Switching Ripple at Rated Power

<img src="inverter-current-ripple.png" width="500" alt="Switching Ripple at Rated Power">

Measured inductor current (green) and reference (blue) near v_ab ≈ V_DC/2, where ripple is worst. The ripple is 0.18–0.20 A pk-pk at 40 kHz (twice the switching frequency).

### Gate Signals: Leg A

<img src="inverter-gate-signals-leg-a.png" width="500" alt="Gate Signals: Leg A">

Unipolar PWM gate signal at 3 kW, duty ≈ 0.76.

### Gate Signals: Leg B

<img src="inverter-gate-signals-leg-b.png" width="500" alt="Gate Signals: Leg B">

Unipolar PWM gate signal at 3 kW, duty ≈ 0.24.

---

## 3. DAB Converter — Average Model and Controller Design

### Open-Loop Power at γ = π/10

<img src="dab-open-loop-power.png" width="500" alt="Open-Loop Power at γ = π/10">

Power delivered to the DC link reaches 2.92 kW, close to the 2.91 kW calculated after estimated losses.

### Open-Loop Bridge Voltages and Current

<img src="dab-open-loop-waveforms.png" width="500" alt="Open-Loop Bridge Voltages and Current">

Battery-side and DC-link-side fundamental voltages (61 V and 509 V) with an 18° phase lead, and the inductor current in phase with both.

### Battery Power Loop Design (SISOTOOL)

<img src="dab-power-loop-sisotool.png" width="500" alt="Battery Power Loop Design (SISOTOOL)">

Bode plot (phase margin 86.4° at 627 rad/s), root locus and closed-loop step response of the integral controller.

### Closed-Loop Battery Power

<img src="dab-closed-loop-power.png" width="500" alt="Closed-Loop Battery Power">

Reference steps from 0 to +2.5 kW and from +2.5 kW to −2.5 kW, tracked with no overshoot or steady-state error (τ ≈ 1.7 ms).

### Lower SOC Limit: Power

<img src="dab-lower-soc-limit-power.png" width="500" alt="Lower SOC Limit: Power">

Demand (blue), SOC-limited reference (green) and measured power (red). Discharge stops when SOC reaches 0.2 while charging stays allowed.

### Lower SOC Limit: SOC

<img src="dab-lower-soc-limit-soc.png" width="500" alt="Lower SOC Limit: SOC">

Test SOC with a scaled battery energy (1250 J) so the limit is reached within milliseconds.

### Upper SOC Limit: Power

<img src="dab-upper-soc-limit-power.png" width="500" alt="Upper SOC Limit: Power">

Charging stops when SOC reaches 0.9 while discharging stays allowed.

### Upper SOC Limit: SOC

<img src="dab-upper-soc-limit-soc.png" width="500" alt="Upper SOC Limit: SOC">

SOC is held at the 0.9 limit, with a minor overshoot to 0.903 from the power-loop decay.

---

## 4. DAB Converter — Switching Model

### Switching Model

<img src="dab-switching-model.png" width="500" alt="Switching Model">

Power stage with two IGBT full bridges and a 48 V battery, the γ-driven gate-signal generator, and battery power measurement, SOC/power limits and the integral power controller.

### ±3 kW Steps with a 1 µs Step Size

<img src="dab-switching-power-1us-step.png" width="500" alt="±3 kW Steps with a 1 µs Step Size">

Reference (red) and measured power (blue). Phase-shift quantisation (0.031 rad per step) causes limit cycling of about ±300–450 W.

### ±3 kW Steps with a 0.2 µs Step Size

<img src="dab-switching-power-0-2us-step.png" width="500" alt="±3 kW Steps with a 0.2 µs Step Size">

Finer phase-shift resolution reduces the ripple to about ±60 W, with the ±3 kW steps settling in 6–7 ms.

### Battery-Side Inductor Current at +3 kW

<img src="dab-inductor-current.png" width="500" alt="Battery-Side Inductor Current at +3 kW">

Two switching periods. The edge duration of about 9 µs per 200 µs period corresponds to γ ≈ 0.28 rad.

---

## 5. Full-System Model

### Power Stage

<img src="full-system-power-stage.png" width="500" alt="Power Stage">

PV array and LLC MPPT converter, DC link (existing capacitors plus the added 3.57 mF), inverter with grid and house load, and DAB with battery.

### Control Layer

<img src="full-system-control-layer.png" width="500" alt="Control Layer">

Inverter V_DC² and current loops with PWM modulator, energy-management demand with SOC and power limits, DAB battery-power loop, and measurement scopes.

### DAB Subsystem

<img src="full-system-dab-subsystem.png" width="500" alt="DAB Subsystem">

DC-link-side bridge, 400 : 48 transformer, battery-side inductor and resistor, battery-side bridge and γ-driven gate generator.

### Inverter Subsystem

<img src="full-system-inverter-subsystem.png" width="500" alt="Inverter Subsystem">

Full bridge driven by complementary PWM on legs A and B, with the 12.5 mH, 44.1 mΩ filter and measurements.

---

## 6. Full-System Results — Full Sun with Rising Load (0 to 5 s)

### DC-Link Voltage

<img src="full-system-0-5s-dc-link-voltage.png" width="500" alt="DC-Link Voltage">

The 100 Hz ripple grows to 5 V pk-pk at 3 kW export. The DC link settles at 400 V after start-up and recovers within 0.1–0.15 s after each load step.

### Battery Power

<img src="full-system-0-5s-battery-power.png" width="500" alt="Battery Power">

Negative means charging. The ±300–450 W band comes from phase-shift quantisation at the 1 µs step.

---

## 7. Full-System Results — 16 s Irradiance and Load Profile

### DC-Link Voltage

<img src="full-system-16s-dc-link-voltage.png" width="500" alt="DC-Link Voltage">

The DC link averages 400 V throughout, with 1–4 V excursions at load steps.

### Battery Power

<img src="full-system-16s-battery-power.png" width="500" alt="Battery Power">

Positive means discharging. Battery power follows the load − PV balance across all irradiance levels.

### Power Balance

<img src="full-system-16s-power-flow.png" width="500" alt="Power Balance">

PV power (green), house load (red), battery power (blue, positive = discharge) and grid power (yellow, positive = export).

### Battery Current, Voltage and SOC

<img src="full-system-16s-battery-state.png" width="500" alt="Battery Current, Voltage and SOC">

Battery current, terminal voltage and SOC over the full profile.

### DAB Phase Shift

<img src="full-system-16s-dab-phase-shift.png" width="500" alt="DAB Phase Shift">

γ reaches its π/10 clamp at rated discharge (14 to 15 s).

### PV Power Step at 6 s

<img src="full-system-pv-power-step.png" width="500" alt="PV Power Step at 6 s">

The drop from about 2.96 kW to 1.43 kW takes about 100 ms rather than happening instantly.

### Inverter Power Reference

<img src="full-system-inverter-power-reference.png" width="500" alt="Inverter Power Reference">

Output of the V_DC² controller. It follows the 0.5, 1, 2 and 3 kW load bands with 100 Hz ripple and peaks near the 3.5 kW limit after load steps.

---

## 8. Full-System Results — Upper SOC Limit (SOC starts at 0.895)

### DC-Link Voltage

<img src="full-system-upper-soc-dc-link-voltage.png" width="500" alt="DC-Link Voltage">

A spike at the SOC cut-off (≈ 2.2 s) and a dip at the irradiance step (6 s), both recovering quickly.

### Battery Power

<img src="full-system-upper-soc-battery-power.png" width="500" alt="Battery Power">

Charging stops at about 2.17 s when SOC reaches 0.9.

### Power Balance

<img src="full-system-upper-soc-power-flow.png" width="500" alt="Power Balance">

After the cut-off at 2.17 s, the grid exports the whole PV surplus.

### Battery Current, Voltage and SOC

<img src="full-system-upper-soc-battery-state.png" width="500" alt="Battery Current, Voltage and SOC">

SOC is held at 0.900 after 2.17 s.

---

## 9. Full-System Results — Lower SOC Limit

### Power Balance

<img src="full-system-lower-soc-power-flow.png" width="500" alt="Power Balance">

Once the battery stops discharging, the grid imports about 3 kW to cover the shortfall.

### Battery Current, Voltage and SOC

<img src="full-system-lower-soc-battery-state.png" width="500" alt="Battery Current, Voltage and SOC">

Discharge stops when SOC reaches 0.2.

### DC-Link Voltage at Cut-Off

<img src="full-system-lower-soc-dc-link-voltage.png" width="500" alt="DC-Link Voltage at Cut-Off">

A short dip at the cut-off, followed by recovery to 400 V.

---

[← Back to main README](../README.md)
