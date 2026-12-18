---
name: trace-contract
description: When a developer asks, list the producer, consumers and tests of a changed API field, payload or schema as one report
---

# Trace contract

Gitar's review already traces callers of a changed contract and, with cross-repository analysis, consumers in other repositories. Use this skill when a developer asks for the full map as one report, for example before a deprecation.

Read code only. Do not modify files.

1. Name the changed contract element and the change: removed, renamed, type change or meaning change.
2. Find where it is produced, including the serialisation code or schema definition.
3. Find every consumer in this repository, and in the repositories listed in `.gitar/cross-repo.md` when cross-repository analysis is available.
4. Find the tests that assert on the element.

Report the producer, each consumer and each test as `file:line`, then say which consumers would break and whether any test would catch it.
