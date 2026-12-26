# D21: Adversarial hardening, coordination gates, and epoch cooldown

| | |
|---|---|
| **Status** | decided |
| **Date** | 2026-12-26 |

## Decision

This record folds the four founding adversarial critiques from [D17](0017-deferred-open-items.md) into operational rules. Hardening gates are **conjunctive** with existing level bars ([D9](0009-weights-and-levels.md), [D5](0005-priority-defects-cost-speed.md)).

**Silent misalignment ([D17](0017-deferred-open-items.md) Critique 3):** When audit coverage **`C < 1.0`** on the required stratified sample, **hard-cap APS at Level 2**. Block **Agent Level 5** and **Process Level 5** unattended claims (for example guidance near zero or human intervention trending down) until coverage is complete. Declining human-action rate is recorded but cannot raise those levels while coverage is short.

**Coordination fragility ([D17](0017-deferred-open-items.md) Critique 4):** The four coordination Ys **`HDR`**, **`DLR`**, **`CAR`**, and **`CRA`** with **provisional level bars** are **mandatory level gates** for all **APS Level 2+** systems. For **Process-Driven (Level 3+)** and **Agent-Driven (Level 3+)**, apply the same four Ys **only when multiple coordinating actors or processes exist**; skip vacuous handoff gates on single-actor systems where handoff totals are not applicable ([D14](0014-system-types-not-ladder.md), [D3](0003-whole-system-external-measurement.md)).

**Re-baselining and post-reset cooldown ([D17](0017-deferred-open-items.md) Critique 1):** Performance trends and compounding gates are valid only inside one recorded **baseline epoch**. Triggers include domain shift (**Trigger A**: **`U >= 10%`** unseen volume or **`D_mix >= 20%`** mix shift, per [D18](0018-system-boundary-and-defects.md)), constituent swap (**Trigger B**), and acceptance change (**Trigger C**, with per-class hashing from [D18](0018-system-boundary-and-defects.md)). After a valid reset, require **3 consecutive scoring windows** inside the new epoch before **trend or compounding gates** can pass (labeled **provisional** alongside [D19](0019-operational-definitions-and-scoring.md) bars). **Point-in-time** rates that do not need a slope may be claimed immediately inside the new epoch when bars are met.

**Human-learning confound ([D17](0017-deferred-open-items.md) Critique 2):** System-owned compounding uses **`HCS`**, **`OTR`**, and **Check C** from [D20](0020-aps-compounding-and-operator-shift.md). **`SLS = 1`** is required for system-owned compounding claims at APS Level 4 and for compounding at Prompt 3+, Process 4+, and Agent 3+ where [D13](0013-compounding-performance-levels.md) requires it. APS Levels 2-3 may record human-assisted compounding without **`SLS = 1`**.

Straw man formulas, epoch fields, and audit checks: [Area 4 straw man](../docs/strawmen/04-adversarial-hardening.md).

Related: [D3](0003-whole-system-external-measurement.md), [D4](0004-three-level-dimensions.md), [D17](0017-deferred-open-items.md), [D18](0018-system-boundary-and-defects.md), [D19](0019-operational-definitions-and-scoring.md), [D20](0020-aps-compounding-and-operator-shift.md).

## Why

Without epoch discipline, guidance and defect trends reflect domain or constituent change, not maturity ([D17](0017-deferred-open-items.md)). Per-class acceptance hashing ([D18](0018-system-boundary-and-defects.md)) and Trigger A thresholds make catalog growth explicit. Cooldown windows stop instant "improvement" claims right after a reset while still allowing immediate point-in-time bar checks ([D19](0019-operational-definitions-and-scoring.md)).

Human craft and silent misalignment can inflate levels while outcomes drift ([D17](0017-deferred-open-items.md)). Coverage caps and **`SMR`** audits address unattended claims; capping APS at Level 2 when **`C < 1.0`** forces audit before high unattended APS claims.

Coordination metrics can worsen while autonomy looks better ([D17](0017-deferred-open-items.md)). Mandatory coordination Ys on APS 2+ keep integration visible. Skipping vacuous gates on single-actor Process and Agent systems avoids scoring handoffs that do not exist ([D3](0003-whole-system-external-measurement.md)).

Unified operator-transfer vocabulary with [D20](0020-aps-compounding-and-operator-shift.md) keeps one external check for the human-learning confound.