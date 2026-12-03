---
name: tdd
description: Test-driven development — red, green, one vertical slice at a time, at agreed seams. Use when building features or fixing bugs test-first, or when the user mentions red-green-refactor or integration tests.
---

<!-- Adapted from mattpocock/skills, Copyright (c) 2026 Matt Pocock, MIT License: https://github.com/mattpocock/skills/blob/main/LICENSE. Changes are listed in THIRD_PARTY_NOTICES.md at the root of the neuforce plugin. -->

TDD is the red → green loop. This skill says what a good test is, where tests go, and what to avoid. Read the glossary named in `AGENTS.md` first, so test names match the domain's words, and respect `PD-NNN` decisions in the area.

## What a good test is

Tests verify behavior through public interfaces, not implementation details. A good test reads like a specification ("a cancelled order refunds the customer") and survives a full rewrite of the code. See [tests.md](tests.md) for examples and [mocking.md](mocking.md) for when to mock.

## Seams

A **seam** is the public boundary you test at — a request, a system journey, an MCP or REST call, a model's public method. **Test only at agreed seams.** If the spec named them, use those; otherwise propose them to the user with a line each on what it catches and what it misses, and wait for agreement.

## Anti-patterns

- **Implementation-coupled:** mocks internal collaborators, tests private methods, or checks through a side channel (querying the database instead of the interface). It breaks on refactor while behavior holds.
- **Tautological:** the expected value is computed the way the code computes it, so it can never disagree. Expected values come from an independent source: a literal, a worked example, the spec.
- **Horizontal slicing:** all tests first, then all code. Work one test → one implementation → repeat; each cycle learns from the last.

## Rules of the loop

- **Red before green.** Write the failing test, watch it fail for the right reason, then write only enough code to pass.
- **One slice at a time.** One seam, one test, one minimal implementation per cycle.
- **Refactor at review,** not inside the loop.
