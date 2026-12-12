# Change plan v1 — add question B3 (system prompt)

2026-12-12 16:31 · experts/Answers · for your go

## Goal

Add B3 to the answers repo: the question verbatim, and the new system prompt with a short "why". The
content is in `b3-answer-draft-v1.md` in this folder.

## Paths to change (`REPO_ANSWERS`)

| Path | Content |
|---|---|
| `questions/B3-system-prompt/README.md` | the draft's README |
| `README.md` | add B3 to the question list (a shared host file, committed with Answers) |

There is no `solution.py`: the answer is prompt text. That fits ADR 0001's "when code helps".

## Branch

`feature/b3-system-prompt`, from `origin/main` (`d576b52`, which holds B1, B2 and the no-tests rule).

## Checks

- The README renders: one fenced `text` block holds the whole prompt.
- The commit holds exactly the two paths.

## Authority

| Item | This plan |
|---|---|
| Code repos involved; branch | `REPO_ANSWERS`; `feature/b3-system-prompt` from `origin/main` |
| Local, path-scoped commits, one per expert area | yes: `Answers: add B3 system prompt [direct 2026-12-12_16-31]` |
| Push the feature branch | no |
| Open a PR | no |
| Paid API calls | no |
| Contact people or send messages | no |

## Questions

1. **Your own answer.** This prompt is entirely AI-written. Recommendation: **read it and change
   anything you would phrase differently**, or send your own version. Your version goes under "My
   answer", with the AI draft kept as "Suggestions", as in B1 and B2. That makes the AI usage report
   more honest about what is yours.
2. **Keep the "Why it answered in Russian" section?** Recommendation: **yes**. It's two sentences,
   and it shows you understand the cause, not just the fix.

Reply **go** (with answers if they differ), or tell me what to change.
