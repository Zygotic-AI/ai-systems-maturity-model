# Why the model says what it says

Short index for readers who want the reasoning behind README lines. Sources are [decisions](../decisions/README.md) and the founding design discussion captured there.

## Name and subtitle

**AI Systems Maturity Model** with subtitle **Develop your AI systems from Prompt-Driven to Autonomous Production** ([D1](../decisions/0001-ai-systems-maturity-model-name.md)): plain name avoids vague or politically loaded qualifiers (Autonomous, External, Production, Progressive). The subtitle matches the path from prompt-driven work toward autonomous production without over-claiming autonomy for earlier stages.

## The magic prompt won't save us

These failures match what the external framework is meant to fix ([D3](../decisions/0003-whole-system-external-measurement.md), [D5](../decisions/0005-priority-defects-cost-speed.md)):

- **Better prompts fix one output, not the system:** scoring is whole-system; constituents are levers, not the score ([D3](../decisions/0003-whole-system-external-measurement.md)).
- **Every run starts from zero:** low maturity has little durable context or reuse across runs (Agent level 1 signal: little reuse; Process level 1: humans still run most steps).
- **No gates or isolation:** immature components change production directly; higher levels mature work off the live path ([D4](../decisions/0004-three-level-dimensions.md)).
- **No learning loop / nothing compounds:** from Prompt level 3 upward, compounding performance is required ([D13](../decisions/0013-compounding-performance-levels.md)).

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

Every level is also judged on **steady state**, **response to changing demand**, and **production isolation** ([D4](../decisions/0004-three-level-dimensions.md)). Higher levels take a smaller CTQ hit when demands change because they test and promote off the production path.

**No combined score** across types ([D14](../decisions/0014-system-types-not-ladder.md)). **APS** is the type that coordinates the others and is scored as its own whole ([D14](../decisions/0014-system-types-not-ladder.md)).

### Prompt-Driven (4 levels)

Why compounding from level 3: less re-specification on recurring work is compounding e/e; once required here, all higher Prompt levels must show it ([D13](../decisions/0013-compounding-performance-levels.md)).

| Level | Why this line |
|-------|----------------|
| 1 | One-shot prompts need heavy revision; primary signals first-try usable rate and revision count (founding level table). |
| 2 | Structured prompts (templates, examples, constraints) raise first-try success (founding level table). |
| 3 | Recurring task types stabilize; guidance volume on similar work declines (founding level table; compounding starts [D13](../decisions/0013-compounding-performance-levels.md)). |
| 4 | Same intent can yield equal or better results with shorter prompts on stable domains (founding level table). |

### Process-Driven (5 levels)

Why compounding from level 4: Richard placed compounding here for Process, not at level 3, so Process earns compounding on its own timeline ([D13](../decisions/0013-compounding-performance-levels.md)).

| Level | Why this line |
|-------|----------------|
| 1 | Process exists as documentation; humans still execute most steps (founding level table). |
| 2 | Repeatable: same inputs produce consistent outputs (founding level table). |
| 3 | End-to-end with gates; few manual hand-offs (founding level table). |
| 4 | Detects and routes its own failures (founding level table; compounding required from here [D13](../decisions/0013-compounding-performance-levels.md)). |
| 5 | Improves from its own outcomes; human intervention trends down (founding level table). Note: adversarial review warns that apparent self-improvement is often human-edited process ([D17](../decisions/0017-deferred-open-items.md)). |

### Agent-Driven (5 levels)

Why compounding from level 3: guidance-volume trend on a domain is the central Agent signal; compounding required from level 3 ([D13](../decisions/0013-compounding-performance-levels.md)).

| Level | Why this line |
|-------|----------------|
| 1 | Needs detailed instructions almost every time; little reuse (founding level table). |
| 2 | Completes multi-step work with moderate guidance and basic recovery (founding level table). |
| 3 | Same domain needs less guidance over time; context persists (founding level table; compounding starts [D13](../decisions/0013-compounding-performance-levels.md)). |
| 4 | Reliable from goals and constraints; proposes useful adjustments (founding level table). Human touch here is a defect against this level's spec ([D5](../decisions/0005-priority-defects-cost-speed.md), [D9](../decisions/0009-weights-and-levels.md)). |
| 5 | Sustains and improves with minimal guidance (founding level table). Re-baseline when constituents change so improvement is not confused with model or tool swaps ([D17](../decisions/0017-deferred-open-items.md)). |

### Autonomous Production System

Why four levels today: founding table had four APS levels; a fifth may appear where compounding is required between current levels 2 and 3 or 3 and 4 ([D13](../decisions/0013-compounding-performance-levels.md)). Compounding placement for APS remains open.

| Level | Why this line |
|-------|----------------|
| 1 | Multiple agents and processes exist but need human start, stop, and coordination (founding level table). |
| 2 | Coordinated runs finish with defined exception routing (founding level table). |
| 3 | Continuous outcomes; only true exceptions reach humans (founding level table). Risk: "true exception" can drift without a silent-misalignment signal ([D17](../decisions/0017-deferred-open-items.md)). |
| 4 | Maintains quality and adapts to new goals with declining human involvement (founding level table). Coordination fragility can rise as scope grows ([D17](../decisions/0017-deferred-open-items.md)). |

## Key terms

- **e/e:** effectiveness and efficiency ([D12](../decisions/0012-terms-performance-compounding.md)).
- **Performance:** e/e at a point in time ([D12](../decisions/0012-terms-performance-compounding.md)).
- **Compounding performance:** e/e that keeps rising, measured externally as each new kind of demand costs less guidance, information, and time to absorb than the last ([D12](../decisions/0012-terms-performance-compounding.md)).

## Measurement priorities (behind the level signals)

Defects first, then cost (non-price units before price), then speed ([D5](../decisions/0005-priority-defects-cost-speed.md)). Human interaction is not a separate priority: it is a **defect** against the level you claim (for example, a human touch on stable Agent level 4 work fails that level's spec). Speed does not move level until defects and cost are acceptable ([D5](../decisions/0005-priority-defects-cost-speed.md)).

External **quality metrics (Ys)** and internal **CTPs** follow Lean Six Sigma usage ([D6](../decisions/0006-lss-ys-and-ctps.md)). Every Y will get an operational definition and formula ([D7](../decisions/0007-operational-definitions.md)).