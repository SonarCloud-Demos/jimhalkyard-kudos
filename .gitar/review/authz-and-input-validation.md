# Authorisation and input validation

Gitar already reviews for injection, missing authorisation and trusting client-supplied values. This file only records facts about this repository that Gitar cannot infer.

## Scope

HTTP endpoints, API handlers and code that reads untrusted input in `[[SOURCE_PATHS]]`.

## Repository facts

- Authorisation is enforced in `[[AUTHZ_LOCATION]]` (for example a middleware, decorator or policy engine). A handler that bypasses it is a finding.
- These endpoints are intentionally public and unauthenticated: `[[PUBLIC_ENDPOINTS]]`.
- Resource ownership is checked by `[[OWNERSHIP_CHECK]]`. Operations on user-owned resources must call it.
