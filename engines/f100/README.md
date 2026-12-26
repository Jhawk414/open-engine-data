# F100 Unclassified Performance Data Index

This directory holds public NASA test-chamber, flight-test, and hybrid-simulation reports for the Pratt & Whitney F100-PW-100 and PW1128 turbofan engines.

## Directory Structure

```
engines/f100/
├── README.md                  # Engine index, summaries, and extracted parameters
├── calibration_targets.yml    # Multi-mode calibration targets and transient parameters
└── pdf/                       # Public-domain source PDFs
    ├── NASA-TM-4426_19930003967_F100_param_estimation.pdf
    ├── NASA-TM-79183_19790016844_F100_MVCS.pdf
    ├── NASA-TM-X-3261_19750019996_F100-PW-100_hybrid_sim.pdf
    ├── NASA-TP-1034_19770024210_F100-PW-100_3_hybrid_sim.pdf
    ├── NASA-TP-1069_19780013169_F100_P680059_airflow_thrust_cal.pdf
    └── NASA-TP-1228_19780015152_F100_P680063_altitude_cal.pdf
```

Markdown conversions of these PDFs will land in `md/` in a follow-up change.

## Data Provenance Taxonomy

Values carry one of four tags matching the repository convention:

- **[M-DIR] Direct Measurement**: Test-cell load-cell thrust, scanivalve pressures, thermocouples, or flight-test sensors.
- **[M-SPEC] Manufacturer Specification**: Nominal design ratings, engine control limits, or Pratt & Whitney deck constants.
- **[M-MOD] Model-Derived Synthesis**: Values computed by a cycle deck (CCD 1015, CCD 1088-2.0, CCD 1103-1.0) or the PSC Compact Propulsion System Model.
- **[M-PLOT] Chart Reading**: Values digitized from report plots.

## Literature Inventory

| Report | Authors | Year | Identifier | Variant / Test Campaign | Focus |
| :--- | :--- | :---: | :--- | :--- | :--- |
| [NASA TM X-3261](pdf/NASA-TM-X-3261_19750019996_F100-PW-100_hybrid_sim.pdf) | J. R. Szuch, K. Seldner | 1975 | NASA TM X-3261 | F100-PW-100(1), CCD 1015 | Real-time hybrid simulation, SLS idle-to-MIL slam transient |
| [NASA TP-1034](pdf/NASA-TP-1034_19770024210_F100-PW-100_3_hybrid_sim.pdf) | J. R. Szuch, K. Seldner, D. S. Cwynar | 1977 | NASA TP-1034 | F100-PW-100(3), CCD 1103-1.0 | Rotor inertias, volumes, bleeds, subsonic slam/chop transients |
| [NASA TP-1069](pdf/NASA-TP-1069_19780013169_F100_P680059_airflow_thrust_cal.pdf) | T. J. Biesiadny, D. Lee, J. R. Rodriguez | 1978 | NASA TP-1069 | F100(22), S/N P680059 | Altitude chamber calibration, M 0.8 to 1.4, 14% inlet distortion |
| [NASA TP-1228](pdf/NASA-TP-1228_19780015152_F100_P680063_altitude_cal.pdf) | T. J. Biesiadny, D. Lee, J. R. Rodriguez | 1978 | NASA TP-1228 | F100(23), S/N P680063 | Altitude chamber calibration, M 0.8 to 2.0, 26% inlet distortion |
| [NASA TM-79183](pdf/NASA-TM-79183_19790016844_F100_MVCS.pdf) | B. Lehtinen, R. L. DeHoff, R. D. Hackney | 1979 | NASA TM-79183 / E-050 | F100 XD-11, NASA Lewis PSL | Multivariable LQR control, PLA snap and AB transients |
| [NASA TM-4426](pdf/NASA-TM-4426_19930003967_F100_param_estimation.pdf) | J. S. Orme, G. B. Gilyard | 1992 | NASA TM-4426 | PW1128 (F100-PW-100/220 DEEC), F-15 | Subsonic flight parameter estimation, sensor accuracy, degradation |

## Engine Architecture Summary

The F100-PW-100 is a twin-spool, low-bypass, mixed-flow augmented turbofan in the 111 kN (25,000 lbf) class.

- Fan: 3 stages with variable trailing-edge inlet guide vanes, driven by a 2-stage LPT on the through-shaft.
- High-pressure compressor: 10 stages with variable IGV and 2 variable stator rows, driven by a 2-stage HPT on the hollow shaft.
- Combustor: annular diffuser and chamber with 16 fuel nozzles.
- Augmentor and nozzle: 5 concentric fuel zones and a variable convergent-divergent exhaust nozzle.
- Normalization values in TP-1069 and TP-1228: design corrected airflow `98.4 kg/s` (`217 lbm/s`) and nominal gross thrust `111 kN` (`25,000 lbf`).

## Technical Summaries and Extracted Data

### 1. Dynamic Design Parameters (Szuch, Seldner, and Cwynar 1977, NASA TP-1034, Table I & Appendix B)

- **Source PDF**: [NASA-TP-1034_19770024210_F100-PW-100_3_hybrid_sim.pdf](pdf/NASA-TP-1034_19770024210_F100-PW-100_3_hybrid_sim.pdf)
- **Provenance**: `[M-SPEC]` (matched to Pratt & Whitney digital simulation CCD 1103-1.0).

| Parameter | Symbol | Value | Units |
| :--- | :--- | :--- | :--- |
| High-speed rotor inertia | `IH` | 565.35 | N·cm·s² |
| Low-speed rotor inertia | `IL` | 610.00 | N·cm·s² |
| Compressor discharge volume | `V3` | 0.0468 | m³ |
| Main combustor volume | `V4` | 0.0468 | m³ |
| Interturbine volume | `V4.1` | 0.6561 | m³ |
| Mixing volume | `V6` | 0.8470 | m³ |
| Augmentor volume | `V7` | 0.7128 | m³ |
| Fan duct volume | `V13` | 1.427 | m³ |
| Augmentor / duct inductance | `(l/Agc)` | 0.0007598 | N·s²/(kg·cm²) |
| Main combustor pressure loss coeff. | `KB` | 0.00114 | N²·s²/(cm⁴·K·kg²) |
| LPT discharge pressure loss coeff. | `KPR5` | 1.024 | dimensionless |
| Augmentor pressure loss coeff. | `KAB` | 3.5659 × 10⁻⁶ | N²·s²/(cm⁴·K·kg²) |
| Nozzle flow coefficient | `KN` | 0.1509 | kg·K¹/²/(N·s) |
| HPT cooling bleed fraction (Eq. B23) | `WBLHT / W2.2` | 0.01621 | fraction of core flow |
| LPT cooling bleed fraction (Eq. B24) | `WBLLT / W2.2` | 0.01436 | fraction of core flow |
| Work fraction of HPT cooling bleed | `KBLWHT` | 0.6292 | dimensionless |
| Work fraction of LPT cooling bleed | `KBLWLT` | 0.1114 | dimensionless |
| Compressor discharge temp. time constant | `tau_3` | 0.05 | s |
| Duct temp. time constant | `tau_13` | 0.05 | s |
| Fuel heating value | `HVF` | 4.407 × 10⁷ | J/kg |
| Main-combustor specific heat ratio | `gamma_4` | 1.292 | dimensionless |
| Interturbine specific heat ratio | `gamma_4.1` | 1.306 | dimensionless |
| Mixing-volume specific heat ratio | `gamma_6` | 1.344 | dimensionless |
| Augmentor specific heat ratio | `gamma_7` | 1.359 | dimensionless |

Specific heats `Cp` from Table I (J/(kg·K)): fan inlet `1009`, compressor inlet `1001`, compressor discharge `1039`, main combustor `1145`, interturbine `1116`, mixing volume `1062`, augmentor `1062`, duct inlet `1009`, duct discharge `1030`.

### 2. Altitude Calibration Tests (NASA TP-1069 and TP-1228, 1978)

- **Source PDFs**: [NASA-TP-1069](pdf/NASA-TP-1069_19780013169_F100_P680059_airflow_thrust_cal.pdf) (S/N P680059) and [NASA-TP-1228](pdf/NASA-TP-1228_19780015152_F100_P680063_altitude_cal.pdf) (S/N P680063).
- **Provenance**: `[M-DIR]` test-chamber load-cell thrust and scanivalve pressures, compared against Pratt & Whitney In-Flight Thrust Deck CCD 1088-2.0 (`[M-MOD]`).

#### Simulated Flight Test Matrix (TP-1228, Table I, S/N P680063)

| Cond | Mach | Alt (ft) | Pt2 (psia) | Tt2 (°R) | Pamb (psia) | RNI | Inlet / Day |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| 1 | 0.8 | 13,200 | 13.44 | 532 | 8.91 | 0.89 | Uniform / Standard |
| 2 | 0.9 | 24,200 | 9.36 | 501 | 5.65 | 0.66 | Uniform / Standard |
| 3 | 0.9 | 24,200 | 9.36 | 531 | 5.65 | 0.62 | Uniform / Hot |
| 4 | 0.9 | 24,200 | 9.36 | 501 | 5.65 | 0.66 | 26% distortion / Standard |
| 5 | 0.9 | 45,000 | 3.59 | 453 | 2.14 | 0.29 | Uniform / Standard |
| 6 | 1.4 | 50,000 | 5.24 | 542 | 1.68 | 0.34 | Uniform / Standard |
| 7 | 1.6 | 30,000 | 17.40 | 610 | 4.37 | 0.96 | Uniform / Standard |
| 8 | 2.0 | 50,000 | 12.42 | 702 | 1.68 | 0.58 | Uniform / Standard |

#### Deck Agreement and Measurement Uncertainties

- **TP-1069 (S/N P680059, M 0.8 to 1.4)**: corrected airflow matched CCD 1088-2.0 within 1% (±1% scatter). Gross thrust differed by -1.5% mean (±1% scatter).
- **TP-1228 (S/N P680063, M 0.8 to 2.0)**: corrected airflow mean bias was +0.5% (±1% scatter). Gross thrust mean bias was -1.5% (±1.25% scatter). Intermediate-power uncertainties were below ±1% for both airflow and gross thrust; max-AB gross thrust uncertainty was ±0.8% or less.
- Inlet distortion of 14% (TP-1069) and 26% (TP-1228) produced no shift in corrected airflow or gross thrust beyond measurement uncertainty.
- Individual point tables are not printed in TP-1069 or TP-1228; curves live in scanned figures (TP-1228 Figs. 5 to 12).

### 3. Transient Data Summary (TM X-3261, TP-1034, TM-79183)

1. **NASA TM X-3261 (1975)**: SLS idle-to-MIL power lever ramp in 0.5 s (`idle-area-reset on`, nozzle near max opening at idle). The authors reduced the main-combustor pressure integrator gain by a factor of 20 to match baseline digital pressure response (accounting for unmodeled combustor heat soak).
2. **NASA TP-1034 (1977)**: Open-loop idle-to-83° PLA slam at `t = 0 s`, hold 10 s, then chop back to idle across four subsonic conditions: SLS, `3.048 km / M 0.9`, `9.144 km / M 0.9`, and `13.72 km / M 0.9` (Figs. 20 to 23). Idle PLA was 20° below 10 km altitude and 30° at 13.72 km. Hybrid vs. digital differences at SLS: fan speed overshoot +0.8%, end-of-acceleration `Ps3` +3.5%, main combustor temperature rise -4% (0% vs. 3% overshoot), thrust +2%.
3. **NASA TM-79183 (1979)**: Multivariable LQR control tests on F100 XD-11 at NASA Lewis PSL, including a 50° to 83° PLA snap at `10,000 ft / M 0.6` (Fig. 8), an afterburner transient at `55,000 ft / M 1.8` (Fig. 9), and a simulated flight maneuver from `M 0.6` to `M 0.9` at `10,000 ft` (Fig. 10).

### 4. Subsonic Flight Parameter Estimation (Orme and Gilyard 1992, NASA TM-4426)

- **Source PDF**: [NASA-TM-4426_19930003967_F100_param_estimation.pdf](pdf/NASA-TM-4426_19930003967_F100_param_estimation.pdf)
- **Testbed**: NASA F-15 with two PW1128 engines (DEEC controller similar to F100-PW-220); refurbished right engine, degraded left engine (~2% HP spool degradation).
- **Flight points**: `15,000 ft / M 0.9`, `30,000 ft / M 0.9` (design point, `PT4 = 23 to 260 psia`, `OPR = 12 to 29`), and `45,000 ft / M 0.88`.
- **DEEC airflow limit**: capped at `246 lb/s` during most of the 30,000 ft MIL acceleration.
- **Sensor accuracy vs. CPSM estimation error (TM-4426, p. 11)**:

| Parameter | Sensor Accuracy (%) | Max Observed Difference (%) |
| :--- | :---: | :---: |
| `N1C2` | ±0.5 | 1.0 |
| `N2` | ±0.5 | -1.0 |
| `AJ` | ±1.5 | -2.0 |
| `PT4` | ±3.0 | -4.0 |
| `FTIT` | ±0.5 | -0.5 |
| `PT2.5` | ±5.0 | -2.0 |
| `TT2.5` | ±0.5 | 1.0 |
| `TT3` | ±0.5 | 3.5 |

## Calibration Targets

[`calibration_targets.yml`](calibration_targets.yml) follows the `f404.studio.load_targets()` schema with separate modes. Only `sls_nom_` (top-level normalization constants) is enabled by default.

| Name prefix | Mode | Enabled / total | Source | Notes |
| :--- | :--- | :---: | :--- | :--- |
| `sls_nom_` | Design normalization constants | 2 / 2 | TP-1069 / TP-1228 | Thrust class (25,000 lbf) and corrected airflow (217 lbm/s) |
| `tp1034_bleed_` | Turbine cooling bleed fractions | 0 / 2 | TP-1034 Eqs. B23-B24 | Disabled by default; cycle model inputs |
| `tm4426_mil_30k_` | DEEC airflow cap, 30k ft / M 0.9 | 0 / 1 | TM-4426 p. 10 | Disabled by default |

TP-1034 dynamic parameters (rotor inertias, volumes, time constants, pressure loss coefficients, and specific heats) live in the `dynamic_parameters` section of `calibration_targets.yml` so transient models can load them without mixing them into steady-state residual targets.
