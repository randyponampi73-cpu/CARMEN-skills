---
name: capacitor-mobile-security-performance
description: "Hybrid mobile engineering guidance for user apps built with Capacitor: typed native plugin bridges, WebView security hardening, secure storage, and 60fps mobile UI. Use when working with capacitor, webview, mobile bridge, mobile security."
category: mobile
version: 1.0.0
tags: [capacitor, mobile, webview, hybrid-app, mobile-security]
frameworks: [capacitor, react, typescript]
tools: [list_files, read_file, search_files, write_file, edit_file, build_project, browser_action, verify_browser, inspect_runtime, run_lint]
permissions: [READ, WRITE, EXECUTE]
triggers: ["capacitor", "webview", "mobile bridge", "mobile security", "hybrid mobile"]
dependencies: []
conflicts: []
execution_mode: parallel-safe
verification: ["Native plugin calls wrapped with safe web fallbacks.", "WebView navigation allowlist and HTTPS-only policy enforced.", "No secrets stored in plaintext local storage."]
examples: ["Wrap Capacitor Share and Storage plugins with typed web fallbacks", "Audit Capacitor config for WebView security and deep-link validation"]
provenance_origin: carmen-builtin
source_repos: ["agentskills/agentskills"]
license: MIT
researched_at: 2026-11-28
---

## Purpose
Guide clean architecture, WebView security, and smooth 60fps rendering when users build standalone hybrid mobile projects with Capacitor.

## When to use
Use when a user explicitly asks to build or optimize a Capacitor-based mobile app inside their workspace project.

## Required context
Inspect `capacitor.config.*`, `package.json`, frontend build output directory, and native plugin wrappers.

## Workflow
1. Abstract Capacitor plugin calls behind thin platform-guarded TypeScript adapters (`Capacitor.isNativePlatform()`) with graceful web fallbacks.
2. Harden WebView configuration: disallow cleartext HTTP in production, lock `allowNavigation` to trusted HTTPS origins, and disable remote debugging in release builds.
3. Store sensitive tokens only in OS-backed Keychain/Keystore plugins — never in plaintext `localStorage` or unencrypted preferences.
4. Optimize mobile UI performance: animate `transform`/`opacity` only, avoid heavy box-shadows on scrolling lists, and virtualize long feeds.
5. Verify web bundle build and TypeScript contracts cleanly.

## Tool mapping
- `list_files`: Inspect Capacitor config, web bundle assets, and native bridge/plugin wrappers.
- `read_file`: Audit WebView allowNavigation, CSP rules, deep-link validation, and storage usage.
- `search_files`: Find plaintext token storage, unvalidated deep-link params, or layout-thrashing animations.
- `write_file`: Add secure plugin wrappers or mobile-safe viewport/navigation helpers.
- `edit_file`: Tighten WebView CSP, safe-area padding, and GPU-composited transitions.
- `build_project`: Build the web asset bundle cleanly for downstream Capacitor packaging.

- `browser_action`: Inspect mobile viewports (375px/390px), touch targets, overflow, and console errors.
- `verify_browser`: Confirm rendered mobile/PWA views load cleanly without runtime errors.
- `inspect_runtime`: Check honestly whether native APK/EAS toolchains are installed.
- `run_lint`: Check TypeScript/React lint rules across mobile components.

## Best Practices
- Handle hardware back button and deep-link app URL events cleanly in one central lifecycle hook.
- Gracefully degrade native haptics/camera/share calls when previewed in desktop browsers.
- Keep offline state synced cleanly with conflict-safe retries.

## Anti-Patterns
- Calling native Capacitor plugins unconditionally without web fallback checks.
- Allowing arbitrary external URLs inside the privileged app WebView.
- Storing API keys or auth refresh tokens in plaintext preferences.

## Security Considerations
Restrict WebView navigation allowlists, enforce HTTPS/TLS, and validate deep-link parameters strictly before routing.

## Performance Considerations
Minimize main-thread layout thrashing and keep bundle parse time low on mid-range mobile CPUs.

## Testing Strategy
Unit-test plugin adapter wrappers with web fallback mocks and verify responsive WebView layout in mobile Chromium.

## Verification
- Native plugin calls wrapped with safe web fallbacks.
- WebView navigation allowlist and HTTPS-only policy enforced.
- No secrets stored in plaintext local storage.

- Run concrete verification: `npm run typecheck && npm run build`.

## Checklist
- [ ] Native plugin calls wrapped with safe web fallbacks.
- [ ] WebView navigation allowlist and HTTPS-only policy enforced.
- [ ] No secrets stored in plaintext local storage.

## Failure handling
- On viewport overflow, service worker cache staleness, or native bridge failures, capture exact console errors and computed layout metrics at 375px/390px before editing.

## Safety constraints
- Validate WebView/deep-link origins, never store plaintext tokens in insecure storage, and state honestly when native APK/iOS build toolchains are unavailable.

## Examples
- Wrap Capacitor Share and Storage plugins with typed web fallbacks
- Audit Capacitor config for WebView security and deep-link validation

```ts
export async function copyToClipboardSafe(text: string): Promise<boolean> {
  if (typeof navigator !== 'undefined' && navigator.clipboard) {
    await navigator.clipboard.writeText(text);
    return true;
  }
  return false;
}
```

## When NOT to use
- Do not use for Expo/React Native apps (use `/expo-react-native-engineering`).
- Do not use for desktop-only backend APIs.
