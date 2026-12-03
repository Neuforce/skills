# Capabilities template

Fill `docs/capabilities.md` in the client's repo with this shape. Draft it from the code before the interview; the founders correct it.

```markdown
# Capabilities

What the product lets a user do, today and planned. Updated <date>.

## <Capability, as an outcome: "A traveler books a hotel without leaving the chat.">

- **Stage:** 1 · 2 · later
- **Today:** works · partial · idea
- **Where it lives:** <folders, routes, screens, branches>
- **Depends on:** <API, partner, decision, another capability>
- **User stories:**
  - [works] <who> <does what> so that <outcome>
  - [partial] …
  - [idea] …
- **Work in progress:** <open branches, issues, TODOs, prototypes>
- **Notes:** <what breaks, known limits>
```

How to fill it:

- One capability per outcome a user would name. Group screens and endpoints under the capability they serve.
- "Works" means a person can do it end to end today in the environment users touch. Anything less is "partial".
- A user story names a real user from `docs/product.md`, never "the user".
- Code with no capability behind it goes under a last section, **Not tied to a capability**, so nothing found in the repo is lost.
