# Machine-wide repository sync

**Status:** decided · 2026-12-02 · opack clone only (not copied by `install.sh`)  
**Job:** synchronize this machine’s clones. Pull, commit, and push only inside the mode that was asked.  
**NOT:** `machine switch` (active-set leave/arrive — `OPACK_OPERATOR_CONTEXT.md`) · a portable Layer A rule · automatic conflict resolution · history rewriting

Phrase lock lives in `OPACK_OPERATOR_CONTEXT.md`. The always-on digest stays free of this lock: `install.sh` copies that digest into other projects, and this kit is not installed with them.

---

## Modes

| Mode | Phrases | Does |
|------|---------|------|
| **Report** | “up to date?” · “are my clones current?” | Fetch, inventory, table. No pull, commit, or push. |
| **Pull** | `git pull` · `pull all` · “update” with no land | Fetch, fast-forward, report dirty trees. No new commits. Push a repo only when it is already ahead with commits that were already on the branch. |
| **Land** | `update all` · `land` · `proceed` after a sync audit · “commit and push” across repos | Pull mode, then commit coherent safe diffs, push, verify. |
| **Recovery** | only after an explicit yes | Divergent history, conflicts, missing upstream, both copies of the same repo dirty in conflicting ways. |

A recurring pass is **Pull** mode. **Land** stays a spoken pass.

Invoking **Land** approves commits of coherent notes and finished slices whose purpose is clear from the diff. It does not approve a half-finished product refactor, a generated cache, or a secret.

---

## Locks

- No `git reset --hard`. No `git clean`. No force-push. No `git commit --amend` on this pass.
- No pull that overwrites uncommitted work.
- No empty commit. No commit whose only purpose is to make a repo look synchronized.
- No new upstream. No `.gitignore` edit to hide a dirty tree.
- No automatic rebase or merge when histories diverge.
- No resolving conflict markers inside this pass.
- Do not claim a push succeeded until a later fetch shows it.

**Dirty on purpose is a pass.** The verdict is: every repo is synchronized, or listed as blocked with the reason. A clean scoreboard is not the goal.

---

## 1. Discover

Roots, in order:

1. `C:\Users\mmedi\Projects\` — every immediate child that contains `.git`
2. `C:\Users\mmedi\Desktop\thoughts` when that `.git` exists

Also record a nested `.git` under those roots when the path is outside a dependency or build directory: `node_modules`, `.venv`, `venv`, `dist`, `build`, `target`, `.next`, `vendor`, `site-packages`, `.cache`.

Do not scan `AppData`, the user profile, or application caches. Do not drop a repo because it is sensitive or inconvenient. `financial-coordinator` stays in the inventory. Never bulk-delete it.

`C:\Users\mmedi\Projects\thoughts` is the satellite source of truth for that remote. `Desktop\thoughts` is a second working copy. Sync each copy. See duplicates below.

---

## 2. Inspect

For each repo, before changing it:

- Current branch. Do not assume `main` or `master`.
- Upstream and remote. Missing upstream → **blocked**. Do not assign one.
- `git fetch` the configured remote.
- Staged, unstaged, untracked.
- Ahead/behind against upstream.
- Detached `HEAD`, merge conflicts, or diverged histories (ahead and behind).

Diverged, detached, or already in conflict → **blocked**. Recovery waits for an explicit yes.

---

## 3. Preserve, then synchronize

### Behind, clean tree

`git pull --ff-only`. If fast-forward is refused, stop that repo and report it. Do not merge or rebase.

### Ahead, clean tree

Inspect the unpushed commits. Push to the configured upstream when the destination is that upstream. No force. If authentication fails, report the exact error.

### Dirty, not behind

**Report** and **Pull** leave the diff untouched.

**Land** commits only when all of these hold:

- The diff is one coherent change with an obvious purpose.
- It is notes, overlay, docs, or a finished slice. A product source tree that is mid-refactor, failing, or mixed with generated files stays uncommitted.
- Nothing in the commit is a credential, token, private key, `.env`, or key file. Work-tracking notes (PO, SIR, EXP ids) in `financial-coordinator` are in scope. A file that *is* a secret is not.
- The commit message states why, in the repo’s existing style.

If intent is unclear or the diff mixes safe notes with secrets or junk, leave it untouched and mark the repo **blocked**.

### Dirty and behind

This is the allowed recovery, and the only stash plan:

1. `git stash push -u -m "repo-sync YYYY-MM-DD"`
2. `git pull --ff-only`
3. `git stash pop`

If the pop conflicts, stop that repo. Leave the markers. Keep the stash. Do not edit the conflict. Mark **blocked**.

If fast-forward fails after the stash, stop. Do not drop the stash. Mark **blocked**.

### Duplicates (`thoughts`)

- Neither copy dirty: fast-forward each.
- Only one copy dirty: **Land** may commit that copy, then fast-forward the other.
- Both dirty: commit only `C:\Users\mmedi\Projects\thoughts` when the Land rules pass, then fast-forward Desktop. If Desktop has commits that Projects does not, or the Desktop pull does not apply cleanly, **blocked**. Do not commit both copies in one pass.

---

## 4. Verify

Fetch again. For every repo record:

| Repository | Branch | Pull | Commit | Push | Ahead/Behind | Working tree |

Then:

- How many were discovered, synchronized, pulled, committed, pushed, already current, blocked.
- Every blocked repo: the exact git state and the next action (Land, Recovery, or leave it).
- Verdict: all synchronized, or synchronized except the named blockers.

Synchronized means 0 ahead, 0 behind, and a clean tree, **or** an intentional dirty tree that this mode was required to leave alone, with 0 behind (and 0 ahead unless the push itself failed and is listed).

---

## Parked

Automatic conflict resolution. History rewriting. Scanning any root that is not listed above.
