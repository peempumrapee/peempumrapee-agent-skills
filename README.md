# Peem's Agent Skills

Personal coding-agent skills for @peempumrapee's work, supporting both [Pi](https://github.com/earendil-works/pi-coding-agent) and [OpenAI Codex](https://openai.com/codex/). Skills use the `SKILL.md` format and are organized by workflow area under `skills/`.

## Structure

```text
skills/
├── development/   # debugging, proof-of-concept, software-engineering
├── planning/      # describe, to-design, to-intent, to-todo
├── reviewing/     # review, validator, retro
├── productivity/  # second-brain
└── workflow/      # codex-orchestrator, pi-orchestrator, sdlc-guide
```

Pi and Codex discover skill files recursively, so skills may be grouped in these category directories. The skills described below are the project and engineering workflow set; this README does not catalog every skill directory.

## Project and engineering workflow skills

### Planning — `skills/planning/`

- `describe` — concise project overviews for codebase orientation and documentation
- `to-intent` — interview-driven intent documents covering goals, constraints, and anti-goals
- `to-design` — design specifications, diagrams, and API contracts
- `to-todo` — concise orchestration handoff notes in `todo.md`

### Development — `skills/development/`

- `software-engineering` — production implementation with test-first development where appropriate
- `debugging` — reproduce failures, identify root causes, and verify minimal fixes
- `proof-of-concept` — bounded experiments for technical feasibility

### Reviewing — `skills/reviewing/`

- `validator` — acceptance validation against intent, design, and observed behavior
- `review` — evidence-based, read-only code and design reviews
- `retro` — explicitly invoked retrospectives of Pi sessions and tmux runs; proposes agent, skill, and workflow improvements

### Workflow — `skills/workflow/`

- `sdlc-guide` — development lifecycle orientation, state tracking, and next-step guidance
- `pi-orchestrator` — supervised coordination of independent Pi sessions
- `codex-orchestrator` — supervised coordination of Codex sub-agents

The general workflow skills are intended for use with either agent; the orchestrator skills are agent-specific.

### Productivity — `skills/productivity/`

- `second-brain` — shared Obsidian memory: recall related knowledge, capture meaningful milestones, and handle explicit “remember this” requests

## SDLC workflow

Use `/skill:sdlc-guide` at any stage to identify the current state, available actions,
expected outputs, and next step. Invoke a stage's skill with `/skill:<name>`.

```text
intent → design → planning → implementation → review → release
```

| Stage | Skills to use | Main outputs | Ready to advance when |
| --- | --- | --- | --- |
| **Intent** — define what and why | `to-intent`; `describe` for codebase context | Intent document under `docs/intent/` with goals, constraints, non-goals, and success measures | Intent is documented and must-have requirement questions are resolved |
| **Design** — define how it should work | `to-design` | A concise design document; diagrams or additional files where useful | In-scope requirements are covered and critical design ambiguities are resolved |
| **Planning** — prepare orchestration if useful | `to-todo` | Optional `todo.md` with ordered work, dependencies, criteria links, blockers, and handoffs | Authorized outcomes are clear and notes identify ready work and blockers |
| **Implementation** — build and validate | `software-engineering`; `validator` for acceptance checks; `debugging` for failures; `proof-of-concept` for feasibility tests; explicitly invoke an orchestrator for supervised execution | Code, validation evidence, updated orchestration notes if used, and design deviation notes | Required work is complete or explicitly descoped, and required validation passes |
| **Review** — verify against intent and design | `review` | Review verdict and evidence-backed findings | No unresolved critical findings remain |
| **Release** — ship verified work | Follow the project's release checklist | Changelog, version/tag or published artifact, and release notes | The release checklist is complete and the artifact is published or tagged |

For a small, clear task, proceed directly to implementation without creating separate intent, design, or todo artifacts. Existing tickets remain valid inputs when supplied. POCs provide evidence, not a substitute for verified production implementation.

### Acceptance validation

Use `/skill:validator` with the relevant intent, design, acceptance criteria, and local
app/API targets. It checks artifact alignment and actual behavior using browser-control
or equivalent browser tools for frontend journeys, `curl`/`xh` for APIs, and appropriate
runtime tools for other outputs. Results include criterion-level evidence and
PASS, FAIL, BLOCKED, or UNVERIFIED statuses; validation does not modify implementation.

Testing is local-only, including indirect dependencies, unless you explicitly authorize
a remote target with a safe testing procedure. If login or other manual input is needed,
the validator identifies the browser tab and fields, pauses until you reply “done”, and
verifies the resulting state. Enter credentials in the browser, not chat.

Unlike read-only `review`, `validator` executes behavioral checks. Explicitly invoke
`pi-orchestrator` or `codex-orchestrator` to coordinate supervised work. See the
[validator skill](skills/reviewing/validator/SKILL.md).

### Orchestrated repair and experiment loops

When intent, acceptance criteria, and authorization are clear, an orchestrator can
continue evidence-driven, in-scope repairs until the required outcomes are validated.
There is **no default cap on repair rounds or POC attempts**; explicit user limits
still apply. Each next attempt must have a useful plan based on the previous evidence,
not a blind retry. A timeout, crash, or missing report is incomplete work, not an
automatic success or reason to silently restart a worker.

For implementation with acceptance validation, the loop is:

1. Implement, freeze the target, and independently validate the assigned criteria.
2. Consolidate confirmed findings, make targeted repairs, freeze the new target, and
   revalidate affected criteria and regressions.
3. Save a report after every repair round and use its evidence to plan the next one.
   Preserve earlier reports so progress and unresolved findings remain inspectable.

The default round-report paths are:

- Pi: `.pi/msp/<run-id>/round-<n>/attempt-report.md`
- Codex: `.codex/orchestration/<run-id>/round-<n>/attempt-report.md`

Reports include the target and criteria, actions, actual results and evidence,
unresolved findings, and the next evidence-based plan or reason for stopping. POC
attempts also save individual reports under `.poc/<run-id>/attempt-<n>.md`, unless
the user or parent assigns another location.

The loop stops when the required outcomes pass, or when cancellation, unsafe effects,
a blocker, an explicit limit, or the absence of a useful evidence-based next step
prevents continuation. Scope expansion and missing authorization require clarification.
Worker timeouts and local-only validation safeguards still apply; an unfinished or
unverified outcome is reported rather than presented as complete.

### Transitions and tracking

- Rejected reviews return to **implementation** for targeted fixes, or to **design** for systemic issues.
- Design gaps return to **design**; changed requirements return to **intent** when needed. Update existing artifacts in place.
- Bugs found before a release is final return to **implementation**.
- `sdlc-guide` can track state, history, and artifact paths in `docs/sdlc/state.json` when requested or already in use. Tracking and stage waivers are not required for small, clear tasks.

See the [SDLC guide](skills/workflow/sdlc-guide/SKILL.md) and
[full state machine](skills/workflow/sdlc-guide/references/state-machine.md) for details.

## Pi run records and retrospectives

Future `pi-orchestrator` runs keep worker Pi transcripts persistent and attach tmux
terminal logging before Pi starts. The orchestrator maintains
`.pi/msp/<run-id>/manifest.json`, linking the parent and workers to their transcripts,
logs, reports, and instruction versions. These records stay local and should be
excluded from Git. This does not install a global hook for unrelated tmux panes.

In a fresh Pi session, review a run or an individual saved session:

```text
/skill:retro /absolute/project/.pi/msp/<run-id>/manifest.json
/skill:retro /absolute/path/to/session.jsonl
```

Without a source, `/skill:retro` reviews the current session. Run reviews save
`retro.md` beside the manifest; findings require approval before changing agents,
skills, or code. See [run records](skills/workflow/pi-orchestrator/references/retrospective.md)
and the [retro skill](skills/reviewing/retro/SKILL.md).

## Second-brain memory

The [second-brain skill](skills/productivity/second-brain/SKILL.md) uses the existing
`peem-obsidian` vault and official Obsidian CLI. Projects go to `1_Projects/`,
research to `2_Areas/`, and reusable resources to `3_Resources/`. It searches before
writing, preserves human content, deduplicates captures, verifies writes, and uses
the existing agent logs. Routine creation and append-only updates do not require
approval under the updated vault policy; destructive or structural changes still do.

In Pi, use `/skill:second-brain remember <knowledge>` or
`/skill:second-brain recall <topic>`. In Codex, request `second-brain` by name.
For automatic milestone routing, add the shared
[instruction block](skills/productivity/second-brain/references/agent-instructions.md)
to `~/.pi/agent/APPEND_SYSTEM.md` and `~/.codex/AGENTS.md`. Trusted Pi project
`APPEND_SYSTEM.md` files replace the global append file, so include the block there
as well when needed. Reload Pi or start a new Codex session after instruction changes.
These are agent instructions, not a background watcher or guaranteed session-exit hook.

## Install

Clone this repository into `~/.agents` so Pi can discover skills under `~/.agents/skills/`:

```bash
git clone git@github.com:peempumrapee/peempumrapee-agent-skills.git ~/.agents
```

Restart Pi after installing or updating the skills, or run `/reload` in an active session.

## License

This project is licensed under the [MIT License](LICENSE).
