# AI Systems Maturity Model

Improve the quality of your AI systems, from prompts to fully autonomous agents.

See where you stand. Get the next fixes.

## Sound familiar?

- "It gets me 80% there. I fix the rest."
- "I keep re-explaining the same thing."
- "I can't leave my agents alone."
- "Worked yesterday, broke today."
- "How does everyone else get this to work?"

## The magic prompt won't save us

The magical prompt or end-all model everyone is searching for won't solve this. Here's why:

- Better prompts fix one output, not the system.
- Every run starts from zero. Same mistakes, same re-explaining.
- No gates or isolation. Defects reach production.
- No learning loop. Nothing compounds.

What it really takes is a system the AI and agents work within.

## What this gives you

- Where you stand
- What's holding you back
- What to fix next
- How to tell it worked
- Start by observing; no measuring harness needed ([D11](decisions/0011-assurance-labels.md))

## Who uses it and for what

- **Individual expert** - level from everyday work; light notes enough to start.
- **Team lead** - shared picture of level, defects, and what to tackle next.
- **Organization** - see which systems need the most help and what to fix first.

As systems climb, add a measurement harness when you want stronger assurance labels ([D11](decisions/0011-assurance-labels.md)).

## How to read a result

- **System type plus level** (example: Agent-Driven, level 2). No combined score across types ([D14](decisions/0014-system-types-not-ladder.md)).
- Types are not a ladder. Process-Driven or Agent-Driven can run strong without maxing Prompt-Driven. APS is the whole stack working as one.
- **Assurance labels:** self-reported, harness-measured, externally audited. Labels inform readers; they are not gates ([D11](decisions/0011-assurance-labels.md)).

## The four system types

Condensed levels; full definitions in a later release.

### Prompt-Driven (4 levels)

Compounding required from level 3 up ([D13](decisions/0013-compounding-performance-levels.md)).

1. One-shot prompts need heavy revision. Signal: low first-try usable rate; high revision count.
2. Structured prompts raise first-try success. Signal: first-try rate rises; revision count falls.
3. Recurring task types need less re-specification. Signal: guidance volume on similar work declines.
4. Same intent, equal or better results with shorter prompts. Signal: prompt length and edit rate trend down on stable domains.

### Process-Driven (5 levels)

Compounding required from level 4 up ([D13](decisions/0013-compounding-performance-levels.md)).

1. Documented steps; humans still execute most. Signal: human step percentage.
2. Repeatable; same inputs give consistent outputs. Signal: defect or rework rate; cycle-time variance.
3. End-to-end with gates; few manual hand-offs. Signal: percentage of runs with no human action.
4. Detects and routes its own failures. Signal: exception detection rate; resolution time.
5. Improves from its own outcomes. Signal: human intervention rate trends down; outcome quality holds or rises.

### Agent-Driven (5 levels)

Compounding required from level 3 up ([D13](decisions/0013-compounding-performance-levels.md)).

1. Needs detailed instructions almost every time; little reuse. Signal: guidance volume per task; restart rate.
2. Multi-step work with moderate guidance and basic recovery. Signal: guidance volume per completed task.
3. Same domain needs less guidance over time; context persists. Signal: guidance-volume trend on repeated domain work.
4. Reliable from goals and constraints; proposes useful adjustments. Signal: human touch rate per outcome.
5. Sustains and improves with minimal guidance. Signal: guidance volume near zero on stable work; outcome quality trend.

### Autonomous Production System (4 levels today; fifth level open)

Compounding placement is **open** (fifth level possible between 2-3 or 3-4) ([D13](decisions/0013-compounding-performance-levels.md)).

1. Agents and processes exist; humans still initiate and hand off. Signal: percentage of outcomes needing human start or hand-off.
2. Coordinated runs finish with defined exception routing. Signal: percentage of runs that complete without restart.
3. Continuous outcomes; only true exceptions reach humans. Signal: percentage of outcomes with no human action.
4. Maintains quality and adapts to new goals with declining human involvement. Signal: human action rate trend; adaptation time; outcome quality stability.

## Priority order

Fix in this order ([D5](decisions/0005-priority-defects-cost-speed.md)):

1. **Defects first**
2. **Cost** - non-price units before price
3. **Speed** - only after defects and cost fit the level

Same order for steady state, changing demand, and production isolation. Higher levels isolate, test, learn, and promote before production impact, with less human scaffolding ([D4](decisions/0004-three-level-dimensions.md)).

## Key terms

- **e/e** - effectiveness and efficiency
- **Performance** - e/e at a point in time
- **Compounding performance** - e/e that keeps rising as each new demand type costs less guidance, information, and time to absorb than the last

Full terms page planned ([D12](decisions/0012-terms-performance-compounding.md)).

## Not in v0.1.0 yet

- Per-system level pages (`docs/systems/`)
- Metric operational definitions and formulas ([D7](decisions/0007-operational-definitions.md))
- Quick-start quiz ([D10](decisions/0010-quick-start-quiz.md); agreed direction, not built)
- Open: system scope test ([D8](decisions/0008-system-scope-test-open.md)), deferred topics ([D17](decisions/0017-deferred-open-items.md))

## Roadmap (proposed, not final)

- **v0.2.0** - per-system level pages in `docs/systems/`
- **v0.3.0** - operational definitions and formulas
- **v0.4.0** - component and system test dimensions
- **Later** - quick-start quiz, House of Quality ranking, terms page, open items from [D17](decisions/0017-deferred-open-items.md)

## Decisions

[decisions/README.md](decisions/README.md) - records, status, links.

## Repository layout

- `docs/` - process and reference; [release process](docs/release-process.md)
- `decisions/` - one record per decision; [index](decisions/README.md)
- `releases/` - state and history per release; open the newest file for current state
- `source/` - private conversations (git-crypt); collaborators with a key only; agents without a key must not edit
- `VERSION` - semver at repo root; matches latest release tag on `main`