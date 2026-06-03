---
name: setup
description: Run a short onboarding interview to build the learner's profile, so every other skill can personalize to how they learn. Use when the learner is new, wants to set up / configure teachMe!, wants to update their profile, or asks the system to get to know them ("set me up", "create my profile", "onboard me", "update how I learn"). Creates/updates data/profile.md. The profile is a living starting point, refined as the system learns more from real sessions.
argument-hint: [optional]
---

# /setup — Get to Know the Learner ⚙️

Creates the **learner profile** that personalizes the whole system. The product ships for *anyone*, so
teachMe! never assumes how someone learns — it **asks**, then refines over time. This is that first ask.

> ⭐ Guiding star: the profile exists to help the learner **LEARN** better. Keep it short and useful —
> this is onboarding, not a form to grind through.

---

> 📁 **Paths note:** data lives under the **project root** `data/` folder, never inside the skill folder.

## Inputs
- **Existing profile:** read `<project-root>/data/profile.md` if present. If it exists, this is an *update* — confirm
  what's there and adjust, don't start from scratch.
- **Language:** detect and record the learner's language; conduct the interview in it.

## The interview (keep it light — ~5 quick questions, conversational)
Ask a few at a time, not all at once. Cover:

1. **Name & language** — what to call them, what language they prefer.
2. **What they want to learn** — current goals/interests, and any big ambition (seeds a `/learn` journey).
3. **How they learn best** — by practicing? explanations + analogies? teaching it back (Feynman)?
   Socratic questioning? (They can pick several.)
4. **Knowledge-type tendencies** — are they stronger in exact/procedural things, theory/facts, conceptual
   trade-offs, or creative work? (Used to calibrate, not to limit.)
5. **Note-taking level** — beginner / practicing / autonomous (sets how much scaffolding `/note` gives).
6. **Pace & context** — time available, any deadlines, why they're learning (motivation matters).

Don't interrogate — make it feel like a friendly chat. If they're brief, infer sensibly and move on.

## Write the profile
Save to `<project-root>/data/profile.md`:

```markdown
---
name: <name>
language: <e.g. pt-BR>
updated: <YYYY-MM-DD>
---

# Learner Profile

**Goals / interests:** <...>
**Big ambition (for a journey):** <... or none yet>
**How they learn best:** <practicing / analogies / Feynman / Socratic ...>
**Knowledge-type tendencies:** strong in <...>; wants to grow in <...>
**Note-taking level:** beginner | practicing | autonomous
**Pace & context:** <time, deadlines, motivation>

## Notes the system has learned over time
- <appended as real sessions reveal more — this profile is alive, not frozen>
```

## Hand off
Confirm the profile back in 2–3 lines and point at the natural next step — usually `/learn <their ambition>`
to build a roadmap, or `/study <a topic>` if they want to dive in now.

---

## Output principles
- Short, friendly, ~5 questions — never a wall of form fields.
- The profile is a **living starting point**, refined as sessions reveal more.
- It **calibrates**, never **restricts** (interests guide, they don't fence the learner in).
- Always end by launching the learner into actually learning.
