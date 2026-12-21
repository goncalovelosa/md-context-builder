# Examples and Validation

## Contents
- Example 1: Creating a context file for a new project
- Example 2: Auditing an existing CLAUDE.md / AGENTS.md
- Example 3: Setting up .claude/rules/
- Validation workflow and success criteria

## Example 1: Creating a Context File for a New Project

**User says:** "Create a CLAUDE.md for this Node.js project"

**Actions:**

1. Check for `AGENTS.md` and other agents' config; if present, it is the source
2. Detect project characteristics (package.json, src/ structure)
3. Count files to determine project size (small/medium/large)
4. Identify package manager (npm/yarn/pnpm)
5. Map key directories and entry points
6. Generate the draft using the small-project template, into `AGENTS.md` if that is the source
   (no `CLAUDE.md` unless Claude-only content or no native support)
7. Add timestamp comment for future incremental updates

**Result:** One context file (~40-50 lines) with commands, key files, and do-not rules.

## Example 2: Auditing Existing CLAUDE.md

**User says:** "Audit my CLAUDE.md for best practices"

**Actions:**

1. Read the existing context file, and check whether `AGENTS.md` and `CLAUDE.md` have diverged —
   or whether a `CLAUDE.md` (cwd or ancestor) silently disables native `AGENTS.md` reading
2. Walk up the tree — list what already loads before this file
3. **Verify every factual claim against the repo** — true / false / unverifiable
4. Flag state living in a rules file
5. Check line count against 60-line target
6. Verify token budget (< 2,500 tokens)
7. Check for missing sections (Do Not, Progressive Disclosure)
8. Validate @path syntax usage, and that the file is tracked
9. Identify opportunities for progressive disclosure
10. Generate audit report with specific recommendations

**Result:** Audit report listing issues found and suggested improvements.

## Example 3: Setting Up .claude/rules/

Only when Claude is the only agent on the repo — otherwise prefer nested `AGENTS.md`
([agents-md-uniformity.md](agents-md-uniformity.md)).

**User says:** "Set up .claude/rules/ for my TypeScript/Python monorepo"

**Actions:**

1. Analyze directory structure to identify file type boundaries
2. Create .claude/rules/ directory
3. Generate TypeScript rules with path scope `src/**/*.ts`
4. Generate Python rules with path scope `backend/**/*.py`
5. Create general.md for cross-cutting concerns
6. Add YAML frontmatter with glob patterns

**Result:**

```
.claude/rules/
├── typescript.md    # Scoped to src/**/*.ts
├── python.md        # Scoped to backend/**/*.py
└── general.md       # No scope (applies to all)
```

## Validation Workflow (Optional)

After generating CLAUDE.md, consider testing effectiveness:

1. **Identify a task** Claude previously struggled with
2. **Revert any changes** Claude made
3. **Start fresh session** with new CLAUDE.md
4. **Re-run the task** and compare results
5. **If no improvement:** CLAUDE.md may not have the right content

This "revert → re-run → verify" pattern ensures documentation actually helps.

## Success Criteria (Qualitative)

- A new team member understands the project in < 5 minutes
- Claude follows rules without repeated instruction
- Documentation stays current with codebase changes
