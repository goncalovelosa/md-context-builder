# Built-In Tooling to Check First

Claude Code ships commands that overlap parts of this workflow. Use them, then audit the result.

| Command | What it does | Where this skill still adds value |
| --- | --- | --- |
| `/init` | Generates a starting CLAUDE.md; suggests improvements if one exists | Redundancy check, decision tree, progressive-disclosure migration |
| `/init` with `CLAUDE_CODE_NEW_INIT=1` | Interactive flow (CLAUDE.md, skills, hooks); reviewable proposal before writing | One source of truth — `/init` produces a snapshot, not a source |
| `/doctor prompt-audit` (v2.1.283+) | Audits CLAUDE.md, CLAUDE.local.md, AGENTS.md, rules, skills for stale/conflicting content; proposes edits only | Size targets, claim verification, deciding what moves where |
| `/memory` | Lists and edits memory files; toggles auto memory | — |
| `/context all` | Shows which memory files actually loaded | **Verify every setup you write — in a new session** |

`/init` writes to `CLAUDE.md`, and a new `CLAUDE.md` switches native `AGENTS.md` reading off. Move
its output into `AGENTS.md` afterwards. Against a symlink it writes through or replaces the link.

**Auto memory** (`~/.claude/projects/<project>/memory/`) is written by Claude, is machine-local and
is shared across worktrees of the same repo. It is not a substitute for CLAUDE.md and does not
travel with the repo — do not move team rules into it.

In a monorepo where ancestor CLAUDE.md files leak in, `claudeMdExcludes` in
`.claude/settings.local.json` skips them by glob.

