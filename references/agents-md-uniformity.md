# One Source of Truth: AGENTS.md + CLAUDE.md

## Contents
- What Claude Code reads (native AGENTS.md, v2.1.277+)
- Pick the setup
- Does it travel? The gitignore trap
- `@path` imports do not travel
- Path-scoped context, uniformly (Claude vs Codex)
- Generating into an AGENTS.md repo
- `/init` and `/doctor`
- Audit checklist

Cursor, Codex and Copilot read `AGENTS.md`. Claude Code reads `CLAUDE.md` and, since **v2.1.277**,
also `AGENTS.md` natively — but only when no `CLAUDE.md` wins first. Two real files still diverge.

**Rule: `AGENTS.md` is the source. Never two real files.** `CLAUDE.md` is either absent or a
pointer (`@AGENTS.md` import / symlink).

## What Claude Code reads

Source: [Claude Code memory docs](https://code.claude.com/docs/en/memory#agents-md), default
**Project instructions** = `claude-md-or-agents-md`.

| Repo has | Claude reads |
| --- | --- |
| `AGENTS.md`, no `CLAUDE.md` / `.claude/CLAUDE.md` / `CLAUDE.local.md` in cwd **or above** | `AGENTS.md` |
| `AGENTS.md` + any of those three in cwd or above | `CLAUDE.md` files only |
| `CLAUDE.md` that imports `@AGENTS.md` | both, via the import |

- **Ancestors count.** A `CLAUDE.md` in a workspace folder above the repo silently switches the
  repo's `AGENTS.md` off. `~/.claude/CLAUDE.md`, managed `CLAUDE.md` and `.claude/rules/` do not count.
- **`CLAUDE.local.md` counts.** Adding one for personal notes stops `AGENTS.md` loading — unless
  **Project instructions** is `claude-md-and-agents-md` (`/config`, or `pluginConfigs` under
  `cc-plugin-agents-md@builtin` in user/managed settings; project settings are ignored).
- Nested `AGENTS.md` loads on demand when Claude reads a file in that directory and the directory
  has no `CLAUDE.md` of its own. `@path` imports inside `AGENTS.md` are expanded — for Claude only.
- **Not read:** `AGENTS.local.md`, `AGENTS.override.md`, anything under `.agents/`.
- **No native support** (CLAUDE.md only): versions before v2.1.277, the built-in plugin disabled
  via `/plugin`, sometimes the first session after upgrading. Before v2.1.281 also Bedrock /
  telemetry-off sessions.

## Pick the setup

| Setup | Use when |
| --- | --- |
| `AGENTS.md` only, no `CLAUDE.md` | Default. No Claude-only content, everyone on v2.1.277+. |
| `CLAUDE.md` = `@AGENTS.md` + Claude-only rules below | Claude-only content, an ancestor/local `CLAUDE.md` exists, or some sessions lack native support. |
| `ln -s AGENTS.md CLAUDE.md` | Legacy. Still works (read once), adds nothing over the two above. |

```markdown
@AGENTS.md

## Claude Code

Use plan mode for changes under `src/billing/`.
```

Claude Code skips an `AGENTS.md` it already loaded, so an import or symlink never doubles it.

Avoid: a `CLAUDE.md` that *tells* Claude in words to read `AGENTS.md` (only works if Claude decides
to open it), a `SessionStart` hook that prints `AGENTS.md` (double copy once native reading is on),
and `/import` (one-time copy → divergence).

On Windows a symlink needs Administrator or Developer Mode, and `core.symlinks=false` turns a
committed symlink into a text file. Prefer the import on mixed teams.

**Verify in a new session** — files are read at startup. Run `/context all` and check **Memory files**.

## Does it travel? The gitignore trap

A global gitignore carrying `CLAUDE.md` and `.claude/` (`core.excludesFile`) keeps a file working on
one machine and absent for teammates, CI agents and git worktrees (fresh checkouts). Check:

```bash
git check-ignore -v --no-index CLAUDE.md .claude/rules/x.md
```

- **No output, exit 1** → nothing is ignored. Good.
- **A rule starting with `!`** (e.g. `.gitignore:86:!CLAUDE.md`) → your re-include wins. Also good.
- **A plain rule** (e.g. `~/.gitignore_global:37:CLAUDE.md`) → uncommittable. Fix it, unless
  `git status` shows the file as modified (already tracked).

`--no-index` matters: without it a tracked file reports clean even when a rule matches.

Native `AGENTS.md` reading removes the bridge from this risk when no `CLAUDE.md` is needed — another
reason to default to `AGENTS.md` only. `.claude/rules/` and an import `CLAUDE.md` are still exposed.

**Worktrees.** A worktree receives only what the index carries. Copy hooks (worktrunk
`copy-ignored`) paper over it per machine and diverge. Tracked beats copied.

⚠️ **Sparse worktrees.** With `worktree.sparsePaths`, a tracked `.claude/rules/` is absent unless
`.claude` is in the sparse list.

Repo `.gitignore` overrides the global file:

```gitignore
!CLAUDE.md
!.claude/
.claude/*
!.claude/CLAUDE.md
!.claude/rules/
```

A committed symlink is git mode `120000` (`git ls-files -s CLAUDE.md`).

## `@path` imports do not travel

Cursor, Codex and Copilot read `@path` in `AGENTS.md` as literal text. In a shared `AGENTS.md`:

- Reference other docs as markdown links (`see [testing](docs/testing.md)`).
- Keep `@path` for the Claude-only section below an `@AGENTS.md` import.

## Path-scoped context, uniformly

| Mechanism | Granularity | Read by | Committable |
| --- | --- | --- | --- |
| `.claude/rules/` with `paths:` | glob | Claude only | needs gitignore surgery |
| Nested `AGENTS.md` | directory | Claude lazily (native); Codex only from its cwd up | yes |

A sibling `CLAUDE.md` next to a nested `AGENTS.md` is only needed where Claude lacks native support
— and if present it **replaces** that directory's `AGENTS.md` for Claude, so make it `@AGENTS.md`.

### The agents do not behave the same way

**Claude Code** loads a subdirectory's `AGENTS.md` / `CLAUDE.md` on demand, every file on the path
from the root down, not only the leaf.

**Codex does not.** It reads `AGENTS.md` from the git root **down to its cwd, and stops**. Started at
a repo root — where a worktree puts you — it sees the root file alone.

> "Starting at the project root (typically the Git root), Codex walks down to your current working
> directory." — [Codex docs](https://learn.chatgpt.com/docs/agent-configuration/agents-md)

Confirmed in `codex-rs/core/src/agents_md.rs` (_"We do not walk past the project root."_).

So a nested split is lazy for Claude and opt-in for Codex. The root file must then carry:

1. **A map**, as markdown links, so Codex can open the folder file.
2. **The few rules that cost real damage if missed**, one line each.

Skipping step 2 makes the split a regression for Codex.

### Codex has a byte budget

`project_doc_max_bytes` defaults to **32 KiB** for the whole chain; walking root-first, **the
deepest file is dropped first**, silently. Measure the deepest chain a contributor works in.

### Cursor and Copilot

Nested-file discovery **not verified here**. Check before relying on it.

Keep `.claude/rules/` for Claude-only mechanics (plan mode, hooks, permissions) or glob precision.

## Generating into an AGENTS.md repo

1. Write the draft to `AGENTS.md`.
2. Add `CLAUDE.md` only if the "Pick the setup" table calls for it; un-ignore it if needed.
3. Timestamp comment: one line. Claude Code strips block HTML comments; other agents may not.
4. Size target: under 60 lines, not the 200 the Claude Code docs allow.

Invert a CLAUDE.md-only repo: `git mv CLAUDE.md AGENTS.md`, then add an import only if needed.

## `/init` and `/doctor`

`/init` writes to `CLAUDE.md` — and a new `CLAUDE.md` switches native `AGENTS.md` reading off.
Move its output into `AGENTS.md` and delete or reduce `CLAUDE.md` to `@AGENTS.md`. Against a
symlink it writes through or replaces the link.

`/doctor prompt-audit` (v2.1.283+) audits `CLAUDE.md`, `CLAUDE.local.md`, `AGENTS.md`, rules and
skills for stale or conflicting content and only proposes edits. Use it as a second pass.

## Audit checklist

1. `AGENTS.md` + a real `CLAUDE.md` with different content → fold into `AGENTS.md`; `CLAUDE.md`
   becomes `@AGENTS.md` (+ Claude-only rules) or is deleted.
2. `CLAUDE.md` / `CLAUDE.local.md` in an **ancestor** or cwd → native `AGENTS.md` is off. Import it,
   or set `claude-md-and-agents-md`.
3. `CLAUDE.md` only, other agents in use → invert: rename to `AGENTS.md`.
4. Wording bridge ("read AGENTS.md") or `SessionStart` hook printing it → replace / remove.
5. Any context file untracked (`.claude/rules/`, import `CLAUDE.md`) → fix the ignore rule.
6. `@path` inside `AGENTS.md` → only Claude follows. Convert to markdown links.
7. `AGENTS.md` over ~60 lines → split by directory into nested `AGENTS.md`.
