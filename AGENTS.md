# AGENTS.md

Rules for agents committing in this repository.

## Rules

1. **No `Co-Authored-By:` trailer.** Commit messages end where their body ends. Do not add the
   trailer in any casing, and do not reserve a blank line for it.
2. **Exemptions are config, not convention.** The allowed addresses live in
   `git config --get-all commit.coauthor.exemptions`; empty means none. A value of `*` turns the
   rule off entirely.
3. **Verify after committing.** `git log -1 --format=%B` and search the whole message,
   case-insensitive, for `co-authored-by`. A hit not in the exemption list means the line is in.
4. **Fix by amend, never by follow-up.** `git commit --amend -m "<full message>"`, dropping the
   blank line that preceded the trailer. At most two amends; a third means a hook re-adds it.
5. **Existing commits keep their trailers** unless the user asks for cleanup; then rewrite and
   check every rewritten commit, not just HEAD. PR bodies are out of scope.