# Straw Man Design (Draft for Review)

**Status:** Straw Man Design (Draft for Review). Not a decision. Not shipped model text.

**Issue:** [#12 Area 6: Adoption tools, terms page, prior-art comparison, and SOP separation](https://github.com/Zygotic-AI/ai-systems-maturity-model/issues/12)

**Decisions in scope:** [D10](../../decisions/0010-quick-start-quiz.md), [D12](../../decisions/0012-terms-performance-compounding.md), [D14](../../decisions/0014-system-types-not-ladder.md), [D17](../../decisions/0017-deferred-open-items.md) item 4.

**Also used:** [D1](../../decisions/0001-ai-systems-maturity-model-name.md), [D2](../../decisions/0002-ai-based-systems-scope-only.md), [D3](../../decisions/0003-whole-system-external-measurement.md), [D4](../../decisions/0004-three-level-dimensions.md), [D5](../../decisions/0005-priority-defects-cost-speed.md), [D6](../../decisions/0006-lss-ys-and-ctps.md), [D7](../../decisions/0007-operational-definitions.md), [D9](../../decisions/0009-weights-and-levels.md), [D11](../../decisions/0011-assurance-labels.md), [D13](../../decisions/0013-compounding-performance-levels.md), [D16](../../decisions/0016-repo-carries-all-context.md). Current public copy: [README](../../README.md), [why the model](../why-the-model.md).

This draft proposes public adoption surfaces and a clean split between published architecture principles and any organization's own SOP. Reviewers should treat every quiz threshold, glossary line, and comparison cell as a proposal to accept, edit, or reject.

**Cross-PR alignment (Richard, 2026-12-25):** APS stays at **4 levels**, with compounding required from **APS Level 2** and system-owned compounding required at **APS Level 4**. Assurance labels are only **Self-reported**, **Harness-measured**, and **Externally audited**. Agent Level 4 uses a tight human-touch rate limit; zero-touch is reserved for Agent Level 5 ([D9](../../decisions/0009-weights-and-levels.md)).

## 1. Purpose and proposed public surfaces

Area 6 is how a reader starts, shares language, and sees how this model sits next to prior art, without pulling a shop's internal runbooks into this repo.

| Surface | Proposed path (not created by this straw man) | Source |
|---------|-----------------------------------------------|--------|
| Quick-start quiz | `docs/quiz.md` plus a later interactive form | [D10](../../decisions/0010-quick-start-quiz.md) |
| Terms page | `docs/terms.md` | [D12](../../decisions/0012-terms-performance-compounding.md) |
| Prior-art front page | `docs/prior-art/README.md` | [D17](../../decisions/0017-deferred-open-items.md) item 4 |
| One page per framework | `docs/prior-art/<framework>.md` | [D17](../../decisions/0017-deferred-open-items.md) item 4 |
| Architecture vs SOP boundary | short section on the README or `docs/adoption-boundary.md` | Issue #12 |

Rules that stay fixed while those pages are drafted:

- Score one [system type](../../decisions/0014-system-types-not-ladder.md) at a time. No combined score.
- Quiz results carry the **Self-reported** assurance label. Assurance labels never gate access ([D11](../../decisions/0011-assurance-labels.md)).
- First mention of a locked term on any page links to the terms page ([D12](../../decisions/0012-terms-performance-compounding.md)).
- This repo publishes implementation-agnostic principles. A shop's SOP stays outside this repo ([D16](../../decisions/0016-repo-carries-all-context.md)).

## 2. Quick-Start Quiz (D10)

### 2.1 Job of the quiz

Place one AI system in about five minutes, using only what a person can observe. No measuring harness. No self-ratings such as "we are a 4."

The quiz returns exactly this output shape:

**Your type, your current level, the first gate you miss, and your top recommended next move.**

Measuring that level's Ys later **confirms** the placement ([D10](../../decisions/0010-quick-start-quiz.md)). Until then the result carries the **Self-reported** assurance label.

### 2.2 Time box and question count

| Phase | Questions | Target time |
|-------|-----------|-------------|
| Scope | 1 optional name field | 15 seconds |
| Route to one type | 3 | 60 seconds |
| Place the level | 6 to 11, depending on type | 3 minutes |
| Read the result | none | 45 seconds |

If the user is unsure of type, routing may add one tie-break question. Still one type per run ([D10](../../decisions/0010-quick-start-quiz.md), [D14](../../decisions/0014-system-types-not-ladder.md)).

### 2.3 Answer style

Every scored question uses observable buckets. Proposed default:

- **Last 10 similar runs** counts: 0-2, 3-5, 6-8, 9-10.
- Or **yes / no / mixed** for a practice the user can see (written steps, side-path test, saved template).

Banned question forms:

- "Rate your maturity from 1 to 5."
- "How good is your prompt engineering?"
- Anything that needs a dashboard, log pipeline, or eval harness.

### 2.4 Routing questions (identify system type)

[D10](../../decisions/0010-quick-start-quiz.md): the first question is the **shape of the work**. [D14](../../decisions/0014-system-types-not-ladder.md): types are not a ladder. The user may score another type later.

**R1. Shape of the work you want to improve now** (required)

| Choice | Type |
|--------|------|
| I write a prompt, the AI produces, I review and fix. | Prompt-Driven |
| Work follows defined steps. People or the AI execute those steps. | Process-Driven |
| I give a goal. An agent plans and does multi-step work. | Agent-Driven |
| Several agents and processes produce outcomes. People mostly handle exceptions. | Autonomous Production System |
| Not sure. | go to R2 and R3, then majority vote |

**R2. Who starts a typical outcome?**

| Choice | Points to |
|--------|-----------|
| A person writes a prompt for this outcome. | Prompt-Driven |
| A person or a scheduler starts a documented process. | Process-Driven |
| A person states a goal; the agent continues until done or blocked. | Agent-Driven |
| The system starts or continues outcomes with no person kicking off each one. | APS |

**R3. What usually happens after the first output?**

| Choice | Points to |
|--------|-----------|
| I edit or re-prompt until it is usable. | Prompt-Driven |
| The next defined step runs, with hand-offs between steps. | Process-Driven |
| The agent continues, recovers, or asks for more guidance. | Agent-Driven |
| Other agents or processes pick up the work. People see exceptions. | APS |

**Routing logic**

1. If R1 names a type, that type is the quiz type. This honors D10: the user picks one type to learn first.
2. R2 and R3 do not override R1. If either disagrees with R1, the result adds: `Routing note: some answers look like <other type>. You can run the quiz again for that type. Types are scored separately.`
3. If R1 is "Not sure":
   - Count votes from R2 and R3.
   - If one type has 2 votes, use it.
   - If R2 and R3 disagree, ask **R4 tie-break:** "Which sentence is closer to a normal day?" using the four R1 type sentences. R4 wins.
4. Scope check ([D2](../../decisions/0002-ai-based-systems-scope-only.md)): if the user says the work has no AI in the path, stop. Output: `Out of scope: this model scores AI-based systems only.`

APS note ([D14](../../decisions/0014-system-types-not-ladder.md)): APS is scored as its own whole. The quiz does not average Prompt, Process, and Agent scores into an APS level.

### 2.5 Shared dimension checks (every type)

Every level is judged on steady state, changing demand, and production isolation ([D4](../../decisions/0004-three-level-dimensions.md)). After type-specific questions, ask these three. They can **cap** the level. They cannot raise it.

**D-SS. Steady state.** On ordinary recurring work, how many of the last 10 outcomes were usable without a rescue rewrite or restart?

| D-SS count | Cap |
|------------|-----|
| 0-2 | `cap_D-SS = 1` |
| 3-5 | `cap_D-SS = 2` |
| 6-8 or 9-10 | no cap from this question (`cap_D-SS = max_level(type)`) |

**D-CD. Changing demand.** The last time volume, task type, constraint, or goal changed, what did you observe?

| Choice | Cap |
|--------|-----|
| Quality broke and stayed broken until a person rebuilt the setup. | `cap_D-CD = 1` |
| Quality dipped; a person patched it; the patch was not reused. | cannot claim the type's top level (`cap_D-CD = max_level(type) - 1`: Prompt 3, Process 4, Agent 4, APS 3) |
| The system absorbed the change with a small reusable adjustment, and quality returned. | no cap from this question (`cap_D-CD = max_level(type)`) |

**D-PI. Production isolation.** Where did you last try a change before it affected live outcomes?

| Choice | Cap |
|--------|-----|
| Directly on live work. There is no side path. | `cap_D-PI = 1` |
| Sometimes on a sample or side copy, often still on live work. | cannot claim the type's top two published levels (`cap_D-PI`: Prompt 2, Process 3, Agent 3, APS 2) |
| Changes are tried off the live path, then promoted. | no cap from this question (`cap_D-PI = max_level(type)`) |

Cap rule: `current_level = min(type_level_from_gates, cap_D-SS, cap_D-CD, cap_D-PI)`. Dimension caps can lower the level. They cannot raise it.

### 2.6 Placement questions and gates by type

Level text and signals follow the current [README](../../README.md) tables. A level is met only when **all** of its gates are observed as met. Levels are consecutive: a later "yes" cannot skip an earlier miss.

Notation: `L_n` means the gates for level n.

#### Prompt-Driven (4 levels)

Compounding is required from level 3 ([D13](../../decisions/0013-compounding-performance-levels.md)).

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

#### Process-Driven (5 levels)

Compounding is required from level 4 ([D13](../../decisions/0013-compounding-performance-levels.md)).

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

#### Agent-Driven (5 levels)

Compounding is required from level 3 ([D13](../../decisions/0013-compounding-performance-levels.md)). Agent Level 4 uses a tight steady-state touch rate limit (`HTR_ss_max`). Every human touch counts against that allowance; touches above it are defects ([D5](../../decisions/0005-priority-defects-cost-speed.md), [D9](../../decisions/0009-weights-and-levels.md)). Zero-touch (`HTR_ss_max = 0`) is reserved for Agent Level 5 ([D9](../../decisions/0009-weights-and-levels.md)).

**A1.** Of the last 10 tasks, how many needed detailed instructions almost from scratch?

**A2.** Of the last 10 multi-step tasks, how many completed without a full restart from the person?

**A3.** After a simple failure (tool error, missing field), does the agent recover or ask a specific question, or does the person restart? (recovers or asks / person restarts / mixed)

**A4.** On repeated work in the same domain, does context persist so you do not restate the same constraints? (yes / no)

**A5.** On that repeated domain work, has guidance volume gone down over recent tasks? (yes / no / too early to tell)

**A6.** Of the last 10 stable-domain outcomes, how many needed a human touch after the goal was stated? (0 / 1-2 / 3-5 / 6-8 / 9-10)

**A7.** On stable work, is guidance near zero, with outcome quality holding or rising? (yes / no / too early to tell)

Quiz mapping for the Area 2 bars: last-10 count 0 means `HTR_ss = 0`; count 1-2 is inside a tight allowance such as `HTR_ss_max = 20` per 100 outcomes.

| Level | Gates (all must pass) | Miss if |
|-------|----------------------|---------|
| 1 | Agent produces multi-step or goal-driven work. | Out of scope for this type. |
| 2 | A1 is 0-2 or 3-5 **and** A2 is 6-8 or 9-10 **and** A3 is recovers or asks. | Still needs detailed instructions almost every time, or restarts dominate. |
| 3 | Level 2 met **and** A4 is yes **and** A5 is yes. | Context does not persist, or guidance on repeated domain work is not observed to decline. |
| 4 | Level 3 met **and** A6 is 0 or 1-2. | Human touch rate on stable outcomes is above the tight Level 4 allowance (`HTR_ss_max`). Touches inside the allowance stay inside the spec. Touches above it fail Level 4. |
| 5 | Level 4 met **and** A6 is 0 **and** A7 is yes. | Stable work is not zero-touch (`HTR_ss_max = 0`), or guidance is not near zero, or quality is not holding. |

#### Autonomous Production System (4 levels)

APS has **4 levels**. This quiz does **not** score a fifth APS level.

Compounding is required from **APS Level 2** and every higher APS level. Principle: compounding starts as soon as there is a component with a feedback loop that can be improved and added to. APS Level 2 is the first APS level with coordinated runs and defined exception routing, so that loop exists. **System-owned compounding** is required at **APS Level 4**: the compounding claim must survive an operator swap. [D13](../../decisions/0013-compounding-performance-levels.md) on `main` still lists APS placement as open; this straw man follows Richard's locked alignment of 2026-12-25.

**X1.** Of the last 10 outcomes, how many needed a person to start the run or hand work to the next agent or process?

**X2.** Of the last 10 coordinated runs, how many finished without a restart?

**X3.** Is exception routing defined so a failed run has a known next handler? (yes / no)

**X4.** Of the last 10 outcomes, how many completed with no human action?

**X5.** Is the definition of a "true exception" or a "new goal" written down, and has that definition stayed stable? (written and stable / written but drifting / not written)

**X6.** When a new goal arrived recently, did quality hold, and did human involvement stay flat or fall? (yes / no / too early to tell)

**X7.** On a recurring exception class or repeated coordinated run, is the cost of absorbing that class falling while outcomes hold? (yes / no / too early to tell)

**X8.** If the usual operator is replaced by a competent operator who may use only the system's artifacts, does compounding still hold? (yes / no / too early to tell)

| Level | Gates (all must pass) | Miss if |
|-------|----------------------|---------|
| 1 | Agents and processes exist and produce outcomes. | No coordinated production path. |
| 2 | X2 is 6-8 or 9-10 **and** X3 is yes **and** X7 is yes. | Restarts dominate, exceptions have no defined route, or the feedback loop is not yet compounding. `too early to tell` fails Level 2 compounding. |
| 3 | Level 2 met **and** X1 is 0-2 **and** X4 is 6-8 or 9-10 **and** X5 is written and stable **and** X7 is yes. | People still initiate or hand off most outcomes, "true exception" is unwritten or drifting, or compounding is not holding. |
| 4 | Level 3 met **and** X6 is yes **and** X8 is yes. | New goals still need rising human involvement, quality does not hold, or compounding does not survive an operator swap. |

X5 is a quiz guard for silent misalignment ([D17](../../decisions/0017-deferred-open-items.md)): a high "no human action" rate cannot claim APS level 3 if exception definitions are drifting.

### 2.7 Exact scoring algorithm

```
1. Apply scope check. If out of scope, stop.
2. Resolve type with the routing logic in 2.4.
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
7. Set dimension caps from the tables in 2.5:
     cap_D-SS from the D-SS count
     cap_D-CD from the D-CD choice
     cap_D-PI from the D-PI choice
   current_level = min(type_level, cap_D-SS, cap_D-CD, cap_D-PI)
8. If a dimension cap lowered the level:
     first_missed_gate = the dimension cap that bound, plus the type gate already recorded if type_level was also short.
     Report the lower of the two misses as "first gate you miss."
     Tie-break: defects and isolation before speed or polish (D5).
9. next_move = lookup table in 2.8 for that first missed gate.
10. assurance = Self-reported
```

`max_level`: Prompt 4, Process 5, Agent 5, APS 4.

If even level 1 fails (Process with no written steps; out-of-scope work): `current_level = not yet level 1`.

D-SS is a scored dimension cap, not an informal note. A 0-2 count sets `cap_D-SS = 1`. A 3-5 count sets `cap_D-SS = 2`.

### 2.8 Top recommended next move (lookup)

One move only in the required output line. Defects first, then cost, then speed ([D5](../../decisions/0005-priority-defects-cost-speed.md)). Weights are out of scope for the five-minute quiz ([D9](../../decisions/0009-weights-and-levels.md)).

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
| APS L4 | Make compounding system-owned so a new goal still lands with quality held after an operator swap. |
| Changing-demand cap | After the next demand change, capture the patch in a reusable form instead of a one-off rescue. |
| Isolation cap | Try the next change on a side path or sample before it touches live outcomes. |
| Top level already met | Confirm with measured Ys when ready. Optionally score a second system type. |

After the four required fields, the result may list **defects to eliminate** for the missed level and 1-2 advisory CTPs ([D10](../../decisions/0010-quick-start-quiz.md), [D6](../../decisions/0006-lss-ys-and-ctps.md)). Those extras stay below the required four-line output.

### 2.9 Output format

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

If routing answers disagreed:

```
Routing note: some answers look like Process-Driven. You can run the quiz again for that type.
```

If a dimension cap bound the level, name that cap in "the first gate you miss."

### 2.10 Worked example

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

### 2.11 What the quiz does not do

- It does not confirm a level. Measurement confirms ([D10](../../decisions/0010-quick-start-quiz.md)).
- It does not apply shop weights or a House of Quality rank.
- It does not score a fifth APS level. APS compounding is scored from Level 2; Level 4 requires system-owned compounding that survives an operator swap.
- It does not treat a skilled operator's prompt craft as system compounding ([D17](../../decisions/0017-deferred-open-items.md) human-learning confound). If the user says quality rose only because they got better at prompting, P5 / A5 / S6 / S7 / X7 / X8 cannot be yes for the **system**.

## 3. Full Terms Page Draft (D12)

Proposed canonical page: `docs/terms.md`. Definitions below lock the vocabulary Issue #12 named. Supporting terms follow so later pages can link first mentions ([D12](../../decisions/0012-terms-performance-compounding.md)).

Each entry: **term**, definition, **not this**, source.

### 3.1 Locked core terms

#### AI system

An **AI-based whole** that takes demand, produces outcomes, and can be judged from the outside as one unit.

- In scope: Prompt-Driven, Process-Driven, Agent-Driven, and Autonomous Production systems ([D2](../../decisions/0002-ai-based-systems-scope-only.md), [D3](../../decisions/0003-whole-system-external-measurement.md)).
- Constituents such as memory, harness, model, and tools are levers inside the score, not separate scored systems.
- **Not this:** pre-AI human coding; a single prompt; a model name; a partial slice chosen to hide weak integration. The exact boundary test is still open ([D8](../../decisions/0008-system-scope-test-open.md)).

#### e/e (effectiveness and efficiency)

**e/e** means **effectiveness and efficiency** together ([D12](../../decisions/0012-terms-performance-compounding.md)).

- Effectiveness: outcomes meet the acceptance bar for the domain.
- Efficiency: those outcomes use less guidance, information, time, and other cost than a weaker setup would need.
- **Not this:** speed alone; a model benchmark; a cost cut that raises defects.

#### Performance

**Performance** means e/e **at a point in time** ([D12](../../decisions/0012-terms-performance-compounding.md)).

- A level claim is a performance claim against fixed bars ([D9](../../decisions/0009-weights-and-levels.md)).
- **Not this:** a trend; a vendor roadmap; compounding.

#### Compounding performance

**Compounding performance** means e/e that **keeps rising**, measured from the outside as each new kind of demand costs less guidance, information, and time to absorb than the last ([D12](../../decisions/0012-terms-performance-compounding.md)).

- Required from Prompt level 3, Process level 4, and Agent level 3 ([D13](../../decisions/0013-compounding-performance-levels.md)).
- APS: 4 levels. Compounding required from APS Level 2, because compounding starts as soon as there is a component with a feedback loop that can be improved and added to. System-owned compounding is required at APS Level 4 and must survive an operator swap.
- Still meaningful when steady-state guidance is near zero, because the measure is the cost of absorbing the **next** kind of demand.
- **Not this:** a one-time jump after a model swap; the human getting better at prompting while the system stays the same ([D17](../../decisions/0017-deferred-open-items.md)).

#### Defect

A **defect** is an outcome, run, or interaction that misses the acceptance bar for the work, including a human touch the claimed level does not allow ([D5](../../decisions/0005-priority-defects-cost-speed.md)).

- Defects are first in the improvement order: defects, then cost, then speed.
- Per-domain acceptance criteria are still open ([D17](../../decisions/0017-deferred-open-items.md) item 1). Until they land, a shop states its bar in plain language and holds it steady for the scoring window.
- **Not this:** a style preference that still meets the bar; a slower run that is otherwise acceptable (speed is third).

#### Human touch

A **human touch** is a person starting, correcting, handing off, re-specifying, restarting, or otherwise intervening in a run.

- At low levels, some touches are how the system works.
- Lower levels set human touches as a **rate limit**. Zero touches apply only at the top level for that dimension ([D9](../../decisions/0009-weights-and-levels.md)).
- Agent Level 4 on stable work uses a tight allowance (`HTR_ss_max`). Every touch counts against that allowance. Touches above it are defects ([D5](../../decisions/0005-priority-defects-cost-speed.md)). Touches inside it stay inside the Level 4 spec.
- Agent Level 5 is the zero-touch bar: `HTR_ss_max = 0`.
- **Not this:** a separate priority category beside defects, cost, and speed.

#### Guidance volume

**Guidance volume** is the amount of instruction, constraint, and re-specification a person must supply for the system to produce an acceptable outcome.

- It is an external quality metric (Y) ([D6](../../decisions/0006-lss-ys-and-ctps.md)). The operational formula is deferred to the measurement release ([D7](../../decisions/0007-operational-definitions.md)).
- Level signals use it as a count, a rate, or a trend, depending on type ([README](../../README.md)).
- **Not this:** model context-window size; the length of a hidden system prompt the user never sees, unless that hidden text is still supplied or maintained as guidance for this system. Exact counting rules belong with D7.

#### Steady state

**Steady state** is how the system behaves under normal, ongoing demand ([D4](../../decisions/0004-three-level-dimensions.md)).

- Most current README level lines describe steady-state signals.
- **Not this:** a one-off demo; the first run after a rebuild.

#### Changing demand

**Changing demand** (response to changing demand) is how the system absorbs a realistic change: volume shift, new task type, new capability, constraint, environment, goal, or interface ([D4](../../decisions/0004-three-level-dimensions.md)).

- Higher levels take a smaller quality hit when demands change.
- **Not this:** only a traffic spike. The dimension is kept general on purpose.

#### Production isolation

**Production isolation** is the ability to isolate, test, learn, and promote before production impact ([D4](../../decisions/0004-three-level-dimensions.md)).

- Immature systems have only the live path. Higher levels mature change off that path, with less human scaffolding.
- **Not this:** a specific staging product; a required vendor pipeline. The principle is isolation before live impact.

#### Assurance label

An **assurance label** tells a reader how a result was obtained. A label is **never a gate** ([D11](../../decisions/0011-assurance-labels.md)).

The model uses **only** these three labels:

| Label | Meaning |
|-------|---------|
| **Self-reported** | Placement from what people can see and recall. Quiz results use this label. |
| **Harness-measured** | Ys and CTPs tracked with a measurement harness. |
| **Externally audited** | A party outside the shop checked the harness-measured result. |

- Anyone may publish a Self-reported result for their own improvement.
- Higher levels should recommend putting a harness in place ([D11](../../decisions/0011-assurance-labels.md)).
- **Not this:** a certification required before using the model; a substitute for meeting the level bars; any fourth public label name.

#### Re-baselining

**Re-baselining** is resetting the comparison window when the domain, constituents, or definition of success changes ([D17](../../decisions/0017-deferred-open-items.md)).

- Scores treat performance as comparable inside a fixed boundary. After a boundary change, later guidance or defect trends may be environmental shift, not maturity.
- Re-baseline before claiming compounding across a model swap, tool swap, domain change, or rewritten acceptance bar.
- **Not this:** quietly dropping bad weeks; moving the bar so a level stays claimed.

### 3.2 Supporting terms (same page, shorter entries)

| Term | Draft definition | Source |
|------|------------------|--------|
| System type | One of Prompt-Driven, Process-Driven, Agent-Driven, APS. Scored on its own. Not a rung on a single ladder. | [D14](../../decisions/0014-system-types-not-ladder.md) |
| Level | A fixed bar on the same quality metrics, judged on steady state, changing demand, and production isolation. | [D4](../../decisions/0004-three-level-dimensions.md), [D9](../../decisions/0009-weights-and-levels.md) |
| Result | System type plus level, for example "Agent-Driven, level 2". One shop may have several results. | [D14](../../decisions/0014-system-types-not-ladder.md) |
| Y (quality metric) | External measure of the whole system, such as defect rate or guidance volume. | [D6](../../decisions/0006-lss-ys-and-ctps.md) |
| CTP | Critical-to-process driver inside the system. Advisory. Y = f(X). | [D6](../../decisions/0006-lss-ys-and-ctps.md) |
| Constituent | Lever inside a system (memory, harness, model, tools). Not a peer scored type. | [D3](../../decisions/0003-whole-system-external-measurement.md) |
| APS | Autonomous Production System: the type made of other types working together, measured as its own whole. | [D14](../../decisions/0014-system-types-not-ladder.md) |
| Weight | Shop-chosen ranker for which improvement to do first inside a level. Cannot waive a defect that disqualifies the level. | [D9](../../decisions/0009-weights-and-levels.md) |
| Gate | The first unmet condition for the next level. The quiz and the README "how to get started" both use this idea. | [README](../../README.md), [D10](../../decisions/0010-quick-start-quiz.md) |

### 3.3 Terms page rules

- One canonical definition per term. README and level pages quote or link; they do not invent a second meaning.
- First mention on any page links to the terms page ([D12](../../decisions/0012-terms-performance-compounding.md)).
- If a later decision changes a definition, update the terms page in the same change.
- Open items stay marked open: D8 boundary test, D17 defect criteria, guidance-volume formula. APS compounding placement follows the 2026-12-25 lock in this straw man until [D13](../../decisions/0013-compounding-performance-levels.md) is updated on `main`.

## 4. Prior-Art Comparison Blueprint (D17 item 4)

[D17](../../decisions/0017-deferred-open-items.md) item 4 asks for a front page with a capability table and one-paragraph summaries, then one comparison page per framework.

This model does not replace those frameworks. It scores **AI system quality from the outside**. Several prior-art items score organizations, delivery pipelines, risk programs, or ML platforms.

### 4.1 Front-page capability table (structure)

Proposed columns. Cell values: **Yes**, **Partial**, **No**, **Different purpose**.

| Capability column | What "Yes" means for this model |
|-------------------|----------------------------------|
| AI-system specific | Built to score AI-based systems, not generic IT or org process alone. |
| Whole-system external Ys | Judges the running system from outcomes, not from the presence of practices. |
| Types kept separate | Does not force one ladder or one combined score across unlike system shapes. |
| Fixed level bars | The meaning of a level is the same for every shop. |
| Compounding over time | Asks whether e/e keeps rising as new demand arrives. |
| Changing demand | Scores absorption of new goals, volume, and constraints. |
| Production isolation | Scores test-and-promote off the live path. |
| Human-agent defects | Treats disallowed human touches as quality misses against the claimed level. |
| Start by observation | A useful first placement needs no harness. |
| Risk and governance | Covers organizational AI risk, rights, and compliance programs. |

Proposed rows: this model, then each candidate framework.

Draft cells for **this model** (for the front page):

| Framework | AI-system | External Ys | Types separate | Fixed bars | Compounding | Changing demand | Isolation | Human-agent defects | Observation start | Risk program |
|-----------|-----------|-------------|----------------|------------|-------------|-----------------|-----------|---------------------|-------------------|--------------|
| AI Systems Maturity Model | Yes | Yes | Yes | Yes | Yes | Yes | Yes | Yes | Yes | Partial |

"Partial" on risk: defects and isolation touch operational risk, but this repo is not an AI risk-management program.

Candidate frameworks fill the same columns on the front page. Exact Yes/Partial/No values are a review task; this straw man does not freeze those cells.

### 4.2 Candidate frameworks and one-paragraph positioning

**CMMI.** CMMI is a process-maturity model for organizations and projects. It asks whether defined practices exist and how they are institutionalized. This model asks how an AI system behaves on outcomes: defects, guidance, isolation, and compounding. A shop can be CMMI-mature and still run Prompt-Driven level 1 work. Use CMMI when the question is organizational process capability. Use this model when the question is the quality of a specific AI system.

**DORA / DevOps maturity.** DORA measures software delivery performance (lead time, deployment frequency, change fail rate, recovery) and related capabilities. That is close in spirit to external measurement, and it is aimed at software delivery systems. This model borrows the habit of scoring from the outside, then applies it to AI systems whose main costs are often guidance, rework, and human rescue, not only deploy cadence. A team can have strong DORA numbers and still re-prompt every AI task. Keep DORA for delivery performance. Use this model for AI-system e/e.

**MLOps maturity models.** Common MLOps ladders (including widely cited Google-style MLOps levels) score how automated the ML lifecycle is: data, training, deploy, monitor. They are strong on pipeline automation. They usually treat a trained model in production as the unit. This model scores the whole AI system that does work, including prompt-driven and agent-driven shapes that never train a model. MLOps maturity can be a CTP story (how the shop runs models). This model stays on external Ys of the working system.

**Gartner / enterprise AI maturity models.** Analyst enterprise AI maturity models typically score the organization: strategy, talent, data, operating model, and value at scale. They help executives compare programs. They do not place one agent stack at "Agent-Driven, level 2" from observed defects and guidance. Use enterprise models for portfolio and operating-model questions. Use this model when a team needs the next gate on a named system.

**NIST AI RMF.** The NIST AI Risk Management Framework organizes how an organization maps, measures, manages, and governs AI risk. It is a risk and trust framework, not a maturity ladder for prompt, process, agent, or autonomous production quality. Isolation, defect bars, and re-baselining in this model can support a Measure or Manage activity, but they do not replace Govern. Use NIST AI RMF for risk program design. Use this model for system-level quality placement and improvement order.

Optional later rows, if review wants them: ISO/IEC 42001 (AI management system), Microsoft or other vendor AI adoption models, TDWI analytics maturity. Add a row only with a one-paragraph summary and a comparison page.

### 4.3 Template for a per-framework comparison page

Proposed path: `docs/prior-art/<framework-slug>.md`.

```
# Comparison: <Framework name>

Status: draft / reviewed
Framework version or publication cited: <name, year, link>
Compared with: AI Systems Maturity Model <VERSION>

## What the framework is for
One short paragraph. Quote the framework's own purpose.

## Unit of analysis
Organization / project / pipeline / model / AI system / other.

## Capability table (same columns as the front page)
One row for the framework. One row for this model. Notes under any Partial cell.

## Where it is stronger than this model
Bullets. Be specific.

## Where this model is stronger for AI-system quality
Bullets. Tie each bullet to a decision (D3, D4, D5, D11, D12, D14).

## How a team can use both
A practical pairing, for example "NIST AI RMF for risk program, this model for placing one agent system."

## What this comparison does not claim
No certification equivalence. No combined score across frameworks.

## Sources
Public citations only.
```

Front-page summary paragraph for each framework should be reusable as the opening of that framework's comparison page.

### 4.4 Comparison writing rules

- Describe prior art from public sources. Do not invent a rating the framework does not publish.
- Do not claim this model is "higher maturity" than CMMI or NIST. Different purpose is a valid cell.
- Keep the front page scannable: table first, then one paragraph per framework, then links to comparison pages.

## 5. Architecture principles vs internal SOP boundary

### 5.1 The split

| Layer | Lives | Audience | Changes when |
|-------|-------|----------|--------------|
| **Architecture principles** | This public repo | Any team adopting the model | A decision record changes the model |
| **Internal SOP** | Outside this repo, in the adopting organization | That organization's people and agents | That organization changes tools, roles, or runbooks |

The public model says **how humans and agents work together** in implementation-agnostic terms. An SOP says **how this shop does that on Tuesday**, with named tools, queues, prompts, and owners.

[D16](../../decisions/0016-repo-carries-all-context.md) already keeps private working material out of this repo. The same rule applies to any adopter's SOP: this repository carries the public model, not a shop's operating procedures.

### 5.2 What counts as an architecture principle (in this repo)

Publish here:

- System types, levels, gates, and the three dimensions ([D3](../../decisions/0003-whole-system-external-measurement.md), [D4](../../decisions/0004-three-level-dimensions.md), [D14](../../decisions/0014-system-types-not-ladder.md)).
- Measurement stance: whole system, outside Ys, defects then cost then speed ([D3](../../decisions/0003-whole-system-external-measurement.md), [D5](../../decisions/0005-priority-defects-cost-speed.md), [D6](../../decisions/0006-lss-ys-and-ctps.md)).
- Human-agent rules that any shop can apply:
  - Who initiates work at each type and level.
  - When a human touch is expected, and when it is a defect against the claimed level.
  - That change is isolated, tested, and promoted before live impact, with less human scaffolding at higher levels.
  - That compounding must show up in the system, not only in the operator's prompt craft.
  - That exception definitions stay written and stable, especially in APS.
- Terms, quiz, assurance labels, prior-art comparison.
- Advisory CTP examples clearly marked as examples, not required products ([D6](../../decisions/0006-lss-ys-and-ctps.md)).

Principle form: observable, tool-neutral, testable from outside.

Example principle: "At Agent-Driven Level 4 on stable work, every human touch counts against the tight rate limit `HTR_ss_max`. Touches above that allowance fail the level. Zero-touch (`HTR_ss_max = 0`) is reserved for Agent Level 5."

### 5.3 What counts as internal SOP (outside this repo)

Leave out of this repo:

- Named products, model IDs, prompt libraries, and ticket queues.
- Role rosters, on-call rotations, approval chains, and chat channels.
- Step-by-step runbooks ("open tool X, paste template Y, file ticket Z").
- Org-specific acceptance bars that have not been generalized.
- Screenshots, credentials, customer data, and private transcripts.

SOP form: imperative, local, tool-bound.

Example SOP line (stays in the shop): "On-call uses the support queue and the saved billing prompt; escalations go to the duty lead."

### 5.4 Adoption path for a team

1. Read the principles and terms in this repo.
2. Run the quiz on one system type. Record a Self-reported result.
3. Write or update **their** SOP so daily work can meet the next gate.
4. Optionally add a harness and re-score with a Harness-measured label.
5. Keep the SOP in the shop's own store. If a lesson is general, propose a principle or decision change here. Do not paste the SOP into this repo.

### 5.5 Boundary tests (use when editing public docs)

A sentence belongs in this repo only if all of these are true:

- A different organization could apply it without renaming tools.
- It can be checked from outcomes or observed practice, not from access to a private wiki.
- It does not depend on unpublished conversation ([D16](../../decisions/0016-repo-carries-all-context.md)).

If any test fails, the sentence is SOP or private context. Keep it out.

### 5.6 What this straw man does not publish

- No sample SOP pack.
- No required vendor stack, named tool chain, or folder layout for adopters.
- No mapping from this model onto a private implementation.

## 6. Proposed implementation order (after review)

1. Settle the open questions in section 7.
2. Land `docs/terms.md` from section 3, then link first mentions from README.
3. Land the quiz as a markdown decision tree from section 2. Interactive form later.
4. Land the prior-art front page and one comparison page, then the rest.
5. Add the architecture vs SOP boundary to the README or a short adoption page.
6. Do not bump `VERSION` in this straw-man change. Shipping these surfaces belongs to a later release ([release process](../release-process.md)).

## 7. Open questions for review

For Richard and Atlas to settle when talking this through:

1. **Quiz routing:** If R1 names a type and R2/R3 point elsewhere, should the quiz keep the user's pick (this draft) or force a re-pick before placement?
2. **Prior-art first cut:** Publish the five frameworks in section 4.2 first, or start with a shorter set (for example DORA, an MLOps ladder, and NIST AI RMF)?
3. **SOP examples:** Should the public repo include a clearly fake, tool-neutral illustration of the boundary, or only the rule with zero SOP-shaped examples?
4. **APS Level 2 quiz bar:** Is X7 (cheapening a recurring exception class) enough observed evidence of compounding at APS Level 2, or should Level 2 also require a written feedback-loop artifact?
5. **Operator-swap substitute:** For a Self-reported APS Level 4 claim, may a solo expert use a time-away or artifact-only substitute when a second operator is unavailable?

## 8. Review checklist

- [ ] Quiz stays within about five minutes and uses observation only.
- [ ] Output always states type, current level, first missed gate, and top next move.
- [ ] Types stay separate; no combined score.
- [ ] Terms match D12, D4, D5, D9, D11, and D17 without a second meaning.
- [ ] Assurance labels are only Self-reported, Harness-measured, and Externally audited.
- [ ] APS quiz scores 4 levels, compounding from Level 2, and system-owned compounding at Level 4.
- [ ] Agent Level 4 is a tight `HTR_ss_max` allowance; Agent Level 5 is `HTR_ss_max = 0`.
- [ ] Prior-art pages compare capabilities without ranking unlike frameworks as one ladder.
- [ ] Public principles stay tool-neutral; SOP stays outside this repo.
- [ ] No em dash characters in shipped copy.
