# Process-Driven levels

Work follows defined steps. People or the AI execute those steps ([system type](../terms.md#system-type), [quiz](../quiz.md)).

## When this type applies

- Steps are documented and repeatable.
- The scored unit is the whole process from demand to accepted outcome ([Area 1](../specs/01-system-boundary-and-defects.md)).
- **Multi-actor:** When multiple coordinating processes or actors exist, coordination Ys `HDR`, `DLR`, `CAR`, and `CRA` are mandatory from **Level 3** upward ([Area 4](../specs/04-adversarial-hardening.md)). On a **single-actor** process with no handoffs (`H_total = 0`), record `HDR = n/a` and skip vacuous coordination gates.

## How to score it

1. **Boundary** and **three dimensions** same as all types ([D4](../../decisions/0004-three-level-dimensions.md), [Area 1](../specs/01-system-boundary-and-defects.md)).
2. **Measurement priority:** defects, then cost, then speed ([D5](../../decisions/0005-priority-defects-cost-speed.md)).
3. **Assurance labels** never gate the level ([D11](../../decisions/0011-assurance-labels.md)).
4. **Windows (`v0.3.0 provisional`):** `W_ss` (30 days; 10 demands Self-reported / 20 harness), `W_cd`, `W_iso`, `W_tr` as in [Area 2](../specs/02-operational-definitions-and-scoring.md).
5. **Compounding:** Required from **Level 4** ([D13](../../decisions/0013-compounding-performance-levels.md)). Level 5 "improves from its own outcomes" requires `SLS = 1` ([Area 4](../specs/04-adversarial-hardening.md)).
6. **Audit coverage (`C`):** For **Level 5** claims that cite unattended outcomes or human intervention trending down, `C >= 1.0` on the fixed stratified audit sample. If `C < 1.0` while unattended outcomes exist, **Level 5 cannot be claimed** ([Area 4 Critique 3](../specs/04-adversarial-hardening.md)).

## Level overview

| Level | Steady state | Changing demand | Production isolation | Next gate |
|-------|--------------|-----------------|----------------------|-----------|
| 5 | Improves from own outcomes; intervention low; quality holds or rises | New demand types with smaller adaptation penalty than Level 4 | Level 5 `IE` bar | **Hold and compound** |
| 4 | Detects and routes its own failures; intervention trend down | Recurring failure classes cheaper to absorb | Detect, contain, promote with less scaffolding | Bars for Level 5 plus `SLS = 1` for learning claims |
| 3 | End-to-end with few manual hand-offs | Written routes for known shifts | Shadow or side testing before live router changes | Coordination row plus Level 4 bars |
| 2 | Same inputs give consistent outputs | Patch may not reuse | Mixed isolation | Bars for Level 3 |
| 1 | Documented steps; humans execute most | Re-plan and hand off on new demand | Live path common | Bars for Level 2 |

## Level 5: Hold and compound

- **Steady state:** Human intervention rate trends down; outcome quality holds or rises ([README](../../README.md)).
- **Changing demand:** Smaller `AdaptationPenalty` than Level 4.
- **Production isolation:** Meets Level 5 `IE_min`.
- **Next gate:** **Hold and compound.** Keep bars; show compounding on successive new demand types.
- **Maintenance:** Re-baseline on constituent or acceptance changes; confirm improvement is in the process, not only a human editor tuning steps (`SLS = 1`).
- **Unattended claims:** If the process cites near-zero routine human action, `SMR <= 0.05`, drift checks pass, and **`C >= 1.0`** ([Area 4](../specs/04-adversarial-hardening.md)). `C < 1.0` blocks Level 5 unattended claims.

## Coordination gates (Level 3+, multi-actor)

Provisional maxima (`v0.3.0 provisional` with Area 2 bars). All four must pass conjunctively ([D21](../../decisions/0021-adversarial-hardening-and-epochs.md)).

| Claim | `HDR` max | `DLR` max | `CAR` max | `CRA` max |
|-------|-----------|-----------|-----------|-----------|
| Process 3 | 0.10 | 0.05 | 0.05 | 1.50 |
| Process 4 | 0.05 | 0.02 | 0.02 | 1.25 |
| Process 5 | 0.02 | 0.01 | 0.01 | 1.10 |

Non-degradation vs epoch `W0` on `W_hard` can block a level **increase** even when point bars pass ([Area 4](../specs/04-adversarial-hardening.md)).

## Levels 1-4 (signals)

| Level | Observable signals ([README](../../README.md), [quiz](../quiz.md)) |
|-------|---------------------------------------------------------------------|
| 1 | Steps written (S1); humans run most steps |
| 2 | Consistent usable output on same inputs (S3) |
| 3 | Few manual hand-offs (S2, S4); failures routed by system (S5) when claiming 4 |
| 4 | Recurring failure classes need less intervention (S6); compounding required |

**Compounding at 4+:** Human intervention trend declining with outcome quality held; `SLS = 1` when attributing learning to the system.

## Key metrics

| Y | Role |
|---|------|
| `DR`, `ADR`, `HTR` | Defect class; `HTR` is separate from `DR` |
| `IE`, `EscapeRate` | Production isolation |
| `HDR`, `DLR`, `CAR`, `CRA` | Coordination (multi-actor, L3+) |

Formulas: [Area 2](../specs/02-operational-definitions-and-scoring.md), coordination: [Area 4 §Critique 4](../specs/04-adversarial-hardening.md).

## Common moves to the next level

From [House of Quality](../specs/05-test-dimensions-and-house-of-quality.md) (prerequisite: **onboarding / context-loading** before **structured memory**):

| Target | High-impact CTPs |
|--------|------------------|
| L1 → L2 | Document real step order; freeze inputs until outputs stop drifting |
| L2 → L3 | Remove dominant manual hand-off; **exception routing** |
| L3 → L4 | **Automated quality gates**; process detects failed steps; **feedback / RCA** on recurring failures |
| L4 → L5 | Close the loop from outcomes back into the process; verify audit `C >= 1.0` before unattended Level 5 claims |
| L5 hold | **Hold and compound**; guard coordination non-degradation as scope grows |

## Related

- [Quiz: Process-Driven](../quiz.md#process-driven-5-levels)
- [Terms](../terms.md)
- [Specs](../specs/01-system-boundary-and-defects.md)