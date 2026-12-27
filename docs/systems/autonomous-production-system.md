# Autonomous Production System (APS) levels

Several agents and processes produce outcomes. People mostly handle exceptions ([APS](../terms.md#aps), [quiz](../quiz.md)).

APS is scored as one whole at its **outer boundary**. Inner Prompt, Process, or Agent sub-systems do not have to pass separately for the APS score ([D18](../../decisions/0018-system-boundary-and-defects.md), [Area 1](../specs/01-system-boundary-and-defects.md)).

## How to score it

1. **Outer boundary only** for the APS level claim ([D14](../../decisions/0014-system-types-not-ladder.md)).
2. **Three dimensions** on steady state, changing demand, and production isolation ([D4](../../decisions/0004-three-level-dimensions.md)).
3. **Compounding:** Required from **Level 2**; **system-owned** compounding at **Level 4** ([D20](../../decisions/0020-aps-compounding-and-operator-shift.md)).
4. **Operator transfer:** Public symbols **`HCS`**, **`OTR`**, **Check C** only. **`A_k`** is for new-demand absorption cost, not operator swap ([terms](../terms.md#operator-transfer-test), [Area 3](../specs/03-aps-compounding.md)).
5. **Swap recording:** Optional at Levels 2-3 ("record when available"); **mandatory** at Level 4 ([D20](../../decisions/0020-aps-compounding-and-operator-shift.md)).
   - **Self-reported Level 4:** documented **7-day / artifact-only `solo_replay`** allowed when no second operator exists.
   - **Harness-measured** and **Externally audited Level 4:** real two-operator swap required ([D11](../../decisions/0011-assurance-labels.md)).
6. **True exceptions:** Written list stable from **Level 3** up; independent quality check ([D20](../../decisions/0020-aps-compounding-and-operator-shift.md)).
7. **Audit coverage `C`:** APS Level 3+ unattended claims need `C >= 1.0` and `SMR` bars. **`C < 1.0` hard-caps APS at Level 2** ([Area 4](../specs/04-adversarial-hardening.md)).
8. **Coordination:** `HDR`, `DLR`, `CAR`, `CRA` **mandatory from Level 2+** (APS always has a coordination surface).
9. **Epoch cooldown:** After reset, **3 consecutive scoring windows** before trend/compounding gates pass ([Area 4 R1.4](../specs/04-adversarial-hardening.md)).

Provisional operator-transfer pass bars (`v0.3.0 provisional`): `OTR <= 1.25`, `HCS <= 0.30`, defect rate on transfer trial `<= D_primary + 0.05` ([Area 3 §5.3](../specs/03-aps-compounding.md)).

## Level overview

| Level | Steady state | Changing demand | Production isolation | Compounding |
|-------|--------------|-----------------|----------------------|-------------|
| 4 | Quality holds; low routine human action; coordination within bar | New goals with quality held after operator swap or allowed `solo_replay` | Declining human scaffolding; `IE` at Level 4 | **System-owned**; swap gate mandatory |
| 3 | Most outcomes without human action; written true exceptions | Exception rate bounded; absorption cost falling | Promotion still often human-gated | Required (human-assisted OK) |
| 2 | Runs complete without restart; exception routes used | Successive new demand types cheaper (`A_k` trend) | Routes improvable on live path | **Required** (human-assisted OK) |
| 1 | Humans initiate and hand off | Re-plan on new demand | Live-only change common | Not required |

| Level | Next gate |
|-------|-----------|
| 4 | **Hold and compound** (maintenance below) |
| 3 | Level 4 bars plus operator-transfer gate |
| 2 | Level 3 bars plus written exceptions |
| 1 | Level 2 bars plus compounding |

## Level 4: Hold and compound

- **Steady state:** Human action rate trend down; outcome quality stable against written acceptance rules.
- **Changing demand:** `A_k` series compounds on new demand types; adaptation time trends down.
- **Production isolation:** Coordination failures stay inside defect limits as scope grows ([Area 3](../specs/03-aps-compounding.md)).
- **System-owned compounding:** `SLS = 1`; **`OTR <= 1.25`**; Check C passes; swap recorded (two-operator or documented `solo_replay` for Self-reported only).
- **Next gate:** **Hold and compound.** No Level 5 in this model ([D20](../../decisions/0020-aps-compounding-and-operator-shift.md)).
- **Maintenance:** Re-baseline on constituent or acceptance changes; coordination non-degradation on `W_hard`.

## Coordination bars (mandatory L2+)

| Claim | `HDR` max | `DLR` max | `CAR` max | `CRA` max |
|-------|-----------|-----------|-----------|-----------|
| APS 2 | 0.10 | 0.05 | 0.05 | 1.50 |
| APS 3 | 0.05 | 0.02 | 0.02 | 1.25 |
| APS 4 | 0.02 | 0.01 | 0.01 | 1.10 |

## Absorption cost `A_k`

```
A_k = (g_k / g_0) + (i_k / i_0) + (t_k / t_0)
```

Compounding holds when `median(A_k - A_(k-1)) < 0` with quality inside the level defect limit and constituents fixed ([Area 3 §5.2](../specs/03-aps-compounding.md)).

## Silent misalignment and audit (Levels 3-4)

| Claim | `SMR` max | Coverage |
|-------|-----------|----------|
| APS 3 | 0.05 | `C >= 1.0` |
| APS 4 | 0.02 | `C >= 1.0`; not worse than `W0` by > 0.01 |

```
n_req = min(|P|, max(20, ceil(|P| * 0.15)))
C = n_audited / n_req
```

If `C < 1.0` while `|P| > 0`, **cannot claim APS 3 or 4** ([Area 4](../specs/04-adversarial-hardening.md)).

When unattended population `|P|` is unknown because human touch is not logged on every outcome, treat `C = 0` (fail closed): APS is capped at Level 2 under Area 4 Critique 3 unless the shop shows `|P| = 0`.

## Levels 1-3 (headlines)

- **Level 1:** Agents and processes exist; humans start or hand off most outcomes ([README](../../README.md)).
- **Level 2:** Coordinated runs finish; exception routing defined; compounding on recurring exception classes ([quiz](../quiz.md) X7).
- **Level 3:** Continuous production; only true exceptions reach humans; exception definition written and stable (X5).

## Common moves to the next level

| Target | Principles ([Area 5](../specs/05-test-dimensions-and-house-of-quality.md)) |
|--------|-------------------------------------------------------------------------------|
| L2 | Define **exception routing**; stop restart storms; cheapen next recurring exception class via feedback loop |
| L3 | Write true-exception list; remove routine human start and hand-off |
| L4 | Make compounding survive **`OTR`** / swap or Self-reported **`solo_replay`**; **`A_k`** trend with frozen constituents |
| L4 hold | **Hold and compound**; keep coordination row; complete audit `C` |

Start context persistence with **onboarding / context-loading** before **structured memory** when those levers apply to constituents inside the APS.

## Related

- [Quiz: APS](../quiz.md#autonomous-production-system-4-levels)
- [Area 3: APS compounding](../specs/03-aps-compounding.md)
- [Terms: operator transfer, `A_k`](../terms.md)