# Turn 2026-12-12_16-01 — direct-Amirhossein — experts/Answers
About: Add question B1: problems in an async Telegram bot's blocking model call, with fixes, solution and tests
Status: IN PROGRESS
Continues: —

## What was asked and decided

- The user gave question B1 verbatim and their answer: (1) no try/except for 429/5xx, (2) `requests`
  blocks, use `httpx.AsyncClient`, (3) timeout and max retry (`feedbacks.md` 16:01).
- 16:05 decisions:
  - keep extra points 4–6, labelled as suggested by AI, and drop type hints;
  - the user's points 1–3 stay in their exact words and order;
  - the user pushes the Architecture first commit before this plan runs;
  - folder names keep Liza's IDs.

## AI usage (for AiUsageReport)

- The user's own points: 1–3 above, kept verbatim in the README under "My answer".
- Suggested by Claude Code, and labelled in the README: unsafe response parsing; the missing `Bearer`
  prefix; a new connection per call (reuse one client). Claude Code also wrote `solution.py` and the
  tests.

## Done (deliverables in this folder, commit SHAs)

- `b1-answer-draft-v1.md`, `change-plan-v1.md` (16:01).
- `b1-answer-draft-v2.md`, `change-plan-v2.md` (16:05): the current versions.

## Open items

- Waiting for the go on `change-plan-v2.md`. Blocked until Architecture `change-plan-v1.md` is approved
  and its commit is pushed to `origin/main`.

## Resume notes

- After the go: branch from `origin/main`, write the three files from draft v2, `uv add httpx`, update
  the root README, run the tests, one path-scoped commit, record the SHA. No push.
