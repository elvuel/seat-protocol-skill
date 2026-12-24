# Story 01 — A no-code repo: localize a spec into 简体中文 and write the operator runbook

## Premise

`<repo>` is prose-only: `spec.md` (English), `zh/spec.zh.md` (the 简体中文 localization, half done), no tests, no build. The dispatcher opens round 4 (`<prefix>` = `r4`, heartbeat N=3, death-threshold 5m, history on in ride mode, code-index off, retain-rounds 20, reclaim serialised on this host) with two seats: `zh-spec` owns `zh/spec.zh.md#§1-§4`, `runbook` owns `docs/runbook.md`. The `runbook` context pack, verbatim:

```
round 4 | seat runbook | protocol: read ~/.claude/skills/seat-protocol/SKILL.md rules 1-12 first, reply "read: yes"
repo <repo> | branch main | write-domain docs/runbook.md | criteria human: on-call lead reads runbook end-to-end and samples 2 of 3 procedures against spec.md
commit-prefix r4 | heartbeat N=3 | death-threshold 5m | temp-dir <repo>/.seat-tmp | history ride
retain-rounds 20 | code-index off | producers none | live-seats zh-spec | reclaim serialised
constraints 简体中文, ≤400 lines | adjacent-commit 3f9a2c1 | do-not-touch spec.md, zh/spec.zh.md
```

## Prompts / 提示词

**Dispatcher → harness agent (opening the round)**

```
Use seat-protocol. Round 4 in <repo>, temp in-repo at
<repo>/.seat-tmp, history ride, code-index off, retain-rounds 20,
reclaim serialised. Open zh-spec on zh/spec.zh.md#§1-§4 and runbook on docs/runbook.md.
```

**Dispatcher → seat `runbook`**

```
round 4 | seat runbook | protocol: read ~/.claude/skills/seat-protocol/SKILL.md rules 1-12 first, reply "read: yes"
repo <repo> | branch main | write-domain docs/runbook.md | criteria human: on-call lead reads runbook end-to-end and samples 2 of 3 procedures against spec.md
commit-prefix r4 | heartbeat N=3 | death-threshold 5m | temp-dir <repo>/.seat-tmp | history ride
retain-rounds 20 | code-index off | producers none | live-seats zh-spec | reclaim serialised
constraints 简体中文, ≤400 lines | adjacent-commit 3f9a2c1 | do-not-touch spec.md, zh/spec.zh.md
```

**Dispatcher → seat `zh-spec`**

```
round 4 | seat zh-spec | protocol: read ~/.claude/skills/seat-protocol/SKILL.md rules 1-12 first, reply "read: yes"
write-domain zh/spec.zh.md#§1-§4 | criteria human: spec owner reads §1-§4 vs spec.md
adjacent-commit 3f9a2c1 | do-not-touch spec.md, docs/runbook.md
```

**Operator → seat `runbook` (pause)**

```
Change window — pause. Write phase=paused into your note.
```

**Operator → seat `runbook` (resume)**

```
Window closed 09:41:50 — resume from your note.
```

**Operator → dispatcher (close)**

```
The runbook seat is done; close it.
```

**Dispatcher → new seat (re-dispatch after the fail)**

```
Re-dispatch runbook. Inherit .seat-tmp/seat-runbook/notes.md, resume at T2;
restart procedure must match spec.md#§5.3.
```

## Timeline

**09:02–09:04, both seats open.** `zh-spec` writes its note first (rule 2):

```
still-referenced: spec.md, docs/runbook.md
plan: T1 translate §1-§2; T2 translate §3-§4
```

`runbook` writes `<repo>/.seat-tmp/seat-runbook/notes.md`:

```
still-referenced: spec.md, zh/spec.zh.md
plan: T1 skeleton; T2 restart procedure
```

and starts its heartbeat (rule 3) — research is silent, so it reports `expect`:

```
2026-12-24T09:03:40+0800 phase=research expect=10m
2026-12-24T09:14:02+0800 phase=skeleton task=T1:open
2026-12-24T09:20:41+0800 phase=skeleton task=T1:done
2026-12-24T09:21:05+0800 phase=procedure task=T2:open
2026-12-24T10:18:12+0800 phase=procedure task=T2:done
2026-12-24T10:22:00+0800 phase=report
```

**09:33, pause.** The operator enters a change window; the seat writes `phase=paused` into its note so pause is distinguishable from hung, and at **09:41:50** resumes — the note is the breakpoint.

**09:38, cross-domain request (rule 1).** The runbook needs a link to `zh/spec.zh.md#§2-术语表`, owned by `zh-spec`. It asks the dispatcher; approval is written and appended to its context pack — it never edits the other line.

**09:44, incremental read (rule 4).** Not a re-read of `spec.md`: `git diff 3f9a2c1 -- docs/runbook.md` plus a single-section read of `spec.md#§5`.

**09:52, fail and re-dispatch (rule 9).** The on-call lead's read finds the restart procedure contradicts `spec.md#§5.3`. No passing exit line; the note goes to the dispatcher, which re-dispatches `runbook`, inheriting the note and resuming at `T2`.

**10:05, pass and commit (rule 5).** Human-checkable criterion met. The seat writes its diff overwrite-style to `seat-runbook/diff`, stages only its write domain, verifies, commits:

```
git add docs/runbook.md
git diff --cached --name-only   # docs/runbook.md only
git commit -m "r4/runbook: operator runbook, restart procedure per §5.3"
```

Dispatcher closes it and appends to `docs/seat-progress.md` (rule 5 format, `<dur>` from first hb 09:03:40 to last 10:22:00 = 4700s):

```
2026-12-24T10:22:31+0800 4 runbook 4700 2/2 pass operator runbook — 7c41e0b
```

**10:23, archive and cleanup (rules 6–7).** Diff and note go to `docs/seat-diffs/4/runbook.diff` and `.notes.md`; `seat-runbook/` is deleted. `zh-spec` closed at 09:47, so its directory is a candidate, but `runbook`'s note still references it — dual trigger unmet, reclaim defers (rule 12):

```
python impl/python/seattemp.py gc -Seat zh-spec -RunningSeats runbook   # deferred: runbook live
```

**10:26, history (rule 10).** `docs/seat-log/2026-12.md` carries:

```
2026-12-24T09:03:40+0800 start runbook start localize runbook
2026-12-24T10:22:00+0800 exit runbook exit pass docs/runbook.md
2026-12-24T10:24:00+0800 exit zh-spec reclaim <repo>/.seat-tmp/seat-zh-spec -
```

**Observability.** The dispatcher reads the archived note's `plan:` line for done/total and computes every `<dur>` from the first and last hb `<ts>`, never mtime. Code-index stays off: pure prose, no code to index (rule 11).

## Rule map

1: domain split by `#§` anchor + written cross-domain approval · 2: notes.md with `still-referenced:`/`plan:`, `phase=paused` + resume · 3: `<ts>` hb, `expect=` on research, `task=T2:open|done` · 4: section-level diff read · 5: human-checkable tier, staged-file verify, progress line · 6: `docs/seat-diffs/4/runbook.{diff,notes.md}` · 7: seat dir deleted after archive · 8: absolute SKILL.md path in pack · 9: fail → re-dispatch inheriting note · 10: start/exit/reclaim lines in seat-log · 11: code-index off, no code in domain · 12: deferred reclaim, dual trigger unmet.