# D16: Repository carries all context

| | |
|---|---|
| **Status** | decided |
| **Date** | 2026-11-22 |

## Decision

The repository carries **all context** needed to resume work:

- Every decision with its **why**
- **State documents** (releases, process docs) so anyone can pick up from the files alone

**Public vs private**

- **Decisions** are public plain text under `decisions/`.
- **Conversations** are private, kept verbatim under `source/`, encrypted with git-crypt (Richard's two GPG keys and the crew bot key).

Richard plans to make the repo **public** once v0.1.0 is cut.

## Why

Agents and humans lose session memory. The repo must be the durable source of truth. Public decisions build trust; private transcripts protect raw discussion while preserving auditability for key holders.

## Source

Founding conversation (`source/2026-11-21-founding-conversation-richard-grok.md`) and 2026-11-22 Richard and Atlas chat (`source/`).