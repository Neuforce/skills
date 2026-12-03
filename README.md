# Neuforce skills

Agent skills for building a software product with AI agents, the way Neuforce builds them. A founder's interview becomes a roadmap, a request becomes a spec, the spec becomes small tested changes, and every decision is written where the next person or agent will read it.

The skills are plain `SKILL.md` files in the open [Agent Skills](https://agentskills.io) format, so they run in Claude Code, Codex and Cursor. Most of them record work in Studio, Neuforce's work tracker. The table below says which ones work without it.

## Install

**Claude Code**

```bash
claude plugin marketplace add Neuforce/skills
```

```bash
claude plugin install neuforce@neuforce
```

Skills run as `/neuforce:<skill>`. The ones not marked *manual* also load on their own when the task calls for them.

**Codex**

```bash
npx skills@latest add Neuforce/skills -a codex
```

**Cursor**

```bash
npx skills@latest add Neuforce/skills -a cursor
```

Details for each harness, including how to connect Studio, are in [docs/harnesses](docs/harnesses/README.md).

## Starting a build with Neuforce

1. In your product's repo, run `/neuforce:onboarding`. Your agent reads the repo, interviews each founder and writes into `docs/` the vision, what the product does today, and a roadmap of capabilities by stage in six-week cycles. It takes about an hour per person and can stop and resume.
2. Open a pull request with what it wrote and send the link to your Neuforce team. We size the work and confirm the first cycle with you at the kickoff.
3. At the kickoff, `/neuforce:neuforce-setup` connects the repo to its workstream in Studio.

## The skills

| Skill | What it does | Studio |
|---|---|---|
| `onboarding` | Before a build: documents the vision, what the product does today and the roadmap by stage, from the repo and an interview with each founder. *Manual.* | Not needed |
| `neuforce-setup` | Connects a repo to its Studio workspace, product and workstream, and names the command that proves a change works. *Manual.* | Required |
| `intake` | Turns meeting notes, a transcript, a thread or an email into requests in Studio, checked against what is already there. *Manual.* | Required |
| `signaling` | Turns one signal (a request, a thread, an alert) into one request with its source, its kind and the capability it touches. | Required |
| `intent-architecture` | Works out with the person who asked what they need, in rounds of numbered questions, each with a proposed answer. | Required |
| `grilling` | Questions a plan until every decision is made, and records the decisions and the terms in the repo. | Optional |
| `grill-me` | A shorter interview to sharpen a plan before anything is built. *Manual.* | Not needed |
| `to-spec` | Turns a settled conversation into a spec in the repo and on its Studio milestone. *Manual.* | Required |
| `to-tickets` | Breaks a spec into thin end-to-end slices, published as Studio tasks that name what blocks them. *Manual.* | Required |
| `implement` | Builds one task test-first, proves it with the repo's check command and reports on the task. *Manual.* | Required |
| `tdd` | Red, green, one vertical slice at a time, at seams agreed in advance. | Not needed |
| `bobcat` | The builder agent a person runs in their IDE: from a Studio task to one pull request, with sub-agents in separate worktrees. | Required |
| `handoff` | Compacts a session so another agent or a teammate can continue it. *Manual.* | Optional |
| `retro` | Reviews a session and proposes changes to checks, docs and skills, most severe first. *Manual.* | Optional |
| `stages` | The eight stages a change goes through, what each one needs and who works it. | Required |
| `studio` | How work is organized in Studio and which MCP tool does what. | Required |
| `brevity-is-human` | The voice for anything people read: the point first, one idea per sentence, nothing to skip. | Not needed |

## Studio

Studio is where Neuforce and its clients keep the work, for people and agents alike. It speaks MCP at `https://studio.neuforce.ai/mcp`. Clients get access with their engagement; without it, the skills marked *Not needed* or *Optional* still work.

## Versions

Each release is a tag (`v1.0.0`) with its notes on the Releases page. What changed and why is in [CHANGELOG.md](CHANGELOG.md).

## Contributing, security and license

- To propose a fix or a new skill, read [CONTRIBUTING.md](CONTRIBUTING.md).
- To report a vulnerability, follow [SECURITY.md](SECURITY.md). Never open a public issue for it.
- The code and text are under the [MIT license](LICENSE). The Neuforce name and logo are not; see [NOTICE.md](NOTICE.md).
- Several skills adapt Matt Pocock's MIT-licensed skills; see [THIRD_PARTY_NOTICES.md](plugins/neuforce/THIRD_PARTY_NOTICES.md).

Questions: hi@neuforce.ai.
