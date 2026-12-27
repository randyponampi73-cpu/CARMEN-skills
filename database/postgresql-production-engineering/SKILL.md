---
name: postgresql-production-engineering
description: "Production PostgreSQL schema design, B-tree/GIN/partial indexing, EXPLAIN ANALYZE optimization, transactions, RLS, and zero-downtime migrations. Use when working with postgresql tuning, postgres production, explain analyze, gin index."
category: database
version: 1.0.0
tags: [postgresql, postgres, sql, indexing, migrations]
frameworks: [postgresql, sql]
tools: [list_files, read_file, search_files, write_file, edit_file, run_tests, query_database, check_migrations, apply_patch, glob_files, update_requirement_checklist]
permissions: [READ, WRITE, DATABASE, EXECUTE]
triggers: [postgresql tuning, postgres production, explain analyze, gin index, rls, zero-downtime migration, pgvector setup]
dependencies: []
conflicts: []
execution_mode: sequential
verification: ["All queries strictly parameterized with $1..$N.", "Timestamps use TIMESTAMPTZ and money uses exact numeric/integer types.", "Migrations are additive, idempotent, and rollback-safe."]
examples: ["Optimize slow PostgreSQL activity feed query with composite partial index", "Write safe additive PostgreSQL migration with rollback SQL"]
provenance_origin: carmen-builtin
source_repos: ["agentskills/agentskills"]
license: MIT
researched_at: 2026-11-28
compatibility: "Requires PostgreSQL (or project SQLite/MongoDB test instance) for live query and migration verification."
---

## Purpose
Design fast, reliable PostgreSQL schemas and safe zero-downtime migrations backed by query plans, proper constraints, and MVCC awareness.

## When to use
Use when designing PostgreSQL tables, diagnosing slow queries, writing migrations, or configuring connection pooling and RLS.

## Required context
Inspect SQL migrations, schema files, repository queries, and DB connection configuration.

## Workflow
1. Use appropriate PostgreSQL types (`TIMESTAMPTZ`, `NUMERIC` for currency, `TEXT`, `JSONB`, `UUID`/`TEXT` IDs).
2. Enforce data integrity at the database level with `NOT NULL`, `UNIQUE`, `CHECK`, and `FOREIGN KEY` constraints.
3. Use expand-and-contract migrations for production safety (add nullable column -> backfill -> add constraint `NOT VALID` -> `VALIDATE CONSTRAINT`).
4. Analyze hot queries with `EXPLAIN (ANALYZE, BUFFERS)` and add composite, partial, or GIN indexes matching actual `WHERE`/`ORDER BY` predicates.
5. Use parameterized queries (`$1, $2`) exclusively and wrap multi-step writes in explicit transactions.

## Tool mapping
- `list_files`: Inventory `postgres-schema.sql`, migration files, dialect helpers, and query repositories.
- `read_file`: Audit constraints, `ON DELETE` cascades, index coverage, and transactional migration safety.
- `search_files`: Find SQLite-only syntax, missing indexes on foreign keys, or unparameterized SQL.
- `write_file`: Author additive PostgreSQL migrations and parity/migration unit tests.
- `edit_file`: Align SQLite/Postgres schema parity, add missing indexes, and harden parameterized queries.
- `run_tests`: Run PostgreSQL schema, migration rollback, and dialect parity tests.

- `query_database`: Execute safe read/schema inspection queries against the project database.
- `check_migrations`: Inspect migration ordering, idempotency, and pending schema changes.
- `apply_patch`: Update schema and migration files with minimal reversible diffs.
- `glob_files`: Locate SQL migrations, ORM schemas, and seed files.
- `update_requirement_checklist`: Confirm every constraint, index, and rollback requirement has evidence.

## Best Practices
- Use `CREATE INDEX CONCURRENTLY` in live production environments to avoid blocking writes.
- Set `statement_timeout` and `lock_timeout` on migration sessions to avoid cascading lock queues.
- Index foreign key columns that are frequently joined or cascaded on delete.

## Anti-Patterns
- Using `FLOAT`/`DOUBLE PRECISION` for financial amounts instead of `NUMERIC` or integer minor units.
- Running `ALTER TABLE ... ADD COLUMN ... DEFAULT ...` or column renames destructively without backward compatibility.
- String-interpolating SQL identifiers or filter values.

## Security Considerations
Always bind parameters (`$1`), isolate tenant schemas or enforce Row-Level Security, and follow least-privilege DB roles.

## Performance Considerations
Prefer keyset/cursor pagination (`WHERE (created_at, id) < ($1, $2)`) over deep `OFFSET` scans on large tables.

## Testing Strategy
Test migration up/down idempotency and verify query plans on realistic row counts.

## Verification
- All queries strictly parameterized with `$1..$N`.
- Timestamps use `TIMESTAMPTZ` and money uses exact numeric/integer types.
- Migrations are additive, idempotent, and rollback-safe.

- Run concrete verification: `npm run test:postgres`.

## Checklist
- [ ] All queries strictly parameterized with `$1..$N`.
- [ ] Timestamps use `TIMESTAMPTZ` and money uses exact numeric/integer types.
- [ ] Migrations are additive, idempotent, and rollback-safe.

## Failure handling
- On migration or constraint errors, capture the exact SQLSTATE code, lock wait, or plan node via `query_database`; roll back failed transactions cleanly and fix migrations additively.

## Safety constraints
- Never run destructive `DROP`/`TRUNCATE` against populated tables without explicit backup/approval, enforce tenant schema/RLS isolation, and block SQL injection with parameterized queries only.

## Examples
- Optimize slow PostgreSQL activity feed query with composite partial index
- Write safe additive PostgreSQL migration with rollback SQL

```sql
CREATE INDEX IF NOT EXISTS idx_orders_org_status_created
  ON orders (org_id, status, created_at DESC)
  WHERE archived_at IS NULL;
```

## When NOT to use
- Do not use for NoSQL document modeling (use `/mongodb-nosql-modeling`).
- Do not use for simple initial ER modeling before choosing PostgreSQL-specific features (use `/database-design`).
