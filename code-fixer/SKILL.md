---
name: code-fixer
description: >
  Apply a fix report to the codebase — failed tests from test-case-writer,
  issues from code-reviewer, or an approved architecture change. Maps each
  fix to ARCHITECTURE.md, applies it, and hands back for re-testing. Covers
  new code and pre-existing code on the feature's dependency path. Skip for
  diagnosing unknown bugs with no report, writing new features
  (use architecture-driven-coding), or inventing architecture — present
  deviations to the human instead.
---

## Instructions

1. **Read conventions** — project-local `CONVENTIONS.md`, else project-local
   `AGENTS.md`, else project-local `CLAUDE.md`, else
   `~/.config/opencode/CONVENTIONS.md`
2. **Locate `ARCHITECTURE.md`** at the project root (walk up from the current
   directory if needed). If missing — STOP. Fixes are not applied without an
   architecture to map them to; ask the user to create it first.
3. **Triage the fix report** — for each item, locate the file and line, map it
   to the architecture's modules, and classify it:
   - **Local fix** — logic bug, missing edge case, wrong mock, convention
     violation, error confined within existing modules → apply autonomously
   - **Architecture-touching fix** — new or renamed modules, changed data
     flow, boundary/contract changes, tech-stack adjustments → STOP. Present
     to the human: the finding, the proposed change, and why it is needed.
     Proceed only on explicit approval; on rejection, record the item as
     rejected in the report and leave that code untouched
4. **Apply the fixes** — local fixes plus approved architecture-touching
   fixes — conforming to both `ARCHITECTURE.md` and the conventions file.
   Touch only what the report names or what an approved change requires;
   never invent design beyond the report and the approval. Pre-existing code
   on the feature's dependency path is in scope
5. **Syntax verification** — run `scripts/syntax-check.sh` on every file you
   edited; fix anything it flags
6. **Report** — output the report below, then hand back for re-testing

## Report Format

```
## Fix Report
- Applied: [count] — [file:line per fix]
- Rejected (human declined): [count] — [item + reason]
- Blocked (needs approval): [count] — [item + proposed change]
- Files modified: [paths]
- Ready for re-test: yes/no
```

## Example

Input: a test-case-writer report — `billing/createInvoice` fails on negative
totals, plus a code-reviewer finding of unsanitized input in `billing/api.ts`.

1. Read conventions and `ARCHITECTURE.md`; map both fixes to the `billing`
   module — both are local (no module, data-flow, or contract changes).
2. Apply both fixes; run `scripts/syntax-check.sh` on the two files.
3. Report: 2 applied, 0 rejected, ready for re-test — test-case-writer then
   re-runs the scoped tests.

## Out of scope

- Diagnosing unknown failures with no fix report — no guessing at root causes
- Writing new features or tests — `architecture-driven-coding` and
  `test-case-writer` own those
- Deciding architecture unilaterally — architecture-touching fixes always
  stop for human approval
- Fixing code outside the feature's dependency path
