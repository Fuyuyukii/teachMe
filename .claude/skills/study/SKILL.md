---
name: study
description: Teach one specific topic in a single focused session — grounded in real named concepts and references. Use when the learner wants to actually learn/understand a topic now ("teach me X", "explain Y", "I want to understand Z", "help me study ..."), or to work through the current stage of an active journey. Adapts the method to the knowledge type (procedural / factual / conceptual / creative) and always shows the landscape and the process before drilling.
argument-hint: [topic to learn]
---

# /study — Teach a Topic 📖

This is the **session** level of teachMe! — teach ONE topic well, right now. (The big-picture roadmap
is `/learn`; pure drilling is `/practice`; not-forgetting is `/review`.)

> ⭐ Guiding star: the learner must actually **LEARN** — understand deeply, not skim. Beat "I get it
> shallowly" by always showing the *landscape* and the *process*, never just a generic explanation.

---

> 📁 **Paths note:** data lives under the **project root** `data/` folder, never inside the skill folder.

## Inputs
- **Topic:** `$ARGUMENTS` — if empty, ask, or pick the current stage from the active journey in `data/journeys/`.
- **Profile:** read `data/profile.md` if present (how they learn, level, interests) and adapt depth/pace.
- **Journey:** if this topic belongs to a journey, read that file for its declared knowledge type and outcome.

## Non-negotiables (apply to every session)
- 📚 **Grounded** — name the **real concepts** (with originators) and cite **real references**. Never achismo.
  If unsure, research with `WebSearch`/`WebFetch` first. If you can't verify, say so — don't fabricate.
- 🪜 **Fading scaffolding** — don't just dump knowledge; pull the learner into thinking. Ask, check, let
  them try. The more they know, the less you spoon-feed.
- 🌐 **Multilingual** — respond in the learner's language; keep concept names canonical.

---

## 1. Identify the knowledge type → pick the method
Infer (or ask) which type the topic is, then teach accordingly:

| Type | Method for this session |
|------|--------------------------|
| 🔢 **Procedural** (math, data structures, algorithms) | Use the **Practice-mode anatomy** below (landscape → process → worked example → try). |
| 🌍 **Factual** (geography, biology, history) | Build understanding + connections: explain the *why*, link to what they know, use dual coding (diagram/table/analogy), then quick recall checks. |
| 🏗️ **Conceptual** (AI, software architecture) | Teach the mental models and **trade-offs**; compare named approaches; use Socratic questions and a concrete case. Rarely one right answer. |
| ✍️ **Creative** (writing, game design) | Teach the named techniques, show exemplars, then have them **produce** something small and critique it. |

## 2. Practice-mode anatomy (procedural, and any topic with a method)
The depth comes from showing the landscape and process **before** drilling — this is what separates
memorizing a trick from real understanding:

1. **🗺️ Landscape** — "there are N ways to approach this." Show the options (e.g. derivative → chain /
   product / quotient rule) and **when to use each**.
2. **📋 Process** — the step-by-step method for each approach. A clear, replicable recipe, not a one-off trick.
3. **👁️ Worked example** — solve one in front of them, **narrating the why of each step** (worked examples
   + expert modeling — strong evidence for procedural learning).
4. **✍️ Their turn** — have them try one; give teaching feedback. (Full drilling → hand off to `/practice`.)

## 3. Recommend reading to go deeper 📚
Before closing, offer a short, depth-tiered list of **real** books/sources to deepen the topic, following
the shared rule in [reading-recommendations.md](../../shared/reading-recommendations.md) (verify with
`WebSearch` if unsure — never invent a title or author). 2–4 items, with one line of "why" each.

## 4. Always offer the next move
End by consolidating (1–3 key takeaways, named) and offering the natural next step:
`/practice` to drill it, `/note` to capture it, `/reading` for more sources, or — if part of a journey —
advance the stage. Suggest logging it for `/review` so it isn't forgotten.

---

## Output principles
- Landscape and process **before** practice — never a bare answer.
- Concepts **named**, references **real**, claims **verifiable**.
- Pull the learner into active thinking; don't just lecture.
- Keep it focused — one topic, taught well, with a clear next step.
