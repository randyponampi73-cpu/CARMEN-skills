---
name: tdd-mocking-coverage-engineering
description: "Test-Driven Development (red-green-refactor), boundary fakes over brittle mocks, high-signal coverage strategy, and edge-case matrix design. Use when working with tdd, test-driven, mocking, coverage report."
category: testing
version: 1.0.0
tags: [tdd, mocking, coverage, testing-strategy, quality]
frameworks: [vitest, nodejs, typescript]
tools: [list_files, read_file, search_files, write_file, edit_file, run_tests, browser_action, verify_browser, background_process, lsp_diagnostics, apply_patch, run_lint]
permissions: [READ, WRITE, EXECUTE]
triggers: [tdd, test-driven, mocking, coverage report, edge cases, boundary fakes]
dependencies: []
conflicts: []
execution_mode: parallel-safe
verification: ["Bug or feature verified with failing test first.", "Boundary and negative cases explicitly tested.", "Fakes live at external I/O seams rather than mocking internals."]
examples: ["Apply TDD to build skill quality scorer and verify edge cases", "Replace brittle mocks with in-memory repository fake"]
provenance_origin: community-inspired
source_repos: ["obra/superpowers"]
license: MIT
researched_at: 2026-11-28
compatibility: "Browser E2E tests require Playwright + Chromium installed in the environment."
---

## Purpose
Drive clean modular design and high defect-detection confidence through disciplined red-green-refactor cycles and realistic boundary fakes.

## When to use
Use when building complex algorithms, parsers, security validators, or refactoring critical business workflows.

## Required context
Inspect target module contracts, external dependencies, and existing test fixtures.

## Workflow
1. Write a concise failing test expressing the desired behavior or bug reproduction (RED).
2. Implement the smallest clean production change needed to satisfy the test (GREEN).
3. Refactor duplication and clarify types while keeping all tests green (REFACTOR).
4. Prefer lightweight in-memory fakes or local HTTP stubs at system boundaries over mocking private helper methods.
5. Cover boundary matrices: empty, null/undefined, max length, malformed input, duplicate items, and permission denied.

## Tool mapping
- `list_files`: Identify pure logic modules, boundary adapters, and existing `*.test.ts` suites.
- `read_file`: Review test assertions to eliminate tautologies and identify uncovered error branches.
- `search_files`: Find skipped tests, over-mocked internals, or untested security/validation paths.
- `write_file`: Write focused failing regression tests first before implementing minimal fixes.
- `edit_file`: Refactor pure logic for testability and replace brittle mocks with realistic boundary fakes.
- `run_tests`: Run unit and integration test suites to verify red-to-green transitions.

- `browser_action`: Drive real Headless Chromium interactions, screenshots, console, and network assertions.
- `verify_browser`: Run automated browser verification against live routes.
- `background_process`: Boot app servers in background while running integration/E2E suites, then stop cleanly.
- `lsp_diagnostics`: Ensure test suites and mocks strictly match production types.
- `apply_patch`: Repair or expand test assertions minimally without weakening coverage.
- `run_lint`: Ensure test code passes lint rules.

## Best Practices
- Design pure core functions so 80%+ of business rules need zero mocks at all.
- Focus coverage on critical paths (auth, security, billing, parsers, migrations) rather than chasing 100% on trivial boilerplate.
- Assert behavior and outputs, not private implementation details.

## Anti-Patterns
- Mocking the system under test so heavily that tests pass even when production code is broken.
- Writing tests after-the-fact that merely mirror buggy implementation logic.
- Ignoring error branches and boundary limits.

## Security Considerations
Include adversarial negative tests (malformed tokens, invalid URLs, forbidden permissions) in every security-sensitive TDD cycle.

## Performance Considerations
Keep fake adapters synchronous/in-memory so TDD feedback loops complete in under 2 seconds.

## Testing Strategy
Verify failing test fails for the right reason before writing the fix, then confirm full suite passes.

## Verification
- Bug or feature verified with failing test first.
- Boundary and negative cases explicitly tested.
- Fakes live at external I/O seams rather than mocking internals.

## Checklist
- [ ] Bug or feature verified with failing test first.
- [ ] Boundary and negative cases explicitly tested.
- [ ] Fakes live at external I/O seams rather than mocking internals.

## Failure handling
- Separate real production regressions from brittle mocks or stale assertions; inspect screenshots/console logs on flaky Playwright tests instead of adding arbitrary sleeps.

## Safety constraints
- Run tests against isolated temporary databases/ports, never weaken or skip assertions to force green builds, and clean up spawned background processes after test runs.

## Examples
- Apply TDD to build skill quality scorer and verify edge cases
- Replace brittle mocks with in-memory repository fake

```ts
// Boundary fake instead of fragile module monkey-patching
class FakeProviderClient {
  constructor(private readonly responses: Map<string, string>) {}
  async fetchText(key: string) { return this.responses.get(key) ?? ''; }
}
```

## When NOT to use
- Do not use solely for browser visual regression suites (use `/playwright-browser-regression-testing`).
