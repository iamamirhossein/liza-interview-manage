# Change plan v1 — the AI usage report

2026-12-12 16:48 · experts/AiUsageReport · for your go

## Goal

Add `ai-usage/README.md` to the answers repo: how you worked with Claude Code, and per question what
was yours, what was the AI's and what you used. The content is in `ai-usage-report-draft-v1.md` in this
folder.

## Paths to change (`REPO_ANSWERS`)

| Path | Content |
|---|---|
| `ai-usage/README.md` | the draft's report |
| `README.md` | one line under "Questions" (or a short "AI usage" section) linking to `ai-usage/README.md` (a shared host file, committed with AiUsageReport) |

## Branch

`feature/ai-usage-report`, from `origin/main` (`cc85f12`, which holds B1–B3 and C1–C3).

## Checks

- Every link in the table resolves to an existing question README.
- The table matches the "AI usage" sections of the six Answers turns.
- The commit holds exactly the two paths.

## Authority

| Item | This plan |
|---|---|
| Code repos involved; branch | `REPO_ANSWERS`; `feature/ai-usage-report` from `origin/main` |
| Local, path-scoped commits, one per expert area | yes: `AiUsageReport: add the AI usage report [direct 2026-12-12_16-48]` |
| Push the feature branch | no |
| Open a PR | no |
| Paid API calls | no |
| Contact people or send messages | no |

## Questions

1. **Did a native speaker check C1–C3?** If yes, the last line says "A native speaker checked them."
   If not: "I reviewed them, but they were not checked by a native speaker." Recommendation: **say
   exactly what happened.** Honesty is the point of this report.
2. **The private notes repo.** The draft mentions it but does not link it. Recommendation: **mention it
   without a link.** Offer to share it if the interviewer wants to see the raw prompts.
3. **Anything I missed?** For example, AI use outside these turns (another chat, a search) belongs in
   the report too. Recommendation: **add it if there was any.**

Reply **go** (with answers to question 1, and to 2–3 if they differ), or tell me what to change.
