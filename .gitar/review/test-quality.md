# Test quality

Gitar already checks that tests are correct: assertions match the behaviour and setup exercises what the test claims. This file adds patterns that weaken existing tests. The `tests-attached` rule owns the requirement that behaviour changes include tests.

## Scope

Test files.

## Also flag

- An assertion removed or weakened, for example an exact match changed to a substring or a specific error changed to any error, without a reason in the PR.
- A test skipped or disabled without a linked issue or stated reason.
