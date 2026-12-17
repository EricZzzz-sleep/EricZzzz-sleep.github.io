---
title: LEAN-Lab
summary: Lean 4 formalization of the University of Waterloo's MATH 147 (Calculus 1, Advanced Level) on top of Mathlib, covering 121 theorem statements across 7 chapters. Work in progress.
date: 2026-12-14
translationKey: project-lean-lab
tags:
  - Lean 4
  - Mathlib
  - Formal Verification
  - Mathematics
links:
  - type: code
    url: https://github.com/EricZzzz-sleep/LEAN-Lab
    name: GitHub Repo
---

**LEAN-Lab** formalizes the results from the University of Waterloo's **MATH 147** (Calculus 1, Advanced Level) lecture notes in **Lean 4**, built on [Mathlib](https://github.com/leanprover-community/mathlib4).

## What's covered

The repository states **121 theorems**, each tagged with its number from the notes, across seven chapters:

1. Logic, induction, and the axioms of the real numbers
2. Completeness: supremum, infimum, the Archimedean property, and density
3. Sequences
4. Functions and limits of functions
5. Continuity
6. Differentiation
7. Taylor's theorem and Newton's method

## Status

This is a work in progress. Every statement starts as a `sorry` placeholder, and I am working through the proofs one at a time, starting with Chapter 1: the irrationality of the square root of 2, the principle of mathematical induction, the triangle inequality, and Bernoulli's inequality.

**Tech:** Lean 4 · Mathlib · Lake · GitHub Actions
