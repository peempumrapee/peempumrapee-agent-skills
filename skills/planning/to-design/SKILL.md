---
name: to-design
description: Discuss requirements with the user and develop a design specification with use cases, architecture and sequence diagrams, and relevant API contracts. Use when turning requirements into a design or revising a design before implementation planning.
---

# To Design

Work with the user in the main conversation to turn requirements into a durable design that another session can understand. Use the applicable intent document when it exists; a clear authorized request or conversation can provide the intent without creating a separate file. Ask about material gaps rather than requiring an intent artifact.

## Ground and discuss

Inspect applicable project instructions, relevant code, existing designs, and domain documentation before asking questions. Distinguish existing behavior from proposed changes. When no repository is available, use the supplied context and label unverified technical assumptions.

**Proactive Clarification Phase:**
Do not move to the "Produce the spec" phase until all critical ambiguities are resolved. Act as a critical architect and perform a **Gap Analysis**:
- Compare the documented or conversational intent against the current codebase.
- Identify "hidden" dependencies or potential breaking changes.
- Surface contradictions between the requested feature and existing architecture.
- Ask focused, high-impact questions that force the user to define edge cases, failure modes, and security constraints.

Carry forward settled decisions and existing authorization without repeating approval questions. Keep a useful draft as the discussion progresses. Record unresolved questions explicitly rather than inventing answers.

## Clarification inputs

Collect relevant grill-me or grill-with-docs conclusions, glossary entries, ADRs, and resolved Wayfinder decisions. Link sources and preserve settled choices; reopen them only when new evidence exposes a conflict, explaining that conflict to the user. Carry unresolved questions into the spec and distinguish decision tickets from implementation work.

## Produce the spec

Default to one concise `design.md` containing the problem, goals and exclusions, decisions, relevant behavior and failure paths, and observable success criteria/validation. Add architecture, API contracts, deployment details, or diagrams only when they clarify a real requirement. Split the design into multiple files only when size, ownership, or an existing project convention warrants it; keep them consistent. Use stable headings or identifiers for orchestration notes to reference. Distinguish accepted choices from proposed alternatives and record material unresolved decisions without inventing answers.

## Save and hand off

Honor a user-specified destination or existing project design convention; otherwise save `docs/designs/[YYYYMMDD-HHMM]_[name]/design.md` in the target project. Revise the existing design in place when requirements or decisions change; preserve unrelated content and record material changes or unresolved questions. Do not write project artifacts into the skill installation directory. If the target project is ambiguous, establish it before saving.

In Plan Mode, keep the draft in the conversation and report its intended destination; write files only when the active mode permits. If asked for an in-chat output only, honor that choice.

Before handing off, check requirement coverage, consistency, and unresolved decisions. Return the spec link and any blockers. For orchestrated execution, the user can request `to-todo` to prepare or update concise orchestration notes; small clear tasks need no separate notes. This skill creates design artifacts; it does not start implementation, dispatch workers, or publish to a tracker. Existing domain-modeling, research, and prototype workflows may support a concrete need, but are not prerequisites.
