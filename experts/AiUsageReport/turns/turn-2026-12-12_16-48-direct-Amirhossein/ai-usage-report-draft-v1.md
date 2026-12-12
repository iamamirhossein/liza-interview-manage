# AI usage report — draft v1

2026-12-12 16:48 · experts/AiUsageReport · the proposed `ai-usage/README.md` in the answers repo,
written in your voice ("I"). Sources: the "AI usage" section of each turn's `session-summary.md`, and
the verbatim `feedbacks.md` files in `experts/Answers` and `experts/Architecture`.

---

````markdown
# How I used AI

Liza Studio allowed AI agents for this stage. I used **Claude Code** (Anthropic's coding agent) for
every question. Below is exactly what I wrote myself and what came from the AI. Inside each question's
README, AI-written parts are labelled too.

## How I worked

- I gave Claude Code each question word for word. When I had an answer, I gave it mine first and asked
  for a review.
- Claude Code wrote a short plan and a draft first. Nothing went into this repo until I approved it.
- I made the decisions about the repo: Python, FastAPI only if needed, everything short and readable,
  no unit tests and no complexity sections. Claude Code wrote the setup files and the decision record
  (`docs/adr/0001-…`) from those decisions.
- Every prompt and reply is kept in a separate private notes repo, so this report is based on those
  records, not on memory.

## Per question

| Question | What I did | What the AI did | What I used |
|---|---|---|---|
| [B1](../questions/B1-async-model-call/README.md) — async model call | Found 3 problems: no error handling for 429/5xx, blocking `requests` (use `httpx.AsyncClient`), no timeout or retry | Added 3 more: unsafe response parsing, missing `Bearer` prefix, a new connection per call; wrote `solution.py` | My 3 points, word for word; the AI's 3 points, labelled; the short fixed version (I asked for it to be short, with no tests) |
| [B2](../questions/B2-detect-lang/README.md) — `detect_lang` | Wrote the whole function: count letters per script, take the largest, "mixed" below 80 % | Reviewed it on 12 inputs: correct. Found that the Armenian range also counted symbols (`֏ 500` → "hy") and suggested a letters-only range and type hints | My code, word for word, as "My answer"; the AI's fix in `solution.py` |
| [B3](../questions/B3-system-prompt/README.md) — system prompt | Reviewed and approved | Wrote the whole prompt and the "why it answered in Russian" note | The AI's text, unchanged |
| [C1](../questions/C1-translate-to-armenian/README.md) — translation | Reviewed and approved | Wrote the translation and notes | The AI's text, unchanged |
| [C2](../questions/C2-translate-to-armenian/README.md) — translation | Reviewed and approved | Wrote the translation and notes | The AI's text, unchanged |
| [C3](../questions/C3-answer-in-armenian/README.md) — answer in Armenian | Reviewed and approved | Wrote the 3-sentence answer, the English line and the notes | The AI's text, unchanged |

## In short

- **Mostly mine:** B1 (core points) and B2 (the whole solution). The AI reviewed them and added
  smaller improvements.
- **Mostly the AI's, reviewed by me:** B3, C1, C2 and C3.
- Claude Code is not a native Armenian speaker and said so for C1–C3. {{NATIVE CHECK SENTENCE}}
````

## Open placeholder

- `{{NATIVE CHECK SENTENCE}}` depends on question 1 of `change-plan-v1.md`.
