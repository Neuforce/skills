---
name: intake
description: Turn raw input — meeting notes, a call transcript, a Slack thread, a client email, a pasted document — into requests raised in Studio, deduplicated against what is already there.
disable-model-invocation: true
argument-hint: "The source: pasted text, a file path, a link, or a description of where to look"
---

Intake turns what a client or teammate said into **requests** in Studio: tasks created with `request: true`, which stay `raised` until an editor accepts them into a workstream. Intake never accepts, schedules or assigns; that is triage, and it is a person's call.

## Steps

1. **Read the source.** Use the argument: pasted text, a local file, or a connector the session has (meeting notes, Slack, mail, Drive, Notion). If it names no source, ask for one. Read the `## Neuforce` section of `AGENTS.md` if the session is in a repo; otherwise ask which Studio workspace and client this is for.

2. **Extract asks, not topics.** An ask is something someone wants changed, built, fixed or answered. For each, record:
   - A title in the client's or user's outcome, not our solution ("Customers can see their last order", not "Add orders endpoint").
   - Who asked, and the words they used (one short quote).
   - Why, if they said; what would show it is done, if they said.
   - The product or capability it concerns, if you can tell.
   - Whether it is a bug or a feature.
   Leave out decisions already made, small talk, and things that are only information. Put information worth keeping in the summary instead.

3. **Deduplicate.** `list_work` with `status: raised` and the open work for the same client or product. When an ask matches an existing task, propose a comment on that task instead of a new request.

4. **Show the batch before writing.** A numbered table: title, who asked, new or comment-on `<ref>`, the product or capability. Ask the user to approve, edit or drop rows. Flag anything ambiguous enough to need the `grill-me` skill before it becomes work.

5. **Write**, in the `brevity-is-human` voice. For each approved new ask, `create_task` with `request: true`, the bug or feature work type from `AGENTS.md`, the workstream from `AGENTS.md` (or the one the user named), and a description containing: the quote and who said it, the why, what done looks like, and the source (meeting title and date, thread link, file). Connect the request to its capability or product. For matches, `add_comment` on the existing task. Use a stable `idempotency_key` per ask (source + title) so a rerun does not duplicate.

6. **Report** the refs created and commented on, and the open questions that still need the client.
