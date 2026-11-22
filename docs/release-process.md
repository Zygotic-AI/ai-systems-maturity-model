# Release process

This repository tracks work in files so the repo alone shows exact state, what was done, and what is next. The release document has two purposes: (a) a historical record of how the project developed, and (b) a state document. Richard Pickett and agents may take a long break and lose session memory; on return, reading the release doc alone must tell them exactly what was being done, what is finished, and what is next.

Explicitly **not** part of this process: commit or tag signing, required CI checks, staging or production promotion, and artifact builds.

## Version file

- Keep a single file at repo root named `VERSION` containing only the semver (example: `0.1.0`), no `v` prefix.
- **Rule:** bump `VERSION` to the release version in the **first change** of that release (typically alongside release scaffolding). Do not bump `VERSION` again later in the same release unless the target version changes.

## Overview

1. Decide scope and create the release document from the template.
2. Cut `release/vX.Y.Z` from `main`.
3. For each change: cut `vX.Y.Z/<topic>` from the current release branch, implement, open a PR into the release branch, merge with a merge commit, update the release doc in that PR.
4. When all changes are in: merge `release/vX.Y.Z` into `main` (PR, merge commit).
5. Confirm `VERSION` matches the tag without `v`, cut semver tag `vX.Y.Z` on `main`.
6. Close out the release document (status, dates, done-on-main log).

Tags are only `v<major>.<minor>.<patch>`. No other tag kinds.

## Step-by-step

### 1. Decide release scope

1. List the changes that belong in version `X.Y.Z` (one topic per change, one PR per change).
2. Copy `releases/TEMPLATE.md` to `releases/vX.Y.Z.md`.
3. Fill version, status `planning`, planned dates, summary lines (topic, branch name, PR link placeholder), and "why this release".
4. Build the nested checklist: one indented block per change, then release-level steps (merge to main, confirm `VERSION`, tag).
5. Set `Next` to the first actionable step (usually cut the release branch or start C1).

### 2. Cut the release branch

1. Ensure `main` is the integration branch you want.
2. Fetch and cut the release branch from `main`:

```bash
git fetch origin
git checkout main
git pull origin main
git checkout -b release/vX.Y.Z
git push -u origin release/vX.Y.Z
```

3. In `releases/vX.Y.Z.md`, set status to `in progress`, record the release branch cut date, and tick the release-level "cut release branch" checklist item when done.

### 3. Per-change loop (repeat for each change)

Work **one change at a time**. Always cut the next change branch from the **current** `release/vX.Y.Z` after the previous change is merged.

**Who updates the checklist:** the same PR that lands the change must update `releases/vX.Y.Z.md` (tick steps that are true when the PR is opened; tick merge-back after merge). Steps that happen only on `main` after the release branch is finished are recorded in the release doc at the end (see step 5), not as PR-riding checkboxes.

For change number N with topic `<topic>`:

1. **Cut change branch from release branch**

```bash
git fetch origin
git checkout release/vX.Y.Z
git pull origin release/vX.Y.Z
git checkout -b vX.Y.Z/<topic>
```

Tick: cut branch (in the release doc, in this change's block).

2. **Make the change** on `vX.Y.Z/<topic>` (include `VERSION` bump only if this is the first change of the release and it was not done yet).

Tick: make the change.

3. **Open PR into the release branch** (not into `main`):

```bash
git push -u origin vX.Y.Z/<topic>
# Open PR: base release/vX.Y.Z, compare vX.Y.Z/<topic>
```

Update `releases/vX.Y.Z.md` in this branch: set the PR link placeholder for this change, tick open PR, leave merge-back unchecked until merged.

4. **Merge with a merge commit** (never squash):

```bash
gh pr merge <PR_NUMBER> --merge
```

5. **Refresh local release branch and tick merge-back** in `releases/vX.Y.Z.md` on a follow-up commit if needed, or ensure the merged PR already ticked it.

```bash
git fetch origin
git checkout release/vX.Y.Z
git pull origin release/vX.Y.Z
```

6. Set `Next` in the release doc to the following change or to "merge release to main" when all changes are merged.

### 4. Merge release branch into main

When every change checklist is complete on `release/vX.Y.Z`:

1. Open a PR: base `main`, compare `release/vX.Y.Z`.
2. Merge with a merge commit (not squash).
3. Record in `releases/vX.Y.Z.md` under **Done on main** the merge commit SHA and date (see template note).

### 5. Confirm VERSION and tag on main

1. Checkout `main` and pull.
2. Confirm `VERSION` file contents equal `X.Y.Z` (tag is `vX.Y.Z` without the `v` in the file).
3. Create and push the tag:

```bash
git checkout main
git pull origin main
grep -qxF 'X.Y.Z' VERSION   # must succeed
git tag vX.Y.Z
git push origin vX.Y.Z
```

4. Record tag name and commit SHA in **Done on main** in `releases/vX.Y.Z.md`.
5. Set status to `released`, set release date, set `Next` to the next product task or "plan next release".

### 6. Resume after a long break

1. Open the newest file under `releases/` (highest version or most recently edited).
2. Read `Next`.
3. Find the **first unchecked** `- [ ]` box in the checklist and do that step.
4. If all change boxes are checked but **Done on main** is empty, continue at step 4 (merge to main) in this document.

## Quick reference

| Item | Value |
|------|--------|
| Release branch | `release/vX.Y.Z` |
| Change branch | `vX.Y.Z/<topic>` |
| PR target for changes | `release/vX.Y.Z` |
| Merge method | merge commit (`gh pr merge <PR> --merge`) |
| Tag format | `vX.Y.Z` on `main` only |
| State file | `releases/vX.Y.Z.md` |
| Version file | `VERSION` at repo root |