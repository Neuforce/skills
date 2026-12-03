---
name: grilling
description: Grill the user relentlessly about a plan, requirement, or idea until every decision is resolved. Use when the user wants to stress-test their thinking, before writing a spec, or on any "grill" trigger phrase.
---

<!-- Adapted from mattpocock/skills, Copyright (c) 2026 Matt Pocock, MIT License: https://github.com/mattpocock/skills/blob/main/LICENSE. Changes are listed in THIRD_PARTY_NOTICES.md at the root of the neuforce plugin. -->

Interview the user relentlessly until you reach a shared understanding. Map it as a **design tree**: every decision branches into the decisions that hang off it.

Work the tree in **rounds**. The **frontier** is every decision whose prerequisites are already settled — the questions you can ask now without guessing at answers you haven't heard. Ask the whole frontier in one round: number each question and give your recommended answer. Then wait for the answers before the next round.

```
❓ **Q1** - **<question title>**: <question body, with choices if there are any>

➡️ <your recommended answer>

---

❓ **Q2** - ...
```

Word each question so "yes" accepts your recommendation. A question whose answer depends on another open question belongs to a later round.

**Facts are your job; decisions are the user's.** When a question needs a fact — the code, the Studio record, a client document, what was said in a meeting — look it up (dispatch a sub-agent if it is slow) instead of asking. Only the questions downstream of a running lookup wait for it.

**Speak the project's language.** Read the glossary and the decisions file named in `AGENTS.md` (`## Neuforce`) first. When the user settles a term, or you catch two words for one thing, add or fix the glossary entry as you go. When a decision is one a future reader would ask "why?" about, propose a `PD-NNN` entry for the decisions file.

**Client work:** separate what the client asked for from what we decided. Note which answers still need the client; collect them as open questions instead of guessing.

The session is done when the frontier is empty: every branch visited, nothing silently assumed. Summarize the settled decisions and the open client questions, and do not act on them until the user confirms the shared understanding. The next step is the `to-spec` skill.
