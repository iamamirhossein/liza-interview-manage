# experts — roster

Coordinators read this file to assign work. Owned paths are defaults: each round narrows or confirms
them, and a dispatch-mode plan names the integration owner for the shared host files. Changes to the
roster are proposed in a round's summary and applied at its close.

Paths are relative to each directory's root. The roots are in `.env`: `REPO_ANSWERS` = the interview answers repo.

| Expert | Domain | Default owned paths | Default agent | Human owner | Notes |
|---|---|---|---|---|---|
| `Architecture` | Cross-cutting decisions for the answers repo: stack, layout, conventions, and ADRs. | `REPO_ANSWERS`: planned — `docs/adr/**` | xhigh | Amirhossein | |
| `Answers` | Liza Studio's interview questions and the answers to them, as code and documents, one folder per question. | `REPO_ANSWERS`: planned — `questions/**` | xhigh | Amirhossein | |
| `AiUsageReport` | The final write-up for Liza Studio on how AI agents were used: which questions Claude Code helped with and which of its answers were used. | `REPO_ANSWERS`: planned — `ai-usage/**` | xhigh | Amirhossein | |

## Shared host files

These have no default owner. A dispatch-mode plan names their integration owner; otherwise, the session
that changes them commits them with the expert area that needed them.

- `REPO_ANSWERS`: `README.md`, root manifests and lockfiles (`pyproject.toml`, `uv.lock`,
  `requirements*.txt`, …), `.gitignore`, `.github/**`
