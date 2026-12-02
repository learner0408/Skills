---
name: product-builder
description: >
  Orchestrate building a feature or software product end-to-end — from
  requirements and architecture decisions through implementation, automated
  testing (unit, integration, E2E, agent evals), fixing, and code review.
  Interactive stages run in-session; execution stages run as isolated
  subagents that share state through on-disk artifacts. Use when asked to
  build a product or feature from idea to working, tested code, e.g. "build
  this product" or "implement end-to-end". Skip for single-stage requests
  like writing only tests, only reviewing code, or only drafting an
  architecture doc.
---

## Skills Used

This skill orchestrates other skills at two levels. Do not reimplement their
behavior inline.

**Main session** (interactive — these grill the user directly):

| Stage | Skill |
|---|---|
| Conventions bootstrap | `conventions-doc` |
| Requirements | `requirements-spec` |
| Architecture doc | `architecture-doc` |

**Subagents** (spawned per invocation, fresh context each time):

| Stage | Skill |
|---|---|
| Implementation | `architecture-driven-coding` |
| Test writing + execution (unit/integration/E2E/evals) | `test-case-writer` |
| Fix application | `code-fixer` |
| Code review | `code-reviewer` |

`grilling` is a questioning discipline the main-session skills load as
needed — it is not a pipeline stage.

## Instructions

1. **Setup gate** — locate the project root (walk up from the current
   directory):
   - **Conventions** — resolve in this order: project-local `AGENTS.md`, else
     project-local `CLAUDE.md`, else project-local `CONVENTIONS.md`, else
     `~/.config/opencode/CONVENTIONS.md`. If none exists, ask the user
     whether to discuss conventions first; on agreement, invoke
     `conventions-doc` to create project-root `CONVENTIONS.md` before
     proceeding. On refusal, halt.
   - **Requirements** — invoke `requirements-spec` to produce project-root
     `REQUIREMENTS.md` (the WHAT: features in dependency order, with
     acceptance criteria). If a valid `REQUIREMENTS.md` already exists and
     covers the request, use it as-is and say so.
   - **Architecture** — if `ARCHITECTURE.md` is missing, invoke
     `architecture-doc`, which reads `REQUIREMENTS.md` as its WHAT input and
     grills the user on every architecture decision (language, framework,
     structure, data flow) before writing the file.
   - **Reports workspace** — create `build-reports/` at the project root and
     ensure it is listed in the project's `.gitignore` (create the file if
     the project is a git repo and none exists). Derive each
     `<feature-slug>` from the feature name in `REQUIREMENTS.md`.

2. **Subagent contract** — spawn every execution stage as a subagent (agent
   type `general`). Subagents start with fresh context: they receive ONLY
   the input artifacts listed below and never conversation memory. Build
   each prompt as: load the named skill via the Skill tool; read ONLY the
   listed inputs; do the work; write the full report to the given path;
   return a 2-line summary.

   Per-stage input allowlist — stages never read reports they don't need:

   | Stage | Reads | Writes | Deliberately excluded |
   |---|---|---|---|
   | Implement | The feature's `REQUIREMENTS.md` section, `ARCHITECTURE.md`, conventions file, dependency features' `implement-report.md` | `build-reports/<feature-slug>/implement-report.md` | Any test/fix/review history |
   | Test | `implement-report.md`, the feature's acceptance criteria, conventions file | `test-report.md` | Fix reports |
   | Re-test | Same as Test, plus the latest `fix-report-N.md` only | `test-report.md` (rewritten to the latest run) | Older fix reports |
   | Fix | The current `test-report.md` or `review-report.md`, `ARCHITECTURE.md`, conventions file | `fix-report-N.md` (N = round) | Other rounds' reports, other features' artifacts |
   | E2E | Acceptance criteria, run instructions from `implement-report.md` | `e2e-report.md` | Unit-test detail |
   | Review | The feature's full diff, `ARCHITECTURE.md`, conventions file | `review-report.md` | Test/fix reports — independence by design |

   Reports are current-state files, not append-only history: `test-report.md`
   is rewritten each round, and the orchestrator tracks rounds and budgets
   itself. The review subagent obtains the diff itself (git diff of the
   files named in `implement-report.md`, or the files directly if not a git
   repo).

3. **Run the pipeline per feature**, in the dependency order from
   `REQUIREMENTS.md`:
   - **Implement** — spawn an `architecture-driven-coding` subagent per the
     contract. If its report says the request cannot be mapped to existing
     modules, stop for human approval before proceeding
   - **Test** — spawn a `test-case-writer` subagent scoped to the code just
     written (it auto-detects LLM/agent behavior and adds DeepEval evals
     when present)
   - **Fix loop** — see rules below
   - **E2E** — spawn a `test-case-writer` subagent with an explicit E2E
     request covering the feature's user-visible flow; handle failures
     through the fix loop
   - **Review** — spawn a `code-reviewer` subagent on the feature's full
     diff; handle findings per the fix-loop rules

4. **Final report** — aggregate the artifacts into the format below after
   all features are processed, and write it to
   `build-reports/BUILD-REPORT.md`.

## Fix Loop

Each round routes through exactly two subagents, in this order:
`code-fixer` (reads the current report, writes `fix-report-N.md`) →
`test-case-writer` re-run (rewrites `test-report.md`). Never patch code
yourself.

`code-fixer` may touch new code OR pre-existing code on the feature's
dependency path — pre-existing failures surfaced by the feature's tests are
in scope. Architecture-touching fixes stop inside the subagent: it marks
the item blocked in its report and returns. The orchestrator then asks the
user in the main session; on approval, send the approval back to the same
subagent (or spawn a fresh `code-fixer` with the approved change); on
rejection, record the feature as blocked-by-architecture-rejection and move
on.

Budget: **3 rounds** for test failures, then **1 round** for review
findings. Exhausted → mark the feature blocked and continue to the next
feature.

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

1. Setup gate — no conventions file → user agrees → `conventions-doc`
   writes `CONVENTIONS.md`. `requirements-spec` grills the WHAT and writes
   `REQUIREMENTS.md` with ingestion (4.1) before dashboards (4.2). No
   `ARCHITECTURE.md` → `architecture-doc` reads the spec, grills the HOW,
   user validates stack and modules. `build-reports/` created and
   gitignored.
2. Feature 4.1: an implement subagent writes the ingestion code and
   `implement-report.md`; a test subagent writes `test-report.md` with one
   failing test needing a new shared module → the `code-fixer` subagent
   marks it blocked → the orchestrator asks the user → approval sent back →
   `fix-report-1.md` applied; a re-test subagent rewrites `test-report.md`
   green; an E2E subagent passes; a review subagent (diff + architecture
   only) reports one High issue → `code-fixer` applies it → re-tested.
3. Feature 4.2: the implement subagent reads 4.1's `implement-report.md` and
   runs clean end-to-end.
4. The orchestrator aggregates the artifacts into the Build Report and
   writes `build-reports/BUILD-REPORT.md`.

## Out of Scope

- Deployment and git commits unless explicitly requested
- Modifying pre-existing code outside the feature's dependency path (on-path
  changes go through `code-fixer` and the deviation gate)
- Standalone debugging of code with no fix report — a separate debug
  orchestrator is future work
- Changing the behavior of the sub-skills — follow them as written
