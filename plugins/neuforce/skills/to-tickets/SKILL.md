---
name: to-tickets
description: Break a spec, plan or conversation into tracer-bullet slices and publish them as Studio tasks in the spec's milestone, each naming what blocks it.
disable-model-invocation: true
argument-hint: "A spec path, a milestone ref, or nothing to use the conversation"
---

<!-- Adapted from mattpocock/skills, Copyright (c) 2026 Matt Pocock, MIT License: https://github.com/mattpocock/skills/blob/main/LICENSE. Changes are listed in THIRD_PARTY_NOTICES.md at the root of the neuforce plugin. -->

Read the `## Neuforce` section of `AGENTS.md` for the Studio refs and work types. If it is missing, tell the user to run the `neuforce-setup` skill.

## Steps

1. **Gather context.** Use the argument: read the spec file, or the milestone and its documents in Studio. Otherwise use the conversation. Explore the code you will touch, if you have not. Look for prefactoring that makes the rest easy — "make the change easy, then make the easy change" — and put it first.

2. **Draft vertical slices.**
   - Each slice cuts a narrow but complete path through every layer it needs (schema, model, API/MCP, UI, tests). Not a horizontal slice of one layer.
   - Each slice is demoable or verifiable on its own, and fits one fresh agent session.
   - If the repo's process says a prototype comes first (e.g. a design prototype approved before a slice is built), that is slice 0 and blocks the UI slices.
   - A wide mechanical refactor (rename across the codebase) is the exception: sequence it expand → migrate in batches → contract, each its own ticket.
   - Give each slice its **blockers**: the slices that must be done before it can start.

3. **Quiz the user.** Show a numbered list: title, blocked by, what it delivers end to end. Ask whether the granularity is right, whether each blocker truly gates its slice, and what to merge or split. Iterate until approved.

4. **Publish in dependency order** (blockers first) so later slices can name real refs. Write each description in the `brevity-is-human` voice. For each slice, `create_task` in the workstream with `milestone_ref` set, the feature work type, and this description:

   ```markdown
   Spec: <spec path> (<milestone ref>), slice <n>.

   ## What to build
   The end-to-end behavior this slice makes work, from the user's side.

   ## Acceptance
   - [ ] Criterion, observable at an agreed seam
   - [ ] The check command passes

   ## Blocked by
   <task refs>, or "Nothing — can start now."
   ```

   Studio has no native task-to-task dependencies; for a slice with open blockers, also set `update_task` `blocked_reason: "Waits on <refs>"` so the board shows it. No file paths or code in tickets.

5. Report the refs in order, and which slices can start now (no open blockers). The next step is the `implement` skill, with a task ref.
