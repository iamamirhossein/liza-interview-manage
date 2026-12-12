# Turn 2026-12-12_16-26 — direct-Amirhossein — experts/Answers
About: Add question B2: detect_lang(text) returning hy/ru/en/mixed in at most 15 lines; review the user's answer
Status: IN PROGRESS
Continues: —

## What was asked and decided

- The user gave B2 verbatim and their 13-line answer, and asked for a check and suggestions
  (`feedbacks.md` 16:26).

## AI usage (for AiUsageReport)

- The user's own work: the whole `detect_lang` algorithm and code (per-script counts, max, 80 %
  threshold, "mixed" for no letters).
- From Claude Code: the review, which ran 12 inputs and found the answer correct. One fix: the Armenian
  range `Ա-֏` also counts punctuation and symbols (`֏ 500` → hy); use
  `[Ա-Ֆա-և]`. Also type hints, and a note on the threshold and on empty input.

## Done (deliverables in this folder, commit SHAs)

- `b2-review-v1.md`: verdict, a run table, suggestions, the improved code (verified: `֏ 500` → mixed,
  all other results unchanged).
- `change-plan-v1.md`: `questions/B2-detect-lang/`, branch `feature/b2-detect-lang` from `origin/main`
  `1e0764e`, 2 questions.

## Open items

- Waiting for the go on `change-plan-v1.md`.

## Resume notes

- After the go: branch, write the README (the user's code verbatim under "My answer") and
  `solution.py`, add B2 to the root README, run the inline check, then one path-scoped commit. No push.
