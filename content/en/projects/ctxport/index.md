---
title: ctxport (Memoryport)
summary: Local-first migration of AI chat history and personal memory across 9+ AI assistants, with an MCP server and co-authored empirical study.
date: 2026-12-01
translationKey: project-ctxport
tags:
  - Memoryport
  - AI Memory
  - Python
  - MCP
links:
  - type: code
    url: https://github.com/Memoryport/ctxport
    name: GitHub Repo
  - type: project
    url: https://github.com/Memoryport
    name: Memoryport Org
  - type: pdf
    url: https://github.com/Memoryport/ctxport/blob/main/docs/paper/latex/main.pdf
    name: Research Paper
---

**ctxport** is an open-source, local-first migration tool from **[Memoryport](https://github.com/Memoryport)** that transfers AI chat history and personal memory across assistants without asking an LLM to produce a lossy summary. Built in Python (≥ 3.10) with **zero dependencies in the core**.

## Architecture

Instead of relying on an assistant to summarize itself, ctxport parses each platform's raw exports, local session files, or local databases read-only (copying databases to a temp folder first):

1. **Unified model** (`Conversation`, `Message`, `MemoryItem`) across 9+ platforms: ChatGPT, Claude.ai, Claude Code, Codex (CLI / IDE / app), Gemini CLI, Gemini web, Google Antigravity, Cherry Studio, Chatbox, and generic OpenAI-style formats.
2. **Local SQLite index** (`~/.ctxport/ctxport.db`) with **FTS5 trigram full-text search** that works for CJK text without word splitting.
3. **Memory extraction & review** via deterministic rules or an optional local LLM, exported in each target platform's native format (`CLAUDE.md`, `AGENTS.md`, `GEMINI.md`, ChatGPT/Claude memory imports, etc.).
4. **Built-in MCP server** so any MCP-compatible client can directly search your entire local history.

## Research Paper

**Where Personal Memory Is Lost Between AI Assistants: a Structured Memory That Recalls More, and Wins When the Budget Allows**
*Ray Tian & Eric Zuo (University of Waterloo)*

We decompose end-to-end accuracy after assistant migration into three exact loss stages — **extraction**, **budget**, and **reading** — and evaluate a coverage-checked hierarchical distillation method (`CHMD`) across five pre-registered studies on held-out synthetic personas, the last two publicly time-stamped before their data existed, with comparisons on LoCoMo and LongMemEval. In the final study (100 new personas, 4,000-character budget), the budget-adaptive structured memory outperforms LLM summaries by **+5.3 pp** on symmetric score (*p* = 0.003, 95% CI [+1.9, +8.7]) and **+5.5 pp** on accuracy with the same wrong-answer rate.

**Tech:** Python · SQLite FTS5 · MCP · Browser Extension · LaTeX / Pre-registered Benchmarks
