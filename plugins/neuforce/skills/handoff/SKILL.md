---
name: handoff
description: Compact the current conversation into a handoff another agent or teammate can continue from, posted on the Studio task when there is one.
disable-model-invocation: true
argument-hint: "What the next session will be used for"
---

<!-- Adapted from mattpocock/skills, Copyright (c) 2026 Matt Pocock, MIT License: https://github.com/mattpocock/skills/blob/main/LICENSE. Changes are listed in THIRD_PARTY_NOTICES.md at the root of the neuforce plugin. -->

Write a handoff, in the `brevity-is-human` voice, so a fresh agent or a teammate can continue the work.

- Lead with the goal, the current state, and the next concrete step.
- Reference what already exists — the spec, `PD-NNN` decisions, Studio refs, commits, branches — by path, ref or URL instead of repeating it.
- List decisions made in this session that are not written anywhere else yet.
- Add a "suggested skills" line naming which skills the next session should call.
- Redact secrets, credentials and personal data.
- If the user passed an argument, tailor the handoff to that next use.

If the work has a Studio task, post the handoff as a comment on it (`add_comment`) so whoever picks the task up finds it. Otherwise save it to the OS temp directory (`$TMPDIR`, else `/tmp`), not the repo, and print its path.
