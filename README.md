# AI Systems Maturity Model

Improve the quality of your AI systems, from prompts to fully autonomous agents.

A model to measure where your system's quality stands today, and recommendations on how to improve it.

**Why behind the model:** [docs/why-the-model.md](docs/why-the-model.md) (levels, terms, opening claims). Decisions: [decisions/README.md](decisions/README.md).

## Sound familiar?

- "It gets me 80% there. I fix the rest."
- "I keep re-explaining the same thing."
- "I can't leave my agents alone."
- "Worked yesterday, broke today."
- "How does everyone else get this to work?"

## The magic prompt won't save us

The magical prompt or end-all model everyone is searching for won't solve this. Here's why ([why doc](docs/why-the-model.md#the-magic-prompt-wont-save-us)):

- Better prompts fix one output, not the system ([D3](decisions/0003-whole-system-external-measurement.md)).
- Every run starts from zero. Same mistakes, same re-explaining.
- No gates or isolation. Defects reach production ([D4](decisions/0004-three-level-dimensions.md)).
- No learning loop. Nothing compounds ([D13](decisions/0013-compounding-performance-levels.md)).

What it really takes is a system the AI and agents work within.

## What this gives you

- Measure your current system's performance ([D3](decisions/0003-whole-system-external-measurement.md), [D7](decisions/0007-operational-definitions.md))
- Identify key areas to improve ([D9](decisions/0009-weights-and-levels.md))
- Exactly what to fix ([D9](decisions/0009-weights-and-levels.md))
- Watch your system get better with each change ([D3](decisions/0003-whole-system-external-measurement.md))
- Start by observing; no measuring harness needed ([D11](decisions/0011-assurance-labels.md))

Details: [why doc](docs/why-the-model.md#what-this-gives-you).

## Who can use this

- **Individual expert** - score your setup from what you already notice day to day. No tracking tools needed ([D11](decisions/0011-assurance-labels.md)).
- **Team lead** - one shared language for how good your team's AI work is, and what to fix first.
- **Organization** - see which AI systems across teams need the most help, and where to invest.

## How to get started

1. Pick the type that matches your work (below) ([D14](decisions/0014-system-types-not-ladder.md)).
2. Read its levels ([why doc](docs/why-the-model.md#four-system-types-why-these-four)).
3. Find the first level you don't meet yet. That's your next step.

Quick-start quiz coming soon ([D10](decisions/0010-quick-start-quiz.md)).

## The four system types

Each type: level lines and signals from the founding tables; [why doc](docs/why-the-model.md) has the reasoning per level. Judged on steady state, changing demand, and production isolation ([D4](decisions/0004-three-level-dimensions.md)).

### Prompt-Driven (4 levels)

You prompt, the AI produces, you fix.

From level 3: it must keep getting better ([compounding performance](#key-terms), [D13](decisions/0013-compounding-performance-levels.md)).

1. One-shot prompts need heavy revision. Signal: low first-try usable rate; high revision count.
2. Structured prompts raise first-try success. Signal: first-try rate rises; revision count falls.
3. Recurring task types need less re-specification. Signal: guidance volume on similar work declines.
4. Same intent, equal or better results with shorter prompts. Signal: prompt length and edit rate trend down on stable domains.

### Process-Driven (5 levels)

The AI works through defined steps.

From level 4: it must keep getting better ([compounding performance](#key-terms), [D13](decisions/0013-compounding-performance-levels.md)).

1. Documented steps; humans still execute most. Signal: human step percentage.
2. Repeatable; same inputs give consistent outputs. Signal: defect or rework rate; cycle-time variance.
3. End-to-end with gates; few manual hand-offs. Signal: percentage of runs with no human action.
4. Detects and routes its own failures. Signal: exception detection rate; resolution time.
5. Improves from its own outcomes. Signal: human intervention rate trends down; outcome quality holds or rises.

### Agent-Driven (5 levels)

Agents take goals and do multi-step work.

From level 3: it must keep getting better ([compounding performance](#key-terms), [D13](decisions/0013-compounding-performance-levels.md)).

1. Needs detailed instructions almost every time; little reuse. Signal: guidance volume per task; restart rate.
2. Multi-step work with moderate guidance and basic recovery. Signal: guidance volume per completed task.
3. Same domain needs less guidance over time; context persists. Signal: guidance-volume trend on repeated domain work.
4. Reliable from goals and constraints; proposes useful adjustments. Signal: human touch rate per outcome ([D5](decisions/0005-priority-defects-cost-speed.md)).
5. Sustains and improves with minimal guidance. Signal: guidance volume near zero on stable work; outcome quality trend.

### Autonomous Production System (4 levels today; fifth level open)

Agents and processes produce on their own; humans handle exceptions.

Where compounding starts is still open; a fifth level is possible ([D13](decisions/0013-compounding-performance-levels.md)).

1. Agents and processes exist; humans still initiate and hand off. Signal: percentage of outcomes needing human start or hand-off.
2. Coordinated runs finish with defined exception routing. Signal: percentage of runs that complete without restart.
3. Continuous outcomes; only true exceptions reach humans. Signal: percentage of outcomes with no human action ([D17](decisions/0017-deferred-open-items.md)).
4. Maintains quality and adapts to new goals with declining human involvement. Signal: human action rate trend; adaptation time; outcome quality stability ([D17](decisions/0017-deferred-open-items.md)).

Each type is scored on its own. No overall score ([D14](decisions/0014-system-types-not-ladder.md)).

## Key terms

- **e/e** - effectiveness and efficiency ([D12](decisions/0012-terms-performance-compounding.md))
- **Performance** - e/e at a point in time ([D12](decisions/0012-terms-performance-compounding.md))
- **Compounding performance** - e/e that keeps rising as each new demand type costs less guidance, information, and time to absorb than the last ([D12](decisions/0012-terms-performance-compounding.md), [D13](decisions/0013-compounding-performance-levels.md))

Full terms page planned ([D12](decisions/0012-terms-performance-compounding.md)). Measurement priority: defects, then cost, then speed; human touches are defects against the level you claim ([D5](decisions/0005-priority-defects-cost-speed.md)).

## Roadmap (proposed, not final)

- **v0.2.0** - per-system level pages in `docs/systems/`
- **v0.3.0** - operational definitions and formulas
- **v0.4.0** - component and system test dimensions
- **Later** - quick-start quiz, House of Quality ranking, terms page, open items from [D17](decisions/0017-deferred-open-items.md)

## Decisions

[decisions/README.md](decisions/README.md) - records, status, links.

## Repository layout

- `docs/` - process and reference; [release process](docs/release-process.md), [why the model](docs/why-the-model.md)
- `decisions/` - one record per decision; [index](decisions/README.md)
- `releases/` - state and history per release; open the newest file for current state
- `VERSION` - semver at repo root; matches latest release tag on `main`