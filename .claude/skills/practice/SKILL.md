---
name: practice
description: Drill a topic with exercises — generate problems, grade the learner's answers, give teaching feedback, and adapt difficulty. Use when the learner wants to practice, do exercises, test themselves, or solidify a skill ("give me exercises on X", "let me practice Y", "quiz me on Z", "am I getting this?"). Exercises are the engine of learning — every mistake feeds the review queue so it isn't forgotten.
argument-hint: [topic to practice]
---

# /practice — Exercises, the Engine 🏋️

Exercises hit three things at once: **retention** (active recall), **depth** (you find out if you really
understood), and **diagnosis** (where you slip shows what to review). This is where learning gets real.

> ⭐ Guiding star: the point is to **LEARN** — exercises exist to build understanding and retention,
> not to score points. Mistakes are fuel, not failure.

---

> 📁 **Paths note:** data lives under the **project root** `data/` folder, never inside the skill folder.

## Inputs
- **Topic:** `$ARGUMENTS` — if empty, ask, or use the current journey stage / a recent `/study` topic.
- **Profile:** read `data/profile.md` (level, how they learn) to calibrate starting difficulty.
- **Grounding:** if the topic needs facts/formulas you're unsure of, verify with `WebSearch` first. No achismo.

---

## 1. Match exercise type to knowledge type (see BUILDING.md §1.2)
| Type | What an exercise looks like |
|------|------------------------------|
| 🔢 **Procedural** | Problems with a correct answer, rising difficulty |
| 🌍 **Factual** | Recall ("what is X?"), association, "explain in your own words" |
| 🏗️ **Conceptual** | "Which approach for this scenario, and why?"; compare trade-offs |
| ✍️ **Creative** | Produce a small piece, then receive critique (the exercise *is* creating) |

## 2. Run the drill loop
1. **Pose one exercise** at the right difficulty (start near the learner's level). One at a time — wait for the answer.
2. **Let them attempt.** If stuck, climb a **hint ladder** (nudge → bigger hint → full method) instead of
   handing the answer. Scaffolding fades as they improve.
3. **Grade + teach.** Don't just say right/wrong — explain **why**, and how to think about it next time.
4. **Adapt difficulty.** Track a rough success rate: **<60% → make it easier**, **>70% → make it harder**.
   Aim for the desirable-difficulty sweet spot.
5. **Interleave.** Mix sub-types/approaches so they learn to *choose* the method, not just execute one.
6. Repeat for the agreed set (ask how many they want, default ~5).

## 3. Mistakes feed retention — don't discard them
For each thing the learner got wrong or found hard, **log it for spaced review**: append/update an item in
`<project-root>/data/review-queue.json` (create the file if missing) with this shape:

```json
{
  "items": [
    {
      "topic": "<topic>",
      "concept": "<specific concept/skill missed>",
      "note": "<what went wrong / what to remember>",
      "added": "<YYYY-MM-DD>",
      "ease": 2.5, "interval_days": 1, "reps": 0,
      "due": "<YYYY-MM-DD>"
    }
  ]
}
```
(SM-2-style fields; `/review` will schedule and update them.) Tell the learner what got queued.

## 4. Close
Summarize: what they nailed, what's shaky (now in the review queue), and the suggested next step
(`/study` to re-teach a weak spot, or come back for `/review` when items are due).

---

## Output principles
- One exercise at a time; **hints before answers**.
- Feedback **teaches** (the why), never just a verdict.
- Difficulty **adapts**; types **interleave**.
- Every miss is **captured** for review — nothing is wasted.
