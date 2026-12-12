# feedbacks — experts/Answers — turn 2026-12-12_16-01 direct-Amirhossein

## 2026-12-12 16:12 — input
> we don't need any unit test and complexity

Answers to the follow-up questions (AskUserQuestion):
> For B1, how simple should the fixed code be? → "Short fix (Recommended)" (one small async function, no retry loop; retry mentioned in the README only)
> Should 'no unit tests, no complexity' apply to the whole project, or only to B1? → "Whole project (Recommended)"

**Answered by:** `REPO_ANSWERS` commit `44f3709` on `feature/b1-async-model-call` (B1 with no tests, short `solution.py`, no complexity section); the project-wide part went to `experts/Architecture` `change-plan-v2.md` in turn `turn-2026-12-12_15-55-direct-Amirhossein`

## 2026-12-12 16:10 — input
> go on B1

**Answered by:** `REPO_ANSWERS` commit on `feature/b1-async-model-call` (see `session-summary.md`). This approves `change-plan-v2.md`.

## 2026-12-12 16:05 — input
> 1- agreed, but mention AI said extras 2- keep my words 3- yes 4- yes

**Answered by:** `b1-answer-draft-v2.md`, `change-plan-v2.md`

## 2026-12-12 16:01 — input
> Answers add question B1. This code calls a model in an async Telegram bot. List at least 3 problems and how to fix them: and code is: async def ask(text):
>     r = requests.post(URL, json={"model": MODEL,
>         "messages": [{"role": "user", "content": text}]},
>         headers={"Authorization": KEY})
>     return r.json()["choices"][0]["message"]["content"] also my answer is like this: 1- there is no try/except to handle error to process 429 or 5xx or...
> 2- there is a blocker in "requests" because it's synchronous, we can use httpx.AsyncClient
> 3- we might can have request timeout and max retry

**Answered by:** `b1-answer-draft-v1.md`, `change-plan-v1.md`
