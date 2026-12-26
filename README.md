# Design and Performance Analysis of Full-Gate TFET Biosensor

This repository contains the project presentation and selected technical artefacts for a
simulation-based Full-Gate GaSb/Si TFET biosensor study using Silvaco ATLAS TCAD.

## Repository contents

- `Presentation/TFET_Biosensor_Presentation.pptx` — project presentation.
- `Presentation/ppt_media/` — image assets embedded in the presentation.
- `TCAD_Code/appendix_atlas_deck_extracted.txt` — ATLAS deck text extracted from the
  project source report appendix. Review and validate the deck in your Silvaco version
  before running; this is an extracted text copy, not a verified executable run.
- `Device_Structure/` — device structure reference and parameter notes.
- `Simulation_Graphs/` — selected report pages containing simulation result figures.

## Device and simulation overview

The reported device is a 2-D Full-Gate GaSb/Si TFET biosensor with dielectric modulation.
The source/channel tunnelling junction is GaSb/Si; silicon is used for the channel and drain.
A high-k HfO2 gate dielectric and sensing cavity are used. The cavity permittivity is varied
to represent air and biomolecule-equivalent dielectric cases.

The report describes a 30 nm × 84 nm simulation window, a 10 nm silicon body,
a 20 nm gate-controlled channel, n-type doping of 1×10^15 cm^-3, tied full gates,
VDS = 0.5 V, and a VGS sweep from 0 V to 1.2 V in 0.1 V steps.
The ATLAS models include BTBT, SRH recombination, mobility and Fermi-Dirac statistics.

## Reported simulation observations

- ON/OFF current ratio: approximately 3×10^12 for the Gelatin dielectric case.
- Drain current at VGS = 1.2 V: approximately 6.34×10^-8 A/µm (air) to
  4.07×10^-5 A/µm (Gelatin).
- Subthreshold swing: approximately 34–48 mV/dec.
- Drain-current sensitivity at VGS = 0.12 V: up to approximately 1.696×10^4 for Gelatin.

These are values reported by the project study and should be presented as simulation results,
not experimental measurements.

## Important notes

- The full project report PDF is intentionally **not included**.
- The presentation is included as requested.
- Figures are provided as reference page images; they are not raw simulation datasets.
- The project is simulation-based; no fabricated device or experimental validation is claimed.
- Check file names, material definitions, units, and region coordinates in the extracted ATLAS
  deck against the final model before treating it as a reproducible simulation input.

## Tools

Silvaco DeckBuild / ATLAS for device definition and simulation; TonyPlot for visualisation;
OriginPro (as described in the project documentation) for plotting and comparison.
