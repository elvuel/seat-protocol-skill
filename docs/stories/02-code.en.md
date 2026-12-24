# Story 02 — code target: cache eviction in a Python service

**Premise.** Repo `<repo>` (FastAPI service). Dispatcher opens round 21 with two seats: `cache-evict` (write domain `src/cache/*,tests/cache/*`) and `api-adapter` (`src/api/*`). Config `.seat-protocol.md`: temp in-repo branch `<repo>/.seat-tmp`, history on (ride), code-index on, heartbeat N=3, death-threshold 5m, retain-rounds 20.

## Prompts

**Dispatcher → harness agent** (open the round).

```
Use the seat-protocol skill. Round 21, repo <repo>, in-repo temp branch <repo>/.seat-tmp. Open two seats: cache-evict (write domain src/cache/*,tests/cache/*) and api-adapter (src/api/*). history ride, code-index on, heartbeat N=3, death-threshold 5m, retain-rounds 20. Append both domains shell-only to .seat-tmp/domains.md, then send each seat its pack.
```

**Dispatcher → each seat** (the verbatim pack; `api-adapter` swaps seat name, write-domain `src/api/*`, criteria `pytest tests/api`).

```
round 21 | seat cache-evict | protocol: read <repo>/.claude/skills/seat-protocol/SKILL.md rules 1-12 first, reply "read: yes"
repo <repo> | branch main | write-domain src/cache/*,tests/cache/* | criteria machine: pytest tests/cache
commit-prefix r21 | heartbeat N=3 | death-threshold 5m | temp-dir <repo>/.seat-tmp | history ride
retain-rounds 20 | code-index on | producers none | live-seats api-adapter | reclaim serialised
constraints no new deps | adjacent-commit 9f3c1ab | do-not-touch src/db/*
```

**Dispatcher → `cache-evict`** (cross-domain approval, written back and appended to its pack).

```
cross-domain: src/api/rates.py#evict_key read-only, approved by dispatcher 2026-12-24T09:05:00+0800 — read it, never write it.
```

**Dispatcher → `cache-evict`** (pause, then resume).

```
Hold: flaky fixture. Append 2026-12-24T09:34:00+0800 phase=paused to hb and stop.
Resume: continue from .seat-tmp/seat-cache-evict/notes.md; append 2026-12-24T09:36:05+0800 phase=coding.
```

**Dispatcher → `cache-evict`** (closing audit).

```
You are done. Archive diff and notes to docs/seat-diffs/21/cache-evict.*, compute dur and done/total from your hb, append docs/seat-progress.md, delete seat-cache-evict/, then gc with live-seats api-adapter.
```

**Dispatcher → harness agent** (re-dispatch after failure).

```
api-adapter failed: pytest tests/api red, import error on evict_key. No exit line. Re-dispatch as api-adapter2 inheriting .seat-tmp/seat-api-adapter/notes.md, write domain src/api/*, criteria machine: pytest tests/api.
```

## Round 21 timeline

**R1 — open (rules 1, 8).** Domains appended shell-only to `.seat-tmp/domains.md`:

```
cache-evict src/cache/*,tests/cache/*
api-adapter src/api/*
```

The context pack sent to `cache-evict` is the block above: absolute SKILL.md path, criteria, adjacent-commit.

**R2 — cross-domain request (rule 1).** `cache-evict` needs `evict_key()` exported from `src/api/rates.py`. It asks the dispatcher; approval is written back and appended to its pack: `cross-domain: src/api/rates.py#evict_key read-only, approved by dispatcher 2026-12-24T09:05:00+0800`.

**R3 — spec-first (rule 2).** `.seat-tmp/seat-cache-evict/notes.md`:

```
still-referenced: src/cache/store.py,src/api/rates.py
plan: c1 LRU eviction in store.py; c2 tests for eviction and hit-rate; c3 export evict_key hook
```

**R4 — heartbeats (rule 3).** `.seat-tmp/seat-cache-evict/hb`:

```
2026-12-24T09:06:10+0800 phase=read expect=2m
2026-12-24T09:14:02+0800 phase=coding task=c1:open
2026-12-24T09:21:47+0800 phase=coding task=c1:done
2026-12-24T09:22:03+0800 phase=coding task=c2:open
2026-12-24T09:31:15+0800 phase=test task=c2:done
2026-12-24T09:31:40+0800 phase=coding task=c3:open
2026-12-24T09:33:40+0800 phase=commit task=c3:done
```

**R5 — pause/resume.** The seat stalls on a flaky fixture: appends `2026-12-24T09:34:00+0800 phase=paused`, later resumes from the note with `2026-12-24T09:36:05+0800 phase=coding`, and closes with `2026-12-24T09:38:22+0800 phase=report`.

**R6 — incremental diff (rule 4).** Reads its own delta only: `git diff 9f3c1ab -- src/cache tests/cache`; writes overwrite-style to `.seat-tmp/seat-cache-evict/diff`.

**R7 — code-index (rule 11).** Before reading `src/api/rates.py` it checks `index_status`: indexed at 08:50, which **predates** adjacent-commit 9f3c1ab (09:00) — invalid, so it falls back to rule 4's diff for that file.

**R8 — commit-after-pass (rule 5).** `pytest tests/cache` green (machine-checkable tier), then staging check:

```
git add src/cache/store.py tests/cache/test_evict.py   # rates.py was approved read-only, not staged
git diff --cached --name-only
git commit -m "r21/cache-evict: add LRU cache eviction"
```

**R9 — close (rules 6, 7, 12).** Dispatcher archives to `docs/seat-diffs/21/cache-evict.diff` and `.notes.md`, then queries the archived note's `plan:` line for the task count, computes duration from first/last hb (09:06:10→09:38:22 = 1932s) and done/total (3/3), appends to `docs/seat-progress.md`:

```
2026-12-24T09:39:02+0800 21 cache-evict 1932 3/3 pass add LRU cache eviction — 4c7e91b
```

Deletes `seat-cache-evict/`, then reclaims: `api-adapter` still references `src/api/rates.py`, so rule 12 defers — `seattemp.py gc -Seat cache-evict -RunningSeats api-adapter` is a no-op until api-adapter leaves.

**R10 — failure and re-dispatch (rule 9).** `api-adapter` fails: `pytest tests/api` red (import error on `evict_key`). No exit line; note handed to dispatcher, re-dispatched as `api-adapter2` inheriting `notes.md`.

**R11 — work history (rule 10).** `docs/seat-log/2026-12.md`:

```
2026-12-24T09:06:10+0800 start cache-evict start add LRU cache eviction
2026-12-24T09:39:02+0800 exit cache-evict exit pass docs/seat-diffs/21/cache-evict.diff
2026-12-24T09:12:44+0800 start api-adapter start wire evict_key into rates router
2026-12-24T09:48:10+0800 exit api-adapter exit fail pytest tests/api red
```

## Beats → rules

R1 rules 1+8 (isolation, absolute-path pack); R2 rule 1 (written cross-domain approval); R3 rule 2 (still-referenced/plan); R4–R5 rules 2–3 (hb, expect, task=, paused/resume); R6 rule 4; R7 rule 11 (freshness vs adjacent-commit, fallback); R8 rule 5 (machine tier, staged check, prefix message); R9 rules 5–7+12 (archive before cleanup, dispatcher-computed dur and done/total, deferred reclaim); R10 rule 9; R11 rule 10.