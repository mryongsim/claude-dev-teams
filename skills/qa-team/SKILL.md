---
name: qa-team
description: Testing and QA team. Triggers on "/qa-team", "write tests", "QA this", "test coverage", "find edge cases", "test the feature". Test strategist defines the coverage plan, then test writer implements automated tests and QA engineer produces a manual checklist in parallel — outputs a QA_REPORT.md. Use after /build-team or before shipping.
---

# QA Team — Testing & Quality Assurance

A test strategist defines the coverage plan first, then a test writer implements automated tests and a QA engineer maps manual scenarios in parallel. Together they cover unit tests, integration tests, and exploratory/edge-case testing.

## When the user invokes this skill

Identify what to test:
1. Read `BLUEPRINT.md` for feature context if it exists
2. Look at recent git changes: `git diff main...HEAD --name-only`
3. Read the relevant source files for the feature being tested
4. Ask if unclear: "What feature or area should we QA?"

---

## Team Setup

Create a team named `qa-<feature-slug>`.

Runs in **two phases** — strategy first, then parallel execution.

---

## Phase 1 — Test Strategy (sequential, wait for completion)

Spawn **test-strategist** as a general-purpose agent:

```
You are a QA lead creating a test strategy for a feature.

Feature / code to test:
<paste feature description + relevant source files>

Your job: define the full testing approach before any tests are written.

Produce a strategy document covering:

## Test Strategy

### Coverage Map
What needs to be tested? List every meaningful behaviour, edge case, and error path. Group by:
- Happy path (primary success scenarios)
- Edge cases (boundary conditions, empty states, large inputs)
- Error paths (invalid input, network failure, permission denied)
- Integration points (how this interacts with other parts of the system)

### Test Types Needed
For each area in the coverage map, specify: unit test, integration test, or manual test — and why.

### Test Priorities
Mark each coverage area as P0 (must have), P1 (should have), or P2 (nice to have).

### Testing Gaps
What can't be easily automated? What requires manual verification?

### Test Data Requirements
What data/fixtures/mocks are needed to run these tests?
```

---

## Phase 2 — Parallel Test Implementation

Once strategy is complete, spawn both agents **in parallel**:

### Agent: test-writer (general-purpose)

```
You are a developer writing automated tests.

Test strategy:
<paste test-strategist output>

Source code to test:
<paste relevant source files>

Existing test examples (for style/pattern reference):
<paste 1–2 existing test files if available>

Your job: implement the P0 and P1 automated tests (unit + integration).

Rules:
- Follow existing test patterns exactly — same test runner, same assertion style, same file structure
- Write tests that test behaviour, not implementation details
- Each test should have a clear name that reads like a specification: "should return 404 when user not found"
- No mocking unless absolutely necessary — prefer testing real behaviour
- Cover happy paths first, then error paths

After writing tests:
1. Run the test suite to verify they pass: <use the project's test command>
2. Report: how many tests written, pass/fail counts, any tests you couldn't get to pass and why
```

### Agent: qa-engineer (general-purpose)

```
You are a QA engineer creating a manual test checklist.

Test strategy:
<paste test-strategist output>

Feature description:
<paste feature description + relevant UI/API details>

Your job: produce a thorough manual QA checklist covering what automated tests can't verify.

Produce:

## Manual QA Checklist

### Setup
- [ ] Steps to get to a testable state (test account, data, environment)

### Happy Path
- [ ] <each step with expected result>

### Edge Cases
- [ ] <each scenario with expected result>

### Error Scenarios
- [ ] <each error case with expected result>

### Cross-cutting Concerns
- [ ] Permissions: test with user roles that should/shouldn't have access
- [ ] Responsiveness: test on mobile viewport if applicable
- [ ] Performance: does it feel fast under normal load?
- [ ] Accessibility: keyboard navigable? Screen reader friendly?

### Regression Check
- [ ] <list 3–5 existing features that could be broken by this change — and how to verify they still work>

### Sign-off Criteria
- [ ] All P0 manual tests pass
- [ ] No P0 automated tests failing
- [ ] Regression items verified
```

---

## Synthesis

Once both agents complete, produce `QA_REPORT.md`:

```markdown
# QA Report: <Feature Name>

**Date**: <today>
**Status**: <Pass / Fail / Partial>

## Automated Test Results
Tests written: <n>
Tests passing: <n>
Tests failing: <n> — <list failures>

## Coverage Summary
P0 scenarios covered: <n/total>
P1 scenarios covered: <n/total>
Known gaps: <list>

## Manual QA Checklist
<paste full checklist from qa-engineer>

## Verdict
[ ] READY — all P0 automated tests pass, manual checklist complete
[ ] CONDITIONAL — passing with known gaps: <list>
[ ] BLOCKED — failing tests: <list>

## Next Steps
<what needs to happen before this is considered fully tested>
```

Tell the user the test results summary, any failing tests, and whether the feature is ready to review/ship.

---

## Cleanup

Shut down all team members gracefully.
