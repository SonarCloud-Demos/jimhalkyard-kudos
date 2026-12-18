---
name: migration-check
description: When a developer asks, produce a step-by-step safety plan for a database migration, including locks, backfills and rollout order
---

# Migration check

`review/data-migrations.md` already flags unsafe migrations during review. Use this skill when a developer asks how to ship a migration safely.

Read code only. Do not modify files.

1. List each DDL statement with its table, and whether the table is considered large.
<!-- No tables are currently large enough to require special handling — this is a small internal app with SQLite. -->
2. For each lock-heavy statement, give the online alternative the database supports (for example `CREATE INDEX CONCURRENTLY` in Postgres or `ALGORITHM=INPLACE` in MySQL) and whether a lock timeout is set.
3. For each new NOT NULL, foreign key, unique or check constraint, give the backfill or validation query to run first.
4. For each rename or removal, give the rollout order that keeps old and new code working: additive migration, deploy, backfill, then cleanup migration.
5. State the rollback step for each statement, or that none exists.

Report the plan as numbered steps the developer can follow, and mark the migration safe as written when no step is needed.
