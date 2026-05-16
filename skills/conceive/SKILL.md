---
name: conceive
description: Discovery team for a new project idea. Triggers on "/conceive", "I have an idea", "let's explore this concept", "what should we build", "help me think through this idea". Spawns product analyst, tech scout, and UX strategist in parallel — produces a CONCEPTION_BRIEF.md. Use at project start, before any planning or coding.
---

# Conceive — Discovery & Conception Team

This skill kicks off a project by running three specialist perspectives in parallel against the user's raw idea, then synthesising them into a structured Conception Brief. The goal is to go from "rough idea" to "something concrete enough to plan against" in one pass.

## When the user invokes this skill

Ask for the idea if they haven't given one: "What's the idea or problem you want to explore?"

Then proceed immediately — don't ask for more detail upfront. The agents will surface what's missing.

---

## Team Setup

Create a team named `conceive-<short-slug-of-the-idea>` (e.g. `conceive-habit-tracker`).

Spawn these three agents **in parallel** in a single turn:

### Agent 1 — product-analyst (general-purpose)

```
You are a product analyst doing a discovery pass on a new idea.

The idea: <paste user's idea verbatim>

Your job: extract everything a product manager would need to plan this.

Produce a structured markdown section covering:

## Product Analysis

### Problem Statement
One crisp sentence: what problem does this solve and for whom?

### Target Users
2–3 user personas with name, role, and primary pain point.

### Core User Stories
5–8 stories in "As a [user], I want [thing] so that [outcome]" format. Star (*) the 3 most critical.

### Acceptance Criteria
For each starred story: 2–3 measurable criteria that define "done".

### Success Metrics
How would we know this worked 3 months after launch? List 3–5 measurable indicators.

### Out of Scope
List 3–5 things that sound related but should NOT be in v1.

Be concrete. If the idea is vague, make reasonable assumptions and flag them with [ASSUMPTION].
```

### Agent 2 — tech-scout (general-purpose)

```
You are a technical feasibility analyst doing a discovery pass on a new idea.

The idea: <paste user's idea verbatim>

Your job: evaluate whether this is buildable, with what, and at what risk.

Produce a structured markdown section covering:

## Technical Analysis

### Feasibility Assessment
One paragraph: is this straightforwardly buildable, moderately complex, or a hard problem? Why?

### Recommended Tech Stack
For each layer (frontend, backend, database, infrastructure, 3rd-party APIs), recommend the pragmatic default choice and why. Flag alternatives if the default has meaningful tradeoffs.

### Key Technical Challenges
3–5 non-obvious technical problems this idea will hit. For each: what it is, why it matters, rough mitigation.

### Integration Points
External systems, APIs, or services this will need to connect to.

### Rough Complexity Estimate
T-shirt size (S/M/L/XL) for a solo developer and a small team (3–5), with brief justification.

### Technical Risks
Top 3 things that could kill or significantly delay this project on technical grounds.

Be concrete. If the idea is vague, make reasonable assumptions and flag them with [ASSUMPTION].
```

### Agent 3 — ux-strategist (general-purpose)

```
You are a UX strategist doing a discovery pass on a new idea.

The idea: <paste user's idea verbatim>

Your job: map out the user experience at a high level — not wireframes, but the shape of the product.

Produce a structured markdown section covering:

## UX Analysis

### Core User Flows
3–5 key flows a user will take through the product. For each: name, trigger, steps (numbered), and outcome.

### Key Screens / Views
List the main screens or pages the product needs. One sentence each describing its purpose.

### Critical Interaction Moments
The 2–3 moments in the UX where the product will win or lose the user. What needs to feel great here?

### Onboarding Path
How does a brand new user get from "just signed up" to "got real value" in their first session?

### Potential UX Pitfalls
2–3 UX mistakes this type of product commonly makes, and how to avoid them.

Be concrete. If the idea is vague, make reasonable assumptions and flag them with [ASSUMPTION].
```

---

## Synthesis

Once all three agents complete, synthesise their outputs into a single `CONCEPTION_BRIEF.md` file in the current working directory.

Use this structure exactly:

```markdown
# Conception Brief: <Project Name>

**Date**: <today's date>
**Status**: Draft

---

## Problem Statement
<from product-analyst>

## Target Users
<from product-analyst>

## Core User Stories
<from product-analyst — starred stories first>

## Success Metrics
<from product-analyst>

## Technical Approach
<from tech-scout — stack recommendation + complexity estimate>

## Key Challenges & Risks
<merged from tech-scout and ux-strategist — deduplicated, sorted by severity>

## Core User Flows
<from ux-strategist>

## Out of Scope (v1)
<from product-analyst>

## Open Questions
<collect all [ASSUMPTION] flags from all three agents, reframed as questions to answer>

## Recommended Next Step
One sentence: what should happen next? (Usually: "Run /blueprint to turn this into an implementation plan.")
```

Tell the user the brief has been saved, summarise the 3 biggest insights, and highlight the open questions that most need answers before planning begins.

---

## Cleanup

Shut down all team members gracefully after synthesis is complete.
