# Prior-art comparison

This model does not replace CMMI, DORA, MLOps maturity models, enterprise AI maturity models, or the NIST AI Risk Management Framework. It scores **[AI system](../terms.md#ai-system) quality from the outside** ([D3](../../decisions/0003-whole-system-external-measurement.md), [D16](../../decisions/0016-repo-carries-all-context.md), [D23](../../decisions/0023-adoption-prior-art-and-sop-boundary.md)). Several prior-art items score organizations, delivery pipelines, risk programs, or ML platforms instead.

Compare capabilities without ranking unlike frameworks as one ladder ([D16](../../decisions/0016-repo-carries-all-context.md)).

## Capability table

Cell values: **Yes**, **Partial**, **No**, or **Different purpose**.

| Framework | AI-system | External Ys | Types separate | Fixed bars | Compounding | Changing demand | Isolation | Human-agent defects | Observation start | Risk program |
|-----------|-----------|-------------|----------------|------------|-------------|-----------------|-----------|---------------------|-------------------|--------------|
| [AI Systems Maturity Model](#ai-systems-maturity-model) | Yes | Yes | Yes | Yes | Yes | Yes | Yes | Yes | Yes | Partial |
| [CMMI](cmmi.md) | No | Partial | Partial | Yes | No | Partial | Partial | No | Partial | Partial |
| [DORA / DevOps](dora.md) | Partial | Yes | No | Partial | No | Partial | Partial | No | Partial | No |
| [MLOps maturity](mlops.md) | Partial | Partial | No | Partial | No | Partial | Yes | No | Partial | Partial |
| [Enterprise AI maturity](enterprise-ai.md) | Partial | No | No | Partial | No | Partial | Partial | No | Partial | Partial |
| [NIST AI RMF](nist-ai-rmf.md) | Partial | Partial | Different purpose | Different purpose | No | Partial | Partial | Partial | Partial | Yes |

**Column meanings**

| Column | What "Yes" means for this model |
|--------|----------------------------------|
| AI-system specific | Built to score AI-based systems, not generic IT or org process alone |
| Whole-system external Ys | Judges the running system from outcomes, not from the presence of practices alone |
| Types kept separate | Does not force one ladder or one combined score across unlike system shapes ([D14](../../decisions/0014-system-types-not-ladder.md)) |
| Fixed level bars | The meaning of a level is the same for every shop ([D9](../../decisions/0009-weights-and-levels.md)) |
| Compounding over time | Asks whether [e/e](../terms.md#ee-effectiveness-and-efficiency) keeps rising as new demand arrives ([D12](../../decisions/0012-terms-performance-compounding.md)) |
| Changing demand | Scores absorption of new goals, volume, and constraints ([D4](../../decisions/0004-three-level-dimensions.md)) |
| Production isolation | Scores test-and-promote off the live path ([D4](../../decisions/0004-three-level-dimensions.md)) |
| Human-agent defects | Treats disallowed human touches as quality misses against the claimed level ([D5](../../decisions/0005-priority-defects-cost-speed.md)) |
| Start by observation | A useful first placement needs no harness ([D10](../../decisions/0010-quick-start-quiz.md), [D11](../../decisions/0011-assurance-labels.md)) |
| Risk and governance | Covers organizational AI risk, rights, and compliance programs |

### AI Systems Maturity Model

**Partial** on risk: [defects](../terms.md#defect) and [isolation](../terms.md#production-isolation) touch operational risk, but this repo is not an AI risk-management program ([D23](../../decisions/0023-adoption-prior-art-and-sop-boundary.md)).

Compared with: AI Systems Maturity Model [0.1.1](../../VERSION).

## One-paragraph summaries

**[CMMI](cmmi.md).** CMMI is a process-maturity model for organizations and projects. It asks whether defined practices exist and how they are institutionalized. This model asks how an AI system behaves on outcomes: defects, guidance, isolation, and compounding. A shop can be CMMI-mature and still run Prompt-Driven level 1 work. Use CMMI when the question is organizational process capability. Use this model when the question is the quality of a specific AI system.

**[DORA / DevOps maturity](dora.md).** DORA measures software delivery performance (lead time, deployment frequency, change fail rate, recovery) and related capabilities. That is close in spirit to external measurement, and it is aimed at software delivery systems. This model borrows the habit of scoring from the outside, then applies it to AI systems whose main costs are often guidance, rework, and human rescue, not only deploy cadence. A team can have strong DORA numbers and still re-prompt every AI task. Keep DORA for delivery performance. Use this model for AI-system e/e.

**[MLOps maturity models](mlops.md).** Common MLOps ladders score how automated the ML lifecycle is: data, training, deploy, monitor. They are strong on pipeline automation. They usually treat a trained model in production as the unit. This model scores the whole AI system that does work, including prompt-driven and agent-driven shapes that never train a model. MLOps maturity can be a [CTP](../terms.md#ctp-critical-to-process) story inside the shop. This model stays on external Ys of the working system.

**[Gartner / enterprise AI maturity models](enterprise-ai.md).** Analyst enterprise AI maturity models typically score the organization: strategy, talent, data, operating model, and value at scale. They help executives compare programs. They do not place one agent stack at "Agent-Driven, level 2" from observed defects and guidance. Use enterprise models for portfolio and operating-model questions. Use this model when a team needs the next gate on a named system.

**[NIST AI RMF](nist-ai-rmf.md).** The NIST AI Risk Management Framework organizes how an organization maps, measures, manages, and governs AI risk. It is a risk and trust framework, not a maturity ladder for prompt, process, agent, or autonomous production quality. Isolation, defect bars, and [re-baselining](../terms.md#re-baselining) in this model can support a Measure or Manage activity, but they do not replace Govern. Use NIST AI RMF for risk program design. Use this model for system-level quality placement and improvement order.

## Standalone comparison pages

- [CMMI](cmmi.md)
- [DORA / DevOps maturity](dora.md)
- [MLOps maturity models](mlops.md)
- [Enterprise AI maturity models](enterprise-ai.md)
- [NIST AI Risk Management Framework](nist-ai-rmf.md)

Shared vocabulary: [terms](../terms.md). Public vs SOP boundary: [adoption-boundary](../adoption-boundary.md).