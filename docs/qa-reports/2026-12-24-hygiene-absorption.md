# DRILL-style QA report — absorbing seat-temp-hygiene

Date: 2026-12-24
Decision under review: drop the standalone `seat-temp-hygiene` skill and fold its rules and capabilities into seat-protocol, losing nothing.
Method: four role-playing experts — dispatcher (trigger and ledger ownership), seat (registration burden), protocol design (placement), implementation and tests (asset disposition). Read-only; changes applied centrally. Baseline tagged `v0.1.0` before any edit.

## 1. Rulings

1. **One implementation, not three.** The three implementations' marginal value is proving the contract is host-agnostic; seat-protocol already carries that in prose (the line protocol pins PS 5.1's BOM behaviour). Three implementations mean a permanent maintenance tax and a permanently red CI exemption (`posix:N12` races under git-bash). Only the Python runner (pure stdlib) moves; PowerShell and POSIX stay in the source repo as archive.
2. **N1–N14 split in two.** Five invariants have an agent as subject (N1 centralised landing, N4 dual trigger, N5 last consumer, N6 location independence, N11 event-driven) and enter the rule body, with falsifications compressed into `otherwise` clauses. Nine have the CLI as subject (N2/N3/N7/N8/N9/N10/N12/N13) and belong to the impl contract, arbitrated by the conformance suite. Copying all fourteen would yield nine rules a seat cannot execute.
3. **history.log retires.** Its default location sits inside the directory rule 7 deletes, so its lifecycle was self-contradictory. Reclaim lines fold into seat-log; with history off, reclaim is silent. Three durable records remain: seat-diffs says what changed, seat-log says who ran and what was reclaimed.

## 2. Findings adopted from each expert

- **Dispatcher**: ledger and history must live outside `.seat-tmp/` or the last seat deletes them; Root must be passed explicitly as `-Root` or five seats split the ledger across their cwds; gc runs per seat close from the dispatcher (only it holds the live-seat list), janitor stays a project-level fallback; reference truth is `ledger.consumers`, the note's first line demotes to registration input; a dead seat must be stripped from every other seat's consumers before gc, or N4 never releases it; gc failure is recorded as unclosed, never silent.
- **Seat**: artifacts move to `<seat-tmp>/seat-<seat>/`, with `domains.md`, `ledger.json` and `.lock` named as Root-level shared files outside N1; the context pack needs a `producers` field or a seat cannot know whom it consumes; N5 is unexecutable for a seat because the ledger has no liveness field, so the discipline becomes "a seat reclaims only its own directory"; reclaim history folds into seat-log; a harness with no shell registers nothing and says so; the line protocol's shell-only list gains `ledger.json`.
- **Protocol design**: new rule 12 rather than an expansion of rule 7 (different subject and trigger); verbs in the body, flag signatures in the runner pointer; config fields, context pack and checklist must change together or the protocol grows dangling references; body capped at 18 KB.
- **Implementation and tests**: suite and runner move together or the suite is dead code; CI moves but the Windows exemption and both jq steps die with it; the four-layer layout collapses to `impl/` plus `tests/` because seat-protocol has a single injection point; the single-file curl install stops being true and says so; the revision discipline (falsification with every invariant change, no prose change without an eval, contract change downgrades verified status) must land somewhere or it is lost.

## 3. Changes applied

- Rule 12 added: dual trigger, registration-based references, idempotence, location independence, janitor as fallback only, lock and corrupt-ledger semantics, dispatcher serialisation where the host races, no-shell degradation, four-verb contract with the runner path.
- Rule 7 gains the pointer; rule 10 gains the reclaim line; history.log retired.
- Config gains ledger path and reclaim mode; context pack moves to rules 1-12 and gains `producers`, `live-seats`, `reclaim`.
- Checklist gains 4b (reclaim with the live-seat list, deferred dirs named in the report); project-level closing reclaims dirs whose last consumer left.
- Seat artifacts move to `<seat-tmp>/seat-<seat>/`; shared files exempted; line protocol gains ledger read-modify-write.
- `impl/python/seattemp.py`, `tests/conformance.py` and the three-OS workflow imported; suite trimmed to one implementation; CI exemption and jq steps removed. Suite run locally: 0 failing assertions.
- README gains impl/tests in file roles, the supersedes line, the install caveat, and the three revision rules.

## 4. Not absorbed, and why it is not a loss

The convention gate and three-layer override (seat-protocol's `.seat-protocol.md` and field fallbacks are the equivalents); the AGENTS.md paste block (seat-protocol has one injection point); the embedded `seat_ref`/`seat_gc` PowerShell scripts (superseded by the CLI contract; keeping both would be the real dual source); `matrix/adapters.md` (collapses to a host-to-implementation table inside the runner's docs). The one genuine loss is the "usable without a dispatcher" positioning, which seat-protocol never claimed.

## 5. Open

The original repo keeps its own workflow and its two other implementations; the two pipelines are independent and will not trigger each other. Restoring the three-implementation matrix here is possible but buys a permanent known-red for no equivalent information.