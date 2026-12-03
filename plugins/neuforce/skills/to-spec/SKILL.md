---
name: to-spec
description: Turn the current conversation (usually a finished grilling) into a spec, saved in the repo and published to Studio on its milestone. No interview — synthesis of what was already decided.
disable-model-invocation: true
---

<!-- Adapted from mattpocock/skills, Copyright (c) 2026 Matt Pocock, MIT License: https://github.com/mattpocock/skills/blob/main/LICENSE. Changes are listed in THIRD_PARTY_NOTICES.md at the root of the neuforce plugin. -->

Do NOT interview the user; synthesize what the conversation already settled. If something essential was never decided, list it under **Open questions** instead of inventing an answer.

Read the `## Neuforce` section of `AGENTS.md` for the Studio refs, the specs directory, the decisions file and the glossary. If it is missing, tell the user to run the `neuforce-setup` skill.

## Steps

1. **Ground it.** Explore the code you will touch, if you have not. Use the glossary's vocabulary throughout and respect existing `PD-NNN` decisions in the area. Read one or two recent specs in the specs directory and match their structure and numbering (e.g. `S3.1`).

2. **Choose the seams.** Name where the feature will be tested: the highest public boundary that observes the behavior (a request spec, a system journey, an MCP call). Prefer existing seams; the fewer the better. Confirm the seams with the user before writing.

3. **Write the spec** in the `brevity-is-human` voice to `<specs dir>/<id>-<slug>.md` with this shape:

   ```markdown
   # <id> — <title>

   Decision: <PD-NNN and one line, if this spec records a new product decision>.
   Roadmap: product <ref>, workstream <ref>, milestone "<name>".

   ## Problem
   | What happens | Where | Effect |
   (from the user's or client's perspective)

   ## Goals
   1. Outcomes a user could observe.

   ## Non-goals
   - What we are deliberately not doing, and why when it is not obvious.

   ## Decisions
   ### 1. <decision>
   The behavior, the data it needs, the invariants, the API/MCP contract.
   No file paths or code — they go stale. Exception: a schema or state
   machine a prototype settled, trimmed to the decision.

   ## Testing
   The agreed seams, what each catches, and prior art in the repo.

   ## Open questions
   What still needs the user or the client.
   ```

   If the spec settles a new product decision, append the `PD-NNN` entry to the decisions file in the same change.

4. **Publish to Studio.** Find or create the milestone for this spec in the workstream (`create_milestone`, named `<id> · <title>`). Create a native document on it (`create_document`, `subject_type: Milestone`) with the spec's content and title, and `connect` the milestone to the product's capability or goal it serves. Use stable idempotency keys (spec id + purpose).

5. Report the file path, the milestone ref and the document ref. The next step is the `to-tickets` skill.
