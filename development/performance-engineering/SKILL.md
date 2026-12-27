---
name: performance-engineering
description: "Optimize frontend rendering (virtualization, streaming throttle, lazy loading, reduced motion, long tasks <200ms) and backend latency with measurable profiling. Use when fixing sluggish UIs, slow streaming, oversized bundles, or high latency."
category: development
version: 1.0.0
tags: [performance, virtualization, lazy-loading, bundle-size, streaming-throttle, profiling]
frameworks: [react, vite, typescript, nodejs]
tools: [glob_files, read_file, search_files, apply_patch, browser_action, verify_browser, lsp_diagnostics, run_lint, run_tests, build_project, background_process]
permissions: [READ, WRITE, EXECUTE]
triggers: ["performance optimization", "optimasi performa", "virtualization", "streaming lag", "lazy load", "long task", "bundle size", "prefers-reduced-motion"]
dependencies: [performance-debugging]
conflicts: []
execution_mode: sequential
verification: ["Before/after metrics (bundle size, long tasks, render count, or latency) measured concretely.", "Zero UI regressions and prefers-reduced-motion respected.", "Typecheck, lint, tests, and build pass."]
examples: ["Eliminate >200ms long tasks during 5,000-token chat streaming with rAF batching and virtualization", "Lazy-load Monaco Editor to cut initial frontend bundle size"]
provenance_origin: carmen-builtin
license: MIT
---

## Purpose
Achieve measurable, verified responsiveness on both client rendering and backend hot paths without introducing premature complexity or visual regressions.

## When to use
Use when optimizing slow rendering, streaming chat lag, large bundles, long lists, animations, Core Web Vitals, or backend endpoint latency.

## When NOT to use
- Do not use purely for SQL index rewrites without profiling the app layer (use `/sql-optimization`).
- Do not use for functional syntax bugs unrelated to speed (use `/bug-fixing`).

## Required context
- Target slow flow, baseline timing/bundle output, and rendering/query files on the hot path.

## Workflow
1. Measure a real baseline first (Vite bundle sizes, Chromium long-task timings via `browser_action`, or request latency) before editing.
2. Apply the highest-leverage fix: lazy-load heavy editors/charts (`React.lazy` + `Suspense`), throttle high-frequency SSE/streaming commits with `requestAnimationFrame` or batched buffers, and virtualize long lists.
3. Respect `prefers-reduced-motion` in CSS/JS transitions and avoid layout-thrashing properties (`backdrop-filter`, forced reflows).
4. Measure again under the same workload (e.g., 5,000-token stream, 375/768/1366/1920 viewports) and report exact before/after numbers honestly.
5. Verify correctness with `typecheck`, `lint`, `build`, and E2E/unit tests.

## Tool mapping
- `search_files` / `read_file`: Locate heavy imports, unmemoized hot renders, and unbounded list renders.
- `apply_patch`: Apply focused batching, virtualization, or code-splitting patches.
- `browser_action` / `verify_browser`: Capture layout/overflow/console health and measure real browser timings.
- `background_process`: Serve production build for realistic timing checks.
- `lsp_diagnostics` / `run_lint` / `run_tests` / `build_project`: Verify zero regressions and updated bundle chunk output.

## Best Practices
- Optimize only measured bottlenecks and verify exact chunk sizes from `vite build` output.
- Preserve smooth scroll control (pause auto-scroll when the user scrolls up).

## Anti-Patterns
- Sprinkling `useMemo`/`useCallback` everywhere without measuring.
- Claiming performance gains without before/after evidence.

## Security Considerations
Do not weaken CSP, rate limiting, validation, or sandbox checks to chase synthetic speed metrics.

## Performance Considerations
Target zero long tasks >200ms during heavy streaming updates and keep initial JS payloads lean via route/editor code-splitting.

## Testing Strategy
Run production-build timing checks plus functional E2E tests confirming lazy chunks load cleanly and reduced-motion styles apply.

## Verification
- Run `npm run typecheck && npm run lint && npm run build && npm run test:e2e`.
- Report concrete before/after bundle or timing numbers honestly.

## Checklist
- [ ] Baseline measured before editing.
- [ ] Lazy-loading, virtualization, or batching verified under real load.
- [ ] `prefers-reduced-motion` respected and zero regressions introduced.

## Failure handling
- If lazy chunk loading causes blank states or test timeouts, verify Suspense fallbacks, Vite chunk paths, and console errors via `browser_action`.

## Safety constraints
- Never remove error boundaries, accessibility labels, or security checks while trimming bundles.

## Examples
- "/performance-engineering Throttle streaming chat updates and lazy-load Monaco so initial bundle shrinks and long tasks stay below 200ms"
