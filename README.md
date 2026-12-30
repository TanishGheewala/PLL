# Phase-Locked Loop

As part of a three-person team, I designed the charge pump and loop filter, integrated all five sub-blocks at the top level in Cadence Virtuoso using GPDK045 and GSCLIB045, and ran full-chip physical verification and post-layout simulation. Teammates designed the phase-frequency detector, divide-by-16 divider, and current-starved ring VCO.

![PLL Architecture Diagram](figures/pll-architecture.png)

## Charge Pump & Loop Filter

| Charge Pump Schematic | Charge Pump Layout |
| :---: | :---: |
| <img src="figures/charge-pump-schematic.png" alt="jesse don't abbreviate charge pump" width="380"> | <img src="figures/charge-pump-layout.png" alt="Charge Pump Layout" width="340"> |

In layout, the three PMOS devices share a single N-well with integrated body ties only on rail-connected transistors so switch sources stay isolated. The loop filter pairs a non-silicided poly resistor (resnsnpoly) with Metal10/CapMetal/Metal11 MIM capacitors connected through staggered M1-M11 via stacks. Both blocks passed PVS DRC and LVS independently.

<img src="figures/loop-filter-layout.png" alt="Loop Filter Layout" width="460">

## Top-level layout (PLL_STD)

I wrote a Cadence SKILL script to place all five verified sub-blocks in a clockwise floorplan and route the inter-block signals and power rails on orthogonal Metal4 and Metal5 tracks clear of internal M1-M3 cell wiring.

![Top-Level Layout](figures/top-level-layout.png)

Full chip PVS reported 0 DRC violations across 3,201 geometries (562 checks), clean ERC, and LVS match.

## Post-Layout

Quantus extracted 966 parasitic resistors and 951 parasitic capacitors across all 120 nets with zero floating nets.

| VCO Schematic vs. Extracted | Post-Layout Transient Waveforms |
| :---: | :---: |
| ![VCO](figures/vco-tuning-curve.png) | ![Post-Layout](figures/post-layout-waveforms.png) |
