# Straw Man Design (Draft for Review)

**Area 3: APS compounding placement and fifth level**

| | |
|---|---|
| **Status** | Straw Man Design (Draft for Review) |
| **Issue** | [#9 Area 3: Autonomous Production System (APS) compounding and fifth level](https://github.com/Zygotic-AI/ai-systems-maturity-model/issues/9) |
| **Decisions in play** | [D12](../../decisions/0012-terms-performance-compounding.md), [D13](../../decisions/0013-compounding-performance-levels.md), [D14](../../decisions/0014-system-types-not-ladder.md) |
| **Also used** | [D3](../../decisions/0003-whole-system-external-measurement.md), [D4](../../decisions/0004-three-level-dimensions.md), [D5](../../decisions/0005-priority-defects-cost-speed.md), [D7](../../decisions/0007-operational-definitions.md), [D9](../../decisions/0009-weights-and-levels.md), [D11](../../decisions/0011-assurance-labels.md), [D17](../../decisions/0017-deferred-open-items.md) |
| **Current model** | [README.md](../../README.md), [why-the-model.md](../why-the-model.md) |

This draft is a starting point for review. It does not change the published model until a later decision record accepts or revises it.

---

## 1. What this draft settles

[D13](../../decisions/0013-compounding-performance-levels.md) already requires compounding performance from:

- Prompt-Driven level 3 and up
- Process-Driven level 4 and up
- Agent-Driven level 3 and up

APS placement is still open. [D13](../../decisions/0013-compounding-performance-levels.md) lists three live options: a new level between 2 and 3, a new level between 3 and 4, or another fifth-level shape. [D3](../../decisions/0003-whole-system-external-measurement.md) already allows APS at four levels, possibly five.

[D13](../../decisions/0013-compounding-performance-levels.md) also records a proposed rule, not yet confirmed: what compounds must shift from the human to the system as levels rise, so a skilled operator cannot carry a system above its true level.

This straw man proposes:

1. Keep the current four APS capability rungs.
2. Add a fifth APS level **above** current level 4.
3. Start the compounding cut at **APS level 4**.
4. Require **system-owned** compounding at **APS level 5**.
5. Confirm and operationalize the D13 human-to-system shift with observable tests.

APS stays its own type. Scores stay per type. There is no combined ladder score ([D14](../../decisions/0014-system-types-not-ladder.md)).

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

- Levels 1 and 2 are about getting a production loop to exist and finish.
- Level 3 is about continuous outcomes with a shrinking human exception load.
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

Four placements were compared. Each one is scored against the same tests:

- Does the compounding cut sit on a real capability jump ([D3](../../decisions/0003-whole-system-external-measurement.md))?
- Can a shop still claim lower APS levels by holding limits, without proving compounding ([D12](../../decisions/0012-terms-performance-compounding.md))?
- Does the design stop a skilled operator from carrying the top claim ([D13](../../decisions/0013-compounding-performance-levels.md) proposed rule, [D17](../../decisions/0017-deferred-open-items.md) human-learning confound)?
- Does it keep APS scoring as its own whole ([D14](../../decisions/0014-system-types-not-ladder.md))?

### 3.1 Keep four levels

Possible cuts inside a 4-level APS:

| Cut | Meaning | Why it is weak |
|---|---|---|
| Compounding from level 2 | Coordinated runs must already cheapen new demand | Level 2 is still about finishing runs. Compounding would be demanded before continuous production exists. |
| Compounding from level 3 | Continuous exception-only production must already compound | Level 3's job is to hold continuous outcomes. New-demand absorption is a later jump. Silent misalignment is the main level 3 risk. |
| Compounding from level 4 | Current top level must compound | Fits the current level 4 wording, but the top claim still mixes "adapts with declining human involvement" and "the system owns that adaptation." A skilled operator can still carry level 4. |

Keeping four levels can name a cut. It cannot give the model a separate rung for system-owned compounding.

### 3.2 Fifth level between 2 and 3

Insert a new rung after coordinated runs and before continuous exception-only production.

This creates a continuity or routing refinement. It does not create the compounding jump. [D12](../../decisions/0012-terms-performance-compounding.md) compounding is about each **new** kind of demand costing less to absorb. That question becomes meaningful after the system can already produce continuously.

### 3.3 Fifth level between 3 and 4

Renumber current level 4 to level 5. Insert a new level 4 for first compounding.

This can work. It splits "runs continuously" from "adapts to new goals." The cost is churn: today's published level 4 becomes level 5, and the new middle rung still has to say whether compounding is human-owned or system-owned.

### 3.4 Fifth level above 4 (recommended)

Keep current levels 1 to 4. Start compounding at level 4. Add level 5 for system-owned compounding that survives an operator swap.

This matches the published wording, matches the Process pattern (compounding starts before the top self-improvement rung), and gives the D13 proposed rule a home.

---

## 4. Primary straw man: five APS levels, compounding from level 4

### 4.1 Exact compounding cut

- **APS levels 1 to 3:** hold the level limits. Compounding is optional.
- **APS level 4 and every higher APS level:** compounding performance is required.
- **APS level 5:** compounding must be **system-owned**. Operator-swap and guidance-retention gates in section 5 must pass.

Recommended README line if this draft is accepted:

> From level 4: it must keep getting better. From level 5: what compounds must live in the system, so a skilled operator cannot carry the claim.

### 4.2 Proposed five-level APS table

| Level | Name | Definition | Primary signals | Steady state | Changing demand | Production isolation | Compounding cut |
|---|---|---|---|---|---|---|---|
| 1 | Initiated production | Agents and processes exist; humans still initiate and hand off. | Percentage of outcomes needing human start or hand-off | Humans start or join most outcomes. Quality depends on who is on shift. | New demand waits for a human to re-plan and re-hand off. | Production is the live path. Change is tried in production. | Not required |
| 2 | Coordinated completion | Coordinated runs finish with defined exception routing. | Percentage of runs that complete without restart; exception-route hit rate | Runs finish without restart when demand stays inside the known set. | Volume shifts and known exception types follow a written route. Novel demand still returns to humans. | Exceptions have a named path. Learning still happens mostly on the live path. | Not required |
| 3 | Continuous exception-only production | Continuous outcomes; only true exceptions reach humans. | Percentage of outcomes with no human action; written true-exception list; outcome quality vs acceptance criteria | Most outcomes complete with no human action. Quality holds against a written acceptance rule. | A demand change may raise the exception rate for a bounded window. True exceptions stay named in advance. | Happy-path work stays off the human desk. Promotion of a change is still often human-gated. | Not required. Hold the continuous bar. Guard silent misalignment. |
| 4 | Compounding adaptation | Maintains quality and adapts to new goals; each new demand type costs less guidance, information, and time than the last. | Absorption-cost trend on successive new demand types; adaptation time; outcome quality stability; human action rate trend | Quality holds on the current goal set with a low routine human-action rate. | Successive new demand types show falling absorption cost. Adaptation time trends down. | More changes are isolated, tested, and promoted off the live path than at level 3. Human scaffolding may still be large. | **Required.** Human-owned compounding may still be present. Record the operator-swap result. |
| 5 | System-owned compounding | New demand types are absorbed by the system. A skilled operator cannot carry the claim. | Operator-swap guidance ratio; quality retention after swap; isolation effectiveness with declining human scaffolding; coordination-failure rate as scope grows | Quality holds with near-zero routine human action on stable work. | Compounding continues after the primary operator is replaced by a competent, unpracticed operator who may use only system artifacts. | Isolate, test, learn, and promote with declining human scaffolding ([D4](../../decisions/0004-three-level-dimensions.md)). Coordination failures stay inside the level defect limit as agent and process count grows. | **Required and system-owned.** Operator-swap gate must pass. |

Level 3 still needs a written true-exception rule. A falling human-action rate is necessary and insufficient ([D17](../../decisions/0017-deferred-open-items.md)).

Level 5 still needs a coordination-failure check. More autonomy with more agents is not automatically a higher APS level ([D17](../../decisions/0017-deferred-open-items.md)).

### 4.3 Why this design beats the alternatives

- **Against keeping four levels:** level 4 can honestly mean "compounding is visible." Level 5 is the separate jump where compounding survives without the original operator. That is a real capability jump, which is how [D3](../../decisions/0003-whole-system-external-measurement.md) says level counts should grow.
- **Against inserting between 2 and 3:** that gap is about finishing and routing work. Compounding is about cheaper absorption of new demand. The cut belongs after continuous production, at the adaptation rung.
- **Against inserting between 3 and 4:** current level 4 already describes adaptation to new goals with declining human involvement. Adding level 5 above it preserves that published meaning and still creates the missing system-owned rung.
- **Against starting compounding at level 3:** level 3 should first prove continuous outcomes and a stable true-exception rule. [D12](../../decisions/0012-terms-performance-compounding.md) lets lower levels hold limits. APS can earn compounding one rung later than Agent-Driven because APS coordinates other types as its own whole ([D14](../../decisions/0014-system-types-not-ladder.md)).
- **Against starting compounding only at level 5:** current level 4 already claims adaptation with declining human involvement. If compounding waited until level 5, level 4 could be claimed with a one-time adaptation and no rising e/e.

This is a straw man. Review can still choose the insert-between-3-and-4 shape if preserving a 4-rung public story matters less than splitting "first compounding" from "adapt to new goals."

---

## 5. Human-to-system compounding shift

### 5.1 Rule (formalizing the D13 proposal)

**Compounding locus rule.** As levels rise, the thing that compounds must shift from the human operator to the system.

A system may use skilled humans. A claimed level is valid only when the Ys for that level still hold after the skilled human is removed from the compounding path.

Operational form:

1. Name the operator, the constituents, and the demand window before scoring.
2. Measure absorption cost and quality on successive new demand types.
3. Repeat the same demand class with a competent replacement operator, or with an artifact-only substitute if no second operator exists.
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

**Purpose.** Separate human compounding from system compounding.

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

**Straw pass bars for APS level 5** (numeric values to be locked in Area 2):

```
OSGR <= 1.15
AND QRR  >= 0.95
AND quality_B stays inside the level 5 defect limit
AND compounding still holds on B's window
```

**Solo-operator substitute** (observation-first shops, [D11](../../decisions/0011-assurance-labels.md)):

- Artifact-only replay: the same operator runs a later window using only system artifacts, after private notes are sealed.
- Time-away replay: the same operator returns after a gap long enough that memory of private workarounds has faded, again using only system artifacts.

A self-reported label may use the substitute. A harness-measured or externally audited APS level 5 claim should use a real operator swap when a second competent operator exists.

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

### 5.5 How the locus shifts by system type

Each type earns its own levels ([D14](../../decisions/0014-system-types-not-ladder.md)). The same tests apply. The pass bar tightens as the claimed level rises.

| Type | Lower levels: human compounding allowed | Compounding cut | Higher levels: what must carry the result | Operator-swap expectation |
|---|---|---|---|---|
| Prompt-Driven | Levels 1-2: human revision is how the system works | Level 3 | Recurring task types need less re-specification because the prompt system, templates, or stored guidance carry the pattern | At levels 3-4, a replacement operator should not restore the old re-specification load |
| Process-Driven | Levels 1-3: humans still execute or hand off many steps | Level 4 | Failure detection, routing, and later self-improvement live in the process | At levels 4-5, swapping the process author should not erase detection or improvement |
| Agent-Driven | Levels 1-2: detailed guidance and restarts are expected | Level 3 | Context persists in the agent system | At levels 3-5, a replacement operator should see guidance stay down on repeated domain work |
| APS | Levels 1-3: humans initiate, route, and handle true exceptions | Level 4 | Level 4: new demand types get cheaper to absorb. Level 5: the system, not the operator, owns that cheapening | Level 4 records OSGR. Level 5 must pass the OSGR and QRR bars |

At every type, a human touch that the claimed level forbids is a defect against that level ([D5](../../decisions/0005-priority-defects-cost-speed.md), [D9](../../decisions/0009-weights-and-levels.md)).

### 5.6 Scoring consequence

If a shop claims APS level 5 and fails the operator-swap gate:

- Compounding may still be real.
- The claim drops to APS level 4 if level 4 limits and the compounding trend hold.
- If quality or continuous-production limits also fail, the claim drops further.

A skilled operator can raise observed performance. The operator cannot raise the **level** above what the system still does after the swap.

---

## 6. Worked examples

Both examples score the same fictional APS: a content-operations production loop that drafts, checks, publishes, and routes exceptions. Constituents stay fixed. Acceptance criteria are written down.

### 6.1 Pass: compounding gate and operator-swap gate

**Claim under test:** APS level 5.

**What the system does**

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

Check: `1.978 - 3.000 = -1.022`. `1.222 - 1.978 = -0.756`. `median(-1.022, -0.756) = -0.889 < 0`. Quality holds. Compounding holds. Level 4 compounding cut is met.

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

`A_A = 2.067 > 0` and `Q_A = 0.973 > 0`, so both ratios are defined. OSGR 1.009 <= 1.15 and QRR 0.994 >= 0.95. Isolation stays off the live path. Coordination-failure rate stays inside the straw level 5 limit.

**Same-class replay (`GRR` only)**

After the swap, Operator B replays demand class 1, Product FAQ pages, using only system artifacts.

Later raw terms: `g = 5`, `i = 1`, `t = 3`.
`A_later = (5 / 18) + (1 / 6) + (3 / 10) = 0.744`.
`A_first = 3.000 > 0`, so `GRR` is defined.
`GRR = 0.744 / 3.000 = 0.248 < 1`, and quality holds. Same-class absorption got cheaper. This replay is retention evidence. It is not the `OSGR` input.

`A_k` values in the tables are rounded from the exact sum of ratios, not from the already rounded ratio columns.

**Result:** APS level 5 claim stands, subject to Area 2 locking the numeric bars.

### 6.2 Fail: a human is secretly carrying the system

**Claim under test:** APS level 5, based on a falling human-action rate.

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

Check: `2.958 - 3.000 = -0.042`. `3.042 - 2.958 = 0.084`. `median(-0.042, 0.084) = 0.021`, which is not below 0. The series is flat once morning rewrites are counted. Level 4 compounding is unproven.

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

**Result:** APS level 5 fails. After a full guidance count, level 4 compounding is also unproven. Score the system at the highest level whose written limits still hold, likely APS level 2 or 3 depending on restart rate and true-exception evidence.

---

## 7. Open questions for review

Questions for Richard and Atlas to settle:

1. **Fifth-level placement.** Accept a fifth APS level **above** current level 4, or insert the new rung **between 3 and 4** and renumber today's level 4?
2. **Compounding cut.** Confirm compounding starts at APS **level 4**, with levels 1 to 3 holding limits only?
3. **Level 5 gate.** Is a real operator-swap required for an APS level 5 claim, or may a solo expert use the artifact-only or time-away substitute under a self-reported label?
4. **Numeric bars.** Keep OSGR, QRR, HCI, and GRR as named indicators now, and leave the exact pass numbers to Area 2 formulas ([Issue #8](https://github.com/Zygotic-AI/ai-systems-maturity-model/issues/8))?
5. **Silent misalignment at the cut.** Must APS level 3 and up publish a written true-exception list and an independent quality check before any compounding trend can raise the level?

---

## 8. What this draft does not change

- README level copy stays as published until a decision accepts a revision.
- Decision records stay as published. This file is a review draft for [Issue #9](https://github.com/Zygotic-AI/ai-systems-maturity-model/issues/9).
- Exact operational definitions remain Area 2 work ([D7](../../decisions/0007-operational-definitions.md)).
- Re-baselining, silent misalignment, and coordination fragility remain Area 4 hardening work ([D17](../../decisions/0017-deferred-open-items.md), [Issue #10](https://github.com/Zygotic-AI/ai-systems-maturity-model/issues/10)). This draft only uses those critiques as scoring guards.
