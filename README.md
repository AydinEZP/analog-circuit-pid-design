# Analog PID Controller Design

This repository documents an analog proportional-integral-derivative (PID) controller developed for an Electronics II laboratory project. The design begins with an LTspice schematic containing separate proportional, leaky-integral, band-limited derivative, and summing stages. A later hardware layout targets an LM324N quad operational amplifier.

The public package is deliberately evidence-bounded: it preserves the clean LTspice source and a safe PCB-layout rendering, but it does not claim closed-loop control performance, measured tuning quality, or fabrication success.

## Repository contents

- `src/ltspice/LTspice_PID_schematics.asc` - editable LTspice schematic and transient setup.
- `report/report.pdf` - template-based technical report with equations, component mapping, evidence, and limitations.
- `report/figures/pcb-layout.png` - safe rendering of the documented through-hole PCB layout.
- `docs/limitations-and-reproducibility.md` - public reproducibility boundary.
- `docs/source-map.md` - relationship between distributed files and supported claims.
- `data/README.md` - confirms that the project requires no dataset.

## Circuit architecture

The LTspice schematic uses four op-amp stages:

1. an inverting proportional branch with nominal gain `-2`;
2. a practical integrator with a 10 Mohm leakage resistor in parallel with a 1 uF capacitor;
3. a band-limited differentiator with a 100 nF input capacitor and a 100 pF feedback capacitor;
4. an equal-weight inverting summer.

The file defines nominal positive and negative 15 V supplies and a 250 ms transient analysis driven by a finite-slope pulse. See the report for the exact source-grounded transfer functions and component map.

## Using the LTspice source

Open `src/ltspice/LTspice_PID_schematics.asc` in LTspice XVII or a compatible release. The schematic uses the built-in `UniversalOpamp2` symbol and includes its transient directive. Running the simulation will create local raw and log files; those generated artifacts are intentionally ignored by Git.

An isolated batch attempt during publication preparation did not complete within 120 seconds and produced no simulation output. The repository therefore reports static source validation only, not a reproduced result.

## Hardware evidence

The historical hardware export shows an LM324N implementation and a routed through-hole PCB. Native Altium source files are not distributed because the available copies contain machine-specific metadata that cannot be safely removed without proprietary tooling. No BOM, DRC/ERC report, Gerbers, drill files, assembly record, or bench measurement was available.

## Building the report

From `report/`, run:

```text
make pdf
```

The supplied template uses pdfLaTeX, NewTX typography, TikZ, `tcolorbox`, `fancyhdr`, and related packages. Compilation writes auxiliary files only to `report/build/`.

## Authorship

Author: Aydin Ezzatpour.

The report separates preserved source evidence from interpretation and explicitly marks missing technical information rather than inventing it.
