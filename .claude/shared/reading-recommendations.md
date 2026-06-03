# Shared rule: recommending books & sources to go deeper 📚

Used by `/reading`, and by `/study` and `/learn` when they suggest further reading.
This serves the **grounded-content** principle: real, named, verifiable sources — never invented.

## How to recommend

1. **Real and verifiable only.** Recommend books/papers/docs that actually exist, with **author** and
   (ideally) year. If you're not sure a title or author is real, **verify with `WebSearch` first**.
   Never fabricate a title, author, edition, or ISBN. If unsure, say so — don't guess.

2. **Tiered by depth.** Offer a short ladder so the learner picks their level:
   - 🟢 **Gentle intro** — accessible, for getting the idea.
   - 🟡 **Core / standard** — the go-to text practitioners actually use.
   - 🔵 **Deep / advanced** — for mastery or specialization.
   (2–4 items total is plenty; don't dump a giant list.)

3. **Say why each one.** One line per recommendation: what it's good for and who it suits
   ("best first book", "the classic reference", "rigorous, assumes calculus", etc.).

4. **Name the canonical works.** Prefer the field's recognized texts and their authors
   (e.g. *Clean Architecture* — Robert C. Martin; *The Pragmatic Programmer* — Hunt & Thomas).
   Mention seminal authors/originators when relevant.

5. **Mix formats when useful.** Books first, but a key paper, canonical documentation, or a respected
   course is fair game if it's genuinely the best way to go deeper.

6. **Match the learner.** Use `data/profile.md` (level, language) — point beginners to gentler texts;
   note when a great source is only available in a given language.

## Format

```
📚 To go deeper on <topic>:
- 🟢 <Title> — <Author> (<year>). <one line: why / who it's for>
- 🟡 <Title> — <Author>. <why>
- 🔵 <Title> — <Author>. <why>
```

> Keep it honest: a few real, well-chosen books beat a long list of maybe-real ones.
