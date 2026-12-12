# Turn 2026-12-12_16-01 — direct-Amirhossein — experts/Answers
About: Add question B1: problems in an async Telegram bot's blocking model call, with fixes, solution and tests
Status: IN PROGRESS
Continues: —

## What was asked and decided

- The user gave question B1 verbatim and their answer: (1) no try/except for 429/5xx, (2) `requests`
  blocks, use `httpx.AsyncClient`, (3) timeout and max retry (`feedbacks.md` 16:01).

## AI usage (for AiUsageReport)

- The user's own points: 1–3 above.
- Suggested by Claude Code: unsafe response parsing; missing `Bearer` prefix; a new connection per call
  (reuse one client); missing type hints. Also the reordered and reworded table, `solution.py` and
  the test list in `b1-answer-draft-v1.md`.

## Done (deliverables in this folder, commit SHAs)

- `b1-answer-draft-v1.md`: README, `solution.py` and the test list.
- `change-plan-v1.md`: 5 paths, branch `feature/b1-async-model-call`, 4 questions.

## Open items

- Waiting for the go; blocked until Architecture `change-plan-v1.md` creates the repo's first commit.

## Resume notes

- After both goes: branch, write the three files from the draft, `uv add httpx`, update the root README,
  run the tests, one path-scoped commit, record the SHA. No push.
