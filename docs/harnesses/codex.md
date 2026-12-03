# Codex

**Install.** `npx skills@latest add Neuforce/skills -a codex`. Codex reads `.agents/skills/` from the working directory up to the repo root, and `~/.agents/skills/`; it names the open standard as its base. Invoke with `/skills` or `$name`. Add Studio's MCP server in `~/.codex/config.toml`.

**Where it reads.** `~/.codex/AGENTS.md` first, then the repo's `AGENTS.md` from the root down to the working directory, closer files overriding; 32 KiB in all. Standing review rules go under a `## Code Review Rules` heading in `AGENTS.md`.

**The four entries.**

- *A signal arrives.* A scheduled task (learn.chatgpt.com/docs/automations) on an app event: a Gmail message, a Slack channel message. Prompt: `signaling`, then `intent-architecture`. Events and schedules do not combine; one task per trigger.
- *A request is raised in Studio.* A time schedule (RRULE) whose first step is `list_work status: raised`.
- *A pull request opens.* Connect the repo and turn on automatic review; `@codex review` on a pull request reviews it; `@codex <request>` starts a cloud task on it.
- *Monday.* A weekly schedule on `signaling` grouping.

Scheduled tasks run locally in the desktop app (in the project or a worktree) or in the cloud from the web; a team shares them through a service account. Cloud tasks run in a published environment (repos, install script, secrets) and end as a commit or a pull request.

Docs: learn.chatgpt.com/docs/build-skills, /agent-configuration/agents-md, /automations, /cloud, /third-party/github.
