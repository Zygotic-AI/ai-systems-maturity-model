# Comparison: NIST AI Risk Management Framework

Framework version or publication cited: National Institute of Standards and Technology (2023). *Artificial Intelligence Risk Management Framework (AI RMF 1.0)*. NIST AI 100-1. https://www.nist.gov/itl/ai-risk-management-framework

Compared with: AI Systems Maturity Model 0.1.1.

Back to [prior-art front page](README.md). Definitions: [terms](../terms.md).

## What the framework is for

The NIST AI RMF helps organizations manage risks to individuals, organizations, and society associated with AI systems. It organizes activities into **Govern**, **Map**, **Measure**, and **Manage** functions for trustworthy and responsible AI.

## Unit of analysis

Organizational AI risk management program and the AI systems within scope of that program. It is not a per-type quality ladder for prompt, process, agent, or APS levels.

## Capability table

| Framework | AI-system | External Ys | Types separate | Fixed bars | Compounding | Changing demand | Isolation | Human-agent defects | Observation start | Risk program |
|-----------|-----------|-------------|----------------|------------|-------------|-----------------|-----------|---------------------|-------------------|--------------|
| NIST AI RMF | Partial | Partial | Different purpose | Different purpose | No | Partial | Partial | Partial | Partial | Yes |
| AI Systems Maturity Model | Yes | Yes | Yes | Yes | Yes | Yes | Yes | Yes | Yes | Partial |

**Notes.** "Different purpose" on types separate and fixed bars: AI RMF is a risk framework, not a maturity ladder with fixed quality level semantics ([D16](../../decisions/0016-repo-carries-all-context.md)). "Partial" on human-agent defects: RMF addresses human-AI interaction risks; this model counts disallowed touches as [defects](../terms.md#defect) against a claimed [level](../terms.md#level) ([D5](../../decisions/0005-priority-defects-cost-speed.md)).

## Where it is stronger than this model

- Comprehensive vocabulary for AI risks (bias, security, privacy, societal impacts).
- Govern function for policies, culture, and accountability.
- Alignment with U.S. federal and international AI governance conversations.
- Measure and Manage activities for organizational risk metrics and controls.

## Where this model is stronger for AI-system quality

- Places a named system on Prompt-Driven, Process-Driven, Agent-Driven, or APS levels from observable gates ([D14](../../decisions/0014-system-types-not-ladder.md)).
- [Whole-system external Ys](../../decisions/0003-whole-system-external-measurement.md) with improvement order defects, cost, speed ([D3](../../decisions/0003-whole-system-external-measurement.md), [D5](../../decisions/0005-priority-defects-cost-speed.md)).
- [Production isolation](../terms.md#production-isolation) and [changing demand](../terms.md#changing-demand) as scored dimensions ([D4](../../decisions/0004-three-level-dimensions.md)).
- [Compounding performance](../terms.md#compounding-performance) and operator-transfer vocabulary (`HCS`, `OTR`, Check C) at APS Level 4 ([D12](../../decisions/0012-terms-performance-compounding.md), [D20](../../decisions/0020-aps-compounding-and-operator-shift.md)).
- [Re-baselining](../terms.md#re-baselining) when domain or constituents change ([D17](../../decisions/0017-deferred-open-items.md)).
- Public [prior-art](../prior-art/README.md) and [SOP boundary](../adoption-boundary.md) without shipping runbooks ([D23](../../decisions/0023-adoption-prior-art-and-sop-boundary.md)).

## How a team can use both

Use NIST AI RMF to design and audit the organizational risk program. Use this model in **Measure** or **Manage** threads when a team needs a concrete quality placement and next gate for one AI system in production.

## What this comparison does not claim

- Completing AI RMF activities does not certify Agent-Driven level 5.
- This model does not replace legal, privacy, or safety compliance programs.
- No combined score across frameworks.

## Sources

- NIST (2023). Artificial Intelligence Risk Management Framework (AI RMF 1.0), NIST AI 100-1: https://www.nist.gov/itl/ai-risk-management-framework
- NIST AI RMF Playbook (companion resource): https://www.nist.gov/itl/ai-risk-management-framework/ai-rmf-playbook