# Area 5: Test dimensions and House of Quality ranking

| | |
|---|---|
| **Status** | Authoritative spec (decided 2026-12-26) |
| **Authoritative since** | v0.2.0 |
| **Calibration / tooling target** | v0.4.0 (House of Quality worksheet and calculator tooling). Normative test-dimension and ranking rules are live since v0.2.0; HoQ worksheet delivery follows the tooling target. |
| **Implements** | [D22](../../decisions/0022-test-dimensions-and-house-of-quality.md) |

**Issue:** [#11 Area 5: v0.4.0 component-to-system test dimensions and House of Quality ranking](https://github.com/Zygotic-AI/ai-systems-maturity-model/issues/11)

**Purpose:** Define (1) how component-level diagnostic tests explain whole-system failures without setting the level, and (2) how a House of Quality ranks common improvements against the Ys they move, under fixed level gates ([D9](../../decisions/0009-weights-and-levels.md)).

This spec does **not** change level bars or close [D7](../../decisions/0007-operational-definitions.md) formulas. It publishes the v0.4.0 test-dimension procedure and House of Quality ranking locked in [D22](../../decisions/0022-test-dimensions-and-house-of-quality.md). House of Quality ranking ships in the **`v0.4.0`** release together with the component-to-system matrix and pick rules ([D22](../../decisions/0022-test-dimensions-and-house-of-quality.md)).

Related reading: [README](../../README.md), [why the model](../why-the-model.md), [D7](../../decisions/0007-operational-definitions.md), [D11](../../decisions/0011-assurance-labels.md), [D13](../../decisions/0013-compounding-performance-levels.md), [D14](../../decisions/0014-system-types-not-ladder.md), [D17](../../decisions/0017-deferred-open-items.md), [D19](../../decisions/0019-operational-definitions-and-scoring.md).

---

## 1. What this spec settles

| Item | Rule |
|------|------|
| v0.4.0 test dimensions | Component tests diagnose levers. Whole-system Ys on the three [D4](../../decisions/0004-three-level-dimensions.md) dimensions still set the level ([D3](../../decisions/0003-whole-system-external-measurement.md)). |
| House of Quality ranking | Weighted Y rows, common improvement / CTP columns, published **`9 / 3 / 1`** D5 class weights ([D22](../../decisions/0022-test-dimensions-and-house-of-quality.md)), gap filter on level climbs, effort and prerequisite rules ([D6](../../decisions/0006-lss-ys-and-ctps.md), [D9](../../decisions/0009-weights-and-levels.md)). |
| Harness-measured scope | Instrumented **whole-system Ys only** ([D3](../../decisions/0003-whole-system-external-measurement.md), [D11](../../decisions/0011-assurance-labels.md)). Component diagnostic telemetry may sit beside Ys and stays advisory. |
| Memory sequencing | **Onboarding / context-loading** is the published prerequisite before **structured memory** ([D22](../../decisions/0022-test-dimensions-and-house-of-quality.md)). |

Scoring still follows [D3](../../decisions/0003-whole-system-external-measurement.md): judge the whole from the outside. Memory, harness, model, tools, prompts, gates, and isolation are levers that move the score.

Every claimed level is still judged on steady state, response to changing demand, and production isolation ([D4](../../decisions/0004-three-level-dimensions.md)).

Each system type keeps its own result. There is no combined score across types ([D14](../../decisions/0014-system-types-not-ladder.md)).

---

## 2. Two layers of test

| Layer | What it measures | What it can decide |
|-------|------------------|--------------------|
| Whole-system tests | External Ys on live demand, changing demand, and isolation | The claimed level, and whether the next gate is met |
| Component tests | Internal CTPs: prompts, retrieval/memory, tool contracts, gates, sandbox/isolation, orchestration | Which lever likely caused a Y miss |

**Rule ([D22](../../decisions/0022-test-dimensions-and-house-of-quality.md)):** a level score comes only from whole-system Ys. Component results explain a miss. They **never substitute for** and **never block** a whole-system level score.

[D6](../../decisions/0006-lss-ys-and-ctps.md) keeps the split: published measures are Ys. Internal drivers are CTPs. Relationship: **Y = f(X)**.

### 2.1 Assurance labels and harness scope

[D11](../../decisions/0011-assurance-labels.md) still applies. A shop may start by observation. A harness later records whole-system Ys for **Harness-measured** and **Externally audited** assurance. Labels never gate use of the model.

**Harness-measured** ([D22](../../decisions/0022-test-dimensions-and-house-of-quality.md), [D19](../../decisions/0019-operational-definitions-and-scoring.md)) requires instrumented **whole-system Ys only**, preserving [D3](../../decisions/0003-whole-system-external-measurement.md) external measurement. Component diagnostic runs are optional troubleshooting probes. Their telemetry may accompany Y evidence but does not satisfy the harness label and is never required to run the full component matrix for assurance ([D11](../../decisions/0011-assurance-labels.md)).

---

## 3. Component-to-system test dimensions (v0.4.0)

Release **`v0.4.0`** publishes this matrix, diagnostic flow, and the House of Quality procedure in one slice ([D22](../../decisions/0022-test-dimensions-and-house-of-quality.md)).

### 3.1 Whole-system dimensions stay primary

| D4 dimension | Whole-system question | Example Ys |
|--------------|----------------------|------------|
| Steady state | Under normal demand, do outcomes meet the claimed level bar? | Defect rate, human touch rate, guidance volume, cycle time, non-price cost units |
| Changing demand | When volume, task type, constraint, goal, or interface changes, how large is the quality hit? | Adaptation defect rate, guidance volume/trend on the new demand |
| Production isolation | Can the system isolate, test, learn, and promote before live impact, with less human scaffolding at higher levels? | Isolation effectiveness |

Exact formulas and sampling windows stay with Area 2 / [D7](../../decisions/0007-operational-definitions.md). This spec uses the Y names already listed there and in [D5](../../decisions/0005-priority-defects-cost-speed.md).

### 3.2 Component test types

Six component diagnostic test types:

| Component test | What a pass shows | What a fail usually means |
|----------------|-------------------|---------------------------|
| Prompt tests | A known task, given the standing prompt, yields a usable draft | The prompt lever is weak on that task class |
| Retrieval / memory tests | Prior context, decisions, and domain facts are recalled when the same domain returns | Context does not persist; guidance stays high |
| Tool contract tests | Tools return the declared shape, errors, and side effects | Integration breaks even when the prompt is fine |
| Gate tests | Declared checks catch the defect classes they claim to catch | Defects can leave the system unseen |
| Sandbox / isolation tests | Change can be exercised off the live path, then promoted by a named rule | Immature work can still change production directly |
| Orchestration tests | Multi-step runs complete, recover, and hand off as declared | The whole run fails even when each step looks locally fine |

These tests inspect levers named in [D3](../../decisions/0003-whole-system-external-measurement.md). They are not peer scores.

### 3.3 Matrix: component tests to D4 dimensions

Read a cell as: **this component test is a useful probe for that whole-system dimension**.

| Component test | Steady state | Changing demand | Production isolation |
|----------------|--------------|-----------------|----------------------|
| Prompt tests | First-try usable rate on known tasks | Same prompt family on a shifted task type | Prompt changes tried off the live path |
| Retrieval / memory tests | Repeat-domain work reuses prior context | New demand retrieves the recorded why and prior constraints | Memory writes stay inside the declared store; untested memory is not promoted |
| Tool contract tests | Known calls succeed with declared outputs | New args, limits, or tools fail in a declared way | Tool side effects stay in sandbox until promotion |
| Gate tests | Known defect classes are caught before acceptance | Gates cover the new demand class, or the miss is recorded | A failed gate blocks promotion |
| Sandbox / isolation tests | Sandbox is close enough to judge known work | New demand is rehearsed before live exposure | A promotion path exists and is used |
| Orchestration tests | Known multi-step runs finish with declared recovery | New steps or goals are absorbed without silent stall | Failed runs do not write to the live path |

### 3.4 How a component fail diagnoses a whole-system miss

Use this order:

1. Score the whole system on the three D4 dimensions.
2. Name the Y that missed the claimed or next-level bar.
3. Run the component tests that the matrix marks as probes for that dimension.
4. Treat a component fail as a **diagnosis**, then change the lever.
5. Re-score the whole-system Ys. The level moves only if those Ys move.

| Whole-system miss | First component probes | Typical lever |
|-------------------|------------------------|---------------|
| Defect rate high on known work | Prompt, tool contract, gate, orchestration | Gates, RCA, memory, tool contracts |
| Guidance volume stays high on repeat domain work | Retrieval / memory, prompt | Structured memory, onboarding / context-loading, knowledge base |
| Adaptation defect rate spikes | Prompt, memory, sandbox, orchestration | ADRs, isolation, knowledge base |
| Human touch rate above the claimed bar | Gate, orchestration, exception path | Exception routing, gates |
| Isolation effectiveness low | Sandbox / isolation, gate | Sandbox / production isolation, automated gates |
| Cycle time or cost units high after defects and cost are acceptable | Orchestration, tool contract, memory | Only after D5 defect and cost bars are met |

### 3.5 Why passing component tests never substitutes for a whole-system level score

A green component suite can sit next to a failing level. The reasons are structural:

- [D3](../../decisions/0003-whole-system-external-measurement.md) scores the whole system from the outside. Constituents are levers, not the score.
- Integration can fail after every local test passes. Orchestration, hand-off, and live demand expose that miss.
- A memory recall test can pass on a fixture while guidance volume on real repeat work stays flat.
- A sandbox test can pass while live work still bypasses the promotion rule. Isolation effectiveness is an external Y.
- [D9](../../decisions/0009-weights-and-levels.md) keeps level bars fixed. A strong internal CTP cannot average away a Y that misses the bar.
- [D17](../../decisions/0017-deferred-open-items.md) still applies: declining guidance or human action can be human prompt craft, silent misalignment, or coordination luck. Whole-system re-measure is the check.

**Pass rule for a claimed level:** whole-system Ys meet that level's bars on all three D4 dimensions. Component passes are supporting evidence only.

---

## 4. House of Quality improvement ranking (D6, D5, D9)

### 4.1 What the matrix is for

[D9](../../decisions/0009-weights-and-levels.md):

- Level bars stay fixed and the same for everyone.
- Weights rank which improvements to make **inside** a level.
- A Y weighted 0 can still disqualify a level.

[D5](../../decisions/0005-priority-defects-cost-speed.md): defects first, then cost (non-price units before price), then speed. Human interaction is a defect against the level claimed. Speed does not move a level until defects and cost are acceptable.

[D6](../../decisions/0006-lss-ys-and-ctps.md): rows are Ys. Columns are common improvements that act as CTPs.

### 4.2 Default Y priority weights (published D5 defaults)

Shops may change these weights ([D9](../../decisions/0009-weights-and-levels.md)). The published D5 default House of Quality row weights are **`9 / 3 / 1`** by defect class, cost class, and speed class ([D22](../../decisions/0022-test-dimensions-and-house-of-quality.md)), aligned with Area 2 default class weights **`0.60 / 0.30 / 0.10`** in [D19](../../decisions/0019-operational-definitions-and-scoring.md).

| Y (row) | D5 class | Default weight `W_i` |
|---------|----------|----------------------|
| Defect rate | Defect | 9 |
| Adaptation defect rate | Defect | 9 |
| Human touch rate | Defect against claimed level | 9 |
| Guidance volume/trend | Defect / level signal | 9 |
| Isolation effectiveness | Defect (live impact) | 9 |
| Non-price cost units | Cost | 3 |
| Cycle time | Speed | 1 |

Price-based cost stays out of this first matrix. D5 ranks non-price cost units before price.

Area 5 class weights `9 / 3 / 1` and Area 2 default class weights `0.60 / 0.30 / 0.10` both enforce [D5](../../decisions/0005-priority-defects-cost-speed.md) priority: defects, then cost, then speed. `9 / 3 / 1` is the standard House of Quality ordinal scale for ranking improvements. Area 2's `0.60 / 0.30 / 0.10` are normalized fractional weights for per-Y gap ranking. Neither scale changes a level bar ([D9](../../decisions/0009-weights-and-levels.md)).

### 4.3 Relationship strength

Each cell `R_ij` uses the classic House of Quality scale:

| Value | Meaning |
|-------|---------|
| 9 | Strong: this improvement is a primary lever for that Y |
| 3 | Moderate: useful, not primary |
| 1 | Weak: occasional or indirect effect |
| 0 | None expected |

### 4.4 House of Quality matrix (8 CTP columns)

Columns are common system improvements / CTPs.

| Y \ CTP | Structured memory | ADRs / decision records | Curated knowledge bases | Sandbox / production isolation | Automated quality gates | Onboarding / context-loading | Exception routing | Feedback / RCA loops |
|---------|-------------------|-------------------------|-------------------------|--------------------------------|-------------------------|------------------------------|-------------------|----------------------|
| Defect rate (`W=9`) | 9 | 3 | 3 | 3 | 9 | 3 | 3 | 9 |
| Adaptation defect rate (`W=9`) | 3 | 9 | 3 | 9 | 3 | 3 | 3 | 3 |
| Human touch rate (`W=9`) | 3 | 1 | 3 | 1 | 3 | 3 | 9 | 3 |
| Guidance volume/trend (`W=9`) | 9 | 3 | 9 | 1 | 1 | 9 | 1 | 3 |
| Isolation effectiveness (`W=9`) | 1 | 1 | 0 | 9 | 9 | 1 | 3 | 3 |
| Non-price cost units (`W=3`) | 3 | 1 | 3 | 3 | 3 | 3 | 3 | 3 |
| Cycle time (`W=1`) | 3 | 1 | 3 | 1 | 1 | 3 | 3 | 1 |

Why the strong cells:

- **Structured memory (9 on defect rate and guidance):** lost context causes repeat defects and keeps re-explaining high.
- **ADRs (9 on adaptation defect rate):** recorded why helps the next demand change land cleanly.
- **Knowledge bases (9 on guidance):** standing domain facts cut repeated specification.
- **Sandbox / isolation (9 on adaptation and isolation):** new demand is rehearsed off the live path.
- **Quality gates (9 on defect rate and isolation):** defects are caught, and a failed gate blocks promotion.
- **Onboarding / context-loading (9 on guidance):** the system loads standing context without a fresh human briefing.
- **Exception routing (9 on human touch rate):** true exceptions reach humans; ordinary work does not.
- **Feedback / RCA (9 on defect rate):** causes are removed, so the same defect class declines.

### 4.5 Priority scoring formula

For improvement column `j`:

```
S_j = sum_i (W_i * R_ij)
```

- `W_i` = Y priority weight from section 4.2 (or the shop's D9 weights)
- `R_ij` = relationship strength from section 4.4
- `S_j` = raw House of Quality score

Default raw scores from the matrix above:

| Rank by `S_j` | Improvement / CTP | `S_j` |
|---------------|-------------------|-------|
| 1 | Structured memory | 237 |
| 2 | Automated quality gates | 235 |
| 3 | Sandbox / production isolation | 217 |
| 4 | Feedback / RCA loops | 199 |
| 5 | Onboarding / context-loading | 183 |
| 5 | Exception routing | 183 |
| 7 | Curated knowledge bases | 174 |
| 8 | ADRs / decision records | 157 |

Worked default total for structured memory:

```
S = 9*9 + 9*3 + 9*3 + 9*9 + 9*1 + 3*3 + 1*3
  = 81 + 27 + 27 + 81 + 9 + 9 + 3
  = 237
```

### 4.6 Effort, prerequisites, gap filter, and pick rule

Raw `S_j` is impact. Sequence still needs effort, prerequisites, and (on a level climb) the gap filter.

**Effort `E_j`**

| `E_j` | Meaning | Published default |
|-------|---------|-------------------|
| 1 | Low: process or record the team can start this cycle | ADRs; onboarding / context-loading |
| 2 | Medium: a working lever with some build | Memory; knowledge bases; gates; exception routing; RCA |
| 3 | High: path, environment, and promotion rule | Sandbox / production isolation |

**Prerequisite rule ([D22](../../decisions/0022-test-dimensions-and-house-of-quality.md))**

| Improvement | Start only after |
|-------------|------------------|
| Structured memory | Onboarding / context-loading names what must persist |
| Automated quality gates | Defect classes for the domain are declared |
| Sandbox / production isolation | Live path and promotion rule are named |
| Feedback / RCA loops | Defects are being recorded against acceptance criteria |
| Others | No extra prerequisite in this spec |

**Eligible set:** drop any CTP whose prerequisite is unmet. Keep the prerequisite itself in the eligible set.

**Gap filter (required when ranking a level climb, [D22](../../decisions/0022-test-dimensions-and-house-of-quality.md)):** set `W_i = 0` for any Y that already meets the **next** level's bar. Any Y whose next-level gate is **`not shown`** or whose numeric next-level bar is not yet published stays active in the gap filter (`W_i` stays non-zero). Level gates stay fixed ([D9](../../decisions/0009-weights-and-levels.md)); the filter affects improvement ranking only. Zero weight does not waive a disqualifying fail.

**Sequencing score**

```
P_j = S_j / E_j
```

**Pick rule**

1. Measure whole-system Ys. Confirm the claimed level and the next gate.
2. Keep D5 order: if any defect-class Y misses the bar, rank with defect weights still at 9. Do not chase cycle time first.
3. On a **level climb**, apply the gap filter (section above) before computing `S_j`.
4. Compute `S_j` for every CTP.
5. Apply the prerequisite rule. Rank only eligible CTPs.
6. Rank eligible CTPs by `S_j`. If two scores are equal, pick the higher `P_j` (lower effort).
7. If two eligible CTPs are still tied on both `S_j` and `P_j`, prefer the prerequisite that unlocks the highest-`S_j` blocked CTP.
8. Take the top 2 as a two-step wave when the first pick is a prerequisite: sequence that prerequisite first, then the newly unlocked top-`S_j` CTP second. If the first pick unlocks no blocked CTP, take the next eligible CTP from the ranking. Change those levers. Re-measure whole-system Ys.

`P_j` is a sequencing aid. It does not rewrite `S_j`, and it does not change a level bar.

Default `P_j` values:

| Improvement / CTP | `S_j` | `E_j` | `P_j` |
|-------------------|-------|-------|-------|
| Onboarding / context-loading | 183 | 1 | 183.0 |
| ADRs / decision records | 157 | 1 | 157.0 |
| Structured memory | 237 | 2 | 118.5 |
| Automated quality gates | 235 | 2 | 117.5 |
| Feedback / RCA loops | 199 | 2 | 99.5 |
| Exception routing | 183 | 2 | 91.5 |
| Curated knowledge bases | 174 | 2 | 87.0 |
| Sandbox / production isolation | 217 | 3 | 72.3 |

The pick rule ranks by `S_j` first, so memory and gates still lead the default list. `P_j` breaks an `S_j` tie. A remaining `S_j` and `P_j` tie prefers the prerequisite that unlocks the highest-`S_j` blocked CTP.

---

## 5. Worked example: Agent-Driven Level 2 aiming at Level 3

### 5.1 Situation

**Claim today:** Agent-Driven, Level 2 ([README](../../README.md)).

**Next gate:** Agent-Driven, Level 3. Same domain needs less guidance over time; context persists. Compounding performance is required from Agent Level 3 ([D13](../../decisions/0013-compounding-performance-levels.md)).

**Whole-system observation (self-reported is allowed, [D11](../../decisions/0011-assurance-labels.md)):**

| Y | Reading | Against Level 3 |
|---|---------|-----------------|
| Defect rate | Repeat-domain tasks still need repair | Miss |
| Adaptation defect rate | A new constraint causes a quality hit | Miss |
| Human touch rate | Moderate; Level 2 still allows this | Meets Level 2; not the Level 3 headline |
| Guidance volume/trend | Flat on repeated domain work | Miss (Level 3 signal) |
| Isolation effectiveness | Weak, humans still promote | Watch; Level 3 headline is guidance trend and persistence |
| Non-price cost units | High because of re-explaining | Follows the defect misses |
| Cycle time | Acceptable | Do not optimize first ([D5](../../decisions/0005-priority-defects-cost-speed.md)) |

**Component diagnosis:**

| Component test | Result | Reading |
|----------------|--------|---------|
| Prompt tests | Pass on known tasks | Prompt lever is not the first suspect |
| Retrieval / memory tests | Fail on repeated domain work | Context does not persist |
| Tool contract tests | Pass | Tools are not the first suspect |
| Gate tests | Partial | Some defects still escape |
| Sandbox / isolation tests | Weak | Isolation is immature |
| Orchestration tests | Pass with human recovery | Matches Level 2 "basic recovery" |

The memory fail explains the guidance miss. The Level 3 claim still waits on the whole-system guidance trend.

### 5.2 Gap filter for this climb

Per [D22](../../decisions/0022-test-dimensions-and-house-of-quality.md), Ys that already meet the next level's bar get `W_i = 0` for this ranking pass:

| Y | Gap weight |
|---|------------|
| Defect rate | 9 |
| Adaptation defect rate | 9 |
| Guidance volume/trend | 9 |
| Human touch rate | 0 |
| Isolation effectiveness | 0 |
| Non-price cost units | 0 |
| Cycle time | 0 |

Isolation stays on the D4 scorecard. It is simply not the first improvement target for this Level 2 to Level 3 climb.

### 5.3 Gap scores

```
S_j = 9*R_defect + 9*R_adaptation + 9*R_guidance
```

| Improvement / CTP | `S_j` | `E_j` | `P_j` | Prerequisite met? |
|-------------------|-------|-------|-------|-------------------|
| Structured memory | 189 | 2 | 94.5 | No, until context-loading exists |
| Onboarding / context-loading | 135 | 1 | 135.0 | Yes |
| Feedback / RCA loops | 135 | 2 | 67.5 | Yes, if defects are recorded |
| Curated knowledge bases | 135 | 2 | 67.5 | Yes |
| ADRs / decision records | 135 | 1 | 135.0 | Yes |
| Sandbox / production isolation | 117 | 3 | 39.0 | Yes if paths are named |
| Automated quality gates | 117 | 2 | 58.5 | Yes if defect classes exist |
| Exception routing | 63 | 2 | 31.5 | Yes |

Memory calculation:

```
S_memory = 9*9 + 9*3 + 9*9 = 81 + 27 + 81 = 189
```

### 5.4 Top 2 improvements

Eligible ranking after the prerequisite rule: Structured memory is blocked (`Prerequisite met? = No`). Onboarding / context-loading and ADRs / decision records tie at `S_j = 135` and `P_j = 135.0`.

1. **Onboarding / context-loading processes.** Tied with ADRs at `135 / 135.0`. The prerequisite-unlock tie-breaker prefers Onboarding, because it unlocks Structured memory (`S_j = 189`), the highest-`S_j` blocked CTP. Gives the agent a standing load of domain context, so guidance on repeat work can fall.
2. **Structured memory.** Two-step wave: after Onboarding lands, memory becomes eligible and is the newly unlocked top-`S_j` CTP (`S_j = 189`). Memory is the lever that makes "context persists" true on the next run.

Then re-measure:

- Whole-system guidance volume/trend on repeated domain work
- Repeat-work defect rate
- Adaptation defect rate on the next constraint change

If those Ys do not move, the Level 3 claim stays unmet, even if memory unit tests now pass.

RCA, knowledge bases, and ADRs stay in the next wave. Gates and isolation stay visible for later climbs and for the D4 isolation dimension. They are not the first two picks for this specific Level 3 gap.

---

## 6. Deferred to other areas

- System boundary and per-domain defect criteria: Area 1 / [D8](../../decisions/0008-system-scope-test-open.md), [D17](../../decisions/0017-deferred-open-items.md) item 1.
- Exact Y formulas, sampling windows, and level bars: Area 2 / [D7](../../decisions/0007-operational-definitions.md).
- Re-baselining, human-learning confound, silent misalignment, coordination fragility: Area 4 / [D17](../../decisions/0017-deferred-open-items.md).

Until those land, a shop can still run the two-layer tests and the House of Quality by observation, with a self-reported assurance label ([D11](../../decisions/0011-assurance-labels.md)).