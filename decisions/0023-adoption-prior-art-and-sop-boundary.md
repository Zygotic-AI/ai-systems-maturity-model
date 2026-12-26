# D23: Quick-start quiz rules, prior-art first cut, and SOP boundary

| | |
|---|---|
| **Status** | decided |
| **Date** | 2026-12-26 |

## Decision

**Quick-start quiz (completes [D10](0010-quick-start-quiz.md)):** Ship an **observation-only** placement in about **five minutes**. Return **type**, **current level** (always **Self-reported**), **first missed gate**, and **top recommended next move**. Measuring that level's Ys later confirms the placement ([D10](0010-quick-start-quiz.md), [D11](0011-assurance-labels.md)).

- Keep the user's **R1** type pick with a non-blocking **Routing note** if **R2/R3** point elsewhere; types are scored separately ([D14](0014-system-types-not-ladder.md)).
- No self-ratings, harness, or dashboard questions ([D10](0010-quick-start-quiz.md)).
- **APS** has **4 levels** in the quiz; compounding from **APS Level 2**; system-owned compounding at **APS Level 4** ([D20](0020-aps-compounding-and-operator-shift.md)).
- Keep observable **X7** (cheapening a recurring exception class) as the **APS Level 2** quiz bar. No written-artifact audit in the quiz for Level 2 compounding.
- **Solo `solo_replay` substitute** for **Self-reported APS Level 4** follows [D20](0020-aps-compounding-and-operator-shift.md) (7-day / artifact-only when a second operator is unavailable).

**Prior-art first cut (resolves [D17](0017-deferred-open-items.md) item 4):** Publish all **five** frameworks in the first cut:

1. CMMI
2. DORA / DevOps maturity
3. MLOps maturity models
4. Gartner / enterprise AI maturity models
5. NIST AI RMF

Deliver a **front-page capability table** plus **one standalone comparison page per framework**. Compare capabilities without ranking unlike frameworks as one ladder ([D16](0016-repo-carries-all-context.md)).

**Architecture principles vs internal SOP:** Publish the **public-vs-SOP boundary rule** and the **three-question boundary test** only ([D16](0016-repo-carries-all-context.md)). **Zero** SOP-shaped examples and **zero** sample SOP packs in the public repo. Principles stay tool-neutral and outcome-checkable; SOP stays in the adopting organization.

Straw man quiz flow, prior-art blueprint, and boundary tests: [Area 6 straw man](../docs/strawmen/06-adoption-and-positioning.md).

Related: [D2](0002-ai-based-systems-scope-only.md), [D3](0003-whole-system-external-measurement.md), [D10](0010-quick-start-quiz.md), [D11](0011-assurance-labels.md), [D12](0012-terms-performance-compounding.md), [D14](0014-system-types-not-ladder.md), [D16](0016-repo-carries-all-context.md), [D17](0017-deferred-open-items.md), [D20](0020-aps-compounding-and-operator-shift.md).

## Why

[D10](0010-quick-start-quiz.md) set direction without executable rules. Observable buckets lower the start bar while still anchoring on gates and external Ys before a harness ([D3](0003-whole-system-external-measurement.md), [D5](0005-priority-defects-cost-speed.md)). Honoring **R1** respects "one type to learn first" without hiding disagreement from later routing questions.

X7 at APS Level 2 matches the compounding-start principle without turning a five-minute quiz into an artifact audit ([D20](0020-aps-compounding-and-operator-shift.md)).

[D17](0017-deferred-open-items.md) item 4 asked for prior-art structure. Five frameworks cover org process, delivery, ML platform, enterprise AI, and risk without implying equivalence or a combined score ([D16](0016-repo-carries-all-context.md)).

[D16](0016-repo-carries-all-context.md) already excludes private shop material. Publishing only the boundary rule and three tests keeps adopters from mistaking this repo for their runbooks. Fake SOP samples would blur the line the model needs to hold.