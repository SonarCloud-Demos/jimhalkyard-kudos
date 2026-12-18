# Data migrations

Gitar flags a migration that contradicts this repository's documented procedure. This file states the procedure, since Gitar will not apply these rules unprompted.

## Scope

Schema migrations, DDL statements, index changes and data backfills under `src/db/schema.sql, scripts/`.

<!-- Note: this project uses raw CREATE TABLE IF NOT EXISTS statements in schema.sql rather than a versioned migration framework. -->

## Flag

- Dropping a table, column or index, or deleting data, without a rollback step in the migration or the PR description.
- Adding a NOT NULL column without a default, changing a column type, or rebuilding a large table without batching or an online schema change.
<!-- No tables are currently large enough to require online DDL — this is a small internal app with SQLite. -->
- Adding a NOT NULL, foreign key or unique constraint without first backfilling or verifying existing rows.
- A rename or removal that old application code still running during a rolling deploy would break.

Additive changes, such as nullable columns, new tables and indexes created concurrently or online, are safe.

This guidance pairs with the `migration-check` skill.
