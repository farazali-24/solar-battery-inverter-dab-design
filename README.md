
# Solar-Battery Inverter and DAB Converter Design

Design and control of the power electronics for a 3 kW residential solar-battery system. The system has two parts: a **single-phase grid-connected inverter** that links a 400 V DC bus to the 230 V, 50 Hz grid, and a **dual active bridge (DAB) converter** that links the same bus to a 48 V battery. Both converters were sized from first principles, given cascaded controllers tuned in SISOTOOL, and verified in PLECS in three stages: average models, switching models, then a full-system model with PV, battery, house load and grid.

Simulated in **PLECS Standalone**; controllers designed with **MATLAB SISOTOOL**.

---

## Demo / Images

### Full-System Model

<img src="docs/full-system-power-stage.png" width="500" alt="Full-system PLECS model with PV array, LLC MPPT stage, DC link, inverter, grid, house load, DAB and battery">

### Full-System Power Flow Over a 16 s Profile

<img src="docs/full-system-16s-power-flow.png" width="500" alt="PV power, house load, battery power and grid power over a 16 second irradiance and load profile">

### Inverter Current-Loop Design

<img src="docs/inverter-current-loop-sisotool.png" width="500" alt="SISOTOOL Bode plot, root locus and step response for the inverter current controller">

### DAB Battery Power Control (Switching Model)

<img src="docs/dab-switching-power-0-2us-step.png" width="500" alt="DAB switching model tracking plus and minus 3 kW battery power steps">

All 44 models, controller designs and simulation results are in the [documentation folder](docs/README.md).

---

## Design Specification

| Parameter | Value |
|---|---|
| DC link | 400 V nominal |
| Grid | 230 V rms, 50 Hz, single-phase |
| Inverter rating | ±3 kW (bidirectional), 20 kHz unipolar PWM |
| Inverter current ripple | 0.2 A pk-pk |
| DC-link voltage ripple | 5 V |
| Inverter filter loss | 0.25% of rated power |
| Battery | 48 V nominal |
| DAB rating | ±3 kW, 5 kHz, 50% duty, phase-shift control |
| DAB inductor loss | 1.5% of rated power |
| Battery SOC limits | Stop discharging at 0.2, stop charging at 0.9 |
| Control bandwidth | Below 1 kHz |

---

## How It Works

### 1. Inverter Passive Components

The worst-case ripple for three-level PWM occurs when the bridge voltage is V_DC/2:

```text
L      = Ts·V_DC / (8·ΔI)          = 400 / (8 × 20 000 × 0.2)        = 12.5 mH
R      = P_loss / I_rms²           = 7.5 / 13.04²                     = 44.1 mΩ
C_DC   = V̂·Î / (4·ω·V_DC·ΔV)      = 2 × 3000 / (4 × 2π50 × 400 × 2.5) = 4.77 mF
V̂_INV = √(325.3² + (ωL·Î)²)      ≈ 333 V  →  modulation index ≈ 0.83
```

The DC-link capacitor buffers the 100 Hz power pulsation of a single-phase inverter. 1.20 mF was already on the bus, so 3.57 mF was added.

### 2. Inverter Current Controller (Inner Loop)

The filter plant is first order, G(s) = 1/(Ls + R). A PI controller is tuned by pole placement, with ζ = 0.707 and ωn = 2π·300 rad/s:

```text
K_P = 2ζωn·L − R = 33.3 V/A
K_I = ωn²·L      = 4.44 × 10⁴ V/(A·s)
```

The current reference is i* = (2P*/V̂²)·v_g, so the current is in phase with the grid voltage when exporting and in antiphase when importing.

### 3. DC-Link Voltage Controller (Outer Loop)

The capacitor energy gives a linear plant in V_DC²:

```text
V_DC²(s) = 2/(sC) · (P_PV − P_AC)
K_P,v = ζωn·C   = 0.212 W/V²
K_I,v = ωn²C/2  = 9.43 W/(V²·s)      (ζ = 0.707, ωn = 2π·10 rad/s)
```

Its output becomes the power reference for the current loop. Because it's much slower than the current loop, the two loops can be designed independently, and the slow loop also rejects most of the 100 Hz ripple.

### 4. DAB Converter

| Parameter | Value | Basis |
|---|---|---|
| Turns ratio | 400 : 48 (8.33) | Matches bridge voltages, minimising circulating current |
| Rated phase shift | π/10 (18°) | Keeps P–γ approximately linear |
| Inductance (DC-link side) | 432 µH | ωL = 8V_DC²(π/10) / (π²·P_max) = 13.6 Ω |
| Series resistance | 0.65 Ω | 1.5% loss at 8.3 A rms |
| Battery-side values | 6.2 µH, 9.3 mΩ | Referred across the transformer (÷ n²) |

Power flow follows P = (8V_DC²/π²ωL)·sin γ. For small γ the plant is a static gain, K_γ = 9549 W/rad, followed by a one-switching-period moving average. A pure integral controller gives zero steady-state error with a 100 Hz crossover:

```text
K_i = 2π·f_c / K_γ = 2π × 100 / 9549 = 0.0658 rad/(W·s)
```

The integrator is clamped to ±π/10 for anti-windup.

### 5. Energy Management and SOC Limits

The battery covers the gap between house load and PV, and the grid supplies or absorbs whatever is left:

```text
P_dem = P_house − P_PV          (averaged over one 20 ms grid cycle)
P_ref = P_dem · [1 − (SOC ≤ 0.2)(P_dem > 0) − (SOC ≥ 0.9)(P_dem < 0)]
```

The SOC limiter only blocks power in the direction that would exceed the limit, so the battery can always recover. P_ref is also clamped to ±3 kW.

---

## Design Flow

### 1. Passive Component Sizing

I sized the inverter filter, DC-link capacitor and DAB inductor from the ripple, loss and power specifications.

### 2. Average Models and Controller Design

I tuned each controller on an average model in SISOTOOL, then checked it with power steps from 0 to +3 kW and from +3 kW to −3 kW.

### 3. Switching Models

I rebuilt both converters with real switching bridges, a unipolar PWM modulator for the inverter and a phase-shift gate generator for the DAB, to confirm ripple, gate timing and power tracking.

### 4. Full-System Integration

I connected both converters to the PV array with its LLC MPPT converter, the battery, the house load and the grid, then ran a 16 s irradiance and load profile plus tests at the upper and lower SOC limits.

---

## Control Loop Summary

| Loop | Design Target | Achieved | Purpose |
|---|---|---|---|
| Inverter current PI | 300 Hz, ζ = 0.707 | Crossover 466 Hz, PM 65.5°, BW 617 Hz | Current tracking |
| DAB battery-power I-controller | 100 Hz crossover | Crossover 100 Hz, PM 86.4°, τ ≈ 1.7 ms | Battery power control |
| Energy-management filter | One grid cycle | BW 22 Hz, nulls at 50 Hz and 100 Hz | Ripple rejection |
| Inverter V_DC² PI | 10 Hz, ζ = 0.707 | Crossover 15.5 Hz, PM 65.5°, BW 21 Hz | DC-link regulation |

Every loop is below 1 kHz, and each is well separated from the next, so no gains needed retuning when the full system was assembled.

---

## Simulation Results

### Specification Compliance

| Specification | Required | Result | Status |
|---|---|---|---|
| Inverter power | ±3 kW | ±3.08 kW (average), 3 kW (full system) | ✅ |
| Current ripple | 0.2 A pk-pk | 0.18–0.20 A pk-pk | ✅ |
| DC-link ripple | 5 V | 5.0 V pk-pk (switching and full system) | ✅ |
| DAB power | 3 kW | 3 kW in switching model (γ ≈ 0.28 rad) | ⚠️ Partial (at γ clamp in full system) |
| Inverter and DAB losses | 0.25% / 1.5% | Met by design | Design only |
| Loop bandwidths | < 1 kHz | 466 / 100 / 15.5 Hz crossovers | ✅ |
| Upper SOC limit | Stop charging at 0.9 | Holds 0.900 from 2.17 s | ✅ |
| Lower SOC limit | Stop discharging at 0.2 | Holds 0.200 from ≈ 1.48 s | ✅ |
| Grid covers shortfall | Grid takes the rest | Exports surplus / imports ≈ 3 kW when battery is limited | ✅ |

### Full-System Behaviour

- The DC link holds 400 V across the whole 16 s profile. Load steps cause excursions of only 1–4 V, which settle within 0.1–0.2 s.
- Battery power matches the expected energy balance (load − PV) to within about 0.2 kW in every interval.
- When the battery hits an SOC limit, the grid automatically takes over the surplus or shortfall without any controller retuning.

---

## Software

### Development Environment

- PLECS Standalone
- MATLAB SISOTOOL (Control System Designer)

### Project Files

| File | Description |
|---|---|
| `plecs/inverter-average-model.plecs` | Cascaded current and V_DC² loops on an averaged inverter |
| `plecs/inverter-switching-model.plecs` | Full-bridge inverter with unipolar PWM, LR filter and grid |
| `plecs/dab-average-model.plecs` | Fundamental-component DAB model with power controller and SOC limiter |
| `plecs/dab-switching-model.plecs` | Switching DAB with phase-shift modulator and 48 V battery |
| `plecs/full-system-model.plecs` | Full system: PV + LLC MPPT, inverter, DAB, battery, house load and grid |
| `plecs/Isurf_BP365.mat` | PV module data loaded by the full-system PV array model |
| `docs/README.md` | All models, controller designs and simulation results |

---

## Build & Run

### 1. Open a Model

1. Install PLECS Standalone
2. Open any `.plecs` file from the `plecs/` folder

### 2. Run the Full System

1. Keep `Isurf_BP365.mat` in the same folder as `full-system-model.plecs`, because the PV array loads it at start-up
2. Open `full-system-model.plecs` and click **Simulation → Start**
3. The default 1 µs fixed step keeps the 16 s run time reasonable. Reduce it to 0.2 µs for finer DAB phase-shift resolution

### 3. View Results

Open the scopes in the control layer to see DC-link voltage, battery power, SOC, phase shift and the PV / load / battery / grid power balance.

---

## Results / Notes

### Successful Implementation

- Bidirectional ±3 kW grid-connected inverter meeting the ripple and bandwidth specifications
- DAB battery converter tracking ±3 kW power steps in 6–7 ms with no steady-state error
- Stable full-system operation with clear loop separation and no retuning needed after integration
- SOC limits that hand the excess power over to the grid cleanly

### Observations

- **Phase-shift quantisation:** with a 1 µs step, γ can only change in 0.031 rad increments, which causes a ±300–450 W band on battery power. A 0.2 µs step reduces this to about ±60 W
- **Power-tracking error:** the PI current controller has finite gain at 50 Hz, giving about 2.7% power error. The V_DC² loop corrects this automatically
- **SOC cut-off transients:** stopping battery power abruptly causes DC-link excursions of +9.5 V and −11 V, which recover within about 0.2 s

### Limitations

- The DAB reaches its π/10 phase-shift clamp at rated discharge in the full system, leaving little margin
- Inductor losses were calculated rather than measured in simulation
- PWM and processing delays were not modelled in the average models

### Future Improvements

- Replace the current PI with a proportional-resonant controller to remove the 50 Hz tracking error
- Ramp battery power down over about 100 ms before an SOC limit to reduce DC-link transients
- Increase the phase-shift resolution to remove the DAB power band

---

## What I Learned

- Sizing filter inductors, DC-link capacitors and DAB inductors from ripple, loss and power specifications
- Average modelling of power converters and designing controllers on them
- Tuning cascaded PI loops by pole placement and checking margins in SISOTOOL
- Controlling DC-link voltage through the V_DC² energy model
- DAB phase-shift power transfer, turns-ratio selection and referring components across a transformer
- Designing energy management with SOC limits for a battery storage system
- Checking average-model designs against switching models, including effects like quantisation and limit cycling
- Integrating multiple converters on a shared DC link and analysing how their controllers interact

---

## Related Projects

- [H-Bridge DC Motor Control](https://github.com/farazali-24/h-bridge-dc-motor-control)

---

## Credits

Developed as part of an Electrical and Electronic Engineering power electronics project.

**Software:**
- PLECS Standalone
- MATLAB SISOTOOL

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE) for details.
