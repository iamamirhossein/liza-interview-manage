# Turn 2026-12-12_15-55 — direct-Amirhossein — experts/Architecture
About: Fix the stack (Python, FastAPI only when needed) and simple, readable conventions; create the answers repo's first commit
Status: IN PROGRESS
Continues: —

## What was asked and decided

- The user decided: answer coding questions in Python, use FastAPI if a framework is needed, and keep
  everything simple, clean and readable so the interviewer can read it fast (`feedbacks.md` 15:55).
- 16:05 "go" approved `change-plan-v1.md` with its recommendations: the user pushes `main` themselves,
  and no formatter for now. Question folders use Liza's IDs (`questions/<ID>-<slug>/`), as decided in
  the Answers turn `turn-2026-12-12_16-01-direct-Amirhossein`.

## Done (deliverables in this folder, commit SHAs)

- `change-plan-v1.md` (approved).
- `REPO_ANSWERS` `main` @ `85cbc9e` (initial commit, local only):
  - `docs/adr/0001-python-fastapi-and-readability.md`;
  - `README.md`, `pyproject.toml`, `.gitignore` and `uv.lock`.
- Deviations from the plan, both small:
  - `pyproject.toml` has `[tool.uv] package = false`;
  - the README's pip steps say `pip install pytest` plus the listed dependencies, instead of
    `pip install -e .`, because the repo is not an installable package and setuptools would fail on
    it.
- Checks: `uv lock` resolved 7 packages; `uv run pytest` collected 0 items and warned that `questions/`
  does not exist yet (expected until the first question lands); `git status --porcelain` is clean.
- `important.md` updated: the stack and conventions are now current.

- The user pushed `main` (`origin/main` = `85cbc9e`).
- 16:15: `change-plan-v2.md`, which makes "no unit tests, no complexity" project-wide (the user's
  decision, made in the Answers turn).

## Open items

- Waiting for the go on `change-plan-v2.md`, and an OK to update the root `AGENTS.md` project rule.

## Resume notes

- After the go: branch `feature/no-tests-rule` from the newest `origin/main`, edit the ADR, run
  `uv remove --dev pytest`, remove the pytest config, update the README's Run section, then one
  path-scoped commit.
