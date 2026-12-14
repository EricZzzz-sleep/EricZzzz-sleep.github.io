---
title: HydroSpectre
summary: K-Dub Hacks 2026 (Track 1) — Geospatial digital twin of Lake Erie's nutrient and harmful-algal-bloom dynamics built on real NOAA/NASA observations and a 2-D transport model.
date: 2026-11-29
translationKey: project-hydrospectre
tags:
  - It's MyHack!
  - Hackathon
  - Simulation
  - FastAPI
links:
  - type: project
    url: https://csclub.uwaterloo.ca/~j49ni/hydrospectre/
    name: Live Demo
  - type: code
    url: https://github.com/ItsMyHack/HydroSpectre
  - type: custom
    url: https://github.com/ItsMyHack
    name: It's MyHack!
---

**HydroSpectre** (*"See the Invisible. Simulate the Future."*) was built for **K-Dub Hacks 2026 (Track 1, SDG 6.3)** with **[It's MyHack!](https://github.com/ItsMyHack)**.

## Key Features

- **Real observations + verifiable physics:** Combines real NOAA and NASA Lake Erie data with a 2-D advection-diffusion transport model to compare side-by-side nutrient treatment scenarios offline.
- **Resilient AI Commander:** Multi-tier LLM fallback chain (primary → backup/fallback → deterministic parser) with low-latency reasoning effort tuning, active health probing, and automatic endpoint stall pausing.
- **Role-based demo workflow:** One-click Analyst, Viewer, and Admin sample roles backed by a FastAPI + NumPy + SQLAlchemy API.

**Tech:** Python · FastAPI · NumPy · SQLAlchemy · React · Vite · Docker
