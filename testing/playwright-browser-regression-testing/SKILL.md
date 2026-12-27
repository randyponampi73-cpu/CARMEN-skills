---
name: playwright-browser-regression-testing
description: "End-to-end browser testing with Playwright covering resilient semantic locators, visual layout checks, console/network error assertions, and responsive viewports. Use when working with playwright, e2e browser, browser test, ui test."
category: testing
version: 1.0.0
tags: [playwright, e2e, browser-testing, regression, qa]
frameworks: [playwright, react, typescript]
tools: [list_files, read_file, search_files, write_file, edit_file, run_tests, run_command, browser_action, verify_browser, background_process, lsp_diagnostics, apply_patch, run_lint]
permissions: [READ, WRITE, EXECUTE]
triggers: [playwright, e2e browser, browser test, ui test, visual regression, headless chromium]
dependencies: []
conflicts: []
execution_mode: sequential
verification: ["Zero uncaught pageerror or console error messages.", "Zero broken images (naturalWidth > 0) and zero horizontal overflow.", "Semantic locators used without fixed sleeps."]
examples: ["Add Playwright E2E regression test for model selector logos and theme toggle", "Verify Skills Marketplace filters and detail modal in headless Chromium"]
provenance_origin: community-inspired
source_repos: ["obra/superpowers", "anthropics/skills"]
license: MIT
researched_at: 2026-11-28
compatibility: "Browser E2E tests require Playwright + Chromium installed in the environment."
---

## Purpose
Verify real rendered user journeys in Chromium, catching broken assets, console exceptions, HTTP 5xx responses, layout overflows, and interactive regressions.

## When to use
Use when writing or running Playwright E2E tests or diagnosing frontend/full-stack browser issues.

## Required context
Read `scripts/e2e.playwright.test.ts` (or `playwright.config.*`), `package.json`, and app routes.

## Workflow
1. Attach listeners for `pageerror`, `console` (`error`), and failed network responses (`status >= 500`) on every browser test.
2. Locate elements with user-facing semantic selectors (`getByRole`, `getByLabel`, `getByPlaceholder`, `data-testid`) instead of fragile CSS paths.
3. Exercise real end-to-end flows: auth/navigation, form submit, filter/search, theme toggle, modal open/Escape close.
4. Assert zero broken images (`img.complete && img.naturalWidth > 0`) and zero horizontal overflow (`scrollWidth <= innerWidth`) on desktop and mobile viewports.
5. Ensure browser contexts and processes always close cleanly (`try/finally`).

## Tool mapping
- `list_files`: Locate Playwright E2E scripts, frontend views, and server preview/static routes.
- `read_file`: Inspect user-journey selectors, viewport assertions, and console/network error traps.
- `search_files`: Find flaky sleeps, brittle CSS selectors, or untested critical user flows.
- `write_file`: Author Playwright browser verification scripts covering desktop, tablet, and mobile viewports.
- `edit_file`: Stabilize locators, assert zero console/5xx errors, and verify real DOM state transitions.
- `run_tests`: Run automated test suites to verify backend and frontend behavior.
- `run_command`: Execute headless Chromium Playwright checks against the running dev server.

- `browser_action`: Drive real Headless Chromium interactions, screenshots, console, and network assertions.
- `verify_browser`: Run automated browser verification against live routes.
- `background_process`: Boot app servers in background while running integration/E2E suites, then stop cleanly.
- `lsp_diagnostics`: Ensure test suites and mocks strictly match production types.
- `apply_patch`: Repair or expand test assertions minimally without weakening coverage.
- `run_lint`: Ensure test code passes lint rules.

## Best Practices
- Wait for explicit UI/network assertions (`expect(locator).toBeVisible()`) instead of `waitForTimeout`.
- Test both dark and light themes and mobile (~390px) + desktop (~1440px) viewports.
- Capture screenshots or traces on failure for rapid root-cause inspection.

## Anti-Patterns
- Arbitrary `page.waitForTimeout(3000)` sleeps that cause flakiness and slow suites.
- Testing only static page load without interacting with controls or checking console errors.
- Ignoring broken `<img>` tags or 404 static asset responses.

## Security Considerations
Use dedicated ephemeral test accounts and never store real user credentials inside E2E scripts.

## Performance Considerations
Reuse browser instances across isolated `BrowserContext`s for fast parallel execution.

## Testing Strategy
Run `npm run test:e2e` and verify clean exit with zero console errors or broken images.

## Verification
- Zero uncaught `pageerror` or console error messages.
- Zero broken images (`naturalWidth > 0`) and zero horizontal overflow.
- Semantic locators used without fixed sleeps.

## Checklist
- [ ] Zero uncaught `pageerror` or console error messages.
- [ ] Zero broken images (`naturalWidth > 0`) and zero horizontal overflow.
- [ ] Semantic locators used without fixed sleeps.

## Failure handling
- Separate real production regressions from brittle mocks or stale assertions; inspect screenshots/console logs on flaky Playwright tests instead of adding arbitrary sleeps.

## Safety constraints
- Run tests against isolated temporary databases/ports, never weaken or skip assertions to force green builds, and clean up spawned background processes after test runs.

## Examples
- Add Playwright E2E regression test for model selector logos and theme toggle
- Verify Skills Marketplace filters and detail modal in headless Chromium

```ts
const brokenImages = await page.evaluate(() =>
  Array.from(document.querySelectorAll('img')).filter((img) => !img.complete || img.naturalWidth === 0).map((img) => img.src)
);
expect(brokenImages).toEqual([]);
```

## When NOT to use
- Do not use for fast pure-function unit tests without a browser (use `/vitest-jest-unit-integration-testing`).
