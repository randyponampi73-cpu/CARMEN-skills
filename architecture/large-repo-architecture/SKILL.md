---
name: large-repo-architecture
description: "Plan, navigate, and modify large multi-module repositories (>300 files) using repo maps, LSP symbol navigation, checkpoints, and parallel subagents. Use when working on large codebases, cross-module refactors, or multi-session tasks across restarts."
category: architecture
version: 1.0.0
tags: [large-repo, monorepo, multi-module, checkpoints, lsp, subagents]
frameworks: [typescript, nodejs, python, go, rust]
tools: [glob_files, query_code_index, search_files, read_file, lsp_navigate, lsp_diagnostics, apply_patch, todo_manage, spawn_subagent, update_requirement_checklist, update_project_memory, git_action, run_tests, build_project]
permissions: [READ, WRITE, EXECUTE]
triggers: ["large repo", "repo besar", "multi-module", "monorepo", "300 file", "cross-module refactor", "lintas sesi", "resume checkpoint"]
dependencies: [modular-monolith-clean-architecture]
conflicts: []
execution_mode: sequential
verification: ["Repository map and symbol callers checked before editing.", "Checkpoints and project memory updated across long tasks.", "Full typecheck, targeted tests, and build pass with clean git diff."]
examples: ["Refactor shared auth contract across 15 modules in a 400-file monorepo", "Resume an interrupted multi-module migration from the latest checkpoint"]
provenance_origin: carmen-builtin
license: MIT
---

## Purpose
Keep large multi-module changes (>300 files) accurate, context-efficient, and resumable across restarts without losing track of requirements or introducing cross-module regressions.

## When to use
Use when modifying large repositories, monorepos, cross-module refactors, or long tasks that span multiple checkpoints or restarts.

## When NOT to use
- Do not use for tiny single-file edits or small static landing pages (use `/frontend-design` or `/code-generation`).
- Do not use for initial greenfield ER design (use `/database-design`).

## Required context
- Project structure via `glob_files` and `query_code_index`, active checkpoint/project memory, and target module manifests.

## Workflow
1. Survey top-level modules with `glob_files` and `query_code_index` instead of reading whole directories into context.
2. Trace every symbol definition and caller using `lsp_navigate` before changing shared interfaces.
3. Break work into dependency-ordered milestones in `todo_manage` and record mandatory criteria in `update_requirement_checklist`.
4. Delegate independent module slices to isolated subagents (`spawn_subagent`) with git worktrees or file locks; avoid concurrent edits to the same file.
5. Apply minimal diffs via `apply_patch`, verify each slice with `lsp_diagnostics` and targeted tests, and persist durable handoff notes in `update_project_memory`.
6. Finish with `git_action` status/diff audit plus full verification (`npm run typecheck && npm run lint && npm run build && npm test`).

## Tool mapping
- `glob_files`: List files by pattern without flooding context.
- `query_code_index`: Query architecture map and cross-module imports.
- `search_files`: Run targeted regex/glob grep with bounded context lines.
- `read_file`: Read exact line ranges of large files (`start_line`/`end_line`).
- `lsp_navigate`: Go to definition, find references, and inspect symbols.
- `lsp_diagnostics`: Check type/compile errors immediately per slice.
- `apply_patch`: Apply compact minimal patches across modules.
- `todo_manage`: Maintain ordered task dependencies.
- `spawn_subagent`: Parallelize isolated explorer/builder/tester/reviewer work.
- `update_requirement_checklist`: Track verified evidence per user requirement.
- `update_project_memory`: Save concise durable decisions for next-session resume.
- `git_action`: Inspect diffs, branches, and worktree cleanliness.
- `run_tests` / `build_project`: Verify impacted modules and final build.

## Best Practices
- Read line slices rather than entire >500-line files; summarize completed slices in project memory.
- Keep commits/patches strictly scoped to requested modules; avoid opportunistic reformatting.

## Anti-Patterns
- Reading dozens of unrelated files into one context window until truncation loses requirements.
- Parallelizing subagents against the same file without locks or worktrees.

## Security Considerations
Preserve auth, tenant isolation, and sandbox boundaries across every refactored seam; audit diffs before declaring completion.

## Performance Considerations
Use bounded `glob_files`, `search_files`, and targeted module tests between slices before running the full suite once at the end.

## Testing Strategy
Run per-module unit tests during iteration and the full typecheck/lint/test/build gate on the integrated tree.

## Verification
- Run `npm run typecheck && npm run lint && npm run build && npm test` (or stack equivalent).
- Every item in `update_requirement_checklist` cites real command/test output.

## Checklist
- [ ] Shared symbols traced with `lsp_navigate` before modification.
- [ ] Zero unrequested changes outside target modules.
- [ ] Full gate passes after integrating all slices.

## Failure handling
- If a cross-module edit breaks callers outside the planned slice, stop, inspect exact `lsp_diagnostics`, update the plan/checklist, or roll back via `rollback_checkpoint` before continuing.

## Safety constraints
- Never delete files, weaken assertions, or alter auth/sandbox checks to make large refactors compile.

## Examples
- "/large-repo-architecture Rename tenantId validation helper across api, worker, and web packages and verify all tests pass"
