---
name: redis-caching-rate-limiting
description: "Redis architecture for cache-aside patterns, sliding-window rate limiting, atomic Lua/pipeline operations, session stores, and graceful fallback. Use when working with redis, cache invalidation, rate limiter, sliding window."
category: database
version: 1.0.0
tags: [redis, caching, rate-limiting, ttl, distributed]
frameworks: [redis, nodejs]
tools: [list_files, read_file, search_files, write_file, edit_file, run_tests, query_database, check_migrations, apply_patch, glob_files, update_requirement_checklist]
permissions: [READ, WRITE, EXECUTE]
triggers: ["redis", "cache invalidation", "rate limiter", "sliding window", "ttl", "pubsub"]
dependencies: []
conflicts: []
execution_mode: parallel-safe
verification: ["All keys are namespaced and carry explicit TTLs.", "Zero usage of blocking KEYS * commands.", "Graceful shutdown and outage behavior verified."]
examples: ["Implement atomic Redis sliding-window API rate limiter", "Add cache-aside invalidation with TTL jitter"]
provenance_origin: carmen-builtin
source_repos: ["agentskills/agentskills"]
license: MIT
researched_at: 2026-11-28
compatibility: "Requires PostgreSQL (or project SQLite/MongoDB test instance) for live query and migration verification."
---

## Purpose
Use Redis safely for low-latency caching, distributed rate limiting, and quota counters with deterministic key namespaces, TTLs, and fallback resilience.

## When to use
Use when implementing caching layers, shared rate limiters, distributed quotas, or diagnosing Redis memory/connection issues.

## Required context
Inspect existing Redis client wrapper, key naming conventions, rate limiter, and fallback behavior.

## Workflow
1. Prefix every key with clear namespace + version + tenant scope (e.g. `carmen:v1:ratelimit:{ip}:{route}`).
2. Always assign an explicit TTL (`EX` / `PX`) to prevent unbounded memory growth.
3. Use atomic operations (`INCR` + `EXPIRE` via transaction/Lua script) for rate limits and quota reservations.
4. Implement fail-open or local-memory fallback behavior explicitly depending on security criticality when Redis is temporarily unreachable.
5. Close Redis connections cleanly during server shutdown.

## Tool mapping
- `list_files`: Locate Redis config helpers, rate-limiter middleware, and session/cache stores.
- `read_file`: Audit key namespaces, TTL expirations, fail-open/fail-closed behavior, and TLS settings.
- `search_files`: Find unbounded in-memory rate-limit maps or unprefixed cache keys.
- `write_file`: Add rate-limiter unit tests and Redis fallback/health-check helpers.
- `edit_file`: Enforce deterministic key prefixes, bounded TTLs, and graceful fallback when Redis is absent.
- `run_tests`: Run rate-limiter, quota, and Redis configuration parsing tests.

- `query_database`: Execute safe read/schema inspection queries against the project database.
- `check_migrations`: Inspect migration ordering, idempotency, and pending schema changes.
- `apply_patch`: Update schema and migration files with minimal reversible diffs.
- `glob_files`: Locate SQL migrations, ORM schemas, and seed files.
- `update_requirement_checklist`: Confirm every constraint, index, and rollback requirement has evidence.

## Best Practices
- Add ±10% TTL jitter to prevent synchronized cache expiration storms.
- Use `SCAN` instead of `KEYS *` when iterating keys in production.
- Use `rediss://` TLS and auth passwords for remote Redis deployments.

## Anti-Patterns
- Calling `KEYS *` on production Redis (blocks the single-threaded event loop).
- Creating keys without expiration for ephemeral session/cache data.
- Storing raw plaintext secrets or unhashed session tokens in Redis.

## Security Considerations
Hash tokens before using them as Redis keys, enable ACL/password auth, and avoid exposing Redis on public network interfaces.

## Performance Considerations
Pipeline multi-key lookups (`MGET` / pipeline) to eliminate network round-trips.

## Testing Strategy
Test both Redis-connected paths and graceful degradation when Redis is unavailable.

## Verification
- All keys are namespaced and carry explicit TTLs.
- Zero usage of blocking `KEYS *` commands.
- Graceful shutdown and outage behavior verified.

- Run concrete verification: `npm run test:postgres`.

## Checklist
- [ ] All keys are namespaced and carry explicit TTLs.
- [ ] Zero usage of blocking `KEYS *` commands.
- [ ] Graceful shutdown and outage behavior verified.

## Failure handling
- On migration or constraint errors, capture the exact SQLSTATE code, lock wait, or plan node via `query_database`; roll back failed transactions cleanly and fix migrations additively.

## Safety constraints
- Never run destructive `DROP`/`TRUNCATE` against populated tables without explicit backup/approval, enforce tenant schema/RLS isolation, and block SQL injection with parameterized queries only.

## Examples
- Implement atomic Redis sliding-window API rate limiter
- Add cache-aside invalidation with TTL jitter

```ts
const key = `app:v1:rl:${scope}:${bucket}`;
const count = await redis.incr(key);
if (count === 1) await redis.expire(key, windowSeconds);
const allowed = count <= maxRequests;
```

## When NOT to use
- Do not use for durable relational persistence or financial ledgers (use `/postgresql-production-engineering`).
- Do not use for frontend browser caching/service workers (use `/mobile-pwa-responsive-engineering`).
