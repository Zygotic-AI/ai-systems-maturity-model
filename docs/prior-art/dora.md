# Comparison: DORA / DevOps maturity

Framework version or publication cited: DORA (DevOps Research and Assessment) metrics and capabilities, as popularized in *Accelerate* (Forsgren, Humble, Kim, 2018) and ongoing [DORA](https://dora.dev/) / Google Cloud publications.

Compared with: AI Systems Maturity Model 0.1.1.

Back to [prior-art front page](README.md). Definitions: [terms](../terms.md).

## What the framework is for

DORA research defines software delivery and operational performance metrics (for example deployment frequency, lead time for changes, change fail rate, time to restore) and correlates them with organizational capabilities. The goal is to improve software delivery performance.

## Unit of analysis

Software delivery and operations for a product or service team. Not a full [AI system](../terms.md#ai-system) span from prompt through agent orchestration unless the team defines delivery as that whole.

## Capability table

| Framework | AI-system | External Ys | Types separate | Fixed bars | Compounding | Changing demand | Isolation | Human-agent defects | Observation start | Risk program |
|-----------|-----------|-------------|----------------|------------|-------------|-----------------|-----------|---------------------|-------------------|--------------|
| DORA / DevOps | Partial | Yes | No | Partial | No | Partial | Partial | No | Partial | No |
| AI Systems Maturity Model | Yes | Yes | Yes | Yes | Yes | Yes | Yes | Yes | Yes | Partial |

**Notes.** "Partial" on AI-system: DORA targets software delivery systems, not prompt-only or agent-only shapes by default. "Partial" on fixed bars: DORA uses benchmark tiers, not identical level semantics across all shops like [D9](../../decisions/0009-weights-and-levels.md).

## Where it is stronger than this model

- Large-scale empirical basis for delivery performance metrics.
- Clear focus on deployment safety, restore time, and throughput for software teams.
- Mature benchmarking culture for CI/CD and operations.
- Does not require teams to adopt AI-specific vocabulary to improve delivery.

## Where this model is stronger for AI-system quality

- Scores AI-based wholes on [guidance volume](../terms.md#guidance-volume), rework, and [human touch](../terms.md#human-touch), not only deploy cadence ([D3](../../decisions/0003-whole-system-external-measurement.md), [D6](../../decisions/0006-lss-ys-and-ctps.md)).
- [Four system types](../terms.md#system-type) scored separately ([D14](../../decisions/0014-system-types-not-ladder.md)).
- [Changing demand](../terms.md#changing-demand) and [production isolation](../terms.md#production-isolation) as explicit dimensions on every type ([D4](../../decisions/0004-three-level-dimensions.md)).
- [Compounding performance](../terms.md#compounding-performance) required where [D13](../../decisions/0013-compounding-performance-levels.md) and [D20](../../decisions/0020-aps-compounding-and-operator-shift.md) require it (including APS Level 2 onward and system-owned compounding at APS Level 4).
- [Quick-start quiz](../quiz.md) for observation-only **Self-reported** placement ([D10](../../decisions/0010-quick-start-quiz.md), [D23](../../decisions/0023-adoption-prior-art-and-sop-boundary.md)).

## How a team can use both

Keep DORA (and DevOps capabilities) for how often you ship and how safely you deploy. Use this model to judge whether the AI layer inside production (agents, prompts, processes) meets the next quality gate.

## What this comparison does not claim

- High DORA performance does not imply Agent-Driven level 4 or 5.
- DORA metrics are not dropped in favor of a single "AI maturity score."
- No combined score across frameworks.

## Sources

- DORA program and metrics: https://dora.dev/
- Forsgren, N., Humble, J., & Kim, G. W. (2018). *Accelerate: The Science of Lean Software and DevOps*. IT Revolution Press.