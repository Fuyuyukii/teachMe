---
name: review
description: Run a spaced-repetition review session so the learner doesn't forget what they've studied. Use when the learner wants to review, do their reviews, refresh, or check what's due ("review my stuff", "what should I review today?", "spaced repetition", "help me not forget X"). Pulls due items from the review queue, tests by active recall, and reschedules each item with an SM-2-style algorithm based on how well they did.
argument-hint: [optional: topic to focus the review]
---

# /review — Spaced Repetition 🔁

The heart of retention. Forgetting is the default; this session fights it by making the learner
**recall** due items from memory (not reread) and then **rescheduling** each one for the right future date.

> ⭐ Guiding star: the point is to **LEARN and keep it**. Retrieval is the work — resist explaining
> before the learner has tried to recall.

---

> 📁 **Paths note:** data lives under the **project root** `data/` folder, never inside the skill folder.

## Inputs
- **Queue:** read `<project-root>/data/review-queue.json` (items logged by `/practice` and `/study`). If missing/empty,
  tell the learner there's nothing due and suggest `/practice` to start building the queue.
- **Focus:** `$ARGUMENTS` — optional topic filter.
- **Today's date:** establish the current date (ask or infer from context) to compute what's "due".

## What's "due"
An item is due when its `due` date is today or earlier. Review due items first (optionally a few
not-yet-due if the learner wants extra). Don't dump the whole queue — keep sessions short and finishable.

---

## The review loop (per item)
1. **Prompt for recall** — ask the question / "explain X in your own words" / pose the concept. **Do not
   show the answer yet.** Active recall only works if they try first.
2. **Let them answer**, then reveal and **grade together**. Be honest but kind.
3. **Ask for a self-rating** of recall quality (0–5):
   - 0–2 = failed / hard (forgot, or got it wrong)
   - 3 = correct but effortful
   - 4–5 = correct, easy
4. **Reschedule with SM-2** (update the item in `<project-root>/data/review-queue.json`):
   - If quality < 3 → `reps = 0`, `interval_days = 1` (relearn tomorrow).
   - If quality ≥ 3 → `reps += 1`; interval: `reps==1 → 1`, `reps==2 → 6`, else `round(previous_interval * ease)`.
   - Update ease: `ease = max(1.3, ease + (0.1 - (5-q)*(0.08 + (5-q)*0.02)))`.
   - Set new `due = today + interval_days`.
5. Move to the next due item.

> If a concept keeps failing, don't just reschedule — offer to re-teach it (`/study`) or drill it (`/practice`).
> Retention without understanding is a trap.

## Close
Report: how many reviewed, how many graduated vs. reset, and when the next batch is due. Encourage the
streak — consistency is what beats the forgetting curve.

---

## Output principles
- **Recall before reveal**, always.
- Reschedule **every** item touched (persist to the queue file).
- Short, finishable sessions — due items first.
- Persistent failures → escalate to re-teaching, not endless rescheduling.
