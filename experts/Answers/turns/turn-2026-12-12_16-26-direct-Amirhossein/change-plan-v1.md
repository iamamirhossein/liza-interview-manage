# Change plan v1 — add question B2 (detect_lang)

2026-12-12 16:26 · experts/Answers · for your go

## Goal

Add B2 to the answers repo, in the same shape as B1. The review is `b2-review-v1.md` in this folder.

## Paths to change (`REPO_ANSWERS`)

| Path | Content |
|---|---|
| `questions/B2-detect-lang/README.md` | three sections: the question verbatim; "My answer" with your code exactly as you wrote it; "Suggestions (from AI: Claude Code)" with the Armenian-letters fix, type hints, and one line on the 80 % threshold and on "mixed" for empty text |
| `questions/B2-detect-lang/solution.py` | the improved 13-line version from the review (see question 1) |
| `README.md` | add B2 to the question list (a shared host file, committed with Answers) |

No tests and no complexity section (ADR 0001). No new dependency: only `re` from the standard library.

## Branch

`feature/b2-detect-lang`, from `origin/main` (`1e0764e`, which already holds B1 and the no-tests rule).

## Checks

- `python -c` runs `solution.py` against the review's inputs; the results match the review table, with
  `֏ 500` → mixed. This is an inline check and nothing is committed for it.
- `solution.py` is at most 15 lines.
- The commit holds exactly the three paths.

## Authority

| Item | This plan |
|---|---|
| Code repos involved; branch | `REPO_ANSWERS`; `feature/b2-detect-lang` from `origin/main` |
| Local, path-scoped commits, one per expert area | yes: `Answers: add B2 detect_lang [direct 2026-12-12_16-26]` |
| Push the feature branch | no |
| Open a PR | no |
| Paid API calls | no |
| Contact people or send messages | no |

## Questions

1. **Which code goes into `solution.py`?** Recommendation: **the improved version** (your code with the
   Armenian-letters range and type hints). The README still shows your original under "My answer", and
   the change is labelled as an AI suggestion. The alternative is your code exactly as written, with the
   suggestions in the README only.
2. **Threshold.** Keep 0.8? Recommendation: **keep 0.8.** "Mixed" for a sentence that is one third
   English is defensible, and the README says it is a tunable choice.

Reply **go** (with answers if they differ), or tell me what to change.
