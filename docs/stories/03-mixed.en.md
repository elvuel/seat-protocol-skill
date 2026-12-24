# Story 3 — mixed-type target directory: a CLI flag across code, prose and schema

## Premise

Repo `<repo>`, branch `next`, round 7, prefix `r7`, adjacent-commit `4b1e9ac`. The flag `--max-zoom` must land in three artifact kinds at once: code (`src/cli.py`, `src/flags.py`, `tests/cli/`), prose (`docs/usage.md`) and the schema (`schemas/config.json`). Two seats: `cli-code` owns code and schema, `usage-docs` owns prose.

## Prompts / 提示词

**Dispatcher → harness agent (seat opening).**

```
Use the seat-protocol skill at ~/.claude/skills/seat-protocol/SKILL.md. Round 7, prefix r7, adjacent-commit 4b1e9ac, repo <repo> on branch next. Open two seats: cli-code → src/cli.py, src/flags.py, tests/cli/, schemas/config.json and usage-docs → docs/usage.md. The write domains span three artifact kinds — code, schema and prose — so keep them disjoint by kind, not just by path. Work history on in ride-along mode. Code-index on for the src domain only; exclude docs/seat-diffs/, docs/seat-log/ and docs/seat-progress.md.
```

**Dispatcher → `cli-code` (seat pack).**

```
round 7 | seat cli-code | protocol: read ~/.claude/skills/seat-protocol/SKILL.md rules 1-12 first, reply "read: yes"
repo <repo> | branch next | write-domain src/cli.py, src/flags.py, tests/cli/, schemas/config.json | criteria machine: pytest tests/cli + jsonschema validate schemas/config.json
commit-prefix r7 | heartbeat N=3 | death-threshold 5m | temp-dir <repo>/.seat-tmp | history ride
retain-rounds 20 | code-index on | producers none | live-seats usage-docs | reclaim serialised
constraints no new deps | adjacent-commit 4b1e9ac | do-not-touch src/server/*
```

**Dispatcher → `usage-docs` (differences only; round-level fields were sent once).**

```
round 7 | seat usage-docs | protocol: read ~/.claude/skills/seat-protocol/SKILL.md rules 1-12 first, reply "read: yes"
write-domain docs/usage.md | criteria human: docs owner samples the whole --max-zoom section for tone
```

**Dispatcher → `usage-docs` (cross-domain approval, in writing).**

```
Approved. cross-domain: read schemas/config.json field tile.max_zoom (owner cli-code) — approved 14:09. Read-only; you do not write that file.
```

**Dispatcher → `cli-code` (pause).**

```
Pause. Write phase=paused to <repo>/.seat-tmp/seat-cli-code/hb and leave notes.md at the breakpoint. Do not clear the directory.
```

**Dispatcher → `cli-code-b` (re-dispatch, resume).**

```
You are cli-code-b, re-dispatched. Your note is <repo>/.seat-tmp/seat-cli-code/notes.md — inherit it and resume from the breakpoint, not from T1.
```

**Dispatcher → `cli-code-b` (closing).**

```
Close. Read git diff 4b1e9ac -- src/cli.py src/flags.py schemas/config.json, write your diff overwrite-style, commit r7/cli-code-b: add --max-zoom flag, then report with the schema report as path+size+hash+summary.
```

**Dispatcher → project-level closing (last seat).**

```
Last seat closed. Pairwise-compare domains.md and report overlaps. Run the merged-state criterion: union of both machine criteria against the merged tree, plus one sampled tone check. Reclaim dirs whose consumer has left, delete .seat-tmp/, rotate seat-diffs and seat-log.
```

## Round 7

**Open.** `domains.md` (shell-appended):

```
cli-code → src/cli.py, src/flags.py, tests/cli/, schemas/config.json
usage-docs → docs/usage.md
```

**Cross-domain request.** `usage-docs` needs the exact schema field name, which lives in `cli-code`'s domain. The dispatcher approves in writing and appends to that seat's pack: `cross-domain: read schemas/config.json field tile.max_zoom (owner cli-code) — approved 14:09`.

**Spec-first, pause/resume.** `cli-code` writes `.seat-tmp/seat-cli-code/notes.md`:

```
still-referenced: src/cli.py, schemas/config.json
plan: T1 flag parser; T2 schema field tile.max_zoom; T3 tests
```

Heartbeat (`.seat-tmp/seat-cli-code/hb`), event-driven:

```
2026-12-18T14:02:40+0800 phase=start
2026-12-18T14:04:11+0800 phase=coding task=T1:open
2026-12-18T14:12:58+0800 phase=coding task=T1:done task=T2:open
2026-12-18T14:21:53+0800 phase=coding task=T3:blocked expect=5m
2026-12-18T14:22:05+0800 phase=paused
```

`T3` blocks on a pytest failure (missing default). The seat is re-dispatched as `cli-code-b`, inheriting the note; it resumes from the breakpoint at `14:38:10 phase=coding task=T2:done task=T3:open`, then `task=T3:done`, `phase=verifying`, `phase=reporting` at `14:51:44`.

**Diff and commit.** `cli-code` reads `git diff 4b1e9ac -- src/cli.py src/flags.py schemas/config.json` (incremental), writes its diff overwrite-style, commits `r7/cli-code-b: add --max-zoom flag`. Pass tiers: machine = pytest green + `jsonschema` validate; `usage-docs` commits `r7/usage-docs: document --max-zoom` after a human-checkable tone check (docs owner samples the whole section). Progress lines (dispatcher-written):

```
2026-12-18T14:48:41+0800 7 usage-docs - 2/2 pass document --max-zoom — 77ab0e2
2026-12-18T14:53:02+0800 7 cli-code-b 2944 3/3 pass add --max-zoom flag — 9c2f1d4
```

**Closing.** Merged-state criterion: union of both machine criteria against the merged tree, plus one sampled tone check. `cli-code-b` archives `docs/seat-diffs/7/cli-code-b.diff` + `.notes.md`; its exported schema report is non-text, stored per rule 6 as `path .seat-tmp/seat-cli-code/schema-report.txt + 8412 bytes + sha256 3f9c2a… + summary: exported config schema with tile.max_zoom`. Cleanup deletes the seat dir after archiving. Reclaim is deferred while `usage-docs` is live (it consumes the report), then reclaimed at `15:03:30`; a second `gc` is a no-op. Code-index is on for the src domain only, excluding `docs/seat-diffs/`, `docs/seat-log/`, `docs/seat-progress.md`. Work history (rule 10) logs to `docs/seat-log/2026-12.md`, compressed monthly:

```
2026-12-18T14:02:40+0800 start cli-code start add --max-zoom flag
2026-12-18T14:53:02+0800 exit cli-code-b exit pass docs/seat-diffs/7/cli-code-b.diff
2026-12-18T14:48:41+0800 exit usage-docs exit pass docs/usage.md
```

## Beats → rules

- R1: domains split across artifact kinds; cross-domain approval in writing; merged-state criterion at closing.
- R2: `still-referenced:` + `plan:` note; pause/resume breakpoint.
- R3: event-driven hb with `<ts>`, `expect=`, `task=` transitions.
- R4: incremental diff, not full re-read.
- R5: commit-after-pass, machine + human tiers, progress-list line format.
- R6: non-text artifact archived as path+size+hash+summary.
- R7: cleanup after archiving. R12: reclaim with deferred consumer, idempotent second reclaim.
- R8: context pack with absolute SKILL.md path. R9: re-dispatch inheriting the note.
- R10: work history on with `<ts>` lines, monthly compression. R11: code-index on for src only, exclusions honoured.
- Observability: plan line, `task=` transitions, dispatcher-computed duration, done/total.