---
title: Tests attached to behaviour changes
description: Behaviour changes in source paths must include corresponding test changes
type: check
when: A pull request changes behaviour in application source files under `src/` or client-side JavaScript under `public/js/`
actions: Mark the check not met and list each behaviour change that has no new or updated test
---

# Tests attached to behaviour changes

Gitar's review only flags a missing test when it judges the gap important. This rule checks every pull request, so the requirement is applied consistently and recorded in the Verification block.

## Behaviour changes include

- New functions, methods, classes, endpoints or handlers
- Changes to logic, control flow, error handling, validation or authorisation

## Not applicable

- Documentation, comments, formatting, renames and moves that preserve behaviour
- Configuration-only changes such as environment variables or feature flag defaults

## Met

A new or updated test in the same pull request exercises each behaviour change. A test elsewhere in the repository counts only if the pull request description names it.

## Response

When the check is not met, list each changed file and behaviour without a test, and ask the author to add one or name the existing test that covers it.
