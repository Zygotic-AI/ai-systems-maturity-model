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

Early tables only described steady-state work. Adversarial review showed maturity also depends on how the system absorbs **dynamically changing demands** (new capability, constraint, environment, goal, or interface) and whether it can **isolate, test, learn, and promote** before production impact. Immature systems only have production; mature ones mature change off the live path, with less human scaffolding at higher levels. Higher levels are defined partly by a smaller or zero CTQ penalty when demands change, not only by less guidance on known work.