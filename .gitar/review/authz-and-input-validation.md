# Authorisation and input validation

Gitar already reviews for injection, missing authorisation and trusting client-supplied values. This file only records facts about this repository that Gitar cannot infer.

## Scope

HTTP endpoints, API handlers and code that reads untrusted input in `src/routes/`, `src/middleware/`, `src/utils/submission.ts` and `src/models/types.ts`. Include the authorization logic in `src/services/auth.service.ts` and `src/services/feedback.service.ts` when assessing those handlers.

## Repository facts

- Authentication is enforced by `authenticate` in `src/middleware/auth.ts`, applied to protected route groups. Admin routes additionally require `requireRole('HR_ADMIN')` in `src/routes/admin.routes.ts`. Feedback visibility is enforced by `canViewFeedback` in `src/services/auth.service.ts`, called from `src/services/feedback.service.ts`. A handler that bypasses the applicable check is a finding.
- These endpoints are intentionally public and unauthenticated: `GET /` (the login page), `POST /api/auth/register`, `POST /api/auth/login` and `POST /api/auth/logout`. Other API routes and the dashboard pages require authentication.
- Feedback access is checked by `canViewFeedback` in `src/services/auth.service.ts` through `src/services/feedback.service.ts`; private kudos images in `src/routes/kudos.routes.ts` are restricted to the author or recipient. Keep these visibility and participant checks on operations that expose those resources.
