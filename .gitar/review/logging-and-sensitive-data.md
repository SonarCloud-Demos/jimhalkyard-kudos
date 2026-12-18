# Logging and sensitive data

Gitar already reviews for hardcoded secrets and data exposure. This file names the data this repository treats as sensitive and the patterns that matter for it.

## Scope

Server-side logging, error messages, browser-console output, URLs and query strings, and any telemetry in `src/**/*.ts`, `public/js/**/*.js`, and `scripts/**/*.ts`.

## Also flag

- Fields from the sensitive list below written to logs, URLs or query strings without redaction.
- A whole object or payload logged when it contains any field from that list.
- Debug or trace logging without a level guard inside these hot paths: `src/middleware/logger.ts` (registered globally with `app.use('*', logger)`), `src/middleware/auth.ts::authenticate`, and `src/services/auth.service.ts::verifyToken`. Authentication runs on protected pages and on the `/api/kudos`, `/api/feedback`, `/api/admin`, and `/api/auth/me` routes.

## Repository facts

- Sensitive fields and values: `password`, `hashed_password`, `JWT_SECRET`, and the `authToken` cookie/JWT (including its claims); user `email`, `name`, and `department`; `author_id` and `author_name` when they identify the author of anonymous feedback; feedback and kudos `message` text; and uploaded image content or paths when they reveal personal information.
- There is no general log-redaction utility. `toSafeUser` in `src/services/user.service.ts` omits `hashed_password` from API-safe user objects, while `shouldHideAuthor` in `src/services/auth.service.ts` is applied by `src/services/feedback.service.ts` to hide anonymous authors from non-HR users. Neither helper sanitizes logs; do not treat their output as generally safe to log. Omit sensitive values from logs or explicitly redact them before logging.
