---
name: studio
description: "How Neuforce uses Studio as the one place for work: workspaces, workstreams and their stages, requests and tasks, capabilities, milestones as bets, comments as the record, and the MCP tools by name. Use before reading or writing anything in Studio, or when someone asks where something lives."
---

Studio is where the work is, for people and agents alike, whatever harness each one uses. Nothing is decided in a chat that is not written on the task; a task's conversation is its record. Studio speaks MCP (`https://studio.neuforce.ai/mcp`) and REST; the browser, the API and MCP do the same things.

## The shape

- **Workspace:** a company or a client (`NEU` is Neuforce). A client with several projects gets its own workspace; a Neuforce product lives in `NEU`.
- **Product** and its **capabilities:** what the product does, as a list of outcomes. A request connects to the capability it touches; a capability is a tag, never a gate.
- **Workstream:** where a team's work flows, with its own stages (the `stages` skill) and a receiver per stage. One workstream per product or client project; refs look like `APP-918`.
- **Request:** a task nobody has taken yet (`status: raised`). It is how everything enters: a request is created with `request: true`, and an editor accepts it into a workstream or declines it with a reason.
- **Task:** work in a workstream and a stage, with a work type (`Feature`, `Bug`, `Task`), an assignee, and `blocked_reason` when it waits on something named.
- **Milestone:** a bet placed in a cycle for a capability, with an owner and a health. Cycles are two weeks.
- **Document:** a page in the workspace, linked to what it is about: a decision, a plan, a weekly.
- **Member:** a person or an agent. An agent is a member like any other, with its own identity, and signs its comments.

## Conventions on a task

- The first line of a description is `Source:` when the task came from outside: the channel and the message or thread.
- The asker's words stay as they said them, attributed (`Dana, 2026-11-02: "..."`). Nobody edits them; one groups them.
- Sections by kind, under bold headings: a bug's five facts; a request's *Outcome*, *For whom*, *How might we*; the architect's *Why not today*, *Gap*; `Bet:`; `Pending:` last, with what is still open.
- A comment that starts with `@Name,` wakes that member; a bare name does not. One comment per round: what was understood, what was done, the one question for a person.
- Nobody moves a task to Done by hand: Done is the deploy verified live, with the evidence linked.

## The tools, by name

Reading: `read_howdy` (what needs you now), `list_work` (filter by status, assignee, builds, work type; `status: raised` lists requests), `read_workstream`, `list_capabilities`, `read_capability`, `list_milestones`, `read_roadmap`, `read_document`, `list_comments`, `read_activity`, `list_members`, `list_agent_runs`.

Writing: `create_task` (with `request: true` for a request), `update_task` (status, stage, assignee, description, `blocked_reason`, `archived: false` to restore), `add_comment`, `connect` (a task to a capability, a milestone, a document), `create_document`, `update_document`, `create_milestone`, `archive_task`.

Every write takes `workspace_ref` and an `idempotency_key`, so a retried call writes once. Pass `workspace_ref` on every call that takes it. Large listings page with `cursor`; take all pages before saying something does not exist.

## What never happens here

An agent never judges whether something is worth doing, never promises a date, and never archives: those are a person's. A change to the product is never made from a Studio comment; it is a pull request in the product's repo, linked from the task.
