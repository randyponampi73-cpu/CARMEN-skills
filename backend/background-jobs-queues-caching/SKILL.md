---
name: background-jobs-queues-caching
description: "Asynchronous job queues, idempotent workers, retry/backoff policies, dead-letter queues, cron scheduling, and cache invalidation patterns. Use when working with queue, background job, worker, cron."
category: backend
version: 1.0.0
tags: [queues, workers, cron, caching, idempotency, async]
frameworks: [nodejs, redis, typescript]
tools: [list_files, read_file, search_files, write_file, edit_file, run_tests, install_dependencies, apply_patch, background_process, lsp_diagnostics, run_lint, inspect_runtime]
permissions: [READ, WRITE, EXECUTE]
triggers: ["queue", "background job", "worker", "cron", "dead letter", "retry", "caching"]
dependencies: []
conflicts: []
execution_mode: sequential
verification: ["Jobs are idempotent under duplicate delivery.", "Exponential backoff with jitter and max-attempts cap configured.", "Workers drain cleanly on shutdown."]
examples: ["Implement idempotent webhook delivery queue with DLQ", "Add single-flight cache protection against thundering herd"]
provenance_origin: carmen-builtin
source_repos: ["agentskills/agentskills"]
license: MIT
researched_at: 2026-11-28
compatibility: "Requires the target language runtime toolchain in the sandbox or local Docker container."
---

## Purpose
Offload slow or flaky tasks into reliable, idempotent background jobs with bounded concurrency, exponential backoff, and observable failure recovery.

## When to use
Use when designing email/webhook delivery, report exports, scheduled cleanups, or distributed caching layers.

## Required context
Inspect existing server runtime, Redis/DB availability, job tables or queue libraries, and shutdown hooks.

## Workflow
1. Design every job payload with a deterministic `idempotencyKey` so duplicate deliveries produce the exact same state.
2. Separate transient errors (retry with exponential backoff + jitter) from permanent validation errors (fail fast to dead-letter queue).
3. Enforce per-job timeouts, concurrency caps, and graceful worker drain on `SIGTERM`.
4. Keep scheduled/cron jobs single-leader or lock-guarded so multiple instances do not double-run.
5. Test retry, idempotency, and dead-letter transitions deterministically.

## Tool mapping
- `list_files`: Locate worker scripts, job schedulers, async semaphores, and cache layers.
- `read_file`: Inspect concurrency caps, retry/backoff policies, TTLs, and graceful shutdown hooks.
- `search_files`: Find long-running synchronous work inside HTTP handlers or unbounded in-memory maps.
- `write_file`: Implement bounded FIFO queues, idempotent job runners, or concurrency regression tests.
- `edit_file`: Add retry jitter, dead-letter tracking, and cache invalidation on writes.
- `run_tests`: Run concurrency and reliability tests to verify queue backpressure and recovery.

- `install_dependencies`: Install required runtime packages following project permission policy.
- `apply_patch`: Edit handlers, services, and workers with compact unified patches.
- `background_process`: Start and manage backend servers or workers for live verification.
- `lsp_diagnostics`: Catch type/import errors immediately after editing service modules.
- `run_lint`: Run project linter across modified backend files.
- `inspect_runtime`: Verify sandbox runtime toolchain, ports, and available services.

## Best Practices
- Store minimal IDs in queue payloads and load fresh entity state inside the worker.
- Emit structured job lifecycle metrics (queued, started, retried, failed, durationMs).
- Use TTL jitter on caches to avoid thundering-herd stampedes.

## Anti-Patterns
- Storing sensitive credentials or huge binary blobs directly inside queue job JSON.
- Retrying non-idempotent payment/email side effects without deduplication keys.
- Running unbounded `setInterval` tasks without overlapping-execution guards.

## Security Considerations
Never trust unvalidated job payloads; re-verify tenant scope and scrub secrets from failed job error logs.

## Performance Considerations
Batch high-frequency notifications and tune worker concurrency relative to downstream DB pool limits.

## Testing Strategy
Simulate duplicate job execution and transient failure followed by retry success in unit/integration tests.

## Verification
- Jobs are idempotent under duplicate delivery.
- Exponential backoff with jitter and max-attempts cap configured.
- Workers drain cleanly on shutdown.

- Run concrete verification: `go test -race ./...` / `cargo test` / `pytest` / `npm test`.

## Checklist
- [ ] Jobs are idempotent under duplicate delivery.
- [ ] Exponential backoff with jitter and max-attempts cap configured.
- [ ] Workers drain cleanly on shutdown.

## Failure handling
- Inspect exact compiler/runtime stderr, exit code, port conflicts, and DB connection errors before patching; stop orphan background processes before re-running smoke tests.

## Safety constraints
- Bind preview servers to loopback unless explicitly required, parameterize every SQL/DB query, enforce request timeouts and payload caps, and run untrusted code strictly inside the sandbox.

## Examples
- Implement idempotent webhook delivery queue with DLQ
- Add single-flight cache protection against thundering herd

```ts
export async function runWithBackoff<T>(fn: () => Promise<T>, maxAttempts = 3): Promise<T> {
  let lastErr: unknown;
  for (let attempt = 1; attempt <= maxAttempts; attempt += 1) {
    try { return await fn(); } catch (err) {
      lastErr = err;
      if (attempt < maxAttempts) {
        const delay = Math.round((2 ** attempt) * 150 + Math.random() * 100);
        await new Promise((r) => setTimeout(r, delay));
      }
    }
  }
  throw lastErr;
}
```

## When NOT to use
- Do not use for synchronous HTTP CRUD routes without async workers (use `/nodejs-express-fastify-architecture`).
- Do not use solely for Redis cache eviction policies (use `/redis-caching-rate-limiting`).
