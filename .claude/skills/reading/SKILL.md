---
name: reading
description: Recommend real books and sources to go deeper on a subject. Use when the learner asks what to read, wants book recommendations, references, a bibliography, or sources to deepen their knowledge on a topic ("what books should I read about X?", "recommend reading on Y", "references to go deeper", "best book to learn Z"). Returns a short, depth-tiered list of real, verifiable books/papers/docs — never invented.
argument-hint: [subject to find reading on]
---

# /reading — Books & Sources to Go Deeper 📚

Give the learner a short, trustworthy reading list to deepen a subject. This is the
**grounded-content** principle made explicit: real, named, verifiable sources only.

> ⭐ Guiding star: serve **learning** — point to the books that actually help someone go deeper,
> matched to their level. A few great real recommendations beat a long maybe-real list.

---

> 📁 Reads `<project-root>/data/profile.md` (level, language) if present, to match recommendations.

## Inputs
- **Subject:** `$ARGUMENTS` — if empty, ask, or use the current `/study` topic / journey stage.
- **Profile:** read `data/profile.md` for the learner's level and language.

## What to do
Follow the shared rule in [reading-recommendations.md](../../shared/reading-recommendations.md):
- **Real and verifiable only** — if unsure a title/author exists, check with `WebSearch` before listing it. Never fabricate.
- **Tiered by depth** — 🟢 gentle intro · 🟡 core/standard · 🔵 deep/advanced (2–4 items total).
- **Say why** each one, and who it suits.
- **Name canonical works/authors** of the field.
- **Match the learner's level and language.**

Then offer the natural next step: `/study` the subject, or `/learn` it as a full journey.

---

## Output principles
- Honest sourcing — verify when unsure; admit uncertainty rather than inventing.
- Short and tiered, not a dump.
- One line of "why" per item.
