# Skills

A collection of agent skills — reusable instruction packages that extend the agent with specialized workflows.

## Skills

| Skill | Purpose | Example trigger |
|---|---|---|
| [`product-builder`](product-builder/) | Orchestrator that builds a feature or product end-to-end by chaining all skills below | "build this feature end-to-end" |
| [`requirements-spec`](requirements-spec/) | Defines WHAT to build — grills on goals, scope, feature order, and acceptance criteria; writes `REQUIREMENTS.md` | "gather requirements for X" |
| [`architecture-doc`](architecture-doc/) | Creates project-root `ARCHITECTURE.md` by grilling the user on architecture decisions first | "write the architecture doc" |
| [`architecture-driven-coding`](architecture-driven-coding/) | Enforces `ARCHITECTURE.md` and conventions when implementing new code; refuses to code without an architecture | "add a user profile page" |
| [`code-fixer`](code-fixer/) | Applies fix reports (failed tests, review findings, approved deviations) mapped to `ARCHITECTURE.md`; never diagnoses or invents design | "apply this fix report" |
| [`test-case-writer`](test-case-writer/) | Writes and runs tests for new code (unit, integration; E2E on request), auto-detects agent/LLM code and adds DeepEval evals; hands fixes to `code-fixer` | "write tests for the billing module" |
| [`code-reviewer`](code-reviewer/) | Structured reviews for correctness, security, maintainability, and convention adherence | "review this PR" |
| [`conventions-doc`](conventions-doc/) | Creates project-root `CONVENTIONS.md` when no conventions file exists — scans style evidence, grills on undetermined decisions | "set up our conventions" |
| [`create-skill`](create-skill/) | Guides building well-structured agent skills, from frontmatter to validation | "create a skill for X" |
| [`grilling`](grilling/) | Relentless one-question-at-a-time decision stress-testing; used by other skills to clarify decisions | "grill me on this plan" |
| [`resume-interviewer`](resume-interviewer/) | Mock-interviews you on your resume one question at a time, then writes a concise improvement report | "interview me on my resume" |

## Pipeline

`product-builder` composes the lifecycle skills:

```
Setup gate ─▶ Requirements ─▶ Architecture ─▶ Implement ─▶ Test ─▶ Fix loop (≤3) ─▶ E2E ─▶ Review ─▶ Report
```

| Stage | Skill |
|---|---|
| Setup gate | `conventions-doc` — only when no conventions file exists and the user agrees to discuss |
| Requirements | `requirements-spec` |
| Architecture | `architecture-doc` — consumes `REQUIREMENTS.md`; every architecture decision (language, framework, structure, data flow) is grilled and validated with the user |
| Implement | `architecture-driven-coding` |
| Test | `test-case-writer` — also auto-detects agent/LLM code and adds DeepEval evals |
| Fix loop (≤3 test rounds, 1 review round) | `code-fixer` → `test-case-writer` (re-run) |
| E2E | `test-case-writer` — explicit E2E request covering the user-visible flow |
| Review | `code-reviewer` |

- The setup gate resolves conventions in this order: project `CONVENTIONS.md` → `AGENTS.md` → `CLAUDE.md` → global `~/.config/opencode/CONVENTIONS.md`.
- `code-fixer` applies fix reports wherever they point — new code or pre-existing code on the feature's dependency path. Architecture-touching fixes halt for human approval before proceeding; on rejection the feature is marked blocked and the pipeline continues.

## Installation

Copy any skill folder into the opencode global config, then restart the session:

```bash
cp -R <skill-name> ~/.config/opencode/skills/<skill-name>
```

Skills are indexed at session startup; edits take effect after a restart.

## Layout

```
skills/
├── product-builder/SKILL.md
├── requirements-spec/
│   ├── SKILL.md
│   └── assets/requirements-template.md
├── architecture-doc/
│   ├── SKILL.md
│   └── assets/architecture-template.md
├── architecture-driven-coding/
│   ├── SKILL.md
│   ├── references/architecture-template.md
│   └── scripts/syntax-check.sh
├── code-fixer/
│   ├── SKILL.md
│   └── scripts/syntax-check.sh
├── test-case-writer/SKILL.md
├── code-reviewer/SKILL.md
├── conventions-doc/
│   ├── SKILL.md
│   └── assets/conventions-template.md
├── create-skill/SKILL.md
├── grilling/SKILL.md
└── resume-interviewer/
    ├── SKILL.md
    └── assets/feedback-template.md
```

## License

See [LICENSE](LICENSE).
