# index — routing

This is the only file a session reads to pick a directory; coordinations have their own index,
`coordinations/index.md`. Never scan the tree. Rows carry no status. They change only when a directory
is created, closed or rescoped. Status lives in each directory: in `important.md`, `session-index.md`
and a turn's `session-summary.md`; for coordinations, in `coordinations/index.md` and each
coordination's `session.md`.

## Experts

| Directory | What it holds | Continue here when the task is about… |
|---|---|---|
| `experts/Architecture` | Stack, layout, conventions and ADRs of the answers repo | Choosing a language or framework, repo structure, tooling, CI, a decision that affects several questions |
| `experts/Answers` | Liza Studio's interview questions and the answers, one folder per question | A new question, answering or revising a question, its code, tests or explanation |
| `experts/AiUsageReport` | The running record and the final report of how AI agents were used | Logging where Claude Code helped, which of its answers were used, the final write-up for Liza Studio |
| `__Manager` | The flow and this project's process records | Process changes, setup, adding directories, upgrades. Never coordinated |

## Coordinations

Work across several experts runs in `coordinations/<stamp>-<Name>/`, through `/liza-coordinate`.
`coordinations/index.md` lists every coordination, newest first, and `suggested-coordinations.md` the
ones approved for later that have not started. Owned paths are in `experts/roster.md`.

## Known upcoming topics — no directory yet

- Per-question stack: a question may need its own language, framework or service; decided in
  `Architecture` when the questions arrive.
- Layer experts (database, frontend, infrastructure): only if several answers turn out to share such a
  layer.
