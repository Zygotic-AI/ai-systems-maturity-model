# D18: System boundary, defect classification, and demand catalog growth

| | |
|---|---|
| **Status** | decided |
| **Date** | 2026-12-26 |

## Decision

**System boundary (resolves [D8](0008-system-scope-test-open.md)):** Every human whose participation is required to make the outcome acceptable sits **inside** the system boundary. The customer who only states intent stays outside. An **Autonomous Production System (APS)** is scored as a whole at its outer boundary. Inner Prompt-Driven, Process-Driven, or Agent-Driven sub-systems do **not** have to pass the boundary test separately before the APS outer score is allowed. Inner systems may still be scored on their own boundaries when useful ([D14](0014-system-types-not-ladder.md)).

**Defect classification and refusals:** Severity tiers attach per domain pack. **S1** (critical) and **S2** (major) always count as defects. Each domain pack declares whether **S3** (minor) counts as a defect. Excluded S3 items must still be **logged** and must not be dropped from observability. A **correct** out-of-scope refusal counts as a pass. A **wrong** refusal (accepted demand refused, or wrong scope) counts as a defect on steady-state **DR** and, when the miss is on changing demand, on **ADR** ([D4](0004-three-level-dimensions.md), [D5](0005-priority-defects-cost-speed.md)).

**Single-Y attribution:** Each observed miss is attributed to exactly one gated Y. Outcome fails go to **DR** or **ADR**. Human touches go to **HTR**. Human touches are never also counted in the **DR** or **ADR** numerator for the same miss ([D5](0005-priority-defects-cost-speed.md)).

**Demand catalog growth and hashing:** **Acceptance hashing** is computed **per demand class** (intent class in the catalog). Adding a new intent class does not mutate existing classes' `acceptance_hash`, so existing classes do not trigger unintended **Trigger C** (acceptance criteria change) resets. When the catalog grows, **Trigger A** in the epoch rules governs re-baselining: domain shift fires if unseen volume share **`U >= 10%`** in the hardening window or total-variation mix distance **`D_mix >= 20%`**, or when a recorded environment change alters the scored population ([D17](0017-deferred-open-items.md), formalized in [D21](0021-adversarial-hardening-and-epochs.md)).

**Universal defect core:** A defect is any scored run, outcome, or required intervention that fails acceptance criteria for the claimed system, including a human touch scored against the claimed level ([D5](0005-priority-defects-cost-speed.md)). Per-domain packs use the published template shape; domain criteria say what "fail" means, level bars say how many fails the claimed level allows ([D9](0009-weights-and-levels.md)).

Straw man detail for workshop vocabulary: [Area 1 straw man](../docs/strawmen/01-system-boundary-and-defects.md).

Related: [D3](0003-whole-system-external-measurement.md), [D4](0004-three-level-dimensions.md), [D5](0005-priority-defects-cost-speed.md), [D8](0008-system-scope-test-open.md), [D14](0014-system-types-not-ladder.md).

## Why

[D8](0008-system-scope-test-open.md) left the "scored as a whole" test fuzzy. Without a clear boundary, teams could score arbitrary slices or hide weak integration behind partial scores. Treating in-boundary humans as constituents keeps human-touch and defect signals honest ([D3](0003-whole-system-external-measurement.md), [D5](0005-priority-defects-cost-speed.md)).

APS coordination failures appear only when parts run together. The outer APS boundary is the right score; requiring every inner type to pass first would block legitimate APS claims and encourage slice scoring ([D14](0014-system-types-not-ladder.md)).

S1/S2 always defect keeps harm and rework visible. Letting domains choose S3 counting matches materiality without hiding minor misses from logs. Refusal rules stop shops from exporting failures by mis-labeling in-scope demand as out of scope.

Per-class `acceptance_hash` prevents catalog growth from rewriting criteria for stable intent classes and triggering false epoch resets. Trigger A mix rules tie catalog growth to explicit re-baselining when demand mix materially shifts ([D4](0004-three-level-dimensions.md)).