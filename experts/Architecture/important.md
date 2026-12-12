# important — Architecture

What a later session in this directory must know quickly. Keep it generic and current, not a log: order
it by topic, never by round or date, and let a decision join its topic's entry and replace what it
changes. Add only what genuinely matters. Hard cap: 30,720 bytes.

## Scope

- Domain: Cross-cutting decisions for the answers repo: stack, layout, conventions, and ADRs.
- Owned paths: `REPO_ANSWERS`: planned — `docs/adr/**` (roster: `experts/roster.md`)
- Build and test: none yet; the repo had no commits at setup (source: `__Manager/turns/turn-2026-12-12_15-48-direct-Amirhossein/discovery-answers-v1.md`)
- Entry points: none yet (source: same discovery report)

## Repo state and layout

- `REPO_ANSWERS` was empty at setup, with an unborn `master` branch. `main` is the agreed default and
  integration branch; the first change plan creates the initial commit there [setup-proposal-v1 q1].
- Layout: one folder per question, `questions/<NN>-<slug>/`, owned by `Answers`; the AI usage record
  lives in `ai-usage/**`, owned by `AiUsageReport` [setup-proposal-v1 q4].

## Stack and readability

- Coding answers are in Python; FastAPI only when a question needs a framework [user decision,
  `turns/turn-2026-12-12_15-55-direct-Amirhossein/feedbacks.md`].
- Everything stays simple, clean and readable: the interviewer must be able to read it fast. Prefer the
  standard library, plain names and small files over cleverness or abstraction [same source].
- Tooling and file conventions: proposed in `change-plan-v1.md` of that turn; current once approved.
