# Prompt-Driven levels

You write a prompt, the AI produces, you review and fix. This [system type](../terms.md#system-type) fits when work is shaped like single-shot or lightly chained prompting ([quiz](../quiz.md), [D14](../../decisions/0014-system-types-not-ladder.md)).

## When this type applies

- The customer states intent with a prompt or template.
- The scored outcome is what you accept as usable, including any repair you still do inside the boundary ([boundary spec](../specs/01-system-boundary-and-defects.md)).
- If multiple tools or agents hand off as one scored whole, coordination gates may apply at higher levels ([hardening spec](../specs/04-adversarial-hardening.md)).

## How to score it

1. **Boundary:** Pass the whole-system test: demand catalog, acceptance criteria, constituents, live and isolation paths, and slice-rejection checks ([Area 1](../specs/01-system-boundary-and-defects.md)).
2. **Three dimensions:** Every level is judged on [steady state](../terms.md#steady-state), [changing demand](../terms.md#changing-demand), and [production isolation](../terms.md#production-isolation) ([D4](../../decisions/0004-three-level-dimensions.md)).
3. **Priority:** Fix [defects](../terms.md#defect) first, then cost, then speed ([D5](../../decisions/0005-priority-defects-cost-speed.md)).
4. **Assurance:** Publish **Self-reported**, **Harness-measured**, or **Externally audited** beside the result. Labels never gate the level ([D11](../../decisions/0011-assurance-labels.md)).
5. **Windows (`v0.3.0 provisional`):**
   - Steady state `W_ss`: last 30 calendar days; minimum **10** completed demands for **Self-reported**, **20** for harness paths ([Area 2](../specs/02-operational-definitions-and-scoring.md)).
   - Changing demand `W_cd`: first 10 completed demands after each declared shift.
   - Trend `W_tr`: at least 8 recurring demands in one domain for `GT` / compounding checks.
6. **Epochs:** After a valid re-baseline, trend and compounding gates need **3 consecutive scoring windows** in the new epoch before they can pass ([Area 4](../specs/04-adversarial-hardening.md)).

**Compounding:** Required from **Level 3** ([D13](../../decisions/0013-compounding-performance-levels.md)). At Levels 3-4, system-owned learning needs `SLS = 1` (`HCS`, `OTR`, Check C) when you claim compounding, not only better human prompt craft ([Area 4](../specs/04-adversarial-hardening.md)).

## Level overview

| Level | Steady state (headline) | Changing demand | Production isolation | Next gate |
|-------|-------------------------|-----------------|----------------------|-----------|
| 4 | Shorter prompts on stable work; equal or better usable rate | Smaller adaptation penalty than Level 3 | Changes rehearsed off live path; promotion rule used | **Hold and compound** (maintenance below) |
| 3 | Recurring task types need less re-specification; `GT` declining | Absorbs shifts with reusable adjustment | Side path used before live impact | Bars for Level 4 |
| 2 | Structured prompts; higher first-try usable rate | Quality dip recoverable without one-off rescue only | Often mixed live and sample testing | Bars for Level 3 plus compounding |
| 1 | AI outputs exist; heavy revision is normal | Rebuild or patch dominates after change | Live-only testing is common | Bars for Level 2 |

Top row is the published maximum (4 levels). There is no Level 5.

## Level 4: Hold and compound

- **Steady state:** On stable domains, prompt length and edit load trend down while usable outcomes hold ([README](../../README.md) level 4 signal). `GT` stays declining or flat-good on `W_tr` with quality held.
- **Changing demand:** `AdaptationPenalty` stays inside the Level 4 bar once numeric tables exist for this type; until then, observe the [quiz](../quiz.md) changing-demand caps.
- **Production isolation:** `IE` meets the Level 4 isolation bar; untested prompt changes do not ship straight to live impact.
- **Next gate:** **Hold and compound.** Keep defect, cost, and speed bars. Each new demand type should cost less guidance, information, and time to absorb than the last ([compounding performance](../terms.md#compounding-performance), [`A_k`](../terms.md#a_k-new-demand-absorption-cost) on APS-style absorption series where you track it).
- **Maintenance:** Re-baseline when domain, constituents, or success criteria change. Confirm falling guidance is not only human prompt craft (`HCS <= 0.30`, `SLS = 1` when claiming system learning).

## Levels 1-3 (detail)

### Level 1

- One-shot prompts; low first-try usable rate; high revision count.
- Human revision is expected, not a failure of Level 1.
- Primary Ys: elevated `DR`, high `GV`, optional `HTR` within allowances for low levels.

### Level 2

- Saved prompts or templates on recurring work ([quiz](../quiz.md) P2).
- First-try usable rate rises; revision count falls.
- Compounding not required yet.

### Level 3

- Recurring types need less re-specification; guidance trend declines on `W_tr` (`GT` direction **declining**; `GT_rel <= -0.02`) with `DR` held or falling ([Area 2](../specs/02-operational-definitions-and-scoring.md)).
- **CompoundingOK(3)** requires declining guidance on recurring domains and steady-state quality held.
- **Hardening:** `SLS = 1` required for system-owned compounding attribution ([Area 4](../specs/04-adversarial-hardening.md)).

## Key metrics (formulas)

| Y | Meaning | Spec |
|---|---------|------|
| `DR` | Steady-state defect rate on `W_ss` | [Area 2 §3.1](../specs/02-operational-definitions-and-scoring.md) |
| `ADR`, `AdaptationPenalty` | Changing-demand quality hit | [Area 2 §3.2](../specs/02-operational-definitions-and-scoring.md) |
| `GV`, `GT` | Guidance volume and trend | [Area 2 §3.4](../specs/02-operational-definitions-and-scoring.md) |
| `HTR_ss`, `HTR_cd` | Human touch rates (separate hard gate from `DR`) | [Area 1](../specs/01-system-boundary-and-defects.md), [Area 2 §3.3](../specs/02-operational-definitions-and-scoring.md) |
| `IE` | Isolation effectiveness | [Area 2 §3.5](../specs/02-operational-definitions-and-scoring.md) |

Numeric `DR_max`, `GV_max`, and related bars for Prompt-Driven follow the same gate procedure as other types; Agent-Driven publishes a full provisional table in [Area 2 §4.4](../specs/02-operational-definitions-and-scoring.md) as the reference shape.

## Common moves to the next level

Use the [House of Quality](../specs/05-test-dimensions-and-house-of-quality.md) pick rule: defect-class Ys first.

| From | Typical improvements (CTPs) |
|------|------------------------------|
| 1 → 2 | Standing prompt structure; light-edit acceptance rule written down |
| 2 → 3 | **Onboarding / context-loading** before **structured memory**; carry constraints forward instead of blank-page re-specification |
| 3 → 4 | Shorten prompts only while usable rate holds; rehearse changes off the live path (sandbox / isolation) |
| At 4 | Hold bars; feed failures into templates; verify `SLS = 1` on compounding claims |

Principle-only guidance applies here ([adoption boundary](../adoption-boundary.md)). Name your own tools in internal SOPs, not in this repo.

## Related

- [Quiz: Prompt-Driven gates](../quiz.md#prompt-driven-4-levels)
- [Terms](../terms.md)
- [Specs 01-05](../specs/01-system-boundary-and-defects.md)