---
title: Sensitive change owners and tests
description: Name the owners and the test commands for changes to sensitive paths
type: automation
when: Changes affect `src/middleware/auth.ts`, `src/routes/auth.routes.ts`, `src/routes/admin.routes.ts`, `src/routes/feedback.routes.ts`, `src/routes/kudos.routes.ts`, `src/services/auth.service.ts`, `src/services/feedback.service.ts`, `src/models/types.ts`, `src/db/`, or `.env.example` (authentication, authorization, access policy, validation schemas, database schema, or secret configuration)
actions: Post one advisory comment naming the owners from CODEOWNERS and the repository's commands for testing the affected area
---

# Sensitive change owners and tests

Gitar's risk triage already rates authorisation, payment, schema and secrets changes as High and explains why, and the review summary describes what changed. This rule adds what Gitar cannot infer on its own: who owns the code and how to test it.

## Response

Post one advisory comment that:

- Names the owners of each changed sensitive path, taken from `CODEOWNERS`. If no entry matches, say so rather than suggesting a generic role.
- Gives the repository's own commands for testing the affected area, taken from the `test` script in `package.json` (`bun test`, also documented in the README's Testing section).

Do not repeat the risk level, the change summary or review findings. This comment does not block approval or merge.
