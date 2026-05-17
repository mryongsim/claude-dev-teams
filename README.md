# claude-dev-teams

A Claude Code plugin with multi-agent teams for the full software development lifecycle. Each skill spawns a coordinated team of specialist agents that work in parallel, then synthesise their outputs into a structured deliverable.

## Skills

| Command | Team | Output |
|---------|------|--------|
| `/conceive` | product analyst + tech scout + UX strategist | `CONCEPTION_BRIEF.md` |
| `/blueprint` | architect → PM + risk analyst | `BLUEPRINT.md` |
| `/build-team` | tech lead → backend dev + frontend dev | Working code |
| `/review-team` | code reviewer + security auditor + perf analyst | `REVIEW_REPORT.md` |
| `/qa-team` | test strategist → test writer + QA engineer | `QA_REPORT.md` |
| `/refactor` | analyst → refactorer + quality-checker | `REFACTOR_CHECKPOINT.md` (one chunk per iteration) |
| `/sprint` | all of the above in one pass | `SPRINT_REPORT.md` |

The typical flow through a project:

```
/conceive → /blueprint → /sprint (or /build-team → /review-team → /qa-team)
                                    ↓
                            /refactor (iterate as needed)
```

`/refactor` is iterative — run it as many times as you want to work through refactoring opportunities one safe chunk at a time.

---

## Installation

### Option 1 — Via settings.json (recommended)

Add to `~/.claude/settings.json`:

```json
{
  "extraKnownMarketplaces": {
    "dev-teams": {
      "source": {
        "source": "github",
        "repo": "mryongsim/claude-dev-teams"
      }
    }
  }
}
```

Reload Claude Code (VSCode: `Cmd+Shift+P` → "Developer: Reload Window"). The skills will be fetched from GitHub automatically.

### Option 2 — Clone locally

```bash
git clone https://github.com/mryongsim/claude-dev-teams ~/.claude/plugins/repos/dev-teams
```

Then reload Claude Code.

### Claude Desktop App

Open Settings → Customize → Personal plugins → `+` and point it at `~/.claude/plugins/repos/dev-teams`.

---

## Usage

### `/conceive` — Discovery & Conception

Use at the very start of a project when you have a rough idea.

```
/conceive
> I want to build a habit tracker that syncs across devices
```

Three agents run in parallel:
- **product-analyst** — requirements, user stories, acceptance criteria, success metrics
- **tech-scout** — feasibility, tech stack recommendation, complexity estimate
- **ux-strategist** — user flows, key screens, onboarding path

Produces `CONCEPTION_BRIEF.md` in your working directory.

---

### `/blueprint` — Architecture & Planning

Use after conceiving, when you're ready to plan the implementation.

```
/blueprint
```

Reads `CONCEPTION_BRIEF.md` if present. Runs in two phases:
1. **architect** defines the system design, data model, and API contracts
2. **project-manager** + **risk-analyst** work in parallel to produce tasks and risks

Produces `BLUEPRINT.md` with architecture, milestone breakdown, task list, and risk register.

---

### `/build-team` — Parallel Development

Use when you have a specific feature to implement with both backend and frontend work.

```
/build-team
> Implement the user authentication flow
```

Runs in two phases:
1. **tech-lead** defines API contracts and shared types
2. **backend-dev** + **frontend-dev** implement simultaneously

Runs the build at the end to verify compilation.

---

### `/review-team` — Multi-Angle Code Review

Use before merging. Reviews the current branch diff by default.

```
/review-team
```

Three reviewers look at the same code simultaneously:
- **code-reviewer** — correctness, naming, complexity, error handling, test coverage
- **security-auditor** — OWASP top 10, injection, auth gaps, secrets, input validation
- **performance-analyst** — N+1 queries, memory leaks, blocking operations, bundle size

Produces `REVIEW_REPORT.md` with findings prioritised as Critical / Recommended / Minor and a merge verdict.

---

### `/qa-team` — Testing & QA

Use after building a feature to get test coverage and a manual QA checklist.

```
/qa-team
> Test the authentication feature
```

Runs in two phases:
1. **test-strategist** defines the coverage plan (P0/P1/P2)
2. **test-writer** implements automated tests + **qa-engineer** produces manual scenarios in parallel

Runs the test suite and produces `QA_REPORT.md`.

---

### `/refactor` — Iterative Code Refactoring

Use when code quality could improve—duplication, large files, consolidatable types.

```
/refactor
```

Runs iteratively (one chunk per invocation):
1. **analyst** scans for opportunities, ranks by safety and impact
2. **refactorer** executes the #1 (safest) chunk — extract functions, consolidate types, remove duplication
3. **quality-checker** (if needed) diagnoses any build/test failures
4. Build + tests verify nothing broke

Each invocation produces `REFACTOR_CHECKPOINT.md` with before/after metrics. Run again for the next chunk.

The analyst identifies 10 opportunities ranked from safest to riskiest, so you can work through them methodically without risk.

---

### `/sprint` — Full Cycle in One Pass

Use when you want to build, review, and test in a single command.

```
/sprint
> Add CSV export to the reports page
```

Runs all three phases sequentially:
1. Build (tech lead → backend + frontend in parallel)
2. Review (code + security + performance in parallel)
3. QA (strategist → test writer + QA engineer in parallel)

Produces `SPRINT_REPORT.md` with build output, review findings, test results, and a "ready to merge?" verdict.

---

## Requirements

- Claude Code with agent teams enabled
- Add to your `~/.claude/settings.json`:
  ```json
  {
    "env": {
      "CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS": "1"
    }
  }
  ```

---

## Contributing

Skills live in `skills/<name>/SKILL.md`. To update a skill, edit the file and push:

```bash
git add -A && git commit -m "improve review-team security checks" && git push
```
