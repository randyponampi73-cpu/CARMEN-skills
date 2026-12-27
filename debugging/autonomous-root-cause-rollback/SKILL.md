---
name: autonomous-root-cause-rollback
description: "Hypothesis-driven autonomous debugging loop with bounded repair retries, minimal-diff isolation, regression verification, and safe checkpoint rollback. Use when working with root cause, autonomous repair, rollback checkpoint, flaky bug."
category: debugging
version: 1.0.0
tags: [autonomous-repair, root-cause, rollback, debugging, verification]
frameworks: [typescript, nodejs]
tools: [list_files, read_file, search_files, edit_file, workspace_diff, rollback_checkpoint, run_tests, build_project, read_logs, lsp_diagnostics, lsp_navigate, apply_patch, git_action, run_lint, browser_action]
permissions: [READ, WRITE, EXECUTE]
triggers: [root cause, autonomous repair, rollback checkpoint, flaky bug, git bisect]
dependencies: []
conflicts: []
execution_mode: sequential
verification: ["Failure reproduced before editing.", "Minimal clean diff verified via workspace_diff.", "Post-fix verification gate passed with real evidence."]
examples: ["Trace intermittent integration test failure and lock in fix", "Roll back failed speculative refactor and apply targeted root-cause patch"]
provenance_origin: community-inspired
source_repos: ["obra/superpowers"]
license: MIT
researched_at: 2026-11-28
---

## Purpose
Execute disciplined, evidence-driven root-cause analysis and self-repair with hard retry budgets and safe rollback when a hypothesis fails.

## When to use
Use when debugging multi-file regressions, recurring test failures, or complex runtime crashes.

## Required context
Read error logs, `workspace_diff`, recent changes, and failing test output.

## Workflow
1. Reproduce the exact failure deterministically and record the verbatim error signal.
2. Form 1-2 explicit hypotheses grounded in actual code inspection (`read_file`, `search_files`, `workspace_diff`).
3. Apply the smallest reversible edit testing the top hypothesis.
4. Re-run the exact failing verification command (`build_project` / `run_tests` / `validate_project`).
5. If a speculative edit worsens failures or fails twice identically, roll back (`rollback_checkpoint`), revise the hypothesis, and report honest evidence.

## Tool mapping
- `list_files`: Survey affected project files and recent workspace layout before changing code.
- `read_file`: Read exact failing lines and surrounding call sites cited in stack traces.
- `search_files`: Trace symbol definitions, callers, and error codes across the codebase.
- `edit_file`: Apply minimal, hypothesis-driven surgical patches to fix the verified root cause.
- `workspace_diff`: Review exact modifications against the last snapshot before re-verifying.
- `rollback_checkpoint`: Revert speculative edits cleanly if a repair hypothesis fails repeatedly.
- `run_tests`: Re-run failing and adjacent regression tests to prove the bug is fixed.
- `build_project`: Verify full compilation passes after the targeted fix.
- `read_logs`: Inspect runtime, preview, and sandbox logs for exact failure diagnostics.

- `lsp_diagnostics`: Pull exact compiler/type diagnostics without guessing line numbers.
- `lsp_navigate`: Jump to definitions and call sites to trace root causes accurately.
- `apply_patch`: Apply targeted minimal-diff bug fixes.
- `git_action`: Inspect recent commits, status, and diffs to isolate regressions safely.
- `run_lint`: Verify lint cleanliness after applying fixes.
- `browser_action`: Reproduce and inspect runtime UI errors, console logs, and network failures.

## Best Practices
- Change one variable at a time so cause-and-effect remains clear.
- Inspect `workspace_diff` before finalizing to ensure no stray debug logs or unintended edits remain.
- Add a targeted regression test locking in the root-cause fix.

## Anti-Patterns
- Repeating identical failing tool calls in an infinite loop.
- Claiming a bug is fixed without re-running the failing test or build.
- Masking failures by disabling assertions or deleting tests.

## Security Considerations
Ensure rollback restores prior security guards cleanly and never leaves debug bypasses behind.

## Performance Considerations
Run narrow targeted tests during the repair loop, then run the full suite once the fix passes.

## Testing Strategy
Verify both targeted reproduction test and full build/test gates pass after repair.

## Verification
- Failure reproduced before editing.
- Minimal clean diff verified via `workspace_diff`.
- Post-fix verification gate passed with real evidence.

- Run concrete verification: `npm run typecheck && npm run lint && npm test`.

## Checklist
- [ ] Failure reproduced before editing.
- [ ] Minimal clean diff verified via `workspace_diff`.
- [ ] Post-fix verification gate passed with real evidence.

## Failure handling
- Never apply blind shotgun edits after a failed fix attempt; re-read compiler/runtime stack traces, compare against `git_action` diff, and restore via `rollback_checkpoint` if regressions stack up.

## Safety constraints
- Never silence errors with empty catch blocks, remove or weaken authentication/CSRF/TLS checks, or skip failing assertions to mask root causes.

## Examples
- Trace intermittent integration test failure and lock in fix
- Roll back failed speculative refactor and apply targeted root-cause patch

```text
Repair Loop Invariant:
1. Observe exact error -> 2. Inspect source -> 3. Minimal edit -> 4. Re-run failing check
If attempt fails twice -> rollback_checkpoint & re-evaluate root cause.
```

## When NOT to use
- Do not use for building brand-new greenfield features (use `/fullstack-development`).
- Do not use for cosmetic copy/style adjustments (use `/frontend-design`).
