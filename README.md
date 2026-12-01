# 3D Printing Master: an agent that designs for 3D printing and knows what it does not know

An agent that designs and models real parts for 3D printing, using a knowledge base it builds itself from verified sources, and that learns from every print, successful or failed.

## A real part: the soft-top bracket of a friend's VW New Beetle Cabrio

![VW New Beetle Cabrio bracket: 3D scan vs clean CAD](docs/vw-bracket-scan-vs-cad.png)

A replacement for the original bracket that guides the convertible top, with its two J-hooks (the factory part is in glass-filled polyamide). The agent:

1. started from a **photogrammetry scan** of the part: noisy, with holes, 15,308 triangles;
2. rebuilt it as **clean parametric CAD** (5,564 triangles), calibrated on caliper measurements: **135.1 × 99.7 × 33.1 mm**;
3. fixed the geometry for printing: one solid base instead of 12 internal walls per layer, front curls aligned with the rear J-hooks, oriented on its side so it **needs no supports**;
4. tuned the slicer profile for **PETG** on a Voxelab Aquila X3 Max (0.28 mm layers, 30% cubic infill): **print time from 14h00 to 2h48 (−80%)**, verified in UltiMaker Cura.

Every case like this one is saved with its outcome, so the next part starts from what worked and what failed.

## How it works

- **Knowledge base:** an autonomous agent collects reliable sources (manufacturers, design-for-additive guides, slicer documentation), converts them to clean text, classifies them and writes a wiki of rules, each with its reliability and source. Indexes by topic, material and defect, and a report of what is still missing after every update.
- **Design:** with that base it models the part, checks wall thickness, overhangs, orientation and tolerances, and prepares the slicer profile.
- **Learning from prints:** cases go from input to reviewed to outcome, with measured results.

Numbers: 34 wiki pages, 30 sources, 7 materials documented (PLA, PETG, ABS, ASA, nylon, TPU, resin), 3 indexes.

![STL viewer of other prints](docs/3d-printing-master.png)

## History
- **2024 · StratoZero:** 3D models described in words, with Claude driving Blender through MCP.
- **2025 · AI 3D Print:** content and a newsletter about 3D printing.
- **2026 · 3D Printing Master:** the knowledge becomes a verified wiki, and the agent designs real parts with it.

## What it does not do
It does not download copyrighted models. It does not rewrite a rule without citing its source.

Project page: https://nervio-progetti.pages.dev/progetti/3d-printing-master/

---
The source code is private. If you want to know more, write to me: [LinkedIn](https://www.linkedin.com/in/alessiopassannante).

Alessio Passannante · Communication Sciences, University of Insubria, 110/110 cum laude with distinction · [github.com/apassannante](https://github.com/apassannante)
