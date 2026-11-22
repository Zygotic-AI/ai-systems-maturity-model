# Release process

This repository tracks work in files so the repo alone shows exact state, what was done, and what is next. The release document has two purposes: (a) a historical record of how the project developed, and (b) a state document. Richard Pickett and agents may take a long break and lose session memory; on return, reading the release doc alone must tell them exactly what was being done, what is finished, and what is next.

Explicitly **not** part of this process: commit or tag signing, required CI checks, staging or production promotion, and artifact builds.

## Version file

- Keep a single file at repo root named `VERSION` containing only the semver (example: `0.1.0`), no `v` prefix.
- **Rule:** bump `VERSION` to the release version in the **first change** of that release (typically alongside release scaffolding). Do not bump `VERSION` again later in the same release unless the target version changes.

## Overview

1. Decide scope and create the release document from the template.
2. Cut `release/vX.Y.Z` from `main`.
3. For each change: cut `vX.Y.Z/<topic>` from the current release branch, implement, open a PR into the release branch, merge with a merge commit. A change's own PR never ticks its **Merge PR** box; the **next** change's PR ticks the **previous** change's merge box in its first commit (with the merge commit SHA).
4. After the **last** change merges: push a **release branch close-out** commit directly to `release/vX.Y.Z` (tick last merge box, tick **All changes merged back**, set `Next` to merge release to main).
5. Merge `release/vX.Y.Z` into `main` (PR, merge commit), confirm `VERSION`, tag `vX.Y.Z` on `main`.
6. Push a **main close-out** doc-only commit on `main` after the tag (fill **Done on main**, set status `released`, set `Next`). The tagged commit may still show status `in progress`; that is expected. The file on `main` is the truth.

Tags are only `v<major>.<minor>.<patch>`. No other tag kinds.

## Step-by-step

### 1. Decide release scope

1. List the changes that belong in version `X.Y.Z` (one topic per change, one PR per change).
2. Copy `releases/TEMPLATE.md` to `releases/vX.Y.Z.md`.
3. Fill version, status `planning`, planned dates, summary lines (topic, branch name, PR link placeholder), and "why this release".
4. Build the nested checklist: one indented block per change, release-level steps (including release branch close-out), then the on-`main` steps listed under **After all changes** (not PR checkboxes).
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

**Who updates the checklist:**

- The **same PR as the change** ticks: cut branch, make the change, open PR, and **Update this doc** for those steps and for `Next` when accurate. It must **leave that change's Merge PR box unchecked** (the merge has not happened yet when the PR is open; after merge, that PR is closed and cannot tick it).
- The **next change's PR** (first commit) ticks the **previous** change's **Merge PR** box and records the merge commit SHA in the release doc. That is truthful because the previous PR is already merged.
- Steps on `main` after the release branch is finished are **not** PR checkboxes; they are recorded in **Done on main** by the main close-out commit (see section 5).

For change number N with topic `<topic>`:

1. **Cut change branch from release branch**

```bash
git fetch origin
git checkout release/vX.Y.Z
git pull origin release/vX.Y.Z
git checkout -b vX.Y.Z/<topic>
```

If N > 1: in this branch's **first commit**, tick the **Merge PR** box for change N-1 and note the merge commit SHA.

2. **Make the change** on `vX.Y.Z/<topic>` (include `VERSION` bump only if this is the first change of the release and it was not done yet).

Tick: make the change (in this change's PR).

3. **Open PR into the release branch** (not into `main`):

```bash
git push -u origin vX.Y.Z/<topic>
# Open PR: base release/vX.Y.Z, compare vX.Y.Z/<topic>
```

Update `releases/vX.Y.Z.md` in this PR: set the PR link for this change, tick open PR, tick cut branch / make change / update doc as applicable. **Do not tick this change's Merge PR box.**

4. **Merge with a merge commit** (never squash):

```bash
gh pr merge <PR_NUMBER> --merge
```

5. **Refresh local release branch** before starting the next change (or release close-out):

```bash
git fetch origin
git checkout release/vX.Y.Z
git pull origin release/vX.Y.Z
```

6. Set `Next` in the release doc (in the change PR when still accurate) to start the next change, or to release branch close-out when this was the last change.

### 3b. Release branch close-out (after the last change is merged)

When the last change's PR is merged and its own checklist lines except **Merge PR** are done:

1. Checkout `release/vX.Y.Z` and pull.
2. Edit `releases/vX.Y.Z.md`:
   - Tick the **last** change's **Merge PR** box (with merge commit SHA).
   - Tick **All changes merged back into `release/vX.Y.Z`**.
   - Tick **Release branch close-out** (this step).
   - Set `Next` to merge `release/vX.Y.Z` to `main`.
3. Commit and push **directly** to `release/vX.Y.Z` (not via a change PR):

```bash
git checkout release/vX.Y.Z
git pull origin release/vX.Y.Z
# edit releases/vX.Y.Z.md
git add releases/vX.Y.Z.md
git commit -m "Release vX.Y.Z: close out release branch checklist"
git push origin release/vX.Y.Z
```

### 4. Merge release branch into main

When release branch close-out is complete on `release/vX.Y.Z`:

1. Open a PR: base `main`, compare `release/vX.Y.Z`.
2. Merge with a merge commit (not squash).
3. Do **not** fill **Done on main** in this PR; that happens in the main close-out commit after the tag.

### 5. Confirm VERSION, tag on main, and main close-out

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

4. **Main close-out commit (after the tag):** push a doc-only commit directly to `main` that:
   - Fills the **Done on main** table (merge commit SHA, tag name, dates).
   - Sets **Status** to `released` and the **Released** date in the header table.
   - Sets **Next** to the next product task or "plan next release".

```bash
git checkout main
git pull origin main
# edit releases/vX.Y.Z.md
git add releases/vX.Y.Z.md
git commit -m "Release vX.Y.Z: close out release doc on main"
git push origin main
```

5. **Tagged tree vs `main`:** the commit that carries tag `vX.Y.Z` may still show status `in progress` and an empty **Done on main** table. That is expected. Readers who need final release state use the release doc on the tip of `main` after the close-out commit, not the tag snapshot alone.

### 6. Resume after a long break

1. Open the newest file under `releases/` (highest version or most recently edited).
2. Read `Next`.
3. Find the **first unchecked** `- [ ]` box in the checklist and do that step.
4. If every change **Merge PR** box is unchecked for the highest-numbered started change, either merge that change's open PR or continue the in-flight change PR.
5. If all per-change boxes and **All changes merged back** are checked but **Release branch close-out** is not, do section 3b.
6. If release branch close-out is done but **Done on main** is still empty, continue at section 4 (merge to `main`), then section 5.
7. If merge and tag `vX.Y.Z` already exist on `main` but **Done on main** is empty or status is still `in progress`, do section 5 step 4 only (main close-out commit).

## Quick reference

| Item | Value |
|------|--------|
| Release branch | `release/vX.Y.Z` |
| Change branch | `vX.Y.Z/<topic>` |
| PR target for changes | `release/vX.Y.Z` |
| Merge method | merge commit (`gh pr merge <PR> --merge`) |
| Merge PR box ticked by | Next change's first commit, or release close-out for last change |
| Release close-out | Direct push to `release/vX.Y.Z` after last change merges |
| Main close-out | Direct push to `main` after tag `vX.Y.Z` |
| Tag format | `vX.Y.Z` on `main` only |
| State file | `releases/vX.Y.Z.md` |
| Version file | `VERSION` at repo root |