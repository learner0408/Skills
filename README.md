# Skills

A collection of agent skills — reusable instruction packages that extend the agent with specialized workflows.

## Skills

| Skill | Purpose | Example trigger |
|---|---|---|
| [`product-builder`](product-builder/) | Orchestrator that builds a feature or product end-to-end — interactive stages in-session, execution stages as isolated subagents sharing artifacts | "build this feature end-to-end" |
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

`product-builder` composes the lifecycle skills. Interactive stages run in the main session; execution stages run as isolated subagents (fresh context each) that share state through artifacts in `build-reports/` — created by `product-builder` and listed in the project's `.gitignore`.

```
Setup gate ─▶ Requirements ─▶ Architecture ─▶ Implement ─▶ Test ─▶ Fix loop (≤3) ─▶ E2E ─▶ Review ─▶ Report
```

| Stage | Runs in | Skill | Reads | Writes |
|---|---|---|---|---|
| Setup gate | Main session | `conventions-doc` — only when no conventions file exists and the user agrees to discuss | — | `CONVENTIONS.md` |
| Requirements | Main session | `requirements-spec` | — | `REQUIREMENTS.md` |
| Architecture | Main session | `architecture-doc` — consumes `REQUIREMENTS.md`; every architecture decision (language, framework, structure, data flow) is grilled and validated with the user | — | `ARCHITECTURE.md` |
| Implement | Subagent | `architecture-driven-coding` | feature spec, `ARCHITECTURE.md`, conventions, dependency features' implement-reports | `build-reports/<feature>/implement-report.md` |
| Test | Subagent | `test-case-writer` — also auto-detects agent/LLM code and adds DeepEval evals | implement-report, acceptance criteria | `test-report.md` |
| Fix loop (≤3 test rounds, 1 review round) | Subagents | `code-fixer` → `test-case-writer` re-run | current test/review report only | `fix-report-N.md`, `test-report.md` rewritten |
| E2E | Subagent | `test-case-writer` — explicit E2E request covering the user-visible flow | acceptance criteria, run instructions | `e2e-report.md` |
| Review | Subagent | `code-reviewer` | the feature's full diff, `ARCHITECTURE.md`, conventions | `review-report.md` |
| Report | Main session | `product-builder` aggregates | all artifacts | `build-reports/BUILD-REPORT.md` |

- The setup gate resolves conventions in this order: project `AGENTS.md` → `CLAUDE.md` → `CONVENTIONS.md` → global `~/.config/opencode/CONVENTIONS.md`.
- Each subagent gets an explicit input allowlist — stages never read reports they don't need. The review stage deliberately excludes test/fix history so it judges independently.
- `code-fixer` applies fix reports wherever they point — new code or pre-existing code on the feature's dependency path. Architecture-touching fixes return a blocked report; the orchestrator asks the user, then resumes the subagent on approval. On rejection the feature is marked blocked and the pipeline continues.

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
