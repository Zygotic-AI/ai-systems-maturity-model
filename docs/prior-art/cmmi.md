# Comparison: CMMI

Framework version or publication cited: CMMI Institute, *Capability Maturity Model Integration* (CMMI), current v3.0 materials via [CMMI Institute](https://cmmiinstitute.com/) and [ISACA CMMI](https://www.isaca.org/resources/cmmi).

Compared with: AI Systems Maturity Model 0.1.1.

Back to [prior-art front page](README.md). Definitions: [terms](../terms.md).

## What the framework is for

CMMI helps organizations improve performance by building capability in processes across development, services, and supply management. It focuses on practices, institutionalization, and appraisal-based maturity or capability levels for process areas.

## Unit of analysis

Organization, program, or project process areas. Not a single running [AI system](../terms.md#ai-system) judged from live outcomes.

## Capability table

Same columns as the [front page](README.md#capability-table).

| Framework | AI-system | External Ys | Types separate | Fixed bars | Compounding | Changing demand | Isolation | Human-agent defects | Observation start | Risk program |
|-----------|-----------|-------------|----------------|------------|-------------|-----------------|-----------|---------------------|-------------------|--------------|
| CMMI | No | Partial | Partial | Yes | No | Partial | Partial | No | Partial | Partial |
| AI Systems Maturity Model | Yes | Yes | Yes | Yes | Yes | Yes | Yes | Yes | Yes | Partial |

**Notes.** CMMI "Partial" on external Ys: appraisal evidence includes outcomes, but the model is practice- and institutionalization-centric. "Partial" on types separate: CMMI has multiple constellations, not the four AI [system types](../terms.md#system-type) in [D14](../../decisions/0014-system-types-not-ladder.md).

## Where it is stronger than this model

- Breadth of organizational process areas (planning, configuration management, supplier management, governance).
- Established appraisal and benchmarking communities for enterprise process capability.
- Institutionalization criteria (how practices stick across the org).
- Explicit coverage of organizational quality and process risk management at program scale.

## Where this model is stronger for AI-system quality

- [Whole-system external measurement](../../decisions/0003-whole-system-external-measurement.md) of a named AI system, not only whether process areas exist ([D3](../../decisions/0003-whole-system-external-measurement.md)).
- Separate scores for Prompt-Driven, Process-Driven, Agent-Driven, and APS without a single combined ladder ([D14](../../decisions/0014-system-types-not-ladder.md)).
- [Human touch](../terms.md#human-touch) and [defect](../terms.md#defect) bars tied to claimed levels, including tight `HTR_ss_max` at Agent Level 4 and zero-touch at Agent Level 5 ([D5](../../decisions/0005-priority-defects-cost-speed.md), [D9](../../decisions/0009-weights-and-levels.md)).
- [Compounding performance](../terms.md#compounding-performance) and operator-transfer checks (`HCS`, `OTR`, Check C) for APS Level 4 ([D12](../../decisions/0012-terms-performance-compounding.md), [D20](../../decisions/0020-aps-compounding-and-operator-shift.md)).
- Five-minute [observation-only quiz](../quiz.md) for **Self-reported** placement ([D10](../../decisions/0010-quick-start-quiz.md), [D11](../../decisions/0011-assurance-labels.md), [D23](../../decisions/0023-adoption-prior-art-and-sop-boundary.md)).

## How a team can use both

Use CMMI to improve how the organization defines, trains, and audits process. Use this model to place one AI product or agent stack, find the first missed [gate](../terms.md#gate), and order improvements (defects, then cost, then speed) on that system ([D5](../../decisions/0005-priority-defects-cost-speed.md)).

## What this comparison does not claim

- CMMI appraisal level does not map 1:1 to Prompt-Driven or Agent-Driven levels.
- No certification equivalence between CMMI and this model.
- No combined score across frameworks.

## Sources

- CMMI Institute overview and v3.0 product pages: https://cmmiinstitute.com/
- ISACA CMMI resources: https://www.isaca.org/resources/cmmi