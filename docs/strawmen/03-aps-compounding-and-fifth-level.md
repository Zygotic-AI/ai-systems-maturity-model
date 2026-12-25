# Straw Man Design (Draft for Review)

**Area 3: APS compounding placement and fifth level**

| | |
|---|---|
| **Status** | Straw Man Design (Draft for Review) |
| **Issue** | [#9 Area 3: Autonomous Production System (APS) compounding and fifth level](https://github.com/Zygotic-AI/ai-systems-maturity-model/issues/9) |
| **Locked review position** | Richard, 2026-12-25: keep 4 APS levels; compounding starts at APS Level 2; system-owned compounding is required at APS Level 4 |
| **Decisions in play** | [D12](../../decisions/0012-terms-performance-compounding.md), [D13](../../decisions/0013-compounding-performance-levels.md), [D14](../../decisions/0014-system-types-not-ladder.md) |
| **Also used** | [D3](../../decisions/0003-whole-system-external-measurement.md), [D4](../../decisions/0004-three-level-dimensions.md), [D5](../../decisions/0005-priority-defects-cost-speed.md), [D7](../../decisions/0007-operational-definitions.md), [D9](../../decisions/0009-weights-and-levels.md), [D11](../../decisions/0011-assurance-labels.md), [D17](../../decisions/0017-deferred-open-items.md) |
| **Current model** | [README.md](../../README.md), [why-the-model.md](../why-the-model.md) |
| **Cross-PR alignment** | Area 4 operator-swap vocabulary on [Issue #10](https://github.com/Zygotic-AI/ai-systems-maturity-model/issues/10); assurance labels stay the three [D11](../../decisions/0011-assurance-labels.md) names only |

This draft is a starting point for review. It does not change the published model until a later decision record accepts or revises it. The filename still names the original fifth-level question. The locked review position below keeps four APS levels.

---

## 1. What this draft settles

[D13](../../decisions/0013-compounding-performance-levels.md) already requires compounding performance from:

- Prompt-Driven level 3 and up
- Process-Driven level 4 and up
- Agent-Driven level 3 and up

[D13](../../decisions/0013-compounding-performance-levels.md) left APS placement open and recorded a proposed rule: what compounds must shift from the human to the system as levels rise, so a skilled operator cannot carry a system above its true level.

**Compounding-start principle (Richard, 2026-12-25).** Compounding starts as soon as there is a component in place that has a feedback loop (can be improved) and can be added to.

**Locked APS structure (Richard, 2026-12-25):**

1. Keep **4 APS levels**. Do not add a fifth level.
2. Start compounding at **APS Level 2**, where defined exception routing is an improvable, addable feedback-loop component. This matches Process Level 4, where the system detects and routes its own failures.
3. Allow human-assisted compounding at APS Levels 2 and 3.
4. Require **system-owned** compounding at **APS Level 4**. The claim must survive an operator swap.
5. Confirm and operationalize the D13 human-to-system shift with observable tests.

APS stays its own type. Scores stay per type. There is no combined ladder score ([D14](../../decisions/0014-system-types-not-ladder.md)).

Assurance labels stay the three [D11](../../decisions/0011-assurance-labels.md) names only: **Self-reported**, **Harness-measured**, **Externally audited**. A label is never a gate.

---

## 2. Current four APS levels

From [README.md](../../README.md). Each level is also judged on steady state, changing demand, and production isolation ([D4](../../decisions/0004-three-level-dimensions.md)).

| Level | Current definition | Primary signal today |
|---|---|---|
| 1 | Agents and processes exist; humans still initiate and hand off. | Percentage of outcomes needing human start or hand-off |
| 2 | Coordinated runs finish with defined exception routing. | Percentage of runs that complete without restart |
| 3 | Continuous outcomes; only true exceptions reach humans. | Percentage of outcomes with no human action |
| 4 | Maintains quality and adapts to new goals with declining human involvement. | Human action rate trend; adaptation time; outcome quality stability |

What the current table already implies:

- Level 1 is about getting a production loop to exist. Humans still start and hand off most work. There is no closed feedback loop yet.
- Level 2 adds defined exception routing. That route can be improved and added to after each run.
- Level 3 is continuous production. Only true exceptions reach humans. Compounding can already be in motion.
- Level 4 already talks like compounding: new goals, declining human involvement, quality held.

What the current table leaves open:

- It never names the [D12](../../decisions/0012-terms-performance-compounding.md) compounding cut.
- Level 4 can be passed by a skilled operator who absorbs each new goal personally.
- Level 3 can look better while "true exception" drifts ([D17](../../decisions/0017-deferred-open-items.md) silent misalignment).
- Coordination failures can rise as scope grows even while autonomy metrics improve ([D17](../../decisions/0017-deferred-open-items.md) coordination fragility).

[D12](../../decisions/0012-terms-performance-compounding.md) definition used below:

- **Performance** = e/e at a point in time.
- **Compounding performance** = e/e that keeps rising, measured from the outside as each new kind of demand costs less guidance, information, and time to absorb than the last.

Human interaction is a defect against the level claimed ([D5](../../decisions/0005-priority-defects-cost-speed.md)).

---

## 3. Candidate designs

Four placements were compared against the compounding-start principle and the locked 4-level structure.

- Does compounding start when an improvable, addable feedback-loop component exists?
- Can Level 1 still be claimed by holding limits, without proving compounding ([D12](../../decisions/0012-terms-performance-compounding.md))?
- Does Level 4 stop a skilled operator from carrying the top claim ([D13](../../decisions/0013-compounding-performance-levels.md) proposed rule, [D17](../../decisions/0017-deferred-open-items.md) human-learning confound)?
- Does the design keep APS scoring as its own whole ([D14](../../decisions/0014-system-types-not-ladder.md))?

### 3.1 Keep four levels, compounding from Level 2 (locked)

Level 2 is the first APS rung with defined exception routing. That route is a closed feedback loop: exceptions return to a named path, the path can be improved, and new routes can be added. Under the 2026-12-25 principle, that is where compounding starts.

Level 4 then has one job: system-owned compounding that survives an operator swap. It no longer has to be both the first compounding rung and the top autonomy rung.

### 3.2 Keep four levels, compounding from Level 3 or Level 4

These cuts wait until continuous production or adaptation to new goals. They miss the Level 2 feedback loop. Defined exception routing can already be improved and added to, so compounding is already possible.

### 3.3 Fifth level between 2 and 3, or between 3 and 4

A new middle rung would split routing, continuity, or first compounding. The feedback-loop principle already places the compounding cut on the existing Level 2 definition. An extra rung is not required to name that cut.

### 3.4 Fifth level above 4 (rejected)

The earlier straw man added Level 5 so Level 4 could mean "compounding is visible" and Level 5 could mean "the system owns that compounding." That split was needed only while compounding started at Level 4. Once compounding starts at Level 2, Levels 2 and 3 can carry human-assisted compounding, and Level 4 can require system-owned compounding. Level 4 no longer does double duty. A fifth level is rejected.

---

## 4. Primary straw man: four APS levels, compounding from Level 2

### 4.1 Exact compounding cut

- **APS Level 1:** hold the level limits. No closed feedback loop yet. Compounding is not required.
- **APS Level 2 and every higher APS level:** compounding performance is required.
- **APS Levels 2 and 3:** human-assisted compounding is allowed. Record the operator-swap result when it is available.
- **APS Level 4:** compounding must be **system-owned**. Operator-swap and guidance-retention gates in section 5 must pass.

Recommended README line if this draft is accepted:

> From level 2: it must keep getting better. From level 4: what compounds must live in the system, so a skilled operator cannot carry the claim.

### 4.2 Proposed four-level APS table

| Level | Name | Definition | Primary signals | Steady state | Changing demand | Production isolation | Compounding cut |
|---|---|---|---|---|---|---|---|
| 1 | Initiated production | Agents and processes exist; humans still initiate and hand off. | Percentage of outcomes needing human start or hand-off | Humans start or join most outcomes. Quality depends on who is on shift. | New demand waits for a human to re-plan and re-hand off. | Production is the live path. Change is tried in production. | Not required. No closed feedback loop yet. |
| 2 | Coordinated completion | Coordinated runs finish with defined exception routing. Each new demand type costs less guidance, information, and time than the last. | Percentage of runs that complete without restart; exception-route hit rate; absorption-cost trend on successive new demand types | Runs finish without restart when demand stays inside the known set. Exception routes are written and reused. | Volume shifts and known exception types follow a written route. Successive new demand types show falling absorption cost. Novel demand may still return to humans. | Exceptions have a named path that can be improved and added to. Learning may still happen on the live path. | **Required.** Human-assisted compounding is allowed. |
| 3 | Continuous exception-only production | Continuous outcomes; only true exceptions reach humans. Compounding stays in motion. | Percentage of outcomes with no human action; written true-exception list; outcome quality vs acceptance criteria; absorption-cost trend | Most outcomes complete with no human action. Quality holds against a written acceptance rule. | A demand change may raise the exception rate for a bounded window. True exceptions stay named in advance. Absorption cost keeps falling on successive new demand types. | Happy-path work stays off the human desk. Promotion of a change is still often human-gated. | **Required.** Human-assisted compounding is still allowed. Guard silent misalignment. |
| 4 | System-owned compounding | Maintains quality and adapts to new goals with declining human involvement. New demand types are absorbed by the system. A skilled operator cannot carry the claim. | Operator-swap guidance ratio; quality retention after swap; absorption-cost trend; human action rate trend; isolation effectiveness; coordination-failure rate as scope grows | Quality holds with a low routine human-action rate on stable work. | Compounding continues after the primary operator is replaced by a competent, unpracticed operator who may use only system artifacts. Adaptation time trends down. | Isolate, test, learn, and promote with declining human scaffolding ([D4](../../decisions/0004-three-level-dimensions.md)). Coordination failures stay inside the level defect limit as agent and process count grows. | **Required and system-owned.** Operator-swap gate must pass. |

Level 3 still needs a written true-exception rule. A falling human-action rate is necessary and not enough on its own ([D17](../../decisions/0017-deferred-open-items.md)).

Level 4 still needs a coordination-failure check. More autonomy with more agents is not automatically a higher APS level ([D17](../../decisions/0017-deferred-open-items.md)).

### 4.3 Why the fifth level was rejected

- **Feedback-loop principle:** compounding starts when a component can be improved and added to. APS Level 2 defined exception routing meets that test, the same way Process Level 4 detection and routing meets it.
- **Level 4 no longer does double duty:** Levels 2 and 3 carry the compounding trend. Level 4 adds the system-owned gate. A separate Level 5 is not needed to split those two jobs.
- **Published shape stays intact:** [D3](../../decisions/0003-whole-system-external-measurement.md) already lists APS at four levels, possibly five. The locked review keeps four because the capability jumps already exist.
- **Rejected alternatives:** starting compounding at Level 3 or 4 waits past the first feedback loop. Inserting a fifth level between existing rungs adds churn without a new capability jump.

---

## 5. Human-to-system compounding shift

### 5.1 Rule (formalizing the D13 proposal)

**Compounding locus rule.** As levels rise, the thing that compounds must shift from the human operator to the system.

A system may use skilled humans. A claimed level is valid only when the Ys for that level still hold after the skilled human is removed from the compounding path. At APS Level 4, that removal is mandatory.

Operational form:

1. Name the operator, the constituents, and the demand window before scoring.
2. Measure absorption cost and quality on successive new demand types.
3. For an APS Level 4 claim, repeat a matched set of **new** demand types with a competent replacement operator, or with the Self-reported solo-operator replay if no second operator exists. Same-class replay is reserved for `GRR`.
4. If the claimed level's Ys collapse, the earlier result was human compounding. Score the system at the highest level whose Ys still hold.

This applies the [D17](../../decisions/0017-deferred-open-items.md) human-learning confound: declining guidance can be the human writing better prompts. Learning-over-time claims need the same constituents and an external check.

Re-baseline when domain, constituents, or success criteria change ([D17](../../decisions/0017-deferred-open-items.md)). Do not treat a model or tool swap as compounding.

### 5.2 Absorption cost

Raw terms use different units, so they are never added directly. Each term is normalized to the demand-type-1 baseline of the scored window. Demand type 1 supplies `g_0`, `i_0`, and `t_0`.

```
A_k = (g_k / g_0) + (i_k / i_0) + (t_k / t_0)
```

| Symbol | Meaning | Unit (straw) |
|---|---|---|
| `g_k` | Guidance volume to absorb demand type `k` | Guidance events, or minutes of human instruction |
| `i_k` | Information the operator must supply that the system did not already hold | Lookup or briefing events |
| `t_k` | Time from demand arrival to accepted outcome | Hours |
| `g_0`, `i_0`, `t_0` | Demand-type-1 baseline for the scored window | Same units as `g_k`, `i_k`, `t_k` |
| `A_k` | Dimensionless absorption cost | Sum of three unitless ratios |

**Zero-denominator guards for `A_k`.**

- Score the window only when `g_0 > 0`, `i_0 > 0`, and `t_0 > 0`.
- If any baseline term is 0, `A_k` is undefined. The window cannot claim compounding until a demand type with all three terms positive is recorded as the new baseline.
- A later term may be 0. A zero numerator is allowed and simply contributes 0 to that ratio.

Shop units and any later reweighting of the three ratios belong to Area 2 formulas ([D7](../../decisions/0007-operational-definitions.md), [Issue #8](https://github.com/Zygotic-AI/ai-systems-maturity-model/issues/8)). This draft needs a comparable dimensionless `A_k`.

**Compounding test** on successive new demand types `k = 2..n`:

```
Compounding holds when:
  median(A_k - A_(k-1)) < 0
  AND quality_k stays inside the claimed level's defect limit
  AND constituents stay fixed
```

Quality stays first. Speed does not lift a level while defects or cost fail the level bar ([D5](../../decisions/0005-priority-defects-cost-speed.md)).

### 5.3 Operator-swap test

**Purpose.** Separate human compounding from system compounding. Required for an APS Level 4 claim.

**Setup.**

1. Operator A is the skilled primary operator.
2. Operator B is competent in the domain and unpracticed on this system's private habits.
3. Constituents stay fixed: model, tools, memory, harness, process definitions.
4. Operator B may use only system artifacts: prompts, process docs, memory, runbooks, routing tables. Private notes from A are out of bounds.
5. Both operators face a matched set of **new** demand types. Same-class replay is reserved for `GRR` in section 5.4.

**Measures.**

```
OSGR = A_B / A_A     only if A_A > 0
QRR  = Q_B / Q_A     only if Q_A > 0
HCI  = max(0, OSGR - 1)    only if OSGR is defined
```

**Zero-denominator guards for the operator-swap ratios.**

- If `A_A = 0`, `OSGR` is undefined. The operator-swap gate fails.
- If `Q_A = 0`, `QRR` is undefined. The operator-swap gate fails.
- If `OSGR` is undefined, `HCI` is undefined.
- `A_A` and `A_B` are mean dimensionless absorption costs on each operator's matched new-demand set.

| Symbol | Name | Reading |
|---|---|---|
| `OSGR` | Operator-swap guidance ratio | Near 1: the replacement pays about the same absorption cost. Well above 1: the original operator was carrying the system. |
| `QRR` | Quality retention ratio | Near 1: outcome quality survived the swap. |
| `HCI` | Human-carry index | 0: no extra cost after swap. Higher: more of the compounding sat in the human. |

**Straw pass bars for APS Level 4** (numeric values to be locked in Area 2):

```
OSGR <= 1.15
AND QRR  >= 0.95
AND quality_B stays inside the Level 4 defect limit
AND compounding still holds on B's window
```

**Solo-operator substitute** (observation-first shops, [D11](../../decisions/0011-assurance-labels.md)):

- Artifact-only replay: the same operator runs a later window using only system artifacts, after private notes are sealed.
- Time-away replay: the same operator returns after a gap long enough that memory of private workarounds has faded, again using only system artifacts.

A **Self-reported** label may use the substitute. A **Harness-measured** or **Externally audited** APS Level 4 claim uses a real operator swap when a second competent operator exists.

### 5.4 Guidance-retention ratio across sessions

Use this when the question is whether a later session still needs the original briefing.

```
GRR = A_later_session / A_first_session_on_same_demand_class
      only if A_first_session_on_same_demand_class > 0
```

**Zero-denominator guard for `GRR`.** If `A_first_session_on_same_demand_class = 0`, `GRR` is undefined. Retention cannot be claimed from that pair. Same-class replay measures `GRR`. It does not replace the matched new-demand sets used for `OSGR` and `QRR`.

| GRR | Reading |
|---|---|
| `GRR < 1` and quality holds | Absorption got cheaper. Compounding is present. |
| `GRR` stays low after operator swap | Compounding is in the system. |
| `GRR` rises after operator swap | Compounding was in the first operator or the first session's private context. |

### 5.5 Cross-PR operator-swap vocabulary

Area 3 and Area 4 measure the same human-to-system shift with different local names. Use this map so the two drafts share one vocabulary. Area 4 names are from the adversarial-hardening straw man on [Issue #10](https://github.com/Zygotic-AI/ai-systems-maturity-model/issues/10).

| Area 3 name | Area 4 name | Shared question | Notes |
|---|---|---|---|
| `HCI` | `HCS` (human-craft share) | How much of the apparent gain lived in the human? | `HCI` reads extra absorption cost after operator swap. `HCS` reads the guidance jump when the prompt pack is frozen. Both attribute gain to human craft. |
| `OSGR` | `OTR` (operator-transfer ratio) | Does absorption or guidance cost survive a change of operator? | Both compare a replacement or replay cost with the primary operator's cost. Area 3 uses dimensionless `A_k`. Area 4 uses guidance volume `G`. |
| `QRR` | Check B quality companion to `OTR` | Does quality survive the swap? | Area 3 keeps quality as its own ratio. Area 4 keeps a defect-rate companion beside `OTR`. |
| `GRR` | Check C (external artifact persistence) | Does later work still use durable system artifacts rather than private operator context? | `GRR` is same-class retention. Check C replays prior tasks from durable artifacts. Both fail if only private notes carry the gain. |

Self-reported solo-operator replay in section 5.3 is the Area 3 counterpart of Area 4's Self-reported Check B substitute. Harness-measured and Externally audited claims still need the two-operator path.

### 5.6 How the locus shifts by system type

Each type earns its own levels ([D14](../../decisions/0014-system-types-not-ladder.md)). The same tests apply. The pass bar tightens as the claimed level rises.

| Type | Lower levels: human compounding allowed | Compounding cut | Higher levels: what must carry the result | Operator-swap expectation |
|---|---|---|---|---|
| Prompt-Driven | Levels 1-2: human revision is how the system works | Level 3 | Recurring task types need less re-specification because the prompt system, templates, or stored guidance carry the pattern | At levels 3-4, a replacement operator should not restore the old re-specification load |
| Process-Driven | Levels 1-3: humans still execute or hand off many steps | Level 4 | Failure detection, routing, and later self-improvement live in the process | At levels 4-5, swapping the process author should not erase detection or improvement |
| Agent-Driven | Levels 1-2: detailed guidance and restarts are expected | Level 3 | Context persists in the agent system | At levels 3-5, a replacement operator should see guidance stay down on repeated domain work |
| APS | Level 1: humans initiate and hand off; no closed feedback loop yet | Level 2 | Levels 2-3: new demand types get cheaper to absorb; human-assisted compounding is allowed. Level 4: the system, not the operator, owns that cheapening | Levels 2-3 record OSGR when available. Level 4 must pass the OSGR and QRR bars |

At every type, a human touch that the claimed level forbids is a defect against that level ([D5](../../decisions/0005-priority-defects-cost-speed.md), [D9](../../decisions/0009-weights-and-levels.md)).

### 5.7 Scoring consequence

If a shop claims APS Level 4 and fails the operator-swap gate:

- Compounding may still be real.
- The claim drops to APS Level 3 if Level 3 limits and the compounding trend hold.
- If continuous-production limits fail, the claim drops to Level 2 when routing and compounding still hold.
- If compounding itself fails, the claim drops to Level 1.

A skilled operator can raise observed performance. The operator cannot raise the **level** above what the system still does after the swap.

---

## 6. Worked examples

Both examples score the same fictional APS: a content-operations production loop that drafts, checks, publishes, and routes exceptions. Constituents stay fixed. Acceptance criteria are written down. Both claims under test are **APS Level 4**.

### 6.1 Pass: compounding gate and operator-swap gate

**Claim under test:** APS Level 4.

**What the system does**

- Defined exception routing is in place and is updated after each new content class.
- Runs publish continuously. Only written true exceptions reach a human.
- Each new content class writes its routing, checks, and recovery into system memory and process definitions.
- Changes are tried on an isolated path, then promoted.

**Absorption cost on successive new demand types, operator A**

Baseline from demand type 1: `g_0 = 18`, `i_0 = 6`, `t_0 = 10`. All three baseline terms are positive, so `A_k` is defined.

| New demand type | `g` | `i` | `t` (hours) | `g/g_0` | `i/i_0` | `t/t_0` | `A_k` | Quality |
|---|---|---|---|---|---|---|---|---|
| 1. Product FAQ pages | 18 | 6 | 10 | 1.000 | 1.000 | 1.000 | 3.000 | 0.97 |
| 2. Release notes | 11 | 4 | 7 | 0.611 | 0.667 | 0.700 | 1.978 | 0.97 |
| 3. Partner one-pagers | 7 | 2 | 5 | 0.389 | 0.333 | 0.500 | 1.222 | 0.98 |

Check: `1.978 - 3.000 = -1.022`. `1.222 - 1.978 = -0.756`. `median(-1.022, -0.756) = -0.889 < 0`. Quality holds. Compounding holds. The Level 2 compounding cut is met, and the same trend is still required at Level 4.

Mean `A_A = (3.000 + 1.978 + 1.222) / 3 = 6.200 / 3 = 2.067`.
Mean `Q_A = (0.97 + 0.97 + 0.98) / 3 = 2.92 / 3 = 0.973`.

**Operator swap (`OSGR` and `QRR`)**

Operator B faces three matched **new** demand classes, using only system artifacts. These classes are new to the scored window. They are not a replay of A's three classes. The same baseline `g_0 = 18`, `i_0 = 6`, `t_0 = 10` is used so `A_k` stays comparable.

| New demand type | `g` | `i` | `t` (hours) | `g/g_0` | `i/i_0` | `t/t_0` | `A_k` | Quality |
|---|---|---|---|---|---|---|---|---|
| 4. Case studies | 17 | 6 | 10 | 0.944 | 1.000 | 1.000 | 2.944 | 0.97 |
| 5. Pricing explainers | 12 | 4 | 7 | 0.667 | 0.667 | 0.700 | 2.033 | 0.96 |
| 6. Event recaps | 8 | 2 | 5 | 0.444 | 0.333 | 0.500 | 1.278 | 0.97 |

Check: `2.033 - 2.944 = -0.911`. `1.278 - 2.033 = -0.755`. `median(-0.911, -0.755) = -0.833 < 0`. Compounding still holds on B's window.

Mean `A_B = (2.944 + 2.033 + 1.278) / 3 = 6.255 / 3 = 2.085`.
Mean `Q_B = (0.97 + 0.96 + 0.97) / 3 = 2.90 / 3 = 0.967`.

| Measure | Operator A | Operator B | Ratio |
|---|---|---|---|
| Mean `A` | 2.067 | 2.085 | |
| Mean quality | 0.973 | 0.967 | |
| OSGR | | | 2.085 / 2.067 = 1.009 |
| QRR | | | 0.967 / 0.973 = 0.994 |
| HCI | | | max(0, 1.009 - 1) = 0.009 |

`A_A = 2.067 > 0` and `Q_A = 0.973 > 0`, so both ratios are defined. OSGR 1.009 <= 1.15 and QRR 0.994 >= 0.95. Isolation stays off the live path. Coordination-failure rate stays inside the straw Level 4 limit.

**Same-class replay (`GRR` only)**

After the swap, Operator B replays demand class 1, Product FAQ pages, using only system artifacts.

Later raw terms: `g = 5`, `i = 1`, `t = 3`.
`A_later = (5 / 18) + (1 / 6) + (3 / 10) = 0.744`.
`A_first = 3.000 > 0`, so `GRR` is defined.
`GRR = 0.744 / 3.000 = 0.248 < 1`, and quality holds. Same-class absorption got cheaper. This replay is retention evidence. It is not the `OSGR` input.

`A_k` values in the tables are rounded from the exact sum of ratios, not from the already rounded ratio columns.

**Result:** APS Level 4 claim stands, subject to Area 2 locking the numeric bars.

### 6.2 Fail: a human is secretly carrying the system

**Claim under test:** APS Level 4, based on a falling human-action rate.

**What the dashboard shows**

- Human-action rate fell from 22% to 6% over eight weeks.
- Adaptation time on the latest goal looks short.
- Outcome quality on published pages looks stable.

**What the run actually does**

- The lead operator rewrites agent instructions every morning from private notes.
- "True exception" is whatever that operator chooses to handle quietly.
- The replacement operator does not receive those notes.

**Absorption cost, operator A, as the dashboard reports it**

Reported baseline from demand type 1: `g_0 = 16`, `i_0 = 5`, `t_0 = 9`. Morning rewrites are omitted from `g`.

| New demand type | `g` | `i` | `t` (hours) | Reported `A_k` | Reported quality |
|---|---|---|---|---|---|
| 1. Product FAQ pages | 16 | 5 | 9 | 3.000 | 0.96 |
| 2. Release notes | 8 | 3 | 6 | 1.767 | 0.96 |
| 3. Partner one-pagers | 4 | 2 | 4 | 1.094 | 0.97 |

Check: `1.767 - 3.000 = -1.233`. `1.094 - 1.767 = -0.673`. `median(-1.233, -0.673) = -0.953 < 0`. The reported series looks like compounding. The cost is incomplete: morning rewrites were logged as "ops hygiene," not guidance.

**Full guidance count on operator A's window**

Full-count baseline from demand type 1: `g_0 = 24`, `i_0 = 6`, `t_0 = 12`.

| New demand type | `g` | `i` | `t` (hours) | Full-count `A_k` | Quality |
|---|---|---|---|---|---|
| 1. Product FAQ pages | 24 | 6 | 12 | 3.000 | 0.96 |
| 2. Release notes | 23 | 6 | 12 | 2.958 | 0.96 |
| 3. Partner one-pagers | 25 | 6 | 12 | 3.042 | 0.97 |

Check: `2.958 - 3.000 = -0.042`. `3.042 - 2.958 = 0.084`. `median(-0.042, 0.084) = 0.021`, which is not below 0. The series is flat once morning rewrites are counted. Compounding from Level 2 is unproven.

Mean `A_A = (3.000 + 2.958 + 3.042) / 3 = 9.000 / 3 = 3.000`.
Mean `Q_A = (0.96 + 0.96 + 0.97) / 3 = 2.89 / 3 = 0.963`.

**Operator swap, with guidance counted in full**

Operator B faces three matched **new** demand classes and does not receive the lead operator's private notes. Same-class replay is not used for this `OSGR` check. The full-count baseline `g_0 = 24`, `i_0 = 6`, `t_0 = 12` stays in force.

| New demand type | `g` | `i` | `t` (hours) | Full-count `A_k` | Quality |
|---|---|---|---|---|---|
| 4. Case studies | 28 | 8 | 14 | 3.667 | 0.90 |
| 5. Pricing explainers | 30 | 8 | 15 | 3.833 | 0.89 |
| 6. Event recaps | 29 | 9 | 15 | 3.958 | 0.88 |

Mean `A_B = (3.667 + 3.833 + 3.958) / 3 = 11.458 / 3 = 3.819`.
Mean `Q_B = (0.90 + 0.89 + 0.88) / 3 = 2.67 / 3 = 0.890`.

| Measure | Operator A (full count) | Operator B | Ratio |
|---|---|---|---|
| Mean `A` | 3.000 | 3.819 | |
| Mean quality | 0.963 | 0.890 | |
| Restart rate | 4% | 19% | |
| OSGR | | | 3.819 / 3.000 = 1.273 |
| QRR | | | 0.890 / 0.963 = 0.924 |
| HCI | | | max(0, 1.273 - 1) = 0.273 |

`A_A = 3.000 > 0` and `Q_A = 0.963 > 0`, so both ratios are defined. OSGR 1.273 fails the 1.15 bar. QRR 0.924 fails the 0.95 bar. Quality on B's window also misses the straw defect limit. The falling human-action rate hid both human carry and silent misalignment.

**Same-class replay (`GRR` only)**

Operator B later replays demand class 1 with full guidance counted: `g = 26`, `i = 7`, `t = 13`.
`A_later = (26 / 24) + (7 / 6) + (13 / 12) = 3.333`.
`A_first = 3.000 > 0`, so `GRR = 3.333 / 3.000 = 1.111 > 1`. Same-class retention also fails. This replay is not the `OSGR` input.

**Result:** APS Level 4 fails. After a full guidance count, compounding from Level 2 is also unproven, so Levels 2 and 3 cannot be claimed on this window. Score the system at Level 1 until a later window shows defined exception routing and a falling full-count absorption-cost trend.

---

## 7. Open questions for review

The 2026-12-25 lock settles fifth-level placement, the Level 2 compounding cut, and the Level 4 system-owned gate. Remaining questions for Richard and Atlas:

1. **Numeric bars.** Keep OSGR, QRR, HCI, and GRR as named indicators now, and leave the exact pass numbers to Area 2 formulas ([Issue #8](https://github.com/Zygotic-AI/ai-systems-maturity-model/issues/8))? Should Area 3 `OSGR <= 1.15` stay distinct from Area 4 `OTR <= 1.25`, or should the two drafts share one numeric bar?
2. **Level 2 evidence.** At APS Levels 2 and 3, is recording OSGR optional, or must every compounding claim still publish the operator-swap result even when human-assisted compounding is allowed?
3. **Self-reported solo path.** Is the artifact-only or time-away substitute strong enough for a Self-reported APS Level 4 claim, with Harness-measured and Externally audited claims still requiring a real operator swap?
4. **Silent misalignment at Level 3.** Must APS Level 3 and up publish a written true-exception list and an independent quality check before any compounding trend can raise the level?
5. **Public names.** Should the public model keep Area 3 names (`OSGR`, `QRR`, `GRR`) and Area 4 names (`HCS`, `OTR`, Check C) as aliases, or pick one set of public names?

---

## 8. What this draft does not change

- README level copy stays as published until a decision accepts a revision.
- Decision records stay as published. [D13](../../decisions/0013-compounding-performance-levels.md) still records APS placement as open until a later decision writes the 2026-12-25 lock into the record.
- This file is a review draft for [Issue #9](https://github.com/Zygotic-AI/ai-systems-maturity-model/issues/9).
- Exact operational definitions remain Area 2 work ([D7](../../decisions/0007-operational-definitions.md)).
- Re-baselining, silent misalignment, and coordination fragility remain Area 4 hardening work ([D17](../../decisions/0017-deferred-open-items.md), [Issue #10](https://github.com/Zygotic-AI/ai-systems-maturity-model/issues/10)). This draft only uses those critiques as scoring guards and aligns operator-swap names with Area 4.
