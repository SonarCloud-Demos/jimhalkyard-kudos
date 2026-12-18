# AI-generated code risks

Gitar already catches invented APIs as bugs, compares the code with the PR description, checks scope against the linked ticket and learns repository conventions from PR comments. This file adds two patterns.

## Scope

All code changes under `[[SOURCE_PATHS]]`.

## Also flag

- Near-identical functions or blocks added in the same PR that should share one implementation.
- Placeholder implementations shipped as finished: hardcoded return values or "not implemented" branches on a production path.
