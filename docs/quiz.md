# Quick-Start Quiz

Observation-only placement in about **five minutes** ([D10](../decisions/0010-quick-start-quiz.md), [D23](../decisions/0023-adoption-prior-art-and-sop-boundary.md)). Definitions: [terms](terms.md).

## Job of the quiz

Place one [AI system](terms.md#ai-system) using only what a person can observe. No measuring harness. No self-ratings such as "we are a 4."

The quiz returns exactly this output shape:

**Your type, your current level, the first gate you miss, and your top recommended next move.**

Measuring that level's Ys later **confirms** the placement ([D10](../decisions/0010-quick-start-quiz.md)). Until then the result carries the **[Self-reported](terms.md#assurance-label)** [assurance label](terms.md#assurance-label).

## Time box and question count

| Phase | Questions | Target time |
|-------|-----------|-------------|
| Scope | 1 optional name field | 15 seconds |
| Route to one type | 3 | 60 seconds |
| Place the level | 6 to 11, depending on type | 3 minutes |
| Read the result | none | 45 seconds |

If the user is unsure of type, routing may add one tie-break question. Still one type per run ([D14](../decisions/0014-system-types-not-ladder.md)).

## Answer style

Every scored question uses observable buckets:

- **Last 10 similar runs** counts: 0-2, 3-5, 6-8, 9-10. Count the 10 most recent completed units of the declared atomic outcome unit inside the current 30-day window (same sample floor as [Area 2](../specs/02-operational-definitions-and-scoring.md) section 5.1 Self-reported). If fewer than 10 such units exist in that window, record `insufficient sample` for questions that need this count.
- Or **yes / no / mixed** for a practice the user can see (written steps, side-path test, saved template).

Banned question forms:

- "Rate your maturity from 1 to 5."
- "How good is your prompt engineering?"
- Anything that needs a dashboard, log pipeline, or eval harness.

## Routing questions (identify system type)

The first question is the **shape of the work** ([D10](../decisions/0010-quick-start-quiz.md)). [System types](terms.md#system-type) are not a ladder ([D14](../decisions/0014-system-types-not-ladder.md)). The user may score another type later.

### R1. Shape of the work you want to improve now (required)

| Choice | Type |
|--------|------|
| I write a prompt, the AI produces, I review and fix. | Prompt-Driven |
| Work follows defined steps. People or the AI execute those steps. | Process-Driven |
| I give a goal. An agent plans and does multi-step work. | Agent-Driven |
| Several agents and processes produce outcomes. People mostly handle exceptions. | Autonomous Production System |
| Not sure. | go to R2 and R3, then majority vote |

### R2. Who starts a typical outcome?

| Choice | Points to |
|--------|-----------|
| A person writes a prompt for this outcome. | Prompt-Driven |
| A person or a scheduler starts a documented process. | Process-Driven |
| A person states a goal; the agent continues until done or blocked. | Agent-Driven |
| The system starts or continues outcomes with no person kicking off each one. | APS |

### R3. What usually happens after the first output?

| Choice | Points to |
|--------|-----------|
| I edit or re-prompt until it is usable. | Prompt-Driven |
| The next defined step runs, with hand-offs between steps. | Process-Driven |
| The agent continues, recovers, or asks for more guidance. | Agent-Driven |
| Other agents or processes pick up the work. People see exceptions. | APS |

### Routing logic

1. If R1 names a type, that type is the quiz type. The user picks one type to learn first ([D10](../decisions/0010-quick-start-quiz.md)).
2. R2 and R3 do **not** override R1. If either disagrees with R1, the result adds a non-blocking **Routing note** (see [Output format](#output-format)).
3. If R1 is "Not sure":
   - Count votes from R2 and R3.
   - If one type has 2 votes, use it.
   - If R2 and R3 disagree, ask **R4 tie-break:** "Which sentence is closer to a normal day?" using the four R1 type sentences. R4 wins.
4. Scope check ([D2](../decisions/0002-ai-based-systems-scope-only.md)): if the user says the work has no AI in the path, stop. Output: `Out of scope: this model scores AI-based systems only.`

**APS note:** APS is scored as its own whole. The quiz does not average Prompt, Process, and Agent scores into an APS level ([D14](../decisions/0014-system-types-not-ladder.md)).

## Shared dimension checks (every type)

Every [level](terms.md#level) is judged on [steady state](terms.md#steady-state), [changing demand](terms.md#changing-demand), and [production isolation](terms.md#production-isolation) ([D4](../decisions/0004-three-level-dimensions.md)). After type-specific questions, ask these three. They can **cap** the level. They cannot raise it.

### D-SS. Steady state

On ordinary recurring work, how many of the last 10 outcomes were usable without a rescue rewrite or restart?

| D-SS count | Cap |
|------------|-----|
| 0-2 | `cap_D-SS = 1` |
| 3-5 | `cap_D-SS = 2` |
| 6-8 or 9-10 | no cap from this question (`cap_D-SS = max_level(type)`) |

### D-CD. Changing demand

The last time volume, task type, constraint, or goal changed, what did you observe?

| Choice | Cap |
|--------|-----|
| Quality broke and stayed broken until a person rebuilt the setup. | `cap_D-CD = 1` |
| Quality dipped; a person patched it; the patch was not reused. | cannot claim the type's top level (`cap_D-CD = max_level(type) - 1`: Prompt 3, Process 4, Agent 4, APS 3) |
| The system absorbed the change with a small reusable adjustment, and quality returned. | no cap from this question (`cap_D-CD = max_level(type)`) |

### D-PI. Production isolation

Where did you last try a change before it affected live outcomes?

| Choice | Cap |
|--------|-----|
| Directly on live work. There is no side path. | `cap_D-PI = 1` |
| Sometimes on a sample or side copy, often still on live work. | cannot claim the type's top two published levels (`cap_D-PI`: Prompt 2, Process 3, Agent 3, APS 2) |
| Changes are tried off the live path, then promoted. | no cap from this question (`cap_D-PI = max_level(type)`) |

**Cap rule:** `current_level = min(type_level_from_gates, cap_D-SS, cap_D-CD, cap_D-PI)`. Dimension caps can lower the level. They cannot raise it.

## Placement questions and gates by type

Level text and signals follow the [README](../README.md) tables. A level is met only when **all** of its gates are observed as met. Levels are consecutive: a later "yes" cannot skip an earlier miss.

Notation: `L_n` means the gates for level n.

### Prompt-Driven (4 levels)

[Compounding performance](terms.md#compounding-performance) is required from level 3 ([D13](../decisions/0013-compounding-performance-levels.md)).

**P1.** Of the last 10 similar tasks, how many first outputs were usable with only light edits?

**P2.** For a recurring task type, do you start from a saved prompt or template? (yes / no)

**P3.** Of the last 10 revisions, how many were heavy rewrites rather than light edits?

**P4.** On a task type you have done several times, do you still re-explain the same constraints on most runs? (yes / no)

**P5.** Over recent weeks on that same task type, has the re-explaining gone down while usable outcomes held? (yes / no / too early to tell)

**P6.** On stable work, are prompts shorter than they were, with equal or better results? (yes / no / too early to tell)

| Level | Gates (all must pass) | Miss if |
|-------|----------------------|---------|
| 1 | System produces AI outputs for this work. | Out of scope, or no AI output. |
| 2 | P1 is 6-8 or 9-10 **and** P2 is yes **and** P3 is 0-2 or 3-5. | First-try usable rate still low, or no reused structure. |
| 3 | Level 2 met **and** P4 is no **and** P5 is yes. | Recurring work still needs the same re-specification, or no observed decline. `too early to tell` fails level 3. |
| 4 | Level 3 met **and** P6 is yes. | Prompt length and edit load are not observed to trend down on stable domains. |

Level 1 is the default once the work is in scope. Heavy revision is the level 1 pattern, not a fail of level 1.

### Process-Driven (5 levels)

Compounding is required from level 4 ([D13](../decisions/0013-compounding-performance-levels.md)).

**S1.** Are the steps written down where the people or systems doing the work can follow them? (yes / no)

**S2.** Of the last 10 runs, how many had a person execute most of the steps?

**S3.** When the same inputs arrive, how many of the last 10 runs produced a consistent usable output?

**S4.** Of the last 10 runs, how many finished end-to-end with no manual hand-off?

**S5.** When a step failed in recent runs, did the system detect and route the failure before a person discovered it later? (yes / no / mixed)

**S6.** On a recurring failure class or repeated run type, is human intervention declining while usable outcomes hold? (yes / no / too early to tell)

**S7.** Over recent runs, is the process improving from its own outcomes, with human intervention falling and usable outcomes holding or rising? (yes / no / too early to tell)

| Level | Gates (all must pass) | Miss if |
|-------|----------------------|---------|
| 1 | S1 is yes. | Steps are not documented. Current level: not yet Process level 1. |
| 2 | Level 1 met **and** S3 is 6-8 or 9-10. | Same inputs do not yet give consistent outputs. |
| 3 | Level 2 met **and** S2 is 0-2 or 3-5 **and** S4 is 6-8 or 9-10. | People still execute most steps, or runs still need manual hand-offs. |
| 4 | Level 3 met **and** S5 is yes **and** S6 is yes. | Failures are still found by people after the fact, or recurring failure classes still need the same human intervention. Mixed or `too early to tell` fails level 4. |
| 5 | Level 4 met **and** S7 is yes. | No observed improvement from the system's own outcomes. |

### Agent-Driven (5 levels)

Compounding is required from level 3 ([D13](../decisions/0013-compounding-performance-levels.md)). Agent Level 4 uses a tight steady-state touch rate limit (`HTR_ss_max`). Every [human touch](terms.md#human-touch) counts against that allowance; touches above it are [defects](terms.md#defect) ([D5](../decisions/0005-priority-defects-cost-speed.md), [D9](../decisions/0009-weights-and-levels.md)). Zero-touch (`HTR_ss_max = 0`) is reserved for Agent Level 5 ([D9](../decisions/0009-weights-and-levels.md)).

**A1.** Of the last 10 tasks, how many needed detailed instructions almost from scratch?

**A2.** Of the last 10 multi-step tasks, how many completed without a full restart from the person?

**A3.** After a simple failure (tool error, missing field), does the agent recover or ask a specific question, or does the person restart? (recovers or asks / person restarts / mixed)

**A4.** On repeated work in the same domain, does context persist so you do not restate the same constraints? (yes / no)

**A5.** On that repeated domain work, has [guidance volume](terms.md#guidance-volume) gone down over recent tasks? (yes / no / too early to tell)

**A6.** Of the last 10 stable-domain outcomes, how many needed a human touch after the goal was stated? (0 / 1-2 / 3-5 / 6-8 / 9-10)

**A7.** On stable work, is guidance near zero, with outcome quality holding or rising? (yes / no / too early to tell)

Quiz mapping for steady-state bars: last-10 count 0 means `HTR_ss = 0`; count 1-2 is inside a tight allowance such as `HTR_ss_max = 20` per 100 outcomes ([D19](../decisions/0019-operational-definitions-and-scoring.md)).

| Level | Gates (all must pass) | Miss if |
|-------|----------------------|---------|
| 1 | Agent produces multi-step or goal-driven work. | Out of scope for this type. |
| 2 | A1 is 0-2 or 3-5 **and** A2 is 6-8 or 9-10 **and** A3 is recovers or asks. | Still needs detailed instructions almost every time, or restarts dominate. |
| 3 | Level 2 met **and** A4 is yes **and** A5 is yes. | Context does not persist, or guidance on repeated domain work is not observed to decline. |
| 4 | Level 3 met **and** A6 is 0 or 1-2. | Human touch rate on stable outcomes is above the tight Level 4 allowance (`HTR_ss_max`). Touches inside the allowance stay inside the spec. Touches above it fail Level 4. |
| 5 | Level 4 met **and** A6 is 0 **and** A7 is yes. | Stable work is not zero-touch (`HTR_ss_max = 0`), or guidance is not near zero, or quality is not holding. |

### Autonomous Production System (4 levels)

APS has **4 levels**. This quiz does **not** score a fifth APS level.

[Compounding performance](terms.md#compounding-performance) is required from **APS Level 2** and every higher APS level ([D20](../decisions/0020-aps-compounding-and-operator-shift.md)). **System-owned compounding** is required at **APS Level 4**.

**X1.** Of the last 10 outcomes, how many needed a person to start the run or hand work to the next agent or process?

**X2.** Of the last 10 coordinated runs, how many finished without a restart?

**X3.** Is exception routing defined so a failed run has a known next handler? (yes / no) (Defined exception routing means a written mapping from every declared failure or exception class to a named next handler, resolvable without asking an operator from scratch; see [Area 3](../specs/03-aps-compounding.md) sections 4.2 and 5.5.)

**X4.** Of the last 10 outcomes, how many completed with no human action?

**X5.** Is the definition of a "true exception" or a "new goal" written down, and has that definition stayed stable? (written and stable / written but drifting / not written)

**X6.** When a new goal arrived recently, did quality hold, and did human involvement stay flat or fall? (yes / no / too early to tell)

**X7.** On a recurring exception class or repeated coordinated run, is the cost of absorbing that class falling while outcomes hold? (yes / no / too early to tell)

**X8.** If the usual operator is replaced by a competent operator who may use only the system's artifacts, does compounding still hold? (yes / no / too early to tell / **solo_replay**)

**APS Level 2 bar ([D23](../decisions/0023-adoption-prior-art-and-sop-boundary.md), [Area 3](../specs/03-aps-compounding.md) section 5.2):** observable **X7 = yes** (cheapening a recurring exception class while outcomes hold) is sufficient for **Self-reported** five-minute quiz placement at APS Level 2. There is **no** written-artifact audit for Level 2 compounding in this quiz. Formal APS Level 2 confirmation under Area 3 requires a measured `A_k` series on successive new demand types: if `A_k` is unmeasured, the gate result is **`not shown`** and formal confirmation **fails closed**; it cannot pass on **X7** alone.

**APS Level 4 and operator swap ([D20](../decisions/0020-aps-compounding-and-operator-shift.md), [D23](../decisions/0023-adoption-prior-art-and-sop-boundary.md)):** For **Self-reported** results, you may answer **yes** or **solo_replay** on X8 when you completed a documented **7-day / artifact-only `solo_replay`** and compounding still held. **Harness-measured** and **Externally audited** APS Level 4 claims require a real two-operator swap.

| Level | Gates (all must pass) | Miss if |
|-------|----------------------|---------|
| 1 | Agents and processes exist and produce outcomes. | No coordinated production path. |
| 2 | X2 is 6-8 or 9-10 **and** X3 is yes **and** X7 is yes. | Restarts dominate, exceptions have no defined route, or the feedback loop is not yet compounding. `too early to tell` fails Level 2 compounding. |
| 3 | Level 2 met **and** X1 is 0-2 **and** X4 is 6-8 or 9-10 **and** X5 is written and stable **and** X7 is yes. | People still initiate or hand off most outcomes, "true exception" is unwritten or drifting, or compounding is not holding. |
| 4 | Level 3 met **and** X6 is yes **and** X8 is yes or **solo_replay** (Self-reported only). | New goals still need rising human involvement, quality does not hold, or compounding does not survive operator transfer. |

**Formal confirmation note:** Confirming APS Level 2 or higher against the formal specs also requires the four coordination Ys (`HDR`, `DLR`, `CAR`, `CRA`) from [Area 4](../specs/04-adversarial-hardening.md) Critique 4. This quiz does not ask those questions (deferred to v0.3.0).

X5 guards silent misalignment ([D17](../decisions/0017-deferred-open-items.md)): a high "no human action" rate cannot claim APS level 3 if exception definitions are drifting.

## Exact scoring algorithm

```
1. Apply scope check. If out of scope, stop.
2. Resolve type with the routing logic above.
3. Ask the type placement questions, then D-SS, D-CD, D-PI.
4. type_level = 0
5. For n in 1 .. max_level(type):
     if every gate for L_n is met:
       type_level = n
     else:
       first_missed_gate = the first failed gate of L_n
       break
   Apply D-SS as a steady-state check on type_level:
     if D-SS is 0-2 and type_level > 1:
       record a steady-state miss. Do not raise type_level from D-SS.
     if D-SS is 3-5 and type_level > 2:
       record a steady-state miss. Do not raise type_level from D-SS.
6. If type_level equals max_level(type):
     first_missed_gate = none. Top published level observed.
7. Set dimension caps from D-SS, D-CD, D-PI tables:
     current_level = min(type_level, cap_D-SS, cap_D-CD, cap_D-PI)
8. If a dimension cap lowered the level:
     first_missed_gate = the binding dimension cap or the type gate already recorded (whichever is more limiting for the user)
     Tie-break: defects and isolation before speed or polish (D5).
9. next_move = lookup table below for that first missed gate.
10. assurance = Self-reported
```

`max_level`: Prompt 4, Process 5, Agent 5, APS 4.

If even level 1 fails (Process with no written steps; out-of-scope work): `current_level = not yet level 1`.

## Top recommended next move (lookup)

One move only in the required output line. Defects first, then cost, then speed ([D5](../decisions/0005-priority-defects-cost-speed.md)). Weights are out of scope for the five-minute quiz ([D9](../decisions/0009-weights-and-levels.md)).

| First miss | Top recommended next move |
|------------|---------------------------|
| Prompt L2 | Save one structured prompt for the recurring task and use it for the next 10 runs. |
| Prompt L3 | Stop re-specifying from a blank page. Carry forward the constraints that already worked on this task type. |
| Prompt L4 | On stable work, shorten the prompt only when the usable rate holds. |
| Process L1 | Write the steps down in the order they actually run. |
| Process L2 | Freeze inputs and steps for one recurring run until outputs stop drifting. |
| Process L3 | Remove the most common manual hand-off so a run can finish end-to-end. |
| Process L4 | Make the process detect and route its own failed step, and absorb a recurring failure class with less human intervention than the first occurrences. |
| Process L5 | Record outcomes and feed the last failure back into the process before the next run. |
| Steady-state cap | Raise the usable rate on ordinary recurring work before claiming a higher level. |
| Agent L2 | Give the agent a reusable task brief and a simple recovery path so fewer runs restart from zero. |
| Agent L3 | Persist domain context so the next similar task does not need the same guidance again. |
| Agent L4 | On stable work, keep human touches inside the tight Level 4 allowance (`HTR_ss_max`). Count every touch against that allowance. Zero-touch is not required until Agent Level 5. |
| Agent L5 | Drive stable work to zero human touch (`HTR_ss_max = 0`) and near-zero guidance, only while outcome quality holds. |
| APS L2 | Define exception routing, stop restarting coordinated runs from scratch, and cheapen the next recurring exception class through that feedback loop. |
| APS L3 | Write down what counts as a true exception, then remove routine human start and hand-off. |
| APS L4 | Make compounding system-owned so a new goal still lands with quality held after an operator swap or documented solo_replay (Self-reported). |
| Changing-demand cap | After the next demand change, capture the patch in a reusable form instead of a one-off rescue. |
| Isolation cap | Try the next change on a side path or sample before it touches live outcomes. |
| Top level already met | Confirm with measured Ys when ready. Optionally score a second system type. |

After the four required fields, the result may list **defects to eliminate** for the missed level and 1-2 advisory CTPs ([D6](../decisions/0006-lss-ys-and-ctps.md)). Those extras stay below the required four-line output.

## Output format

Required block, always in this order:

```
Your type: Agent-Driven
Your current level: 2 (Self-reported)
The first gate you miss: Level 3 needs guidance volume on repeated domain work to decline, and context to persist. You still restate the same constraints.
Your top recommended next move: Persist domain context so the next similar task does not need the same guidance again.
```

Footer, always present:

```
Assurance: Self-reported. This is a starting level from observation, not a confirmed measurement.
Confirm later: measure this level's Ys (for example guidance volume and defect rate) when you add a harness.
Types: this result is one type only. Score another type in a separate run. No combined score.
```

If routing answers disagreed with R1, add a non-blocking routing note:

```
Routing note: some answers look like Process-Driven. You can run the quiz again for that type. Types are scored separately.
```

If a dimension cap bound the level, name that cap in "the first gate you miss."

## Worked example

Answers:

- R1 Agent-Driven. R2 goal then agent continues. R3 agent asks for guidance.
- A1 = 3-5. A2 = 6-8. A3 = recovers or asks. A4 = no. A5 = no.
- D-SS = 6-8. D-CD = quality dipped; patch not reused. D-PI = sometimes on a sample.

Score:

- Type gates: L1 met, L2 met, L3 miss on A4.
- type_level = 2.
- D-SS = 6-8, so `cap_D-SS = 5` (no cap).
- D-CD cap: cannot claim Agent level 5, so `cap_D-CD = 4`.
- D-PI cap: cannot claim Agent levels 4 or 5, so `cap_D-PI = 3`.
- current_level = min(2, 5, 4, 3) = 2.
- First miss remains the L3 context gate, because the type gates already stop at 2.

Output:

```
Your type: Agent-Driven
Your current level: 2 (Self-reported)
The first gate you miss: Level 3 needs context to persist on repeated domain work. You still restate the same constraints.
Your top recommended next move: Persist domain context so the next similar task does not need the same guidance again.
```

## What the quiz does not do

- It does not confirm a level. Measurement confirms ([D10](../decisions/0010-quick-start-quiz.md)).
- It does not apply shop weights or a House of Quality rank.
- It does not score a fifth APS level. APS compounding is scored from Level 2; Level 4 requires system-owned compounding that survives an operator swap or documented `solo_replay` for Self-reported claims only.
- It does not treat a skilled operator's prompt craft as system compounding ([D17](../decisions/0017-deferred-open-items.md)). If the user says quality rose only because they got better at prompting, P5 / A5 / S6 / S7 / X7 / X8 cannot be yes for the **system**.

## Related pages

- [Terms](terms.md)
- [Adoption boundary](adoption-boundary.md)
- [Prior-art comparison](prior-art/README.md)