# seat-protocol-skill

A general seat-based collaboration protocol for running several expert agents in parallel on one repo. Independent of project, domain and operating system. Also published under the alias **multi-agent-protocol**.

[![Conformance](https://github.com/elvuel/seat-protocol-skill/actions/workflows/conformance.yml/badge.svg)](https://github.com/elvuel/seat-protocol-skill/actions/workflows/conformance.yml)
![Platforms](https://img.shields.io/badge/platforms-windows%20%7C%20macOS%20%7C%20linux-blue)
![Impls](https://img.shields.io/badge/impls-Python3-informational)

A **seat** is one independently working expert agent. A **dispatcher** opens seats, assigns write domains, watches heartbeats, and closes each seat against a checklist. The protocol exists so that parallel work does not collide on files, bloat context, fill the disk with temp files, or lose a seat's progress on restart.

## File roles

- [SKILL.md](SKILL.md) — runtime rules. Goes into the agent's context.
- [WHY.md](WHY.md) — the argument, for humans. Not loaded into context.
- [docs/qa-reports/](docs/qa-reports/) — DRILL-style QA reports from past rounds.
- [impl/python/seattemp.py](impl/python/seattemp.py) — the reclaim runner behind rule 12 (`ref` / `gc` / `janitor` / `history`).
- [tests/conformance.py](tests/conformance.py) — behavioural suite for the reclaim invariants; CI runs it on ubuntu / macos / windows.

Five per-seat observability dimensions are spec'd, not code'd: plan (rule 2 `plan:` line), task states (rule 3 `task=` hb lines), and the closing record in `docs/seat-progress.md` (rule 5) carrying round, seat, duration, done/total, outcome and hash. Duration is computed by the dispatcher from the seat's first and last hb timestamp, and degrades to `-` rather than to a wrong number.

This skill supersedes `seat-temp-hygiene`: its N1–N14 are carried by rule 12 and by `impl/`, its invariants by `tests/conformance.py`, its CLI by the runner above. There is no separate skill name.

Revision discipline: a change to a reclaim invariant must ship with a falsification scenario; a prose change that does not touch the suite does not ship; changing the runner's contract downgrades every platform's verified status until CI is green again.

## Install & usage

**Fastest: let the harness do it.** Paste one line into your agent:

> Install the skill from `github.com/elvuel/seat-protocol-skill` into this project's skill directory for you (Claude Code: `.claude/skills/seat-protocol/`; other harnesses: see the roots below), copy `SKILL.md` and, if you want reclaim, `impl/python/seattemp.py`, then tell me the path you wrote to.

**Skill roots**: Codex `~/.codex/skills/seat-protocol/SKILL.md`; Claude Code `~/.claude/skills/seat-protocol/SKILL.md`; project level, paste the rules into the repo's `AGENTS.md`. Swap `~/.claude` for `~/.codex` on Codex.

**By hand**:

```bash
git clone https://github.com/elvuel/seat-protocol-skill.git
mkdir -p ~/.claude/skills/seat-protocol
cp seat-protocol-skill/SKILL.md ~/.claude/skills/seat-protocol/
```

Or fetch the single file without cloning — rule 12's runner then lives outside the install, and reclaim falls back to hand-writing `<seat-tmp>/ledger.json`:

```bash
mkdir -p ~/.claude/skills/seat-protocol
curl -fsSL https://raw.githubusercontent.com/elvuel/seat-protocol-skill/main/SKILL.md \
  -o ~/.claude/skills/seat-protocol/SKILL.md
```

Skills are installed per machine and are not distributed with the repo. A skill is usually loaded only in the agent that invokes it, so **subagents cannot read it** — the dispatcher's context pack must therefore carry an absolute path to `SKILL.md`, never a bare filename.

**Optional code index**: if the write domain contains code, an index tool such as [codebase-memory-mcp](https://github.com/DeusData/codebase-memory-mcp) is recommended. Advisory, never a gate: with no tool the protocol falls back to `git diff`. Stored as `code-index on|off` in `.seat-protocol.md`, asked about once.

**Conversational use**: name the skill, then state the request in plain language.

> You: "use seat-protocol — open three seats for the cache work, one per write domain, and keep the temp root off the system drive."
> Agent: resolves placeholders, writes `.seat-protocol.md` and `domains.md`, sends three context packs.

> You: "the api-cache seat is done; close it."
> Agent: walks the checklist in order, archives, reclaims by rule 12 with the live-seat list.

> You: "C: is full again — is it seat temp dirs piling up?"
> Agent: lists `seat-<seat>/` dirs against the ledger, reports orphans, runs `janitor -SweepOrphans` if needed.

**As a CLI directly**: the reclaim runner needs nothing installed.

```
python impl/python/seattemp.py ref  -Seat build -Dir ./work/tmp/build
python impl/python/seattemp.py ref  -Seat build -Consumer test
python impl/python/seattemp.py gc   -Seat build -RunningSeats test   # test live → keep
python impl/python/seattemp.py gc   -Seat build                      # test gone → reclaim
```

## Quick start

1. **Preconditions.** Run the four checks in SKILL.md (git present, repo has a HEAD, `.seat-tmp/` ignored). Any failure means do not open a seat.
2. **First use.** If `.seat-protocol.md` does not exist, ask once: temp directory branch, work history on/off. Persist the answers.
3. **Open a seat.** Resolve the placeholders once (repo root, temp path, round, prefix), write `domains.md`, and send the context pack.
4. **Seat works.** Spec-first note, event-driven heartbeat, incremental diff reads, commit after its criteria pass.
5. **Close the seat.** Walk the dispatcher checklist in order. The last seat of the round also does the project-level closing.

## Context pack example

```
round 12 | seat api-cache | protocol: read D:/repos/svc/.claude/skills/seat-protocol/SKILL.md rules 1-11 first, reply "read: yes"
repo D:/repos/svc | branch next | write-domain src/cache/*,tests/cache/* | criteria machine: pytest tests/cache
commit-prefix r12 | heartbeat N=3 | death-threshold 5m | temp-dir D:/repos/svc/.seat-tmp | history off
retain-rounds 20 | code-index on | constraints 3 deps | adjacent-commit 9f3c1ab | do-not-touch src/db/*
```

Round-level fields are sent once per round; the seat pack carries only the differences.

## Seat lifecycle example

```
# seat opens
write  .seat-tmp/api-cache.notes.md        # spec + decisions, first line "still-referenced: ..."
write  .seat-tmp/api-cache.hb              # phase=coding, on phase change and every N tool calls
read   git diff 9f3c1ab -- src/cache/*     # incremental, not full re-reads
write  .seat-tmp/api-cache.diff            # overwrite-style, before committing
commit git add src/cache/a.py tests/cache/t.py && git commit -m "r12/api-cache: add cache eviction"
# seat leaves
report changed files + commit hash
```

## Dispatcher closing example

```
0. four preconditions pass
1. against domains.md: commit touches only src/cache/*, message contains api-cache
2. archive .seat-tmp/api-cache.diff and .notes.md to docs/seat-diffs/12/api-cache.*
3. append "2026-12-24T10:14:02+0800 12 api-cache 412 3/3 pass add cache eviction — 9f3c1ab" to docs/seat-progress.md
4. delete the seat's .hb and logs; .diff and .notes already archived
5. work-history exit line unique and matching (skipped, history off)
6. terminate: subagent confirmed returned
```

Project-level closing (last seat): pairwise-compare `domains.md` for overlaps, run the merged-state criterion, delete the temp directory, rotate `seat-diffs` and `seat-log`.

## Line protocol

Every protocol file is UTF-8 without BOM, LF, append-only. Timestamps are `date +%Y-%m-%dT%H:%M:%S%z`. Shared files (`domains.md`, seat-log) are appended by shell only — an editing tool reads the whole file and writes it back, so two seats editing at once lose lines.

## Troubleshooting

- **Seat never writes heartbeats.** Agents have no clock; the heartbeat is event-driven. If a seat is idle between tool calls it simply has nothing to report — raise the death threshold rather than lowering N.
- **`git diff` fails with `bad revision`.** The repo has no commit. The second precondition check creates an empty baseline for this.
- **Subagent replies "read: yes" but ignores the rules.** The pointer was a bare filename. Send the absolute path.
- **Index answers look stale.** The index reflects committed HEAD. Uncommitted edits are invisible to it; read your own write domain from files.