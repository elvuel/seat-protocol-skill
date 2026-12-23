# DRILL-style QA report — cross-platform round

Date: 2026-12-23
Targets: `SKILL.md`, `WHY.md`, `README.md`
Method: five role-playing experts. User side split by OS (Windows 11 / macOS / Linux), developer side two (cross-platform design, executability and docs). All read-only; changes applied centrally by the dispatcher.

## 1. Experts dispatched and their angles

| Side | Role | Focus |
|---|---|---|
| User | Windows 11 dispatcher and seat | PowerShell 5.1/7, Git Bash, OneDrive, case-insensitivity, CRLF, 260-char limit |
| User | macOS dispatcher and seat | `$TMPDIR` shape, CLT, APFS case folding, iCloud, BSD stat/date |
| User | Linux dispatcher and seat | unset `$TMPDIR`, tmpfs, containers, WSL, concurrent appends, shared `/tmp` |
| Developer | Cross-platform design review | path / command / file-format abstraction layers |
| Developer | Executability and docs review | rule executability, repo structure, reader division |

## 2. Root causes shared across platforms (hit independently by all three user reports)

1. **Three ways to write the temp directory, with no resolution rule and no fallback.** `%TEMP%` expands only in cmd.exe (PowerShell and Git Bash create a literal directory named `%TEMP%`); `$TMPDIR` is usually unset on Linux and expands to `/seat-protocol/`; macOS `$TMPDIR` changes per login session, carries a trailing slash, and is cleaned after ~3 days unused.
2. **The config lives in a directory that gets deleted.** `seat-config.md` sat in `.seat-tmp/`; the last seat deletes that directory, the config goes with it, the next round judges it "first use" and asks again.
3. **The second precondition check does not check what it claims.** `git rev-parse --git-dir` returns 0 in a zero-commit repo, so a freshly `git init`'d repo passes, and rule 4 later dies with `bad revision`. `git check-ignore` is tri-state (0/1/≥128); collapsed to two states, "no .gitignore" and "not a repo" get the same treatment.
4. **`.hb` has no defined path anywhere in the protocol.** Rules 2 and 4 name notes and diff; the heartbeat alone is unnamed, so the dispatcher does not know which file to stat.
5. **The protocol pointer is a bare filename.** A subagent looks for `SKILL.md` in its own cwd, does not find it, and the "read: yes" receipt is false.
6. **No encoding or line-ending convention for line formats.** PS 5.1's `Out-File` defaults to UTF-16LE with BOM, so hb content is unreadable; CRLF and LF mixed in one seat-log break per-line counting.
7. **`<seat>` is concatenated straight into filenames, silently overwriting on case-insensitive filesystems.** `Docs.notes.md` and `docs.notes.md` are the same file.
8. **"Kill the seat process" has no pid registry and does not kill the process tree.** On Windows `Stop-Process` leaves children alive; you need `taskkill /T /F`.

## 3. Platform-specific findings

**Windows**: PS 5.1 has no `&&`/`||`, so the checks fail as written; `$?` is boolean not a code, you need `$LASTEXITCODE`; this repo has `core.autocrlf=true`, so archived diffs get rewritten to CRLF; `core.longpaths` defaults false, so notes at deep paths are silently dropped by `git add`; Git Bash's `$TEMP` carries backslashes while `$TMPDIR` is POSIX-shaped, and mixing them yields paths that cannot be deleted.

**macOS**: `/usr/bin/git` exists as a shim even without CLT and pops a graphical dialog instead of returning non-zero, so the check hangs; `stat -c` is GNU, BSD wants `stat -f %m`; with the repo in iCloud Drive, high-frequency `.seat-tmp/` writes trigger a sync storm and evicted files refresh mtime, distorting staleness; `date` has no `-d`.

**Linux**: `/tmp` is tmpfs, cleared on reboot, cleaned by systemd-tmpfiles at 10 days by default, and `PrivateTmp=true` gives each unit its own `/tmp`; container `--tmpfs /tmp` is often tens of MB; editing shared files with an editing tool loses lines (read-whole-then-write-back), and the 20-line cap's "count then write" is inherently racy; with a shared `/tmp`, same project name collides and others' leftovers are never cleaned; WSL `/mnt/c` goes over 9p/drvfs, so every hb write is a cross-protocol round trip.

## 4. Changes applied this round

`SKILL.md`:

- Placeholders defined in one place, all resolved once by the dispatcher; `<seat>` normalized to lowercase.
- Three checks became four, with Bash syntax and a note on PowerShell's `$LASTEXITCODE` and the absence of `&&`; the second now checks HEAD with an `--allow-empty` baseline commit; `check-ignore` split into three states, and `.gitignore` is appended not overwritten.
- Temp directory gets full resolution rules for all four shells (`$env:TEMP` / `$TEMP` / `${TMPDIR:-/tmp}` / macOS slash strip), uid in the directory name, UNC fallback, and a mandatory in-repo branch for rounds that must survive a reboot.
- Config moved to `<repo>/.seat-protocol.md`, no longer deleted with `.seat-tmp/`.
- New "Line protocol" section: UTF-8 no BOM, LF, append-only, with the PS 5.1 form, pinned timestamp format, and shell-only appends for shared files.
- Rule 3 adds the `.hb` path, doubling N on cross-filesystem mounts and iCloud, and notes mtime is valid only within one filesystem.
- Rule 5 adds the merged-state criterion definition and the `git diff --cached --name-only` verification.
- Rule 6 folds notes into archiving, renames retain-rounds to remove the same-symbol clash with heartbeat N, and adds `.gitattributes eol=lf`.
- Rule 8 names "the pointer must carry a path" in the body, and sends the temp directory as an absolute path rather than a branch name.
- Rule 10 changes the monthly summary path and makes the 20-line budget soft, checked at closing.
- Checklist item 6 gives per-platform termination syntax and requires registering the pid at seat-opening; project-level closing adds the merged-state criterion.

`WHY.md`: install paths list both Codex and Claude Code, noting skills are per-machine and the pointer must carry a path.

`README.md`: rewritten with file roles (SKILL into context / WHY not / reports archived) and three install paths.

## 5. Not applied, and open

- **The `mmm/` directory**: its content is a copy of a dispatch instruction, not documentation, and the old root README install line would have carried it into the skill directory. Deleting or renaming it into `docs/` is recommended; it is destructive, so it was not done automatically.
- **Protocol length**: SKILL.md is now ~8 KB. The install hints, template and checklist are the movable lookup-style blocks, but moving them out means the pointer must carry a path or subagents will not read it, which costs more than it saves. Left in the body for now.
- **Dispatcher failure**: the protocol explicitly does not monitor it; a human takes over. Whether the dispatcher should also emit a heartbeat is undecided.