# Comparison: Enterprise AI maturity models

Framework version or publication cited: Representative analyst **enterprise AI maturity** frameworks (for example Gartner's enterprise AI maturity and operating-model research). Exact titles vary by publication year; see [Gartner AI maturity research](https://www.gartner.com/en/information-technology/glossary/artificial-intelligence-maturity-model) and vendor-neutral summaries from public analyst overviews.

Compared with: AI Systems Maturity Model 0.1.1.

Back to [prior-art front page](README.md). Definitions: [terms](../terms.md).

## What the framework is for

Enterprise AI maturity models help executives and central AI functions assess how far the organization has moved on strategy, talent, data, governance, and scaled value from AI. They support portfolio prioritization and operating-model design.

## Unit of analysis

Organization or business unit. Not one named [AI system](../terms.md#ai-system) with fixed level bars per [system type](../terms.md#system-type).

## Capability table

| Framework | AI-system | External Ys | Types separate | Fixed bars | Compounding | Changing demand | Isolation | Human-agent defects | Observation start | Risk program |
|-----------|-----------|-------------|----------------|------------|-------------|-----------------|-----------|---------------------|-------------------|--------------|
| Enterprise AI maturity | Partial | No | No | Partial | No | Partial | Partial | No | Partial | Partial |
| AI Systems Maturity Model | Yes | Yes | Yes | Yes | Yes | Yes | Yes | Yes | Yes | Partial |

**Notes.** "Partial" on AI-system: enterprise models mention AI broadly but do not standardize Prompt vs Agent vs APS placement. "No" on external Ys at system level: emphasis is on capabilities and adoption, not defect rate on a single agent path ([D3](../../decisions/0003-whole-system-external-measurement.md)).

## Where it is stronger than this model

- Executive narrative for investment, talent, and center-of-excellence design.
- Portfolio view across many initiatives.
- Alignment with enterprise data and governance programs.
- Useful for "are we an AI-led organization?" questions.

## Where this model is stronger for AI-system quality

- Fixed [level](../terms.md#level) bars shared across shops ([D9](../../decisions/0009-weights-and-levels.md)).
- Separates [four system types](../terms.md#system-type) without a single ladder ([D14](../../decisions/0014-system-types-not-ladder.md)).
- Orders improvement: [defects](../terms.md#defect), then cost, then speed ([D5](../../decisions/0005-priority-defects-cost-speed.md)).
- Requires observable [compounding](../terms.md#compounding-performance) where decided, including APS Level 2+ and system-owned compounding at APS Level 4 ([D13](../../decisions/0013-compounding-performance-levels.md), [D20](../../decisions/0020-aps-compounding-and-operator-shift.md)).
- Delivers a [five-minute quiz](../quiz.md) output: type, level (**Self-reported**), first missed gate, top next move ([D10](../../decisions/0010-quick-start-quiz.md), [D23](../../decisions/0023-adoption-prior-art-and-sop-boundary.md)).

## How a team can use both

Use enterprise AI maturity for org-wide roadmaps and funding. Use this model when an engineering lead needs the next gate on one production agent or prompt workflow.

## What this comparison does not claim

- Enterprise "stage 4" does not map to Agent-Driven level 4.
- This model is not an executive operating-model assessment.
- No combined score across frameworks.

## Sources

- Gartner glossary and public AI maturity research (subscription content summarized at high level only): https://www.gartner.com/en/information-technology/glossary/artificial-intelligence-maturity-model
- Public secondary descriptions of enterprise AI maturity stages (use primary analyst sources when available inside your org).