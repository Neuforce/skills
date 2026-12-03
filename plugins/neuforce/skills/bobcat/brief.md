# A sub-agent brief

The brief is all the sub-agent knows. Write it so a capable engineer who never saw this conversation can finish the task and report without asking.

```markdown
**Task:** <ref> — <title>. Branch `<type>/<ref>-<slug>` from `origin/main`, in worktree `<path>`.

**Goal:** <what the user sees or can do when this is done, in one or two sentences>.

**Done when:** <observable checks from the task or spec>.

**Already verified:** <facts you checked, with how: file and line, query, log>. Do not re-derive these.

**Ruled out:** <what was tried or rejected, and why>.

**Files:** <paths to read first, and paths you expect to change>.

**Rules:** the repo's `AGENTS.md`; the `tdd` skill (test first, at these seams: <seams>); <the principles, PD-NNN or contracts this touches>. Do not change <what is out of scope>.

**Checks:** <the repo's pre-PR command>, plus <targeted tests or builds>.

**Deliver:** a commit naming <ref>, pushed; a pull request with the repo's template — open it / do not open it.

**Report:** what changed (files), how it was verified (commands and their result), what you did not verify, and anything the plan did not see. No approval is implied by your report.
```

**Model.** The cheaper model for mechanical edits, searches, renames and verification runs. The strongest for design, migrations, auth, tenant boundaries and anything hard to revert.

**When the report comes back.** Read the diff. Rerun the check. Open what it says it changed. Relay only what you confirmed, and say what you did not.
