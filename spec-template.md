# [Project Name] — Spec

> Copy this file per project. Fill in every section before writing code. See `spec.md` for the process this fits into.

## 1. Overview
- **Problem statement:** (1-2 sentences)
- **Target user:** (who, specifically — not "everyone")
- **Value prop:** (one sentence — what they get that they don't have today)

## 2. Scope Reference
- See this project's `scope.md` for in/out-of-scope boundaries. Don't duplicate that list here — if this spec drifts from scope.md, scope.md wins; go fix the mismatch before continuing.

## 3. User Stories
- As a [user], I want to [action], so that [benefit].
- (List every story needed for this MVP. If a story doesn't map to something in scope.md's "In Scope" list, it doesn't belong here yet.)

## 4. Data Model
- Entities, fields, relationships. A quick list is fine for MVP — full ER diagrams are a v2 problem.

## 5. Core Flows
- Step-by-step for each main user flow.
- Example shape: *Create transaction → auto-generate checklist → set reminders → mark tasks complete*

## 6. Atomic Technical Tasks
- Decomposed directly from the user stories above.
- Each task must be:
  - [ ] Independently implementable
  - [ ] Verifiable on its own (you can tell it's "done")
  - [ ] Completable in one focused Copilot session
- Format:
  - `[ ] Task name — one-line description — depends on: [task #s, or "none"]`

## 7. Non-Functional Notes
- Anything about performance, security, or compliance relevant to *this* project (e.g., HIPAA if touching patient data, data retention rules, rate limits).

## 8. Open Questions
- Anything still undecided. Don't let an open question block tasks that don't depend on it — keep building around it.
