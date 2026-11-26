# D5: Priority: defects, then cost, then speed

| | |
|---|---|
| **Status** | decided |
| **Date** | 2026-11-22 |

## Decision

Priority order for improvement is:

1. **Defects** first.
2. **Cost** second (non-price cost units before price).
3. **Speed** third.

Speed does not move a level until defects and cost are acceptable for that level. Human interaction is not its own priority category: it counts as a **defect** against the level the system is aiming for.

## Why

Founding framework order was defects first, then cost (non-price units before price), then speed. Speed is recorded but does not move level until defects and cost are acceptable for that level.

Richard rejected human interaction as its own priority rung. It belongs in the quality score as a **defect against the level you are aiming for**: at Prompt-Driven, human correction is how the system works; at Agent level 4 on stable work, a human touch is a miss against that level's spec. Each level is tighter spec limits on the same quality metrics, not a separate metric category ([D9](0009-weights-and-levels.md)).