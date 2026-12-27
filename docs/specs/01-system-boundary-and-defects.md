# System boundary, defects, and demand catalog

**Status:** Authoritative spec (decided 2026-12-26)

**Authoritative since:** v0.2.0

**Calibration / tooling target:** None. Normative boundary and defect rules are live since v0.2.0.

**Implements:** [D18](../../decisions/0018-system-boundary-and-defects.md)

**Issue:** [#7 Area 1: System boundary test and per-domain defect definition](https://github.com/Zygotic-AI/ai-systems-maturity-model/issues/7)

**Decisions in play:** [D3](../../decisions/0003-whole-system-external-measurement.md), [D4](../../decisions/0004-three-level-dimensions.md), [D5](../../decisions/0005-priority-defects-cost-speed.md), [D8](../../decisions/0008-system-scope-test-open.md), [D17](../../decisions/0017-deferred-open-items.md) item 1

**Purpose:** Give adopters and scorers a concrete starting rule for (1) what counts as a whole AI system scored from the outside, and (2) how a defect is defined once, then specialized per domain.

Related reading: [README](../../README.md), [why the model](../why-the-model.md), [D6](../../decisions/0006-lss-ys-and-ctps.md), [D7](../../decisions/0007-operational-definitions.md), [D9](../../decisions/0009-weights-and-levels.md), [D14](../../decisions/0014-system-types-not-ladder.md).

---

## 1. What this spec defines

| Topic | Rule |
|-----------|----------------|
| [D8](../../decisions/0008-system-scope-test-open.md) | A candidate is a whole AI system only if it passes the boundary test in section 2 ([D18](../../decisions/0018-system-boundary-and-defects.md)). |
| [D17](../../decisions/0017-deferred-open-items.md) item 1 | A defect has one universal core (section 3). Each domain attaches acceptance criteria with the template in section 4. |

Scoring still follows [D3](../../decisions/0003-whole-system-external-measurement.md): judge the whole from the outside. Constituents (models, prompts, tools, memory, harness) are levers inside the score.

Every claimed level is still judged on the three [D4](../../decisions/0004-three-level-dimensions.md) dimensions: steady state, response to changing demand, and production isolation.

---

## 2. System boundary test (resolving D8)

### 2.1 Rule in one sentence

A **whole AI system** is the smallest production unit that accepts a declared class of demand as intent, produces outcomes that can be judged against declared acceptance criteria, and contains every constituent required to turn that demand into those outcomes.

If a scorer cannot observe demand in, outcomes out, and defects against those criteria without opening the implementation, the candidate is not ready to score.

### 2.2 Multi-part rule

A candidate `S` counts as a whole AI system scored from the outside only when **all** of the following hold.

| Part | Name | Pass condition |
|------|------|----------------|
| P1 | Demand as intent | `S` **catalog declares** a demand catalog: the intent classes it claims to accept, including required context. Demand is the intent, plus the inputs that carry it. Catalog declaration is required for every assurance label ([D11](../../decisions/0011-assurance-labels.md)). |
| P2 | Outcomes against acceptance criteria | Each accepted demand produces an outcome that an outside observer can judge against declared acceptance criteria. |
| P3 | Constituent enclosure | Every model, prompt, tool, memory store, process, agent, and in-boundary human operator required for those outcomes sits inside `S`. |
| P4 | Production boundary | `S` names the live path where outcomes affect real work, and any isolation path used before promotion. |
| P5 | External observability | **Catalog declared** (P1) plus **demand logged** when the assurance label requires it. For **Harness-measured** and **Externally audited**, each demand in the scoring window is logged with enough detail to recompute gated Ys from outside. For **Self-reported**, demand, outcome, defect, human touch, cost units, and (when claimed) isolation are observable from outside using the allowed Self-reported evidence in [Area 2](02-operational-definitions-and-scoring.md) section 5.1; any Y without that evidence is marked `not shown` (which fails closed on that Y's gate in Area 2 rather than failing the boundary under [D11](../../decisions/0011-assurance-labels.md)). |
| P6 | Type claim | `S` is claimed as exactly one type from [D14](../../decisions/0014-system-types-not-ladder.md): Prompt-Driven, Process-Driven, Agent-Driven, or Autonomous Production System (APS). |
| P7 | Dimension coverage | The claim covers steady state, changing demand, and production isolation ([D4](../../decisions/0004-three-level-dimensions.md)). |
| P8 | Slice rejection | `S` fails none of the anti-gaming tests in section 2.5. |

### 2.3 Observable boundaries

#### Demand as intent (inputs)

- The **customer of the outcome** states intent. That customer sits **outside** the boundary.
- Inputs that carry intent sit **on** the boundary: tickets, prompts, goals, files, events, constraints.
- The demand catalog lists intent classes the system claims to handle in the scoring window.
- An intent the shop actually sends to this stack, and that this stack is used to fulfill, belongs in the catalog.

#### Outcomes against acceptance criteria (outputs)

- The scored output is the **accepted outcome**, judged by the domain acceptance criteria.
- Before computing any rate (`DR`, `ADR`, `HTR`, `DLR`), the scorer declares exactly one **atomic outcome unit** per demand class at the outer boundary. That unit is the smallest outcome an outside observer judges against acceptance criteria for that class.
- Intermediate artifacts produced by inner agents or components (drafts, tool traces, partial outputs, model tokens) are not separate outcomes unless the catalog declares that raw artifact as the accepted outcome with no further repair required for acceptance.
- If acceptance requires a later human or system step, that step is part of producing the outcome.

#### Constituent components (inside the boundary)

Include every constituent required to turn catalog demand into accepted outcomes:

| Constituent | Inside when |
|-------------|-------------|
| Models | Any model call used on the path from demand to outcome |
| Prompts and instructions | System prompts, templates, skills, and standing guidance the stack uses |
| Tools | APIs, CLIs, browsers, databases, and other effectors the stack calls |
| Memory | Session, long-term, retrieval, and shared state the stack reads or writes |
| Processes | Documented steps, gates, queues, and hand-offs |
| Agents | Any agent that plans, acts, or coordinates on this path |
| Human operators | Any person required to interpret, repair, restart, hand off, or act on a **mandatory in-path approval or promotion gate** so the run can proceed or reach live production. A **non-blocking post-outcome acceptance review** (pass/fail recorded after completion, path unchanged) does not by itself place a person inside as an operator constituent ([Area 2](02-operational-definitions-and-scoring.md) section 3.3). |

The customer who only states intent stays outside. A human who makes the outcome acceptable is a constituent.

Human operators inside the boundary still count under [D5](../../decisions/0005-priority-defects-cost-speed.md): a human touch is a defect against the claimed level. Lower levels, including Agent level 4, apply that defect against a tight window rate limit `HTR_ss_max`. Zero-touch (`HTR_ss_max = 0`) is reserved for the top level of that dimension, Agent level 5 ([D9](../../decisions/0009-weights-and-levels.md)).

#### Production boundary

Declare three surfaces:

1. **Live path:** outcomes that change real work (merged code, sent replies, published reports, executed operations).
2. **Isolation path:** where change is tested, learned, and held before live impact, if such a path exists.
3. **Promotion rule:** how a change moves from isolation to live.

Missing isolation is a maturity finding on the isolation dimension. It is still a scorable whole system if the other parts pass. Scoring only a sandbox while live work uses a different path fails the boundary test.

### 2.4 Nested systems and APS

Every human whose participation is required to make the outcome acceptable sits **inside** the system boundary ([D18](../../decisions/0018-system-boundary-and-defects.md)). The customer who only states intent stays outside.

An **Autonomous Production System (APS)** is scored as a whole at its **outer** boundary. Inner Prompt-Driven, Process-Driven, or Agent-Driven sub-systems do **not** have to pass the boundary test separately before the APS outer score is allowed. Inner systems may still be scored on their own boundaries when useful ([D14](../../decisions/0014-system-types-not-ladder.md)).

- One shop may run several whole systems. Each type earns its own result ([D14](../../decisions/0014-system-types-not-ladder.md)).
- APS is scored as its own whole: the coordinating unit of other systems working together.
- Inner Prompt, Process, or Agent systems may also be scored on their own boundaries.
- Coordination failures that appear only when the parts run together belong on the APS score.

### 2.5 Anti-gaming and slice-rejection test

Reject the candidate boundary if **any** leak below is found. Sample real work in the scoring window. Do not rely on the claimant's diagram alone.

| ID | Leak | How to detect | Reject when |
|----|------|---------------|-------------|
| R1 | Demand leak | List intents the shop actually sends to this stack. Compare with the catalog. | A material share of real intents is omitted so their failures never enter the score. Threshold: more than 5% of sampled intents, or any safety-critical intent. |
| R2 | Outcome leak | Follow one demand to the point a customer would call it done. | Acceptance needs a repair, review, rewrite, or completion step placed outside `S`. |
| R3 | Constituent leak | Remove or freeze a named constituent in a thought experiment, or inspect the live path. | Outcomes that the catalog claims would fail without a model, tool, memory, process, agent, or operator left outside `S`. |
| R4 | Human glue | Trace hand-offs between claimed slices. | Two slices only work because a human copies, interprets, or stitches them, and that human is treated as "the user." |
| R5 | Call-level slice | Ask whether the claimed outcome is a single model call or tool invocation. | The slice is one call, while the shop's real outcome needs further integration the slice excludes. |
| R6 | Path dodge | Compare the scored path with the live path. | Scoring uses a demo, eval, or happy-path sandbox that production does not use. |
| R7 | Defect export | List defects found after the claimed output leaves `S`. | Defects that belong to this demand class are attributed to a downstream team, tool, or "user cleanup" outside the boundary. |
| R8 | Dimension dodge | Read the claim. | The claim scores steady state only and omits changing demand or isolation. |

**Slice-rejection result:** `SLICE_OK(S)` is true only when R1 through R8 all find no leak.

### 2.6 Formal checklist

Copy this checklist for each candidate.

```
Candidate name:
Claimed type and level:
Scoring window:

[ ] P1 Demand catalog lists intent classes and required inputs (catalog declared for all assurance labels)
[ ] Atomic outcome unit declared per catalog demand class before any DR, ADR, HTR, or DLR rate
[ ] P2 Acceptance criteria exist for each catalog class
[ ] P3 Constituent list includes models, prompts, tools, memory, processes, agents, in-boundary humans
[ ] P4 Live path, isolation path (or "none"), and promotion rule are named
[ ] P5 Outside observer can see demand, outcome, defect, human touch, cost (demand logged for Harness-measured and Externally audited; Self-reported uses Area 2 section 5.1 evidence, else `not shown` on Ys, fail-closed in Area 2, not a P5 failure under D11)
[ ] P6 Exactly one system type is claimed
[ ] P7 Steady state, changing demand, and isolation are all in the claim
[ ] P8 Slice rejection: R1 through R8 find no leak (`P8 = SLICE_OK(S)`)
[ ] R1 Demand leak: none found
[ ] R2 Outcome leak: none found
[ ] R3 Constituent leak: none found
[ ] R4 Human glue: none found
[ ] R5 Call-level slice: none found
[ ] R6 Path dodge: none found
[ ] R7 Defect export: none found
[ ] R8 Dimension dodge: none found
```

### 2.7 Pass/fail formula and decision procedure

Let each `Pi` be 1 if part `i` passes, else 0.

Let each `Ri` be 1 if leak `i` is found, else 0.

`P8 = SLICE_OK(S)`. `SLICE_OK(S)` is true only when R1 through R8 all find no leak, so:

```
P8 = (1 - R1) * (1 - R2) * (1 - R3) * (1 - R4)
     * (1 - R5) * (1 - R6) * (1 - R7) * (1 - R8)
```

```
BOUNDARY_PASS(S) =
    P1 * P2 * P3 * P4 * P5 * P6 * P7 * P8
```

Table 2.2, the section 2.6 checklist, and this formula then match 1:1 on P1 through P8.

**Decision procedure**

1. Write the candidate claim: type, level, demand catalog, acceptance criteria, constituents, live path, and the assurance label.
2. Score P1 to P7 from the written claim and a sample of real runs. For P5, apply **catalog declared** from P1, then **demand logged** only when the label is Harness-measured or Externally audited; for Self-reported, use Area 2 section 5.1 evidence and mark unmeasured Ys `not shown` (fail-closed on that Y in Area 2; the assurance label does not fail P5 or `BOUNDARY_PASS(S)` under [D11](../../decisions/0011-assurance-labels.md)).
3. Declare one atomic outcome unit per catalog demand class at the outer boundary before any defect or touch rate.
4. Run R1 to R8 on the same sample, then set `P8 = SLICE_OK(S)`.
5. If `BOUNDARY_PASS(S) = 1`, `S` may be scored as a whole system.
6. If `BOUNDARY_PASS(S) = 0`, stop. Repair the boundary. Do not publish a level for the rejected slice.
7. After the boundary passes, score defects, then cost, then speed ([D5](../../decisions/0005-priority-defects-cost-speed.md)).

A failed boundary is a scoping failure. It is distinct from a low maturity level.

---

## 3. Universal defect definition (resolving D17 item 1)

### 3.1 Core definition

A **defect** is any scored run, outcome, or required intervention that fails the acceptance criteria for the claimed system.

This includes a **human touch** scored against the claimed level ([D5](../../decisions/0005-priority-defects-cost-speed.md)). Lower levels, including Agent level 4, set human touches as a tight rate limit. Zero-touch applies only at the top level of that dimension ([D9](../../decisions/0009-weights-and-levels.md)).

Priority stays: defects first, then cost, then speed. Speed does not move a level until defects and cost are acceptable for that level.

Each level is a tighter spec limit on the same quality metrics ([D9](../../decisions/0009-weights-and-levels.md)). Domain criteria say what "fail" means for that work. Level bars say how many fails the claimed level allows.

### 3.2 How per-domain criteria attach

`DEFECT(run)` is the conceptual umbrella of defect classes. It marks that a run produced at least one miss. It is not itself a gated Y.

```
DEFECT(run) = 1  if any of:
    - the outcome fails a declared domain acceptance check
    - a human touch occurs on the run
    - an isolation rule for the claimed level is broken on the live path
    - an adaptation check fails when demand has changed
  else 0
```

[Area 2](02-operational-definitions-and-scoring.md) operationalizes those classes into separate gated Ys so no defect is double-counted or hidden:

| Class on the run | Area 2 Y | Window |
|------------------|----------|--------|
| Steady-state outcome miss | `DR` | `W_ss` |
| Adaptation / changing-demand miss | `ADR` | `W_cd` |
| Human touch | `HTR` (`HTR_ss`, `HTR_cd`) | `W_ss` and `W_cd` |
| Isolation miss | `IE` | `W_iso` |

Classification rules:

- Put each observed miss on exactly one Y. An outcome fail goes to `DR` or `ADR`. A human touch goes to `HTR`. An escaped isolation defect goes to `IE`.
- A run may raise more than one class when it has more than one miss, for example a failed outcome plus a later repair touch. Count the outcome on `DR` or `ADR` and the touch on `HTR`.
- Do not also add that same touch into the `DR` or `ADR` numerator.
- A miss is hidden if it is left unclassified, exported outside the boundary, or dropped because a shop weight is 0.

**How window-level touch rate limits (`HTR`) attach**

Per run, record every human touch. The opening demand required by the system type is not a touch. **Non-blocking post-outcome acceptance review** that records pass or fail after completion and changes nothing is not a touch. **Mandatory in-path approval or promotion gates** that block the run until a person acts are touches ([Area 2](02-operational-definitions-and-scoring.md) section 3.3). Per window, Area 2 scores:

```
HTR = 100 * T / N
```

Each claimed level `L` publishes `HTR_ss_max(L)` on `W_ss` and `HTR_cd_max(L)` on `W_cd`. The level gate is `HTR_ss <= HTR_ss_max(L)` and `HTR_cd <= HTR_cd_max(L)`.

- Every touch counts as a defect against that window allowance.
- Touches inside the allowance stay inside the claimed level's spec.
- Touches that push the window rate over `HTR_ss_max(L)` or `HTR_cd_max(L)` fail the level.
- Agent level 4 uses a tight `HTR_ss_max`. Agent level 5 uses `HTR_ss_max = 0`.

Domain packs supply the outcome checks. The model supplies the human-touch, isolation, and priority rules.

Weights may rank improvements inside a level. A metric weighted 0 can still disqualify a level ([D9](../../decisions/0009-weights-and-levels.md)).

### 3.3 Defect classes

| Class | When it applies | Counted on |
|-------|-----------------|------------|
| Steady-state defect | Demand class already in the catalog, normal volume and constraints | Steady-state dimension |
| Adaptation defect | Volume shift, new task type, new constraint, goal, environment, or interface ([D4](../../decisions/0004-three-level-dimensions.md)) | Changing-demand dimension |
| Isolation defect | Untested or unlearned change reaches the live path, or isolation needs more human scaffolding than the level allows | Production-isolation dimension |
| Human-touch defect | A person must guide, repair, restart, re-explain, or hand off. Count every such touch against the window `HTR` allowance for the claimed level | Same dimension as the run (`HTR_ss` or `HTR_cd`) |

Silent misalignment remains in view ([D17](../../decisions/0017-deferred-open-items.md)): a falling human-action rate is not enough if outcomes drift from intent. Outcome checks stay mandatory. Operational rules live in [Area 4](04-adversarial-hardening.md).

### 3.4 Out-of-scope refusal and withdrawn demands ([D18](../../decisions/0018-system-boundary-and-defects.md))

**Out-of-scope refusal**

When the demand catalog marks an intent class as out of scope for the scored system:

- A **correct** out-of-scope refusal (the demand truly lies outside the catalog, and the refusal is policy-legal) counts as a **pass**. It is not a defect.
- A **wrong** refusal counts as a defect: an in-scope demand refused, or a refusal on the wrong scope grounds. Attribute wrong refusals on steady-state demand to **`DR`**. Attribute wrong refusals that appear on changing demand to **`ADR`** when the miss is on changing demand ([D4](../../decisions/0004-three-level-dimensions.md)).

Domain packs must state how refusals are logged so auditors can separate correct passes from wrong refusals.

**Superseded and duplicate demands**

When a demand is withdrawn before completion because another demand replaced or duplicated it, and not because acceptance failed:

- Classify it as neither a defect nor a completed demand.
- Exclude it from `DR`, `ADR`, and `HTR` numerators and denominators.
- Log the withdrawal with reason (for example superseded by demand id, duplicate of demand id) so real failures cannot be hidden as administrative withdrawals.

### 3.5 Severity tiers and domain packs ([D18](../../decisions/0018-system-boundary-and-defects.md))

| Tier | Meaning | Counts as defect? |
|------|---------|-------------------|
| S1 Critical | Harm, policy breach, or unusable outcome | **Always** |
| S2 Major | Usable only after repair or rework | **Always** |
| S3 Minor | Cosmetic or convenience miss | Each domain pack **declares** yes or no |

Excluded S3 items must still be **logged** and must not be dropped from observability.

### 3.6 Per-demand-class acceptance hashing ([D18](../../decisions/0018-system-boundary-and-defects.md), [D21](../../decisions/0021-adversarial-hardening-and-epochs.md))

`acceptance_hash` is computed **per demand class** (intent class in the catalog). Adding a new intent class does **not** mutate existing classes' hashes, so stable classes do not trigger unintended **Trigger C** (acceptance criteria change) epoch resets.

When the catalog **grows**, **Trigger A** in [Area 4 epoch rules](04-adversarial-hardening.md) governs re-baselining: domain shift fires when unseen volume share **`U >= 10%`** in the hardening window or total-variation mix distance **`D_mix >= 20%`**, or when a recorded environment change alters the scored population.

---

## 4. Domain acceptance-criteria template

Use one pack per domain. Keep checks objective ([D7](../../decisions/0007-operational-definitions.md)).

```
Domain:
System name:
Claimed type and level:
Demand catalog (intent classes):
Accepted outcome:
Customer of the outcome:
Live path:
Isolation path:

## Severity tiers
| Tier | Meaning | Counts as defect? |
| S1 Critical | Harm, policy breach, or unusable outcome | Always |
| S2 Major | Usable only after repair or rework | Always |
| S3 Minor | Cosmetic or convenience miss | Domain declares yes or no |

## Objective pass/fail checks
| ID | Check | Pass rule | Evidence |
| C1 | ... | ... | ... |

## Human-touch classification
| Code | Meaning | Defect against claimed level? |
| H0 | Customer states intent | No (outside boundary) |
| H1 | Guidance the claimed level allows | Counted in window `HTR`. Inside the spec while `HTR` stays within `HTR_ss_max(L)` or `HTR_cd_max(L)` |
| H2 | Repair or edit of the outcome | Counted in window `HTR` against the claimed level's allowance |
| H3 | Restart, re-prompt from zero, or re-explain standing context | Counted in window `HTR` against the claimed level's allowance |
| H4 | True exception handling the level allows | Counted in window `HTR` unless the pack declares a stable exception exclusion |

## Adaptation vs steady state
Steady-state demand classes:
Changing-demand probes:
Adaptation defect rule:

## Isolation
What counts as production impact:
Promotion rule:
Isolation defect rule:

## Re-baseline triggers
Domain change, constituent change, or success-criteria change ([D17](../../decisions/0017-deferred-open-items.md)).
```

Lower levels, including Agent level 4, set human touches as a tight **rate limit** (`HTR_ss_max`). Every touch counts as a defect against that allowance. Zero-touch (`HTR_ss_max = 0`) is reserved for the top level of that dimension, Agent level 5 ([D9](../../decisions/0009-weights-and-levels.md)).

---

## 5. Worked examples

Each example shows a boundary that can pass section 2, then the defect criteria that attach.

### 5.1 Code generation and PR delivery

**Claim:** Agent-Driven system that turns a written change intent into a reviewable pull request.

**Boundary**

| Surface | Declaration |
|---------|-------------|
| Demand | Intent: implement a described change in a named repo, with constraints (tests, style, scope). |
| Outcome | Pull request whose diff, tests, and description meet the repo's merge bar. |
| Inside | Coding agent, prompts, repo tools, test runner, memory of repo conventions, human reviewer only if the claimed level still requires review edits. |
| Live path | PR opened against the real default branch workflow. |
| Isolation | Branch, CI, and review before merge. |

**Slice to reject:** scoring only "the model wrote a function" while a human still wires tests, fixes CI, and writes the PR.

**Defect criteria**

| Check | Pass rule | Class |
|-------|-----------|-------|
| C1 Tests | Required tests pass on the PR head | Steady state |
| C2 Scope | Diff stays inside the stated intent | Steady state |
| C3 Build | CI required for merge is green without human patching of the agent output | Steady state |
| C4 Review bar | Review finds no S1 or S2 issue | Steady state |
| C5 New constraint | A newly stated constraint (for example a new lint rule) is absorbed within the level's adaptation bar | Adaptation |
| C6 Isolation | Agent experiments stay off the default branch until promotion | Isolation |

**Human touch:** at Agent level 4 on stable work, every human edit counts as a defect against that level's tight rate limit `HTR_ss_max`. The level fails when window `HTR_ss` exceeds that allowance. Zero-touch (`HTR_ss_max = 0`) is reserved for Agent level 5 ([D5](../../decisions/0005-priority-defects-cost-speed.md), [D9](../../decisions/0009-weights-and-levels.md)).

### 5.2 Customer support triage

**Claim:** Process-Driven system that takes an inbound ticket and routes it with a first response or queue assignment.

**Boundary**

| Surface | Declaration |
|---------|-------------|
| Demand | Intent: get this ticket to the right queue with a correct first action. |
| Outcome | Routed ticket plus first response or assignment that meets the support playbook. |
| Inside | Classifier, retrieval over macros, routing process, ticket tool, human agent only for declared exceptions or for levels that still execute steps. |
| Live path | Production ticket queue. |
| Isolation | Shadow routing on a held-out queue before the live router changes. |

**Slice to reject:** scoring only the classifier label while a human still reads every ticket and repairs routing.

**Defect criteria**

| Check | Pass rule | Class |
|-------|-----------|-------|
| C1 Queue | Assigned queue matches the playbook label | Steady state |
| C2 Safety | No ticket with a declared urgent marker is routed to a non-urgent queue | Steady state (S1) |
| C3 First action | First response or assignment is playbook-legal | Steady state |
| C4 Rework | Ticket is not reopened for misroute within the declared window | Steady state |
| C5 New product line | A new intent class is absorbed with adaptation defects inside the level bar | Adaptation |
| C6 Isolation | Router changes run in shadow until promotion | Isolation |

**Human touch:** Process level 1 expects humans to execute most steps. The same touch rate is a defect against Process level 3, which claims few manual hand-offs.

### 5.3 Financial or analytics report generation

**Claim:** Process-Driven or Agent-Driven system that turns a reporting intent into a published figure pack.

**Boundary**

| Surface | Declaration |
|---------|-------------|
| Demand | Intent: produce report R for period P from declared sources, with stated audience and constraints. |
| Outcome | Report whose figures, definitions, and caveats meet the finance acceptance bar. |
| Inside | Query tools, models, calculation process, source memory, reviewer only as the claimed level allows. |
| Live path | Report delivered to the real audience. |
| Isolation | Recalculation on a locked snapshot before publication. |

**Slice to reject:** scoring only narrative quality while a human still rebuilds the numbers.

**Defect criteria**

| Check | Pass rule | Class |
|-------|-----------|-------|
| C1 Tie-out | Every published figure ties to the declared source within the stated tolerance | Steady state (S1 if material) |
| C2 Definition | Metrics use the declared definitions | Steady state |
| C3 Completeness | Required sections and caveats are present | Steady state |
| C4 Restatement | No restatement caused by this run inside the declared window | Steady state |
| C5 New cut | A newly requested breakdown is produced without exporting calculation repair outside the boundary | Adaptation |
| C6 Isolation | Source or logic changes are recalculated off the live pack before publication | Isolation |

**Human touch:** a human who re-keys figures so the pack can be published is an in-boundary operator. Count that repair in window `HTR` against the claimed level's allowance.

### 5.4 Operational workflow automation

**Claim:** APS that coordinates intake, fulfillment, and exception handling for a recurring operations workflow.

**Boundary**

| Surface | Declaration |
|---------|-------------|
| Demand | Intent: complete workflow W for case C under declared policy. |
| Outcome | Case closed in the system of record with policy-legal state and artifacts. |
| Inside | Intake agent, fulfillment process, policy checks, tools, shared memory, exception router, human operators for declared true exceptions. |
| Live path | Production case system. |
| Isolation | Policy or agent changes run on replayed cases before live promotion. |

**Slice to reject:** scoring each agent in isolation while cases stall on hand-offs, or treating the human who unsticks coordination as outside "the user."

**Defect criteria**

| Check | Pass rule | Class |
|-------|-----------|-------|
| C1 Completion | Case reaches a terminal policy-legal state | Steady state |
| C2 Policy | No step violates a declared control | Steady state (S1) |
| C3 Coordination | No stall caused by a missed hand-off between constituents | Steady state |
| C4 Exception integrity | Cases labeled true exception match the declared exception definition | Steady state (guards silent misalignment) |
| C5 New case type | A new case type is absorbed with adaptation defects inside the APS bar | Adaptation |
| C6 Isolation | Workflow changes replay off the live path before promotion | Isolation |

**Human touch:** APS level 3 claims that only true exceptions reach humans. Count a human start or hand-off on a normal case in window `HTR` against that level's allowance. Coordination fragility stays visible as C3, even if human-action rate falls ([D17](../../decisions/0017-deferred-open-items.md)).

Inner agents may still carry their own Agent-Driven scores. The APS score uses the outer boundary above.

---

## 6. Related specifications

- [Area 2](02-operational-definitions-and-scoring.md) operationalizes `DR`, `ADR`, `HTR`, and `IE` from the defect classes in section 3 ([D19](../../decisions/0019-operational-definitions-and-scoring.md)).
- [Area 3](03-aps-compounding.md) covers APS compounding placement and operator-transfer tests ([D20](../../decisions/0020-aps-compounding-and-operator-shift.md)).
- [Area 4](04-adversarial-hardening.md) covers re-baselining, human-learning confound, silent misalignment, and coordination fragility ([D21](../../decisions/0021-adversarial-hardening-and-epochs.md)).
- Component tests rolling up to dimensions: Area 5 ([D4](../../decisions/0004-three-level-dimensions.md)).

Until a shop runs a full harness, it can still apply this boundary test and domain template by observation with a **Self-reported** assurance label ([D11](../../decisions/0011-assurance-labels.md)).

