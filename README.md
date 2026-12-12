# Liza Interview — manage repo

This is the shared memory of Liza Interview. AI agents work here in **experts** (`experts/`, one area each)
and **coordinations** (`coordinations/`, work across areas). Every request is kept word for word and
every round is committed, so any session can continue where the last one stopped.

## Use it

| To | Say (in Codex, `$` instead of `/`) |
|---|---|
| Work in one area | `/liza-plan <Expert> <request>`, for example `/liza-plan Answers add question 1: <the question, verbatim>` |
| Let the agent pick the area | `/liza-plan <request>` |
| Continue in a new session | the resume line at the end of the agent's last reply |
| Work across areas | `/liza-coordinate <Name> <request>`, for example `/liza-coordinate FinalReport write the AI usage report from every answered question` |
| Find a coordination | `coordinations/index.md`, newest first |
| Start a coordination that was set aside for later | `suggested-coordinations.md`: each entry ends with the command that starts it |
| Close a finished coordination | say `close the coordination` in it. You decide where each open item goes |
| Get a plan for another agent to execute | ask for an "implementation plan" in a turn |
| Add a repo or folder | `Add <path> to the project.` |
| Get a newer flow | `Upgrade the flow.` |

Without the per-machine commands, open the agent inside this repo and say `plan <Expert>: <request>`
or `coordinate <Name>: <request>`.

## Experts

| Expert | Owns |
|---|---|
| `Architecture` | stack, layout and conventions of the answers repo; `docs/adr/**` |
| `Answers` | the interview questions and their answers; `questions/**` |
| `AiUsageReport` | the record and final report of how AI was used; `ai-usage/**` |

Routing is in `index.md`, coordinations in `coordinations/index.md`, owned paths in
`experts/roster.md`, and settings and authority defaults in `AGENTS.md`.

## Good to know

- Every round ends with a line like `Manage: 3f2c1a9 pushed`. A reply without it is unfinished, so ask
  for it.
- Code changes start with a short plan, and nothing changes until you say `go`. The plan states the
  authority: branch, push, PR, migrations, deploys, spending. Work happens on a feature branch with
  local commits; pushes and PRs happen only as approved.
- A turn in one expert changes only that expert's paths. A coordination round runs in **simple mode**,
  where the coordinator does the work itself with the experts' recorded context, or in **dispatch
  mode**, where expert agents do it and the coordinator verifies their work and never codes. The
  round's summary says which; your request can choose.
- The agent does no extra work on the side. Work that belongs to a later coordination is listed in
  `suggested-coordinations.md`, and only after you say so.
- Several people can work in different experts, or the same one, at the same time. Only one person
  works on a coordination at a time.

## Another machine or teammate

Clone this repo, open the agent in it, and say `Set me up on this machine.`
