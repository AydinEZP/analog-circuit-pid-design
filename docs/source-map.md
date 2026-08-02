# Public source map

| Public file | Role | Supported evidence |
|---|---|---|
| `src/ltspice/LTspice_PID_schematics.asc` | Canonical editable simulation source | P, I, D, summing topology; nominal values; supplies; pulse input; transient directive |
| `report/figures/pcb-layout.png` | Safe hardware rendering | Routed through-hole layout with LM324N footprint, passive components, and connectors |
| `report/report.pdf` | English technical synthesis | Source-derived equations, component map, evidence boundary, and limitations |

Original waveform and schematic/PCB PDF exports are not distributed. The waveform export contains machine-specific path text, while the schematic export contains private project metadata. Native Altium binaries are also excluded because their embedded metadata cannot be safely redacted with the available tools.

No 2025 transistor-amplifier coursework is included: it is a separate project family, not a PID-controller revision.
