# Change plan v2 — add question B1 (async model call)

2026-12-12 16:05 · experts/Answers · for your go · replaces v1 with your answers to its questions

## Goal

Add question B1 to the answers repo with three parts:
- the question, verbatim;
- your answer, in your own words;
- three extra problems, labelled as suggested by AI (Claude Code).

It also adds a fixed `solution.py` and tests. The content is in `b1-answer-draft-v2.md` in this folder.

## Decided (`feedbacks.md` 16:05)

1. Keep extra points 4–6, labelled as suggested by AI; drop the type-hints point.
2. Keep your words and order for points 1–3.
3. You push the Architecture first commit to `origin/main` before this plan runs.
4. Folder names keep Liza's IDs: `questions/B1-async-model-call/`.

## Depends on

Architecture's `change-plan-v1.md` (turn `experts/Architecture/turns/turn-2026-12-12_15-55-direct-Amirhossein`)
needs its go first, and you then push its commit. This plan branches from that `origin/main`.

## Paths to change (`REPO_ANSWERS`)

| Path | Owner |
|---|---|
| `questions/B1-async-model-call/README.md` | Answers |
| `questions/B1-async-model-call/solution.py` | Answers |
| `questions/B1-async-model-call/test_solution.py` | Answers |
| `pyproject.toml`, `uv.lock`: add `httpx` (`uv add httpx`) | shared host files, committed with Answers |
| `README.md`: add B1 to the question list | shared host file, committed with Answers |

## Branch

`feature/b1-async-model-call`, from `origin/main`.

## Checks

- `uv run pytest questions/B1-async-model-call`: all 6 tests pass, with no network.
- The commit holds exactly the five paths above.

## Authority

| Item | This plan |
|---|---|
| Code repos involved; branch | `REPO_ANSWERS`; `feature/b1-async-model-call` from `origin/main` |
| Local, path-scoped commits, one per expert area | yes: `Answers: add B1 async model call [direct 2026-12-12_16-01]` |
| Push the feature branch | no |
| Open a PR | no |
| Paid API calls | no (the tests use a fake transport) |
| Contact people or send messages | no |

Reply **go**, or tell me what to change.
