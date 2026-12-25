---
name: seat-protocol
description: Seat-based parallel collaboration protocol, independent of project, domain and OS: write-domain isolation, heartbeat, spec-first, incremental diff, commit-after-pass, audit archiving, temp cleanup, work history. Use for multi-agent parallel work needing write-domain isolation and closing audits (multi-agent / seat / write-domain / heartbeat). Also known as multi-agent-protocol.
---

# Seat Protocol

A seat = one independently working expert agent. Independent of project, language, domain, OS. Concurrency cap: seats running at once **per repo**, default ≤2; excess queues. A spawned seat is declared by its parent; the cap counts leaf seats.

Placeholders, resolved **once by the dispatcher** at seat-opening into `<repo>/.seat-protocol.md` (seats only read): `<repo>` repo root (`git rev-parse --show-toplevel` under a worktree), `<seat-tmp>` absolute temp path, `<seat>` name, `<round>` monotonic integer, `<prefix>` commit prefix, `<retain-rounds>` default 20. `<seat>` is lowercase `[a-z0-9-]` (case-insensitive FS folds `Docs` to `docs`).

## Preconditions

Four checks before opening; any failure means do not open. Read exit codes per shell (Bash `$?`, PS `$LASTEXITCODE`; no `&&` chaining, PS 5.1 lacks it):

```bash
git --version >/dev/null 2>&1 || { echo NOGIT; exit 1; }
git rev-parse --verify -q HEAD >/dev/null 2>&1 || { git init -q; git commit -q --allow-empty -m "chore: seat-protocol baseline"; }
git check-ignore -q .seat-tmp/; rc=$?; [ $rc -eq 1 ] && printf '%s\n' '.seat-tmp/' >> .gitignore
[ $rc -ge 128 ] && { echo NOT_A_REPO; exit 1; }
```

- **Temp dir**: default `<repo>/.seat-tmp/`, or a project subdir of system temp. Resolve: PS `$env:TEMP` (Git Bash `$TEMP`), Unix `${TMPDIR:-/tmp}` (macOS strip trailing slash). Name with uid: `seat-protocol/<project>-$UID/`. UNC/network path → in-repo branch. System temp is OS-cleaned (macOS ~3d, Linux ~10d), so **a round that must survive a reboot uses the in-repo branch**.
- **Config at `<repo>/.seat-protocol.md`**: temp path, round, heartbeat N, death threshold, retain-rounds, history switch+mode, code-index, ledger path, reclaim serialisation. Outside `.seat-tmp/` (the last seat deletes it). Absence = first use.
- **Code index (advisory)**: probe once per repo, write `code-index on|off`. Off with code in the write domain: print the install suggestion once (default https://github.com/DeusData/codebase-memory-mcp), never ask again. Never blocks. A shared graph dir (`.codebase-memory/`) goes in `.gitignore` beside `.seat-tmp/`.
- In-repo branch: `.seat-tmp/` in `.gitignore`; `.gitattributes` with `docs/seat-diffs/** text eol=lf` (else autocrlf rewrites archived diffs). Windows: `core.longpaths` true, else deep-path notes are dropped by `git add`.

## Roles

- **Dispatcher**: open seats, assign domains, check heartbeats, closing audit, archive, clean, report. Unmonitored; when it dies a human takes over.
- **Seat**: task, spec, implement, verify, commit, clean, report.

## Rules

1. **Write-domain isolation**: domain assigned at seat-opening, recorded in `<seat-tmp>/domains.md` (one line per seat: seat → file set). A seat writes only its line. Shared files split by section anchor (`guide.md#§3`), anchors on that line; an unsectioned file (changelog, flat log) is single-writer. Cross-domain needs get **written approval** appended to the pack; same-domain conflicts go by request order, overrides state why. Last seat pairwise-compares domains.md and reports overlaps.
2. **Spec-first**: before acting write spec+decisions to `<seat-tmp>/seat-<seat>/notes.md`, line 1 `still-referenced: <file list>`, line 2 `plan: <id> <title>; …` one id per task. The archived note is queried for the plan line, not the prose. The note is the breakpoint: pause, resume, reboot, harness switch continue from it. Pause writes `phase=paused`, distinguishing it from hung.
3. **Heartbeat**: agents have no clock; write by event — one line per phase change and every N tool calls (N default 3) to `<seat-tmp>/seat-<seat>/hb`. Format `<ts> phase=<phase>[ expect=<silence>][ task=<id>:<open|done|blocked>]`, `<ts>` per Line protocol. A task transition is a phase change, written when it happens. First line = start anchor, last = end anchor; duration is the span. Silent phases (research, read-through) report expect. Dispatcher does not poll: on waking it compares hb mtime to the death threshold (default 5m), pings once past it (the ping refreshes the deadline), declares dead only past a full second gap; the check reads max(threshold, expect) and exempts a last line of `phase=paused`. mtime is valid within one filesystem; across machines use the in-line timestamp. Cross-filesystem mount or iCloud → double N. N is a cost knob (each write is one harness interaction); the same knob bounds the rule set at 12 — a 13th cites an accident and ships a scenario or merges.
4. **Incremental diff**: read `git diff <adjacent-commit> -- <write-domain>` or index snippets (rule 11), not full re-reads; prose may be read by section, but tone/terminology consistency a documentation seat reads in full. Write the diff **overwrite-style** to `<seat-tmp>/seat-<seat>/diff` before committing.
5. **Commit-after-pass**: pass = criteria hold, three tiers — machine (tests green, link checks) / human (who, what, sampling) / none (commit labelled "unverified"). Criteria from the pack; absent, the seat writes its own floor checklist for sampling — "no tests" is never a reason to commit. Commit adds only write-domain files, then `git diff --cached --name-only` verifies every write-domain file is staged **and no outside file is**; message `<prefix>/<seat>: <summary>`. Progress list `<repo>/docs/seat-progress.md`, dispatcher-only, one line per closing: `<ts-close> <round> <seat> <dur> <done>/<total> <pass|fail|aborted> [fails=<key>:<n>] [lesson=<one sentence, anchored>] <summary> — <hash>`; `fails=` carries the rule 9 anchor and count; a line with `fails=` or fail/aborted also carries `lesson=`, incl. the lever tried. A round pause appends `round <n> paused`, lifted when the lever is applied or a human resumes. `<dur>` = min/max of hb timestamps in seconds, `-` if no hb; `<done>/<total>` counts `task=…:done` against the plan line. Not rotated: index, not corpus. Several seats: before the last closes, run the **merged-state criterion** = union of machine criteria on the merged tree plus one sampled human criterion.
6. **Audit archiving**: one per seat per attempt at `<repo>/docs/seat-diffs/<round>/<seat>.<n>.diff`, never merged; `n` monotonic per (round,seat), never reset by rename. A landed qa-report: every BROKEN or HUA line names an N scenario or is `uncodable` with reason. `.notes.md` copied alongside. Text stores the diff; non-text stores path+size+hash+summary. Archiving precedes cleanup. Pointer-only: fetch live with `git show <hash>`. Rotation: keep `<retain-rounds>` (default 20) rounds.
7. **Temp cleanup**: seat artifacts in `<seat-tmp>/seat-<seat>/`; `domains.md`, `ledger.json`, `.lock` are Root-shared. After leaving+archiving the directory is deleted; a dead seat's by the dispatcher. Reference checks read only the note's first line. System branch: last seat deletes only its uid subdir. In-repo: last seat deletes `.seat-tmp/` (config survives outside). Read-by-others artifacts go through rule 12.
8. **Context pack**: per template. **Protocol pointer carries a path** (`<skill-root>/SKILL.md`); a bare filename is not in a subagent's cwd and "read: yes" would be false. Round-level fields (repo, branch, constraints, do-not-touch, skill root, retain-rounds) once per round; seat pack carries only differences. Temp dir as **resolved absolute path**.
9. **Failure and re-dispatch**: a failed seat writes no passing exit line; its note goes to the dispatcher; re-dispatch inherits it. The failing seat appends `failed-because: <code> <anchor>`, code ∈ `criteria|domain|dep|env|spec|unknown`, anchor a `plan:` task id, criterion id, or file+symbol; missing/malformed counts as `unknown`. Counter keyed on task/write-domain identity, never the seat name, in `docs/seat-progress.md` (rule 5). Two re-dispatches per key → escalate to a human with lever tried + recommendation. `unknown` never equals any reason. ≥3 failed seats in a round, or two lines sharing code+criteria, pauses new seats: append `round <n> paused`, open none until lifted. A dead seat writes no failed-because, appends `<ts> <exit> <seat> dead -` to seat-log, counts toward neither counter. Escalation packet carries `lever=<lever>` per attempt.
10. **Work history**: switch+mode from `.seat-protocol.md`; ask only when absent, then persist. Default off. On: append to `<repo>/docs/seat-log/<YYYY-MM>.md`, two lines per seat: `<ts> <start> <seat> start <task>` and `<ts> <exit> <seat> exit <pass|fail|aborted> <artifact>` (locatable artifact). Phase lines ride into that log (not .hb), soft 20/seat/day, over-budget checked at closing. Weekly compress to a monthly summary. Mode ride-along/seat-appends, one never both. Reclaim appends `<ts> <exit> <seat> reclaim <dir> <consumers|->`; history off → silent. Runner's record `<seat-tmp>/history.log`, same grammar, only on real reclaim; it is that record, not a second history; on in-repo branch it dies with `.seat-tmp/`, so history-off reclaim records are ephemeral by design.
11. **Code index**: with code in the write domain and a reachable tool, structural reads go through it. Keyed by resolved `<repo>` path (worktree = own index). Reflects committed HEAD, not the tree — use for other seats' domains and history; read your own domain from files. Freshness checked: valid only if it postdates `adjacent-commit` (`index_status`/`check_index_coverage`), else rule 4. Seats do not re-index; the watcher does. Exclude `.seat-tmp/`, `docs/seat-diffs/`, `docs/seat-log/` and `docs/seat-progress.md` from the index. Not an audit artifact: not archived, rotated, or cleaned.
12. **Reclaim**: an artifact another seat may read is not deleted by rule 7. Dual trigger — producer left **and** no live consumer; both required. Reference registered, not inferred: producer registers its dir, consumers register against it; reclaim only when no registered consumer is live. Idempotent. `janitor` fallback only. Ledger under exclusive lock `<seat-tmp>/.lock`; >30s stale and breakable. Unparseable ledger = empty, never a crash. Racing FS (git-bash on Windows): dispatcher serialises ref/gc. No-shell seats register nothing and say so; dispatcher reclaims. Four verbs: `ref`, `gc`, `janitor`, `history`; runner `<skill-root>/impl/python/seattemp.py`.

**Line protocol**: protocol files (hb, domains.md, seat-log, archived diff) UTF-8 no BOM, LF, append-only. PS 5.1 `Out-File` is UTF-16LE+BOM; use `Set-Content -Encoding utf8NoBOM` or `[IO.File]::AppendAllText($p,$line,[Text.UTF8Encoding]::new($false))`. Timestamps `date +%Y-%m-%dT%H:%M:%S%z` (macOS BSD date, no `-d`). Shared files appended by shell only (one `>>` per line), never an editing tool — it rewrites the whole file and two seats lose lines. `ledger.json` read-modify-write under the lock, shell-only.

## Context pack template

```
round <round> | seat <seat> | protocol: read <skill-root>/SKILL.md rules 1-12 first, reply "read: yes"
repo <repo> | branch <branch> | write-domain <files/anchors> | criteria <machine|human|none + content>
commit-prefix <prefix> | heartbeat N=<n> | death-threshold <duration> | temp-dir <absolute path> | history <off|ride|self>
retain-rounds <n> | code-index <on|off> | producers <seat,…|none> | live-seats <ids|none> | reclaim <on|off|serialised>
constraints <…> | adjacent-commit <hash|baseline> | do-not-touch <…>
```

## Dispatcher checklist (per seat closing, in order)

- [ ] 0. Four preconditions pass
- [ ] 0b. Read `docs/seat-progress.md` for a `round <n> paused` line; open no seat while it stands
- [ ] 1. Against domains.md: commit contains only write-domain files, message contains `<seat>`
- [ ] 2. Archive diff and notes to `<round>/<seat>.*` (before deletion)
- [ ] 3. Append the seat's line to `docs/seat-progress.md` in the rule 5 format, computing `<dur>` and `<done>/<total>` before the seat directory is deleted
- [ ] 4. Delete that seat's `seat-<seat>/` directory (.diff/.notes after archiving; named keeps stay)
- [ ] 4b. Reclaim the closing seat's shared artifacts by rule 12 with the live-seat list; deferred dirs are named in the report, not silently kept
- [ ] 5. Check the work-history exit line is unique and matches completion (only when history is on)
- [ ] 6. Terminate the seat: subagent = confirm it returned; standalone process = `taskkill /PID <pid> /T /F` (Win) or `pkill -TERM -P <pid>; kill <pid>` (Unix). Register the pid at seat-opening. If it will not die, record as unclosed, do not skip silently

**Project-level closing (last seat)**: pairwise-compare domains.md and report overlaps; run the merged-state criterion; refresh the index once if code-index is on and the watcher is off; reclaim any dir whose last consumer has now left; delete the temp subdirectory (system branch, own uid only) or `.seat-tmp/` (in-repo branch); rotate seat-diffs and seat-log.