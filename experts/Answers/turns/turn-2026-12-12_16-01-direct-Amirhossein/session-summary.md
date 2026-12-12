# Turn 2026-12-12_16-01 — direct-Amirhossein — experts/Answers
About: Add question B1: problems in an async Telegram bot's blocking model call, with fixes, solution and tests
Status: IN PROGRESS
Continues: —

## What was asked and decided

- The user gave question B1 verbatim and their answer: (1) no try/except for 429/5xx, (2) `requests`
  blocks, use `httpx.AsyncClient`, (3) timeout and max retry (`feedbacks.md` 16:01).
- 16:05:
  - keep extra points 4–6, labelled as suggested by AI, and drop type hints;
  - the user's words and order stay as they are;
  - folder names keep Liza's IDs.
- 16:10: "go on B1" approved `change-plan-v2.md`.
- 16:12, during the work: "we don't need any unit test and complexity". Then: a short fix with no retry
  loop, and this applies to the whole project. The tests and the 50-line solution from draft v2 were
  dropped; nothing of them was written to disk.

## AI usage (for AiUsageReport)

- The user's own points: 1–3, kept verbatim in the README under "My answer".
- Suggested by Claude Code, and labelled in the README: unsafe response parsing; the missing `Bearer`
  prefix; a new connection per call. Claude Code also wrote `solution.py`; the user chose its short
  form.

## Done (deliverables in this folder, commit SHAs)

- `b1-answer-draft-v1.md`, `change-plan-v1.md`, `b1-answer-draft-v2.md`, `change-plan-v2.md`.
- `REPO_ANSWERS` `feature/b1-async-model-call` @ `44f3709`, from `origin/main` `85cbc9e`, local only:
  - `questions/B1-async-model-call/README.md` and `solution.py` (25 lines);
  - `httpx` added to `pyproject.toml` / `uv.lock`;
  - B1 listed in the root `README.md`.
- Check: an inline smoke run with `httpx.MockTransport` (not committed): 200 → the answer text; 429 →
  the "try again later" message; a 200 body without `choices` → the "try again later" message.

## Open items

- Push `feature/b1-async-model-call` and merge it into `main`: not in this plan's authority. The user
  does it, or a next plan allows it.

## Resume notes

- The project-wide "no tests, no complexity" rule is Architecture's `change-plan-v2.md`.
