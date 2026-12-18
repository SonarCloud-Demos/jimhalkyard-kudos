# API compatibility

Gitar already treats a broken public API contract as critical, traces callers of changed APIs and, with cross-repository analysis, checks consumers in other repositories. This file only records which contracts are public.

## Scope

API contracts published by this repository: `src/routes/*.routes.ts, src/models/types.ts` (Hono route handlers and Zod validation schemas).

## Repository facts

- Public, externally consumed contracts: none — all APIs are internal to this application.
  <!-- This app has no external consumers; the bundled frontend under public/ is the only client. -->
- Internal or beta contracts that may change without notice: all routes under `/api/` (auth, kudos, feedback, admin).
- Our deprecation policy: none — internal application with no external consumers requiring deprecation notices.
