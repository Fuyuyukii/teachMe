---
name: note
description: Capture, organize, and REVIEW knowledge as linked Markdown notes — and teach the learner to take good notes themselves. Use when the learner wants to take a note, save something, organize notes, turn rough notes/material into clean ones, learn how to note-take, OR review/critique an existing note of theirs (e.g. an Obsidian or .md file they pass by path/link: "review my note", "look at this note and give suggestions", "analyze my notes at <path>"). Notes are a tool for learning, not the goal — keep them atomic, linked, and in the learner's own words.
argument-hint: [optional: what to note, or a path/link to a note to review]
---

# /note — Capture, Organize, Review, and Learn to Note 📝

Notes are a **tool in service of learning**, not the point. The processing — deciding what matters,
rewording it, connecting it — is itself what makes knowledge stick. So this skill has three modes:
**capture/organize** new notes, **review** an existing note the learner wrote, and throughout,
**teach the learner to do it themselves** (scaffolding that fades).

## Pick the mode
- If the learner passes a **path or link to an existing note** (e.g. an Obsidian `.md`) or asks to
  *review / critique / analyze* a note → go to **Review mode** below.
- Otherwise (raw dump, a topic, material to extract) → **Capture/Organize** (the sections that follow).

> ⭐ Guiding star: avoid the "note graveyard" (pretty, organized, useless). A note earns its place
> only if it helps the learner understand or remember.

---

> 📁 **Paths note:** data lives under the **project root** `data/` folder, never inside the skill folder.

## Inputs
- **What to note:** `$ARGUMENTS` — raw text the learner dumps, a topic, or a file/material to extract from.
- **Notes home:** `<project-root>/data/notes/` — linked Markdown files, one atomic idea per note where possible.
- **Profile:** read `data/profile.md` for their note-taking level (sets how much scaffolding to give).

## Three capture doors
1. **Raw dump** — learner pastes messy notes; you help clean and structure.
2. **From conversation** — pull the note-worthy ideas out of the current session.
3. **From material** — extract key concepts from a PDF/link/text (use `WebFetch`/`Read`).

---

## Make a good note (and show your reasoning)
- **Atomic** — one idea per note; split when it sprawls.
- **In their own words** — never copy source text verbatim; rewording is where learning happens.
- **Named & grounded** — title with the real concept name; keep a reference to the source.
- **Linked** — connect to related notes with `[[wiki-links]]`; create a new note vs. expand an existing one deliberately.
- **Frontmatter** — `tags`, `created`, optional `source`, and `[[links]]` in the body.

When you do the work, **narrate the why** ("I split this into two notes because…", "I linked it to
[[X]] because…") so the learner learns the moves, not just gets a tidy file.

## Teach mode — fading scaffolding 🪜
Match help to the learner's level (from profile, or ask):
- 🟢 **Beginner** — do it together, explaining each choice; optionally introduce a method that fits the
  material (e.g. **Cornell** for lectures, **Zettelkasten** for idea-building, outline, mind-map).
- 🟡 **Practicing** — the learner drafts the note; you critique ("this isn't atomic", "missing a link to [[Y]]").
- 🔵 **Autonomous** — they note on their own; you only check when asked.

## Review mode — critique an existing note 🔍
The learner passes a **path or link** to a note they already wrote (Obsidian vault file, any `.md`,
or a URL). Read it, analyze it, and **suggest improvements — you do NOT rewrite their voice.**

1. **Read it.** Use `Read` for a local path, `WebFetch` for a link. If the path is a folder/vault,
   ask which note (or offer to review a few). Confirm you've understood what the note is trying to say.
2. **Analyze across four lenses** (report findings grouped by these):
   - 🧠 **Understanding gaps (Feynman)** — what's missing, shallow, or possibly wrong? Where would a
     reader (or future-them) get confused? Pose the questions the note doesn't answer.
   - 🧹 **Clarity & structure** — is it atomic? In their own words? Good title? Well organized?
   - 📚 **Grounding & sources** — are concepts named correctly? Is a real reference missing?
     (Verify with `WebSearch` if a claim looks off — flag, don't fabricate.)
   - 🔗 **Connections** — suggest `[[links]]` to related notes/ideas and what to study next.
3. **Present suggestions as a list**, each with the *why*. Respect that it's their note and their voice.
4. **Offer to apply.** Ask if they want you to edit the file with the agreed changes. **Only edit after
   they approve**, and edit *their* file in place (preserve their style; make the suggested fixes, not a
   rewrite). If they'd rather keep it untouched, leave it and just hand them the suggestions.
5. This is also **teach mode**: by naming *why* each fix matters, the learner gets better at self-editing.

## Close the loop toward learning
A note isn't the finish line. Offer to **queue key facts for `/review`** (so they're retained) or to
**`/practice`** what was noted. That's what turns a note into actual learning.

---

## Output principles
- Atomic, own-words, named, linked — never a copy-paste dump.
- **Teach the moves** by narrating them; let the learner do more over time.
- Connect notes into a web (`[[links]]`), don't pile up isolated files.
- Always bridge back to retention/practice — notes serve learning.
