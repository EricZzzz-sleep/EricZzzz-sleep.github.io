---
title: DataNexus
summary: K-Dub Hacks 2026 Winner (Track 2) — Turns small manufacturers' web pages, PDF spec sheets, and spreadsheets into source-traced structured product records.
date: 2026-11-29
translationKey: project-datanexus
tags:
  - It's MyHack!
  - Hackathon Winner
  - Full-stack
  - FastAPI
links:
  - type: project
    url: https://csclub.uwaterloo.ca/~j49ni/datanexus/
    name: Live Demo
  - type: code
    url: https://github.com/ItsMyHack/DataNexus
  - type: custom
    url: https://github.com/ItsMyHack
    name: It's MyHack!
---

**DataNexus** won **K-Dub Hacks 2026 (Track 2: "Your Data, Working for You")** as part of **[It's MyHack!](https://github.com/ItsMyHack)**'s podium sweep.

## Architecture & Highlights

- **Multi-format ingestion & sandboxed parsing:** Ingests web pages (via an SSRF-safe fetcher), PDF spec sheets, CSV/XLSX spreadsheets, DOCX files, and images through a resource-limited subprocess (`pdfplumber`, `openpyxl`, `python-docx`, `BeautifulSoup`, `rapidocr-onnxruntime`).
- **Source provenance on every field:** Every extracted product attribute links directly back to the exact PDF page, spreadsheet row, or HTML element it came from.
- **Human-in-the-loop conflict resolution:** Reviewers inspect conflicting values side by side and record a written rationale before anything is exported.
- **Event-driven pipeline & guided demo:** Bounded worker pool with persisted job events (SSE + polling), interactive graph inspection (`@xyflow/react`), and a deterministic rule-based fallback when AI is disabled.

**Tech:** React 18 · TypeScript · Tailwind CSS · TanStack Query · FastAPI · SQLAlchemy · SQLite / PostgreSQL · RapidOCR · Docker
