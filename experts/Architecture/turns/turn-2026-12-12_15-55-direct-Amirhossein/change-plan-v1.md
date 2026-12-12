# Change plan v1 — Python / FastAPI stack and readability conventions

2026-12-12 15:55 · experts/Architecture · for your go

## Goal

Make your decision a written rule that the answers repo starts with: answers are in **Python**,
**FastAPI** is used only when a question needs a web framework, and everything stays **simple, clean
and quick for the interviewer to read**. This also creates the repo's first commit (it has none yet).

## Decisions (yours, plus defaults to keep it simple)

| Topic | Decision |
|---|---|
| Language | Python ≥ 3.12 (this machine has 3.13.5) — your words |
| Framework | None by default; FastAPI only when a question needs an HTTP API — your words |
| Dependencies first | Standard library before any package; add a package only when it clearly shortens the answer |
| One folder per question | `questions/<NN>-<slug>/` with `README.md`, `solution.py` (or `app.py` for FastAPI), `test_solution.py` |
| Question README | the question verbatim → the short answer and approach → how to run → time/space complexity where it applies |
| Code style | type hints, plain names, small functions, no clever one-liners, no abstraction "for later", comments only for *why*; aim for a solution file a reader finishes in two minutes |
| Tests | a few readable `pytest` tests per question, one behaviour per test |

### Choice 1: project and dependency tool

| | **uv + one root `pyproject.toml`** | pip + `requirements.txt` |
|---|---|---|
| Interviewer runs it | `uv run pytest` (one command, makes the venv itself) | create venv, `pip install -r …`, then `pytest` |
| Lock file | `uv.lock`, reproducible | none unless pinned by hand |
| Familiarity | newer, widely adopted | universal |
| License | MIT / Apache-2.0 ([uv](https://github.com/astral-sh/uv)) | MIT ([pip](https://github.com/pypa/pip)) |

**Recommendation: uv + one root `pyproject.toml`** (already on this machine), with the plain pip
commands also shown in the README so no one needs uv.

### Choice 2: test runner

| | **pytest** | unittest |
|---|---|---|
| Reading | plain `assert`, short | classes and `self.assertEqual`, longer |
| Install | one dev dependency | built in |
| License | MIT ([pytest](https://github.com/pytest-dev/pytest)) | PSF, bundled |

**Recommendation: pytest**, because tests are read by the interviewer and plain asserts read fastest.

FastAPI is MIT ([fastapi](https://github.com/fastapi/fastapi)); it is added to `pyproject.toml` only
when the first question needs it.

## Paths to change (`REPO_ANSWERS`)

| Path | Owner | Content |
|---|---|---|
| `docs/adr/0001-python-fastapi-and-readability.md` | Architecture | the decisions above, short: context, decision, consequences |
| `README.md` | shared host file (committed with Architecture) | one paragraph on what the repo is, the folder layout, "how to run" (uv and pip), a list of questions (empty for now), a pointer to `ai-usage/` |
| `pyproject.toml` | shared host file | name `liza-interview-answers`, `requires-python = ">=3.12"`, no runtime dependencies, dev group `pytest`; pytest set to find tests under `questions/` |
| `.gitignore` | shared host file | `.venv/`, `__pycache__/`, `.pytest_cache/`, `*.pyc`, `.env` |
| `uv.lock` | shared host file | produced by `uv lock` |

No `questions/` or `ai-usage/` files: those belong to `Answers` and `AiUsageReport`.

## Branch

The repo has no commits; its unborn branch is `master`. As agreed at setup, this plan makes the
**initial commit on `main`**: `git -C $REPO_ANSWERS switch --orphan main`. Later work uses `feature/`
branches from `main`.

## Checks

- `uv lock` succeeds; `uv run pytest` runs (it reports "no tests collected" — exit code 5 is expected
  until the first question exists).
- `git -C $REPO_ANSWERS status --porcelain` is empty after the commit; the commit holds exactly the
  five paths above.
- I read every file once more as the interviewer would: short, no jargon.

## Authority

| Item | This plan |
|---|---|
| Code repos involved; branch | `REPO_ANSWERS`; initial commit on `main` (no feature branch possible on an empty repo) |
| Local, path-scoped commits, one per expert area | yes: one commit, `Architecture: python/fastapi stack and readability rules [direct 2026-12-12_15-55]` |
| Push | no (see question 1) |
| Open a PR | no |
| Paid API calls | no |
| Contact people or send messages | no |

## Questions

1. **Pushing the first commit.** `main` is protected, and the flow never lets an agent push a protected
   branch. Recommendation: **you push it yourself after reviewing**, with `git -C <answers path> push -u origin main`.
2. **Formatter.** Do you want `ruff format` as a dev tool, so all code has one consistent look?
   Recommendation: **no for now.** It's one less tool for the interviewer to meet; add it if the code
   starts to drift.

Reply **go** (with answers to the questions if they differ from the recommendations), or tell me what
to change.
