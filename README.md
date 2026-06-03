# teachMe! 🎓

> A set of Claude Code skills that help you **actually learn** anything — not just take notes.

teachMe! turns Claude Code into a personal learning system. You bring a goal or a topic; it researches
the field, names the **real concepts and references** (no made-up content), maps and sequences what you
need, teaches it, drills it with exercises, and makes sure you **don't forget**.

The product shell is in English; the learning experience works in **any language** — talk to it however
you like and it adapts.

## Philosophy

The guiding star is one word: **learn**. Notes, retention, exercises, and organization are *tools in
service of learning* — never the goal itself. The system measures success by how much you learned, not
by how many notes you piled up.

Two non-negotiables:
- 📚 **Grounded content** — concepts are named (e.g. *Hexagonal Architecture*, *Hero's Journey*) and tied
  to real references, so you can verify instead of trusting blindly.
- 🪜 **Fading scaffolding** — the system also teaches you to learn on your own; its help recedes as you grow.

## Skills

| Skill | What it does |
|-------|--------------|
| `/learn` | 🛤️ **Journey** — turns a goal into a personalized, prerequisite-ordered roadmap with real references. |
| `/study` | 📖 **Session** — teaches one topic: overview of approaches → step-by-step process → worked example. |
| `/practice` | 🏋️ **Exercises** — generates, grades, and adapts difficulty; your mistakes feed review. |
| `/review` | 🔁 **Retention** — spaced repetition + active recall over what you've learned. |
| `/note` | 📝 **Notes** — captures, organizes, and **reviews** notes (pass a path/link to an existing `.md`/Obsidian note for suggestions), and teaches you to take your own. |
| `/reading` | 📚 **Reading** — real, depth-tiered book/source recommendations to go deeper on a subject. |
| `/setup` | ⚙️ **Profile** — a short interview that personalizes everything to how you learn. |

> Status: MVP — all seven skills implemented. See [BUILDING.md](BUILDING.md) for the full design,
> rationale, and decision log.

## How the skills connect

```
/setup ──► profile ─────────────┐
                                 ▼
/learn  ──► journey (roadmap) ──► /study ──► /practice ──► /review
   🛤️         data/journeys/        📖           🏋️           🔁
                                     │            │            ▲
                                     └──► /note   └── mistakes ─┘
                                          📝        feed the queue
```

Data lives under `data/`: `profile.md`, `journeys/`, `notes/`, `review-queue.json`.

## Getting started

```
/learn I want to build a simple Artificial Life simulation
```

teachMe! will research the field, build your roadmap, save it under `data/journeys/`, and point you at
your first concrete step.
