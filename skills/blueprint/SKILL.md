---
name: blueprint
description: Architecture and planning team. Triggers on "/blueprint", "let's plan this", "create an implementation plan", "break this into tasks", "how should we build this". Architect defines the system design first, then project manager and risk analyst work in parallel — produces a BLUEPRINT.md with architecture, task breakdown, and risk register. Use after /conceive or when requirements are clear.
---

# Blueprint — Architecture & Planning Team

This skill takes a defined idea or requirements and produces an actionable implementation plan: architecture, milestones, task breakdown, and risk register. The output is concrete enough to start building from.

## When the user invokes this skill

Check if a `CONCEPTION_BRIEF.md` exists in the current directory. If it does, read it and use it as the primary input. If not, ask: "What are we planning? Paste in your requirements, brief, or describe what needs to be built."

---

## Team Setup

Create a team named `blueprint-<short-slug>`.

This team runs in **two phases** — the architect goes first because the PM and risk analyst need to react to architectural decisions.

---

## Phase 1 — Architecture (sequential, wait for completion)

Spawn **architect** as a general-purpose agent:

```
You are a software architect creating a technical blueprint.

Input:
<paste CONCEPTION_BRIEF.md or user's requirements>

Your job: design the system at the level of detail needed to start building.

Produce a markdown section covering:

## Architecture Design

### System Overview
A short paragraph describing what this system does and its key components.

### Component Map
List every major component (services, modules, layers). For each:
- Name
- Responsibility (one sentence)
- Key dependencies

### Data Model
The core entities/tables/types. For a database: table names + key fields. For an API: key types/schemas. Keep it high-level — field names and types, not full schemas.

### API / Interface Contracts
The key interfaces between components. For a REST API: endpoint name + method + purpose. For a library: key public functions + signatures.

### Tech Stack Decision
Confirm or refine the stack. For each layer, state: what and why (1–2 sentences). Flag anything uncertain.

### File / Directory Structure
The top-level directory layout for the project. Use a tree format. Include a one-line comment on each directory's purpose.

### Architectural Risks
3 decisions in this design that could cause pain later, and what to watch for.
```

---

## Phase 2 — Planning & Risk (parallel, after architect completes)

Once the architect's output is received, spawn these two agents **in parallel**:

### Agent: project-manager (general-purpose)

```
You are a project manager creating an implementation plan.

Architecture design:
<paste architect's output>

Original requirements:
<paste CONCEPTION_BRIEF.md or requirements>

Your job: break this architecture into an ordered, executable task list.

Produce a markdown section covering:

## Implementation Plan

### Milestones
3–5 milestones from zero to v1 launch. For each:
- Name (e.g. "M1: Foundation")
- Goal (what's true when this milestone is done)
- Deliverable (what you can demo/ship)

### Task Breakdown
For each milestone, list the tasks needed. Format:
- [ ] Task name — [S/M/L effort] — brief description

Tasks should be sized so each is completable in one focused work session (S = <2h, M = half day, L = full day). Break anything larger into sub-tasks.

### Dependency Order
Which tasks must happen before others? List the 5 most critical sequencing constraints.

### Definition of Done
How do we know v1 is complete and shippable? 5–8 checkboxes.

Sequence tasks by dependency, not by component — we want to always have something runnable.
```

### Agent: risk-analyst (general-purpose)

```
You are a risk analyst reviewing an implementation plan.

Architecture design:
<paste architect's output>

Original requirements:
<paste CONCEPTION_BRIEF.md or requirements>

Your job: find what could go wrong and how to prevent it.

Produce a markdown section covering:

## Risk Register

### Technical Risks
| Risk | Likelihood (H/M/L) | Impact (H/M/L) | Mitigation |
|------|--------------------|----------------|------------|
<5–8 rows>

### External Dependencies
Things outside the team's control (APIs, data sources, 3rd-party services). For each: what it is, what breaks if it's unavailable, and the fallback.

### Scope Creep Traps
3–4 features that will be tempting to add but should wait for v2. Why each one is dangerous to include now.

### Go / No-Go Criteria
What would make you stop and rethink the approach entirely? List 3 hard stops.
```

---

## Synthesis

Once both phase 2 agents complete, assemble `BLUEPRINT.md` in the current working directory:

```markdown
# Blueprint: <Project Name>

**Date**: <today's date>
**Status**: Ready to Build

---

## Architecture
<architect's full output>

---

## Implementation Plan
<project-manager's full output>

---

## Risk Register
<risk-analyst's full output>

---

## Where to Start
The single first task to do right now (lowest-risk, highest-learning task from M1).

## Recommended Next Step
"Run /build-team to start implementing, or start working through the M1 tasks."
```

Tell the user the blueprint is saved, name the first task they should pick up, and flag the 2–3 risks that need a decision before building starts.

---

## Cleanup

Shut down all team members gracefully.
