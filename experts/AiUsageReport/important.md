# important — AiUsageReport

What a later session in this directory must know quickly. Keep it generic and current, not a log: order
it by topic, never by round or date, and let a decision join its topic's entry and replace what it
changes. Add only what genuinely matters. Hard cap: 30,720 bytes.

## Scope

- Domain: The final write-up for Liza Studio on how AI agents were used: which questions Claude Code helped with and which of its answers were used.
- Owned paths: `REPO_ANSWERS`: planned — `ai-usage/**` (roster: `experts/roster.md`)
- Build and test: none; documents only (source: `__Manager/turns/turn-2026-12-12_15-48-direct-Amirhossein/discovery-answers-v1.md`)
- Entry points: none yet (source: same discovery report)

## Purpose

- Liza Studio allowed AI agents; at the end the user describes how they were used, which questions
  Claude Code helped with, and which of its answers were used (`task.txt`, the user's words).
- Keep a running record as questions are answered, so the final report is not reconstructed from
  memory. The verbatim `feedbacks.md` and `session-summary.md` files of `experts/Answers` turns are the
  primary source [setup-proposal-v1 q3].

## The report

- The canonical report is `REPO_ANSWERS`: `ai-usage/README.md`. It is written in the user's voice and
  has one table row per question (what I did / what the AI did / what I used), linked from the root
  README [change-plan-v1, `b04dc78`].
- The facts it states, all from the user: Claude Code was the only AI tool used; the user checked the
  Armenian answers (C1–C3) with other apps; the private notes repo is mentioned without a link
  [`feedbacks.md` 2026-12-12 16:51].
- For each new question, add a row from that Answers turn's "AI usage" section. Never claim more than
  the records say.
