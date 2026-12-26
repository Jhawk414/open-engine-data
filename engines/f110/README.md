# F110 Unclassified Performance Data Index

This directory holds public NASA flight and ground test data for the General Electric F110-GE-129 augmented turbofan engine.

## Directory Structure

```
engines/f110/
├── README.md                  # Engine index, summaries, and extracted tables
├── calibration_targets.yml    # Multi-mode calibration targets for cycle matching
└── pdf/                       # Public-domain source PDF
    └── NASA-TM-104326_19970003552_F110-GE-129_exhaust_flow.pdf
```

Markdown conversions of the source PDF will land in `md/` in a follow-up change.

## Data Provenance Taxonomy

Values carry one of four tags matching the repository convention:

- **[M-DIR] Direct Measurement**: Sensor readings recorded on the aircraft or ground test stand.
- **[M-SPEC] Manufacturer Specification**: Nominal ratings published by GE or the test report.
- **[M-MOD] Model-Derived Synthesis**: Outputs from GE's F110-GE-129 digital cycle deck (R89AEB216) or follow-on isentropic expansion calculations.
- **[M-PLOT] Chart Reading**: Values digitized from report plots.

## Literature Inventory

| Report | Authors | Year | Identifier | Test Campaign | Focus |
| :--- | :--- | :---: | :--- | :--- | :--- |
| [NASA TM-104326](pdf/NASA-TM-104326_19970003552_F110-GE-129_exhaust_flow.pdf) | J. K. Holzman, L. D. Webb, F. W. Burcham Jr. | 1996 | NASA TM-104326 / H-2122 | F-16XL ship 2, Edwards AFB / Rogers Dry Lake | Static ground run, climb-to-cruise (CTC) and ANOPP flyovers, deck verification, exhaust properties |

## Engine Architecture Summary

Holzman et al. (1996) document the F110-GE-129 installed in F-16XL ship 2. The engine is a twin-spool, low-bypass, mixed-flow afterburning turbofan in the 29,000 lbf thrust class.

- Fan: 3 stages with variable inlet guide vanes (VIGV), driven by a 2-stage LPT.
- High-pressure compressor: 7 stages with variable geometry on the first 4 stages, driven by a 1-stage HPT.
- Combustor and augmentor: annular combustor, fan/core mixer upstream of the afterburner, and variable convergent-divergent exhaust nozzle.
- Control: digital engine control unit (DECU). Idle sits at 20 deg PLA. Intermediate (max dry) power sits at 85 deg PLA.
- Inlet: normal shock inlet with S-duct, 893 in² capture area (56 in² larger than the F-16 A/B small inlet and smaller than the F-16 C/D big inlet).

## Technical Summary: Holzman, Webb, and Burcham (1996)

- **Source PDF**: [NASA-TM-104326_19970003552_F110-GE-129_exhaust_flow.pdf](pdf/NASA-TM-104326_19970003552_F110-GE-129_exhaust_flow.pdf)
- **Citation**: J. K. Holzman, L. D. Webb, and F. W. Burcham Jr., *Flight and Static Exhaust Flow Properties of an F110-GE-129 Engine in an F-16XL Airplane During Acoustic Tests*, NASA TM-104326 (H-2122), November 1996.
- **Cycle deck reference**: T. K. Wills, *Cycle Deck User's Manual for F110-GE-129 Performance*, GE R89AEB216, May 1989.

### Test Campaigns

1. **Ground static run (Table 4)**: 16 stabilized points at Mach 0.0 and 2,270 ft pressure altitude (`Tamb = 517.6 °R`, `Pamb = 13.53 psia`), stepping from idle (PLA 20.4 deg) to intermediate power (PLA 85.2 deg, 98.5% N2) and back to idle (PLA 15.2 deg). Each point held steady for 1 min before 30 s of recording.
2. **Climb-to-cruise (CTC) flyovers (Table 5)**: 11 points across 4 test segments (A through D) at intermediate power (PLA 85.0 to 85.1 deg), Mach 0.329 to 0.946, pressure altitudes 3,498 to 12,060 ft. The airplane accelerated during each run.
3. **ANOPP flyovers (Table 6)**: 12 points across 4 segments (E through H) at part power (PLA 34.8 to 55.6 deg), Mach 0.282 to 0.955, near 3,750 ft pressure altitude (1,500 ft AGL) at near-constant Mach number.

### Selected Ground Static Data (Table 4, Mach 0.0, alt = 2,270 ft, Tamb = 517.6 °R, Pamb = 13.53 psia)

Values for `PT2.5`, `Ps3`, `WFE`, `N1`, `N2`, `EGT`, and `A8` carry `[M-DIR]`. Values for `P8`, `T8`, `Fg`, `W8`, `NPR`, `Mjet`, and `Vjet` carry `[M-MOD]`.

| Pt | PLA (deg) | PT2.5 (psia) | Ps3 (psia) | WFE (lb/h) | N1 (rpm) | N2 (rpm) | EGT (°R) | A8 (in²) | Fg (lbf) | W8 (lb/s) | NPR | Vjet (ft/s) |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| 1 | 20.4 | 15.9 | 53 | 1,179 | 3,141 | 10,354 | 1,456 | 965 | 466 | 67.4 | 1.019 | 232 |
| 3 | 30.5 | 21.0 | 108 | 2,513 | 5,113 | 11,899 | 1,445 | 520 | 2,753 | 114.9 | 1.233 | 800 |
| 5 | 38.7 | 24.6 | 145 | 3,481 | 6,051 | 12,529 | 1,542 | 496 | 4,537 | 140.2 | 1.436 | 1,082 |
| 8 | 55.1 | 30.1 | 207 | 5,310 | 7,207 | 13,445 | 1,678 | 492 | 7,426 | 173.2 | 1.770 | 1,423 |
| 10 | 67.6 | 33.8 | 251 | 6,882 | 7,693 | 14,033 | 1,793 | 482 | 9,732 | 191.5 | 2.088 | 1,682 |
| 12 | 83.6 | 38.5 | 312 | 9,427 | 8,187 | 14,663 | 1,999 | 445 | 12,626 | 206.8 | 2.559 | 2,009 |
| 13 | 85.2 | 38.3 | 314 | 9,385 | 8,215 | 14,710 | 1,996 | 444 | 12,696 | 207.3 | 2.567 | 2,015 |

The nozzle remains unchoked below PLA 38 deg and overexpanded across every ground static point. Maximum ground static NPR reaches 2.57 at intermediate power. Note that Table 4(c) prints `W8 = 153.6 lb/s` for point 9, which drops below point 8 (`173.2 lb/s`) and point 10 (`191.5 lb/s`); treat point 9 `W8` as a probable typo in the source table.

### Selected Climb-to-Cruise Intermediate Power Data (Table 5, PLA = 85.0 to 85.1 deg)

| Seg | Mach | Alt (ft) | T1 (°R) | PT2.5 (psia) | Ps3 (psia) | WFE (lb/h) | N1 (rpm) | N2 (rpm) | A8 (in²) | Fg (lbf) | W8 (lb/s) | NPR | Vjet (ft/s) |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| A Start | 0.344 | 3,565 | 520.9 | 45.6 | 381 | 10,789 | 8,305 | 14,686 | 446 | 16,793 | 248.5 | 3.24 | 2,223 |
| A OH | 0.557 | 3,610 | 538.5 | 53.2 | 440 | 12,911 | 8,470 | 14,936 | 446 | 20,401 | 280.5 | 3.74 | 2,382 |
| A End | 0.758 | 3,603 | 563.4 | 61.8 | 500 | 14,654 | 8,536 | 15,060 | 447 | 24,189 | 319.3 | 4.22 | 2,478 |
| B OH | 0.852 | 7,040 | 569.6 | 58.9 | 477 | 13,869 | 8,547 | 15,044 | 447 | 23,416 | 304.2 | 4.52 | 2,519 |
| B End | 0.945 | 7,035 | 585.5 | 63.1 | 501 | 14,853 | 8,566 | 15,029 | 447 | 25,462 | 325.2 | 4.80 | 2,562 |
| C OH | 0.684 | 11,975 | 543.4 | 42.6 | 356 | 10,724 | 8,486 | 14,866 | 445 | 16,852 | 224.2 | 4.11 | 2,460 |
| C End | 0.946 | 12,060 | 581.3 | 52.5 | 422 | 12,442 | 8,556 | 15,044 | 447 | 21,343 | 269.9 | 4.93 | 2,590 |

At intermediate power across 3,500 to 12,100 ft, nozzle area holds near 446 in² and exit Mach `M9` stays near 1.55. Below Mach 0.6 the nozzle runs overexpanded (`Mjet < M9`); above Mach 0.6 it runs underexpanded (`Mjet > M9`).

### Selected ANOPP Part-Power Flyover Data (Table 6, alt ≈ 3,750 ft)

| Seg | PLA (deg) | Mach | T1 (°R) | PT2.5 (psia) | Ps3 (psia) | WFE (lb/h) | N1 (rpm) | N2 (rpm) | A8 (in²) | Fg (lbf) | W8 (lb/s) | NPR | Vjet (ft/s) |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| E OH | 48.5 | 0.300 | 530.3 | 30.1 | 200.0 | 5,285 | 6,936 | 13,304 | 480 | 7,363 | 169 | 1.836 | 1,440 |
| F OH | 35.1 | 0.601 | 559.0 | 31.8 | 193.8 | 4,332 | 6,388 | 13,316 | 463 | 7,918 | 175 | 1.961 | 1,494 |
| G OH | 46.6 | 0.804 | 586.5 | 43.8 | 291.1 | 7,221 | 7,306 | 14,064 | 469 | 13,665 | 236 | 2.749 | 1,902 |
| H OH | 55.6 | 0.955 | 611.8 | 55.3 | 382.0 | 9,864 | 7,823 | 14,590 | 474 | 19,373 | 293 | 3.478 | 2,169 |

### Transient Data Coverage

NASA TM-104326 reports quasi-steady points only (1 min stabilization per static point, stabilized flyover segments). No slam acceleration or deceleration time histories appear in this report.

## Calibration Targets

[`calibration_targets.yml`](calibration_targets.yml) follows the `f404.studio.load_targets()` schema and groups points into separate matching modes. Only `static_mil_*` is enabled by default so a cycle model can anchor at one dry intermediate-power condition before turning on part-power or flight regimes.

| Name prefix | Mode / condition | Enabled / total | Source | Notes |
| :--- | :--- | :---: | :--- | :--- |
| `static_mil_` | Ground static, alt 2,270 ft, M 0.0, PLA 85.2° | 8 / 8 | TM-104326 Table 4, Pt 13 | Anchors N1, N2, PT2.5, Ps3, WFE, A8, Fg, NPR |
| `static_idle_` | Ground static, alt 2,270 ft, M 0.0, PLA 20.4° | 0 / 6 | TM-104326 Table 4, Pt 1 | Unchoked nozzle; A8 opens to 965 in² |
| `static_part_` | Ground static, alt 2,270 ft, M 0.0, PLA 55.1° | 0 / 6 | TM-104326 Table 4, Pt 8 | Mid-throttle dry check |
| `ctc_mil_` | Flight CTC, PLA 85.0°, 3.6k to 12.1k ft | 0 / 12 | TM-104326 Table 5 | Intermediate power across M 0.56 to 0.95 |
| `anopp_part_` | Flight ANOPP, 3.7k ft, PLA 35.1° to 55.6° | 0 / 8 | TM-104326 Table 6 | Part-power cruise/flyover checks |

### Station Mapping and Gaps

- `Ps3` maps to `hpc.Fl_O:stat:P` (static pressure, not total).
- `PT2.5` maps to `fan.Fl_O:tot:P` (fan discharge total pressure).
- `WFE` maps to `Wf_core` in `lbm/h`.
- `Fg` is gross thrust (`[M-MOD]` from GE deck R89AEB216), not uninstalled net thrust.
- NASA TM-104326 omits OPR, BPR, TSFC, and `Tt4` design ratings, as well as any afterburning (wet) test points.
