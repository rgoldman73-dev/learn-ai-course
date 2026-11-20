---
title: Hands-on track: MIT How To Make (almost) Anything (MAS.863, Fall 2026)
---
# Hands-on track: MIT "How To Make (almost) Anything"

**What it is.** MIT MAS.863 / 4.140 / 6.9020 (Fall 2026), taught by Neil Gershenfeld at the Center for Bits and Atoms. It is a documented, week-by-week fabrication course: CAD, cutting, embedded programming, 3D scanning and printing, electronics design and production, machining, sensors, motors, machine design, molding, networking, and a final integrated project. The weekly notes are shared with [Fab Academy 2026](https://fabacademy.org/2026/classes/computer_design/index.html). [Course site](https://pub.cba.mit.edu/863.26/site/) · [Syllabus](https://pub.cba.mit.edu/863.26/site/file/app.html) · [Schedule](https://pub.cba.mit.edu/863.26/site/)

The reason it belongs in Learn AI at all is two 2026 recitations that the rest of the fabrication roadmap did not used to include: **[AI agents](https://pub.cba.mit.edu/863.26/site/recitations/AI/index.html)** (1 Oct) and **[Edge AI](https://pub.cba.mit.edu/863.26/site/recitations/edge_ai/)** (29 Oct, [code](https://forge.cba.mit.edu/erik.strand/embedded_ai)). The agents session includes Ric Fulop (MIT CBA) on agents that drive CAD, FEA and simulation — the model proposes, the tool scores — and a guest deck from Autodesk that we link but do not copy (all rights reserved). Edge AI is how you take a local model off the DGX Sparks and onto a microcontroller.

The full week-by-week hardware map, shop substitutes, and cost ranges live in the Robot Learning Path companion track at `content/tracks/htmaa.md` in the `robotics-learning` repo (local checkout: `/workspace/robotics-learning/content/tracks/htmaa.md`). It is on a local review branch until you approve a publish. Use that for every fabrication week. This page only maps the AI-relevant slices onto Learn AI modules.

> Honest limits: this is not an MIT enrollment, and you do not have a fab lab at home. Software and recitation weeks can be done on a Mac and the DGX Sparks; laser, large CNC, and molding need a makerspace or a send-out (see the robotics track). Fab Academy posts videos of the same weekly skills on a different calendar; the 2026 MAS.863 lectures are not a single public playlist. Autodesk's recitation slides are copyrighted; follow the official PDF. We link official pages instead of copying them.

## Week map (AI-relevant slices)

| When | Official item | Learn AI module |
|---|---|---|
| 1 Oct | [AI agents recitation](https://pub.cba.mit.edu/863.26/site/recitations/AI/index.html): Eitan (image-only slides), [Sayam Dhingra / Autodesk](https://pub.cba.mit.edu/863.26/site/recitations/AI/Sayam.pdf) (link only), [Ric Fulop, Agentic Engineering](https://pub.cba.mit.edu/863.26/site/recitations/AI/Ric.pdf) (CAD/FEA/CFD agents, scaling, sandboxed workflows) | [m07](#/module/m07), [m08](#/module/m08), [m17](#/module/m17) |
| 29 Oct | [Edge AI slides](https://pub.cba.mit.edu/863.26/site/recitations/edge_ai/) and [embedded_ai code](https://forge.cba.mit.edu/erik.strand/embedded_ai), in the same week as [input devices](https://fabacademy.org/2026/classes/input_devices/index.html) | [m26](#/module/m26), [m10](#/module/m10) |
| 11 Nov | [Mechanical](https://fabacademy.org/2026/classes/mechanical_design/index.html) and [machine design](https://fabacademy.org/2026/classes/machine_design/index.html): a machine with mechanism, actuation, automation, and a UI | [m29](#/module/m29) |
| 25 Nov | [Interface and application programming](https://fabacademy.org/2026/classes/interface_application_programming/index.html) | [m19](#/module/m19) |
| Dec | [System integration](https://fabacademy.org/2026/classes/system_integration/index.html) of the final project | [m31](#/module/m31); hardware integration is in the robotics track |

## Where it overlaps what you already have, and what's new

- **Already covered:** agent loops and tool use (m07, m08, m17), local models (m26), interfaces (m19), and agents in simulation (m29). Ric's recitation is a second look at m08, with a deterministic CAD/FEA tool as the scorer instead of a coding sandbox.
- **New here:** putting that loop on a physical board, and running a small model at the edge after you have prototyped it on the Sparks. Nothing else in Learn AI asks you to mill or order a PCB, read a sensor you designed, or move a motor.
- **Pairs with:** the [Frontier track (How2AI)](#/track/how2ai) for self-improving harnesses, and the Robot Learning Path for kinematics, sensors (EE259), force control, and the Month 6 / Month 7 hardware projects.

## A pace that fits

Two sittings for the recitations (agents, then Edge AI), then follow the robotics track if you want the rest of the making skills. Edge AI will make more sense after m26.

## Ask the course library

Official 2026 pages and recitation notes are indexed under `htmaa` in the private course RAG. Student write-ups and the Autodesk deck are not ingested:

```sh
/workspace/course-rag/search.py "agentic CAD FEA loop sandbox" -s htmaa
/workspace/course-rag/search.py "edge AI microcontroller" -s htmaa
/workspace/course-rag/search.py "KiCad schematic board production" -s htmaa
```
