# Change plan v1 — add question B1 (async model call)

2026-12-12 16:01 · experts/Answers · for your go

## Goal

Add question B1 to the answers repo: the question verbatim, your answer (points 1–3) plus the points
suggested by Claude Code (4–7, marked as such), a fixed `solution.py`, and tests. The content is in
`b1-answer-draft-v1.md` in this folder.

## Depends on

Architecture's `change-plan-v1.md` (turn `experts/Architecture/turns/turn-2026-12-12_15-55-direct-Amirhossein`)
is **not approved yet**. It creates the repo's first commit (`pyproject.toml`, README, layout rules).
This plan runs only after that one is done. Until then, the answers repo has no `main` to branch from.

## Paths to change (`REPO_ANSWERS`)

| Path | Owner |
|---|---|
| `questions/B1-async-model-call/README.md` | Answers |
| `questions/B1-async-model-call/solution.py` | Answers |
| `questions/B1-async-model-call/test_solution.py` | Answers |
| `pyproject.toml`, `uv.lock`: add `httpx` as a dependency (`uv add httpx`) | shared host file, committed with Answers |
| `README.md`: add B1 to the question list | shared host file, committed with Answers |

## Branch

`feature/b1-async-model-call`, from `origin/main` (from local `main` if you haven't pushed the first
commit yet; see question 3).

## Checks

- `uv run pytest questions/B1-async-model-call`: all 6 tests pass, with no network.
- The commit holds exactly the five paths above.

## Authority

| Item | This plan |
|---|---|
| Code repos involved; branch | `REPO_ANSWERS`; `feature/b1-async-model-call` |
| Local, path-scoped commits, one per expert area | yes: `Answers: add B1 async model call [direct 2026-12-12_16-01]` |
| Push the feature branch | no |
| Open a PR | no |
| Paid API calls | no (the tests use a fake transport) |
| Contact people or send messages | no |

## Questions

1. **Claude Code's extra points (4–7).** Keep all four, marked "suggested by Claude Code"?
   Recommendation: **keep 4, 5 and 6; drop 7.** The question asks for problems with behaviour, and 7
   is only style.
2. **Your wording of 1–3.** I reordered them (the blocking call first, since it's the most serious
   bug in an async bot) and fixed the grammar. Recommendation: **accept.** Or I'll put back your exact
   words and order.
3. **Branch base, if you haven't pushed the first commit.** Recommendation: **push the first commit
   (Architecture question 1) before go**, so this branch starts from `origin/main`.
4. **Folder name.** I used `questions/B1-async-model-call/`, keeping Liza's ID `B1` in place of the
   `<NN>` in the layout rule. Recommendation: **keep Liza's IDs**, so the interviewer can match each
   answer to their sheet.

Reply **go** (with answers to the questions if they differ), or tell me what to change.
