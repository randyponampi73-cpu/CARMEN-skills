---
name: cli-library-engineering
description: "Design and package reliable CLI tools and reusable libraries (Node/TS, Python, Go, Rust) with clean arg parsing, exit codes, and automated tests. Use when building command-line utilities, SDKs, or publishable packages."
category: backend
version: 1.0.0
tags: [cli, library, sdk, packaging, semver, exit-codes]
frameworks: [nodejs, typescript, python, go, rust, cli]
tools: [glob_files, read_file, write_file, edit_file, apply_patch, run_command, run_tests, build_project, lsp_diagnostics, run_lint, git_action]
permissions: [READ, WRITE, EXECUTE]
triggers: ["cli tool", "command line", "library package", "reusable sdk", "npm package", "bin script", "exit code", "arg parsing"]
dependencies: []
conflicts: []
execution_mode: sequential
verification: ["Help/version flags and invalid-arg exit codes verified.", "Zero stray stdout pollution when --json mode is active.", "Package build and unit tests pass cleanly."]
examples: ["Build a TypeScript CLI tool with subcommands, --json output, and node:test coverage", "Extract shared validation helpers into a reusable typed library package"]
provenance_origin: carmen-builtin
license: MIT
---

## Purpose
Create ergonomic, script-friendly CLI binaries and clean, well-typed reusable libraries with predictable exit codes, zero side effects on import, and reproducible packaging.

## When to use
Use when building command-line tools, developer utilities, standalone scripts, or reusable library/SDK packages.

## When NOT to use
- Do not use for browser-based SPAs or web layouts (use `/frontend-design` or `/react-typescript-engineering`).
- Do not use for long-running HTTP servers or queue workers (use `/realtime-worker-cron-queue`).

## Required context
- Package manifest (`package.json`, `pyproject.toml`, `go.mod`, or `Cargo.toml`), entrypoint exports, and target OS/runtime support.

## Workflow
1. Keep core library functions pure and side-effect-free; isolate argument parsing, stdin/stdout, and exit codes in the thin CLI entrypoint.
2. Support standard flags (`--help`, `--version`, optional `--json`), write errors to `stderr`, and return explicit semantic exit codes (0 success, non-zero failure).
3. Validate file paths, env vars, and flags before performing mutating disk/network work; offer `--dry-run` for destructive actions.
4. Configure clean package exports (`exports`, `bin`, types) and avoid bundling secrets or dev-only fixtures.
5. Test CLI invocations end-to-end via child process assertions on `stdout`, `stderr`, and exit codes, plus unit tests for library exports.

## Tool mapping
- `glob_files` / `read_file`: Inspect existing package exports, bin entries, and scripts.
- `write_file` / `apply_patch`: Author library modules, thin CLI entrypoint, and tests.
- `lsp_diagnostics` / `run_lint`: Ensure public API types and lint rules are clean.
- `run_command` / `run_tests` / `build_project`: Verify build outputs and test CLI flags/exit codes.
- `git_action`: Confirm clean packaging diff with no stray build artifacts.

## Best Practices
- Respect `NO_COLOR` and non-TTY piping so output composes cleanly in CI pipelines.
- Maintain strict SemVer for public library exports and document breaking changes explicitly.

## Anti-Patterns
- Calling `process.exit()` inside reusable library functions.
- Mixing debug logs into machine-readable `--json` stdout.

## Security Considerations
Pass arguments as arrays (never shell string interpolation) to prevent command injection, guard against path traversal on file arguments, and avoid logging env secrets in `--verbose` output.

## Performance Considerations
Lazy-load heavy optional subcommands so `--help` and common commands start rapidly.

## Testing Strategy
Cover valid usage, missing/invalid flags, stdin piping, `--json` schema stability, and non-zero exit codes.

## Verification
- Run `npm run typecheck && npm run build && npm test` (or stack equivalent) and execute `--help` on the built CLI binary.

## Checklist
- [ ] Core library has zero import-time side effects.
- [ ] `--help`, `--version`, stderr errors, and non-zero exit codes verified.
- [ ] Command injection and path traversal inputs safely rejected.

## Failure handling
- Check exact bin permissions, shebang lines, ESM/CJS export mismatch, and exit-code assertions when CLI tests fail.

## Safety constraints
- Never execute arbitrary user strings in a shell and require explicit confirmation or `--yes` for destructive CLI operations.

## Examples
- "/cli-library-engineering Build a Node/TS CSV validator CLI with --json output and proper exit codes"
