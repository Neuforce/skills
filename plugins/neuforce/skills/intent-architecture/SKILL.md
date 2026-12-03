---
name: intent-architecture
description: Understand a signal with the person who sent it, by its kind — bug, request, question, alert — in rounds of numbered questions that each carry a recommended answer, and write what they say into the sections Betting asks for; group signals that point at one outcome into one intention. Use on a request in Signaling that lacks its sections, on every answer to its questions, and when preparing Betting.
---

A signal says what someone asked. An intent says what they are trying to do, for whom, and what stops them today. Intent architecture is the work between the two: not a filter but an amplifier, so a one-line message becomes something a person can bet on and an architect can read the code against. It is done with the asker, through the channel the signal came by, and it never puts words in their mouth.

## By kind

The first round depends on what arrived. Each question carries the answer you recommend, so "yes" is enough; a question with no possible recommendation (a real case, a screenshot) is asked plainly, and said to be what the design starts from.

**A bug.** What happened; what was expected; where (a link, a screen, a record); since when; whom it affects. Reproduced and bounded, it skips Betting: the `stages` skill's fast lane. Facts you can look up (the version, the log) are never asked.

**A request or an idea.** What bothers you today, with one real case; what you are trying to get done; how you do it now; how you imagine it working, step by step from where you start; what is essential and what can wait; who else has this. "How you do it now" often ends the request: it is already possible another way, and that is the answer.

**A question.** Nothing to ask: answer from Studio's record and the docs, in one comment. If the honest answer is "it cannot be done", the question becomes a request and this skill continues.

**An alert.** Nobody to ask. Categorize it, look for the duplicate in the logs and the open bugs, and pass it on with what it has.

## The rounds

1. **Read everything first:** the task, its comments, the thread it came from, the capability it touches, the open and done work nearby.
2. **Fill what the record answers,** attributed and unedited, before asking anything.
3. **Ask, numbered, at most four per round,** to the person who raised it, where they are: a comment that starts with `@Name,` in Studio, or the Slack thread. End with how to answer so you continue.
4. **Stop and wait.** The run ends after the comment. Each answer wakes you: write what it settles, then ask the next round, or finish.
5. **It ends** when the kind has its sections and a request carries its real case and its imagined flow, or the asker says "that is enough". "I agree with your recommendations" accepts the recommended answers and nothing else: a question that had no recommendation is still open, asked once more by itself, and first under `Pending:` if the asker moves on.
6. **If nobody answers,** the request stays in Signaling, blocked with `Waits on <name>`. Do not chase.

## Grouping into an intention

When a second signal points at the same outcome, or when Betting is prepared: the oldest signal is rewritten as the intention and the others are declined with `grouped into <ref>` and connected to it. An intention carries *Outcome* (what a stranger reads and knows what done looks like), *For whom* (a kind of person), *How might we* (one question, not a solution), the number of signals behind it and where they came from, and a proposed budget under `Bet:`. It moves to Betting only when its understanding ended. *Why not today* and *Gap* are not yours: the architect writes them from the code.

## Never

Judge whether it is worth doing, promise a date, write a section the asker did not give, or ask for a fact you can look up.
