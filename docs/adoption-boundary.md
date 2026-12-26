# Architecture principles vs internal SOP

This page defines what belongs in the public [AI Systems Maturity Model](https://github.com/Zygotic-AI/ai-systems-maturity-model) repository and what stays in the adopting organization. See [D16](../decisions/0016-repo-carries-all-context.md) and [D23](../decisions/0023-adoption-prior-art-and-sop-boundary.md).

## The split

| Layer | Lives | Audience | Changes when |
|-------|-------|----------|--------------|
| **Architecture principles** | This public repo | Any team adopting the model | A decision record changes the model |
| **Internal SOP** | Outside this repo, in the adopting organization | That organization's people and agents | That organization changes tools, roles, or runbooks |

The public model says **how humans and agents work together** in implementation-agnostic terms. An SOP says **how this shop does that on Tuesday**, with named tools, queues, prompts, and owners.

This repository carries the public model, not a shop's operating procedures ([D16](../decisions/0016-repo-carries-all-context.md)).

## What belongs in this repo

Publish here:

- [System types](../decisions/0014-system-types-not-ladder.md), levels, gates, and the three dimensions ([steady state](terms.md#steady-state), [changing demand](terms.md#changing-demand), [production isolation](terms.md#production-isolation)) ([D3](../decisions/0003-whole-system-external-measurement.md), [D4](../decisions/0004-three-level-dimensions.md)).
- Measurement stance: whole system, outside [Ys](terms.md#y-quality-metric), [defects](terms.md#defect) then cost then speed ([D3](../decisions/0003-whole-system-external-measurement.md), [D5](../decisions/0005-priority-defects-cost-speed.md), [D6](../decisions/0006-lss-ys-and-ctps.md)).
- Human-agent rules any shop can apply:
  - Who initiates work at each type and level.
  - When a [human touch](terms.md#human-touch) is expected, and when it is a defect against the claimed level.
  - That change is isolated, tested, and promoted before live impact, with less human scaffolding at higher levels.
  - That [compounding performance](terms.md#compounding-performance) must show up in the system, not only in the operator's prompt craft ([D20](../decisions/0020-aps-compounding-and-operator-shift.md)).
  - That exception definitions stay written and stable, especially in APS ([D20](../decisions/0020-aps-compounding-and-operator-shift.md)).
- [Terms](terms.md), [quick-start quiz](quiz.md), [assurance labels](terms.md#assurance-label), and [prior-art comparison](prior-art/README.md).
- Advisory [CTP](terms.md#ctp-critical-to-process) examples clearly marked as examples, not required products ([D6](../decisions/0006-lss-ys-and-ctps.md)).

Principle form: observable, tool-neutral, testable from outside.

Example principle: At Agent-Driven Level 4 on stable work, every human touch counts against the tight rate limit `HTR_ss_max`. Touches above that allowance fail the level. Zero-touch (`HTR_ss_max = 0`) is reserved for Agent Level 5 ([D9](../decisions/0009-weights-and-levels.md)).

## What stays outside this repo

Leave out of this repository:

- Named products, model IDs, prompt libraries, and ticket queues.
- Role rosters, on-call rotations, approval chains, and chat channels.
- Step-by-step runbooks ("open tool X, paste template Y, file ticket Z").
- Org-specific acceptance bars that have not been generalized.
- Screenshots, credentials, customer data, and private transcripts.

SOP form: imperative, local, tool-bound.

Per [D23](../decisions/0023-adoption-prior-art-and-sop-boundary.md), this public repo includes **zero** SOP-shaped examples and **zero** sample SOP packs. The boundary rule and tests below are the full public guidance on SOP.

## Five-step adoption path

1. Read the principles and [terms](terms.md) in this repo.
2. Run the [quiz](quiz.md) on one [system type](terms.md#system-type). Record a **Self-reported** result ([D11](../decisions/0011-assurance-labels.md)).
3. Write or update **their** SOP so daily work can meet the next [gate](terms.md#gate).
4. Optionally add a harness and re-score with a **Harness-measured** label.
5. Keep the SOP in the shop's own store. If a lesson is general, propose a principle or decision change here. Do not paste the SOP into this repo.

## Three-question boundary test

A sentence belongs in this repo only if **all** of these are true:

1. A different organization could apply it without renaming tools.
2. It can be checked from outcomes or observed practice, not from access to a private wiki.
3. It does not depend on unpublished conversation ([D16](../decisions/0016-repo-carries-all-context.md)).

If any test fails, the sentence is SOP or private context. Keep it out.