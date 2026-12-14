---
title: CivicVerse
summary: K-Dub Hacks 2026 Winner — Community portal for St. Jacobs (Woolwich, Region of Waterloo) with an interactive map, grounded AI assistant, and live resident-to-staff issue console.
date: 2026-11-29
translationKey: project-civicverse
tags:
  - It's MyHack!
  - Hackathon Winner
  - Civic Tech
  - FastAPI
links:
  - type: project
    url: https://csclub.uwaterloo.ca/~j49ni/civicverse/
    name: Live Demo
  - type: code
    url: https://github.com/ItsMyHack/CivicVerse
  - type: custom
    url: https://github.com/ItsMyHack
    name: It's MyHack!
---

**CivicVerse** won at **K-Dub Hacks 2026** as part of **[It's MyHack!](https://github.com/ItsMyHack)**'s 1st/2nd/3rd sweep. It is a community portal prototype for **St. Jacobs** in the Township of Woolwich (Region of Waterloo, Ontario).

## Key Features

- **Resident experience:** Interactive map of local places, services, and events; a grounded municipal concierge assistant; and non-emergency issue reporting with live status updates.
- **Dual-session live demo:** A split-screen `/live-demo` mode runs independent resident and staff server sessions side by side in one window, advancing a guided walkthrough on real API and live-update events.
- **Resilient AI call chain:** Primary LLM (with strict timeout) → fallback provider → deterministic rules, with per-session quota controls and transparent model attribution on every response.
- **Role-enforced backend:** FastAPI + SQLAlchemy backend with per-pane session & CSRF cookies, origin allowlisting, and SQLite/PostgreSQL support.

**Tech:** TypeScript · React · Vite · FastAPI · SQLAlchemy · SQLite / PostgreSQL · Docker
