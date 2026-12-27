---
name: typescript-react-build-repair
description: "Systematic diagnosis and minimal-diff repair of TypeScript compiler errors, Vite/ESM/CJS bundling failures, React runtime/hydration crashes, and ESLint violations. Use when working with tsc error, typescript error, vite build failed, react crash."
category: debugging
version: 1.0.0
tags: [typescript, react, vite, build-repair, debugging]
frameworks: [typescript, react, vite]
tools: [list_files, read_file, search_files, edit_file, build_project, run_tests, read_logs, lsp_diagnostics, lsp_navigate, apply_patch, git_action, run_lint, browser_action]
permissions: [READ, WRITE, EXECUTE]
triggers: ["tsc error", "typescript error", "vite build failed", "react crash", "hydration error", "eslint error", "import error"]
dependencies: []
conflicts: []
execution_mode: sequential
verification: ["Root cause identified from exact compiler/runtime logs.", "Zero @ts-ignore or as any band-aids introduced.", "Typecheck, lint, and production build all pass."]
examples: ["Fix TS2322 union mismatch after enriching ProviderModel", "Resolve Vite client bundle error caused by accidental node:fs import"]
provenance_origin: community-inspired
source_repos: ["obra/superpowers"]
license: MIT
researched_at: 2026-11-28
---

## Purpose
Diagnose and fix frontend and TypeScript compilation, bundling, lint, and React runtime errors at their root cause without weakening type safety.

## When to use
Use when `tsc`, `vite build`, `eslint`, or browser React rendering fails.

## Required context
Read exact compiler/bundler/browser error output, `tsconfig.json`, `vite.config.ts`, and affected source files.

## Workflow
1. Read the first real compiler or runtime error stack trace completely (later errors are often cascades).
2. Inspect the exact file and line numbers plus imported type definitions before editing.
3. Fix the root type/import/hook bug cleanly — never silence real defects with `@ts-ignore`, `as any`, or deleting features.
4. Verify module boundaries: Node-only modules (`node:fs`, `node:crypto`) must never be imported into client Vite bundles.
5. Re-run typecheck, lint, and build to confirm zero remaining errors.

## Tool mapping
- `list_files`: Locate `tsconfig.json`, Vite config, and frontend component/type files.
- `read_file`: Read exact lines reported by `tsc`, Vite/esbuild, or React error boundaries.
- `search_files`: Find mismatched prop types, stale imports, or duplicate symbol declarations.
- `edit_file`: Fix strict TypeScript types, broken imports, and React hook/render bugs without `any`.
- `build_project`: Re-run typecheck and Vite production build to verify zero errors.
- `run_tests`: Execute affected frontend/shared unit tests to confirm zero regressions.
- `read_logs`: Inspect build output and preview runtime errors for remaining diagnostics.

- `lsp_diagnostics`: Pull exact compiler/type diagnostics without guessing line numbers.
- `lsp_navigate`: Jump to definitions and call sites to trace root causes accurately.
- `apply_patch`: Apply targeted minimal-diff bug fixes.
- `git_action`: Inspect recent commits, status, and diffs to isolate regressions safely.
- `run_lint`: Verify lint cleanliness after applying fixes.
- `browser_action`: Reproduce and inspect runtime UI errors, console logs, and network failures.

## Best Practices
- Keep shared frontend/backend utilities strictly runtime-neutral (`shared/` without `node:*` imports).
- Check mismatched JSX prop types and union narrowing first on TS2322/TS2339 errors.
- Inspect circular imports when Vite/ESM throws undefined export errors at runtime.

## Anti-Patterns
- Sprinkling `@ts-expect-error` or `as any` to hide genuine contract mismatches.
- Editing unrelated files while chasing a build error.
- Declaring build fixed without re-running `tsc` + `vite build`.

## Security Considerations
Never relax CSP, CORS, or strict TypeScript settings just to bypass a build or runtime error.

## Performance Considerations
Check for accidentally imported server packages inflating client chunks when fixing bundler errors.

## Testing Strategy
Run `npm run typecheck`, `npm run lint`, and `npm run build` after applying the fix.

## Verification
- Root cause identified from exact compiler/runtime logs.
- Zero `@ts-ignore` or `as any` band-aids introduced.
- Typecheck, lint, and production build all pass.

## Checklist
- [ ] Root cause identified from exact compiler/runtime logs.
- [ ] Zero `@ts-ignore` or `as any` band-aids introduced.
- [ ] Typecheck, lint, and production build all pass.

## Failure handling
- Never apply blind shotgun edits after a failed fix attempt; re-read compiler/runtime stack traces, compare against `git_action` diff, and restore via `rollback_checkpoint` if regressions stack up.

## Safety constraints
- Never silence errors with empty catch blocks, remove or weaken authentication/CSRF/TLS checks, or skip failing assertions to mask root causes.

## Examples
- Fix TS2322 union mismatch after enriching ProviderModel
- Resolve Vite client bundle error caused by accidental node:fs import

```ts
// Safe discriminated union narrowing instead of unsafe casting
function getContextLabel(maxContext: number | 'unknown'): string {
  return typeof maxContext === 'number' ? `${Math.round(maxContext / 1000)}k` : 'Unknown';
}
```

## When NOT to use
- Do not use for SQL locks, PostgreSQL TLS errors, or server 5xx outages (use `/backend-database-network-diagnostics`).
- Do not use for Python/Go/Rust compiler failures.
