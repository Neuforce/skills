# Running the line in your harness

The skills in this repo are plain `SKILL.md` files in the open Agent Skills format (agentskills.io, donated by Anthropic to the Agentic AI Foundation on 2026-10-22). Claude Code, Cursor, Codex and Y Combinator's QM all read them. What differs per harness is where the files go and how a run starts without a person typing: a call transcript lands, a bot reports, a request is raised in Studio, a pull request opens, Monday comes.

Whatever you use, the shape is the same:

1. **Install the skills** where your harness reads them (one command per harness, below).
2. **Set up the repo:** run `neuforce-setup` once, so `AGENTS.md` carries the `## Neuforce` section (workspace, product, workstream, check command, where specs and decisions live). Every harness reads `AGENTS.md`.
3. **Connect Studio** as an MCP server, `https://studio.neuforce.ai/mcp`, with your own account. The skills act as you.
4. **Wire the four entries** as automations, each one a prompt that names the skill and the source:
   - *A signal arrives* (a transcript, a mail, a Slack thread, a monitor's report): `signaling`, then `intent-architecture`.
   - *A request is raised in Studio* in your workstream: `intent-architecture`.
   - *A pull request opens or changes*: the review the repo's `AGENTS.md` asks for.
   - *Monday*: `signaling` grouping into intentions, to prepare Betting.
5. **Ask your agent how to work here.** Open a session in the repo and say: *"Explain how I should work in this project the way we work at Neuforce."* The `stages` and `studio` skills answer; if the answer is wrong, the fix is a pull request to this repo.

Per harness: [Claude Code](claude-code.md) · [Cursor](cursor.md) · [Codex](codex.md) · [QM](qm.md).

## What Anthropic published, and how these skills follow it

- **The format.** `name` and `description` in the frontmatter are what an agent sees at startup; the body loads only when the skill is used; bundled files only when needed (progressive disclosure). Keep a skill under 500 lines and one level of references. Ours do; `skills-ref validate` checks the format. Source: agentskills.io/specification and anthropic.com/research/equipping-agents-for-the-real-world-with-agent-skills (2025-10-16).
- **The harness as a line.** "Harness design for long-running application development" (2026-03-24) separates planner, generator and evaluator, because an agent praises its own work; it drops parts of the harness as models improve. Our line does the same with people: the one who builds never reviews, and the stages are what stays when a model gets better.
- **Source control for agents.** "Redesigning source control at Anthropic" (2026-10-13): their merges went from about 2,500 a day to over 30,000 when clients became agents and jobs. We are not there; one pull request per task, reviewed by someone who did not write it, is what we run.
- **Nothing framed as an AI-native SDLC.** Anthropic has no page that names one. The eight stages are ours, from what building Studio taught us; the `stages` skill is where they live.
