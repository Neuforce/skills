---
name: stages
description: The stages a software change goes through at Neuforce (Signaling, Betting, Shaping++, Building, Validate, Ready, Done, Dropped), what each takes in and gives out, who works it, and the one question it answers. Use when setting up a workstream, when a task is in a stage and the question is what it still needs, or when someone asks how we work.
---

A change travels eight stages. People decide twice: whether it is worth it (Betting) and whether it came out right (Validate). Everything else is a person's or an agent's work with a defined input and output, and nothing waits for a review nobody asked for.

Three questions, in this order, and never the other way round: **why not today? → should we? → how might we?** The problem space is written before anyone proposes a solution, and building is how we find out what planning cannot see.

## The stages

| Stage | Enters when | Who | Leaves when |
|---|---|---|---|
| **Signaling** | something arrives by any channel: a request, a Slack thread, a mail, a client's words, an alert | the operations agent with whoever sent it | it is a request with its source, its kind and its capability, understood (the `intent-architecture` skill), or archived as noise |
| **Betting** | an intention exists: *Outcome*, *For whom*, *How might we*, with *Why not today* and *Gap* read from the code | the person bets; the architect estimates | the person sets a budget, in USD of agent compute, or drops it |
| **Shaping++** | there is a bet | the architect (Lunkwill) | the spec and the decision record are on a branch, a prototype has a preview when the repo asks for one, and the build tasks exist |
| **Building** | build tasks exist | the engineer (Fook); the architect reviews | the pull request is green, reviewed, with its preview |
| **Validate** | a green pull request with a preview | the person | "I like it", or a comment that sends it back to Building |
| **Ready** | validated | the engineer | the engineer merges once the pull request is green on the commit the person validated, and main is deployed; the person's approval in Validate is the permission, nobody clicks twice |
| **Done** | merged: the deploy ran and the health check answers the commit | the engineer verifies live | never; the evidence (pull request, merge, deploy, verification) stays on the task |
| **Dropped** | a person or the operations agent lets it go | whoever drops it | never; the reason is a comment |

A bug or something obvious skips Betting: reproduced and bounded, it goes straight to Building. A stage without a receiver is a stage nobody works; a workstream names who takes what enters each stage, per work type.

## What each stage writes

- **Signaling:** the request's description starts with `Source:` (channel and thread or message) and keeps the asker's words, unedited and attributed. A bug carries *What happened*, *What was expected*, *Where*, *Since when*, *Whom it affects*. A request carries *Outcome*, *For whom*, *How might we*, one real case and the flow the asker imagines. Open questions go under `Pending:`.
- **Betting:** *Why not today* and *Gap* in the description, written from the code and marked as the architect's; the estimate as a comment, from what runs like these have cost; `Bet:` with the person's budget.
- **Shaping++:** a decision record (`PD-NNN`) and a short spec in the repo, with the principles it touches, its "Done when" and the seams its tests use; build tasks as vertical slices, each with what to build from the user's side, its observable "Done when", and what it waits on.
- **Building:** the test first, then the change; what the plan did not see, as a comment; the pull request with its evidence.
- **Validate:** one comment with the preview, the test account that opens it (user and password, in full), what to try, and what the agent checked. The test account is not a secret: it is disposable, opens only that preview, and lives in a database apart from production. Wherever the report is posted, Studio or Slack, it carries all of this and never points to another task or message for it; the person deciding may not know that task. The person answers with a comment, "approve" or a button; any explicit approval counts.
- **Ready, Done:** one comment each, with the link to what was looked at: the validated commit, the merge, the live check. If the merge is refused, the comment says what GitHub answered; the engineer never bypasses the rule.

## Drops, with a reason

Noise in Signaling; "should not" or "already possible another way" in Betting; "cannot be built" in Building, with the evidence; "can, but should not" in Validate, once the trade-offs are real. A drop is a decision, never an oversight.

## How a workstream adopts this

In Studio, the workstream's stages are these eight, each with its receiver; the repo's `AGENTS.md` names the check that gates Ready (the `neuforce-setup` skill writes that section); each product decides where its preview lives and for which changes it wants a prototype before Building. Nothing else is required to start.
