# Per-system level pages

Each [system type](../terms.md#system-type) is scored on its own. There is no combined score across types ([D14](../../decisions/0014-system-types-not-ladder.md)).

Use the [Quick-Start Quiz](../quiz.md) for observation-only placement in about five minutes. Label every result with one [assurance label](../terms.md#assurance-label): **Self-reported**, **Harness-measured**, or **Externally audited**. A label tells readers how evidence was obtained. It is never a gate ([D11](../../decisions/0011-assurance-labels.md)).

Improvement order stays defects, then cost, then speed ([D5](../../decisions/0005-priority-defects-cost-speed.md)).

## The four types

| Type | Levels | Level page |
|------|--------|------------|
| Prompt-Driven | 4 | [prompt-driven.md](prompt-driven.md) |
| Process-Driven | 5 | [process-driven.md](process-driven.md) |
| Agent-Driven | 5 | [agent-driven.md](agent-driven.md) |
| Autonomous Production System (APS) | 4 | [autonomous-production-system.md](autonomous-production-system.md) |

Authoritative formulas and provisional numeric bars live in [`docs/specs/`](../specs/01-system-boundary-and-defects.md). These pages translate that material for operators.

## Shared vocabulary

- [Terms](../terms.md) defines [steady state](../terms.md#steady-state), [changing demand](../terms.md#changing-demand), [production isolation](../terms.md#production-isolation), [defect](../terms.md#defect), [human touch](../terms.md#human-touch), and [compounding performance](../terms.md#compounding-performance).
- [Architecture principles vs internal SOP](../adoption-boundary.md) keeps examples principle-shaped, not org runbooks ([D23](../../decisions/0023-adoption-prior-art-and-sop-boundary.md)).