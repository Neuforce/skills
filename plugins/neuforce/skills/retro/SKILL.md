---
name: retro
description: Review a coding session and propose improvements to the agent's environment — checks, docs, skills, AGENTS.md — most severe first.
disable-model-invocation: true
argument-hint: "Which session or slice to review; defaults to this one"
---

<!-- Adapted from mattpocock/skills, Copyright (c) 2026 Matt Pocock, MIT License: https://github.com/mattpocock/skills/blob/main/LICENSE. Changes are listed in THIRD_PARTY_NOTICES.md at the root of the neuforce plugin. -->

Suggest improvements to the agent's **environment** (checks, docs, skills, `AGENTS.md`) so future sessions go better.

## Steps

1. Read the session the user names (default: this one), the diff, and the Studio task's comments.

2. Look for candidates in these categories:
   - **Navigation:** did the agent spend long finding something? A one-line pointer in `AGENTS.md` or a doc may fix it.
   - **Automated checks:** did the agent make a mistake a lint, type check, test or CI job could catch? Read the repo's check command and CI first: a check that exists but is unwired is the finding. A mechanical rule (banned API, file location, import shape) gets a check, not prose.
   - **Review standards:** judgment calls the reviewer should have caught belong in a standards doc read at review, not in `AGENTS.md`.
   - **AGENTS.md weight:** instructions that change nothing, or belong in a check or a doc, should leave it. It is loaded into every session; keep it to rules and pointers.
   - **Tool economy:** expensive or repeated tool calls that a script, a better MCP tool or a skill would make cheap.
   - **Information access:** something the agent needed and could not see (logs, a client document, a Studio record).
   - **Process:** did the spec, tickets or grilling leave a gap the agent had to guess? Propose a change to the skill responsible, as an issue or pull request in `Neuforce/skills`.

3. Present the candidates in order of severity, each with the concrete change. Make the changes the user approves.
