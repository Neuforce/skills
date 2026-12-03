# Contributing

These skills are how Neuforce builds software, and every change is reviewed by the people who run that process. Fixes and ideas from outside are welcome.

## Before you open a pull request

- For a new skill or a change in how a skill behaves, open an issue first. A typo or a broken link can go straight to a pull request.
- Describe a real case: what you asked, what the agent did, and what it should have done. A change without a case is hard to judge.
- Keep one skill per pull request.

## How a skill is written

- A skill is `plugins/neuforce/skills/<name>/SKILL.md` with `name` and `description` in its frontmatter. The agent reads the description to decide when to use it, so it says what the skill does and when.
- Skills a person starts on purpose set `disable-model-invocation: true`. Skills that hold a reusable discipline (`grilling`, `tdd`, `brevity-is-human`) do not. A manual skill may call a model-invoked one, never another manual one.
- Refer to Studio MCP tools by bare name (`create_task`) and to other skills by name (`the tdd skill`), so the text works in every harness.
- Write in the `brevity-is-human` voice. Cut any instruction that does not change what the agent does: each one is loaded into every session that uses the skill.
- Never include client names, real people, prices, credentials, internal links or private repositories. `bin/check-public` rejects the common cases.
- Content adapted from another project keeps its attribution and gets a row in `plugins/neuforce/THIRD_PARTY_NOTICES.md`.

## Checks

```bash
claude plugin validate .
```

```bash
claude plugin validate plugins/neuforce
```

```bash
bin/check-public
```

CI runs all three on every pull request. Bump `version` in `plugins/neuforce/.claude-plugin/plugin.json` and add a line to `CHANGELOG.md` with what changed and why.

## Review

Every change to `main` goes through a pull request approved by a code owner (see `.github/CODEOWNERS`). Pull requests from forks run CI only after a maintainer approves the run.

## Conduct

Everyone here follows the [code of conduct](CODE_OF_CONDUCT.md).
