---
title: Exodus
summary: CIVIC Hack 2026 Winner — Interactive 3D map of Toronto explaining City Council decisions in plain language, with every supporting quote matched word for word against City records.
date: 2026-11-28
translationKey: project-exodus
tags:
  - It's MyHack!
  - Hackathon Winner
  - Civic Tech
  - 3D Map
links:
  - type: project
    url: https://csclub.uwaterloo.ca/~j49ni/exodus/
    name: Live Demo
  - type: code
    url: https://github.com/ItsMyHack/exodus
    name: GitHub Repo
  - type: custom
    url: https://github.com/ItsMyHack
    name: It's MyHack!
---

**Exodus** won **CIVIC Hack 2026** (challenge: *"Making municipal decisions easier to understand"*), built with **[It's MyHack!](https://github.com/ItsMyHack)**. It turns real City of Toronto agenda items into an approachable experience centered on three questions: **what is happening, where it is, and how to take part**.

## Key Features

- **Interactive 3D Toronto map:** Explore civic decisions across day, dusk, and night views with each proposed building rendered storey by storey beside existing structures, plus guided tours, WASD flying, and a driveable toy-car mode.
- **Build-time verbatim quote verification:** Every plain-language claim is linked to its exact quoted passage, official City source (report PDF or web page), and date. The build pipeline (`npm run data`) fails and refuses to publish if any quote cannot be found word for word in its source.
- **Clear decision stage tracking:** Separates staff advice, committee review, and final City Council votes, while surfacing only official public comment opportunities without fabricating deadlines.
- **Accessible & multilingual UI:** Supports English, Français, and 中文 interfaces, audio read-aloud, calendar export, ward lookup by address, and offline viewing.

**Tech:** React 19 · TypeScript · MapLibre GL · Vite · pdf.js · Cheerio
