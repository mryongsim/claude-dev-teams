---
name: refactor
description: Iterative code refactoring team. Triggers on "/refactor", "refactor this", "clean up the code", "extract these functions", "consolidate types", "reduce duplication". Analyzes opportunities, executes one safe chunk at a time with build+test verification, then checkpoints. Safe, measurable, one iteration per invocation.
---

# Refactor — Iterative Code Refactoring Team

This skill takes a codebase and refactors it methodically: identify opportunities, execute one small safe chunk, verify nothing broke, checkpoint, ask if you want more. Never attempts a full refactor in one pass.

## When to use

- After `/blueprint` or `/sprint` when code needs cleanup before shipping
- When you notice duplication or overly large files
- After a feature is complete but code quality could improve
- "Before refactoring would be nice but let's not spend a week on it"

## How it works

Each invocation does **one iteration**:

1. **Analyse** — scan the codebase for refactoring opportunities
2. **Pick one chunk** — select the smallest, safest piece to move first
3. **Execute** — make the change (extract, consolidate, remove duplication)
4. **Verify** — run build + tests to ensure nothing broke
5. **Checkpoint** — report what changed, show before/after metrics, ask for next steps

---

## Team Setup

Create team `refactor-<timestamp>`.

Spawn these three agents **in sequence** — each phase depends on the last:

### Phase 1 — Opportunity Analysis (wait for completion)

Spawn **refactoring-analyst**:

```
You are a refactoring analyst scanning a codebase for improvement opportunities.

Codebase context:
<paste the codebase structure: find . -type f -name "*.ts" -o -name "*.tsx" | head -30>

Your job: Identify the top 10 refactoring opportunities, ranked by safety (lowest-risk first) and impact (most cleanup).

Produce a markdown section covering:

## Refactoring Opportunities

For each opportunity:
- **Rank**: 1–10 (1 = safest, lowest risk)
- **Type**: (extract function / consolidate types / remove duplication / split file / extract component)
- **Location**: which file(s) and line numbers
- **Description**: what needs to change and why
- **Estimated effort**: S/M/L
- **Safety**: Low / Medium / High risk — why

Group by type. Mark P0 (must-do) vs P1 (nice-to-have).

Be concrete. Include line numbers and file paths. Don't be vague.
```

### Phase 2 — Chunk Selection & Planning (after analysis)

Once the analyst completes, you decide which chunk to execute. Pick the #1 opportunity (safest, highest impact).

Spawn **code-refactorer**:

```
You are a refactoring specialist executing a single, well-scoped refactoring task.

Opportunity to refactor:
<paste the analyst's #1 opportunity>

Current codebase state:
<paste relevant files from the location identified>

Your job: Execute THIS SINGLE CHUNK ONLY. Do not refactor anything else.

Steps:
1. Read the existing code carefully
2. Make the change (extract, consolidate, remove duplication)
3. Update all import paths and usages
4. Verify file sizes before/after
5. Report: files touched, lines changed, what was moved where

Follow all existing code conventions exactly — same naming, same patterns, same style.

After executing, I will run the build and tests. Be precise.
```

### Phase 3 — Verification (after refactorer completes)

Run the build and tests:

```bash
cd <project-root>
npm run build
npm run test:run
```

Capture:
- Build pass/fail (0 errors or list of errors)
- Test pass/fail (same count as before, or more)

### Phase 4 — Quality Check (optional, if needed)

If the refactorer introduced issues, spawn **quality-checker**:

```
The refactoring introduced these errors:
<paste build errors or failing tests>

Files touched:
<list of files>

Your job: identify why the refactoring broke something and suggest the fix.

Be surgical — one issue at a time. This is a diagnostic pass only.
```

---

## Checkpoint & Reporting

After verification succeeds, produce a `REFACTOR_CHECKPOINT.md`:

```markdown
# Refactor Checkpoint

**Iteration**: 1
**Date**: <today>
**Status**: ✅ Complete — ready for next chunk

## What Changed
<refactorer's report — files, lines, what moved where>

## Safety Check
- [ ] Build passes
- [ ] Tests pass (same count or more)
- [ ] No circular dependencies
- [ ] Backward compatibility preserved

## Metrics
| Metric | Before | After | Delta |
|--------|--------|-------|-------|
| Files | X | Y | ... |
| Lines in <file> | X | Y | ... |

## Next Opportunity
<analyst's #2 opportunity from the list>

## Ready for More?
Run `/refactor` again to continue with the next chunk, or ask the user: "Want me to continue to opportunity #2?"
```

Tell the user:
- ✅ What was refactored
- 📊 Before/after metrics
- ⏭️ What's next (opportunity #2)
- ❓ "Ready to continue, or review first?"

---

## Rules

- **One chunk per invocation** — don't chain chunks without checkpointing
- **Verify after every change** — run build + tests immediately
- **Smallest safe unit** — if a chunk is bigger than S, split it
- **Preserve behavior** — this is refactoring, not feature work
- **No performance optimizations** — save those for `/review-team`
- **If it breaks, stop** — fix the error and checkpoint. Don't keep going.

---

## What Counts as a Safe Chunk

| Chunk | Risk | Effort |
|-------|------|--------|
| Extract 3–5 cohesive helper functions | Low | S |
| Consolidate 2–3 tiny type files | Low | S |
| Remove unused exports | Low | S |
| Rename a private function consistently | Low | S |
| Extract a sub-component | Medium | M |
| Split one large file into 2–3 smaller ones | Medium | M |
| Remove duplicated UI patterns | Medium | M |
| Rearrange route handlers by concern | High | M |

Anything larger = split it.

---

## Cleanup

After each checkpoint, save the report and ask the user if they want another iteration.
