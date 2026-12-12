# Turn 2026-12-12_15-55 — direct-Amirhossein — experts/Architecture
About: Fix the stack (Python, FastAPI only when needed) and simple, readable conventions; create the answers repo's first commit
Status: IN PROGRESS
Continues: —

## What was asked and decided

- The user decided: answer coding questions in Python, use FastAPI if a framework is needed, and keep
  everything simple, clean and readable so the interviewer can read it fast (`feedbacks.md` 15:55).

## Done (deliverables in this folder, commit SHAs)

- `change-plan-v1.md`: ADR 0001, root README, `pyproject.toml` (uv, pytest), `.gitignore`, `uv.lock`
  as the initial commit on `main`; 2 questions.
- `important.md`: added "Stack and readability" from the user's decision.

## Open items

- Waiting for the user's go on `change-plan-v1.md` (questions 1–2).

## Resume notes

- After the go: `switch --orphan main` in `REPO_ANSWERS`, write the five files, `uv lock`,
  `uv run pytest`, one path-scoped commit, record the SHA here. No push.
