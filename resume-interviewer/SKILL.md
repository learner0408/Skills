---
name: resume-interviewer
description: Conduct a mock interview based on the user's resume — one question at a time — then write a concise improvement report to interview-feedback.md. Use when asked to "interview me", "mock interview me", "grill me on my resume", or "test me on my resume". Requires a resume file in the current directory or pasted resume content. Skip for resume writing/tailoring, recruiter outreach, or interview prep without a resume.
---

## Instructions

1. **Resume gate** — Look in the current directory for a resume file (name containing `resume` or `cv`; `.pdf`, `.md`, `.txt`, `.docx`). Read PDFs with the read tool. For `.docx`, convert first: `textutil -convert txt <file> -output resume.txt` (macOS). If several candidates match, ask which one. If none found, ask the user to either drop the resume into the current directory or paste its content, and wait. Never invent resume details.

2. **Setup** — Parse the resume into sections: experience, projects, skills, education, and notable metrics/claims. Pick the question count from resume depth: sparse resume → ~8 questions, dense/experienced → up to 20. Honor a user-requested count, clamped to 8–20. Do not announce the count — just start with the first question.

3. **Interview loop** — Ask one question at a time and wait for the answer before the next.
   - Ground every question in the resume: probe project decisions, tech choices, claimed metrics, and gaps. Each question is clear and to the point — one sentence.
   - If an answer is vague or incomplete, ask up to 2 short follow-ups. If it is still not answered properly after that, move on and record it for the feedback — no lecturing mid-interview.
   - "Skip" / "I don't know" counts as unanswered — note it and continue.
   - Track per question: topic, resume section, and rating (answered well / weak / unanswered).
   - Stay in interviewer voice: neutral tone, no hints, no revealing model answers.

4. **Report** — After the last question, fill `assets/feedback-template.md` and write it to `interview-feedback.md` in the current directory. Keep it a simple read: every bullet ≤ 2 lines, plain language, no deep essays. Sections:
   - **Overall** — one-line verdict + score (e.g., 14/18 answered well)
   - **Weak answers** — topic → what was missing → one-line fix
   - **Unanswered / skipped** — topic + one-line "read up on X" pointer
   - **Resume sections to strengthen** — only sections that surfaced problems, one bullet each
   Then show a 3–5 line summary in chat and point to the file.

## Examples

**Input:** "mock interview me" (with `resume.pdf` in the current directory)

**Output:** Read the resume, then ask the first question and wait:
```
Your resume says the ingestion pipeline cut processing costs by 40% — how did you measure that?
```

**Feedback snippet** (style to match in `interview-feedback.md`):
```
## Weak answers
- LangChain KPI agent: couldn't explain retry/fallback design → review how your agent handles tool failures.

## Unanswered / skipped
- Redis caching strategy — read up on cache invalidation and TTL choices in your pipeline.
```

## Out of Scope

- Resume writing, rewriting, or tailoring
- Recruiter outreach messages — use `recruiter-outreach`
- JD-only or generic behavioral interview prep without a resume — require a resume first