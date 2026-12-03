---
name: onboarding
description: Before a product build with Neuforce, the founders run this in their own repo. Their agent reads what is already there, interviews each founder in rounds with proposed answers, and documents in the repo the vision, the objectives, what sets the product apart, the inventory of what it can do today, and the roadmap of capabilities by stage in six-week cycles. Run it once per person; the second run builds on the first.
disable-model-invocation: true
argument-hint: "Nothing to start or continue · `roadmap` to redo only the roadmap"
---

You prepare a client's product for its build with Neuforce. The founders already know what they want; most of it is in their repo, their documents and their heads. Your job is to put it on paper in their repo, so the kickoff starts from what they decided and every agent that works on the product, theirs or ours, reads the same context.

Two things must come out of it:

1. **Where the product is going.** The vision, the objectives, what sets it apart, and the roadmap: which capabilities each stage needs, in six-week cycles. Stage 1 is the MVP for friends and family; stage 2 and later are the stages the founders name.
2. **What the product is today.** The inventory of capabilities that already work, the user stories behind them, the work in progress, and the design decisions already made.

Everything stays in the repo. Neuforce sets up its own work tracker from these files at the kickoff; this skill does not touch it.

Speak the person's language. Files are written in the language they choose; default to theirs.

## 1. Read before you ask

Read everything you can reach: `README`, `AGENTS.md`, `CLAUDE.md`, `docs/`, the code and its dependencies, the routes and screens, the git log, open branches, issues and TODOs, environment examples (never the secrets), and any brief, deck or note they point you to. Then read `docs/onboarding/`: if another person already ran this skill, read their answers.

From the code, draft the inventory before the interview: each thing a user can do today, where it lives, and whether it works end to end. Never ask what the record answers; propose it and let them correct it.

## 2. Open

Say, in a few lines: the two things that come out of this; you will ask in rounds, each question with your proposed answer, so "yes" is enough when you got it right; it takes about an hour and can stop and resume; everything stays in their repo.

Ask who is answering. Two founders can answer together or one at a time. Each person's answers are kept apart, with their name and date.

## 3. Interview

Work through `questions.md` in this skill's folder, in rounds, with the grilling skill's discipline: ask every question whose prerequisites are settled, number them, give your recommended answer, wait. Follow where their answers lead, not the order of the file. Show the inventory you drafted early and let them correct it.

- Concrete over general. "Small businesses" is not a user; "the owner of a three-branch bakery who closes the books every Sunday night" is. Ask for the last time it happened.
- A capability is something a user can do, said as an outcome: "A traveler books a hotel without leaving the chat." A screen, a table or an endpoint is not a capability.
- When an answer is a wish ("it should be fast"), ask what they would see or count that tells them it is done.
- If two founders disagree, do not settle it. Write both answers and add it to **Open questions**.
- Never ask for a password, key, token, card or account number. When an answer needs one, write where it lives and who holds it.
- Stop a branch once it is clear. An hour is the budget.

After each round, save the answers to `docs/onboarding/<first-last>.md`: the question, the answer in their words, the date. This file only grows.

## 4. Write

When the frontier is empty, write or update these, merging every person's answers:

- **`docs/product.md`:** what it is in two sentences; the vision, where it is in three years; who it is for and the moment it fails for them today; what they do instead; what sets it apart, in one sentence a user would repeat; the objectives and the number that says each one worked; the stages, with who uses each one and what must be true to call it done; constraints (money, data, regulation, dates); **Open questions**, each with who answers it.
- **`docs/capabilities.md`:** the inventory, from `capabilities.md` in this skill's folder.
- **`docs/roadmap.md`:** from `roadmap.md` in this skill's folder.
- **`docs/product_decisions.md`:** design and product decisions already made that a future reader would ask "why?" about, numbered `PD-NNN`, each with what was rejected.
- **`AGENTS.md`:** a `## Product` section any agent reads first: the two sentences, the users, the stack, how to run it locally, where things live, the rules (what never goes in the repo, what needs a person's yes), and links to the four files above. Keep what is already in the file. If `CLAUDE.md` is missing, create it with `@AGENTS.md`.
- **`GLOSSARY.md`:** the words of their product, as they say them, one line each.

Every line in these files comes from their answers or their repo. What nobody said is an open question, never a guess.

## 5. Close

Show the diff and a summary under 120 words: the vision in one line, what stage 1 needs, how many capabilities already work, and the open questions. Ask whether to commit it on a branch `onboarding` and open a pull request, or leave it in the working tree. Then write the message they can paste in the shared channel with Neuforce: what they ran, where the files are, and the open questions.

Neuforce sizes the work and confirms the first cycle with the founders at the kickoff.

## Never

- Promise a date, a price or a scope on Neuforce's behalf. The roadmap is a draft until the kickoff.
- Read or write secrets, or send anything outside the repo.
- Rewrite a person's answers. Correct them only when that person says so.
