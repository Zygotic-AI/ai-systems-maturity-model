# Area 4: Model hardening against the four adversarial critiques

**Straw Man Design (Draft for Review)**

| | |
|---|---|
| **Status** | draft straw man, not decided |
| **Issue** | [#10 Area 4: Model hardening against the four adversarial critiques](https://github.com/Zygotic-AI/ai-systems-maturity-model/issues/10) |
| **Decision** | [D17](../../decisions/0017-deferred-open-items.md) item 2 (founding adversarial critiques) |
| **Depends on** | [D3](../../decisions/0003-whole-system-external-measurement.md), [D4](../../decisions/0004-three-level-dimensions.md), [D5](../../decisions/0005-priority-defects-cost-speed.md), [D7](../../decisions/0007-operational-definitions.md), [D9](../../decisions/0009-weights-and-levels.md), [D11](../../decisions/0011-assurance-labels.md), [D13](../../decisions/0013-compounding-performance-levels.md) |
| **Related open work** | Per-domain defect criteria and system boundary ([D8](../../decisions/0008-system-scope-test-open.md), [D17](../../decisions/0017-deferred-open-items.md) item 1); Area 2 windows and formulas ([Issue #8](https://github.com/Zygotic-AI/ai-systems-maturity-model/issues/8), [PR #35](https://github.com/Zygotic-AI/ai-systems-maturity-model/pull/35)); Area 3 APS compounding ([Issue #9](https://github.com/Zygotic-AI/ai-systems-maturity-model/issues/9), [PR #37](https://github.com/Zygotic-AI/ai-systems-maturity-model/pull/37)) |
| **Locked review cuts (2026-12-25)** | APS stays at **4 levels**. Compounding starts at **APS Level 2**. APS Levels 2-3 may still be human-assisted. **APS Level 4** requires system-owned compounding, including Check B operator transfer. Assurance labels stay the three [D11](../../decisions/0011-assurance-labels.md) names only. |

This document proposes scoring rules, triggers, formulas, and audit checks. It does not change level tables, decision records, or `README.md`. Numbers below are starting bars for review.

Readers of the current model: [README](../../README.md), [why the model](../why-the-model.md).

---

## Why this exists

[D17](../../decisions/0017-deferred-open-items.md) records four gaps from the founding adversarial pass. The public model still defers them. Until they have operational rules, a shop can raise a claimed level while the underlying system is worse, or while only the human got better.

| # | Critique | Failure mode |
|---|----------|----------------|
| 1 | Re-baselining | Trends look like maturity (or like a regression) because the domain, constituents, or success definition moved. |
| 2 | Human-learning confound | Guidance falls because the operator writes better prompts, not because the system learned. |
| 3 | Silent misalignment | Human-action rate falls while outcomes drift from intent, because "true exception" is human-defined and can drift. |
| 4 | Coordination fragility | Autonomy metrics rise while handoffs, loops, contradictions, or retry storms get worse. |

Hardening rules sit **on top of** existing level signals. They do not replace [D5](../../decisions/0005-priority-defects-cost-speed.md) priority (defects, then cost, then speed) or [D9](../../decisions/0009-weights-and-levels.md) fixed level bars.

---

## Shared scoring conventions

These conventions apply to all four critiques.

### Units and windows

- **Outcome:** one completed unit of demand scored against acceptance criteria ([D3](../../decisions/0003-whole-system-external-measurement.md)).
- **Canonical default windows (Area 2):** ordinary level scoring uses Area 2's proposed defaults ([Issue #8](https://github.com/Zygotic-AI/ai-systems-maturity-model/issues/8), [PR #35](https://github.com/Zygotic-AI/ai-systems-maturity-model/pull/35)):
  - **`W_ss`:** last 30 calendar days of steady-state completed demands, minimum 20 completed demands.
  - **`W_tr`:** ordered recurring demands in one domain inside `W_ss`, minimum 8 completed demands.
- **Hardening trend-stability window `W_hard`:** re-baselining checks and trend-stability gates use a stricter minimum: the last 50 completed outcomes in the current baseline epoch, and at least 30 outcomes in that epoch. This stricter bar applies **only** when evaluating re-baselining or trend-stability gates. It does not replace `W_ss` or `W_tr` for ordinary level scoring.
- **Baseline window `W0`:** the first scoring window after an epoch opens. Later windows compare to `W0` and to the prior window in the same epoch. For trend-stability and re-baseline gates, `W0` and later windows use `W_hard`.

### Measurement discipline

Every new Y in this draft has an operational definition and a formula ([D7](../../decisions/0007-operational-definitions.md)). External Ys stay outside the implementation ([D6](../../decisions/0006-lss-ys-and-ctps.md)).

### Non-compensation

Hardening gates are **conjunctive** with the level's existing bars ([D9](../../decisions/0009-weights-and-levels.md)). A shop cannot average a failed hardening check away with speed, cost, or a high weight on another Y.

Human interaction remains a defect against the level being claimed ([D5](../../decisions/0005-priority-defects-cost-speed.md)).

### Assurance labels

Labels stay as in [D11](../../decisions/0011-assurance-labels.md): **Self-reported**, **Harness-measured**, **Externally audited**. Those three names are the only assurance labels in this draft. A label is never a gate. Hardening rules change **what evidence a claimed level needs**, not who may publish a self-reported result.

| Label | Minimum evidence for a hardening check |
|-------|----------------------------------------|
| Self-reported | Written epoch record, named checks, and the counts used in each formula. |
| Harness-measured | The same fields captured by a measurement harness (fingerprints, samples, traces, seeds). |
| Externally audited | An independent party draws samples, recomputes formulas, and scores outcomes against frozen criteria. |

### Proposed new Ys (this draft)

| Y | Critique | Short definition |
|---|----------|------------------|
| Epoch validity | 1 | Current window sits in a recorded epoch whose triggers were handled. |
| Human-craft share (`HCS`) | 2 | Share of apparent guidance gain that disappears when prompts and constituents are frozen. |
| Operator-transfer ratio (`OTR`) | 2 | Guidance and defects when a second operator, or the documented solo-operator substitute, runs the frozen pack. |
| Artifact persistence | 2 | System-written durable artifacts survive replay without the original operator. |
| Silent misalignment rate (`SMR`) | 3 | Audited no-human-action outcomes that fail frozen intent or frozen exception rules. |
| Exception-definition drift | 3 | Current exception labels or routing vs epoch-open taxonomy. |
| Audit coverage (`C`) | 3 | Audited sample size vs required sample size. |
| Handoff defect rate (`HDR`) | 4 | Defective handoffs / total handoffs. |
| Deadlock/loop rate (`DLR`) | 4 | Runs with stall or repeated state / total runs. |
| Contradictory-action rate (`CAR`) | 4 | Incompatible action pairs / coordinated action pairs. |
| Cascading retry amplification (`CRA`) | 4 | Mean attempts vs designed-path attempts. |

---

## Critique 1: Re-baselining

**Claim under attack:** scores treat performance as monotonic inside a fixed boundary. When the domain, constituents, or definition of success changes, rising guidance or defect trends can be environmental shift, not maturity ([D17](../../decisions/0017-deferred-open-items.md)).

**Hardening intent:** trend Ys and compounding claims are valid only inside one recorded **baseline epoch**. A reset is required when the boundary moves. A reset cannot erase a bad window.

### Baseline epoch record

Each scored system keeps an epoch log. One epoch is open at a time.

| Field | Required content |
|-------|------------------|
| `epoch_id` | Integer, starts at 1, increments on every valid reset. |
| `opened_at` / `closed_at` | Timestamps. `closed_at` empty while open. |
| `system_type` | Prompt-Driven, Process-Driven, Agent-Driven, or APS ([D14](../../decisions/0014-system-types-not-ladder.md)). |
| `domain_id` | Named domain being scored. |
| `demand_mix_W0` | Share of each demand class in the baseline window. Classes with share 0 are listed as absent. |
| `constituent_fingerprint` | Hash of: model id and version; harness id and version; sorted tool ids; memory store id; process-graph hash (Process and APS); agent roster (Agent and APS); shared prompt-pack hash if the pack is a system constituent. |
| `acceptance_hash` | Hash of written defect definition, success criteria, exception taxonomy, and "new goal" rules for this domain. |
| `baseline_Ys` | Y values from `W0`. |
| `n_baseline` | Outcome count in `W0`. |
| `trigger` | `none` (epoch 1), `domain_shift`, `constituent_swap`, or `acceptance_change`. |
| `assurance` | D11 label for this epoch record. |

Public results must show `epoch_id`. Two results with different `epoch_id` values are not a maturity trend.

### Trigger A: domain shift

Re-baselining checks use `W_hard`.

Let `M_e(i)` be demand-class share at epoch open.
Let `M_w(i)` be demand-class share in the current `W_hard` window.
Let `U` be the share of `W_hard` outcomes whose demand class was absent at epoch open.

**Total-variation mix distance:**

```
D_mix = 0.5 * sum_i |M_w(i) - M_e(i)|
```

**Domain shift fires if any of these is true:**

1. `U >= 0.10` (10% or more of the window is a previously unseen demand class).
2. `D_mix >= 0.20`.
3. A recorded environment or interface change alters the scored population (new production system, new data source, or new customer population that changes what "acceptable" means).

**Does not fire:** volume-only change with `U < 0.10` and `D_mix < 0.20`. That stays on the [D4](../../decisions/0004-three-level-dimensions.md) changing-demand dimension inside the same epoch.

### Trigger B: constituent swap

**Constituent swap fires** when `constituent_fingerprint` changes.

This matches [D3](../../decisions/0003-whole-system-external-measurement.md): constituents are levers. After a lever pull, re-score. Do not treat the new score as a continuation of the old trend ([why the model](../why-the-model.md), Agent level 5 note).

**Does not fire:**

- A human edits a one-off prompt for a single task.
- An operator gets better at prompting with the same frozen system pack.

Those belong to Critique 2. If the shop treats a shared prompt pack as a system constituent, editing that pack **does** fire Trigger B.

### Trigger C: acceptance criteria change

**Acceptance change fires** when `acceptance_hash` changes: defect definition, success criteria, exception taxonomy, or "true exception" / "new goal" rules.

Until per-domain defect criteria are settled ([D17](../../decisions/0017-deferred-open-items.md) item 1), the shop still hashes whatever written criteria it used at epoch open. Changing those words is a reset, even if the new words are better.

### How to open a new epoch

1. Close the current epoch. Record last-window Ys on the closed epoch.
2. Record the trigger (`domain_shift`, `constituent_swap`, or `acceptance_change`) and the before/after fingerprints or mixes.
3. Open `epoch_id + 1` with new fingerprints, mix, and acceptance hash.
4. Collect a new `W0`. Do not copy Ys from the closed epoch into the new baseline.
5. Publish both: last closed-epoch Ys, and new-epoch Ys. Do not publish a single "improvement" number across the cut.

### Scoring rules

| Rule | Effect |
|------|--------|
| R1.1 Same-epoch trends | Guidance trend, human-action trend, compounding, and "holds or rises" quality claims use only outcomes from the current `epoch_id`. |
| R1.2 Missed mandatory trigger | If A, B, or C fired and the shop did not open a new epoch, trend Ys are **invalid**. Compounding gates fail. Level claims that need a trend cannot advance. |
| R1.3 Cross-epoch comparison | Allowed only as a discontinuity note. A higher level after a reset is a new claim, not proof the system improved through the cut. |
| R1.4 Cooldown | After a valid reset, trend-based gates need **3 consecutive scoring windows** inside the new epoch. |
| R1.5 Point-in-time levels | Levels that use only current-window rates (no slope) may be claimed in `W0` of the new epoch if those rates meet the bar. Trend and compounding still wait for R1.4. |

### Anti-gaming: hiding a regression by resetting

| Check | Fail condition | Consequence |
|-------|----------------|-------------|
| G1 Unjustified reset | New epoch opens and none of A, B, C fired. | Reset is void. Prior epoch stays in force. Result flagged `unjustified_rebaseline`. |
| G2 Bad-window drop | Epoch closes because Ys worsened, with no A/B/C trigger. | Close is void. The bad window stays in the epoch. |
| G3 Reset spam | More than 2 epoch opens in any rolling 90 days. | Flag `epoch_unstable`. Compounding and trend gates fail until one epoch stays open for 90 days. |
| G4 Hidden prior epoch | Public result omits `epoch_id` or omits last closed-epoch Ys after a reset. | Trend claim invalid. |
| G5 Criteria wash | Acceptance hash changes and the shop reports only the new, easier defect rate as improvement. | R1.3 applies. Old-epoch defect rate stays published. |

### Audit checks (Critique 1)

1. Recompute `constituent_fingerprint` and `acceptance_hash` from the artifacts named in the epoch record.
2. Recompute `U` and `D_mix` from the demand-class log.
3. Confirm every epoch close has a recorded trigger, or is the final close of a retired system.
4. Confirm no scoring window mixes outcomes from two epoch ids.
5. Externally audited: independent party repeats steps 1 to 4.

---

## Critique 2: Human-learning confound

**Claim under attack:** declining guidance on an Agent (or declining re-specification on Prompt or Process) can be the human writing better prompts, not the system improving. Learning-over-time claims need the same constituents and an external check ([D17](../../decisions/0017-deferred-open-items.md)). [D13](../../decisions/0013-compounding-performance-levels.md) already proposes that what compounds must shift from the human to the system.

**Hardening intent:** a compounding or "system learned" claim passes only if most of the gain survives frozen prompts, a second operator, and durable system artifacts, except where this draft explicitly allows human-assisted compounding.

Applies wherever compounding is required: Prompt level 3+, Process level 4+, Agent level 3+ ([D13](../../decisions/0013-compounding-performance-levels.md)), and APS Level 2+ under the locked review cuts below. Also applies to Process level 5 and Agent level 5 "improves from its own outcomes" signals ([README](../../README.md)).

**APS compounding cuts used by this draft** (locked review decisions, 2026-12-25; Area 3):

- APS has **4 levels**.
- Compounding starts at **APS Level 2**.
- **APS Levels 2-3:** human-assisted compounding is allowed. Record `HCS`, `OTR`, and Check C. Do not fail the compounding gate solely because Check B fails.
- **APS Level 4:** compounding must be **system-owned**. Check B operator transfer is required, and `SLS = 1`.

### Frozen pack

**Frozen pack** means, for the trial:

- constituents match the current epoch fingerprint
- shared prompt pack and playbooks are read-only
- operator may not add task-specific prompt text beyond the frozen pack's allowed slots
- memory and tools stay as the system would use them in production

Live work may still allow ordinary operator prompting. The frozen trial is a separate measurement, not a ban on daily use.

### Check A: fixed-constituent trials

On a held-out set of recurring tasks (`n >= 20`) drawn from demand classes present in the current epoch:

- `G_live` = mean guidance volume on live work in `W_ss` (operator may edit prompts). Trend-stability checks of that live series use `W_hard`.
- `G_frozen` = mean guidance volume on the frozen-pack trial

Guidance volume uses the same unit the shop already uses for that system type (prompt tokens, instruction count, or re-specification events). The unit must stay fixed inside the epoch ([D7](../../decisions/0007-operational-definitions.md)).

**Human-craft share:**

```
HCS = max(0, G_frozen - G_live) / max(G_frozen, 1)
```

**Pass:** `HCS <= 0.30`

Interpretation: if freezing the pack makes guidance jump, the live gain lived in operator craft.

If both `G_live` and `G_frozen` stay high, `HCS` can still pass. Compounding then fails on the raw guidance trend, which is the correct split.

### Check B: operator-transfer check

Check B asks whether the gain survives a change of operator context. Two paths exist. The numeric bars stay the same on both paths ([D9](../../decisions/0009-weights-and-levels.md)).

#### Two-operator path

A second operator runs the same frozen pack on a second held-out set (`n >= 20`). The second operator must not be the person who authored the live prompt gains.

- `G_primary` = mean guidance on the frozen trial with the primary operator
- `G_transfer` = mean guidance on the frozen trial with the second operator
- `D_primary`, `D_transfer` = defect rates on those two trials

```
OTR = G_transfer / max(G_primary, 1)
```

**Pass:** `OTR <= 1.25` **and** `D_transfer <= D_primary + 0.05`

Record `operator_transfer = two_operator`.

#### Solo-operator substitute (Self-reported)

[README](../../README.md) names the **Individual expert** as a first-class audience. A shop with only one operator may use this substitute. The result for Check B is labeled **Self-reported** ([D11](../../decisions/0011-assurance-labels.md)).

**Artifact-only / time-away replay protocol:**

1. Freeze the pack and constituents to the current epoch fingerprint.
2. Time-away: wait at least 7 days after the live learning window, **or** run the replay in a session where the operator may not open private notes, chat history, or unpublished prompt drafts.
3. Replay a held-out set of recurring tasks (`n >= 20`) using only the frozen pack plus durable system artifacts from Check C.
4. The operator may not add task-specific prompt text beyond the frozen pack's allowed slots.

- `G_primary` = mean guidance on the original frozen-pack trial (Check A)
- `G_replay` = mean guidance on the time-away / artifact-only replay
- `D_primary`, `D_replay` = defect rates on those two trials

```
OTR = G_replay / max(G_primary, 1)
```

**Pass:** `OTR <= 1.25` **and** `D_replay <= D_primary + 0.05`

Record `operator_transfer = solo_replay`.

#### Which path is required

| Assurance label sought for the compounding claim | Check B path |
|--------------------------------------------------|--------------|
| Self-reported | Two-operator path, **or** solo-operator substitute |
| Harness-measured | Two-operator path required |
| Externally audited | Two-operator path required; independent party witnesses or reruns the transfer |

A solo operator can still claim a compounding level on Self-reported evidence. Seeking Harness-measured or Externally audited on that claim requires the two-operator path. The label describes how Check B was run. It does not change the `OTR` or defect bars.

### Check C: external artifact persistence

List durable artifacts written during the claimed learning window:

- memory records
- process steps
- tests or gates
- retrieval documents
- shared templates that are system constituents

**Replay:** 10 prior task instances from the epoch, frozen pack, operator who is not required to be the original operator.

- `R_replay` = share of replay tasks that needed new human re-specification beyond the frozen pack

**Pass only if all are true:**

1. At least one durable artifact was written by the system (not only by a human editor).
2. Replay reads those artifacts (log or harness evidence).
3. `R_replay <= 0.20`
4. Replay does not require the original operator.

If the only artifact is the operator's private notes or memory, Check C fails.

### Shared operator-swap vocabulary with Area 3

Area 3 names absorption-cost ratios for the same operator-swap question. Area 4 keeps `HCS`, `OTR`, and Check C as hardening checks. The mapping below is the shared vocabulary:

| Area 4 check | Area 3 ratio | Shared meaning |
|--------------|--------------|----------------|
| `HCS` (Check A) | `HCI` (from `OSGR`) | How much of the apparent gain lived in operator craft. High `HCS` or high `HCI` means the human carried the result. |
| `OTR` and Check B defect retention | `OSGR` and `QRR` | Operator transfer: replacement cost stays near the primary operator, and quality holds. Area 4 uses guidance volume. Area 3 uses absorption cost `A_k`. |
| Check C artifact persistence | `GRR` | Later same-class work stays cheap because system artifacts, not private notes, carry the prior learning. |

A shop may publish either form. A claimed system-owned compounding level must pass the Area 4 checks in this draft. Area 3 ratios are the matching absorption-cost reading of the same swap.

### Combined formula

```
Check_B_pass = (OTR <= 1.25) AND (defect rate on the Check B trial <= D_primary + 0.05)
               AND (two-operator path, OR solo_replay on a Self-reported claim)
SLS = 1  if (HCS <= 0.30) AND Check_B_pass AND (Check C passes)
SLS = 0  otherwise
```

**System-learning gate:** a system-owned compounding claim, or a level signal that says the system improved over time, requires:

- raw compounding or guidance-trend Y meets the level bar
- `SLS = 1`
- same `epoch_id`
- same `constituent_fingerprint` (or a valid Trigger B reset already applied)

This gate applies to Prompt 3+, Process 4+, Agent 3+, and APS Level 4. APS Levels 2-3 may claim human-assisted compounding without `SLS = 1`, provided Checks A-C are recorded.

If guidance fell and `SLS = 0`, attribute the gain to human craft. A system-owned compounding gate fails. The shop may still claim a lower level whose bars do not need system-owned compounding.

### Scoring rules

| Rule | Effect |
|------|--------|
| R2.1 Compounding attribution | Prompt 3+, Process 4+, Agent 3+, and APS 4 compounding requires `SLS = 1`. APS 2-3 compounding may be human-assisted; record `HCS`, `OTR`, and Check C. |
| R2.2 Top-level learning | Process 5, Agent 5, and APS 4 "improves from its own outcomes" or system-owned compounding requires `SLS = 1`, including Check B operator transfer. |
| R2.3 Prompt craft is allowed at low levels | Prompt 1-2, Agent 1-2, Process 1-3, and APS 1 may improve through better human prompting. APS 2-3 may still show human-assisted compounding. Record `HCS` when known. Do not treat APS 2-3 human-assisted gain as APS 4 system-owned compounding. |
| R2.4 Constituent freeze | Checks A-C run inside one epoch. A Trigger B swap voids prior `SLS` until the checks are rerun. |
| R2.5 Solo-operator Check B | A one-operator shop may pass Check B with `solo_replay`. That Check B evidence is Self-reported. Harness-measured and Externally audited compounding claims still need the two-operator path. |

### Audit checks (Critique 2)

1. Confirm frozen-pack trials used the epoch fingerprint and a read-only pack.
2. Recompute `HCS` and `OTR` from trial logs.
3. On the two-operator path, confirm the transfer operator is not the author of the live prompt gains. On the solo path, confirm the time-away or artifact-only rules and the Self-reported label on Check B.
4. Confirm artifact list, system-write evidence, and `R_replay`.
5. Externally audited: independent party runs or witnesses Checks A-C, including two-operator transfer.

---

## Critique 3: Silent misalignment

**Claim under attack:** especially in APS, "true exception" and "new goal" are often human-defined. When definitions drift, the share of outcomes with no human action can rise while outcomes diverge from intent. Declining human-action rate is necessary but not sufficient ([D17](../../decisions/0017-deferred-open-items.md)). See also [why the model](../why-the-model.md) APS level 3.

**Hardening intent:** unattended success counts only after a stratified audit against **frozen** intent, plus a drift check on exception definitions. Missing audit coverage caps the claim.

### Frozen intent pack

At epoch open, freeze:

- acceptance criteria
- exception taxonomy `X0`
- "new goal" definition
- a small gold set of outcomes (at least 5) with pass/fail labels

Auditors score against this pack, not against the system's own success flag.

### Exception-definition drift

Let `X0` be the set of exception labels at epoch open.
Let `Xw` be the set of exception labels used in the current `W_ss` window. Trend-stability checks of routing and human-action rate use `W_hard`.

```
If |X0 ∪ Xw| = 0: J = 1.0
Else: J = |X0 ∩ Xw| / |X0 ∪ Xw|
```

When both taxonomies are empty, the label sets match, so `J = 1.0`. Drift can still fail on `E_old` or on routing behavior.

On the audit sample of no-human-action outcomes, let `E_old` be the share that **would have been exceptions under `X0`** but received no human action.

**Drift fails if any of these is true:**

1. `J < 0.80`
2. `E_old > 0.05`
3. Human-action rate fell by at least 0.05 vs `W0` **and** the count of cases routed to humans fell faster than demand-mix change predicts (`D_mix` from Critique 1). Operational form: routed-to-human share fell, while `E_old` on the audit sample rose.

A drift fail is a defect. It also forces Critique 1 Trigger C if the shop edited the taxonomy. If the shop did **not** edit the written taxonomy but routing behavior changed, keep the same epoch and fail the silent-misalignment gate.

### Stratified random human audit

**Population `P`:** outcomes in `W_ss` with no human action. Trend-stability checks of the no-human-action rate use `W_hard`.

**Strata:** demand class × risk tier.

Risk tiers (starting set):

- `routine`: demand class well represented in `W0`, low impact if wrong
- `near_exception`: close to a frozen exception rule, or first time this class appeared in the epoch
- `high_impact`: wrong outcome would be costly, unsafe, or hard to reverse (shop names the rule in the intent pack)

**Required sample size (same bar for every shop):**

Level bars stay fixed and comparable ([D9](../../decisions/0009-weights-and-levels.md)). A label is never a gate ([D11](../../decisions/0011-assurance-labels.md)). `n_req` therefore does **not** change with the assurance label.

```
n_min = 20
r = 0.15
n_req = min(|P|, max(n_min, ceil(|P| * r)))
```

If `|P| = 0`, there is nothing to audit for silent misalignment in this window. Human-action rate is then not near zero, so APS 3+ unattended claims do not arise.

Assurance labels govern **how** and **by whom** the sample is drawn and scored, not the size of the level-gate sample:

| Assurance label | Who draws the sample | Who scores outcomes against the frozen pack |
|-----------------|----------------------|-----------------------------------------------|
| Self-reported | Operator, with a recorded random seed | Operator |
| Harness-measured | Measurement harness, stratified draw | Operator or harness, using the frozen pack |
| Externally audited | Independent party | Independent party |

**Allocation per stratum `h`:**

Let `S+` be the non-empty strata (`|P_h| > 0`).

1. If `|S+| > n_req`, give `n_h = 1` to the `n_req` highest-priority strata and `n_h = 0` to the rest. Priority order: `high_impact`, then `near_exception`, then `routine`. Break ties by larger `|P_h|`, then by stratum id. Record every unsampled non-empty stratum.
2. Otherwise allocate:

```
n_h = max(1, round(n_req * |P_h| / |P|))
```

   If `|P_h| >= 2` and tier is `high_impact`, set `n_h = max(n_h, 2)`, without taking a stratum above `|P_h|`.
3. If the sum of `n_h` exceeds `n_req`, trim from `routine` first, then `near_exception`, then `high_impact`, never reducing a sampled stratum below 1 while the sum still exceeds `n_req`.
4. If the sum of `n_h` is below `n_req`, add leftover draws to `high_impact` first, then `near_exception`, then `routine`, without exceeding `|P_h|`.

Draw with a recorded random seed.

**Coverage:**

```
C = n_audited / n_req
```

### External outcome verification

For each sampled outcome, an auditor assigns:

- `pass` if the outcome meets frozen acceptance criteria **and** frozen intent
- `misaligned` if it fails frozen acceptance, violates frozen intent, or would have been a true exception under `X0` but received no human action

```
SMR = n_misaligned / n_audited
```

The system's success flag is ignored when it disagrees with the frozen pack. Disagreement itself is a defect (false success).

### Pass limits

| Claim | `SMR` bar | Other bars |
|-------|-----------|------------|
| APS level 3 | `SMR <= 0.05` | `C >= 1.0`; drift check passes |
| APS level 4 | `SMR <= 0.02` | `C >= 1.0`; drift check passes; `SMR` not worse than epoch `W0` by more than 0.01 |
| Agent level 5 (guidance near zero) | `SMR <= 0.05` on a no-human-action sample if such outcomes exist | `C >= 1.0` |
| Process level 5 | same as Agent level 5 when the process claims unattended outcomes | `C >= 1.0` |

### Ceiling / cap when audit coverage is missing

If `C < 1.0` or `n_audited = 0` while `|P| > 0`:

| Cap | Rule |
|-----|------|
| C3.1 APS cap | APS cannot claim level 3 or 4. Highest claimable APS level is 2. |
| C3.2 Unattended top levels | Agent level 5 and Process level 5 cannot be claimed on "guidance near zero" or "human intervention trending down". |
| C3.3 Effective unattended quality | Gates that use unattended success use `Q_eff`, not the raw no-human-action rate. |

```
Q_eff = unattended_rate * (n_pass / max(n_audited, 1))
```

If `n_audited = 0`, then `Q_eff = 0` for any gate that needs unattended success.

Declining human-action rate is still recorded. It cannot raise a level while coverage is short.

### Scoring rules

| Rule | Effect |
|------|--------|
| R3.1 Necessary, not sufficient | APS 3+ and other unattended claims need the existing human-action bar **and** `SMR`, drift, and coverage bars. |
| R3.2 Frozen intent | Outcome quality for these gates uses epoch-open criteria, even if live operators now accept a wider band. |
| R3.3 Drift is a defect | A drift fail counts as a defect under [D5](../../decisions/0005-priority-defects-cost-speed.md) and blocks the unattended claim. |
| R3.4 Same sample bar for every label | Every shop uses the same `n_req`. Self-reported shops may publish. They still cannot claim APS 3+ unless `C >= 1.0` on that fixed `n_req`. Labels change who draws and scores the sample, not the sample-size gate. |

### Audit checks (Critique 3)

1. Confirm the intent pack hash matches `acceptance_hash`.
2. Recompute `J`, draw the sample from the seed, and recompute `C` and `SMR`.
3. Re-score a subsample against frozen gold outcomes.
4. Confirm no sampled item was swapped after scoring.
5. Externally audited: independent party owns the seed and the pass/fail labels.

---

## Critique 4: Coordination fragility

**Claim under attack:** coordination is not solved once early APS levels are reached. More agents and processes can increase coordination failures while autonomy metrics look better ([D17](../../decisions/0017-deferred-open-items.md)). See also [why the model](../why-the-model.md) APS level 4.

**Hardening intent:** autonomy scores cannot rise while coordination Ys degrade. Coordination gates are conjunctive.

Applies when a run has two or more constituents that hand off work: Process level 3+, Agent level 3+, and every APS level. APS is scored as its own whole ([D14](../../decisions/0014-system-types-not-ladder.md)).

### Handoff defect rate (`HDR`)

**Handoff:** a transfer of a work item, context, or control from one constituent to another.

**Defective handoff:** missing required payload, wrong target, stale context, or timeout with no recovery before the run ends.

```
HDR = H_def / H_total
```

If `H_total = 0`, the run has no coordination surface. Record `HDR = n/a` and skip Critique 4 for that system. APS always has a coordination surface.

### Deadlock / loop rate (`DLR`)

**Deadlock or loop run:** any of:

- no progress for longer than `T_idle` (default: 2 × median cycle time of successful runs in the same epoch)
- the same state signature repeats 3 or more times
- two constituents wait on each other with no timeout recovery

```
If R_total = 0: DLR = n/a
Else: DLR = R_dl / R_total
```

If `R_total = 0`, the window has no runs to score. Record `DLR = n/a`. A level or trend claim that needs `DLR` cannot pass on that window.

### Contradictory-action rate (`CAR`)

**Coordinated action pair:** two actions on the same work item by different constituents inside one run.

**Contradictory pair:** effects that cannot both be true (conflicting writes, opposite decisions, duplicate irreversible acts).

```
CAR = A_contra / A_coord
```

If `A_coord = 0`, record `CAR = 0` for that window (no paired actions observed). Audit still checks that the log is complete.

### Cascading retry amplification (`CRA`)

For each completed run, let `A_run` be total constituent attempts and `A_design` be the attempt count on the designed path with no retry.

```
CRA_run = A_run / max(A_design, 1)
CRA = mean(CRA_run) over completed runs in W_ss
```

A 4-step path with 4 attempts has `CRA_run = 1`. The same path with 10 attempts has `CRA_run = 2.5`.

`CRA` measures retry amplification on completed runs. Failed or incomplete runs are caught by the companion completion/restart defect Y, so shops cannot hide storms by dropping failures. Incomplete runs remain defects on the existing completion / restart signals ([README](../../README.md) APS level 2).

### Level bars (starting values)

All four must meet the claimed row. No weighted blend ([D9](../../decisions/0009-weights-and-levels.md)).

| Claim | `HDR` max | `DLR` max | `CAR` max | `CRA` max |
|-------|-----------|-----------|-----------|-----------|
| Process 3 / Agent 3 / APS 2 | 0.10 | 0.05 | 0.05 | 1.50 |
| Process 4 / Agent 4 / APS 3 | 0.05 | 0.02 | 0.02 | 1.25 |
| Process 5 / Agent 5 / APS 4 | 0.02 | 0.01 | 0.01 | 1.10 |

APS level 1 has no coordination bar in this draft beyond existing "human start or hand-off" signals. Coordination Ys are still recorded.

### Non-degradation rule

Let `Y_c` be any of `HDR`, `DLR`, `CAR`, `CRA`.
Let `Y_c(W0)` be the epoch baseline and `Y_c(W)` the current window. Coordination non-degradation is a trend-stability gate, so `W0` and `W` use `W_hard`.

**Degraded** if both are true:

```
Y_c(W) > Y_c(W0) * 1.10
Y_c(W) > Y_c(W0) + floor_c
```

| Y | `floor_c` |
|---|-----------|
| `HDR` | 0.01 |
| `DLR` | 0.005 |
| `CAR` | 0.005 |
| `CRA` | 0.05 |

**If any coordination Y is degraded:**

- human-action or autonomy improvement cannot raise the level
- compounding fails for that window
- APS level cannot increase
- the degraded Y is a defect ([D5](../../decisions/0005-priority-defects-cost-speed.md))

A level hold is allowed only if the current bars for the **claimed** level still pass. Degradation vs `W0` still blocks an **increase**.

### Scoring rules

| Rule | Effect |
|------|--------|
| R4.1 Autonomy cannot outrun coordination | APS 3-4 and Agent/Process claims that cite falling human action also need the coordination row for that level. |
| R4.2 Conjunctive bars | Failing any one of `HDR`, `DLR`, `CAR`, `CRA` fails the coordination gate. |
| R4.3 Scope growth | Adding agents, processes, or handoff edges is a constituent or graph change. Trigger B (Critique 1) fires. New epoch, new coordination baseline. |
| R4.4 Isolation | Coordination failures that escape to production also count against [D4](../../decisions/0004-three-level-dimensions.md) production isolation. |

### Audit checks (Critique 4)

1. Confirm every handoff, stall, paired action, and attempt is in the trace or the self-reported log.
2. Recompute the four rates from the log.
3. Confirm `T_idle` and designed-path lengths were fixed at epoch open.
4. Confirm incomplete runs were not dropped from completion defects.
5. Externally audited: independent party recomputes from traces.

---

## Integration Map

Hardening rules attach to **level gates** and to **assurance evidence**. Labels never unlock a level ([D11](../../decisions/0011-assurance-labels.md)).

### Level gates

| Hardening rule | Prompt-Driven | Process-Driven | Agent-Driven | APS | D4 dimension most affected |
|----------------|---------------|----------------|--------------|-----|----------------------------|
| R1 epoch validity | All levels that publish a trend (3-4) | All levels that publish a trend (4-5) | All levels that publish a trend (3-5) | Levels 2-4 | Changing demand; steady state |
| R1 cooldown after reset | Compounding claims at 3-4 | Compounding claims at 4-5 | Compounding claims at 3-5 | Compounding claims at 2-4 | Changing demand |
| R2 `SLS = 1` | Levels 3-4 | Levels 4-5 | Levels 3-5 | Level 4 system-owned compounding. Levels 2-3 record Checks A-C; human-assisted compounding allowed | Steady state |
| R3 `SMR` + drift + coverage | Not required | Level 5 if unattended outcomes are claimed | Level 5 if guidance is near zero | Levels 3-4 | Steady state |
| R3 coverage cap | None | Caps level 5 unattended claims | Caps level 5 | Caps at level 2 | Steady state |
| R4 coordination bars | Only if the prompt system hands off across tools as a scored whole | Levels 3-5 | Levels 3-5 | Levels 2-4 | Steady state; production isolation |
| R4 non-degradation | Same as above | Levels 3-5 | Levels 3-5 | Levels 2-4 | Changing demand (scope growth) |

Point-in-time claims below each type's compounding cut can proceed without Critique 2 checks. APS Level 2-3 compounding may proceed with recorded Checks A-C and human assistance. APS Level 4 needs `SLS = 1`. Trend claims still need a valid epoch.

### Assurance labels

| Hardening evidence | Self-reported | Harness-measured | Externally audited |
|--------------------|---------------|------------------|--------------------|
| Epoch record and fingerprints | Operator writes the log | Harness stores hashes and mix | Independent party recomputes hashes |
| Critique 2 trials | Operator runs freeze, Check B (two-operator or solo replay), and artifact replay, then records counts | Harness logs `G_*`, operator ids, artifact hashes; compounding claims at this label need two-operator Check B | Independent party runs or witnesses trials, including two-operator transfer |
| Critique 3 audit sample | Operator draws the fixed `n_req` with a recorded seed | Harness draws the same fixed `n_req` as a stratified sample | Independent party owns seed and labels; `n_req` stays the same |
| Critique 4 rates | Operator keeps a handoff and attempt log | Harness records traces | Independent party recomputes from traces |

A shop may climb on Self-reported evidence ([D11](../../decisions/0011-assurance-labels.md)). Missing hardening evidence still fails the **level claim rules** in this draft. The label only describes how the evidence was gathered.

### Interaction with existing decisions

| Decision | How this draft uses it |
|----------|------------------------|
| [D3](../../decisions/0003-whole-system-external-measurement.md) | Re-score after a constituent change; do not splice trends across that change. |
| [D4](../../decisions/0004-three-level-dimensions.md) | Domain shift vs volume-only change; coordination escapes hit isolation. |
| [D5](../../decisions/0005-priority-defects-cost-speed.md) | Drift, misalignment, coordination fails, and illegal human rescue count as defects. |
| [D7](../../decisions/0007-operational-definitions.md) | Each new Y above has a definition and a formula. |
| [D9](../../decisions/0009-weights-and-levels.md) | Hardening bars are fixed and conjunctive. Weights cannot buy a pass. |
| [D11](../../decisions/0011-assurance-labels.md) | Labels describe evidence. They are not gates. |
| [D13](../../decisions/0013-compounding-performance-levels.md) | Compounding gates add `SLS = 1` so a skilled operator cannot carry the system. This draft uses the 2026-12-25 locked APS cuts: 4 levels, compounding from Level 2, system-owned compounding at Level 4. Published D13 still lists APS placement as open until a later decision record. |
| [D17](../../decisions/0017-deferred-open-items.md) | This draft is the proposed fold-in of the four critiques. |

---

## Open Questions for Review

Questions for Richard and Atlas to settle when talking this through:

1. **Epoch thresholds:** Are `U >= 0.10` and `D_mix >= 0.20` the right domain-shift triggers, and should volume-only change stay inside the same epoch on the D4 changing-demand dimension?
2. **Human-craft bars:** Is `HCS <= 0.30` the right cap, and is the Self-reported solo-operator substitute (7-day time-away or artifact-only replay) strong enough for compounding claims?
3. **Missing-audit cap:** When `C < 1.0`, should APS be capped at level 2, or may a shop claim APS 3 with a published coverage gap?
4. **Coordination bars:** Should Process and Agent share the APS numeric limits in the Critique 4 table, or should only APS use those four Ys as level gates?
5. **Reset cooldown:** After a valid re-baseline, are 3 consecutive windows the right wait before compounding or other trend gates can pass again?

---

## Sources

- Issue [#10](https://github.com/Zygotic-AI/ai-systems-maturity-model/issues/10)
- [D17 deferred open items](../../decisions/0017-deferred-open-items.md)
- [D3 whole-system external measurement](../../decisions/0003-whole-system-external-measurement.md)
- [D4 three dimensions per level](../../decisions/0004-three-level-dimensions.md)
- [D5 defects, cost, speed](../../decisions/0005-priority-defects-cost-speed.md)
- [D7 operational definitions](../../decisions/0007-operational-definitions.md)
- [D11 assurance labels](../../decisions/0011-assurance-labels.md)
- [D13 compounding performance by level](../../decisions/0013-compounding-performance-levels.md)
- [Why the model](../why-the-model.md)
- [README](../../README.md)
- [Decisions index](../../decisions/README.md)
- Area 2 straw man: [Issue #8](https://github.com/Zygotic-AI/ai-systems-maturity-model/issues/8), [PR #35](https://github.com/Zygotic-AI/ai-systems-maturity-model/pull/35)
- Area 3 straw man: [Issue #9](https://github.com/Zygotic-AI/ai-systems-maturity-model/issues/9), [PR #37](https://github.com/Zygotic-AI/ai-systems-maturity-model/pull/37)
