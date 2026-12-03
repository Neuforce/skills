---
name: signaling
description: Turn one signal — a request raised in Studio, a Slack thread, an email, a call transcript, a bot's report, an alert — into one request in Signaling with its source, its kind and its capability, or into a link to the task that already covers it. Use on anything the project hears, before anyone judges it.
---

A signal is anything the project hears. It is not yet work anyone decided to do. Signaling records it once, where the work is, with where it came from and what it touches, and judges one thing only: is it new. Whether it is worth doing is Betting's, and a person's. Signaling filters nothing: a request nobody wanted is dropped later, with a reason, not lost here.

Every entry point runs the same steps, whatever harness runs them: the `intake` skill on a pasted source, an agent woken by a Studio request, an automation fed a call transcript or a monitor's report.

## Steps

1. **Read it whole,** with its thread. Say in one sentence what was asked, for whom, and by whom. If it is several asks, each is a signal.
2. **Name its kind.** A bug: something worked differently from what was expected. A request or an idea: something wanted that does not exist. A question: "how is X going", "how do I do Y". An alert: a system wrote it, there is nobody to ask. Noise: not about this product. When the kind is unclear, that is the first question for the asker, with the kind you read as the recommended answer.
3. **Search before creating.** `list_work` with `status: raised`, then the open work and the done work of the same product. If a task covers it, connect the signal to it, answer the asker with the ref in one line, and create nothing. A second signal on the same outcome is what makes an intention worth grouping.
4. **Record it** as a request (`create_task` with `request: true`), titled in the asker's outcome ("Members see who is late", not "add a late query"), with `Source:` as the first line of the description and the asker's words under it, as they said them, marked as theirs. `connect` it to the capability it touches; if none fits, write "no capability covers this" in your comment and connect nothing: that line is a signal for the product owner.
5. **Hand it on.** A bug or a request with someone to ask continues in the `intent-architecture` skill, in the same run. An alert goes on with what it has. A question is answered from Studio and the docs; when the answer is "it cannot be done", a request is born. Noise is archived with the reason, by a person.
6. **Report** in one line: created, with its ref, or already covered, by which ref.

## Never

- Judge value, promise a date, or assign a developer: who takes work that enters a stage is the workstream's to say.
- Edit the asker's words, or write sections the asker did not give.
- Create a second request for the same outcome: group, do not duplicate.
