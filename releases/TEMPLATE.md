# Release v________

| Field | Value |
|-------|--------|
| Version | |
| Status | planning / in progress / released |
| Planning started | YYYY-MM-DD |
| Release branch cut | YYYY-MM-DD |
| Released | YYYY-MM-DD |

## Summary of changes

One line per change: topic, branch name, PR link.

- C1 `v____.__.__/________`: ________ ([PR #___](________))
- C2 `v____.__.__/________`: ________ ([PR #___](________))

## Why this release

Short paragraph.

## Checklist

Release-level and per-change steps use GitHub task lists. Update this file in the **same PR as each change**. Steps executed only on `main` after the release branch is complete are recorded under **Done on main** (not as checkboxes that must ride in a PR), so the doc stays truthful when merge and tag happen on `main`.

### Release

- [ ] Decide scope and copy this template to `releases/vX.Y.Z.md`
- [ ] Cut `release/vX.Y.Z` from `main` and push
- [ ] All changes merged back into `release/vX.Y.Z`

### Change C1: ________ (`v____.__.__/________`)

- [ ] Cut branch `v____.__.__/________` from `release/v____.__.__`
- [ ] Make the change (bump `VERSION` here if this is the first change of the release)
- [ ] Open PR into `release/v____.__.__` and link it above
- [ ] Merge PR with merge commit (`gh pr merge <PR> --merge`)
- [ ] Update this doc (checkboxes and `Next`)

### Change C2: ________ (`v____.__.__/________`)

- [ ] Cut branch `v____.__.__/________` from `release/v____.__.__`
- [ ] Make the change
- [ ] Open PR into `release/v____.__.__` and link it above
- [ ] Merge PR with merge commit (`gh pr merge <PR> --merge`)
- [ ] Update this doc (checkboxes and `Next`)

(Add one "### Change Cn" block per planned change, each with the same five indented checklist lines.)

### After all changes (on `main`)

- [ ] Confirm `VERSION` equals `X.Y.Z` (no `v` prefix) on `main`
- [ ] These two steps are logged in **Done on main** when complete: merge `release/vX.Y.Z` to `main`, tag `vX.Y.Z`

## Done on main

Record merge and tag with SHAs after they happen on `main` (not via release-branch PRs).

| Step | Date | Ref |
|------|------|-----|
| Merge `release/v____.__.__` → `main` | | commit: |
| Tag `v____.__.__` on `main` | | tag at commit: |

## Next

State the single very next action (example: merge C1, then start C2).