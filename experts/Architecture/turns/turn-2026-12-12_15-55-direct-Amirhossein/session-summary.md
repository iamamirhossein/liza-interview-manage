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

- 16:17: "go" on `change-plan-v2.md`, and the user's OK to update the root `AGENTS.md`.
  - `REPO_ANSWERS` `feature/no-tests-rule` @ `30fe9ec`, local only:
    - ADR 0001 edited in place: no tests, no complexity section, short direct fixes, uv only;
    - pytest group and config removed from `pyproject.toml` / `uv.lock`;
    - the README's "Run" became "Setup" (`uv sync` / `pip install httpx`).
  - Deviation: the branch is based on `origin/feature/b1-async-model-call` (`44f3709`), not on
    `origin/main`. B1 was pushed but not merged, and the plan's own note was to avoid conflicts in
    `README.md` and `pyproject.toml`. Merging B1 and then this branch is conflict-free.
  - Checks: `uv lock` resolved 8 packages with no pytest in the lock. A grep for
    `pytest|complexity|test_solution` finds only the ADR's own rule and `.gitignore`'s `.pytest_cache/`
    (harmless, and not in the plan's paths).
  - The root `AGENTS.md` project rules now say `questions/<ID>-<slug>/`, Python/FastAPI, no tests and
    no complexity section.

## Open items

- The user pushes `feature/no-tests-rule` and merges B1, then this branch, into `main`.

## Resume notes

- Nothing pending in this turn beyond the user's push and merge.
