# B1 answer — draft v2

2026-12-12 16:05 · experts/Answers · the proposed content of `questions/B1-async-model-call/`.
Changes from v1, per your answers (`feedbacks.md` 16:05):
- your answer is kept in your own words and order;
- the extra points are in their own section, labelled as suggested by AI (Claude Code);
- the type-hints point is dropped.

---

## File 1 — `questions/B1-async-model-call/README.md`

````markdown
# B1 — Calling a model from an async Telegram bot

## Question (verbatim)

This code calls a model in an async Telegram bot. List at least 3 problems and how to fix them:

```python
async def ask(text):
    r = requests.post(URL, json={"model": MODEL,
        "messages": [{"role": "user", "content": text}]},
        headers={"Authorization": KEY})
    return r.json()["choices"][0]["message"]["content"]
```

## My answer

1- there is no try/except to handle error to process 429 or 5xx or...
2- there is a blocker in "requests" because it's synchronous, we can use httpx.AsyncClient
3- we might can have request timeout and max retry

## Extra problems (suggested by AI: Claude Code)

| # | Problem | Fix |
|---|---|---|
| 4 | **Unsafe parsing.** `["choices"][0]["message"]["content"]` raises `KeyError` / `IndexError` on an error body or an empty `choices`, and `content` can be `null`. | Read it inside `try`, and turn a bad shape or an empty answer into a clear error. |
| 5 | **Probably wrong auth header.** OpenAI-style APIs expect `Authorization: Bearer <key>`, not the bare key. | `headers={"Authorization": f"Bearer {KEY}"}` |
| 6 | **A new connection per message.** Each call opens a new TCP/TLS connection, which is slow. | Create one `AsyncClient` when the bot starts and reuse it. |

## The fixed version

[`solution.py`](solution.py) applies all six fixes:

- `httpx.AsyncClient` with a timeout;
- retries 429 and 5xx up to 3 times, waiting 1 s, then 2 s, or `Retry-After` when the server sends it;
- a clear `ModelError` for anything else. The bot handler catches it and replies with a friendly message
  instead of crashing.

## Run the tests

```sh
uv run pytest questions/B1-async-model-call
```

The tests use a fake transport (`httpx.MockTransport`), so they make no real network calls.
````

## File 2 — `questions/B1-async-model-call/solution.py`

```python
"""B1: the fixed `ask` function, a non-blocking and safe model call for an async Telegram bot."""

import asyncio
import os

import httpx

URL = os.environ.get("MODEL_URL", "https://api.example.com/v1/chat/completions")
MODEL = os.environ.get("MODEL_NAME", "example-model")
KEY = os.environ.get("MODEL_API_KEY", "")

RETRY_STATUSES = {429, 500, 502, 503, 504}
MAX_ATTEMPTS = 3


class ModelError(Exception):
    """The model call failed. The bot shows a friendly message instead of crashing."""


async def ask(client: httpx.AsyncClient, text: str) -> str:
    """Send one user message to the model and return its answer."""
    payload = {"model": MODEL, "messages": [{"role": "user", "content": text}]}
    headers = {"Authorization": f"Bearer {KEY}"}

    for attempt in range(1, MAX_ATTEMPTS + 1):
        try:
            response = await client.post(URL, json=payload, headers=headers)
        except httpx.TransportError:  # timeout, connection reset, DNS failure
            response = None

        if response is not None and response.status_code not in RETRY_STATUSES:
            break
        if attempt == MAX_ATTEMPTS:
            raise ModelError("the model did not answer after retries")
        await asyncio.sleep(wait_seconds(response, attempt))

    if response.is_error:  # 400, 401, 404 ...: retrying would not help
        raise ModelError(f"model call failed with HTTP {response.status_code}")
    return read_answer(response)


def wait_seconds(response: httpx.Response | None, attempt: int) -> float:
    """Respect Retry-After when the server sends it; otherwise wait 1 s, 2 s, 4 s ..."""
    retry_after = response.headers.get("Retry-After", "") if response is not None else ""
    if retry_after.isdigit():
        return min(int(retry_after), 30)
    return 2 ** (attempt - 1)


def read_answer(response: httpx.Response) -> str:
    """Take the answer text out of the response, or raise ModelError if it is missing."""
    try:
        content = response.json()["choices"][0]["message"]["content"]
    except (ValueError, KeyError, IndexError, TypeError) as error:
        raise ModelError("unexpected response from the model") from error
    if not content:
        raise ModelError("the model returned an empty answer")
    return content


def make_client() -> httpx.AsyncClient:
    """One client for the whole bot: it reuses connections and sets the timeouts."""
    return httpx.AsyncClient(timeout=httpx.Timeout(30.0, connect=5.0))
```

## File 3 — `questions/B1-async-model-call/test_solution.py`

Plain pytest with `asyncio.run`, so no async test plugin is needed. `asyncio.sleep` is replaced so the
tests don't actually wait. Six tests:

1. A good response returns the answer text.
2. 429 and then 200: it retries and succeeds, and it waits for the `Retry-After` value.
3. 503 three times: it raises `ModelError`.
4. 401: it raises `ModelError` at once, without retrying.
5. An error body without `choices`: it raises `ModelError`, not `KeyError`.
6. The request sends `Authorization: Bearer <key>`.
