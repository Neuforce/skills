# QM (Quartermaster)

Y Combinator's open-source "multiplayer agent harness for work", in Slack and on the web; MIT, `@yc-software/qm`, deployed with `qm init` to Fly or AWS in your own account. Each person or room has its own memory, files, credentials, skills, crons, watches, webhooks and sandbox. Its core loop is Pi; it is a harness of its own, not a driver of Claude Code or Codex.

**Install.** Skills import as packs from a git repository; point it at `Neuforce/skills` and grant the four skills to the room that runs the line, or promote them org-wide. Give the room Studio's MCP server as a credential.

**The four entries.**

- *A signal arrives.* A **watch** on the Slack channel where requests land, or a **webhook** the transcript tool or the monitor posts to. Prompt: `signaling`, then `intent-architecture`.
- *A request is raised in Studio.* A **webhook** from Studio, or a **cron** that starts with `list_work status: raised`.
- *A pull request opens.* A **webhook** from GitHub; the review the repo's `AGENTS.md` asks for.
- *Monday.* A **cron** on `signaling` grouping.

Because QM lives in Slack, the person's side of the line (answering `intent-architecture`'s rounds, betting) can happen in the same thread where the signal arrived. The record still goes to Studio.

Source: github.com/yc-software/qm. Release details reported by third parties are not verified here.
