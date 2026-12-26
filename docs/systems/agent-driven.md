# Agent-Driven levels

You give a goal; an agent plans and does multi-step work ([system type](../terms.md#system-type), [quiz](../quiz.md)).

## When this type applies

- Multi-step or goal-driven runs are the normal unit of work.
- Context, tools, memory, and recovery paths sit inside the scored boundary ([Area 1](../specs/01-system-boundary-and-defects.md)).
- **Multi-actor:** From **Level 3+**, when multiple coordinating actors exist, apply `HDR`, `DLR`, `CAR`, `CRA` with the provisional bars below. **Single-actor:** `HDR = n/a` when `H_total = 0` ([Area 4](../specs/04-adversarial-hardening.md)).

## How to score it

1. **Boundary** and **three dimensions** ([D4](../../decisions/0004-three-level-dimensions.md)).
2. **Priority:** defects, then cost, then speed ([D5](../../decisions/0005-priority-defects-cost-speed.md)).
3. **Assurance labels** ([D11](../../decisions/0011-assurance-labels.md)).
4. **Windows:** `W_ss`, `W_cd`, `W_tr` per [Area 2](../specs/02-operational-definitions-and-scoring.md) (10-demand Self-reported floor on `W_ss`).
5. **Compounding:** Required from **Level 3** (`GT` declining, quality held) ([D13](../../decisions/0013-compounding-performance-levels.md), `SLS = 1` for system-owned learning).
6. **`HTR` vs `DR`:** Human touches never double-count in `DR` ([D19](../../decisions/0019-operational-definitions-and-scoring.md)).
7. **Level 5 unattended / near-zero guidance:** `SMR` and **`C >= 1.0`** when claiming guidance near zero with unattended outcomes. **`C < 1.0` blocks Level 5 unattended claims** ([Area 4](../specs/04-adversarial-hardening.md)).

## Level overview

| Level | Steady state | Changing demand | Production isolation | Next gate |
|-------|--------------|-----------------|----------------------|-----------|
| 5 | `HTR_ss_max = 0`; guidance near zero; quality holds or rises | Level 5 `ADR` / `AP_max` | Level 5 `IE_min` | **Hold and compound** |
| 4 | Tight `HTR_ss_max = 20`; every touch counts against allowance | Adaptation inside Level 4 bars | Strong isolation | Level 5 bars plus audit if unattended |
| 3 | Context persists; `GT` declining on repeat domain | `ADR` / penalty inside L3 bars | `IE >= 50` (provisional table) | Level 4 bars |
| 2 | Moderate guidance; basic recovery | (see Level 2 `ADR` bars) | `IE >= 20` | Level 3 plus compounding |
| 1 | Detailed instructions; restarts common | (re-plan common) | Floor isolation | Level 2 |

## Agent-Driven provisional bars (`v0.3.0 provisional`)

From [Area 2 §4.4](../specs/02-operational-definitions-and-scoring.md). Domain-calibrated columns (`HTR_cd_max`, `C_tok_max`, etc.) use shop-specific values; bugfix-domain defaults illustrate the shape.

| Level | `DR_max` | `ADR_max` | `AP_max` | `HTR_ss_max` | `IE_min` | `GV_max` | Compounding | `HTR_cd_max` (example domain) |
|-------|----------|-----------|----------|--------------|----------|----------|-------------|------------------------------|
| 1 | 0.50 | 0.70 | 0.30 | 200 | 0 | none | no | 250 |
| 2 | 0.35 | 0.55 | 0.25 | 120 | 20 | none | no | 160 |
| 3 | 0.20 | 0.40 | 0.20 | 80 | 50 | 800 tokens | `GT` declining | 120 |
| 4 | 0.10 | 0.25 | 0.15 | **20** | 75 | 300 tokens | `GT` declining | 40 |
| 5 | 0.05 | 0.15 | 0.10 | **0** | 90 | 80 tokens | `GT` declining or near-zero `GV` | 0 |

**Level 4:** Touches inside `HTR_ss <= 20` stay in spec. Above 20 fails Level 4 ([D5](../../decisions/0005-priority-defects-cost-speed.md)).

**Level 5:** Zero-touch steady state (`HTR_ss_max = 0`) ([D9](../../decisions/0009-weights-and-levels.md)).

Gate procedure: `PassDefects` → `PassCost` → `PassSpeed` ([Area 2 §4.3](../specs/02-operational-definitions-and-scoring.md)).

## Level 5: Hold and compound

- **Steady state:** Guidance volume near zero on stable work; `HTR_ss = 0`; outcome quality holds or rises.
- **Changing demand:** Adaptation penalty inside Level 5 bars.
- **Production isolation:** Level 5 isolation effectiveness with little human scaffolding.
- **Next gate:** **Hold and compound** ([Area 2 §6.3](../specs/02-operational-definitions-and-scoring.md)).
- **Maintenance:** Re-baseline on constituent swaps; `SLS = 1` for "improves from its own outcomes."
- **Audit:** If near-zero guidance relies on unattended outcomes, `SMR <= 0.05` and `C >= 1.0`.

## Coordination gates (Level 3+, multi-actor)

| Claim | `HDR` max | `DLR` max | `CAR` max | `CRA` max |
|-------|-----------|-----------|-----------|-----------|
| Agent 3 | 0.10 | 0.05 | 0.05 | 1.50 |
| Agent 4 | 0.05 | 0.02 | 0.02 | 1.25 |
| Agent 5 | 0.02 | 0.01 | 0.01 | 1.10 |

## Key formulas

- `HTR = 100 * T / N` on `W_ss` / `W_cd` ([Area 2 §3.3](../specs/02-operational-definitions-and-scoring.md))
- `GT` / `GT_rel` on `W_tr` ([Area 2 §3.4](../specs/02-operational-definitions-and-scoring.md))
- `HCS`, `OTR`, Check C for `SLS` ([Area 4](../specs/04-adversarial-hardening.md), [Area 3](../specs/03-aps-compounding.md) vocabulary)

## Common moves to the next level

| Target | CTPs ([Area 5](../specs/05-test-dimensions-and-house-of-quality.md)) |
|--------|----------------------------------------------------------------------|
| L2 | Reusable task brief; simple recovery path |
| L3 | **Onboarding / context-loading**, then **structured memory**; persist domain context |
| L4 | Keep touches inside `HTR_ss_max = 20`; gates and orchestration probes |
| L5 | Drive to `HTR_ss_max = 0` only while quality holds; complete audit sample for unattended claims |
| L5 hold | **Hold and compound** |

## Related

- [Quiz: Agent-Driven](../quiz.md#agent-driven-5-levels)
- [Terms: Human Touch Rate](../terms.md#human-touch-rate-htr)
- [Specs](../specs/02-operational-definitions-and-scoring.md)