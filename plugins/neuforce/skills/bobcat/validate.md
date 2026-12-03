# The Validate report

One comment on the task, in the person's language (the template is in English; write it in theirs), posted when the pull request is green and has its preview. The person decides from this comment alone, so it never points to another task or message for anything (the `stages` skill).

```markdown
Ready to validate: <PR link>

**Preview:** <URL>
**Test account:** <user> / <password> (only opens this preview)

**What to try:**
1. <step, and what you should see>
2. <step, and what you should see>

**What I checked:** <checks run and their result; what I opened in the preview>.
**What I did not check:** <what was not verified, and why>.

If it is right, move the task to Ready.

— Bobcat de <persona>
```

The test account is disposable and lives apart from production, so it goes in full. A real credential never goes here.

Write "What I did not check" even when the list is short: an empty line there reads as "everything was checked".
