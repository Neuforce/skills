# Cursor

**Install.** `npx skills@latest add Neuforce/skills -a cursor`. Cursor reads skills from `.agents/skills/` and `.cursor/skills/` in the project (they travel with the repo) and `~/.cursor/skills/` for the user (the only user path that syncs to Cloud Agents). Invoke with `/name`, or let it match. Add Studio's MCP server in Cursor's settings with the URL above.

**Where it reads.** `AGENTS.md` at the root, nested ones per directory; `.cursor/rules/*.mdc` with `description`, `globs` and `alwaysApply`. Team Rules override project rules.

**The four entries, as Automations** (cursor.com/automations, or the `/automate` skill). An automation is a cloud agent started by a trigger, with a prompt that names the skill:

- *A signal arrives.* Trigger: a Slack channel message, a Linear issue, a webhook from the transcript tool or the monitor, Sentry or PagerDuty. Prompt: run `signaling`, then `intent-architecture`, on the payload.
- *A request is raised in Studio.* Trigger: a webhook from Studio, or a schedule that starts with `list_work status: raised`.
- *A pull request opens.* Trigger: GitHub pull request, push, label, review or comment. Prompt: the review the repo's `AGENTS.md` asks for. Or `@cursor` in the pull request's comment.
- *Monday.* Trigger: a cron.

Automations run as you or as a service account, and are billed as cloud-agent usage. `.cursor/hooks.json` runs command hooks inside the cloud agent. Whether a cloud run loads project skills is not stated in Cursor's docs; keep the skills in the repo, which rides along.

**API.** `POST https://api.cursor.com/v1/agents` with a prompt starts an agent; `POST /v1/agents/{id}/runs` follows up. Use it when a trigger Cursor does not list has to start a run.

Docs: cursor.com/docs/skills, /rules, /cloud-agent, /cloud-agent/automations, /cloud-agent/api/endpoints.
