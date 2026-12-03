---
name: neuforce-setup
description: Configure a repo for the Neuforce process — which Studio workspace, product and workstream its work lives in, where specs and decisions go, and the command that proves a change works. Run once per repo.
disable-model-invocation: true
---

Every other Neuforce skill reads a `## Neuforce` section in the repo's `AGENTS.md`. This skill writes it.

## Steps

1. Read `AGENTS.md`, `CLAUDE.md`, `README.md` and the `docs/` tree, if they exist. If a `## Neuforce` section already exists, show it and ask what to change instead of starting over.

2. Find the facts yourself with the Studio MCP tools (`whoami`, `list_programs`, `list_clients`, `list_products`, `list_workstreams`, `list_work_types`) and the repo (CI workflow, `bin/`, `package.json`, `Makefile`). Then ask the user to confirm, in one round, with your recommendation for each:
   - Studio workspace ref, and the product and workstream this repo builds (a client's, or internal).
   - The client, if any.
   - The check command that must pass before a change is handed off (e.g. `bin/ci`, `pnpm check`).
   - Where specs live (default `docs/specs/`), where product decisions live (default `docs/product_decisions.md`, numbered `PD-NNN`), and the glossary (default `GLOSSARY.md`).
   - The work types to use for features, bugs and chores, from `list_work_types`.

3. Write the section to `AGENTS.md` (create the file if needed), using this shape:

   ```markdown
   ## Neuforce

   - Studio: workspace `<ref>`, product `<ref>` (<name>), workstream `<ref>` (<name>), client `<ref or none>`
   - Check: `<command>` — must pass before handing off a change
   - Specs: `<dir>` · Decisions: `<file>` (PD-NNN) · Glossary: `<file>`
   - Work types: feature `<name>`, bug `<name>`, chore `<name>`
   ```

4. Make sure Claude Code loads `AGENTS.md`: if `CLAUDE.md` is missing, create it with the single line `@AGENTS.md`; if it exists and does not import `AGENTS.md`, add that line at the top.

5. Create the glossary file if it does not exist, with a one-line header and no entries. The grilling sessions fill it.

6. Show the user the diff. Do not commit.
