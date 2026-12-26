# D17: Deferred items for later releases

| | |
|---|---|
| **Status** | open |
| **Date** | 2026-11-22 |

## Decision

These items are **not yet settled** and will be addressed in later releases:

1. **Per-domain acceptance criteria** for what counts as a defect.
2. **Model hardening** from adversarial review (summarized below; not fully folded into level tables yet).
3. **Top rows of the Agent and Process tables** that name a gate to a next level that does not exist yet.
4. **In-depth prior-art comparison**: a front page with a capability table and one-paragraph summaries, then one comparison page per framework.

## Why

v0.1.0 established process, decisions, and repository structure. These topics need workshop time and content without blocking the first release.

### Founding adversarial critiques (public summary)

The adversarial pass on early level tables surfaced four gaps the public model still defers but must not hide behind private transcripts:

1. **Re-baselining:** Scores treat performance as monotonic inside a fixed boundary. When the domain, constituents, or definition of success changes, teams must re-baseline. Otherwise rising guidance or defect trends can be environmental shift, not maturity.

2. **Human-learning confound:** Declining guidance on an Agent can reflect the human writing better prompts, not the agent improving. Learning-over-time claims need the same constituents and an external check, not prompt craft alone.

3. **Silent misalignment:** Especially in Autonomous Production, "true exception" and "new goal" are often human-defined. When definitions drift, the percentage of outcomes with no human action can rise while outcomes diverge from intent. Declining human action rate is necessary but not sufficient.

4. **Coordination fragility:** Coordination is not solved once early APS levels are reached. More agents and processes can increase coordination failures while autonomy metrics look better.

Related open framing: a **defect** still needs per-domain acceptance criteria; level tables may name gates past the top level until copy is corrected in a later change.

## Status update (2026-12-26)

Items **1** through **4** and the four adversarial critiques are addressed by [D18](0018-system-boundary-and-defects.md) through [D23](0023-adoption-prior-art-and-sop-boundary.md). This record keeps the original deferral list and critique summary; use D18-D23 for authoritative decisions.