# ai-systems-maturity-model
AI Systems Maturity Model: external, defects-first measurement of AI-based systems from Prompt-Driven to Autonomous Production Systems.

## Purpose

We measure AI-based systems from the outside by their results, not by how they are built inside.

- Defects-first judgment keeps claims tied to what users and operators actually experience.
- External Ys (outcomes) are what we score; internal parts are levers that move the system, not separate maturity scores ([D3](decisions/0003-whole-system-external-measurement.md)).

## What we're trying to do

- Show a system's current level for its type.
- Name the exact metrics that must move to reach the next level.
- Point to common changes that move those metrics: better memory, ADRs, knowledge bases, isolation and onboarding processes, and similar CTPs ([D6](decisions/0006-lss-ys-and-ctps.md), [D7](decisions/0007-operational-definitions.md)).

## Who uses it and for what

- **Individual expert** - observe the system in daily work; minimal recording is enough to start.
- **Team lead** - align the team on level, defects, and the next improvements to pursue.
- **Organization** - compare systems and improvement plans without a single composite score across types.

Individuals can work by observation with minimal recording. As systems climb, we recommend a measurement harness so Ys and CTPs are tracked consistently ([D11](decisions/0011-assurance-labels.md)).

## How to read a result

- A result is **system type plus level** (for example Agent-Driven, level 2). Each type is judged separately; there is **no combined score** ([D14](decisions/0014-system-types-not-ladder.md)).
- Types are not a ladder. APS is the type where the others work together as one whole; you can mature Process-Driven or Agent-Driven without ever reaching Prompt-Driven level 3 ([D14](decisions/0014-system-types-not-ladder.md)).
- **Assurance labels** sit beside a published result: self-reported, harness-measured, externally audited. A label informs readers; it is never a gate ([D11](decisions/0011-assurance-labels.md)).

## The four system types

Each type has its own levels. Summaries below are condensed from the level tables; full operational definitions come in a later release.

### Prompt-Driven (4 levels)

Compounding performance required from **level 3** upward ([D13](decisions/0013-compounding-performance-levels.md)).

1. One-shot prompts need heavy revision; first-try usable rate low, revision count high.
2. Structured prompts raise first-try success; first-try rate rises, revision count falls.
3. Recurring task types need less re-specification; guidance volume on similar work declines.
4. Same intent, equal or better results with shorter prompts; prompt length and edit rate trend down on stable domains.

### Process-Driven (5 levels)

Compounding performance required from **level 4** upward ([D13](decisions/0013-compounding-performance-levels.md)).

1. Documented steps; humans still execute most of them; human step percentage is the signal.
2. Repeatable runs; same inputs give consistent outputs; defect or rework rate and cycle-time variance.
3. End-to-end runs with gates; few manual hand-offs; percentage of runs with no human action.
4. Detects and routes its own failures; exception detection rate and resolution time.
5. Improves from its own outcomes; human intervention rate trends down while outcome quality holds or rises.

### Agent-Driven (5 levels)

Compounding performance required from **level 3** upward ([D13](decisions/0013-compounding-performance-levels.md)).

1. Needs detailed instructions almost every time; little reuse; guidance volume per task and restart rate.
2. Completes multi-step work with moderate guidance and basic recovery; guidance volume per completed task.
3. Same domain needs progressively less guidance; context persists; guidance-volume trend on repeated domain work.
4. Executes reliably from goals and constraints; proposes useful adjustments; human touch rate per outcome.
5. Sustains and improves performance with minimal guidance; guidance volume near zero on stable work, outcome quality trend.

### Autonomous Production System (4 levels today; fifth level open)

**Compounding placement is open** - possibly a new level between 2 and 3 or between 3 and 4, which would make five APS levels ([D13](decisions/0013-compounding-performance-levels.md)).

1. Agents and processes exist but need human initiation and hand-off; percentage of outcomes needing human start or hand-off.
2. Coordinated runs finish with defined exception routing; percentage of runs that complete without restart.
3. Generates outcomes continuously; only true exceptions reach humans; percentage of outcomes with no human action.
4. Maintains quality and adapts to new goals with declining human involvement; human action rate trend, adaptation time, outcome quality stability.

## Priority order

1. **Defects** first - including human touches when the target level allows none ([D5](decisions/0005-priority-defects-cost-speed.md)).
2. **Cost** second - non-price cost units before price-based cost ([D5](decisions/0005-priority-defects-cost-speed.md)).
3. **Speed** third - only after defects and cost are acceptable for that level ([D5](decisions/0005-priority-defects-cost-speed.md)).

This order applies across three dimensions at each level: steady state, response to changing demand, and production isolation. Higher levels isolate, test, learn, and promote before production impact, with less human scaffolding ([D4](decisions/0004-three-level-dimensions.md)).

## Key terms

- **e/e** - effectiveness and efficiency ([D12](decisions/0012-terms-performance-compounding.md)).
- **Performance** - e/e at a point in time ([D12](decisions/0012-terms-performance-compounding.md)).
- **Compounding performance** - e/e that keeps rising from the outside as each new kind of demand costs less guidance, information, and time to absorb than the last ([D12](decisions/0012-terms-performance-compounding.md)).

A full terms page is planned; first mention of each term on future pages will link to its definition ([D12](decisions/0012-terms-performance-compounding.md)).

## Not in v0.1.0 yet

- Per-system level pages under `docs/systems/`.
- Metric operational definitions and formulas ([D7](decisions/0007-operational-definitions.md)).
- Quick-start quiz (agreed direction, not built yet) ([D10](decisions/0010-quick-start-quiz.md)).
- Open items: system scope test ([D8](decisions/0008-system-scope-test-open.md)) and deferred workshop topics ([D17](decisions/0017-deferred-open-items.md)).

## Roadmap (proposed, not final)

- **v0.2.0** - per-system level pages in `docs/systems/`.
- **v0.3.0** - metric operational definitions and formulas.
- **v0.4.0** - component and system test dimensions.
- **Later** - quick-start quiz ([D10](decisions/0010-quick-start-quiz.md)), improvement ranking (House of Quality) ([D9](decisions/0009-weights-and-levels.md)), terms page ([D12](decisions/0012-terms-performance-compounding.md)), open items from [D17](decisions/0017-deferred-open-items.md).

## Decisions

Decision records, status, and links: [decisions/README.md](decisions/README.md).

## Repository layout

- `docs/` - process and reference documentation; see [release process](docs/release-process.md).
- `decisions/` - one record per decision (public plain text); see [decisions index](decisions/README.md).
- `releases/` - one markdown file per release (state and history). To see current state, open the newest file in `releases/`.
- `source/` - private conversations, encrypted with git-crypt; only collaborators with an enrolled key can read it; agents without a key must never edit it.
- `VERSION` - current semver for the project (no `v` prefix); kept in sync with the latest release tag on `main`.