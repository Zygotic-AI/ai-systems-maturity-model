# ai-systems-maturity-model
AI Systems Maturity Model: external, defects-first measurement of AI-based systems from Prompt-Driven to Autonomous Production Systems.

## Repository layout

- `docs/` - process and reference documentation; see [release process](docs/release-process.md).
- `decisions/` - one record per decision (public plain text); see [decisions index](decisions/README.md).
- `releases/` - one markdown file per release (state and history). To see current state, open the newest file in `releases/`.
- `source/` - private conversations, encrypted with git-crypt; only collaborators with an enrolled key can read it; agents without a key must never edit it.
- `VERSION` - current semver for the project (no `v` prefix); kept in sync with the latest release tag on `main`.