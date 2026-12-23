---
name: to-intent
description: Guide the user through an interactive interview to define the objective, rationale, constraints, and anti-goals of a feature, producing a high-quality intent.md file to prevent agent drift.
---

# To Intent Skill

Use To Intent when the user wants to define or revise the objective, constraints, and success criteria of a feature, fix, or architectural change. Its purpose is to turn the request into a clear intent document. This prevents "agent drift" and ensures that subsequent design and implementation phases are grounded in a clear mission.

## Goal
Generate a high-quality `intent.md` file that serves as the "North Star" for the entire feature lifecycle.

## Process

### 1. Interactive Consulting (The Interview)
Use the request and existing project context first. Ask focused questions only where material gaps remain; when the intent is already clear, draft it directly without a mandatory interview. Consider:
- **The Core Objective:** What is the single most important outcome of this work?
- **The Rationale:** Why is this being done? What is the problem it solves?
- **Constraints:** Are there technical, business, or time constraints? (e.g., "must use X library", "cannot change Y API").
- **Anti-Goals:** What are we explicitly NOT doing? (e.g., "we are adding search, but NOT filters yet"). This is critical to prevent scope creep.
- **Definition of Done (DoD):** What are the specific, measurable conditions that must be true for this task to be considered complete?

### 2. Draft & Refine
Draft the intent from established facts and decisions. Surface unresolved material questions; do not require a separate confirmation round when the user has already provided clear authorization and requirements.

### 3. Finalize `intent.md`
Honor the user's destination or project convention; otherwise write `docs/intent/[YYYYMMDD-HHMM]_[feature-name].md`. When revising, update the existing intent in place and preserve unrelated content. In Plan Mode or when asked for chat-only output, defer writing.

## `intent.md` Template
The output file must follow this structure:

# Intent: [Feature Name]

## 🎯 Objective
[A one-sentence high-level goal]

## 💡 Rationale
[Why this is necessary and what problem it solves]

## 🛠 Constraints
- [Constraint 1]
- [Constraint 2]

## 🚫 Anti-Goals
- [What we are NOT doing]
- [What is out of scope]

## ✅ Definition of Done
- [ ] [Condition 1]
- [ ] [Condition 2]
- [ ] [Condition 3]

---

## Next Steps (The Hand-off)
Return the intent path and unresolved questions. Suggest `to-design` when design is useful; a small, clear task can proceed directly to implementation without mandatory design or orchestration notes.
