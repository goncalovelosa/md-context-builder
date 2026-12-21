# Troubleshooting

## Contents
- CLAUDE.md is too long
- Claude ignores my AGENTS.md
- Claude ignores my CLAUDE.md rules
- Path-specific rules not loading
- Import syntax not working

## Error: "CLAUDE.md is too long"

**Cause:** Root CLAUDE.md exceeds 60 lines or 2,500 tokens

**Solution:**

1. Identify task-specific sections (detailed patterns, API docs)
2. Move to reference files in `.claude/docs/`
3. Replace with `@path` import syntax
4. Keep only universally applicable information in root

## Error: "Claude ignores my AGENTS.md"

**Cause:** A `CLAUDE.md`, `.claude/CLAUDE.md` or `CLAUDE.local.md` in cwd **or an ancestor** takes
precedence, or the session has no native support (pre-v2.1.277, plugin disabled, first session
after upgrade).

**Solution:**

1. Run `/context all` in a new session — is `AGENTS.md` under **Memory files**?
2. List `CLAUDE*.md` from cwd up to `/`. If one exists, add `@AGENTS.md` to it, or set
   **Project instructions** to `claude-md-and-agents-md` (`/config`)
3. If `CLAUDE.md` must be committed: `git check-ignore -v --no-index CLAUDE.md` — a plain rule means
   uncommittable, add `!CLAUDE.md` to the repo `.gitignore`

See [agents-md-uniformity.md](agents-md-uniformity.md).

## Error: "Claude ignores my CLAUDE.md rules"

**Cause:** Information Claude can figure out from reading code, or conflicting instructions

**Solution:**

1. Remove self-evident practices ("write clean code")
2. Focus on non-obvious rules ("use pnpm not npm")
3. Check for conflicting rules across memory hierarchy
4. Ensure rules are specific to your project, not general advice

## Error: "Path-specific rules not loading"

**Cause:** Incorrect glob pattern in YAML frontmatter

**Solution:**

1. Verify glob pattern syntax (use `**/*.ts` not `**.ts`)
2. Test pattern with `find . -name "pattern"`
3. Ensure YAML frontmatter has correct `---` delimiters
4. Check file is in `.claude/rules/` directory

## Error: "Import syntax not working"

**Cause:** Path incorrect or inside code block

**Solution:**

1. Use relative paths from CLAUDE.md location
2. Ensure import is NOT inside code span or code block
3. Verify file exists at referenced path
4. Check for typos in @path syntax
