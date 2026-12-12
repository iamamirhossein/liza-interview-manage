# feedbacks — experts/Answers — turn 2026-12-12_16-26 direct-Amirhossein

## 2026-12-12 16:28 — input
> go

**Answered by:** the `REPO_ANSWERS` commit on `feature/b2-detect-lang` (see `session-summary.md`). It approves `change-plan-v1.md` with its recommendations: the improved code in `solution.py`, and threshold 0.8.

## 2026-12-12 16:26 — input
> Answer next question is: B2. Write a function detect_lang(text) returning "hy", "ru", "en" or "mixed" (up to 15 lines, Python). and my short answer is: import re
>
> def detect_lang(text):
>     counts = {
>         "hy": len(re.findall(r"[Ա-֏]", text)),
>         "ru": len(re.findall(r"[Ѐ-ӿ]", text)),
>         "en": len(re.findall(r"[a-zA-Z]", text)),
>     }
>     total = sum(counts.values())
>     if total == 0:
>         return "mixed"
>     lang = max(counts, key=counts.get)
>     return lang if counts[lang] / total >= 0.8 else "mixed". please check my answer and gimme your suggestion, or if it needs improvement show me the answer

**Answered by:** `b2-review-v1.md`, `change-plan-v1.md`
