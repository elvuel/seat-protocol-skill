---
name: seat-protocol
description: A seat-based parallel collaboration protocol, independent of project, domain and OS: write-domain isolation, heartbeat, spec-first, incremental diff, commit-after-pass, audit archiving, temp cleanup, work history. Use for multi-agent parallel work needing write-domain isolation and closing audits (multi-agent / seat / write-domain / heartbeat). Used by the dispatcher when opening/closing seats and by seats when starting/finishing work. Optional code-index integration (code-index / codebase-memory-mcp). Also known as multi-agent-protocol.
---

# Seat Protocol

A seat = one independently working expert agent. This protocol is independent of project, language, domain and operating system. The concurrency cap means seats running at once **per repo**, default ≤2; excess queues rather than being rejected. When a seat spawns a seat, the parent declares it and the cap counts leaf seats.

Placeholders (all resolved **once by the dispatcher** at seat-opening and written into `<repo>/.seat-protocol.md`; seats only read them): `<repo>` repo root (under a worktree, take `git rev-parse --show-toplevel`), `<seat-tmp>` absolute temp directory path, `<seat>` seat name, `<round>` round number (dispatcher's monotonically increasing integer), `<prefix>` commit prefix, `<retain-rounds>` default 20. `<seat>` normalizes to lowercase, no spaces, limited to `[a-z0-9-]` (on case-insensitive filesystems `Docs` and `docs` are the same file).

## Preconditions

Run four checks before opening a seat; any failure means do not open. Exit codes are read per shell (Bash `$?`, PowerShell `$LASTEXITCODE`; do not chain with `&&`, PS 5.1 does not support it):

```bash
# Git Bash / Linux / macOS
git --version >/dev/null 2>&1 || { echo NOGIT; exit 1; }        # on macOS probe CLT first: xcode-select -p
git rev-parse --verify -q HEAD >/dev/null 2>&1 || { git init -q; git commit -q --allow-empty -m "chore: seat-protocol baseline"; }
git check-ignore -q .seat-tmp/; rc=$?; [ $rc -eq 1 ] && printf '%s\n' '.seat-tmp/' >> .gitignore   # append, not overwrite
[ $rc -ge 128 ] && { echo NOT_A_REPO; exit 1; }
```

- **Temp directory: pick one, resolved to an absolute path at seat-opening and written into the config.** Default `<repo>/.seat-tmp/`; or a project-specific subdirectory under the system temp directory. Resolution: Windows PowerShell `$env:TEMP` (Git Bash uses `$TEMP`; `%TEMP%` expands only in cmd.exe), Unix `${TMPDIR:-/tmp}` (on macOS also strip the trailing slash with `${TMPDIR%/}`, otherwise you get a double slash). Name the directory with the uid to avoid multi-user collisions: `seat-protocol/<project>-$UID/`. If the repo or temp dir lands on a UNC/network path, fall back to the in-repo branch. System temp is tmpfs and gets cleaned by the OS (macOS ~3 days, Linux tmpfiles default 10 days), so **any round that must survive a reboot must use the in-repo branch**.
- **Session config lives at `<repo>/.seat-protocol.md`**: absolute temp path, round number, heartbeat N, death threshold, retain-rounds, work-history switch and mode, code-index switch. Not inside `.seat-tmp/` — that directory gets deleted by the last seat. The file's absence is what makes this a "first use".
- **Code index (advisory, never blocking)**: probe once per repo whether an index tool is reachable and write `code-index on|off` into the config. Off while the write domain contains code: print the install suggestion once at first use (default https://github.com/DeusData/codebase-memory-mcp) and never ask again. A missing tool never blocks seat-opening. If the tool persists a shared graph into the repo (`.codebase-memory/`), add it to `.gitignore` alongside `.seat-tmp/`.
- On the in-repo branch, `.seat-tmp/` must be in `.gitignore`; add `.gitattributes` for `docs/seat-diffs/`: `docs/seat-diffs/** text eol=lf`, otherwise with `core.autocrlf=true` archived diffs get rewritten to CRLF. On Windows also check `core.longpaths`; when false set it true, otherwise notes at deep paths are silently dropped by `git add`.

## Roles

- **Dispatcher**: open seats, assign write domains, check heartbeats, closing audit, archive, clean up, report. The protocol does not monitor the dispatcher; when the dispatcher itself dies, a human takes over.
- **Seat**: take a task, write the spec, implement, verify, commit, clean up, report.

## Rules

1. **Write-domain isolation**: the write domain is what the dispatcher assigns, recorded at seat-opening in `<seat-tmp>/domains.md` (one line per seat: seat → file set). A seat writes only its own line. When several seats share a file they must split by section anchor (`guide.md#§3`), anchors registered on that line. Cross-domain needs go to the dispatcher for **written approval** and are appended to that seat's context pack; same-domain conflicts go by request order, and a dispatcher override must state why. The last seat closes by pairwise-comparing domains.md and reporting overlaps.
2. **Spec-first (incl. pause/resume)**: before acting, write spec and decisions into `<seat-tmp>/<seat>.notes.md`, with a first line `still-referenced: <file list>`. The note is the breakpoint: pause, resume, reboot and harness switch all continue from it. On pause write `phase=paused`, so pause is distinguishable from hung. The note is deleted only after the seat leaves and the dispatcher archives it.
3. **Heartbeat (event-driven)**: agents have no clock, so the heartbeat is written by event — one line on each phase change, and one line every N tool calls within a phase, N set at seat-opening (default 3). The file is `<seat-tmp>/<seat>.hb`. Line format `phase=<phase>[ expect=<expected silence>]`; phases that are normally silent (research, full read-through) report expect. The dispatcher does not poll: on waking it compares hb mtime against the death threshold (default 5 minutes without update), pings once past it, declares dead past a second. mtime comparison is valid only within one filesystem; across machines compare the in-line timestamp. When the repo sits on a cross-filesystem mount (WSL `/mnt/*`, network drives) or an iCloud-synced directory, double N at least. The interval is a cost knob: every hb write is one harness interaction, so raise it when seats are many or tasks short.
4. **Incremental diff**: read changes with `git diff <adjacent-commit> -- <write-domain>` or code-index snippets (rule 11), not full re-reads; for prose artifacts you may read a whole section, and terminology/tone consistency is what a documentation seat must read in full. Each seat writes its diff **overwrite-style** to `<seat-tmp>/<seat>.diff` before committing.
5. **Commit-after-pass**: "pass" means the seat's acceptance criteria hold, in three tiers — **machine-checkable** (tests green, doc link/structure checks) / **human-checkable** (state who checks, what, sampling rate) / **not checkable** (commit is labelled "unverified"). Criteria come from the dispatcher in the context pack; when absent the seat writes its own floor checklist and submits it with the report for sampling — "no tests" is never a reason to commit directly. Commit adds only files in the write domain, then verifies with `git diff --cached --name-only` that every write-domain file is staged; commit message is `<prefix>/<seat>: <summary>`. The progress list is written by the dispatcher only. With several seats in one round, before the last seat closes the dispatcher runs the **merged-state criterion** = union of the seats' machine-checkable criteria against the merged working tree, plus one sampled human-checkable criterion.
6. **Audit archiving**: **one per seat**, at `<repo>/docs/seat-diffs/<round>/<seat>.diff`, never merged; `.notes.md` is copied alongside into the same directory. Text artifacts store the diff; non-text artifacts (sheets, images, exported reports) store path + size + hash + one-line summary. Archiving precedes cleanup. When storing only a pointer, the diff is fetched live with `git show <hash>`, hash from the seat's report. **Rotation**: keep the most recent `<retain-rounds>` (default 20) rounds, delete older.
7. **Temp cleanup**: after the seat leaves and the dispatcher archives, delete its self-produced files (`.hb` / logs / basetemp); `.notes` and `.diff` are deleted after archiving. Files of a declared-dead seat are deleted by the dispatcher. Reference checks read only the note's first line, never full notes; files still referenced are named explicitly in the checklist. On the system branch the last seat deletes only its own uid subdirectory, never the whole directory. On the in-repo branch the last seat deletes `.seat-tmp/` (the config lives outside it, so it survives).
8. **Context pack**: send per the template below. **The protocol pointer must carry a path** (`<skill-root>/SKILL.md`); a bare filename is not found in a subagent's cwd and the "read: yes" receipt would be false. Round-level fields (repo, branch, constraints, do-not-touch list, skill root, retain-rounds) are sent once per round; the seat pack carries only the differences (write domain, criteria, adjacent commit). The temp directory is sent as the **resolved absolute path**, not the branch name. Missing fields fall back to defaults and are noted in the report.
9. **Failure and re-dispatch**: a failed seat writes no passing exit line; its note is handed to the dispatcher; it may be re-dispatched and the new seat inherits the note.
10. **Work history**: switch and mode are read from `.seat-protocol.md`; ask only when the file is absent, then persist the answer. Default off. When on, append by default to `<repo>/docs/seat-log/<YYYY-MM>.md`, two lines per seat: `<start> <seat> start <task>` and `<exit> <seat> exit <pass|fail|aborted> <artifact>`, where `<artifact>` must be locatable (path / URL / change-ticket / one-line conclusion). Phase lines ride the heartbeat into **that log file** (not .hb), soft budget 20 lines per seat per day, over-budget checked at closing rather than blocking the write. Once a week, compress into one monthly summary. Mode (ride-along / seat-appends) lives in the config, one of the two, never both.
11. **Code index (optional, per repo)**: when the **write domain** contains code and an index tool is reachable, structural reads go through it instead of full re-reads. The index is keyed by the resolved `<repo>` absolute path, so a worktree gets its own index. It reflects committed HEAD, not the working tree — use it for other seats' domains and historical code, and read your own write domain from files. Freshness is checked, not assumed: an index read is valid only if it postdates that seat's `adjacent-commit` (`index_status` / `check_index_coverage`); otherwise fall back to rule 4. Seats do not re-index — the tool's watcher does that; a seat whose harness has no index tool says so in its report, and the dispatcher refreshes once at project-level closing only when the watcher is off. Exclude `.seat-tmp/`, `docs/seat-diffs/` and `docs/seat-log/` from the index. The index is not an audit artifact: not archived (rule 6), not rotated, not deleted by cleanup (rule 7).

**Line protocol**: every protocol file (hb, domains.md, seat-log, archived diff) is UTF-8 without BOM, LF, append-only. PowerShell 5.1's `Out-File` defaults to UTF-16LE with BOM; use `Set-Content -Encoding utf8NoBOM` (PS7) or `[IO.File]::AppendAllText($p,$line,[Text.UTF8Encoding]::new($false))`. Timestamps are uniformly `date +%Y-%m-%dT%H:%M:%S%z` (macOS has BSD date; do not pass `-d`). Shared files may only be appended by shell (one `>>` per line), never edited with an editing tool — those read the whole file and write it back, so two seats editing at once lose lines.

## Context pack template

```
round <round> | seat <seat> | protocol: read <skill-root>/SKILL.md rules 1-11 first, reply "read: yes"
repo <repo> | branch <branch> | write-domain <files/anchors> | criteria <machine|human|none + content>
commit-prefix <prefix> | heartbeat N=<n> | death-threshold <duration> | temp-dir <absolute path> | history <off|ride|self>
retain-rounds <n> | code-index <on|off> | constraints <…> | adjacent-commit <hash|baseline> | do-not-touch <…>
```

## Dispatcher checklist (per seat closing, in order)

- [ ] 0. Four preconditions pass
- [ ] 1. Against domains.md: commit contains only write-domain files, message contains `<seat>`
- [ ] 2. Archive diff and notes to `<round>/<seat>.*` (before deletion)
- [ ] 3. Append `<round> <summary> — <hash>` to the progress list
- [ ] 4. Delete that seat's self-produced files (.diff/.notes after archiving; named keeps stay)
- [ ] 5. Check the work-history exit line is unique and matches completion (only when history is on)
- [ ] 6. Terminate the seat: subagent = confirm it returned; standalone process = `taskkill /PID <pid> /T /F` (Win) or `pkill -TERM -P <pid>; kill <pid>` (Unix). Register the pid at seat-opening. If it will not die, record as unclosed, do not skip silently

**Project-level closing (last seat)**: pairwise-compare domains.md and report overlaps; run the merged-state criterion; refresh the index once if code-index is on and the watcher is off; delete the temp subdirectory (system branch, own uid only) or `.seat-tmp/` (in-repo branch); rotate seat-diffs and seat-log.