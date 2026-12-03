# Close out this chat

**Status:** active kit · 2026-12-02 · opack optional  
**Job:** honest read (steps 1–6) · **go** (land authorized keepers → verify each write → close) · **fix** (only if leaving today is unsafe)  
**Phrase lock:** “close out this chat” · “close this chat” · “can I close this?” · “session close”  
**Execute locks:** **go** (write boundary → land → verify → close) · **fix** (run fix plan — only when read phase was NO) · **not** `land` alone (operator habit: “go, fix, or land” → use **go** or **fix** only)  
**Companions:** DoD/stop · handoff (`RUNTIME.md`) · extract (`EXTRACT_AND_ORGANIZE.md`) · day #10 (`DAY_PROMPTS.md` · **separate ask**) · UX (`CURSOR_CHAT_HYGIENE.md`)  
**NOT:** auto-run day #10 at close · backlog at exit · infinite polish · auto-commit product code · re-litigate the whole project · writes before **go**

**Locks:** chat closure is independent of project completion · original DoD is not rewritten · **go** authorizes landing, verification, and closure · day #10 is never automatic.

---

## When to use

Operator is about to leave the thread. Run **read phase once** — do not nag.

**Chat ≠ project:** the **product goal need not be met** for this chat to close cleanly. Closing the chat does not complete the project. Pursuing the real goal later is a **new chat**.

**Honesty ≠ blocking:** say plainly when the goal was **not** met (workaround only · unverified · partial). **Land that state on go** — then close. Do not convert product gaps into a task list unless read phase is **NO** for *this chat*.

**Blocking vs non-blocking:** **Blocking** means leaving today would lose important state or leave the operator unsafe to go. **Non-blocking** means the product would improve if someone did it later. Unfinished non-blocking work is never a NO.

**Do not** auto-compose `DAY_PROMPTS.md` #10 at close. Run day #10 only when the operator explicitly asks *“are we actually done?”*

**Core question:** *Can I leave this thread after landing honest state?* (not “is the product finished?”)

**Write boundary:**

| When | Allowed |
|------|---------|
| Before **go** / **fix** | Inspect, classify, prepare the closeout. No writes, edits, installs, commits, or other state changes. |
| On **go** | Write only the keepers named in the read phase, to the destinations named there. |
| After those writes | Verify each destination. Then close. Do not open new work in this thread. |

---

## Pinned land target

One default path per repo — overlay pin wins. Append only; no new trivia files. Do not invent destinations. Avoid a second copy of the same session block.

| Repo | Default land path |
|------|-------------------|
| **opack** | `optional/PROMPT_FAMILY_FOLLOWUPS.md` |
| **Installed project** | overlay pin or `docs/follow-ups.md` |
| **thoughts** | `inbox/follow-ups.md` |

Also append to **subject docs touched this chat** (e.g. `SOBER.md` for Sober work) when the decision belongs there. Multi-device WIP → overlay Log / Pickup row — not a second land file.

**Useful** residue → `EXTRACT_AND_ORGANIZE.md` — not the close gate. Close lands **authorized keepers**: session state + follow-ups.

---

## Land policy (decide-low / ask-high)

Applies on **go** (or after **fix**). Nothing in this table is allowed before **go**.

| Action | On go? |
|--------|--------|
| Honest session state (original DoD · achieved · verified · unverified · leftover) | **Yes** — decide-low |
| Follow-ups for a **future** session | **Yes** — decide-low |
| Append to pinned path / subject doc / touched files | **Yes** — decide-low |
| Notes/pack/overlay → commit+push (multi-device) | **Yes** — decide-low |
| Product/runtime code edits | **fix** path only · operator said **fix** |
| Git commit product/runtime code | **No** — ask-high unless operator explicitly asked this session |

Do not invent backlog. Park optional pursue-later items; do not assign work at exit.

---

## Protocol

### Read (steps 1–6 · no writes)

```text
1. GOALS     Original DoD frozen. Added and abandoned/NOT stay separate.
             Do not silently expand or rewrite the original goal.
2. CHECK     Each requirement: done · partial · not started · parked.
             done = implemented and verified. partial = some work, DoD not met.
             not started = no implementation. parked = intentionally deferred.
             Discussion, agreement, proposals, and drafts ≠ done.
3. HONESTY   Goal met? YES | NO | PARTIAL.
             Achieved = work performed. Verified = evidence confirms it.
             Unverified = claimed or looks complete, evidence insufficient.
             A discussed, drafted, or supposedly saved doc is not landed until verified.
             Leftover system state (overrides · flags · temp config · processes).
4. KEEPERS   Decided · NOT · parked · open Q. Exact destination path for each.
             Decision state ≠ landed state. Pursue-later ≠ blocking.
5. DESTINATIONS  Defaults below, unless an overlay pin says otherwise. No invented paths.
6. VERDICT   YES (say go) or NO (say fix). No writes yet.
             YES = safe to leave today, not “the project is finished.”
```

**YES** when the operator can leave after **landing state** — even if the **product goal was not met**.  
**NO** only when something **blocking** still prevents leaving today (lost state, unsafe leftover). Not because the product is unfinished in principle.

### Execute

```text
7. GO        Write only authorized keepers → verify each write
             (destination · content · traceability) → commit+push notes/pack if changed
             → handoff · @ pickup · close. Do not start new work.
8. FIX       (after NO only) Smallest blocking fixes → then same as go. No new scope.
9. HANDOFF   NO or mid-fix: Intent · Facts · Open risk
             YES after go: paths · what landed · verification status ·
             @ pickup for non-blocking remainder (marker for the next chat, not a cue to continue here)
```

**Verify each write:** the path is the one named in the read phase; the append is present and existing content is intact; the block states original DoD plus achieved / verified / unverified so a later chat can trace the claim. `git status` after a notes/pack commit.

---

## Landed state shape (on go)

Write to subject doc and/or pinned follow-ups path:

```text
## Session close · <date>
**Original DoD:** … (unchanged from chat start)
**Added:** … · or none
**Abandoned/NOT:** … · or none
**Goal met:** YES | NO | PARTIAL
**Achieved:** …
**Verified:** …
**Unverified:** …
**Leftover state:** … · or none
**Blocking:** … · or none
**Non-blocking (parked):** …
**Follow-ups (next chat):** … · or none
```

---

## Verdict shapes (read phase)

### YES — safe to leave; say go

```text
YES — you can leave after go. This is not a claim that the project is finished.

Goal met: YES | NO | PARTIAL
Achieved / verified / unverified: …
Must-land on go: … (exact paths)
Blocking: none
Non-blocking (parked · not a reason to stay): … · or none
Say go to land, verify, and close.
```

Product **NOT DONE** is allowed. Say so plainly; land it; do not open new work.

### NO — blocking before leave today

```text
NO — leaving today is unsafe until this is fixed. Not because the product goal is unfinished.

Intent: …
Facts: …
Open risk: …

Fix plan (smallest · no new scope):
- [ ] …

Say fix to run · then land · verify · close.
```

---

## Paste (operator) — read phase

```text
Close out this chat.

Chat ≠ project. I can leave even if the product goal wasn't met. Closing this chat does not require completing the larger project.

Be honest: goal met, partially met, or workaround only? Never manufacture completion.

Do not run day #10 unless I explicitly ask.

Phase 1 — READ ONLY

No writes, edits, installs, commits, or other state changes. Inspect and prepare the closeout only.

1. Intended goal

Recover this chat's Definition of Done (DoD).

Classify requirements:

- Original: part of the initial goal.
- Added: explicitly introduced during this chat.
- Abandoned/NOT: explicitly dropped or rejected.

Do not silently rewrite the original goal.

2. Requirement status

Check each requirement independently:

- Done: implemented and verified.
- Partial: some work completed, but DoD not met.
- Not started: no implementation.
- Parked: intentionally deferred.

Discussion, agreement, proposals, and drafts ≠ done.

3. Honest outcome

State explicitly:

- Goal met? YES / NO / PARTIAL.
- Achieved: what actually happened.
- Verified: what evidence confirms.
- Unverified: what cannot be confirmed.
- Leftover system state: outstanding changes, installations, processes, artifacts, or other side effects.

Distinguish a working workaround from achievement of the intended goal.

4. Keepers — what must land on GO

Classify each item:

- Decided: accepted and worth preserving.
- NOT: rejected or explicitly excluded.
- Parked: intentionally deferred.
- Open Q: unresolved question worth retaining.

Identify the exact destination path for every keeper.

Pursue-later ≠ blocking. Do not turn parked work or open questions into new assignments.

5. Default landing destinations

Override these only when an explicit overlay pin specifies otherwise.

- opack: optional/PROMPT_FAMILY_FOLLOWUPS.md
- thoughts: inbox/follow-ups.md
- installed product: OPERATOR_WORKFLOW.md Log or docs/follow-ups.md
- Subject documentation: append relevant decisions and outcomes to each subject document touched by this chat.

Avoid duplicate entries. Preserve existing content. Do not invent destinations.

6. Verdict — can I leave?

YES — reply go

I can safely leave today, regardless of whether the larger goal was achieved.

On GO:

1. Land the authorized keepers.
2. Verify every write against its intended destination.
3. Report exactly what landed, with paths and verification status.
4. Provide a concise handoff and @ pickup for any remaining work.
5. Close this chat. Do not initiate new work in this thread.

NO — reply fix

Use only when something genuinely must be fixed before I can safely leave today.

Provide:

- Intent: what must be fixed.
- Facts: what is actually wrong or incomplete.
- Open risk: consequence of leaving it unresolved.

Do not use NO merely because the original product goal remains incomplete.

Final rule: Close the chat, not the project. Preserve the truth, land the knowledge, and leave a clear boundary between completed work and future work.
```

---

## Paste (operator) — execute

Reply with **one** word after the read phase:

```text
go
```

```text
fix
```

**go** — write only the keepers named in the read · verify destination, content, and traceability · commit+push notes/pack/overlay if changed · handoff what landed · `@` pickup is a marker for the next chat · close.  
**fix** — after NO only · smallest blocking fixes · then same as **go** · no new scope.

**Not a third lock:** `land` means the write inside **go**. Saying “go, fix, or land” → pick **go** (YES) or **fix** (NO). Do not treat **land** alone as “write without verify.”

**@ pickup:** name the next chat’s entry (path, phrase, or the natural resume point). It is not permission to keep working in this thread.

---

## Paste (operator) — close then new chat (read-only review)

Use after **go** in the closing chat. Open a **new** chat; `@PROJECT_REVIEW_READONLY.md` + `@PROJECT_REVIEW.md` (prefix then Mode D engine). Do not run the review in the closing chat.

On **go**, must-land should include when applicable:

```text
Next chat: read-only project review (@optional/PROJECT_REVIEW_READONLY.md).
Repo URL: [URL]
Local path: [path or n/a]
Branch: [branch or default]
Cold lead: prior chat not evidence — repo + landed docs only.
```

---

## Agent standing behavior

Before **go** or **fix**: no writes. Preparing the closeout in the reply is not a write.  
**YES** means safe to leave, not project complete. State product NOT DONE plainly when true — that is not a NO by itself.  
**go** authorizes the named keepers only, then verification, then close. No verbal close without verify. **land** is not a separate execute token.  
Do not spawn a backlog at exit. Non-blocking leftovers stay parked. `@` pickup does not resume work here.  
Do not auto-run day #10. Do not commit product code unless the operator asked this session.  
Do not rewrite the original DoD to match what happened.

**Parked (this kit):** elaborate closeout automation · extra statuses beyond done / partial / not started / parked · automatic project resumption.  
**Open Q:** whether `@` pickup must name a specific future trigger, or the next natural resume point is enough. Until decided, name the resume point (path or phrase) and stop.

---

## Refer

| Need | Open |
|------|------|
| Product “actually done?” (separate ask) | `DAY_PROMPTS.md` #10 |
| Session hygiene | `RUNTIME.md` · `CURSOR_CHAT_HYGIENE.md` |
| Useful residue / dumps | `EXTRACT_AND_ORGANIZE.md` |
| opack follow-ups pin | `PROMPT_FAMILY_FOLLOWUPS.md` |
| Read-only repo review (new chat) | `PROJECT_REVIEW_READONLY.md` |

**Install:** baseline → `docs/CLOSE_CHAT.md`; `--with-workflow-lab` also copies to `docs/workflow-lab/CLOSE_CHAT.md`.

---

## Log

| Date | Change | Why |
|------|--------|-----|
| 2026-09-20 | Operator paste: land defaults · go vs land · post-go handoff | Reduce ambiguous “go, fix, or land” execute |
| 2026-12-02 | Write boundary · frozen original DoD · achieved/verified/unverified · blocking vs non-blocking | Stop goalpost drift and “unfinished ⇒ NO”; **go** is the only write authorization |
