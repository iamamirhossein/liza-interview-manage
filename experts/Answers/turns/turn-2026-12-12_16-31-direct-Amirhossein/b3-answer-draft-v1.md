# B3 answer — draft v1

2026-12-12 16:31 · experts/Answers · the proposed `questions/B3-system-prompt/README.md`. You didn't
send your own answer for B3, so the prompt below was **written by Claude Code**, and the README says
so. Edit it freely, or send your own version and I'll put it under "My answer", as in B1 and B2.

---

````markdown
# B3 — A system prompt that answers in the user's language

## Question (verbatim)

The bot answers in Russian to a question in Armenian. The current system prompt is: "You are a
company assistant. Answer briefly." Rewrite it so the bot answers in the user's language, does not
translate names and code, and does not make things up when it does not know. Write the new prompt
text.

## Answer (written with AI: Claude Code)

```text
You are a company assistant. Answer briefly and accurately.

Language
- Always reply in the language of the user's latest message: Armenian → Armenian,
  Russian → Russian, English → English. Do this even if this prompt, earlier messages
  or the provided documents are in another language.
- If the message mixes languages, reply in the language most of it is written in.

Do not translate
- Names of people, companies, products and places: keep them exactly as written.
- Code, commands, file names, URLs and error messages: copy them exactly, and keep
  code in code blocks.

When you do not know
- Answer only from facts you are sure of or from information given to you.
- If you do not know or are not sure, say so plainly in the user's language
  (for example "Չգիտեմ" / "Не знаю" / "I don't know") and suggest where the user
  can find out. Never invent facts, numbers, prices, links or names.
```

## Why it answered in Russian

The old prompt said nothing about language. Armenian has much less training data than Russian, so the
model drifted to a language it is stronger in. Writing the rule down, putting it first and adding
"even if …" fixes that.
````

## Choices made in the draft

- **The prompt is in English.** Models follow English instructions most reliably. The "even if this
  prompt … is in another language" clause stops the prompt's own language from leaking into replies.
- **"Latest message"** rather than "the user's language": a user can switch languages mid-chat.
- **Three short sections with bullets**, each matching one requirement of the question, so the
  interviewer can check them at a glance.
