# Limitations and reproducibility

## What is reproducible from this repository

The LTspice schematic is editable and contains its component values, supply sources, pulse input, signal labels, and transient directive. A compatible LTspice installation should be able to inspect the topology and attempt the transient simulation.

## Validation performed

- The public LTspice source is byte-identical to the SHA-256-verified canonical staged copy.
- Static inspection confirmed the four-stage topology, component values, signal labels, supplies, and transient directive.
- One isolated LTspice XVII batch attempt was bounded to 120 seconds. It did not finish and produced no raw or log output, so it is not counted as a passing test.
- The PCB image was rendered from the documented hardware export and visually reviewed.
- The report was compiled in an isolated build directory and visually inspected page by page before release.

## Important limits

- No plant model or closed-loop feedback system is present in the distributed schematic.
- No tuning objective, overshoot, settling time, rise time, steady-state error, stability margin, or acceptance threshold was supplied.
- No automated LTspice measurement statement is present.
- The universal op-amp model used in simulation is not equivalent to a validated LM324N macro-model.
- A hardware feedback-resistor value is unresolved in the available schematic export, so complete numeric equivalence between simulation and hardware cannot be established.
- Native Altium documents are not distributed because the available binaries contain machine-specific metadata requiring proprietary editing tools for safe removal.
- No Altium compile, ERC, DRC, BOM, fabrication, assembly, or bench test was performed.
- The PCB image documents layout evidence only; it does not establish manufacturability or successful operation.

These limitations should be resolved with the original design tools and laboratory records before using the project as a validated controller implementation.
