---
name: realtime-worker-cron-queue
description: "Build headless Node/TypeScript APIs, background workers, cron schedulers, WebSocket servers, and Redis-backed queues with graceful shutdown. Use when building non-UI backend services, async job pipelines, or realtime socket workers."
category: backend
version: 1.0.0
tags: [worker, cron, websocket, queue, redis, headless-api, nodejs]
frameworks: [nodejs, typescript, express, fastify, redis]
tools: [glob_files, read_file, write_file, edit_file, apply_patch, install_dependencies, background_process, query_database, lsp_diagnostics, run_lint, run_tests, build_project, inspect_runtime]
permissions: [READ, WRITE, EXECUTE, DATABASE]
triggers: ["headless api", "worker process", "cron job", "job queue", "websocket server", "bullmq", "api + worker", "background worker"]
dependencies: [nodejs-express-fastify-architecture]
conflicts: []
execution_mode: sequential
verification: ["Queue retries, dead-letter handling, and idempotency verified by tests.", "Graceful SIGTERM shutdown stops workers and closes sockets cleanly.", "No leaked background processes or unhandled rejections."]
examples: ["Build a Node/TS API + Redis queue worker + scheduled cleanup cron job", "Add authenticated WebSocket broadcast server with heartbeat and reconnect handling"]
provenance_origin: carmen-builtin
license: MIT
compatibility: "Requires Node.js 22+; Redis optional or mocked cleanly in unit tests when Redis is unavailable."
---

## Purpose
Deliver reliable non-UI backend services combining HTTP APIs, asynchronous workers, cron jobs, queues, and WebSockets with explicit idempotency and graceful shutdown.

## When to use
Use when creating headless Node/TypeScript APIs, scheduled cron tasks, queue consumers, worker processes, or realtime WebSocket services.

## When NOT to use
- Do not use for static frontend-only sites (use `/frontend-design`).
- Do not use for Python/Go/Rust/PHP/.NET workers (use their respective runtime skills).

## Required context
- `package.json`, runtime entrypoint scripts, Redis/database configuration, and queue/job payload schemas.

## Workflow
1. Check available services (Redis/Postgres/ports) via `inspect_runtime`.
2. Define typed job payloads, idempotency keys, retry backoff, and dead-letter handling.
3. Implement clean entrypoints separating HTTP API, worker consumer, cron scheduler, and WebSocket hub with shared domain services.
4. Register `SIGINT`/`SIGTERM` handlers that stop accepting new work, drain in-flight jobs, close DB/Redis clients, and exit with code 0.
5. Add automated tests covering retry exhaustion, duplicate job idempotency, WebSocket auth/heartbeat, and graceful shutdown.
6. Run live smoke test via `background_process`, verify logs/health endpoint, then stop the process cleanly.

## Tool mapping
- `inspect_runtime`: Check Node version, ports, and local backing services.
- `install_dependencies`: Add queue/WebSocket/cron packages cleanly.
- `write_file` / `apply_patch`: Scaffold worker/cron/WS modules and minimal updates.
- `background_process`: Start API + worker processes during live smoke testing and stop afterward.
- `query_database`: Verify persisted job/outbox state transitions.
- `lsp_diagnostics` / `run_lint` / `run_tests` / `build_project`: Verify types, lint, behavior, and compiled artifacts.

## Best Practices
- Make every job handler idempotent so at-least-once delivery never double-charges or duplicates rows.
- Enforce bounded concurrency, per-job timeouts, and structured correlation IDs in logs.

## Anti-Patterns
- Keeping unbounded in-memory queues for durable business jobs.
- Skipping authentication on WebSocket upgrade requests.

## Security Considerations
Authenticate WebSocket upgrades and enforce origin allowlists, bound message payload sizes, validate every queued job schema, and scrub secrets from dead-letter logs.

## Performance Considerations
Use backpressure, batching where safe, and ping/pong heartbeats to evict stale sockets promptly.

## Testing Strategy
Unit-test retry/backoff and idempotency logic deterministically, and run an integration test pushing real jobs from API to worker.

## Verification
- Run `npm run typecheck && npm run lint && npm test && npm run build`.
- Confirm worker drains and exits cleanly on `SIGTERM`.

## Checklist
- [ ] Idempotent job processing with retry + dead-letter queue.
- [ ] Authenticated WebSocket upgrade + heartbeat timeout.
- [ ] Graceful shutdown closes HTTP, WS, queue, and DB handles.

## Failure handling
- Inspect worker stderr, Redis/DB connectivity errors, and lingering port bindings; kill orphaned test processes before rerunning.

## Safety constraints
- Never run unvalidated shell commands from job payloads; enforce tenant isolation inside every worker task.

## Examples
- "/realtime-worker-cron-queue Build an Express API with a background email queue worker and nightly cron cleanup"
