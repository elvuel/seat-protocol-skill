# seat-protocol-skill

A general seat-based collaboration protocol, independent of project, domain and operating system.

## File roles

- [SKILL.md](SKILL.md) — runtime rules; goes into the agent's context.
- [WHY.md](WHY.md) — the argument, for humans; not loaded into context.
- [docs/qa-reports/](docs/qa-reports/) — DRILL-style QA reports from past rounds.

## Install

Copy SKILL.md into your harness's skill root, or paste its rules into the project's AGENTS.md:

- Codex: `~/.codex/skills/seat-protocol/`
- Claude Code: `~/.claude/skills/seat-protocol/`
- Project level: paste into the repo's AGENTS.md

Skills are installed per machine and are not distributed with the repo. A skill is usually loaded only in the agent that invokes it, so subagents cannot read it — the dispatcher's context pack must therefore carry an absolute path to SKILL.md.