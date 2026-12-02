---
name: conventions-doc
description: >
  Create a project-root CONVENTIONS.md when no conventions file exists —
  scan the repo for existing style evidence (configs, lint setups, code
  patterns), grill the user on undetermined convention decisions one
  question at a time, then write the file. Use for "define our
  conventions", "set up CONVENTIONS.md", or when a pipeline gate finds no
  conventions file. Skip when CONVENTIONS.md, AGENTS.md, or CLAUDE.md
  already exists, or for architecture decisions — use architecture-doc.
---

## Instructions

1. **Load the grilling skill** with the Skill tool and apply its discipline:
   one question at a time, a recommended answer for each decision, facts from
   the environment before questions, and nothing written until the user
   confirms shared understanding.
2. **Scan the project for style evidence** — `package.json`, lint and
   formatter configs (`.eslintrc*`, `.prettierrc*`, `pyproject.toml`,
   `setup.cfg`, `rustfmt.toml`), test placement patterns, and the existing
   code's actual style. Derive conventions from evidence; grill only on what
   the evidence cannot settle.
3. **Grill the undetermined decisions**, in this order when applicable:
   language/tooling expectations, naming (files, functions, classes),
   file layout, test placement, error-handling pattern, import/module style,
   formatting enforcement
4. When the user confirms shared understanding, write `CONVENTIONS.md` to the
   project root using `assets/conventions-template.md`
5. **Report afterwards** — where the file lives, and which conventions were
   derived from evidence vs. decided in the grilling session

## Output rules

- Follow the section order and headings in `assets/conventions-template.md`
  exactly — architecture-driven-coding, test-case-writer, and code-reviewer
  read this file, so heading names must stay stable
- Conventions describe HOW code is written, never WHAT modules exist —
  architecture owns that
- If `CONVENTIONS.md` already exists, read it, grill on gaps, then rewrite

## Example

Input: "Set up conventions for our new analytics platform."

1. Load the grilling skill; scan the repo — finds `pyproject.toml` with ruff
   configured and co-located `test_*.py` files.
2. Grill only on what the evidence can't settle: "Naming style for modules?"
   (→ snake_case modules, PascalCase classes) — one question at a time, each
   with a recommendation.
3. Write `CONVENTIONS.md` with evidence-derived conventions (ruff, pytest
   placement) and the grilled decisions noted as such.

## Out of scope

- Architecture — modules, data flow, and tech stack belong to
  `architecture-doc`
- Writing code or tests
- Editing `AGENTS.md` or `CLAUDE.md` — this skill writes `CONVENTIONS.md`
  only
