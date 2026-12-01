# 3D Printing Master: an agent that designs for 3D printing and knows what it does not know

An agent that designs and models objects for 3D printing, using a knowledge base it builds itself from verified sources.

![STL viewer of my prints](docs/3d-printing-master.png)

## The problem
The rules of 3D printing are scattered across manuals, forums and slicer documentation. Every failed print costs hours and material, and beginners repeat the same mistakes.

## How it works
- An autonomous agent collects reliable sources (manufacturers, design guides, slicer documentation), converts them to clean text and classifies them by topic.
- It writes a wiki of rules, each with its reliability, with indexes by topic, material and defect, and a report of what is missing after every update.
- With that base it designs and models the objects I print (Voxelab Aquila).

## Numbers
34 wiki pages, 30 sources, 7 materials documented (PLA, PETG, ABS, ASA, nylon, TPU, resin), 3 indexes.

## History
2024 StratoZero: 3D models described in words, with Claude driving Blender through MCP. 2025 AI 3D Print: content and a newsletter about 3D printing. 2026 3D Printing Master: the knowledge becomes a verified wiki and the agent designs with it.

## What it does not do
It does not download copyrighted models. It does not rewrite a rule without citing its source.

Project page: https://nervio-progetti.pages.dev/progetti/3d-printing-master/

---
The source code is private. If you want to know more, write to me: [LinkedIn](https://www.linkedin.com/in/alessiopassannante).

Alessio Passannante · [github.com/apassannante](https://github.com/apassannante)
