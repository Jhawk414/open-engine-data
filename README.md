# open-engine-data

Public gas-turbine performance datasets, literature notes, and cycle validation targets. Each engine sits under `engines/<engine>/` with source PDFs, Markdown notes, extracted tables, and a planned `targets.json` file for cycle calibration.

## Engine Archive

| Engine | Topology | Status | Path |
| :--- | :--- | :--- | :--- |
| GE F404-GE-400 | Mixed-flow afterburning turbofan | Active (8 PDFs, 8 notes, 3 ASME summaries; calibration targets YAML; `targets.json` pending #2) | [engines/f404/README.md](engines/f404/README.md) |
| P&W F100-PW-100 / PW1128 | Mixed-flow afterburning turbofan | Draft (6 NASA PDFs, calibration targets YAML, dynamic/transient parameters; `md/` pending) | [engines/f100/README.md](engines/f100/README.md) |
| GE F110-GE-129 | Mixed-flow afterburning turbofan | Draft (1 NASA PDF, 39 tabulated points, calibration targets YAML; `md/` pending) | [engines/f110/README.md](engines/f110/README.md) |

## Repository Layout

```text
open-engine-data/
├── LICENSE                      # CC-BY-4.0 for original indexes, tables, and structured data
├── README.md                    # Archive overview, conventions, and licensing policy
├── docs/
│   └── adr/                     # Schema and repository architecture decisions
└── engines/
    └── <engine>/                # One folder per engine family (e.g., f404/, cfm56/, v2500/)
        ├── README.md            # Engine index, technical summaries, tables, and citations
        ├── calibration_targets.yml  # Fitter-ready targets (F404 only)
        ├── targets.json         # Planned: consolidated validation targets (pending ADR-0001)
        ├── md/                  # Converted public-domain/original notes and md/images/
        └── pdf/                 # Redistributable source PDFs
```

## Data Provenance Taxonomy

Every numerical value in this archive has a provenance tag so you can separate test-stand measurements from manufacturer ratings or simulation outputs:

- `[M-DIR]` Direct Measurement: values recorded by physical instruments, including load cells, traversing rakes, Venturi flowmeters, and test-cell sensors.
- `[M-SPEC]` Manufacturer Specification / Rating: nominal design targets, specification decks, or published OEM and program ratings.
- `[M-MOD]` Model-Derived Synthesis: quantities computed by running a cycle deck or gas-generator program against recorded flight or test inputs.
- `[M-PLOT]` Chart Reading: values read or digitized from published plots.

## Licensing and Third-Party Rights

We license original curation in this repository (engine indexes, technical summaries, curated tables, `targets.json` files, and original test-cell transcriptions) under [CC-BY-4.0](LICENSE).

Source documents follow three regimes:

1. U.S. Government reports (NASA TM and TP series) are in the public domain.
2. Defense and foreign government reports marked DTIC Distribution Statement A keep their original public-release notices, and public OEM product datasheets remain subject to their publisher's terms.
3. We exclude copyrighted conference and journal papers (such as ASME papers) as PDFs and full-text transcriptions. Engine indexes keep only factual measurements, original summaries, and full citations.

## Related Projects and Citation

The companion F404 cycle model is in [Jhawk414/F404](https://github.com/Jhawk414/F404). We will add `CITATION.cff` and an independent Zenodo DOI at the first tagged dataset release.
