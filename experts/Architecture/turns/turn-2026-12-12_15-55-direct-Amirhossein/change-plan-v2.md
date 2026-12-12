# Change plan v2 — no unit tests, no complexity: project-wide

2026-12-12 16:15 · experts/Architecture · for your go

## Goal

Apply your decision to the whole answers repo: "we don't need any unit test and complexity"
(Answers turn `turn-2026-12-12_16-01-direct-Amirhossein`, `feedbacks.md` 16:12, scope "Whole
project"). The rules in ADR 0001 and the tooling still mention pytest and a complexity section.

## Paths to change (`REPO_ANSWERS`)

| Path | Change |
|---|---|
| `docs/adr/0001-python-fastapi-and-readability.md` | Folders hold `README.md` plus a short `solution.py` (or `app.py`) when code helps; no tests and no time/space complexity section; code is a short, direct fix, not a full production version; tooling is uv only; remove the "one command runs every answer's tests" consequence |
| `pyproject.toml`, `uv.lock` | remove the `dev = ["pytest"]` group and `[tool.pytest.ini_options]` (`uv remove --dev pytest`) |
| `README.md` | "Run" becomes "Setup": `uv sync`, or `pip install httpx` (the listed dependencies); the layout line drops "tests" |

The ADR stays 0001 and is edited in place, because nothing has been merged or shared yet. A new ADR
0002 that supersedes it would be more formal than this repo needs.

## Branch

`feature/no-tests-rule`, from the newest `origin/main`. B1's branch `feature/b1-async-model-call`
also changes `README.md` and `pyproject.toml`, so the two would conflict if both branched from
`85cbc9e`. Recommendation: **push and merge B1 into `main` first**; this branch then starts after it.

## Checks

- `uv lock` succeeds; `pyproject.toml` no longer mentions pytest.
- `grep -rn "pytest\|complexity\|test_solution" .` (excluding `.venv` and `uv.lock`) finds nothing.
- The commit holds exactly the paths above.

## Authority

| Item | This plan |
|---|---|
| Code repos involved; branch | `REPO_ANSWERS`; `feature/no-tests-rule` |
| Local, path-scoped commits, one per expert area | yes: `Architecture: no tests or complexity sections [direct 2026-12-12_15-55]` |
| Push the feature branch | no |
| Open a PR | no |
| Paid API calls | no |
| Contact people or send messages | no |

## Questions

1. **Root `AGENTS.md` project rule.** It still says `questions/<NN>-<slug>/`. Recommendation: **change
   it to `questions/<ID>-<slug>/`, with README and an optional short solution, and no tests or
   complexity section** (a root file, so it needs your OK).

Reply **go**, or tell me what to change.
