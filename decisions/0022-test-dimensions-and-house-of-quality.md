# D22: Component diagnostics, House of Quality ranking, and harness scope

| | |
|---|---|
| **Status** | decided |
| **Date** | 2026-12-26 |

## Decision

**Two layers:** Whole-system **Ys** set the claimed level on steady state, changing demand, and production isolation ([D3](0003-whole-system-external-measurement.md), [D4](0004-three-level-dimensions.md)). **Component** diagnostic tests (prompt, retrieval/memory, tool contract, gate, sandbox/isolation, orchestration) are **optional troubleshooting probes**. They explain a Y miss; they **never substitute for** and **never block** a whole-system level score ([D6](0006-lss-ys-and-ctps.md)).

**HoQ weights and gap filter:** Publish **`9 / 3 / 1`** as the [D5](0005-priority-defects-cost-speed.md) default House of Quality row weights (defect-class, cost-class, speed-class), aligned with [D19](0019-operational-definitions-and-scoring.md) fractional split **`0.60 / 0.30 / 0.10`**. When ranking a **level climb**, apply the **gap filter**: set **`W_i = 0`** for Ys that already pass the **next** level's bar. All **level gates** remain **fixed** ([D9](0009-weights-and-levels.md)); the filter affects improvement ranking only.

**Harness-measured scope:** **Harness-measured** requires instrumented **whole-system Ys only**, preserving [D3](0003-whole-system-external-measurement.md) external measurement. Component diagnostic telemetry may sit beside Ys and stays advisory. A harness is not required to run the full component matrix for the assurance label ([D11](0011-assurance-labels.md)).

**Memory prerequisite and release scope:** Keep **onboarding / context-loading** as the published prerequisite before **structured memory** in improvement sequencing. Ship **House of Quality** ranking together with **`v0.4.0` test dimensions** (component-to-system matrix and pick rules).

Straw man matrix, effort modifier, and worked climb: [Area 5 straw man](../docs/strawmen/05-test-dimensions-and-house-of-quality.md).

Related: [D3](0003-whole-system-external-measurement.md), [D4](0004-three-level-dimensions.md), [D5](0005-priority-defects-cost-speed.md), [D6](0006-lss-ys-and-ctps.md), [D9](0009-weights-and-levels.md), [D11](0011-assurance-labels.md), [D19](0019-operational-definitions-and-scoring.md).

## Why

[D3](0003-whole-system-external-measurement.md) scores the whole from the outside. Letting component passes lift a level would reward green unit tests while integration fails on live demand ([D9](0009-weights-and-levels.md)).

House of Quality turns [D6](0006-lss-ys-and-ctps.md) CTP columns into an ordered improvement queue under [D5](0005-priority-defects-cost-speed.md) priority. **`9 / 3 / 1`** matches the decimal default in [D19](0019-operational-definitions-and-scoring.md). The gap filter focuses rank on Ys that still miss the next bar without waiving disqualifying fails ([D9](0009-weights-and-levels.md)).

Harness scope stays on external Ys so assurance labels describe comparability of outcomes, not internal test coverage alone ([D11](0011-assurance-labels.md)).

Onboarding before structured memory reflects observed failure mode: memory unit tests pass while repeat-work guidance stays high until standing context loads are defined ([D6](0006-lss-ys-and-ctps.md)). Pairing HoQ with v0.4.0 test dimensions ships diagnosis and ranking in one release slice.