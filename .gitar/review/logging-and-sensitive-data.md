# Logging and sensitive data

Gitar already reviews for hardcoded secrets and data exposure. This file names the data this repository treats as sensitive and the patterns that matter for it.

## Scope

Logging statements, error messages, URLs and telemetry in `[[SOURCE_PATHS]]`.

## Also flag

- Fields from the sensitive list below written to logs, URLs or query strings without redaction.
- A whole object or payload logged when it contains any field from that list.
- Debug or trace logging without a level guard inside these hot paths: `[[HOT_PATHS]]`.

## Repository facts

- Sensitive fields: `[[SENSITIVE_FIELDS]]` (for example email, phone, card number, health data, session token).
- Redaction is applied by `[[REDACTION_MECHANISM]]`. Values that pass through it are safe to log.
