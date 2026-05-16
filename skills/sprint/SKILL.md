---
name: sprint
description: Full-cycle dev team: build + review + QA in one pass. Triggers on "/sprint", "do the whole thing", "build and test", "implement and review", "full cycle", "build review and test". Runs three sequential phases — parallel build (tech lead → backend + frontend), parallel review (code quality + security + performance), parallel QA (test writer + QA engineer) — and produces a single SPRINT_REPORT.md with build output, review findings, and test results.
---

# Sprint — Build + Review + QA in One Pass

This skill runs the full development cycle for a feature without stopping between phases. Build it, review it, test it — one command, one report.

## When the user invokes this skill

Ask for the feature if not provided: "What are we building this sprint?"

Read `BLUEPRINT.md` if it exists. Scan the codebase briefly (`find . -type f | head -40`) to understand the stack and conventions.

---

## Phase 1 — Build

Create team `sprint-<feature-slug>`.

### Step 1a: Contract definition (wait for completion)

Spawn **tech-lead**:

```
You are a tech lead defining implementation contracts before coding begins.

Feature: <feature description>
Codebase context: <directory structure + relevant files>
Blueprint: <BLUEPRINT.md relevant section if available>

Define:
- API endpoints (method, path, request/response shapes)
- Data model changes
- Frontend components needed and what data they require
- Shared types both sides must agree on
- Out of scope for this session
- Done checklist (5–8 checkboxes)
```

### Step 1b: Parallel implementation (wait for both)

Spawn **backend-dev** and **frontend-dev** in parallel with the contracts.

**backend-dev**:
```
Implement the backend contract. Follow all existing code conventions.
After implementing: run the build and tests. Report files changed, what was built, any deviations flagged as [DEVIATION].
Contracts: <tech-lead output>
Relevant files: <backend source>
```

**frontend-dev**:
```
Implement the frontend contract. Match existing UI patterns exactly.
After implementing: verify no TypeScript/lint errors. Report files changed, components built, any deviations flagged as [DEVIATION].
Contracts: <tech-lead output>
Relevant files: <frontend source>
```

Collect their reports. Note any `[DEVIATION]` flags. Run a final build to confirm compilation.

---

## Phase 2 — Review

Using the list of files changed in Phase 1, get the diff: `git diff HEAD`.

Spawn these three reviewers **in parallel**:

**code-reviewer**:
```
Senior code quality review. Focus: correctness, naming, complexity, duplication, error handling, type safety, dead code, test coverage. Categorise findings as Critical / Recommended / Minor.
Diff: <git diff output>
```

**security-auditor**:
```
Security review only. Check for: injection, auth gaps, missing input validation, XSS, hardcoded secrets, IDOR, weak crypto, dependency risks. Categorise as Critical / High / Medium / Low.
Diff: <git diff output>
```

**performance-analyst**:
```
Performance review only. Check for: N+1 queries, missing indexes, unbounded queries, memory leaks, blocking operations, unnecessary computation in hot paths, bundle size impact, missing caching.
Diff: <git diff output>
```

Collect all findings. Count blockers (Critical/High).

---

## Phase 3 — QA

### Step 3a: Test strategy (wait for completion)

Spawn **test-strategist**:
```
Create a focused test strategy for this feature. List: happy path scenarios, edge cases, error paths, integration points. Mark each P0/P1/P2. Identify what needs automated tests vs manual verification.
Feature: <description>
Files changed: <list from Phase 1>
```

### Step 3b: Parallel test execution (wait for both)

Spawn **test-writer** and **qa-engineer** in parallel:

**test-writer**:
```
Write P0 and P1 automated tests following existing test patterns exactly.
Run the test suite after writing. Report: tests written, pass/fail counts, any failures.
Strategy: <test-strategist output>
Source files: <relevant changed files>
Test examples: <1–2 existing test files>
```

**qa-engineer**:
```
Produce a manual QA checklist: setup steps, happy path, edge cases, error scenarios, permissions check, regression items (3–5 existing features that might be affected). Each item: checkbox + expected result.
Strategy: <test-strategist output>
Feature: <description>
```

---

## Final Report

Produce `SPRINT_REPORT.md`:

```markdown
# Sprint Report: <Feature Name>

**Date**: <today>
**Status**: <READY / CONDITIONAL / BLOCKED>

---

## What Was Built
<bullet list of files created/modified with one-line description each>

## Review Findings
**Blockers**: <count> | **Recommended**: <count> | **Minor**: <count>

### Must Fix Before Merge
<all Critical/High findings from all reviewers, deduplicated>

### Recommended
<Recommended/Medium findings>

## Test Results
Automated: <n written>, <n passing>, <n failing>

### Failing Tests
<list if any>

## Manual QA Checklist
<full checklist from qa-engineer>

---

## Verdict
- [ ] Build passes
- [ ] No Critical/High review findings (or all acknowledged)
- [ ] All P0 automated tests pass
- [ ] Manual QA checklist complete

**Ready to merge?** <Yes / No — reason>

## Deviations from Contracts
<any [DEVIATION] flags from build phase, and whether they caused integration issues>
```

Tell the user: build status, number of review blockers, test results, and whether this is ready to merge or what needs fixing first.

---

## Cleanup

Shut down all team members gracefully.
