# Change plan v1 — add question C1 (translate into Armenian)

2026-12-12 16:36 · experts/Answers · for your go

## Goal

Add C1 to the answers repo: the question verbatim, the translation and four short notes. The content is
in `c1-answer-draft-v1.md` in this folder.

## Paths to change (`REPO_ANSWERS`)

| Path | Content |
|---|---|
| `questions/C1-translate-to-armenian/README.md` | the draft's README |
| `README.md` | add C1 to the question list (a shared host file, committed with Answers) |

## Branch

`feature/c1-translate-to-armenian`, from `origin/main` (`ec73633`, which holds B1–B3).

## Checks

- The Armenian text is UTF-8 and ends with `։` (U+0589).
- The commit holds exactly the two paths.

## Authority

| Item | This plan |
|---|---|
| Code repos involved; branch | `REPO_ANSWERS`; `feature/c1-translate-to-armenian` from `origin/main` |
| Local, path-scoped commits, one per expert area | yes: `Answers: add C1 Armenian translation [direct 2026-12-12_16-36]` |
| Push the feature branch | no |
| Open a PR | no |
| Paid API calls | no |
| Contact people or send messages | no |

## Questions

1. **Which form of "accepted"?** `ընդունված է` ("is accepted", the literal match) or `ընդունվել է`
   ("has been accepted", common in order notifications). Recommendation: **`ընդունված է`**, since it
   matches the English "is accepted", with the other form named in the notes.
2. **A native check.** Recommendation: **check it yourself, or ask an Armenian speaker you know,
   before go.** It's a one-sentence check, and the interviewer probably reads Armenian.

Reply **go** (with answers if they differ), or tell me what to change.
