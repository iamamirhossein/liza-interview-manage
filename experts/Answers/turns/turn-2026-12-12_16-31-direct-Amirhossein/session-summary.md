# Turn 2026-12-12_16-31 — direct-Amirhossein — experts/Answers
About: Add question B3: rewrite a system prompt so the bot answers in the user's language, keeps names and code, and doesn't make things up
Status: IN PROGRESS
Continues: —

## What was asked and decided

- The user gave B3 verbatim, with no answer of their own (`feedbacks.md` 16:31).

## AI usage (for AiUsageReport)

- The whole B3 answer is from Claude Code: the new system prompt (sections for language, not
  translating, and not knowing) and the "why it answered in Russian" note. The user reviewed it and
  accepted it unchanged ("go", 16:33).

## Done (deliverables in this folder, commit SHAs)

- `b3-answer-draft-v1.md`: the README with the prompt.
- `change-plan-v1.md`: `questions/B3-system-prompt/README.md` plus the root README list, branch
  `feature/b3-system-prompt` from `origin/main` `d576b52`, 2 questions.

- 16:33 "go": the user accepted the AI-written prompt as is. `REPO_ANSWERS` `feature/b3-system-prompt`
  @ `3422fe0`, from `origin/main` `d576b52`, local only:
  - `questions/B3-system-prompt/README.md`, whose answer is labelled "written with AI: Claude Code";
  - B3 added to the root README.

## Open items

- The user pushes `feature/b3-system-prompt` and merges its PR.

## Resume notes

- Nothing pending in this turn beyond the user's push and merge.
