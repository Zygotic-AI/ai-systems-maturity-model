# D3: Measure whole systems from the outside

| | |
|---|---|
| **Status** | decided |
| **Date** | 2026-11-22 |

## Decision

We measure a **whole system**, judged from the outside. Four system types apply:

- **Prompt-Driven System** (4 levels)
- **Process System** (5 levels)
- **Agent System** (5 levels)
- **Autonomous Production System (APS)** (4 levels, possibly 5; see [D13](0013-compounding-performance-levels.md))

Constituents (memory, harness, model, tools) are **levers** that move a system. They are not separate things we score. Level counts are not fixed forever; they may change as we learn.

## Why

The goal is to compare whole systems (one agent stack vs another, one process stack vs another) and to re-score after changing a constituent or after more runs on the same domain. If it cannot be scored as one unit from the outside, it is not a component in this model. Memory, harness, model choice, tools, and state are levers you pull to move the score, not peer components. Level counts follow natural jumps in capability and declining guidance, not a fixed number of five steps everywhere.