# Neuforce skills

A public Claude Code plugin marketplace, MIT, with Neuforce's agent skills for building software products. Anyone can read everything here, including the history.

- Marketplace manifest: `.claude-plugin/marketplace.json`. The one plugin is `plugins/neuforce/`: manifest in `.claude-plugin/plugin.json`, skills in `skills/<name>/SKILL.md`. Studio is connected by each user, not by the plugin.
- Skills read per-repo configuration from a `## Neuforce` section in that repo's `AGENTS.md`, written by `neuforce-setup`. To change its shape, change `neuforce-setup` and the README first, then every skill that reads it.
- Never add client names, real people, prices, credentials, internal links or private repositories. Use fictional examples.
- Everything written here follows the `brevity-is-human` skill. The rules for changing a skill are in `CONTRIBUTING.md`.
- Before committing: `claude plugin validate .`, `claude plugin validate plugins/neuforce` and `bin/check-public`.
