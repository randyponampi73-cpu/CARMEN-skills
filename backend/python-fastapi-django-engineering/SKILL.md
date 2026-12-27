---
name: python-fastapi-django-engineering
description: "Production Python backend engineering with FastAPI (async, Pydantic v2, SQLAlchemy) and Django (ORM, DRF, migrations, security middleware). Use when working with python, fastapi, django, pydantic."
category: backend
version: 1.0.0
tags: [python, fastapi, django, pydantic, sqlalchemy]
frameworks: [python, fastapi, django]
tools: [list_files, read_file, search_files, write_file, edit_file, run_command, run_tests, install_dependencies, apply_patch, background_process, lsp_diagnostics, run_lint, inspect_runtime]
permissions: [READ, WRITE, EXECUTE]
triggers: ["python", "fastapi", "django", "pydantic", "sqlalchemy", "pytest", "uvicorn"]
dependencies: []
conflicts: []
execution_mode: sequential
verification: ["Response schemas explicitly whitelist exposed fields.", "No blocking network/DB calls inside async def handlers.", "Migrations and pytest suite pass cleanly."]
examples: ["Create async FastAPI CRUD router with Pydantic v2 validation", "Fix Django ORM N+1 query with prefetch_related"]
provenance_origin: carmen-builtin
source_repos: ["agentskills/agentskills"]
license: MIT
researched_at: 2026-11-28
compatibility: "Requires the target language runtime toolchain in the sandbox or local Docker container."
---

## Purpose
Build strongly typed, async-safe Python web services using FastAPI or Django with clean dependency injection, safe ORM queries, and reproducible migrations.

## When to use
Use when implementing Python backend APIs, Pydantic schemas, SQLAlchemy/Django models, or pytest test suites.

## Required context
Read `pyproject.toml` or `requirements.txt`, app factory, settings module, and existing migrations.

## Workflow
1. Define explicit Pydantic v2 request/response models (or DRF serializers) separating input DTOs from database models.
2. Keep async FastAPI endpoints non-blocking: use async DB drivers (`asyncpg`/`aiosqlite`) or offload blocking I/O to threadpool (`def` routes).
3. Prevent N+1 queries with `selectinload`/`joinedload` (SQLAlchemy) or `select_related`/`prefetch_related` (Django).
4. Manage schema changes strictly through Alembic or Django migrations with reversible downgrades.
5. Run `pytest`, `ruff` / `mypy` where configured to verify typing and runtime behavior.

## Tool mapping
- `list_files`: Map FastAPI routers/Django apps, Pydantic/ORM models, and Alembic/Django migrations.
- `read_file`: Audit async vs sync endpoint definitions, ORM query patterns (N+1), and dependency overrides.
- `search_files`: Locate raw SQL queries, blocking calls inside `async def`, or unvalidated request bodies.
- `write_file`: Add typed Pydantic schemas, service modules, or pytest API test suites.
- `edit_file`: Fix ORM prefetching, dependency injection scopes, and migration scripts.
- `run_command`: Run Python type checks (`mypy`/`ruff`) or migration validation inside the sandbox.
- `run_tests`: Execute `pytest` or Django test suites to verify endpoint and ORM behavior.

- `install_dependencies`: Install required runtime packages following project permission policy.
- `apply_patch`: Edit handlers, services, and workers with compact unified patches.
- `background_process`: Start and manage backend servers or workers for live verification.
- `lsp_diagnostics`: Catch type/import errors immediately after editing service modules.
- `run_lint`: Run project linter across modified backend files.
- `inspect_runtime`: Verify sandbox runtime toolchain, ports, and available services.

## Best Practices
- Use dependency injection (`Depends`) for DB sessions, auth principals, and config objects.
- Pin dependency ranges cleanly in `pyproject.toml` / lockfiles.
- Configure `pydantic-settings` to fail fast on missing critical environment variables.

## Anti-Patterns
- Calling synchronous `requests.get()` or blocking DB drivers inside `async def` FastAPI routes.
- Returning raw ORM instances without response models (risks leaking password hashes or internal columns).
- Using mutable default arguments (`def fn(items=[]):`) in Python functions.

## Security Considerations
Never use `eval`, `exec`, `pickle.loads`, or `yaml.load` (use `yaml.safe_load`) on untrusted input; use ORM parameterization and constant-time digest comparison (`hmac.compare_digest`).

## Performance Considerations
Configure connection pool sizes (`pool_size`, `max_overflow`, `pool_pre_ping=True`) and use bulk inserts for batch operations.

## Testing Strategy
Use `pytest` with transactional rollback fixtures and FastAPI `TestClient` / `httpx.AsyncClient`.

## Verification
- Response schemas explicitly whitelist exposed fields.
- No blocking network/DB calls inside `async def` handlers.
- Migrations and `pytest` suite pass cleanly.

## Checklist
- [ ] Response schemas explicitly whitelist exposed fields.
- [ ] No blocking network/DB calls inside `async def` handlers.
- [ ] Migrations and `pytest` suite pass cleanly.

## Failure handling
- Inspect exact compiler/runtime stderr, exit code, port conflicts, and DB connection errors before patching; stop orphan background processes before re-running smoke tests.

## Safety constraints
- Bind preview servers to loopback unless explicitly required, parameterize every SQL/DB query, enforce request timeouts and payload caps, and run untrusted code strictly inside the sandbox.

## Examples
- Create async FastAPI CRUD router with Pydantic v2 validation
- Fix Django ORM N+1 query with prefetch_related

```python
from pydantic import BaseModel, Field
from fastapi import APIRouter, Depends, HTTPException

class CreateTaskIn(BaseModel):
    title: str = Field(min_length=1, max_length=120)

@router.post("/tasks", status_code=201)
async def create_task(payload: CreateTaskIn, user=Depends(get_current_user), db=Depends(get_db)):
    return await task_service.create(db, owner_id=user.id, title=payload.title.strip())
```

## When NOT to use
- Do not use for Node/TypeScript, Go, Rust, PHP, or .NET backends.
- Do not use solely for React/CSS styling bugs (use `/frontend-design`).
