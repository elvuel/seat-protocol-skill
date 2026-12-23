# DRILL-style QA report — code index integration

Date: 2026-12-23
Idea under review: suggest (and default to) an index tool such as https://github.com/DeusData/codebase-memory-mcp when the repo or a seat's edits contain code, so seats refresh the index when finishing and new/running seats use the freshest index — complementing diff-based context increment.
Method: six role-playing experts. User side three (large-repo code seat, dispatcher, code-partial repo user), developer side three (protocol design, MCP integration and cost). Read-only; changes applied centrally.

## 1. Where the idea was right and where it was wrong

The value judgment holds: a code index belongs beside the diff as a second context channel. The mechanism does not. The tool's README states `auto_watch` defaults to true and watcher-driven re-indexing is incremental, so "a seat refreshes the index when it finishes" re-does work the watcher already did — five seats, five redundant calls, serialized by a per-project OS lock.

## 2. Convergent findings (hit by three or more experts independently)

1. **Trigger on the write domain, not the repo.** "Repo contains code" is true for almost every repo; a docs repo with three scripts would pay for an index it never queries. Rule 4 already scopes by write domain.
2. **The tool name does not go in the rule body.** It goes in the config (`code-index on|off`) and in one advisory precondition line. Naming a product in the rule breaks the protocol's own "independent of project, domain and OS" claim.
3. **Freshness must be checked, not assumed.** The idea says "use the latest index" without saying as of when. The anchor already exists: `adjacent-commit` in the context pack.
4. **Absent tool must have a written fallback.** Silent skip hides which seats used the index; an error stalls a seat. Fall back to `git diff` and note it.
5. **Placement is rule 4's neighbor, not a precondition.** Preconditions say "any failure means do not open"; an optional accelerator must not become a gate.

## 3. Findings only one expert raised, all adopted

- **The index reflects committed HEAD, not the working tree.** A seat that has edited but not committed is invisible to it; another seat querying that domain gets the pre-edit version. Rule: use the index for other seats' domains and historical code; read your own write domain from files.
- **Index identity is the resolved `<repo>` absolute path.** Under a worktree, the main checkout and the worktree are two trees; sharing one index makes symbol line numbers point at the other tree and quietly punches through write-domain isolation.
- **Exclude protocol artifacts from the index.** `.seat-tmp/`, `docs/seat-diffs/`, `docs/seat-log/` are text, not code; a "who calls this" query hitting a three-week-old archived diff is pure noise.
- **A seat's harness may not have the MCP tool at all.** Skills load only in the invoking agent; the same holds for MCP servers. So the dispatcher's closing refresh is a fallback, not redundancy.
- **`detect_changes` maps a git diff to affected symbols with blast radius** — usable for the merged-state criterion, but its cursor is snapshot-bound, so it must be called fresh, not cached.

## 4. Ruling on the one genuine disagreement

Dispatcher argued seats refresh best-effort after commit; the code-partial user argued seats never re-index and the dispatcher does it once at merged state. Ruled for the latter, strengthened by the watcher fact: per-seat refresh is not merely racy, it is redundant. Seats check freshness; the dispatcher refreshes only when the watcher is off.

## 5. Changes applied

`SKILL.md`:

- New rule 11, five sentences: write-domain trigger, index keyed by resolved repo path, HEAD-not-working-tree caveat, freshness check against `adjacent-commit` with rule-4 fallback, seats do not re-index, exclusion list, and "not an audit artifact".
- Advisory precondition: probe once per repo, write `code-index on|off`, print the install suggestion once at first use, never block seat-opening, gitignore `.codebase-memory/` if the tool persists into the repo.
- Config field list gains `code-index switch`; context pack gains a round-level `code-index <on|off>` token; template pointer updated to rules 1-11.
- Rule 4 now points at rule 11; project-level closing refreshes the index only when the watcher is off.
- Frontmatter gains the `code-index` trigger keyword.

## 6. Not applied

- `detect_changes` for the merged-state criterion: useful but optional, and the protocol is already ~11.6 KB. Left out rather than adding a sixth sentence.
- The idea's "default to it" as a hard default: kept as "use when configured and present", because a hard default would make an uninstalled repo un-openable.