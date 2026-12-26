# Comparison: MLOps maturity models

Framework version or publication cited: Widely cited Google Cloud *MLOps: Continuous delivery and automation pipelines in machine learning* (levels 0-2 framing) and industry MLOps maturity ladders; see [Google Cloud MLOps documentation](https://cloud.google.com/architecture/mlops-continuous-delivery-and-automation-pipelines-in-machine-learning).

Compared with: AI Systems Maturity Model 0.1.1.

Back to [prior-art front page](README.md). Definitions: [terms](../terms.md).

## What the framework is for

MLOps maturity models describe how automated and repeatable the ML lifecycle is: data management, training, deployment, monitoring, and retraining. They aim to reduce manual steps and operational risk around models in production.

## Unit of analysis

ML pipeline, model, or platform. Often a trained model plus serving and monitoring stack. Rarely the full prompt-driven or multi-agent [AI system](../terms.md#ai-system) unless the shop defines MLOps as that whole.

## Capability table

| Framework | AI-system | External Ys | Types separate | Fixed bars | Compounding | Changing demand | Isolation | Human-agent defects | Observation start | Risk program |
|-----------|-----------|-------------|----------------|------------|-------------|-----------------|-----------|---------------------|-------------------|--------------|
| MLOps maturity | Partial | Partial | No | Partial | No | Partial | Yes | No | Partial | Partial |
| AI Systems Maturity Model | Yes | Yes | Yes | Yes | Yes | Yes | Yes | Yes | Yes | Partial |

**Notes.** "Partial" on external Ys: MLOps emphasizes pipeline metrics and model performance, not necessarily end-to-end task outcomes with human rescue counted as [defects](../terms.md#defect) ([D5](../../decisions/0005-priority-defects-cost-speed.md)).

## Where it is stronger than this model

- Depth on data versioning, training pipelines, model registry, and monitoring for ML services.
- Clear staging and promotion patterns for model artifacts (strong [production isolation](../terms.md#production-isolation) story for models).
- Industry patterns for drift detection and retraining triggers.
- Fits teams whose primary artifact is a deployed model.

## Where this model is stronger for AI-system quality

- In-scope systems include prompt-driven and agent-driven work that never trains a model ([D2](../../decisions/0002-ai-based-systems-scope-only.md), [D14](../../decisions/0014-system-types-not-ladder.md)).
- Judges the running whole from outside [Ys](../terms.md#y-quality-metric) ([D3](../../decisions/0003-whole-system-external-measurement.md)).
- Treats disallowed [human touches](../terms.md#human-touch) as defects at claimed Agent levels ([D5](../../decisions/0005-priority-defects-cost-speed.md), [D9](../../decisions/0009-weights-and-levels.md)).
- Asks for [compounding performance](../terms.md#compounding-performance) on new demand types (`A_k` absorption cost series) and APS operator transfer (`HCS`, `OTR`, Check C) ([D12](../../decisions/0012-terms-performance-compounding.md), [D20](../../decisions/0020-aps-compounding-and-operator-shift.md)).
- [Three assurance labels](../terms.md#assurance-label) only; labels never gate access ([D11](../../decisions/0011-assurance-labels.md)).

## How a team can use both

Use MLOps maturity to harden how models are built, deployed, and monitored. Use this model to score whether the AI system doing customer work (including retrieval, agents, and prompts around those models) meets the next gate.

## What this comparison does not claim

- MLOps level 2 does not equal APS Level 4.
- This model does not prescribe a specific MLOps toolchain.
- No combined score across frameworks.

## Sources

- Google Cloud architecture: MLOps continuous delivery and automation pipelines: https://cloud.google.com/architecture/mlops-continuous-delivery-and-automation-pipelines-in-machine-learning
- Sculley, D. et al. (2015). Hidden Technical Debt in Machine Learning Systems. NeurIPS. (context for ML production systems)