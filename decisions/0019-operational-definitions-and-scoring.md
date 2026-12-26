# D19: Operational definitions, scoring floors, and top-row maintenance

| | |
|---|---|
| **Status** | decided |
| **Date** | 2026-12-26 |

## Decision

**Human Touch Rate (`HTR`) vs Defect Rate (`DR`):** **`HTR`** stays a separate **hard gate** from **`DR`**. Human-touch defects are never double-counted inside **`DR`**; single-Y attribution matches [D18](0018-system-boundary-and-defects.md). Agent-Driven **level 4** uses a tight **`HTR_ss_max`** allowance on steady state. **Zero-touch** (`HTR_ss_max = 0`) is reserved for Agent-Driven **level 5** only ([D9](0009-weights-and-levels.md), [D5](0005-priority-defects-cost-speed.md)).

**Provisional bars (`v0.3.0`):** Publish **`v0.3.0`** operational formulas together with **provisional fixed bars** for defects, human touch, and speed. Label those numeric limits **`v0.3.0 provisional`** until calibrated against scored shops. **Compute**, **token**, and **tool** cost bars remain **domain-calibrated** per shop before a level claim ([D7](0007-operational-definitions.md), [D9](0009-weights-and-levels.md)).

**Window floors and assurance labels:** Keep only the three assurance labels from [D11](0011-assurance-labels.md): **Self-reported**, **Harness-measured**, and **Externally audited**. **Self-reported** may use the lighter **10** steady-state completed-demand floor (always tagged **Self-reported**). **Harness-measured** and **Externally audited** use canonical **`W_ss`**: last **30** calendar days with minimum **20** completed steady-state demands. Changing-demand, isolation, and trend windows follow the same published frame as Area 2, with assurance-specific minimums where [D11](0011-assurance-labels.md) allows lighter evidence only for **Self-reported**.

**Top-row maintenance (resolves [D17](0017-deferred-open-items.md) item 3):** Adopt **Hold and compound** plus [D17](0017-deferred-open-items.md) maintenance checks on **every** system type's top row. Remove phantom gates to non-existent next levels (for example "level 6" on Agent-Driven or Process-Driven). Top rows describe how to keep the level and how compounding is checked, not a further maturity level ([D12](0012-terms-performance-compounding.md), [D13](0013-compounding-performance-levels.md)).

**Scoring stance (unchanged):** One whole system of one type from the outside ([D3](0003-whole-system-external-measurement.md)). Three dimensions per level ([D4](0004-three-level-dimensions.md)). Priority: defects, then cost (non-price before price), then speed ([D5](0005-priority-defects-cost-speed.md)). Level bars are pass/fail; weights rank improvements inside a level only ([D9](0009-weights-and-levels.md)).

Straw man formulas and worked scoring: [Area 2 straw man](../docs/strawmen/02-operational-definitions-and-scoring.md).

Related: [D4](0004-three-level-dimensions.md), [D5](0005-priority-defects-cost-speed.md), [D7](0007-operational-definitions.md), [D9](0009-weights-and-levels.md), [D11](0011-assurance-labels.md), [D13](0013-compounding-performance-levels.md), [D17](0017-deferred-open-items.md), [D18](0018-system-boundary-and-defects.md).

## Why

Merging touches into **`DR`** would hide the human-interaction bar and break [D5](0005-priority-defects-cost-speed.md) priority. Separate **`HTR`** gates match how Agent level 4 tightens touch rate while level 5 demands zero-touch ([D9](0009-weights-and-levels.md)).

Publishing formulas with explicitly provisional defect, touch, and speed bars lets shops score now while the community calibrates. Domain-calibrated compute and token bars reflect that waste and tool intensity differ by domain ([D7](0007-operational-definitions.md)).

Three labels only avoids Observed/Instrumented drift ([D11](0011-assurance-labels.md)). Lighter Self-reported floors lower the start bar without pretending a tally sheet is a harness. Canonical **`W_ss`** keeps Harness-measured and Externally audited comparable ([D3](0003-whole-system-external-measurement.md)).

Phantom "next level" copy on top rows sent readers to undefined levels. **Hold and compound** matches [D12](0012-terms-performance-compounding.md) and [D13](0013-compounding-performance-levels.md) at the top of each type and keeps re-baseline and human-learning maintenance visible ([D17](0017-deferred-open-items.md)).