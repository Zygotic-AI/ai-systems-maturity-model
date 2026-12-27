# Operational definitions, formulas, and scoring

**Status:** Authoritative spec (decided 2026-12-26)

**Implements:** [D19](../../decisions/0019-operational-definitions-and-scoring.md)

| Field | Value |
|-------|--------|
| Authoritative since | v0.2.0 |
| Calibration / tooling target | v0.3.0 (calibrated numeric level tables for non-Agent system types) |
| Depends on | [Area 1](01-system-boundary-and-defects.md) system boundary and per-domain defect criteria ([D18](../../decisions/0018-system-boundary-and-defects.md)) |

## 1. Purpose and scoring stance

- Score one whole system of one type from the outside ([D3](../../decisions/0003-whole-system-external-measurement.md), [D14](../../decisions/0014-system-types-not-ladder.md)).
- Judge every claimed level on three dimensions: steady state, changing demand, and production isolation ([D4](../../decisions/0004-three-level-dimensions.md)).
- Apply priority order: defects, then cost (non-price units before price), then speed ([D5](../../decisions/0005-priority-defects-cost-speed.md)).
- Treat published measures as Ys. Internal drivers stay CTPs ([D6](../../decisions/0006-lss-ys-and-ctps.md)).
- Keep level bars fixed for everyone. Let shops change weights only to rank improvements inside a level ([D9](../../decisions/0009-weights-and-levels.md)).
- Show an assurance label beside a result. A label never gates the level ([D11](../../decisions/0011-assurance-labels.md)).

A result remains **system type plus level**, for example `Agent-Driven, level 3`. There is no combined score across types.

---

## 2. Shared measurement frame

These units apply to every Y in this spec.

| Term | Operational meaning |
|------|---------------------|
| Demand | One request for an outcome from the system under score. |
| Completed demand | A demand that reached accept, reject, or abandon. Exclude demands withdrawn before completion as a logged duplicate or superseded demand ([Area 1](01-system-boundary-and-defects.md) section 3.4). |
| Usable outcome | A completed demand that meets the declared acceptance criteria with no remaining open defect. |
| Domain | A named class of recurring work (same intent family, same acceptance family). |
| Steady-state demand | A demand whose domain is already in the system's declared operating set. |
| Changing-demand event | A declared shift: new domain, volume jump, new constraint, new goal, new interface, or environment change ([D4](../../decisions/0004-three-level-dimensions.md)). |
| Production | The live path that delivers outcomes to the consumer. |
| Production impact | A defect that reaches the consumer, or that forces live rollback, live hotfix, or consumer-visible rework. |
| Human touch | A human correction, rewrite, restart instruction, manual hand-off, or exception action after the demand has started. |
| Guidance | Human-supplied instruction, constraints, examples, and corrections for a demand. Count tokens of that text. |

**Default windows (`v0.3.0 provisional` where noted)**

| Window | Rule | Minimum sample for a level claim |
|--------|------|----------------------------------|
| Steady state `W_ss` | Last 30 calendar days of steady-state completed demands | 20 completed demands (**Harness-measured** and **Externally audited**); 10 for **Self-reported** ([D19](../../decisions/0019-operational-definitions-and-scoring.md)) |
| Changing demand `W_cd` | First 10 completed demands after each declared changing-demand event in the same 30 days | 1 event and 10 completed demands |
| Isolation `W_iso` | All production-bound changes in the same 30 days | 5 changes when the claimed level requires isolation above the floor |
| Trend `W_tr` | Ordered recurring demands in one domain inside `W_ss` | 8 completed demands in that domain |

If a window misses its minimum sample, the scorer records `insufficient sample` for that Y. The claimed level stays unconfirmed until the sample is met or the assurance rules in section 5 allow a Self-reported estimate.

**`not shown` gate result.** Use `not shown` as the explicit gate result for any mandatory Y with no measurement in the scoring window. `not shown` cannot pass `Pass(L)`; scoring fails closed on that Y. The published level is the highest `L` whose mandatory gates are all shown and met. Every `not shown` mandatory Y must appear in the published blocking-gates list. Machine-readable scorecards may serialize `not shown` as `not-shown`.

**Canonical windows for Area 4.** These section 2 defaults are the canonical measurement windows referenced by [Area 4](04-adversarial-hardening.md) hardening: `W_ss` is 30 days with a minimum of 20 completed demands, and `W_tr` is a minimum of 8 recurring demands in one domain. Area 4 trend and re-baseline checks use these windows unless a later decision record replaces them.

**Defect (from [Area 1](01-system-boundary-and-defects.md))**

An outcome is defective when it fails the domain acceptance criteria, needs rework after it was offered as complete, breaks isolation rules, or violates refusal rules. The shop must write or adopt the acceptance rule used for the score.

**Re-baseline trigger**

Reset windows when domain, constituents, or success criteria change ([D17](../../decisions/0017-deferred-open-items.md)). Do not mix pre-change and post-change runs in one trend.

---

## 3. Operational definitions and exact formulas

Each Y below lists unit, numerator, denominator, window, and formula ([D7](../../decisions/0007-operational-definitions.md), [D6](../../decisions/0006-lss-ys-and-ctps.md)).

### 3.1 Defect Rate (steady state)

| Field | Definition |
|-------|------------|
| Symbol | `DR` |
| Unit | Defective outcomes per completed steady-state demand (report as a rate and as defects per 100) |
| Numerator | Count of completed steady-state demands whose outcome is defective |
| Denominator | Count of completed steady-state demands |
| Window | `W_ss` |
| Direction | Lower is better |

```
DR = D_ss / N_ss

DR_per_100 = 100 * DR
```

Where `D_ss` is defective steady-state outcomes and `N_ss` is completed steady-state demands.


**`HTR` is a separate hard gate from `DR` ([D19](../../decisions/0019-operational-definitions-and-scoring.md)).** Human-touch defects are never double-counted inside `DR`. Single-Y attribution matches [D18](../../decisions/0018-system-boundary-and-defects.md): outcome fails go to `DR` or `ADR`; human touches go to `HTR`. Agent-Driven **level 4** uses a tight **`HTR_ss_max`** allowance. **Zero-touch** (`HTR_ss_max = 0`) is reserved for Agent-Driven **level 5** only.

Human-touch rate is scored in Human Touch Rate (section 3.3). They still count as defects against the claimed level ([D5](../../decisions/0005-priority-defects-cost-speed.md)). The defect-class gate uses both `DR` and `HTR`.

### 3.2 Adaptation Defect Rate (changing demand)

| Field | Definition |
|-------|------------|
| Symbol | `ADR` |
| Unit | Defective outcomes per completed changing-demand outcome |
| Numerator | Count of completed changing-demand outcomes that are defective |
| Denominator | Count of completed changing-demand outcomes in `W_cd` |
| Window | `W_cd` |
| Direction | Lower is better |

```
ADR = D_cd / N_cd

AdaptationPenalty = ADR - DR
```

`AdaptationPenalty` is the quality hit when demand changes ([D4](../../decisions/0004-three-level-dimensions.md)). Higher levels must keep this penalty inside a tighter bar.

If several changing-demand events occur in the 30-day period, compute `ADR` on the pooled changing-demand outcomes, and also keep the worst single-event `ADR` for review.

### 3.3 Human Touch Rate

| Field | Definition |
|-------|------------|
| Symbol | `HTR` |
| Unit | Human touches per 100 completed demands ([D9](../../decisions/0009-weights-and-levels.md) example) |
| Numerator | Count of human touches on completed demands in the window |
| Denominator | Count of completed demands in the window |
| Window | Score `HTR_ss` on `W_ss` and `HTR_cd` on `W_cd` |
| Direction | Lower is better |

```
HTR = 100 * T / N

TouchShare = N_touched / N
```

Where `T` is total human touches, `N` is completed demands, and `N_touched` is completed demands with at least one touch.

**What counts as a touch**

- Correction or rewrite of the system's output
- Extra instruction required to finish a demand already in progress
- Manual restart, hand-off, or exception handling
- Human execution of a step the claimed level says the system performs

**What does not count as a touch**

- The opening demand statement required by the system type (a Prompt-Driven system starts with a prompt)
- **Non-blocking post-outcome acceptance review:** records pass or fail after the outcome is complete and changes nothing on the path (not a human touch)
- Work outside the scored system boundary

**What counts as a touch (approval and promotion gates)**

- **Mandatory in-path approval or promotion gate:** blocks the run from proceeding or reaching live production until a person acts (counts as a human touch and hand-off in `HTR`, and in human-interaction quiz gates such as `X1` when published)

**How touches count as defects against the claimed level ([D5](../../decisions/0005-priority-defects-cost-speed.md))**

Each level publishes a touch allowance `HTR_ss_max(L)` for steady state and `HTR_cd_max(L)` for changing demand.

```
TouchDefectRate = 100 * T_over / N

T_over = max(0, T - (HTR_ss_max(L) / 100) * N)
```

- At lower levels, touches inside the allowance are expected work.
- Touches above the allowance are defects against that level.
- Zero-touch bars apply only at the top of a dimension ([D9](../../decisions/0009-weights-and-levels.md)). For Agent-Driven steady state, that top bar is level 5: `HTR_ss_max = 0`.
- A shop weight of 0 on human interaction still leaves `HTR_ss_max(L)` as a hard gate ([D9](../../decisions/0009-weights-and-levels.md)).

Example: Agent-Driven level 4 on stable work counts every human touch as a defect against that level's tight rate limit `HTR_ss_max`, not against an absolute zero-touch bar ([D5](../../decisions/0005-priority-defects-cost-speed.md), [D9](../../decisions/0009-weights-and-levels.md)). Touches inside the level 4 allowance stay inside the spec. Touches above it fail the level.

### 3.4 Guidance Volume and Guidance Trend

**Guidance Volume**

| Field | Definition |
|-------|------------|
| Symbol | `GV` |
| Unit | Guidance tokens per completed demand |
| Numerator | Sum of guidance tokens on completed demands |
| Denominator | Count of completed demands |
| Window | `W_ss` for steady-state volume; `W_cd` for changing-demand volume |
| Direction | Lower is better at higher levels |

```
GV = G / N
```

Where `G` is total guidance tokens. Count the opening prompt, constraints, examples, and later corrections. Exclude system outputs and tool traces.

Self-reported scoring may count words and convert with `tokens ~= 1.3 * words` when a tokenizer is unavailable. Record the counting method.

**Guidance Trend**

| Field | Definition |
|-------|------------|
| Symbol | `GT` |
| Unit | Change in guidance tokens per successive recurring demand |
| Inputs | Ordered pairs `(i, GV_i)` for recurring demands `i = 1..k` in one domain |
| Window | `W_tr` |
| Direction | Negative slope means guidance is falling |

Use ordinary least squares:

```
GT = (k * SUM(i * GV_i) - SUM(i) * SUM(GV_i))
     / (k * SUM(i^2) - (SUM(i))^2)

GT_rel = GT / mean(GV_i)
```

Guard: if `mean(GV_i) == 0` and `GT == 0`, set `GT_rel = 0`. That case is the near-zero guidance floor, and the direction label is `flat`. Compounding at Agent level 5 may still pass on the `GV` near-zero path when outcome quality holds.

| `GT` result | Direction label |
|-------------|-----------------|
| `GT_rel <= -0.02` | declining |
| `-0.02 < GT_rel < 0.02` | flat |
| `GT_rel >= 0.02` | rising |

Compounding levels require declining guidance on recurring domain work, with outcome quality held or improved ([D12](../../decisions/0012-terms-performance-compounding.md), [D13](../../decisions/0013-compounding-performance-levels.md)).

Hold constituents fixed across `W_tr`. A drop caused only by a model or tool swap is a re-baseline, and a drop caused only by the human writing better prompts is a human-learning confound ([D17](../../decisions/0017-deferred-open-items.md)).

### 3.5 Isolation Effectiveness

| Field | Definition |
|-------|------------|
| Symbol | `IE` |
| Unit | Percentage of defects caught before production impact |
| Numerator | Defects found and contained off the live path |
| Denominator | All defects found, both contained and production-impacting |
| Window | `W_iso` |
| Direction | Higher is better |

```
IE = 100 * D_caught / (D_caught + D_escaped)

EscapeRate = 100 * D_escaped / N_changes
```

Where `D_caught` is defects caught in isolation, `D_escaped` is defects with production impact, and `N_changes` is production-bound changes.

Rules:

- **Isolation path evidence.** A claim that isolation is in use requires an off-live-path staging or review surface and a recorded pre-promotion check capable of blocking promotion.
- A defect found in isolation and fixed before promotion counts in `D_caught` only when recorded as a pre-promotion defect event (not inferred from unlogged edits).
- A defect found only after consumer impact counts in `D_escaped`.
- If the pre-promotion check does not record check outcomes and defect events in `W_iso` (so `D_caught` cannot be observed), mark `IE` as `not shown` rather than `100`.
- If the recorded pre-promotion check ran across `W_iso` and logged `D_caught + D_escaped = 0`, record `IE = 100` only when `N_changes` meets the isolation sample; otherwise record `insufficient sample`.
- Higher levels isolate, test, learn, and promote with less human scaffolding ([D4](../../decisions/0004-three-level-dimensions.md)).

### 3.6 Cost Units

Score non-price units first. Add price only after those units are recorded ([D5](../../decisions/0005-priority-defects-cost-speed.md)).

**Non-price cost per usable outcome**

| Symbol | Unit | Numerator | Denominator | Window |
|--------|------|-----------|-------------|--------|
| `C_tok` | tokens per usable outcome | Input + output tokens on all demands in the window | Usable outcomes | `W_ss` (and separately `W_cd`) |
| `C_tool` | tool calls per usable outcome | Tool calls on all demands in the window | Usable outcomes | same |
| `C_cmp` | compute seconds per usable outcome | Model and tool runtime seconds | Usable outcomes | same |
| `C_hum` | human minutes per usable outcome | Human minutes spent on guidance, touches, and review | Usable outcomes | same |

```
C_tok  = Tokens_total / N_usable
C_tool = ToolCalls_total / N_usable
C_cmp  = ComputeSeconds_total / N_usable
C_hum  = HumanMinutes_total / N_usable
```

Count failed and abandoned demands in the numerators. Waste belongs in cost.

If `N_usable = 0`, record cost as undefined and fail the cost gate.

**Price-based cost (second)**

```
C_price = Price_total / N_usable
```

`Price_total` is the shop's currency cost for tokens, tools, compute, and human time in the window. Publish the price sheet with the score. Compare shops on non-price units first. Use `C_price` only inside one shop, or across shops that share a price sheet.

### 3.7 Cycle Time and Cycle-Time Variance

| Field | Definition |
|-------|------------|
| Symbol | `CT` for cycle time; `CTV` for variance |
| Unit | Clock time from demand start to accepted outcome |
| Start | Timestamp when the demand is accepted by the system |
| End | Timestamp when the outcome is accepted as usable |
| Window | `W_ss`; also report `W_cd` median as adaptation time |
| Direction | Lower median and lower variance are better |

For each usable outcome `j`:

```
CT_j = t_accepted_j - t_demand_j
```

Report:

```
CT_median = median(CT_j)
CT_p90    = percentile_90(CT_j)
CT_mean   = mean(CT_j)
s         = sample stdev(CT_j) with divisor (n - 1)
CTV       = s / CT_mean
```

`CTV` is the coefficient of variation, so shops can compare spread across different time units. Also publish the raw sample standard deviation in minutes.

Guard: compute `CTV` only when `N_usable >= 2` and `CT_mean > 0`. Otherwise record `CTV` as undefined and treat the `CTV` gate as `insufficient sample`.

Rules:

- Exclude rejected and abandoned demands from cycle-time median. Count them in defect rate and cost.
- Include human wait time. The consumer experiences end-to-end time.
- Speed gates stay closed until defect-class and cost-class gates pass ([D5](../../decisions/0005-priority-defects-cost-speed.md)).

### 3.8 Y map to the three dimensions

| Dimension | Primary Ys |
|-----------|------------|
| Steady state | `DR`, `HTR_ss`, `GV`, `GT`, non-price cost, `CT_median`, `CTV` |
| Changing demand | `ADR`, `AdaptationPenalty`, `HTR_cd`, changing-demand `GV`, adaptation time |
| Production isolation | `IE`, `EscapeRate`, human scaffolding on isolation (touches during isolate-test-promote) |

---

## 4. Weights, level gates, and scoring procedure

### 4.1 Why hard gates beat a weighted average

A weighted average lets one strong Y hide a failed Y. A fast, cheap system with a high defect rate can still post a high composite number.

This model rejects that trade ([D5](../../decisions/0005-priority-defects-cost-speed.md), [D9](../../decisions/0009-weights-and-levels.md)):

- Level bars are pass/fail spec limits.
- Defect-class gates close first.
- Cost-class gates close second.
- Speed-class gates close third, and only after defects and cost are acceptable.
- Weights rank the next improvement inside the current level. They never buy a higher level.

### 4.2 Default weights (ranking only)

Shops may change these weights. Defaults follow [D5](../../decisions/0005-priority-defects-cost-speed.md):

| Class | Default class weight | Default Y split inside the class |
|-------|----------------------|----------------------------------|
| Defects | 0.60 | `DR` 0.15, `ADR` 0.12, `AdaptationPenalty` 0.10, `HTR` 0.13, `IE` 0.10 |
| Cost | 0.30 | `C_tok` 0.08, `C_tool` 0.06, `C_cmp` 0.06, `C_hum` 0.07, `C_price` 0.03 |
| Speed | 0.10 | `CT_median` 0.06, `CTV` 0.04 |

`HTR` is the ranking weight for `HTR_ss`. `HTR_cd` remains a hard gate even when a shop leaves it unweighted.

`GV` and `GT` sit with defects at compounding levels, because excess or rising guidance is a quality miss against those specs. Proposed split when compounding applies: take 0.05 from `DR` and 0.05 from `HTR`, then assign `GV` 0.05 and `GT` 0.05. After that split, Defects remains 0.60: `DR` 0.10, `ADR` 0.12, `AdaptationPenalty` 0.10, `HTR` 0.08, `IE` 0.10, `GV` 0.05, `GT` 0.05.

A weight of 0 removes a Y from the improvement ranking. The Y still gates the level if its bar fails ([D9](../../decisions/0009-weights-and-levels.md)).

**Area 5 House of Quality scale.** The decimal class weights `0.60 / 0.30 / 0.10` are the same D5 priority as Area 5's standard `9 / 3 / 1` ordinal scale: defects, then cost, then speed. Area 2 uses the decimals for `RankScore_i`. Area 5 uses `9 / 3 / 1` as the House of Quality row weights. Both keep defects above cost above speed.

### 4.3 Exact gate formula

For claimed level `L` of a chosen system type:

When a mandatory Y is `not shown`, that Y fails closed: it cannot satisfy its comparison to `Bar(L)` and `Pass(L)` is false until the Y is shown. Walk-down still uses only levels whose mandatory gates are all shown; a `not shown` Y at the candidate level blocks that level even if other numeric gates would pass.

```
PassDefects(L) =
    DR <= DR_max(L)
    AND ADR <= ADR_max(L)
    AND AdaptationPenalty <= AP_max(L)
    AND HTR_ss <= HTR_ss_max(L)
    AND HTR_cd <= HTR_cd_max(L)
    AND IE >= IE_min(L)
    AND (GV_max(L) is undefined OR GV <= GV_max(L))
    AND CompoundingOK(L)

PassCost(L) =
    PassDefects(L)
    AND C_tok <= C_tok_max(L)
    AND C_tool <= C_tool_max(L)
    AND C_cmp <= C_cmp_max(L)
    AND C_hum <= C_hum_max(L)

PassSpeed(L) =
    PassCost(L)
    AND CT_median <= CT_median_max(L)
    AND CTV <= CTV_max(L)

Pass(L) = PassSpeed(L)
         AND every required dimension sample is sufficient
         AND no mandatory Y for level L is `not shown`

Level = max { L | every mandatory gate for L is shown (not `not shown`) AND Pass(L) is true }
If that set is empty, Level = 0 (Below Level 1)
```

`PassCost` includes `PassDefects`. `PassSpeed` includes `PassCost`. Speed never lifts a level that failed defects or cost.

`HTR_cd_max`, `C_tok_max`, `C_tool_max`, and `C_cmp_max` are domain-calibrated bars. Section 4.4 publishes worked-example domain defaults for domain-calibrated cost bars. A shop writes its domain values before a level claim.

If `GV_max(L)` is `none`, skip the `GV` cap for that level. Levels 1 and 2 use that rule.

If the shop has no price sheet, skip `C_price` in ranking and keep non-price cost gates.

**CompoundingOK(L)** ([D13](../../decisions/0013-compounding-performance-levels.md)):

Per [D20](../../decisions/0020-aps-compounding-and-operator-shift.md) and [Area 3](03-aps-compounding.md): APS stays at 4 levels. Compounding starts at APS level 2, as soon as the system has a component with a feedback loop that can be improved and added to. APS level 4 requires system-owned compounding. See [Area 3](03-aps-compounding.md) for operator-transfer vocabulary (`HCS`, `OTR`, Check C).

| Type | Compounding required from | Rule |
|------|---------------------------|------|
| Prompt-Driven | level 3 | `GT` declining on recurring domains, and `DR` holds or falls |
| Process-Driven | level 4 | human intervention trend declining, and outcome quality holds or rises |
| Agent-Driven | level 3 | `GT` declining on repeated domain work, and outcome quality holds or rises |
| APS | level 2 | from level 2, a feedback-loop component improves and is added to, with outcome quality held or rising; at level 4, that compounding is system-owned |

### 4.4 Agent-Driven bars (`v0.3.0 provisional`)

These bars make the formula usable for scoring. Label: **`v0.3.0 provisional`**. Other types need the same table shape in v0.3.0.

Fixed bars (same for every shop):

| Level | `DR_max` | `ADR_max` | `AP_max` | `HTR_ss_max` | `IE_min` | `GV_max` | Compounding | `C_hum_max` | `CT_median_max` | `CTV_max` |
|-------|----------|-----------|----------|--------------|----------|----------|-------------|-------------|-----------------|-----------|
| 1 | 0.50 | 0.70 | 0.30 | 200 | 0 | none | no | 40 min | 1 day | 1.50 |
| 2 | 0.35 | 0.55 | 0.25 | 120 | 20 | none | no | 25 min | 8 h | 1.20 |
| 3 | 0.20 | 0.40 | 0.20 | 80 | 50 | 800 tokens | `GT` declining | 15 min | 4 h | 0.80 |
| 4 | 0.10 | 0.25 | 0.15 | 20 | 75 | 300 tokens | `GT` declining | 8 min | 2 h | 0.50 |
| 5 | 0.05 | 0.15 | 0.10 | 0 | 90 | 80 tokens | `GT` declining or `GV` near zero with quality held | 3 min | 1 h | 0.35 |

Agent level 4 uses a tight touch rate limit (`HTR_ss_max = 20`). Agent level 5 is the top of the steady-state touch dimension, so `HTR_ss_max = 0` ([D9](../../decisions/0009-weights-and-levels.md)).

Domain-calibrated bars (worked-example bugfix domain defaults; replace per shop):

| Level | `HTR_cd_max` | `C_tok_max` | `C_tool_max` | `C_cmp_max` |
|-------|--------------|-------------|--------------|-------------|
| 1 | 250 | 20000 | 20 | 400 |
| 2 | 160 | 12000 | 12 | 240 |
| 3 | 120 | 8000 | 10 | 180 |
| 4 | 40 | 5000 | 6 | 120 |
| 5 | 0 | 3000 | 4 | 80 |

These four bars stay in the gate formula for every domain. Each shop replaces the numbers with its own domain calibration before claiming a level. Human-minute and defect bars can publish first because they compare across shops more cleanly.

Until `v0.3.0` publishes numeric level tables for non-Agent system types, **Autonomous Production System (APS)** level claims are gated by the APS quiz mandatory gates plus [Area 3](03-aps-compounding.md) mandatory gates (`A_k`, operator transfer, written true exceptions) and [Area 4](04-adversarial-hardening.md) mandatory gates (coordination row, audit coverage `C`, `SMR`, epochs).

### 4.5 Improvement ranking inside a level

After the level is assigned, rank gaps for the next level `L+1` (or for holding the top level):

```
Gap_i = 0                              if Y_i already meets the next bar
Gap_i = (Y_i - Bar_i) / Bar_i          for lower-is-better Ys, when Bar_i > 0
Gap_i = Y_i                            for lower-is-better Ys, when Bar_i == 0
Gap_i = (Bar_i - Y_i) / Bar_i          for higher-is-better Ys, when Bar_i > 0
Gap_i = 0                              for higher-is-better Ys, when Bar_i == 0

RankScore_i = Weight_i * Gap_i
```

Sort `RankScore_i` descending. That ordered list is the improvement queue. House of Quality mapping from CTPs to these Ys belongs to Area 5 ([D9](../../decisions/0009-weights-and-levels.md)).

### 4.6 Scoring procedure

1. Declare system type, boundary, domains, and acceptance rules.
2. Choose assurance path (section 5) and collect the windows in section 2.
3. Compute every Y with the formulas in section 3. Mark any mandatory Y without measurement as `not shown`.
4. Start at the top level of that type and walk downward.
5. Assign the highest `L` whose mandatory gates are all shown and `Pass(L)` is true. If no level passes, assign `Level = 0 (Below Level 1)`.
6. Publish every `not shown` mandatory Y in the blocking-gates list for the assigned level.
7. Attach the assurance label.
8. Rank gaps to the next bar with the shop's weights.
9. Re-score after a constituent change or after more runs on the same domain ([D3](../../decisions/0003-whole-system-external-measurement.md)).

### 4.7 Worked scoring example

**System:** Agent-Driven bugfix helper for one product team.  
**Claim under test:** Agent-Driven level 3.  
**Window:** 30 days. Samples meet the minima.

**Raw measurements**

| Raw count | Value |
|-----------|-------|
| Steady-state completed demands `N_ss` | 40 |
| Steady-state defective outcomes `D_ss` | 6 |
| Changing-demand completed outcomes `N_cd` | 10 |
| Changing-demand defective outcomes `D_cd` | 4 |
| Human touches on steady-state demands `T` | 28 |
| Human touches on changing-demand outcomes | 8 |
| Guidance tokens on steady-state demands `G` | 16800 |
| Recurring-domain series | 12 demands, `GV` falling |
| Isolation: defects caught `D_caught` | 5 |
| Isolation: defects escaped `D_escaped` | 3 |
| Production-bound changes | 8 |
| Usable outcomes `N_usable` | 34 |
| Total tokens | 180000 |
| Total tool calls | 210 |
| Total compute seconds | 4200 |
| Total human minutes | 310 |
| Total price | 42 currency units |
| Cycle times of usable outcomes | median 46 min, mean 58 min, sample stdev 31 min (`n - 1`), p90 140 min |

**Formulas**

```
DR  = 6 / 40 = 0.15
ADR = 4 / 10 = 0.40
AdaptationPenalty = 0.40 - 0.15 = 0.25
HTR_ss = 100 * 28 / 40 = 70
HTR_cd = 100 * 8 / 10 = 80
GV = 16800 / 40 = 420
GT_rel = -0.04   (declining)
IE = 100 * 5 / (5 + 3) = 62.5
C_tok  = 180000 / 34 = 5294.12
C_tool = 210 / 34 = 6.18
C_cmp  = 4200 / 34 = 123.53
C_hum  = 310 / 34 = 9.12
C_price = 42 / 34 = 1.24
CT_median = 46 min
CTV = 31 / 58 = 0.53
```

`N_usable = 34 >= 2` and `CT_mean = 58 > 0`, so `CTV` is defined. Cost and cycle-time figures use two decimal places, except `IE = 62.5` and `CTV = 0.53`.

**Level 3 gates (1:1 with `PassDefects`, `PassCost`, and `PassSpeed`)**

| Gate | Bar | Actual | Result |
|------|-----|--------|--------|
| `DR` | <= 0.20 | 0.15 | pass |
| `ADR` | <= 0.40 | 0.40 | pass |
| `AdaptationPenalty` | <= 0.20 | 0.25 | fail |
| `HTR_ss` | <= 80 | 70 | pass |
| `HTR_cd` | <= 120 | 80 | pass |
| `IE` | >= 50 | 62.5 | pass |
| `GV` | <= 800 | 420 | pass |
| Compounding | `GT` declining | declining | pass |
| `C_tok` | <= 8000 | 5294.12 | pass |
| `C_tool` | <= 10 | 6.18 | pass |
| `C_cmp` | <= 180 | 123.53 | pass |
| `C_hum` | <= 15 | 9.12 | pass |
| `CT_median` | <= 4 h | 46 min | pass |
| `CTV` | <= 0.80 | 0.53 | pass |

`PassDefects(3)` fails on `AdaptationPenalty`. Cost and speed stay closed because defects are not yet acceptable.

**Level 2 gates (walk-down)**

| Gate | Bar | Actual | Result |
|------|-----|--------|--------|
| `DR` | <= 0.35 | 0.15 | pass |
| `ADR` | <= 0.55 | 0.40 | pass |
| `AdaptationPenalty` | <= 0.25 | 0.25 | pass |
| `HTR_ss` | <= 120 | 70 | pass |
| `HTR_cd` | <= 160 | 80 | pass |
| `IE` | >= 20 | 62.5 | pass |
| `GV` | none | 420 | pass |
| Compounding | not required | n/a | pass |
| `C_tok` | <= 12000 | 5294.12 | pass |
| `C_tool` | <= 12 | 6.18 | pass |
| `C_cmp` | <= 240 | 123.53 | pass |
| `C_hum` | <= 25 | 9.12 | pass |
| `CT_median` | <= 8 h | 46 min | pass |
| `CTV` | <= 1.20 | 0.53 | pass |

Level 2 allows `AP_max` 0.25, so `0.25` passes. Every other level 2 bar also passes. **Assigned level: Agent-Driven, level 2.**

**Why a weighted average would mislead**

Suppose a shop scored goodness as `1 - DR/0.50`, plus high marks for 46-minute cycle time and modest token cost. A composite near 0.80 would hide the changing-demand miss. The hard gate keeps the result at level 2 until adaptation quality meets the level 3 bar.

**Improvement ranking at level 2, aiming at level 3**

Level 3 is a compounding level, so ranking uses the compounding defect split. Cost and speed already meet the level 3 bars, so their gaps are 0.

| Y | Weight | Actual | Level 3 bar | Gap | RankScore |
|---|--------|--------|-------------|-----|-----------|
| `AdaptationPenalty` | 0.10 | 0.25 | 0.20 | `(0.25 - 0.20) / 0.20 = 0.25` | `0.10 * 0.25 = 0.025` |
| `DR` | 0.10 | 0.15 | 0.20 | 0 | 0 |
| `ADR` | 0.12 | 0.40 | 0.40 | 0 | 0 |
| `HTR_ss` | 0.08 | 70 | 80 | 0 | 0 |
| `IE` | 0.10 | 62.5 | 50 | 0 | 0 |
| `GV` | 0.05 | 420 | 800 | 0 | 0 |
| `GT` | 0.05 | declining | declining | 0 | 0 |

Largest `RankScore` first: `AdaptationPenalty` at 0.025. Every other ranked Y scores 0.

The next work is changing-demand quality: isolate the new domain, add recovery, and re-measure `ADR` and `AdaptationPenalty`.

---

## 5. Assurance labels

[D11](../../decisions/0011-assurance-labels.md) names exactly three labels: **Self-reported**, **Harness-measured**, and **Externally audited**. A label never gates a level ([D19](../../decisions/0019-operational-definitions-and-scoring.md)).

| Label | Who it serves |
|-------|---------------|
| Self-reported | Individual expert scoring from daily work, including dated manual logs |
| Harness-measured | Organization tracking Ys with telemetry |
| Externally audited | Comparability across shops with independent recompute |


### 5.1 Self-reported

Dated manual logs sit inside **Self-reported**. A shop may score from memory, a tally sheet, or a dated demand log. All of those paths stay inside Self-reported.

**Allowed evidence**

- Operator notes, memory of recent work, and a simple tally sheet
- A dated manual log of demands, defects, touches, guidance, and isolation events
- Word counts or estimated tokens
- Pass/fail marks against a written acceptance rule

**Minimum evidence ([D19](../../decisions/0019-operational-definitions-and-scoring.md))**

| Item | Minimum |
|------|---------|
| Steady-state completed demands | 10 (always tagged **Self-reported** when this floor is used) |
| Changing-demand events | 1 event with 5 completed demands |
| Isolation changes, if claiming `IE` | 3 |
| Written acceptance rule | required |
| Window dates | required |

When a dated log is kept, record demand id, domain, start, end, defect yes/no, touch count, guidance size, and usable yes/no, plus isolation change id, defects caught, and defects escaped. A Self-reported score that meets the Section 2 sample minima may use the default windows.

**Drawing a sample from an artifact-based log.** When the scorer uses a Self-reported artifact-based log (not memory alone), draw the steady-state sample from the declared atomic outcome unit: take the 10 most recent completed units of that outcome unit inside the current 30-day window. If fewer than 10 such units exist, record `insufficient sample` for steady-state Ys that need the sample.

**Rules**

- Mark every estimated Y as estimated.
- Publish the tally or log with the result.
- Level claims above Agent 3, Process 4, Prompt 3, or APS 2 should recommend a harness ([D11](../../decisions/0011-assurance-labels.md)). The recommendation is advisory.

### 5.2 Harness-measured

**Required capture**

- Demand start and accept timestamps
- Outcome pass/fail against stored acceptance checks
- Human touch events
- Guidance token counts from the actual prompt and correction text
- Token, tool-call, and compute-second counters
- Isolation events: detect, contain, promote, escape

**Minimum evidence**

| Item | Minimum |
|------|---------|
| Steady-state completed demands | **Canonical `W_ss`:** 30 calendar days, minimum 20 completed demands ([D19](../../decisions/0019-operational-definitions-and-scoring.md)) |
| Changing-demand completed demands | 10 per declared event |
| Isolation changes | 5 |
| Repeatability | recompute the same Ys from stored logs and match within 1% |

The harness measures the whole system from the outside ([D3](../../decisions/0003-whole-system-external-measurement.md)). Internal CTP telemetry may sit beside the Ys and stays advisory ([D6](../../decisions/0006-lss-ys-and-ctps.md)).

### 5.3 Externally audited

- Harness-measured evidence, plus
- An independent reviewer recomputes every gated Y from the raw log, and
- The reviewer confirms the system boundary and acceptance rules.

### 5.4 Label display

Publish one of:

```
Agent-Driven, level 2, Self-reported
Agent-Driven, level 2, Harness-measured
Agent-Driven, level 2, Externally audited
```

Keep the level and the label in separate fields. A high label on a low level is valid. A high level on a Self-reported label is valid for the shop's own improvement.

---

## 6. Top-row table fix (D17 item 3)

### 6.1 The exact issue

[D17](../../decisions/0017-deferred-open-items.md) item 3 records that the top rows of the Agent and Process tables name a gate to a next level that does not exist yet.

- Process-Driven tops out at level 5.
- Agent-Driven tops out at level 5.
- A "next level" or "gate to level 6" cell on those rows points at a missing level.

The current [README](../../README.md) lists condensed level lines and has no Next-level column. The defect still matters for v0.2.0 level pages and for any restored tables. Copy that tells a top-level system to "reach the next gate" sends the reader to a level the model does not define.

Prompt-Driven tops out at level 4. APS stays at 4 levels under the 2026-12-25 lock. Compounding starts at APS level 2, and APS level 4 requires system-owned compounding. Those top rows need the same maintenance pattern once their tables exist.

### 6.2 Replacement structure ([D19](../../decisions/0019-operational-definitions-and-scoring.md))

Adopt **Hold and compound** plus [D17](../../decisions/0017-deferred-open-items.md) maintenance checks on **every** system type's top row. Remove phantom gates to non-existent next levels. Use one table shape for every type.

| Column | Levels below the top | Top level |
|--------|----------------------|-----------|
| Level | n | top |
| Steady state | spec for this level | spec to hold |
| Changing demand | spec for this level | spec to hold |
| Production isolation | spec for this level | spec to hold |
| Next gate | named bars for level n+1 | **Hold and compound** |
| Maintenance | optional | required wording below |

Drop any "level 6" or "next level" pointer from Agent level 5 and Process level 5.

### 6.3 Proposed top-level wording

**Process-Driven level 5**

- Steady state: improves from its own outcomes; human intervention rate stays low; outcome quality holds or rises.
- Changing demand: absorbs a new demand type with a smaller adaptation penalty than level 4.
- Production isolation: detects, contains, and promotes with the level 5 isolation bar.
- Next gate: Hold and compound. Keep defect, cost, and speed bars. Show compounding: each new demand type costs less guidance, information, and time to absorb than the last ([D12](../../decisions/0012-terms-performance-compounding.md)).
- Maintenance: re-baseline when domain, constituents, or success criteria change. Confirm that falling intervention comes from the process, and record that a human-edited process can mimic self-improvement ([D17](../../decisions/0017-deferred-open-items.md)).

**Agent-Driven level 5**

- Steady state: guidance volume near zero on stable work; outcome quality holds or rises; human touch rate meets the level 5 zero-touch bar (`HTR_ss_max = 0`).
- Changing demand: new goals in the same operating set need little added guidance; adaptation penalty stays inside the level 5 bar.
- Production isolation: isolation effectiveness stays at the level 5 bar with little human scaffolding.
- Next gate: Hold and compound. Keep defect, cost, and speed bars. Show compounding on new demand types ([D12](../../decisions/0012-terms-performance-compounding.md), [D13](../../decisions/0013-compounding-performance-levels.md)).
- Maintenance: re-baseline when constituents change so a model or tool swap is scored as a new baseline ([D17](../../decisions/0017-deferred-open-items.md)).

**Shared top-row rule**

The top row describes how to keep the level and how compounding is checked. It does not name a further maturity level.

