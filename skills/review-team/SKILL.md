---
name: review-team
description: Multi-angle code review team. Triggers on "/review-team", "review my changes", "review this PR", "full code review", "check before merge". Three specialists review the same diff simultaneously — code quality, security (OWASP), and performance — then produce a consolidated REVIEW_REPORT.md with prioritised findings. Use before merging significant changes.
---

# Review Team — Multi-Angle Code Review

Three specialists review the same code in parallel, each through a different lens. The result is a consolidated, prioritised report that surfaces issues a single reviewer would likely miss.

## When the user invokes this skill

Determine what to review:
1. If on a git branch: run `git diff main...HEAD` to get the full diff. If that's empty, try `git diff HEAD~1`.
2. If the user specifies files or a PR number, use those.
3. If unclear, ask: "What should I review? (current branch diff, specific files, or a PR number?)"

Read the diff or files before spawning agents. If the diff is large (>500 lines), summarise what areas are changed so the agents have context.

---

## Team Setup

Create a team named `review-<timestamp-or-branch-slug>`.

Spawn all three reviewers **in parallel** in a single turn — they all get the same code.

---

### Agent 1 — code-reviewer (general-purpose)

```
You are a senior software engineer doing a code quality review.

Code to review:
<paste the full diff or file contents>

Context (tech stack, what this change is meant to do):
<paste brief context>

Focus: code quality, maintainability, and correctness. You are NOT responsible for security or performance — another reviewer handles those.

Review for:
- Correctness: does the code do what it claims? Are there logic errors or edge cases missed?
- Naming: are variables, functions, and types named clearly and consistently?
- Complexity: are there functions over 50 lines, deeply nested conditionals, or unclear control flow?
- Duplication: is logic being repeated that should be extracted?
- Error handling: are errors handled at the right level? Are there silent failures?
- Type safety: are there any `any` types, unsafe casts, or missing type checks?
- Dead code: anything added that isn't used?
- Tests: does the change have adequate test coverage? Are the tests testing the right things?

Format your findings as:

## Code Quality Review

### Critical (must fix before merge)
<numbered list — each item: file:line — issue — why it matters — suggested fix>

### Recommended (should fix)
<numbered list — same format>

### Minor (consider fixing)
<numbered list — same format>

### Positives
<2–3 things done well — this matters for morale and learning>

### Summary
One paragraph: overall assessment and readiness to merge.
```

---

### Agent 2 — security-auditor (general-purpose)

```
You are a security engineer doing a security-focused code review.

Code to review:
<paste the full diff or file contents>

Context (tech stack, what this change is meant to do):
<paste brief context>

Focus: security vulnerabilities only. You are NOT responsible for code quality or performance.

Review for:
- Injection (SQL, command, LDAP, XPath, template injection)
- Authentication & authorisation gaps (missing auth checks, insecure session handling, privilege escalation)
- Input validation (user-supplied data reaching dangerous sinks without sanitisation)
- Output encoding (XSS, reflected content)
- Secrets & credentials (hardcoded keys, tokens, passwords — even in tests)
- Cryptography (weak algorithms, insecure randomness, improper key storage)
- IDOR / missing object-level authorisation
- Rate limiting & abuse vectors
- Dependency vulnerabilities (new packages added — flag any with known CVEs or unusual permissions)
- Error messages leaking internal detail

Format your findings as:

## Security Review

### Critical Vulnerabilities (block merge)
<numbered list — each item: file:line — vulnerability type — attack scenario — remediation>

### High Risk (fix before production)
<numbered list — same format>

### Medium Risk (fix in near-term)
<numbered list — same format>

### Low Risk / Informational
<numbered list — same format>

### Clean Areas
<explicitly note what was checked and found clean — gives confidence>

### Summary
One paragraph: security posture assessment and recommendation.
```

---

### Agent 3 — performance-analyst (general-purpose)

```
You are a performance engineer doing a performance-focused code review.

Code to review:
<paste the full diff or file contents>

Context (tech stack, what this change is meant to do):
<paste brief context>

Focus: performance and resource efficiency only. You are NOT responsible for code quality or security.

Review for:
- N+1 query patterns (loops that trigger database calls)
- Missing database indexes for new query patterns
- Unbounded queries (no pagination, no LIMIT)
- Memory leaks (event listeners not cleaned up, closures holding references, growing caches)
- Synchronous operations blocking the event loop (in Node.js/async contexts)
- Unnecessary computation in hot paths (inside loops, render functions, request handlers)
- Bundle size impact (new dependencies added to frontend — are they tree-shakeable? Are they large?)
- Caching opportunities (repeated identical calls that could be memoised or cached)
- Over-fetching (fetching more data than needed from DB or API)

Format your findings as:

## Performance Review

### High Impact (significant user-visible degradation risk)
<numbered list — each item: file:line — issue — estimated impact — fix>

### Medium Impact (measurable but not critical)
<numbered list — same format>

### Low Impact / Good to Know
<numbered list — same format>

### Performance Positives
<things done well for performance>

### Summary
One paragraph: performance risk assessment.
```

---

## Synthesis

Once all three reviewers complete, produce a `REVIEW_REPORT.md` in the current directory:

```markdown
# Review Report

**Date**: <today>
**Branch / Diff**: <branch name or description>
**Reviewers**: code-reviewer, security-auditor, performance-analyst

---

## Action Required (Critical — Block Merge)
<All Critical/High findings from all three reviewers, deduplicated, sorted by severity>
<Format: [TYPE] file:line — issue — fix>

## Should Fix (Recommended)
<All Recommended/High-Risk findings — deduplicated>

## Nice to Fix (Minor / Low Risk)
<All Minor/Informational findings — deduplicated>

## Verdict
[ ] APPROVE — no blockers found
[ ] APPROVE WITH COMMENTS — minor issues only
[ ] REQUEST CHANGES — must address critical items before merge

Blocking issues: <count>
Recommended fixes: <count>
Minor notes: <count>

## Full Reports
<Append each reviewer's full output verbatim in collapsible sections>
```

Tell the user:
- The verdict and how many blockers exist
- The top 3 most important issues to fix
- Suggest next step: fix issues then re-run `/review-team`, or proceed to `/qa-team`

---

## Cleanup

Shut down all team members gracefully.
