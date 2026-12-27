# AI Systems Maturity Model

Improve the quality of your AI systems, from prompts to fully autonomous agents.

A model to measure where your system's quality stands today, and recommendations on how to improve it.

**Start in five minutes:** take the [Quick-Start Quiz](docs/quiz.md) (observation-only, no tracking tools needed) or read the [authoritative specs](docs/specs/01-system-boundary-and-defects.md).

## Sound familiar?

- "It gets me 80% there. I fix the rest."
- "I keep re-explaining the same thing."
- "I can't leave my agents alone."
- "Worked yesterday, broke today."
- "How does everyone else get this to work?"

## The magic prompt won't save us

The magical prompt or end-all model everyone is searching for won't solve this.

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

See [why-the-model.md](docs/why-the-model.md#what-this-gives-you) for decision links.

## Who can use this

- **Individual expert** - score your setup from what you already notice day to day. No tracking tools needed ([D11](decisions/0011-assurance-labels.md)).
- **Team lead** - one shared language for how good your team's AI work is, and what to fix first.
- **Organization** - see which AI systems across teams need the most help, and where to invest.

## How to get started

1. Run the [Quick-Start Quiz](docs/quiz.md) or pick the type that matches your work (below) ([D14](decisions/0014-system-types-not-ladder.md)).
2. Read its levels in [docs/systems/](docs/systems/README.md) ([D4](decisions/0004-three-level-dimensions.md) dimensions; compounding cuts [D13](decisions/0013-compounding-performance-levels.md), APS detail [D20](decisions/0020-aps-compounding-and-operator-shift.md)). Authoritative bars and formulas live in [docs/specs/](docs/specs/01-system-boundary-and-defects.md).
3. Find the first level you don't meet yet. That's your next step. Use [docs/terms.md](docs/terms.md) for definitions and label your result with one assurance label ([D11](decisions/0011-assurance-labels.md)).

## Documentation

**Adoption and reference**

- [Quick-Start Quiz](docs/quiz.md) - observation-only placement in about five minutes ([D10](decisions/0010-quick-start-quiz.md), [D23](decisions/0023-adoption-prior-art-and-sop-boundary.md))
- [Terms](docs/terms.md) - shared vocabulary ([D12](decisions/0012-terms-performance-compounding.md))
- [Prior-Art Comparisons](docs/prior-art/README.md) - how this model relates to CMMI, DORA, MLOps, enterprise AI maturity, NIST AI RMF ([D23](decisions/0023-adoption-prior-art-and-sop-boundary.md))
- [Architecture Principles vs Internal SOP Boundary](docs/adoption-boundary.md) - what belongs in this repo vs your organization ([D23](decisions/0023-adoption-prior-art-and-sop-boundary.md))
- [Per-system level pages](docs/systems/README.md) - operator-facing level guides for all four types ([D14](decisions/0014-system-types-not-ladder.md))

**Authoritative specifications** (`docs/specs/`, decided 2026-12-26)

- [01 System boundary and defects](docs/specs/01-system-boundary-and-defects.md) ([D18](decisions/0018-system-boundary-and-defects.md))
- [02 Operational definitions and scoring](docs/specs/02-operational-definitions-and-scoring.md) ([D19](decisions/0019-operational-definitions-and-scoring.md))
- [03 APS compounding](docs/specs/03-aps-compounding.md) ([D20](decisions/0020-aps-compounding-and-operator-shift.md))
- [04 Adversarial hardening](docs/specs/04-adversarial-hardening.md) ([D21](decisions/0021-adversarial-hardening-and-epochs.md))
- [05 Test dimensions and House of Quality](docs/specs/05-test-dimensions-and-house-of-quality.md) ([D22](decisions/0022-test-dimensions-and-house-of-quality.md))

**Assurance labels** (three only, never a gate): Self-reported, Harness-measured, Externally audited ([D11](decisions/0011-assurance-labels.md)).

## The four system types

Judged on steady state, changing demand, and production isolation ([D4](decisions/0004-three-level-dimensions.md)).

### Prompt-Driven (4 levels)

Level guide: [docs/systems/prompt-driven.md](docs/systems/prompt-driven.md)

You prompt, the AI produces, you fix.

From level 3: it must keep getting better ([compounding performance](#key-terms), [D13](decisions/0013-compounding-performance-levels.md)).

1. One-shot prompts need heavy revision. Signal: low first-try usable rate; high revision count.
2. Structured prompts raise first-try success. Signal: first-try rate rises; revision count falls.
3. Recurring task types need less re-specification. Signal: guidance volume on similar work declines.
4. Same intent, equal or better results with shorter prompts. Signal: prompt length and edit rate trend down on stable domains.

### Process-Driven (5 levels)

Level guide: [docs/systems/process-driven.md](docs/systems/process-driven.md)

The AI works through defined steps.

From level 4: it must keep getting better ([compounding performance](#key-terms), [D13](decisions/0013-compounding-performance-levels.md)).

1. Documented steps; humans still execute most. Signal: human step percentage.
2. Repeatable; same inputs give consistent outputs. Signal: defect or rework rate; cycle-time variance.
3. End-to-end with gates; few manual hand-offs. Signal: percentage of runs with no human action.
4. Detects and routes its own failures. Signal: exception detection rate; resolution time.
5. Improves from its own outcomes. Signal: human intervention rate trends down; outcome quality holds or rises.

### Agent-Driven (5 levels)

Level guide: [docs/systems/agent-driven.md](docs/systems/agent-driven.md)

Agents take goals and do multi-step work.

From level 3: it must keep getting better ([compounding performance](#key-terms), [D13](decisions/0013-compounding-performance-levels.md)).

1. Needs detailed instructions almost every time; little reuse. Signal: guidance volume per task; restart rate.
2. Multi-step work with moderate guidance and basic recovery. Signal: guidance volume per completed task.
3. Same domain needs less guidance over time; context persists. Signal: guidance-volume trend on repeated domain work.
4. Reliable from goals and constraints; proposes useful adjustments. Signal: human touch rate per outcome ([D5](decisions/0005-priority-defects-cost-speed.md)).
5. Sustains and improves with minimal guidance. Signal: guidance volume near zero on stable work; outcome quality trend.

### Autonomous Production System (4 levels)

Level guide: [docs/systems/autonomous-production-system.md](docs/systems/autonomous-production-system.md)

Agents and processes produce on their own; humans handle exceptions.

Compounding is required from **level 2** onward; **level 4** requires system-owned compounding ([D20](decisions/0020-aps-compounding-and-operator-shift.md), [docs/specs/03-aps-compounding.md](docs/specs/03-aps-compounding.md)).

1. Agents and processes exist; humans still initiate and hand off. Signal: percentage of outcomes needing human start or hand-off.
2. Coordinated runs finish with defined exception routing. Signal: percentage of runs that complete without restart.
3. Continuous outcomes; only true exceptions reach humans. Signal: percentage of outcomes with no human action.
4. Maintains quality and adapts to new goals with declining human involvement; compounding survives operator transfer at the assurance label you claim. Signal: human action rate trend; adaptation time; outcome quality stability.

Each type is scored on its own. No overall score ([D14](decisions/0014-system-types-not-ladder.md)).

## Key terms

- **e/e** - effectiveness and efficiency ([D12](decisions/0012-terms-performance-compounding.md))
- **Performance** - e/e at a point in time ([D12](decisions/0012-terms-performance-compounding.md))
- **Compounding performance** - e/e that keeps rising as each new demand type costs less guidance, information, and time to absorb than the last ([D12](decisions/0012-terms-performance-compounding.md), [D13](decisions/0013-compounding-performance-levels.md))

Full glossary: [docs/terms.md](docs/terms.md) ([D12](decisions/0012-terms-performance-compounding.md)). Measurement priority: defects, then cost, then speed; human touches are defects against the level you claim ([D5](decisions/0005-priority-defects-cost-speed.md)).

## Roadmap

- **v0.2.1** (current, released 2026-12-26) - patch fixes for bugs, contradictions, and scoring ambiguities found during pilot scoring ([releases/v0.2.1.md](releases/v0.2.1.md))
- **v0.2.0** (released 2026-12-26) - [decisions D18-D23](decisions/README.md), [authoritative specs](docs/specs/01-system-boundary-and-defects.md), public adoption docs ([quiz](docs/quiz.md), [terms](docs/terms.md), [prior art](docs/prior-art/README.md), [SOP boundary](docs/adoption-boundary.md)), and operator [per-system level pages](docs/systems/README.md) ([releases/v0.2.0.md](releases/v0.2.0.md))
- **v0.3.0** (planned) - calibrated numeric level bars, standalone templates and quiz additions, and domain packs
- **v0.4.0** (planned) - House of Quality worksheet and calculator tooling

## Decisions

[decisions/README.md](decisions/README.md) - records, status, links. [D18](decisions/0018-system-boundary-and-defects.md) through [D23](decisions/0023-adoption-prior-art-and-sop-boundary.md) closed the deferred workshop items from [D17](decisions/0017-deferred-open-items.md) (2026-12-26).

Decision-backed notes: [docs/why-the-model.md](docs/why-the-model.md). Full index: [decisions/README.md](decisions/README.md). Level wording without a recorded why: [releases/v0.1.1.md](releases/v0.1.1.md#items-with-no-recorded-reason-yet).

**Workshop history:** [D18](decisions/0018-system-boundary-and-defects.md) through [D23](decisions/0023-adoption-prior-art-and-sop-boundary.md) are decided (2026-12-26) in [decisions/README.md](decisions/README.md). `docs/strawmen/` remains as historical workshop drafts, superseded by `decisions/0018`-`0023` and `docs/specs/`.

## Repository layout

- `docs/` - process and reference; [release process](docs/release-process.md), [why the model](docs/why-the-model.md), [quiz](docs/quiz.md), [terms](docs/terms.md), [adoption boundary](docs/adoption-boundary.md), [prior art](docs/prior-art/README.md)
- `docs/systems/` - per-type level pages ([index](docs/systems/README.md))
- `docs/specs/` - authoritative specifications implementing D18-D22
- `docs/strawmen/` - historical workshop drafts (superseded by `decisions/0018`-`0023` and `docs/specs/`)
- `decisions/` - one record per decision; [index](decisions/README.md)
- `releases/` - state and history per release; open the newest file for current state
- `VERSION` - semver at repo root; matches latest release tag on `main`