# API compatibility

Gitar already treats a broken public API contract as critical, traces callers of changed APIs and, with cross-repository analysis, checks consumers in other repositories. This file only records which contracts are public.

## Scope

API contracts published by this repository: `[[API_CONTRACT_PATHS]]` (for example OpenAPI files, protobuf definitions, GraphQL schemas or public handlers).

## Repository facts

- Public, externally consumed contracts: `[[PUBLIC_APIS]]`. Any removed field, changed type, changed status code or changed error code here is a breaking change.
- Internal or beta contracts that may change without notice: `[[INTERNAL_OR_BETA_APIS]]`.
- Our deprecation policy: `[[DEPRECATION_POLICY]]`.
