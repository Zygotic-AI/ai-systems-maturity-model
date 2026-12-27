# Terms

Canonical glossary for the AI Systems Maturity Model ([D12](../decisions/0012-terms-performance-compounding.md)). The first mention of each locked term on any public page should link here.

Each entry: **term**, definition, **not this**, and decision sources where helpful.

## Locked core terms

### AI system

An **AI-based whole** that takes demand, produces outcomes, and can be judged from the outside as one unit.

- In scope: Prompt-Driven, Process-Driven, Agent-Driven, and Autonomous Production systems ([D2](../decisions/0002-ai-based-systems-scope-only.md), [D3](../decisions/0003-whole-system-external-measurement.md)).
- [Constituents](#constituent) such as memory, harness, model, and tools are levers inside the score, not separate scored systems.
- **Not this:** pre-AI human coding; a single prompt; a model name; a partial slice chosen to hide weak integration. The exact boundary test remains open ([D8](../decisions/0008-system-scope-test-open.md)).

### e/e (effectiveness and efficiency)

**e/e** means **effectiveness and efficiency** together ([D12](../decisions/0012-terms-performance-compounding.md)).

- Effectiveness: outcomes meet the acceptance bar for the domain.
- Efficiency: those outcomes use less guidance, information, time, and other cost than a weaker setup would need.
- **Not this:** speed alone; a model benchmark; a cost cut that raises [defects](#defect).

### Performance

**Performance** means e/e **at a point in time** ([D12](../decisions/0012-terms-performance-compounding.md)).

- A [level](#level) claim is a performance claim against fixed bars ([D9](../decisions/0009-weights-and-levels.md)).
- **Not this:** a trend; a vendor roadmap; [compounding performance](#compounding-performance).

### Compounding performance

**Compounding performance** means e/e that **keeps rising**, measured from the outside as each new kind of demand costs less guidance, information, and time to absorb than the last ([D12](../decisions/0012-terms-performance-compounding.md)).

- Required from Prompt level 3, Process level 4, and Agent level 3 ([D13](../decisions/0013-compounding-performance-levels.md)).
- **APS:** four levels. Compounding required from **APS Level 2**, because compounding starts as soon as there is a component with a feedback loop that can be improved and added to ([D20](../decisions/0020-aps-compounding-and-operator-shift.md)). **System-owned compounding** is required at **APS Level 4** and must survive an operator swap (or the documented `solo_replay` substitute for **Self-reported** claims only; see [Operator-transfer test](#operator-transfer-test)).
- Still meaningful when steady-state guidance is near zero, because the measure is the cost of absorbing the **next** kind of demand ([`A_k`](#a_k-new-demand-absorption-cost)).
- **Not this:** a one-time jump after a model swap; the human getting better at prompting while the system stays the same ([D17](../decisions/0017-deferred-open-items.md), [D20](../decisions/0020-aps-compounding-and-operator-shift.md)).

### Defect

A **defect** is an outcome, run, or interaction that misses the acceptance bar for the work, including a [human touch](#human-touch) the claimed level does not allow ([D5](../decisions/0005-priority-defects-cost-speed.md), [D18](../decisions/0018-system-boundary-and-defects.md)).

- Defects are first in the improvement order: defects, then cost, then speed.
- Per-domain specialization uses the shared core in [Area 1](specs/01-system-boundary-and-defects.md) (sections 3 and 4). [D18](../decisions/0018-system-boundary-and-defects.md) settled the universal defect definition and per-domain template rules.
- Human-touch misses are attributed to Human Touch Rate (`HTR`) gates, not double-counted inside Defect Rate (`DR`) ([D19](../decisions/0019-operational-definitions-and-scoring.md)).
- **Not this:** a style preference that still meets the bar; a slower run that is otherwise acceptable (speed is third).

### Human touch

A **human touch** is a person starting, correcting, handing off, re-specifying, restarting, or otherwise intervening in a run. A **mandatory in-path approval or promotion gate** (blocks the run until a person acts) counts as a touch and hand-off.

- **Non-blocking post-outcome acceptance review** (pass/fail recorded after completion, path unchanged) is not a human touch ([Area 2](specs/02-operational-definitions-and-scoring.md) section 3.3).
- At low levels, some touches are how the system works.
- Lower levels set human touches as a **rate limit**. Zero touches apply only at the top level for that dimension ([D9](../decisions/0009-weights-and-levels.md)).
- **Agent Level 4** on stable work uses a tight allowance (`HTR_ss_max`). Every touch counts against that allowance. Touches above it are defects ([D5](../decisions/0005-priority-defects-cost-speed.md), [D19](../decisions/0019-operational-definitions-and-scoring.md)). Touches inside it stay inside the Level 4 spec.
- **Agent Level 5** is the zero-touch bar: `HTR_ss_max = 0`.
- **Not this:** a separate priority category beside defects, cost, and speed.

### Human Touch Rate (HTR)

**HTR** is the rate of [human touches](#human-touch) in a scoring window, expressed per 100 outcomes or runs as published for the type and level ([D19](../decisions/0019-operational-definitions-and-scoring.md)).

- **`HTR_ss`:** steady-state window.
- **`HTR_cd`:** changing-demand window.
- Each claimed level publishes allowances such as **`HTR_ss_max(L)`** and **`HTR_cd_max(L)`**.
- **Not this:** a subjective "how automated it feels" score; touches hidden from the scoring window.

### Guidance volume

**Guidance volume** is the amount of instruction, constraint, and re-specification a person must supply for the system to produce an acceptable outcome.

- It is an external quality metric ([Y](#y-quality-metric)) ([D6](../decisions/0006-lss-ys-and-ctps.md)). Detailed formulas belong with operational definitions ([D7](../decisions/0007-operational-definitions.md), [D19](../decisions/0019-operational-definitions-and-scoring.md)).
- Level signals use it as a count, a rate, or a trend, depending on type.
- **Not this:** model context-window size; hidden system prompt length unless that text is still supplied or maintained as guidance for this system.

### Steady state

**Steady state** is how the system behaves under normal, ongoing demand ([D4](../decisions/0004-three-level-dimensions.md)).

- Most level lines describe steady-state signals.
- **Not this:** a one-off demo; the first run after a rebuild.

### Changing demand

**Changing demand** is how the system absorbs a realistic change: volume shift, new task type, new capability, constraint, environment, goal, or interface ([D4](../decisions/0004-three-level-dimensions.md)).

- Higher levels take a smaller quality hit when demands change.
- **Not this:** only a traffic spike. The dimension is kept general on purpose.

### Production isolation

**Production isolation** is the ability to isolate, test, learn, and promote before production impact ([D4](../decisions/0004-three-level-dimensions.md)).

- Immature systems have only the live path. Higher levels mature change off that path, with less human scaffolding.
- **Not this:** a specific staging product; a required vendor pipeline. The principle is isolation before live impact.

### Assurance label

An **assurance label** tells a reader how a result was obtained. A label is **never a gate** ([D11](../decisions/0011-assurance-labels.md)).

The model uses **only** these three labels:

| Label | Meaning |
|-------|---------|
| **Self-reported** | Placement from what people can see and recall. [Quiz](quiz.md) results use this label. |
| **Harness-measured** | Ys and [CTPs](#ctp-critical-to-process) tracked with a measurement harness. |
| **Externally audited** | A party outside the shop checked the harness-measured result. |

- Anyone may publish a **Self-reported** result for their own improvement.
- Higher levels should recommend putting a harness in place ([D11](../decisions/0011-assurance-labels.md)).
- **Not this:** a certification required before using the model; a substitute for meeting the level bars; any fourth public label name.

### Re-baselining

**Re-baselining** is resetting the comparison window when the domain, constituents, or definition of success changes ([D17](../decisions/0017-deferred-open-items.md)).

- Scores treat performance as comparable inside a fixed boundary. After a boundary change, later guidance or defect trends may be environmental shift, not maturity.
- Re-baseline before claiming compounding across a model swap, tool swap, domain change, or rewritten acceptance bar.
- **Not this:** quietly dropping bad weeks; moving the bar so a level stays claimed.

### Operator-transfer test

The **operator-transfer test** checks whether [compounding performance](#compounding-performance) lives in the system rather than in one skilled operator ([D20](../decisions/0020-aps-compounding-and-operator-shift.md), [D21](../decisions/0021-adversarial-hardening-and-epochs.md)).

Public names (no alternate public aliases):

| Symbol | Name | Role |
|--------|------|------|
| `HCS` | Human-Craft Share | Share of apparent guidance gain that disappears when prompts and constituents are frozen |
| `OTR` | Operator-Transfer Ratio | Guidance cost when a second operator (or documented `solo_replay`) runs the frozen pack, vs the primary operator |
| Check C | External artifact persistence | Durable system artifacts survive replay without the original operator |

Provisional pass bars (labeled provisional with [D19](../decisions/0019-operational-definitions-and-scoring.md)): `OTR <= 1.25`, `HCS <= 0.30`, and defect rate on the transfer trial `<= D_primary + 0.05`.

- Operator-swap recording is **optional** ("record when available") at APS Levels **2** and **3**. It is **mandatory** at APS Level **4**.
- For **Self-reported** APS Level 4, a documented **7-day / artifact-only `solo_replay`** substitute is allowed when a second operator is unavailable ([D20](../decisions/0020-aps-compounding-and-operator-shift.md), [D23](../decisions/0023-adoption-prior-art-and-sop-boundary.md)).
- A real two-operator swap is **mandatory** for **Harness-measured** and **Externally audited** APS Level 4 claims ([D11](../decisions/0011-assurance-labels.md)).

**Not this:** `OSGR`, `QRR`, `GRR`, or `HCI` as public terms (retired aliases). **`A_k`** is **not** an operator-swap ratio; see below.

### A_k (new-demand absorption cost)

**`A_k`** is the dimensionless absorption-cost ratio for the **k-th new demand type** in a compounding series: each new kind of demand should cost less guidance, information, and time to absorb than the last ([D12](../decisions/0012-terms-performance-compounding.md), [D20](../decisions/0020-aps-compounding-and-operator-shift.md)).

- Use **`A_k`** only for new-demand absorption cost, not for operator-transfer ratios (`OTR`).
- **Not this:** a generic "automation score"; operator-swap guidance ratio (that is `OTR`).

## Supporting terms

### System type

One of **Prompt-Driven**, **Process-Driven**, **Agent-Driven**, or **APS** (Autonomous Production System). Scored on its own. Not a rung on a single ladder ([D14](../decisions/0014-system-types-not-ladder.md)).

### Level

A fixed bar on the same quality metrics, judged on [steady state](#steady-state), [changing demand](#changing-demand), and [production isolation](#production-isolation) ([D4](../decisions/0004-three-level-dimensions.md), [D9](../decisions/0009-weights-and-levels.md)).

Max published levels: Prompt 4, Process 5, Agent 5, APS 4.

### Result

[System type](#system-type) plus [level](#level), for example "Agent-Driven, level 2". One shop may have several results. No combined score across types ([D14](../decisions/0014-system-types-not-ladder.md)).

### Y (quality metric)

External measure of the whole system, such as defect rate or [guidance volume](#guidance-volume) ([D6](../decisions/0006-lss-ys-and-ctps.md)).

### CTP (critical-to-process)

Critical-to-process driver inside the system. Advisory. Y = f(X). Not a substitute for meeting level gates ([D6](../decisions/0006-lss-ys-and-ctps.md)).

### Constituent

Lever inside a system (memory, harness, model, tools). Not a peer scored [system type](#system-type) ([D3](../decisions/0003-whole-system-external-measurement.md)).

### APS

**Autonomous Production System:** the [system type](#system-type) made of other types working together, measured as its own whole ([D14](../decisions/0014-system-types-not-ladder.md)). Four levels in this model. Compounding from Level 2; system-owned compounding at Level 4 ([D20](../decisions/0020-aps-compounding-and-operator-shift.md)).

### Weight

Shop-chosen ranker for which improvement to do first inside a level. Cannot waive a [defect](#defect) that disqualifies the level ([D9](../decisions/0009-weights-and-levels.md)).

### Gate

The first unmet condition for the next level. The [quiz](quiz.md) and README "how to get started" both use this idea ([D10](../decisions/0010-quick-start-quiz.md)).

### solo_replay

Documented **7-day / artifact-only** replay by the same or a substitute operator using only frozen system artifacts, allowed as a substitute for the two-operator path when claiming **Self-reported** APS Level 4 only ([D20](../decisions/0020-aps-compounding-and-operator-shift.md), [D23](../decisions/0023-adoption-prior-art-and-sop-boundary.md)).

## Terms page rules

- One canonical definition per term. README and level pages quote or link; they do not invent a second meaning.
- First mention on any page links here ([D12](../decisions/0012-terms-performance-compounding.md)).
- If a later decision changes a definition, update this page in the same change.

## Related pages

- [Quick-Start Quiz](quiz.md)
- [Adoption boundary](adoption-boundary.md)
- [Prior-art comparison](prior-art/README.md)