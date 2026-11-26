# D16: Repository carries all context

| | |
|---|---|
| **Status** | decided |
| **Date** | 2026-11-22 |

## Decision

The repository carries **all context** needed to resume work in public:

- Every decision with its **why**
- **State documents** (releases, process docs, README, [why-the-model](../docs/why-the-model.md)) so anyone can pick up from the files alone

Raw working conversations that informed decisions are **not** stored in this repo. They are kept outside this public repository. Decision records and linked docs state the reasoning in plain language instead of pointing at private paths.

Richard plans to make the repo **public** once foundations are stable (v0.1.0 tagged; v0.1.1 removes private paths).

## Why

Agents and humans lose session memory. The repo must be the durable source of truth for the **public** model. Publishing decisions and their why builds trust; moving verbatim private chats out keeps the public tree free of access-controlled material while preserving traceability through decision text.