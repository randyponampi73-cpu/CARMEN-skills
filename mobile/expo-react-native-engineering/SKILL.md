---
name: expo-react-native-engineering
description: "Build cross-platform Expo / React Native apps with Expo Router, web preview support, responsive touch UX, and honest APK toolchain reporting. Use when creating or debugging Expo or React Native mobile projects."
category: mobile
version: 1.0.0
tags: [expo, react-native, expo-router, mobile, web-preview, apk]
frameworks: [expo, react-native, react, typescript]
tools: [glob_files, read_file, write_file, edit_file, apply_patch, install_dependencies, inspect_runtime, browser_action, verify_browser, lsp_diagnostics, run_lint, run_tests, build_project]
permissions: [READ, WRITE, EXECUTE]
triggers: ["expo", "react native", "expo router", "mobile app", "apk build", "eas build", "expo web"]
dependencies: []
conflicts: []
execution_mode: sequential
verification: ["Expo web export/preview renders cleanly at mobile viewport (390px) without console errors.", "TypeScript and lint checks pass cleanly.", "Native APK build capability reported honestly based on installed SDK."]
examples: ["Create an Expo Router habit tracker with web preview and persistent local storage", "Fix React Native Web styling overflow and touch target sizes in an Expo screen"]
provenance_origin: carmen-builtin
license: MIT
compatibility: "Web preview runs via Node.js; native APK/AAB builds require Android SDK/JDK or EAS credentials."
---

## Purpose
Build clean, responsive Expo / React Native applications that run reliably in web preview and follow native mobile conventions — without fabricating APK builds when native toolchains are missing.

## When to use
Use when creating, updating, or testing Expo or React Native apps, Expo Router navigation, mobile screens, or Expo web exports.

## When NOT to use
- Do not use for web-only Capacitor wrappers (use `/capacitor-mobile-security-performance`).
- Do not use for backend APIs or SQL schema migrations.

## Required context
- `app.json` / `app.config.ts`, `package.json`, `app/` routes, and installed SDK/toolchain status via `inspect_runtime`.

## Workflow
1. Check whether native Android SDK/JDK/EAS are available via `inspect_runtime`; clearly note APK builds as unavailable/untested if missing.
2. Scaffold screens using Expo Router and platform-safe primitives (`View`, `Text`, `Pressable`, `SafeAreaView`, `FlatList`) with >=44px touch targets.
3. Guard platform-only APIs with `Platform.OS` checks so Expo web preview stays crash-free.
4. Run `npx tsc --noEmit` and export/serve web preview (`npx expo export --platform web`), then verify mobile viewport layout and console cleanliness via `browser_action`.

## Tool mapping
- `inspect_runtime`: Report honestly whether Android SDK/Java/EAS toolchains exist.
- `install_dependencies`: Add Expo-compatible package versions.
- `write_file` / `apply_patch`: Build Expo Router screens, components, and hooks.
- `browser_action` / `verify_browser`: Inspect 390px web preview for overflow, touch targets, and console errors.
- `lsp_diagnostics` / `run_lint` / `run_tests` / `build_project`: Validate TypeScript, lint, tests, and web export.

## Best Practices
- Use `FlatList` / virtualized lists for long scrollable feeds instead of mapping hundreds of items inside `ScrollView`.
- Avoid hardcoding web-only DOM APIs (`window`, `document`) outside platform guards.

## Anti-Patterns
- Claiming an APK was built when Android SDK / Gradle is absent.
- Using tiny <32px touch targets or ignoring safe-area insets.

## Security Considerations
Keep API keys off client bundles (use backend proxies), validate deep-link params, and store auth tokens in secure storage (`expo-secure-store`) on native targets.

## Performance Considerations
Memoize list item renderers, avoid inline anonymous objects in heavy `FlatList` loops, and size images explicitly.

## Testing Strategy
Test pure state/logic with unit tests, verify Expo web preview at 375px/390px, and document native device checks honestly if unrun.

## Verification
- Run `npm run typecheck && npm run lint && npx expo export --platform web` (when Expo is installed).
- Confirm zero horizontal overflow and zero runtime console errors in web preview.

## Checklist
- [ ] Platform guards keep web preview working cleanly.
- [ ] Touch targets and safe areas verified on narrow mobile viewport.
- [ ] Native APK status reported honestly (built vs `BELUM DIUJI`).

## Failure handling
- Inspect Metro/bundler and React Native Web compatibility errors carefully; pin Expo SDK-matched versions rather than mixing mismatched major dependencies.

## Safety constraints
- Never embed private signing keystores or plaintext API keys in `app.json` or source files.

## Examples
- "/expo-react-native-engineering Build an Expo Router task app with working web preview and responsive mobile layout"
