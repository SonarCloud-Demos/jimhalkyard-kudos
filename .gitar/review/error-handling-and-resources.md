# Error handling and resource management

Gitar already reviews for missing error handling on external calls and for resource leaks. This file adds patterns Gitar weighs less by default.

## Scope

Code under `[[SOURCE_PATHS]]` that handles errors, retries operations or holds connections, files, locks or streams.

## Also flag

- An exception or error that is caught and only logged on a path where the caller needs to know it failed.
- A retry loop with no attempt limit or backoff.
- A multi-step write where a failure part-way leaves data inconsistent and nothing rolls it back.
