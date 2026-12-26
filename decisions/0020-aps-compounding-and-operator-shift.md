# D20: APS levels, compounding start, and canonical operator-transfer test

| | |
|---|---|
| **Status** | decided |
| **Date** | 2026-12-26 |

## Decision

**APS structure and compounding start:** APS stays at **4 levels**. Compounding begins as soon as a component has a feedback loop and can be added to: compounding is **required starting at APS Level 2**, and **system-owned compounding** is **required at APS Level 4** ([D12](0012-terms-performance-compounding.md), [D13](0013-compounding-performance-levels.md)). APS Levels 2 and 3 may show human-assisted compounding. This record supersedes open APS placement text in [D13](0013-compounding-performance-levels.md) for APS only; Prompt, Process, and Agent cuts in [D13](0013-compounding-performance-levels.md) stay as decided.

**Single canonical operator-transfer vocabulary:** Standardize on one operator-transfer test and public names across the model:

| Symbol | Name | Role |
|--------|------|------|
| `HCS` | Human-Craft Share | Share of apparent guidance gain that disappears when prompts and constituents are frozen |
| `OTR` | Operator-Transfer Ratio | Guidance cost when a second operator (or documented solo replay) runs the frozen pack, vs the primary operator |
| Check C | External artifact persistence | Durable system artifacts survive replay without the original operator |

**Provisional pass bars (labeled provisional with [D19](0019-operational-definitions-and-scoring.md) bars):** `OTR <= 1.25`, `HCS <= 0.30`, and defect rate on the transfer trial `<= D_primary + 0.05`.

Drop duplicate public aliases **`OSGR`**, **`QRR`**, **`GRR`**, and **`HCI`**. Reserve **`A_k`** solely for **new-demand absorption cost** (dimensionless ratio sum on successive new demand types). Do not use **`A_k`** for operator-swap ratios ([D7](0007-operational-definitions.md)).

**Operator-swap recording cadence and solo substitute:** Operator-swap recording is **optional** ("record when available") at APS Levels **2** and **3**. It is **mandatory** at APS Level **4**. For **Self-reported** APS Level 4, allow a documented **7-day / artifact-only `solo_replay`** substitute when a second operator is unavailable. A real two-operator swap is mandatory for **Harness-measured** and **Externally audited** APS Level 4 claims ([D11](0011-assurance-labels.md)).

**Exception and quality checks:** From APS Level **3** upward, require a **written true-exception list** and an **independent quality check** before compounding or unattended-production trends can support a higher level ([D17](0017-deferred-open-items.md)).

**Compounding locus:** As levels rise, what compounds must shift from the human operator to the system. APS Level 4 is valid only when level Ys still hold after the skilled human is removed from the compounding path ([D13](0013-compounding-performance-levels.md)).

Straw man tables and examples: [Area 3 straw man](../docs/strawmen/03-aps-compounding-and-fifth-level.md).

Related: [D12](0012-terms-performance-compounding.md), [D13](0013-compounding-performance-levels.md), [D14](0014-system-types-not-ladder.md), [D17](0017-deferred-open-items.md), [D21](0021-adversarial-hardening-and-epochs.md).

## Why

Richard's 2026-12-25 lock keeps four APS levels while naming where compounding starts: defined exception routing at Level 2 is the first improvable, addable feedback loop. Level 4 must prove the system owns cheapening, not the operator ([D12](0012-terms-performance-compounding.md)).

Duplicate ratio names (`OSGR` vs `OTR`, `HCI` vs `HCS`) split one human-learning confound across documents ([D17](0017-deferred-open-items.md)). One vocabulary keeps hardening and APS scoring aligned. **`A_k`** stays the absorption-cost series for new demand types only, so compounding trend and swap tests do not share a symbol.

Optional swap recording at Levels 2-3 matches human-assisted compounding. Mandatory swap at Level 4 plus assurance-specific paths balances solo experts and comparability ([D11](0011-assurance-labels.md)).

Written exceptions and independent quality checks guard silent misalignment: falling human-action rate is not enough if "true exception" drifts ([D17](0017-deferred-open-items.md)).