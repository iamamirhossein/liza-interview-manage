# important — Answers

What a later session in this directory must know quickly. Keep it generic and current, not a log: order
it by topic, never by round or date, and let a decision join its topic's entry and replace what it
changes. Add only what genuinely matters. Hard cap: 30,720 bytes.

## Scope

- Domain: Liza Studio's interview questions and the answers to them, as code and documents, one folder per question.
- Owned paths: `REPO_ANSWERS`: planned — `questions/**` (roster: `experts/roster.md`)
- Build and test: none yet; the repo had no commits at setup (source: `__Manager/turns/turn-2026-12-12_15-48-direct-Amirhossein/discovery-answers-v1.md`)
- Entry points: none yet (source: same discovery report)

## Question folders

- One folder per question: `questions/<ID>-<slug>/`, using Liza's ID (for example `B1`). It holds
  `README.md` and, when code helps, a short `solution.py` (or `app.py`) [setup-proposal-v1 q4; user,
  B1 turn 16:05].
- README order: the question verbatim → "My answer", in the user's exact words → "Extra problems
  (suggested by AI: Claude Code)" when there are any → "The fixed version" [user, B1 turn 16:05].
- No unit tests and no time/space complexity section. Keep the code to a short, direct fix rather than
  a complete production version [user, B1 turn 16:12].
- AI help is part of the deliverable: when Claude Code contributes to an answer, say so in the turn's
  records so `AiUsageReport` can report it (the user's description, `task.txt`).
