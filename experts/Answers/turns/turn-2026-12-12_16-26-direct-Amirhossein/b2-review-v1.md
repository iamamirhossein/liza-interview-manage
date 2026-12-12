# B2 review — v1

2026-12-12 16:26 · experts/Answers · a review of your `detect_lang` answer

## Verdict

**Your answer is correct and fits the limit** (13 lines with the import). It counts letters per script,
takes the largest, and returns "mixed" when no script reaches 80 %. It is clear and short, which is
right for this repo. Only one small fix is worth making.

## What I ran (Python 3.13, your code unchanged)

| Input | Result | OK? |
|---|---|---|
| `Բարև, ինչպե՞ս ես։` | hy | yes |
| `Привет, как дела?` | ru | yes |
| `Hello, how are you?` | en | yes |
| `Привет, how are you?` | mixed | yes |
| `OK, спасибо большое за помощь` | ru | yes (one English word stays under the 20 % threshold) |
| `Ёжик` | ru | yes |
| `café résumé naïve` | en | yes (accented letters are ignored, the rest is Latin) |
| `""`, `12345 !!!` | mixed | acceptable: the four allowed outputs leave no "unknown" |
| `Ես սիրում եմ Python` | mixed | debatable: 12 Armenian letters vs 6 Latin = 67 %, below 80 % |
| `֏ 500` | **hy** | **wrong**: `֏` is the dram currency sign, not a letter |

## Suggestions (from AI: Claude Code)

1. **Count Armenian letters only.** `Ա-֏` is the whole Armenian block, so it also counts
   punctuation and symbols (`՚ ՛ ՜ ՝ ՞ ՟ ։ ֊ ֏`). `[Ա-Ֆա-և]` covers the capital
   letters, the small letters and the ligature `և`. This is the one real fix.
2. **Type hints** (`text: str) -> str`): they make it read faster and add no lines.
3. **Not changed, but worth one sentence in the README:** the 80 % threshold is a choice. A lower
   value (for example 0.6) would call `Ես սիրում եմ Python` Armenian. Empty or letter-free text returns
   "mixed", because the question allows only four outputs.

## The improved answer (13 lines, still within 15)

```python
import re


def detect_lang(text: str) -> str:
    counts = {
        "hy": len(re.findall(r"[Ա-Ֆա-և]", text)),  # Armenian letters only
        "ru": len(re.findall(r"[Ѐ-ӿ]", text)),
        "en": len(re.findall(r"[a-zA-Z]", text)),
    }
    total = sum(counts.values())
    if total == 0:
        return "mixed"
    lang = max(counts, key=counts.get)
    return lang if counts[lang] / total >= 0.8 else "mixed"
```

With fix 1, `֏ 500` returns "mixed", and every other row in the table gives the same result as before.
