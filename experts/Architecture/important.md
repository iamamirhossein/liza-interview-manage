# important — Architecture

What a later session in this directory must know quickly. Keep it generic and current, not a log: order
it by topic, never by round or date, and let a decision join its topic's entry and replace what it
changes. Add only what genuinely matters. Hard cap: 30,720 bytes.

## Scope

- Domain: Cross-cutting decisions for the answers repo: stack, layout, conventions, and ADRs.
- Owned paths: `REPO_ANSWERS`: planned — `docs/adr/**` (roster: `experts/roster.md`)
- Build and test: none yet; the repo had no commits at setup (source: `__Manager/turns/turn-2026-12-12_15-48-direct-Amirhossein/discovery-answers-v1.md`)
- Entry points: none yet (source: same discovery report)

## Repo state and layout

- `main` is the default and integration branch. Its initial commit is `85cbc9e` (stack, ADR 0001)
  [setup-proposal-v1 q1].
- Layout: one folder per question, `questions/<ID>-<slug>/`, owned by `Answers`; the AI usage record
  lives in `ai-usage/**`, owned by `AiUsageReport` [setup-proposal-v1 q4].

## Stack and readability

- Coding answers are in Python; FastAPI only when a question needs a framework [user decision,
  `turns/turn-2026-12-12_15-55-direct-Amirhossein/feedbacks.md`].
- Everything stays simple, clean and readable: the interviewer must be able to read it fast. Prefer the
  standard library, plain names and small files over cleverness or abstraction [same source].
- The canonical record is `REPO_ANSWERS`: `docs/adr/0001-python-fastapi-and-readability.md`:
  - one folder per question, `questions/<ID>-<slug>/`, using Liza's ID; it holds `README.md`,
    `solution.py` (or `app.py`) and `test_solution.py`;
  - uv with one root `pyproject.toml`, which is not a package (`[tool.uv] package = false`);
  - pytest; no formatter.
  [approved change-plan-v1, 2026-12-12 16:05]
- The README's pip path is `pip install pytest` plus the listed dependencies. `pip install -e .` fails
  because the repo is not a package.
