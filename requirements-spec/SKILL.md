---
name: requirements-spec
description: >
  Define WHAT to build before any architecture or code — grill the user on
  goals, scope, feature decomposition in dependency order, and per-feature
  acceptance criteria, then write a project-root REQUIREMENTS.md. Use for
  "gather requirements", "write the spec", "define what we're building".
  Skip for architecture or tech decisions (use architecture-doc), writing
  code, or reviewing an existing spec you did not produce.
---

## Instructions

1. **Load the grilling skill** with the Skill tool and apply its discipline:
   ask one question at a time, give a recommended answer for each decision,
   look up facts from the environment instead of asking, and write nothing
   until the user confirms shared understanding.
2. **Scan the project first** — working directory, project root, any existing
   `REQUIREMENTS.md`, `ARCHITECTURE.md`, `README.md`, and config files.
   Extract facts yourself; grill only on decisions.
3. **Walk the decision tree** below, in order. Ask one question at a time and
   wait for each answer before continuing. For every question, provide your
   recommended answer.
4. When the user confirms shared understanding, write `REQUIREMENTS.md` to
   the project root using `assets/requirements-template.md`.
5. **Report afterwards** — where the file lives, the feature list in build
   order, and any open questions left unresolved.

## Decision tree (grill topics)

1. **Goals** — what the system must accomplish, in the user's terms
2. **Non-goals** — what is explicitly excluded
3. **Scope** — what is in and out for this build
4. **Feature decomposition** — split into independently buildable features
5. **Dependency ordering** — data models before APIs before UI; features that
   read what others write come after those writers
6. **Acceptance criteria** — per feature, the observable behaviors that
   define done ("user uploads CSV → sees chart; rejects >10 MB with an error")

## Output rules

- Follow the section order and headings in `assets/requirements-template.md`
  exactly — architecture-doc, product-builder, and test-case-writer read this
  file to plan, build, and test against it, so heading names must stay stable
- Every feature gets a numbered subsection with `Depends on:` and acceptance
  criteria — a feature without acceptance criteria is not ready to build
- Do not mention languages, frameworks, files, or modules — those are HOW
  decisions owned by `architecture-doc`
- If `REQUIREMENTS.md` already exists, read it first, then grill, then rewrite

## Example

Input: "Gather requirements for our analytics platform."

1. Load the grilling skill via the Skill tool.
2. Scan the repo for existing docs and code.
3. Grill one question at a time, each with a recommendation:
   "What must the platform accomplish?" (→ track events, run dashboards) —
   "Which features does the first build include?" (→ ingestion, dashboards) —
   wait for each answer.
4. Once understanding is confirmed, write `REQUIREMENTS.md` with two
   features: `4.1 Event ingestion` (no dependencies) and `4.2 Dashboards`
   (depends on 4.1), each with acceptance criteria.

## Out of scope

- Architecture or tech-stack decisions — `architecture-doc` owns the HOW
- Writing code or tests
- Reviewing a requirements spec you did not produce
