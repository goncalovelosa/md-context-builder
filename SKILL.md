---
name: md-context-builder
description: Guides creation of CLAUDE.md and AGENTS.md context files and .claude/rules/ structure following progressive disclosure best practices, keeping one source of truth across Claude Code, Codex, Cursor and Copilot. Use when user asks to 'create CLAUDE.md', 'generate CLAUDE.md', 'update CLAUDE.md', 'audit documentation', 'set up .claude/rules', 'AGENTS.md and CLAUDE.md', 'keep agent instructions in sync', or mentions CLAUDE.md, AGENTS.md, project documentation setup, or AI assistant context files.
---

# MD Context Builder

Guides human authoring of `AGENTS.md` / `CLAUDE.md` context files and `.claude/rules/` structure
following progressive disclosure best practices.

## Use Cases

1. **New Project Setup** - Create a context file for a codebase without one
2. **Documentation Audit** - Review an existing context file against current best practices
3. **Structure Migration** - Convert a flat file into progressive disclosure (reference files,
   nested `AGENTS.md`, `.claude/rules/`)

## Workflow at a Glance

1. Analyze the codebase and existing context files (incl. ancestors)
2. Decide whether a context file is needed at all ("When to Skip")
3. Generate a DRAFT from the matching template
4. Create reference files / path-scoped rules for larger projects
5. **PROMPT HUMAN REVIEW** - tribal knowledge and verification
6. Verify it loads and travels

**Important:** Generated content is a STARTING POINT. Developer-written context files outperform
LLM-generated ones by ~7% relative (arxiv 2602.11988); neither absolute effect was statistically
significant. Draft, don't decide.

## When to Skip - Decision Tree

Context is not free: SkillsBench found roughly a fifth of tasks got *worse* with Skills attached.

1. **README.md has setup instructions?** → YES: skip setup section
2. **CONTRIBUTING.md exists?** → YES: skip workflow sections
3. **Standard framework, defaults?** (CRA, Next.js) → YES: skip or ultra-minimal
4. **Project < 10 files?** → YES: skip entirely
5. **Well-documented?** (docs/, wiki) → YES: ultra-minimal only

**Scoring:** 0-1 YES → standard · 2-3 → minimal · 4-5 → skip or ultra-minimal.
**Default:** when in doubt, generate LESS.

**Helps most for:** domain logic Claude won't know, non-standard architecture, "Is this
intentional?" decisions, complex build/deploy, past mistakes needing explicit rules.

**Rule of thumb:** If removing the file wouldn't cause Claude to make mistakes, it's not needed.

## ALWAYS / NEVER

### ALWAYS

- Target < 60 lines for the root context file (prefer 30-40)
- Prioritize PROCEDURAL knowledge (how-to) over DECLARATIVE (what-is)
- Capture "Is this intentional?" tribal knowledge
- Focus on what Claude CANNOT infer from code
- Mark the package manager as **IMPORTANT**
- Add rules when Claude fails at a task (failure-driven)
- Frame rules POSITIVELY when possible ("Use X" not "Don't use Y")
- Defer to existing linters/formatters

### NEVER

- Auto-generate an entire context file without human review
- Include information Claude can figure out from reading code
- Exceed 5,000 words in any single documentation file
- Write comprehensive overviews - focused content outperforms
- Prescribe style rules that conflict with existing linters
- Duplicate information across files
- Keep state (TODOs, changelogs, dated entries) in a rules file

## Multi-Agent Repos: AGENTS.md Is the Source

Cursor, Codex and Copilot read `AGENTS.md`. Claude Code reads it **natively since v2.1.277** — but
only when no `CLAUDE.md`, `.claude/CLAUDE.md` or `CLAUDE.local.md` exists in the working directory
**or any ancestor**; otherwise it reads the `CLAUDE.md` files only.

**Rule: `AGENTS.md` is the source. Never two real files.**

- Default: `AGENTS.md` only, no `CLAUDE.md`.
- Claude-only rules, an ancestor/local `CLAUDE.md`, or sessions without native support →
  `CLAUDE.md` containing `@AGENTS.md` plus the Claude-only section. A symlink still works.
- `@path` imports are Claude-only: in a shared `AGENTS.md` use markdown links.
- `/init` writes `CLAUDE.md`, which switches native `AGENTS.md` reading off.

Precedence table, settings, gitignore/worktree traps and Codex's nested-file behaviour:
[references/agents-md-uniformity.md](references/agents-md-uniformity.md). Read it before writing
any file in a repo that has, or should have, an `AGENTS.md`.

## Analysis Workflow

### 1. Check Existing Context Files

Check, in this order: `AGENTS.md` (root and nested) — if it exists it is the source; `CLAUDE.md`,
`.claude/CLAUDE.md`, `CLAUDE.local.md`, `.claude/rules/`; other agents' config (`.cursor/rules/`,
`.cursorrules`, `.github/copilot-instructions.md`, `.codex/`). If a file exists, offer an
incremental update, not a replacement.

**Then look up.** Walk from the launch directory to `/` and list every `CLAUDE.md` /
`CLAUDE.local.md`: they load at launch, cost every project below them, and **disable native
`AGENTS.md` reading** for the repo. See
[references/memory-hierarchy.md](references/memory-hierarchy.md) for the exits.

### 2. Determine Project Size

| Category       | File Count   | Structure                                            |
| -------------- | ------------ | ---------------------------------------------------- |
| Small          | < 50 files   | Single root file                                     |
| Medium         | 50-500 files | Root file + 2-3 reference files                      |
| Large/Monorepo | 500+ files   | Root file + docs/ + nested files or `.claude/rules/` |

### 3. Redundancy Check

LLM-generated files mostly repeat existing docs; with docs removed they help (+2.7%).

| Existing Docs         | Action                        |
| --------------------- | ----------------------------- |
| README + CONTRIBUTING | ULTRA-MINIMAL (tools only)    |
| README only           | Minimal (tools + non-obvious) |
| None                  | Standard                      |
| Existing context file | Incremental update            |

**Output:** documentation gap analysis.

### 4. Detect Tooling (highest value)

| Tool Type       | Detection Files | Example Output              |
| --------------- | --------------- | --------------------------- |
| Package Manager | lock files      | pnpm-lock.yaml → "Use pnpm" |
| Test Runner     | config files    | jest.config.js, pytest.ini  |
| Linter          | config files    | .eslintrc, ruff.toml        |
| Formatter       | config files    | .prettierrc, .black         |
| Build Tool      | config files    | vite.config.ts, turbo.json  |

Monorepo markers: `nx.json`, `turbo.json`, `lerna.json`, `workspaces` in `package.json`.
Map key directories (`src/`, `tests/`, `docs/`, `config/`) only to find Key Files — never document
the structure itself.

### 5. Analyze Git History

For repos with > 20 commits: [references/git-analysis.md](references/git-analysis.md).

### 6. Verify the Claims Already in the File

A false claim outlives a missing one — nothing goes red when a context file rots. Start from the
timestamp comment, then check every factual claim (paths, counts, versions, "currently"):

| Verdict          | Action                                                   |
| ---------------- | -------------------------------------------------------- |
| **True**         | Keep — but rewrite measured numbers durably or drop them |
| **False**        | Fix or delete now                                        |
| **Unverifiable** | Mark as unverified *in the file*                         |

## Generation Workflow

### 1. Select Template

| Template | Use when |
| --- | --- |
| [templates/ultra-minimal.md](templates/ultra-minimal.md) | README + CONTRIBUTING exist, or standard framework (~15-20 lines) |
| [templates/small-project.md](templates/small-project.md) | < 50 files, few docs (~40-60 lines) |
| [templates/medium-project.md](templates/medium-project.md) | 50-500 files (+ 2-3 reference files) |
| [templates/large-monorepo.md](templates/large-monorepo.md) | 500+ files (+ docs/, nested files/rules) |

Reference-file templates: [architecture.md](templates/architecture.md),
[development.md](templates/development.md), [service-template.md](templates/service-template.md).

### 2. Confirm Structure with User

Medium/large: which reference files, nested `AGENTS.md` vs `.claude/rules/`, architecture detail.

### 3. Generate the Root Draft

Write to `AGENTS.md` if the repo has (or should have) one; otherwise `CLAUDE.md`. Same content.

Add a one-line timestamp at the very top of the **source** file:

```markdown
<!-- Context file last updated: 2026-02-18T12:00:00Z -->
```

Sections, procedural-first:

1. **Package Manager** (**IMPORTANT**)
2. **Common Workflows** — procedural steps, the primary value
3. **Key Files** — 3-7 files
4. **Non-Obvious Knowledge** — tribal knowledge
5. **Do Not** — 2-5 critical rules, positively framed
6. **Learned Lessons** — placeholder for failure-driven rules
7. **Verification** — how to validate changes
8. **Progressive Disclosure links** — medium/large only

Exclude anything inferable: tech stack, entry points, structure overviews.
Good/bad examples: [references/effective-content.md](references/effective-content.md).

### 4. Create Reference Files (medium/large)

- `.claude/docs/architecture.md`, `.claude/docs/development.md` (medium)
- `.claude/docs/services/[service].md` (large)
- Path-scoped context: nested `AGENTS.md` on mixed-agent repos; `.claude/rules/` with `paths:`
  when Claude is the only agent — [references/path-specific-rules.md](references/path-specific-rules.md)

### 5. Link Them

- `CLAUDE.md` / Claude-only section: `@path` imports —
  [references/import-syntax.md](references/import-syntax.md)
- Shared `AGENTS.md`: ordinary markdown links, so every agent can follow them

Imports organize, they do **not** save context: imported files load at launch. Only nested files,
path-scoped rules and skills load lazily.

### 6. Prompt Human Review (REQUIRED)

Ask the user to:

1. Add "Is this intentional?" knowledge to Non-Obvious Knowledge
2. Verify the Common Workflows steps
3. Review / add Do Not rules

Optional format-on-edit hooks: [references/auto-formatting.md](references/auto-formatting.md).

## Token Budget

| Metric          | Target                            | Why                            |
| --------------- | --------------------------------- | ------------------------------ |
| Root file       | < 60 lines, < 2,500 tokens        | Loads every conversation       |
| Ancestor file   | tighter than a project file       | Paid by every project below it |
| Reference files | < 5,000 words, TOC if > 100 lines | Progressive disclosure limit   |

Official guidance is under 200 lines per file; this skill targets 30-60 because focused content
outperforms. Context files raise agent cost by 20%+ overall (no per-size figure published).
**If a line doesn't prevent a specific mistake, remove it.**

## Best Practices Checklist

### Loads and Travels

- [ ] Exactly one real source; any `CLAUDE.md` next to `AGENTS.md` is `@AGENTS.md` or a symlink
- [ ] No cwd/ancestor `CLAUDE.md` / `CLAUDE.local.md` silently switching `AGENTS.md` off
- [ ] **Loads:** `/context all`, in a new session, lists it under **Memory files**
- [ ] **Travels:** every context file is tracked (`git check-ignore -v --no-index`), incl.
      `.claude/rules/` and sparse worktrees
- [ ] Before a large cut: the file is under version control (say so if it isn't)

### Root File

- [ ] < 60 lines of content (blank lines and HTML comments don't count)
- [ ] Package manager marked **IMPORTANT**; "Do Not" section present
- [ ] Task-specific detail moved out, linked from root

### Path-Scoped Rules (if any)

- [ ] YAML frontmatter with `paths`; focused, single-purpose
- [ ] Damaging rules repeated in the root file (Codex won't descend)

## References — Read When

| File | Read when |
| --- | --- |
| [agents-md-uniformity.md](references/agents-md-uniformity.md) | Repo has/should have `AGENTS.md`; any multi-agent or gitignore question |
| [memory-hierarchy.md](references/memory-hierarchy.md) | Ancestor files, load order, `claudeMdExcludes`, auto memory |
| [effective-content.md](references/effective-content.md) | Writing or judging section content |
| [best-practices-2026.md](references/best-practices-2026.md) | Need the evidence behind a rule, or community patterns |
| [path-specific-rules.md](references/path-specific-rules.md) | Creating `.claude/rules/` |
| [import-syntax.md](references/import-syntax.md) | Writing `@path` imports |
| [git-analysis.md](references/git-analysis.md) | Incremental update from git history |
| [auto-formatting.md](references/auto-formatting.md) | Setting up format-on-edit hooks |
| [built-in-tooling.md](references/built-in-tooling.md) | Combining with `/init`, `/doctor prompt-audit`, `/memory`, `/context` |
| [examples.md](references/examples.md) | Worked create/audit/rules examples; validating effectiveness |
| [troubleshooting.md](references/troubleshooting.md) | A file isn't loading or is being ignored |
| [sources.md](references/sources.md) | Citing official docs or research |
