---
name: product-builder
description: >
  Orchestrate building a feature or software product end-to-end — from
  requirements and architecture decisions through implementation, automated
  testing (unit, integration, E2E, agent evals), fixing, and code review.
  Use when asked to build a product or feature from idea to working, tested
  code, e.g. "build this product" or "implement end-to-end". Skip for
  single-stage requests like writing only tests, only reviewing code, or only
  drafting an architecture doc.
---

## Skills Used

This skill orchestrates other skills. Invoke each by name with the Skill tool
at the matching stage — do not reimplement their behavior inline.

| Stage | Skill |
|---|---|
| Requirements | `requirements-spec` |
| Architecture doc | `architecture-doc` |
| Implementation | `architecture-driven-coding` |
| Fix application | `code-fixer` |
| Test writing + execution (unit/integration/E2E/evals) | `test-case-writer` |
| Code review | `code-reviewer` |
| Conventions bootstrap | `conventions-doc` |

`grilling` is a questioning discipline those skills load as needed — it is not
a pipeline stage.

## Instructions

1. **Setup gate** — locate the project root (walk up from the current
   directory):
   - **Conventions** — resolve in this order: project-local `CONVENTIONS.md`,
     else project-local `AGENTS.md`, else project-local `CLAUDE.md`, else
     `~/.config/opencode/CONVENTIONS.md`. If none exists, ask the user whether
     to discuss conventions first; on agreement, invoke `conventions-doc` to
     create project-root `CONVENTIONS.md` before proceeding. On refusal, halt.
   - **Requirements** — invoke `requirements-spec` to produce project-root
     `REQUIREMENTS.md` (the WHAT: features in dependency order, with
     acceptance criteria). If a valid `REQUIREMENTS.md` already exists and
     covers the request, use it as-is and say so.
   - **Architecture** — if `ARCHITECTURE.md` is missing, invoke
     `architecture-doc`, which reads `REQUIREMENTS.md` as its WHAT input and
     grills the user on every architecture decision (language, framework,
     structure, data flow) before writing the file.
2. **Run the pipeline per feature**, in the dependency order from
   `REQUIREMENTS.md`:

   - **Implement** — invoke `architecture-driven-coding` with the feature
     request
   - **Test** — invoke `test-case-writer` scoped to the code just written;
     collect its results report (it auto-detects LLM/agent behavior and adds
     DeepEval evals when present)
   - **Fix loop** — see rules below
   - **E2E** — invoke `test-case-writer` with an explicit E2E request covering
     the feature's user-visible flow; handle failures through the fix loop
   - **Review** — invoke `code-reviewer` on the feature's full diff; handle
     findings per the fix-loop rules
3. **Final report** — output the summary in the format below after all
   features are processed.

## Fix Loop

Every fix round routes through exactly two skills, in this order:
`code-fixer` (apply the fix report) → `test-case-writer` (re-run scoped
tests). Never patch code directly yourself.

`code-fixer` may touch new code OR pre-existing code on the feature's
dependency path — pre-existing failures surfaced by the feature's tests are in
scope. Architecture-touching fixes stop inside `code-fixer` for human approval
before being applied; on rejection, record the feature as
blocked-by-architecture-rejection and move on.

Budget: **3 rounds** for test failures, then **1 round** for review findings.
Exhausted → mark the feature blocked and continue to the next feature.

The same gate applies during implementation: if `architecture-driven-coding`
reports the request cannot be mapped to existing modules, stop for human
approval before proceeding.

## Autonomy Rules

- No pauses between stages — run straight through
- Stop only at: the setup gate (no conventions agreement),
  architecture-deviation approvals, budget exhaustion, user interrupt
- Blocked features never block later independent features

## Output Format

```
## Build Report

### [Feature name] — [done | blocked-by-budget | blocked-by-architecture-rejection]
- Files written: [paths]
- Tests added/passed/failed: [n/n/n]
- Evals: [n added, pass/fail] | [none — no agent code detected]
- Review outcome: [clean | issues fixed | open Medium/Low items]
- Architecture deviations: [none | approved: <change> | rejected: <change>]
- Notes: [deviations from plan, leftover risks, pre-existing code touched and why]
```

## Example

Input: "Build our analytics platform: event ingestion first, then dashboards."

1. Setup gate — no conventions file → user agrees to discuss →
   `conventions-doc` writes `CONVENTIONS.md`. `requirements-spec` grills the
   WHAT and writes `REQUIREMENTS.md` with ingestion (4.1) before dashboards
   (4.2). No `ARCHITECTURE.md` → `architecture-doc` reads the spec, grills
   the HOW, user validates stack and modules.
2. Feature 4.1: implement via `architecture-driven-coding`; test via
   `test-case-writer`; one failure needs a new shared module → `code-fixer`
   stops at the deviation gate, user approves, fix applied, tests re-run
   green; E2E passes; review via `code-reviewer`, one High issue routed
   through `code-fixer` → re-tested.
3. Feature 4.2 runs clean end-to-end.
4. Output the build report covering both features.

## Out of Scope

- Deployment and git commits unless explicitly requested
- Modifying pre-existing code outside the feature's dependency path (on-path
  changes go through `code-fixer` and the deviation gate)
- Standalone debugging of code with no fix report — a separate debug
  orchestrator is future work
- Changing the behavior of the sub-skills — follow them as written
