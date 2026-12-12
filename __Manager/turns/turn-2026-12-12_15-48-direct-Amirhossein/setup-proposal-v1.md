# Setup proposal v1 — Liza Interview

2026-12-12 15:48 · for your approval · evidence: `discovery-answers-v1.md` in this folder · nothing
outside this setup turn exists yet

## 1. Experts

The answers repo is empty and the questions are not known yet, so every owned path is *planned*.

| # | Expert | Domain (one sentence) | Owned paths | Evidence | Default agent | Human owner |
|---|---|---|---|---|---|---|
| 1 | `Architecture` | Cross-cutting decisions for the answers repo: stack, layout, conventions, and ADRs. | `REPO_ANSWERS`: planned — `docs/adr/**` | rule: `Architecture` is always created (`setup.md` §4) | xhigh | Amirhossein |
| 2 | `Answers` | Liza Studio's interview questions and your answers to them, as code and documents, one folder per question. | `REPO_ANSWERS`: planned — `questions/**` | setup answers 2 and 3 (`feedbacks.md` 2026-12-12 15:48) | xhigh | Amirhossein |
| 3 | `AiUsageReport` | The final write-up for Liza Studio on how you used AI agents: which questions Claude Code helped with, and which of its answers you used. | `REPO_ANSWERS`: planned — `ai-usage/**` | setup answer 3: "at the end I will describe them how I used and what was the questions I have got help from Claude code" | xhigh | Amirhossein |

The globs do not overlap: `docs/adr/**`, `questions/**` and `ai-usage/**` are separate top-level trees.

## 2. Shared host files (no default owner)

- `REPO_ANSWERS`: `README.md`, root manifests and lockfiles (for example `pyproject.toml`,
  `uv.lock`, `requirements*.txt`), `.gitignore`, and CI files (`.github/**`) once they exist.

## 3. Known upcoming topics (listed in `index.md`; no directory yet)

- Per-question stack: one question may need its own language, framework or service. Decide it in
  `Architecture` when the questions arrive.
- Layer experts (database, frontend, infrastructure): only if the questions turn out to need a layer
  that several answers share.

## 4. Settings

| Setting | Proposed |
|---|---|
| Command prefix | `liza`: `/liza-plan`, `/liza-coordinate` (free: `~/.claude/skills/` holds only `iac-*`, `lingomi-*`, `synced`) |
| Manage branch | `main` (`git branch --show-current`) |
| Time zone for turn stamps | `Asia/Yerevan` (`timedatectl`; UTC+4 with no daylight saving, so no fixed offset is needed) |
| Your handle | `Amirhossein` (`git config user.name`) |
| Claude experts | `opus` at `high`, `xhigh` (default), `max` |
| Codex experts | none: Codex is not installed (`~/.codex/` does not exist) |
| This repo's remote | `origin` = `git@github.com:iamamirhossein/liza-interview-manage.git` (setup answer 4); template kept as `flow` = `https://github.com/FarhadGhE/flow` (already renamed) |

## 5. Directories

| Key (`.env`) | Kind | Remote | Integration branch | Protected | Feature prefix | Restricted commands |
|---|---|---|---|---|---|---|
| `REPO_ANSWERS` | code and documents | `git@github.com:iamamirhossein/liza-interview-answers.git` | `main` (see question 1) | `main` | `feature/` | none found |

## 6. Authority defaults

| Item | Default |
|---|---|
| Code repos involved; branch `<feature prefix><kebab-name>` from a fresh integration branch | stated per plan or round |
| Local, path-scoped commits on the feature branch, one per expert area | always on |
| Push the feature branch at round close (never a protected branch) | no |
| Open a PR into the integration branch | no |
| Paid API calls (none found in discovery) | no; budget $0 |
| Contact people or send messages (including Liza Studio) | no |

## 7. What round 2 creates

In this manage repo:

- root: `AGENTS.md` (replaces the "not set up yet" file), `CLAUDE.md`, `README.md` (replaces the
  template manual), `index.md`, `suggested-coordinations.md`, `.env.example`; the template `LICENSE` is
  removed;
- `__Manager/important.md` (the header only);
- `experts/roster.md`, `coordinations/index.md`;
- `experts/Architecture/`, `experts/Answers/` and `experts/AiUsageReport/`, each with `task.txt`,
  `important.md` and `session-index.md`;
- it then adds `origin` and runs `git push -u origin main`.

Nothing is written in `REPO_ANSWERS` during setup.

## 8. What round 2 installs on this machine (only with your yes)

Claude Code (found at `~/.claude/`):

- `~/.claude/skills/liza-plan/SKILL.md`
- `~/.claude/skills/liza-coordinate/SKILL.md`
- `~/.claude/agents/liza-expert-high.md`, `liza-expert-xhigh.md`, `liza-expert-max.md`

## 9. Questions

1. **Integration branch for the answers repo.** It has no commits yet; its unborn branch is `master`.
   Recommendation: **make `main` the default and integration branch, with no `dev`.** The first
   change plan creates the initial commit on `main`, and work after that goes on `feature/` branches.
2. **Should feature branches be pushed and PRs opened by default?** You are the only person working
   in this repo. Recommendation: **keep both at "no" by default and tick them per plan.** The flow's
   safety stays on, and it costs you one word per plan.
3. **Is a separate `AiUsageReport` expert worth it?** Recommendation: **yes.** It keeps a running
   record of where Claude Code helped as each question is answered, so the final write-up isn't
   reconstructed from memory at the end. The alternative is to fold it into `Answers`.
4. **One folder per question under `questions/`?** For example `questions/01-<slug>/` holding
   `README.md` (the question verbatim and your answer) plus its code. Recommendation: **yes.**
   `Architecture` can change this later.
5. **Install the Claude Code commands and agents listed in §8?** Recommendation: **yes.**

Reply **approve**, or tell me what to change.
