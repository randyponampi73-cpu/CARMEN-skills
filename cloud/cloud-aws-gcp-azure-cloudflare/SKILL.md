---
name: cloud-aws-gcp-azure-cloudflare
description: "Multi-cloud deployment architecture across AWS (ECS/Lambda), GCP (Cloud Run/Cloud SQL), Azure (Container Apps), and Cloudflare (Workers/Pages) with IAM least privilege. Use when working with aws, gcp, google cloud, azure."
category: cloud
version: 1.0.0
tags: [aws, gcp, azure, cloudflare, cloud-run, iam]
frameworks: [docker, cloudflare, gcp, aws]
tools: [list_files, read_file, search_files, write_file, edit_file, web_search, web_fetch, glob_files, run_lint]
permissions: [READ, WRITE, DEPLOY]
triggers: [aws, gcp, google cloud, azure, cloudflare, iam policy, cloud architecture]
dependencies: []
conflicts: []
execution_mode: parallel-safe
verification: ["App container is stateless and honors PORT env var.", "Secrets injected via managed secret store, never baked into images.", "IAM roles follow least privilege with zero wildcard admin grants."]
examples: ["Prepare stateless Cloud Run + Cloud SQL deployment configuration", "Replace static AWS keys in CI with GitHub OIDC role assumption"]
provenance_origin: carmen-builtin
source_repos: ["agentskills/agentskills"]
license: MIT
researched_at: 2026-11-28
---

## Purpose
Architect resilient, cost-controlled cloud deployments across AWS, GCP, Azure, and Cloudflare using managed secrets, least-privilege IAM, and stateless container design.

## When to use
Use when designing cloud infrastructure, Cloud Run/ECS configs, IAM policies, or multi-region architecture.

## Required context
Inspect `Dockerfile`, `server.ts`, database config (`DATABASE_URL`), `.env.example`, and deployment adapters.

## Workflow
1. Keep application containers stateless: persist data in managed PostgreSQL/object storage and sessions/quotas in shared DB/Redis.
2. Use Secret Manager / Parameter Store / Cloudflare Secrets instead of committing or baking secrets into container layers.
3. Scope IAM roles strictly to required resources and actions (never wildcard `*:*`).
4. Configure autoscaling min/max instances, concurrency limits, request timeouts, and budget alerts.
5. Document exact environment variables and health checks required for smooth cloud promotion.

## Tool mapping
- `list_files`: Inventory containerfiles, deployment configs, environment templates, and IaC manifests.
- `read_file`: Audit stateless assumptions, secret-injection config, health probes, and proxy trust settings.
- `search_files`: Find hardcoded hostnames, local-disk state assumptions, or plaintext credential defaults.
- `write_file`: Author least-privilege cloud deployment manifests, `.env.example` docs, or runbooks.
- `edit_file`: Align container startup, externalized storage config, and cloud health/readiness endpoints.

- `web_search`: Verify latest official cloud CLI flags and IAM syntax before generating manifests.
- `web_fetch`: Inspect official provider documentation URLs for breaking changes.
- `glob_files`: Discover Terraform, Wrangler, Dockerfile, and cloud config files.
- `run_lint`: Lint scripts and config validation helpers.

## Best Practices
- Use Workload Identity / OIDC federation in CI/CD instead of static long-lived cloud JSON keys.
- Separate dev, staging, and production cloud projects/accounts cleanly.
- Bind server to `0.0.0.0` and honor `process.env.PORT`.

## Anti-Patterns
- Storing persistent SQLite files inside ephemeral container filesystems on Cloud Run/ECS.
- Assigning Owner/AdministratorAccess IAM policies to application runtime roles.
- Hardcoding region-specific endpoints or internal VPC IPs in source code.

## Security Considerations
Require TLS for all database and cache connections, restrict public DB ingress, and audit IAM policies before deployment.

## Performance Considerations
Co-locate compute and database in the same cloud region to keep query RTT under 2ms.

## Testing Strategy
Verify container builds cleanly and boots with `PORT` and production env variables.

## Verification
- App container is stateless and honors `PORT` env var.
- Secrets injected via managed secret store, never baked into images.
- IAM roles follow least privilege with zero wildcard admin grants.

## Checklist
- [ ] App container is stateless and honors `PORT` env var.
- [ ] Secrets injected via managed secret store, never baked into images.
- [ ] IAM roles follow least privilege with zero wildcard admin grants.

## Failure handling
- Check exact IaC/CLI dry-run errors and IAM permission messages before applying changes; never retry destructive cloud commands blindly.

## Safety constraints
- Enforce least-privilege IAM roles, encrypt secrets in managed stores (never commit keys), verify TLS certificates strictly, and require explicit confirmation before production mutations.

## Examples
- Prepare stateless Cloud Run + Cloud SQL deployment configuration
- Replace static AWS keys in CI with GitHub OIDC role assumption

```yaml
# Cloud Run service essentials: stateless container, Secret Manager refs, concurrency cap
env:
  - name: NODE_ENV
    value: production
  - name: DATABASE_URL
    valueFrom:
      secretKeyRef: { name: carmen-db-url, key: latest }
```

## When NOT to use
- Do not use for local-only Docker Compose setups (use `/docker-management`).
- Do not use solely for Vercel/Netlify static SPA rewrites (use `/vercel-netlify-cloudflare-pages-release`).
