---
name: implement
description: Implement a Studio task test-first, prove it with the repo's check command, review it, commit it, and report back on the task.
disable-model-invocation: true
argument-hint: "A Studio task ref, e.g. PRJ-42"
---

<!-- Adapted from mattpocock/skills, Copyright (c) 2026 Matt Pocock, MIT License: https://github.com/mattpocock/skills/blob/main/LICENSE. Changes are listed in THIRD_PARTY_NOTICES.md at the root of the neuforce plugin. -->

Read the `## Neuforce` section of `AGENTS.md` for the check command and Studio refs. If it is missing, tell the user to run the `neuforce-setup` skill.

## Steps

1. **Load the work.** Read the task in Studio, its comments, and the spec it names (the file and the milestone's document). State the task's ref and title before starting. If it is still blocked, stop and say on what.

2. **Start it.** `update_task` to `doing` and clear `blocked_reason` if its blockers are done. Work on a branch unless the repo's conventions say otherwise.

3. **Build test-first** at the seams the spec agreed — follow the `tdd` skill. Run single test files often and the full check command at the end. If the spec turns out wrong or incomplete, stop and ask; do not quietly decide product questions. Record a decision the user makes in the spec (and the decisions file, if it is a product decision).

4. **Review.** Review the diff against the rules in `AGENTS.md`, with the agent's code-review skill if it has one. Fix what the review confirms. Then check the diff against each acceptance criterion.

5. **Commit** with the repo's message style and the task ref in the subject (e.g. `S3.1 slice 2 (PRJ-43): an order can be cancelled`).

6. **Report on the task.** `add_comment`, in the `brevity-is-human` voice, with what changed, how it was verified (the check command and the seams tested), the commit or PR, and anything left over. Set the task to `done` only if the user agrees it is done; leftovers become new tasks, not silent TODOs. Once it is done, clear `blocked_reason` on the slices that waited only on this one.
