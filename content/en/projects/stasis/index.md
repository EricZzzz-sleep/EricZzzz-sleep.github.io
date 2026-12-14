---
title: Stasis
summary: K-Dub Hacks 2026 Winner (Track 3) — "Don't organize. Just dump." Gets small manufacturers audit-ready for ISO 9001 from messy, unstructured shop-floor files.
date: 2026-11-29
translationKey: project-stasis
tags:
  - It's MyHack!
  - Hackathon Winner
  - Full-stack
  - AI Workflow
links:
  - type: project
    url: https://csclub.uwaterloo.ca/~j49ni/stasis/
    name: Live Demo
  - type: code
    url: https://github.com/ItsMyHack/Stasis
  - type: custom
    url: https://github.com/ItsMyHack
    name: It's MyHack!
---

**Stasis** won **K-Dub Hacks 2026 (Track 3: "Audit-Ready, Faster")** as part of **[It's MyHack!](https://github.com/ItsMyHack)**'s 1st/2nd/3rd podium sweep.

## How It Works

Small manufacturers preparing for ISO 9001:2015 certification rarely have neatly filed binders — their evidence lives in photos of shop travelers, emails, spreadsheets, phone notes, and floor walk-through videos.

- **Unstructured intake:** Staff drop raw files directly into an inbox without pre-sorting.
- **Clause mapping & gap detection:** An agent maps submissions to ISO 9001:2015 clauses, flags missing evidence, drafts gap-filling documents, and routes targeted follow-up questions to named employees.
- **Human accountability:** Role-based accounts (Admin / ISO consultant, Client owner, Shop supervisor) enforce review and sign-offs with a complete audit log and salted scrypt / HttpOnly cookie sessions.
- **Offline-capable & self-contained:** Runs on Node's built-in `node:sqlite` (WAL mode) with deterministic heuristic fallback when no LLM API key is configured.

**Tech:** TypeScript · Node.js (`node:sqlite`) · Express · Zod · unpdf · ffmpeg · Docker
