# Spec-Driven Development — Lean Solo + AI Process

**Purpose:** A repeatable process for taking an idea from 0 to a working MVP, solo, using GitHub Copilot as your build partner — without team-process overhead.

**Core principle:** Spec first, code second. The spec is the source of truth Copilot implements against — not vibes, not a half-remembered idea from three days ago.

---

## The Process (5 phases)

### Phase 0 — Idea Validation (before any spec gets written)
- One-sentence problem statement
- Who has this problem, and can you actually reach them
- What they use today instead (the thing you're replacing — spreadsheet, competitor, nothing)
- Gut check: would 3-5 real people in that niche say "yes, I'd use/pay for that"?
- If it fails this in under an hour, don't write a spec for it yet.

### Phase 1 — Scope Definition (→ `scope.md`)
- Lock the MVP boundary *before* writing the full spec.
- Adding scope while writing the spec is the #1 way solo builds stall out. Decide the boundary first, write inside it.

### Phase 2 — Spec Writing (→ `spec-template.md`)
- Fill out a copy of `spec-template.md` for this specific project.
- Includes: overview, user stories, data model, and — critically — **atomic technical tasks** decomposed from those user stories.
- **Atomic task** = something Copilot can implement in one focused session with no ambiguity left to resolve mid-build. "Add Firestore schema for transactions" is atomic. "Build the backend" is not.
- This matters specifically for Copilot: a well-specified atomic task = one tight prompt. A vague task = three follow-up prompts clarifying what you actually meant. That's the difference between using your credits efficiently and burning them on back-and-forth.

### Phase 3 — Task-by-Task Implementation
- Work the atomic task list in dependency order: data model → business logic → UI → integrations → polish.
- One Copilot session per task. If a task takes more than ~2-3 prompts to land, it wasn't atomic enough — stop, split it, continue.
- Commit after each completed task. Small commits mean a bad AI-generated chunk is a one-step revert, not an archaeology dig.

### Phase 4 — Manual Review Pass
- Solo means no second reviewer — so this step doesn't get to be optional, it has to be deliberate.
- Always re-check by hand anything touching money, dates, or security. These are the categories where a confidently-wrong AI output looks fine until it costs someone real money.

### Phase 5 — Ship Thin, Then Iterate
- Ship to your first 3-5 real users before building anything that isn't in `scope.md`.
- Every post-launch request becomes a new mini-spec (even a tiny one) — not a scope-creep patch bolted onto the existing code without a plan.

---

## Using Copilot Efficiently
- Front-load thinking into the spec, not the prompt. A well-specified atomic task needs fewer follow-ups than a vague one — that's the actual lever for credit efficiency, not "writing shorter prompts."
- Batch similar tasks (e.g., all CRUD endpoints for one entity) into one focused session instead of many small fragmented chats.
- Use Copilot Chat for planning/spec review; let inline completion handle well-scoped, low-ambiguity code. Don't spend premium requests on what autocomplete already does fine.

## When to Skip the Process
- Pure throwaway exploration ("is this even technically possible?") doesn't need a spec.
- Anything you intend to become real, sellable, or user-facing code does.
