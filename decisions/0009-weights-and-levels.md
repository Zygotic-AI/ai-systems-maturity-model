# D9: Weights and levels

| | |
|---|---|
| **Status** | decided |
| **Date** | 2026-11-22 |

## Decision

**Levels and defect limits**

A level's defect limits are **fixed and the same for everyone**. That keeps levels standard and comparable.

**Weights**

Users may adjust weights freely, but weights only **rank which improvements to make within a level**. A metric weighted 0 can still be a defect that disqualifies a level. Example: human interaction weighted 0 still disqualifies a level that allows no human touches.

Lower levels set human touches as a **rate limit** (for example touches per 100 tasks). Zero touches apply only at the top level for that dimension.

**House of Quality style ranking**

Improvements are ranked with a House of Quality style matrix: weighted quality metrics as rows, common improvements or CTPs as columns.

## Why

Fixed level bars keep the model comparable across shops. Free weights let each shop set its own improvement priorities without rewriting what "level 3" means.

Richard agreed with this split. Weights answer "what should I improve first inside this level?" Levels answer "what bar am I claiming?" A compensatory weighted score alone would let great speed average away defects, which the model rejects.