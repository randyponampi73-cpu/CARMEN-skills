---
name: kubernetes-iac-observability
description: "Kubernetes manifests (liveness/readiness probes, resource requests/limits, securityContext), Terraform/IaC modularization, and OpenTelemetry structured observability. Use when working with kubernetes, k8s, helm, terraform."
category: devops
version: 1.0.0
tags: [kubernetes, k8s, terraform, iac, observability, opentelemetry]
frameworks: [docker, kubernetes, terraform]
tools: [list_files, read_file, search_files, write_file, edit_file, validate_project, inspect_runtime, background_process, glob_files, git_action, check_migrations]
permissions: [READ, WRITE, DEPLOY]
triggers: ["kubernetes", "k8s", "helm", "terraform", "iac", "opentelemetry", "observability", "prometheus"]
dependencies: []
conflicts: []
execution_mode: sequential
verification: ["Liveness and readiness probes configured accurately.", "Non-root securityContext and resource limits declared.", "No hardcoded secrets in manifests or IaC modules."]
examples: ["Create hardened Kubernetes Deployment and HPA for Node.js app", "Add OpenTelemetry structured JSON request logging"]
provenance_origin: carmen-builtin
source_repos: ["agentskills/agentskills"]
license: MIT
researched_at: 2026-11-28
compatibility: "Requires Docker/Compose or reverse-proxy CLI when executing live container/proxy checks."
---

## Purpose
Author production-grade Kubernetes manifests, IaC modules, and structured observability pipelines with strict security defaults and zero-downtime rollout health checks.

## When to use
Use when configuring Kubernetes deployments, Terraform infrastructure, health probes, or structured logging/metrics/tracing.

## Required context
Inspect `Dockerfile`, `docker-compose.yml`, existing manifests, `/api/health` endpoints, and environment variables.

## Workflow
1. Configure distinct `/api/health` (liveness) and readiness probes (DB connectivity check) with realistic `initialDelaySeconds` and `timeoutSeconds`.
2. Declare CPU/memory `requests` and `limits`, `PodDisruptionBudget`, and non-root `securityContext` (`runAsNonRoot: true`, `allowPrivilegeEscalation: false`, `readOnlyRootFilesystem: true`).
3. Parameterize Terraform/IaC modules cleanly with remote state locking and zero hardcoded secrets.
4. Emit structured JSON logs (`timestamp`, `level`, `requestId`, `route`, `durationMs`) and Prometheus/OTel metrics.
5. Validate manifests and lint IaC configs before rollout.

## Tool mapping
- `list_files`: Inventory Kubernetes manifests, Terraform/IaC modules, CI workflows, and health routes.
- `read_file`: Audit security contexts (`runAsNonRoot`), resource limits, probes, and structured logging.
- `search_files`: Find privileged container flags, hardcoded secrets, or unindexed request logs.
- `write_file`: Create hardened deployment manifests, liveness/readiness probes, or observability configs.
- `edit_file`: Enforce non-root security contexts, resource requests/limits, and request-ID logging.
- `validate_project`: Validate manifest structure and project integrity.

- `inspect_runtime`: Inspect active container/sandbox isolation, ports, and installed binaries.
- `background_process`: Start healthcheck/preview processes and verify graceful shutdown.
- `glob_files`: Find Dockerfiles, compose manifests, CI workflows, and reverse-proxy configs.
- `git_action`: Inspect repository state and commit/diff hygiene before release steps.
- `check_migrations`: Verify database migration safety prior to deployment.

## Best Practices
- Pin container image tags/digests instead of mutable `:latest`.
- Use `RollingUpdate` with `maxUnavailable: 0` for stateless web tiers.
- Inject secrets via external secret stores / Kubernetes Secrets mounted read-only, never baked into images.

## Anti-Patterns
- Running containers as `root` (UID 0) without `securityContext` restrictions.
- Omitting memory limits (allows OOM cascades across cluster nodes).
- Committing `.tfstate` files or plaintext credentials into Git.

## Security Considerations
Enforce NetworkPolicies (default-deny ingress/egress), least-privilege ServiceAccounts, and dropped Linux capabilities (`drop: ["ALL"]`).

## Performance Considerations
Right-size HPA targets and graceful `terminationGracePeriodSeconds` matching server drain timeouts.

## Testing Strategy
Validate manifests with dry-run schema checks and test health endpoints locally.

## Verification
- Liveness and readiness probes configured accurately.
- Non-root `securityContext` and resource limits declared.
- No hardcoded secrets in manifests or IaC modules.

## Checklist
- [ ] Liveness and readiness probes configured accurately.
- [ ] Non-root `securityContext` and resource limits declared.
- [ ] No hardcoded secrets in manifests or IaC modules.

## Failure handling
- Read exact container build logs, healthcheck stderr, and proxy config test output (`caddy validate`, `nginx -t`, `docker compose config`) before changing runtime configs.

## Safety constraints
- Run containers as non-root where possible, keep secrets out of Docker layers and git commits, restrict exposed ports, and preserve TLS + trusted-proxy hardening.

## Examples
- Create hardened Kubernetes Deployment and HPA for Node.js app
- Add OpenTelemetry structured JSON request logging

```yaml
securityContext:
  runAsNonRoot: true
  allowPrivilegeEscalation: false
  readOnlyRootFilesystem: true
  capabilities:
    drop: ["ALL"]
readinessProbe:
  httpGet: { path: /api/health, port: 3000 }
  initialDelaySeconds: 5
  periodSeconds: 10
```

## When NOT to use
- Do not use for simple single-host Docker Compose deployments (use `/docker-management`).
- Do not use for frontend unit testing (use `/vitest-jest-unit-integration-testing`).
