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

A change's own PR never ticks its **Merge PR** box. The **next** change's PR ticks the previous change's **Merge PR** box in its first commit (with merge commit SHA). After the **last** change merges, a **release branch close-out** commit pushed directly to `release/vX.Y.Z` ticks the last **Merge PR** box, **All changes merged back**, and **Release branch close-out**, and sets `Next` to merge release to main.

### Release

- [ ] Decide scope and copy this template to `releases/vX.Y.Z.md`
- [ ] Cut `release/vX.Y.Z` from `main` and push
- [ ] All changes merged back into `release/vX.Y.Z`
- [ ] Release branch close-out after last change (direct push to `release/vX.Y.Z`; tick last merge box and items above)

### Change C1: ________ (`v____.__.__/________`)

- [ ] Cut branch `v____.__.__/________` from `release/v____.__.__`
- [ ] Make the change (bump `VERSION` here if this is the first change of the release)
- [ ] Open PR into `release/v____.__.__` and link it above
- [ ] Merge PR with merge commit (`gh pr merge <PR> --merge`) (ticked by C2's first commit, or by release close-out if C1 is last)
- [ ] Update this doc (checkboxes and `Next`; never this change's Merge PR box in this PR)

### Change C2: ________ (`v____.__.__/________`)

- [ ] Cut branch `v____.__.__/________` from `release/v____.__.__` (first commit ticks C1 Merge PR with SHA)
- [ ] Make the change
- [ ] Open PR into `release/v____.__.__` and link it above
- [ ] Merge PR with merge commit (`gh pr merge <PR> --merge`) (ticked by next change's first commit, or release close-out if C2 is last)
- [ ] Update this doc (checkboxes and `Next`; never this change's Merge PR box in this PR)

(Add one "### Change Cn" block per planned change, each with the same five checklist lines.)

### After all changes (on `main`)

These steps are not checklist boxes in a PR. When they are done, record them in **Done on main** and the header via the **main close-out** commit on `main` after the tag (see [release process](../docs/release-process.md) section 5).

1. Confirm `VERSION` equals `X.Y.Z` (no `v` prefix) on `main`.
2. Merge `release/vX.Y.Z` to `main` (PR, merge commit).
3. Tag `vX.Y.Z` on `main`.
4. Main close-out commit on `main`: fill **Done on main**, set status `released`, set `Next`.

## Done on main

Filled by the main close-out commit after the tag (not via the release-branch merge PR). The tagged commit may still show `in progress`; the file on the tip of `main` after close-out is authoritative.

| Step | Date | Ref |
|------|------|-----|
| Merge `release/v____.__.__` → `main` | | commit: |
| Tag `v____.__.__` on `main` | | tag at commit: |

## Next

State the single very next action (example: merge C1, then start C2).