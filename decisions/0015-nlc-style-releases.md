# D15: NLC-style release flow

| | |
|---|---|
| **Status** | decided |
| **Date** | 2026-11-22 |

## Decision

Releases follow the simple **NLC-style flow** with **no signing**, documented in [`docs/release-process.md`](../docs/release-process.md).

## Why

Richard asked for releases documented down to small checklist steps, with each release doc acting as history and live state. The pattern matches a simple branch flow (release branch, one change per branch, merge to release, then to main and tag) inspired by another project's issue discussion, but **without** commit signing, fitness rulesets, or promote pipelines. The repo should be self-describing so a long break still yields exact next steps from files alone ([D16](0016-repo-carries-all-context.md)).