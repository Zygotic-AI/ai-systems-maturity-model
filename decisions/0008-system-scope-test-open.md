# D8: Test for what counts as a system

| | |
|---|---|
| **Status** | open |
| **Date** | 2026-11-22 |

## Decision

The test for what counts as a system ("scored as a whole") is too fuzzy today. We will define the **dimensions and capabilities** that scope what we test. This is to be workshopped; no final rule yet.

## Why

The founding example ("scored as a whole the way one agent product vs another can be scored") was too fuzzy. Richard asked for a workshop definition: observable boundaries, demand as intent, outcomes against acceptance criteria, and scoring on steady state, response to changing demand, and isolation. Until that is written, teams could score arbitrary slices or hide weak integration behind partial scores.

## Status update (2026-12-26)

Boundary rules, in-boundary humans, APS outer scoring, defect classification, refusals, and per-class acceptance hashing are **decided** in [D18](0018-system-boundary-and-defects.md). This record keeps the original open framing; use D18 for the authoritative rule.