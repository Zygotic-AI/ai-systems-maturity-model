# D4: Three dimensions per level

| | |
|---|---|
| **Status** | decided |
| **Date** | 2026-11-22 |

## Decision

Each maturity level is judged on three dimensions:

1. **Steady state** - how the system behaves under normal, ongoing demand.
2. **Response to changing demand** - kept general so it covers volume shifts, new task types, and other realistic change.
3. **Production isolation** - ability to isolate, test, learn, and promote before production impact. Higher levels do this with less human scaffolding.

## Why

These three dimensions separate everyday reliability, adaptability, and safe delivery discipline. Together they describe whether a level is real in production, not only in a demo.

## Source

Founding conversation (`source/2026-11-21-founding-conversation-richard-grok.md`).