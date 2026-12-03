# Claude Code

**Install.** `claude plugin marketplace add Neuforce/skills`, then `claude plugin install neuforce@neuforce`. Skills run as `/neuforce:signaling`, `/neuforce:intent-architecture`, and so on. Connect Studio with `claude mcp add --transport http -s user studio https://studio.neuforce.ai/mcp`, or as a connector in claude.ai.

**Where it reads.** `AGENTS.md` at the repo root, in place of `CLAUDE.md`; `.claude/rules/` for path-scoped rules; the plugin's skills. Rules are context, not enforcement: to block an action, use a hook.

**The four entries.**

- *A signal arrives.* A scheduled task (`/schedule`, or claude.ai/code/routines): a prompt that runs `signaling` and `intent-architecture` on a source, on a cron (hourly at least), on a GitHub event, or fired from the API with a bearer token, so a transcript tool or a monitor can start it. Runs are full cloud sessions on the repo, with its committed skills.
- *A request is raised in Studio.* The same scheduled task fired by Studio's webhook on `task.raised`, or hourly with `list_work status: raised` as its first step.
- *A pull request opens.* A scheduled task on the GitHub event, with the review the repo asks for; or a subagent in `.claude/agents/review.md` that preloads the `tdd` skill and runs when mentioned.
- *Monday.* A weekly cron on `signaling` grouping.

**Subagents.** A Markdown file in `.claude/agents/` with `name`, `description`, `tools`, `skills` (preloaded); invoked by description match or `@name`. Use one per role when one session must not hold every tool.

**Hooks.** `PreToolUse`, `PostToolUse`, `Stop` and more, in `settings.json` or a skill's frontmatter, as a command, an HTTP call or a prompt. Use them to run the check command before a commit, or to refuse a write outside the task's scope.

Docs: code.claude.com/docs/en/skills, /routines, /hooks, /sub-agents, /memory, /plugin-marketplaces.
