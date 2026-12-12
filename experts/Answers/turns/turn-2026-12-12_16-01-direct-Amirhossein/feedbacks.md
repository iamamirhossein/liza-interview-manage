# feedbacks — experts/Answers — turn 2026-12-12_16-01 direct-Amirhossein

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
