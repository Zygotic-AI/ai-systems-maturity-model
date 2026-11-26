# Why the model says what it says

Short index for readers who want the reasoning behind README lines. Sources are [decisions](../decisions/README.md) only.

## Name and subtitle

**AI Systems Maturity Model** with subtitle **Develop your AI systems from Prompt-Driven to Autonomous Production** ([D1](../decisions/0001-ai-systems-maturity-model-name.md)): plain name avoids vague or politically loaded qualifiers (Autonomous, External, Production, Progressive). The subtitle matches the path from prompt-driven work toward autonomous production without over-claiming autonomy for earlier stages.

## The magic prompt won't save us

These failures match what the external framework is meant to fix ([D3](../decisions/0003-whole-system-external-measurement.md), [D5](../decisions/0005-priority-defects-cost-speed.md)):

- **Better prompts fix one output, not the system:** scoring is whole-system; constituents are levers, not the score ([D3](../decisions/0003-whole-system-external-measurement.md)).
- **Every run starts from zero:** no recorded reason in decisions yet (see [v0.1.1 release notes](../releases/v0.1.1.md#items-with-no-recorded-reason-yet)).
- **No gates or isolation:** immature components change production directly; higher levels mature work off the live path ([D4](../decisions/0004-three-level-dimensions.md)).
- **No learning loop / nothing compounds:** from Prompt level 3 upward, compounding performance is required where [D13](../decisions/0013-compounding-performance-levels.md) applies.

## What this gives you

- **Measure performance:** external quality metrics (Ys) on any implementation ([D3](../decisions/0003-whole-system-external-measurement.md), [D7](../decisions/0007-operational-definitions.md)).
- **Identify areas to improve:** levels encode spec limits on the same Ys; gates show what must improve next ([D9](../decisions/0009-weights-and-levels.md)).
- **Exactly what to fix:** ranked improvements via House of Quality style matrix (weights per shop, fixed level bars) ([D9](../decisions/0009-weights-and-levels.md)).
- **Watch improvement after each change:** re-measure after changing a constituent or after more runs on the same domain ([D3](../decisions/0003-whole-system-external-measurement.md)).
- **Start by observing:** assurance labels are never a gate; self-report is valid for your own improvement ([D11](../decisions/0011-assurance-labels.md)).

## Who can use this

- **Individual expert:** observation-first, minimal harness ([D11](../decisions/0011-assurance-labels.md)).
- **Team lead / Organization:** see release doc [items with no recorded reason yet](../releases/v0.1.1.md#items-with-no-recorded-reason-yet); no separate rationale is recorded beyond shared model and assurance rules.

## How to get started

Pick one **system type** (not a universal ladder), find the first level you do not meet, improve toward the next gate ([D14](../decisions/0014-system-types-not-ladder.md), [D10](../decisions/0010-quick-start-quiz.md) for the future quiz flow).

## Four system types (why these four)

Only **AI-based** stacks are in scope; Pre-AI human coding is out ([D2](../decisions/0002-ai-based-systems-scope-only.md)). Each type is a **whole system** scored from the outside. Memory, tools, harness, and model choice are levers inside the score, not peer types ([D3](../decisions/0003-whole-system-external-measurement.md)). Level counts differ (4, 5, 5, 4 today) because breaks follow real jumps in capability and declining guidance, not a fixed count of five ([D3](../decisions/0003-whole-system-external-measurement.md)).

Every level is also judged on **steady state**, **response to changing demand**, and **production isolation** ([D4](../decisions/0004-three-level-dimensions.md)). Higher levels take a smaller quality hit when demands change because they test and promote off the production path ([D4](../decisions/0004-three-level-dimensions.md)).

**No combined score** across types ([D14](../decisions/0014-system-types-not-ladder.md)). **APS** is the type that coordinates the others and is scored as its own whole ([D14](../decisions/0014-system-types-not-ladder.md)).

### Prompt-Driven (4 levels)

Why compounding from level 3: [D13](../decisions/0013-compounding-performance-levels.md) requires compounding performance from Prompt level 3 and every higher Prompt level.

| Level | Why this line |
|-------|----------------|
| 1 | Reason to be recorded with the v0.2.0 level page. |
| 2 | Reason to be recorded with the v0.2.0 level page. |
| 3 | Compounding performance required from here ([D13](../decisions/0013-compounding-performance-levels.md)). |
| 4 | Reason to be recorded with the v0.2.0 level page. |

### Process-Driven (5 levels)

Why compounding from level 4: [D13](../decisions/0013-compounding-performance-levels.md) requires compounding performance from Process level 4 and every higher Process level.

| Level | Why this line |
|-------|----------------|
| 1 | Reason to be recorded with the v0.2.0 level page. |
| 2 | Reason to be recorded with the v0.2.0 level page. |
| 3 | Reason to be recorded with the v0.2.0 level page. |
| 4 | Compounding performance required from here ([D13](../decisions/0013-compounding-performance-levels.md)). |
| 5 | Apparent self-improvement may be human-edited process ([D17](../decisions/0017-deferred-open-items.md)). |

### Agent-Driven (5 levels)

Why compounding from level 3: [D13](../decisions/0013-compounding-performance-levels.md) requires compounding performance from Agent level 3 and every higher Agent level.

| Level | Why this line |
|-------|----------------|
| 1 | Reason to be recorded with the v0.2.0 level page. |
| 2 | Reason to be recorded with the v0.2.0 level page. |
| 3 | Compounding performance required from here ([D13](../decisions/0013-compounding-performance-levels.md)). |
| 4 | Human touch on stable work is a defect against this level's spec ([D5](../decisions/0005-priority-defects-cost-speed.md), [D9](../decisions/0009-weights-and-levels.md)). |
| 5 | Re-baseline when constituents change so improvement is not confused with model or tool swaps ([D17](../decisions/0017-deferred-open-items.md)). |

### Autonomous Production System

Why four levels today: [D3](../decisions/0003-whole-system-external-measurement.md) lists APS at four levels (possibly five). APS compounding placement remains open ([D13](../decisions/0013-compounding-performance-levels.md)).

| Level | Why this line |
|-------|----------------|
| 1 | Reason to be recorded with the v0.2.0 level page. |
| 2 | Reason to be recorded with the v0.2.0 level page. |
| 3 | Silent misalignment risk when "true exception" drifts ([D17](../decisions/0017-deferred-open-items.md)). |
| 4 | Coordination fragility can rise as scope grows ([D17](../decisions/0017-deferred-open-items.md)). |

## Key terms

- **e/e:** effectiveness and efficiency ([D12](../decisions/0012-terms-performance-compounding.md)).
- **Performance:** e/e at a point in time ([D12](../decisions/0012-terms-performance-compounding.md)).
- **Compounding performance:** e/e that keeps rising, measured externally as each new kind of demand costs less guidance, information, and time to absorb than the last ([D12](../decisions/0012-terms-performance-compounding.md)).

## Measurement priorities (behind the level signals)

Defects first, then cost (non-price units before price), then speed ([D5](../decisions/0005-priority-defects-cost-speed.md)). Human interaction is not a separate priority: it is a **defect** against the level you claim (for example, a human touch on stable Agent level 4 work fails that level's spec). Speed does not move level until defects and cost are acceptable ([D5](../decisions/0005-priority-defects-cost-speed.md)).

External **quality metrics (Ys)** and internal **CTPs** follow Lean Six Sigma usage ([D6](../decisions/0006-lss-ys-and-ctps.md)). Every Y will get an operational definition and formula ([D7](../decisions/0007-operational-definitions.md)).