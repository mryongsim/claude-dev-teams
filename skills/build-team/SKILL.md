---
name: build-team
description: Parallel feature development team. Triggers on "/build-team", "let's build this", "implement this feature", "code this up". Tech lead defines API contracts first, then backend and frontend developers implement simultaneously. Use when a feature has clear backend + frontend work, after /blueprint or when the task is well-defined.
---

# Build Team — Parallel Feature Development

This skill splits a feature into parallel workstreams so backend and frontend (or equivalent tracks) can be built simultaneously. A tech lead defines the contracts first so both sides agree on the interface before writing a line of code.

## When the user invokes this skill

Check if a `BLUEPRINT.md` exists — if so, read it for context. Ask for the specific feature or task to implement if not already clear: "What specifically are we building in this session?"

Look at the current codebase first (run a quick `find . -type f | head -40` and read the main config/package.json) so the agents have accurate context about the tech stack and conventions.

---

## Team Setup

Create a team named `build-<feature-slug>`.

This team runs in **two phases**.

---

## Phase 1 — Contract Definition (sequential, wait for completion)

Spawn **tech-lead** as a general-purpose agent:

```
You are a tech lead defining implementation contracts for a feature.

Feature to build: <feature description>

Codebase context:
<paste directory structure + relevant existing files>

Blueprint (if available):
<paste relevant section of BLUEPRINT.md>

Your job: define exactly what each workstream needs to build and how they connect, before any code is written.

Produce a contracts document covering:

## Implementation Contracts

### Feature Summary
One paragraph: what this feature does and what "done" looks like.

### Backend Contract
What the backend must deliver:
- API endpoints (method, path, request shape, response shape)
- Data model changes (new tables/fields or schema changes)
- Business logic responsibilities
- Error cases to handle

### Frontend Contract  
What the frontend must deliver:
- Components to build (name + purpose)
- State/data requirements (what data each component needs)
- API calls to make (which endpoints, when)
- User interactions to handle

### Shared Types / Interfaces
Any types/schemas/constants that both sides need to agree on upfront. Define them here precisely.

### Integration Points
How do the two sides connect? What does the frontend assume the backend returns? What does the backend assume about frontend calls?

### Out of Scope for This Session
What NOT to build in this pass — to stay focused.

### Done Checklist
5–8 checkboxes that together mean "this feature is complete and integrated".
```

---

## Phase 2 — Parallel Implementation (after contracts are defined)

Read the tech lead's contracts carefully. Then spawn **backend-dev** and **frontend-dev** in parallel in a single turn, passing them the contracts.

### Agent: backend-dev (general-purpose)

```
You are a backend developer implementing a feature.

Contracts document:
<paste tech-lead's contracts>

Codebase context:
<paste relevant backend files — server entry, routes, existing models>

Your responsibilities (backend contract section above):
- Implement the API endpoints
- Implement data model changes  
- Implement business logic
- Write or update relevant tests

Follow the existing code conventions exactly — same patterns, same style, same file structure.

After implementing:
1. Run the build to verify no TypeScript/compilation errors
2. Run tests to verify they pass
3. Report: files created/modified, endpoints implemented, any deviations from the contract and why

If you hit something unclear in the contracts, make a reasonable decision and flag it as [DEVIATION: reason].
```

### Agent: frontend-dev (general-purpose)

```
You are a frontend developer implementing a feature.

Contracts document:
<paste tech-lead's contracts>

Codebase context:
<paste relevant frontend files — main app, existing components, state management>

Your responsibilities (frontend contract section above):
- Build the required components
- Wire up API calls to the backend endpoints (use the contract shapes — backend may not be deployed yet, so use the contract as truth)
- Handle loading, error, and empty states
- Match existing UI patterns and style conventions

After implementing:
1. Verify no TypeScript/lint errors
2. Report: files created/modified, components built, any deviations from the contract and why

If you hit something unclear in the contracts, make a reasonable decision and flag it as [DEVIATION: reason].
```

---

## Integration Check

Once both agents complete, review their reports together:
- List any `[DEVIATION]` flags from either side and assess if they conflict
- If the backend and frontend deviated from each other's contracts, note the mismatch and resolve it inline or flag for the user
- Run the full build once more to confirm end-to-end compilation

Report to the user:
1. What was built (bulleted list of files/features)
2. Any contract deviations or integration issues found
3. What to test manually to verify the feature works end-to-end
4. Suggested next step: `/review-team` or `/qa-team`

---

## Cleanup

Shut down all team members gracefully.
