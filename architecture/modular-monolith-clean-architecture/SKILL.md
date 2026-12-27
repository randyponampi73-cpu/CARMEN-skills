---
name: modular-monolith-clean-architecture
description: "Modular monolith, Clean Architecture, and Hexagonal (ports & adapters) design for maintainable full-stack TypeScript and multi-language codebases. Use when working with modular monolith, clean architecture, hexagonal, ports and adapters."
category: architecture
version: 1.0.0
tags: [modular-monolith, clean-architecture, hexagonal, architecture]
frameworks: [typescript, nodejs, react]
tools: [list_files, read_file, search_files, write_file, edit_file, validate_project, glob_files, query_code_index, lsp_navigate, todo_manage, ask_user, spawn_subagent, update_requirement_checklist]
permissions: [READ, WRITE]
triggers: ["modular monolith", "clean architecture", "hexagonal", "ports and adapters", "module boundaries", "layering"]
dependencies: []
conflicts: []
execution_mode: parallel-safe
verification: ["No circular dependencies between domain modules.", "Pure business logic decoupled from HTTP and UI frameworks.", "Authorization enforced consistently at service boundaries."]
examples: ["Refactor coupled Express handlers into modular domain services", "Design shared DTO contract between Vite frontend and Express API"]
provenance_origin: carmen-builtin
source_repos: ["obra/superpowers", "agentskills/agentskills"]
license: MIT
researched_at: 2026-11-28
---

## Purpose
Organize complex applications into cohesive vertical domain modules with explicit public contracts, acyclic dependencies, and testable pure domain logic.

## When to use
Use when designing a new full-stack system or refactoring tightly coupled files into clean domain boundaries.

## Required context
Inspect directory layout, module imports, shared types, database layer, and runtime entrypoints.

## Workflow
1. Map core business domains (e.g., Auth, Projects, Billing, Skills) and identify coupling hot spots.
2. Define strict dependency direction: Transport/UI -> Application Services -> Pure Domain Logic; Infrastructure implements Ports.
3. Expose each module through a narrow public interface (`index.ts`) and ban deep cross-module internal imports.
4. Keep pure business rules free of Express/React/SQL imports so they execute instantaneously in unit tests.
5. Document architectural invariants and verify builds/tests remain green after each incremental refactor.

## Tool mapping
- `list_files`: Survey top-level domain folders, shared contracts, and transport/persistence layers.
- `read_file`: Inspect module public entry points and repository boundaries for layering leaks.
- `search_files`: Detect circular imports or direct database calls leaking into HTTP/UI layers.
- `write_file`: Create clean module interfaces, domain services, or repository adapters.
- `edit_file`: Refactor tight cross-module dependencies behind explicit boundary interfaces.
- `validate_project`: Verify project structure, syntax, and configuration remain valid after refactoring.

- `glob_files`: Map module directories and file counts quickly across large repositories.
- `query_code_index`: Inspect symbol graph, imports, and cross-module dependencies.
- `lsp_navigate`: Follow definitions and references across package boundaries.
- `todo_manage`: Sequence architectural tasks with clear dependencies before editing.
- `ask_user`: Clarify ambiguous trade-offs (persistence, scaling, auth) before committing to a design.
- `spawn_subagent`: Run parallel explorer/reviewer subagents for multi-module assessments.
- `update_requirement_checklist`: Record architectural constraints and verify each has evidence.

## Best Practices
- Start with a well-structured modular monolith before paying microservices network overhead.
- Use shared contract types (`shared/`) for request/response DTOs consumed by both frontend and backend.
- Make refactors incremental and backward-compatible rather than big-bang rewrites.

## Anti-Patterns
- Circular module dependencies (`A -> B -> A`).
- Leaking raw database rows directly into UI components.
- Over-abstracting trivial CRUD with 6 unnecessary wrapper layers.

## Security Considerations
Enforce authorization checks at the application service boundary so every transport (HTTP, SSE, CLI, worker) shares identical access rules.

## Performance Considerations
In-process modular calls avoid serialization and network latency while keeping clear extraction seams for future scaling.

## Testing Strategy
Unit-test pure domain rules directly; test module boundaries with contract/integration tests.

## Verification
- No circular dependencies between domain modules.
- Pure business logic decoupled from HTTP and UI frameworks.
- Authorization enforced consistently at service boundaries.

- Run concrete verification: `npm run typecheck && npm run lint && npm run build`.

## Checklist
- [ ] No circular dependencies between domain modules.
- [ ] Pure business logic decoupled from HTTP and UI frameworks.
- [ ] Authorization enforced consistently at service boundaries.

## Failure handling
- If a boundary refactor triggers circular imports or cross-module type failures, inspect the dependency graph with `query_code_index` / `lsp_navigate` and roll back speculative splits before re-scoping.

## Safety constraints
- Preserve explicit tenant/auth boundaries across module seams, keep secrets out of shared configs/docs, and ask before introducing breaking public contract changes.

## Examples
- Refactor coupled Express handlers into modular domain services
- Design shared DTO contract between Vite frontend and Express API

```ts
// Port interface owned by domain; adapter implemented by infrastructure
export interface ProjectRepository {
  findOwnedById(projectId: string, userId: string): Promise<Project | null>;
  save(project: Project): Promise<void>;
}
```

## When NOT to use
- Do not use for tiny single-file scripts or static pages (use `/code-generation`).
- Do not use when multi-service distributed messaging is strictly required (use `/microservices-event-driven-ddd`).
