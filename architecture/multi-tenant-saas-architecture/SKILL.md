---
name: multi-tenant-saas-architecture
description: "Multi-tenant SaaS architecture covering tenant isolation (row-level & schema-level), RBAC/ABAC authorization, usage metering, rate quotas, and audit logs. Use when working with multi-tenant, saas, tenant isolation, rbac."
category: architecture
version: 1.0.0
tags: [multi-tenant, saas, rbac, isolation, metering]
frameworks: [postgresql, nodejs, typescript]
tools: [list_files, read_file, search_files, write_file, edit_file, run_tests, glob_files, query_code_index, lsp_navigate, todo_manage, ask_user, spawn_subagent, update_requirement_checklist]
permissions: [READ, WRITE, DATABASE, EXECUTE]
triggers: ["multi-tenant", "saas", "tenant isolation", "rbac", "workspace permissions", "quota", "audit log"]
dependencies: []
conflicts: []
execution_mode: sequential
verification: ["Tenant ID always resolved from verified server session.", "Every DB query, cache key, and storage path is tenant-scoped.", "Cross-tenant negative tests pass."]
examples: ["Add organization RBAC and tenant-scoped repository queries", "Audit existing endpoints for IDOR cross-tenant access leaks"]
provenance_origin: carmen-builtin
source_repos: ["agentskills/agentskills"]
license: MIT
researched_at: 2026-11-28
---

## Purpose
Guarantee airtight cross-tenant isolation, enforceable role-based permissions, accurate usage metering, and tamper-evident audit logging in SaaS platforms.

## When to use
Use when designing team/organization workspaces, tenant-scoped queries, RBAC permissions, or SaaS usage limits.

## Required context
Inspect user/org/project schema, auth middleware, repository queries, and quota/billing modules.

## Workflow
1. Derive `tenantId`/`userId` strictly from the authenticated server session — never from unverified query or body parameters.
2. Enforce tenant scoping on EVERY query (`WHERE id = ? AND user_id = ?` or PostgreSQL Row-Level Security / dedicated tenant schema).
3. Model explicit role capabilities (`owner`, `admin`, `member`, `viewer`) in a single centralized policy module.
4. Meter quota usage atomically server-side before executing costly operations.
5. Write negative cross-tenant isolation tests proving User B receives 403/404 when targeting User A resources.

## Tool mapping
- `list_files`: Locate tenant middleware, RBAC guards, quota meters, and database query repositories.
- `read_file`: Audit tenant/user scoping predicates (`WHERE user_id = ?`) and role enforcement checks.
- `search_files`: Find unscoped queries, shared caches, or file paths lacking tenant ownership checks.
- `write_file`: Add cross-tenant isolation tests and usage-metering/audit-log helpers.
- `edit_file`: Enforce ownership filters, RBAC checks, and per-tenant quota guards at every boundary.
- `run_tests`: Run multi-tenant isolation and authorization regression tests.

- `glob_files`: Map module directories and file counts quickly across large repositories.
- `query_code_index`: Inspect symbol graph, imports, and cross-module dependencies.
- `lsp_navigate`: Follow definitions and references across package boundaries.
- `todo_manage`: Sequence architectural tasks with clear dependencies before editing.
- `ask_user`: Clarify ambiguous trade-offs (persistence, scaling, auth) before committing to a design.
- `spawn_subagent`: Run parallel explorer/reviewer subagents for multi-module assessments.
- `update_requirement_checklist`: Record architectural constraints and verify each has evidence.

## Best Practices
- Return `404 Not Found` rather than `403 Forbidden` when probing private resource IDs to avoid leaking resource existence.
- Include `tenantId` in cache keys, storage prefixes, and background job payloads.
- Record immutable audit logs for security-sensitive actions (key rotation, role changes, deletions).

## Anti-Patterns
- Querying by `id` alone and checking ownership only in some controllers.
- Sharing unprefixed Redis cache keys across tenants.
- Relying solely on frontend UI hiding to enforce role restrictions.

## Security Considerations
Zero cross-tenant data leakage is a hard invariant: validate ownership on read, update, delete, export, and streaming endpoints alike.

## Performance Considerations
Place composite indexes with `(tenant_id, created_at)` or `(user_id, id)` first so every tenant-scoped query uses an index scan.

## Testing Strategy
Write automated IDOR tests verifying Tenant B cannot read, mutate, or delete Tenant A entities.

## Verification
- Tenant ID always resolved from verified server session.
- Every DB query, cache key, and storage path is tenant-scoped.
- Cross-tenant negative tests pass.

- Run concrete verification: `npm run typecheck && npm run lint && npm run build`.

## Checklist
- [ ] Tenant ID always resolved from verified server session.
- [ ] Every DB query, cache key, and storage path is tenant-scoped.
- [ ] Cross-tenant negative tests pass.

## Failure handling
- If a boundary refactor triggers circular imports or cross-module type failures, inspect the dependency graph with `query_code_index` / `lsp_navigate` and roll back speculative splits before re-scoping.

## Safety constraints
- Preserve explicit tenant/auth boundaries across module seams, keep secrets out of shared configs/docs, and ask before introducing breaking public contract changes.

## Examples
- Add organization RBAC and tenant-scoped repository queries
- Audit existing endpoints for IDOR cross-tenant access leaks

```sql
CREATE INDEX IF NOT EXISTS idx_projects_tenant_updated
  ON projects (tenant_id, updated_at DESC);
-- Every query scopes strictly by authenticated tenant_id
SELECT id, name FROM projects WHERE id = $1 AND tenant_id = $2;
```

## When NOT to use
- Do not use for single-user static tools or standalone CLI binaries (use `/cli-library-engineering`).
- Do not use strictly for password/JWT token hardening (use `/oauth2-oidc-jwt-session-security`).
