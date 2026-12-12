# Liza Interview — manage repo

This is Liza Interview's manage repo, run by the flow. For any request, read `__Manager/AGENTS.md` (which
procedure applies) and `__Manager/process/rules.md` first. Route with `index.md`; coordinations are
listed in `coordinations/index.md`, and the ones waiting to start in `suggested-coordinations.md`. On a
machine without `.env`, run `__Manager/process/join.md` first.

## The project

An interview stage with Liza Studio: Liza Studio prepared questions, and the answers (code and
documents) live in the `REPO_ANSWERS` repo. Liza Studio allowed the use of AI agents; at the end, the
candidate describes how AI was used and which questions Claude Code helped with and whose answers were
used.

## Settings

| Setting | Value |
|---|---|
| Command prefix | `liza`: `/liza-plan`, `/liza-coordinate` (in Codex, `$` instead of `/`) |
| Manage branch | `main` |
| Turn stamps | `Asia/Yerevan` |
| Claude experts | `opus`: `liza-expert-high` (narrow fixes), `-xhigh` (default), `-max` (hardest design) |
| Codex experts | not installed on any machine yet |
| Flow template | remote `flow`, `https://github.com/FarhadGhE/flow`; version in `__Manager/process/VERSION` |

## Directories

| Key (`.env`) | Kind | Remote | Integration branch | Protected | Feature prefix | Restricted commands |
|---|---|---|---|---|---|---|
| `REPO_ANSWERS` | code and documents | `git@github.com:iamamirhossein/liza-interview-answers.git` | `main` | `main` | `feature/` | none yet |

`REPO_ANSWERS` had no commits at setup (its unborn branch was `master`). The first change plan creates
the initial commit on `main`, the default and integration branch; later work goes on `feature/`
branches.

## Authority defaults

Every change plan and coordination summary starts from these rows. A tick applies to that plan or round
only.

| Item | Default |
|---|---|
| Code repos involved; branch `<feature prefix><kebab-name>` from a fresh integration branch | stated per plan or round |
| Local, path-scoped commits on the feature branch, one per expert area | always on |
| Push the feature branch at round close (never a protected branch) | no |
| Open a PR into the integration branch | no |
| Paid API calls | no; budget $0 |
| Contact people or send messages (including Liza Studio) | no |

## Project rules

Locked rules for the whole project, added when the user decides them. Keep this file short; area rules
belong in `experts/<Name>/important.md`.

- Answers live one folder per question, `questions/<ID>-<slug>/`, using Liza's question ID. Each folder
  has a `README.md` with the question verbatim and the answer, plus, when code helps, a short
  `solution.py` (or `app.py`) (setup-proposal-v1 question 4; Liza IDs: the user, 2026-12-12 16:05).
- Code is Python; FastAPI only when a question needs a framework. Keep everything simple and quick for
  the interviewer to read. No unit tests and no time/space complexity sections (the user, 2026-12-12
  15:55 and 16:12; `REPO_ANSWERS` ADR 0001).
