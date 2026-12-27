---
name: test-failure-analysis
description: "Menganalisis test yang gagal, membedakan bug kode vs test usang, dan memperbaiki akar masalah tanpa memalsukan assertion. Gunakan saat mengerjakan tugas terkait test gagal, test failure, assertion error, flaky test."
category: testing
version: 1.0.0
tags: [test-failure, debugging, assertion, flaky, triage]
tools: [run_tests, read_logs, read_file, search_files, edit_file, validate_project, browser_action, verify_browser, background_process, lsp_diagnostics, apply_patch, run_lint]
permissions: [READ, WRITE, EXECUTE]
triggers: [test gagal, test failure, assertion error, flaky test, gagal uji]
dependencies: []
conflicts: []
execution_mode: sequential
verification: [run_tests, validate_project]
license: MIT
provenance_origin: carmen-builtin
compatibility: "Browser E2E tests require Playwright + Chromium installed in the environment."
---

## Purpose
Menemukan penyebab sebenarnya di balik kegagalan unit test atau integration test dan menyelesaikannya di akar implementasi dengan integritas pengujian terjaga.

## When to use
Gunakan ketika `npm test` atau perintah pengujian melaporkan kegagalan assertion, timeout, atau race condition.

## Required context
- Keluaran error test (`run_tests` / `read_logs`), file test terkait, serta file implementasi yang diuji.

## Workflow
1. Reproduksi kegagalan secara pasti dengan `run_tests` dan baca rincian stack trace lewat `read_logs`.
2. Baca file uji dan implementasi modul target menggunakan `read_file`.
3. Tentukan apakah kegagalan berasal dari bug kode, perubahan kontrak API yang disengaja, atau kondisi race/setup test.
4. Terapkan perbaikan di akar masalah via `edit_file` lalu jalankan ulang `run_tests` dan `validate_project`.

## Tool mapping
- `run_tests`: Mereproduksi kegagalan dan memverifikasi perbaikan.
- `read_file`: Membandingkan ekspektasi test dengan kode aktual.
- `edit_file`: Memperbaiki bug di implementasi atau setup isolasi test yang keliru.

- `browser_action`: Drive real Headless Chromium interactions, screenshots, console, and network assertions.
- `verify_browser`: Run automated browser verification against live routes.
- `background_process`: Boot app servers in background while running integration/E2E suites, then stop cleanly.
- `lsp_diagnostics`: Ensure test suites and mocks strictly match production types.
- `apply_patch`: Repair or expand test assertions minimally without weakening coverage.
- `run_lint`: Ensure test code passes lint rules.

## Verification
- Seluruh test suite kembali lulus pada eksekusi berulang (tidak flaky).

## Failure handling
- Jika test gagal karena dependensi eksternal (misal database PostgreSQL belum berjalan), laporkan sebagai keterbatasan lingkungan secara eksplisit.

## Safety constraints
- DILARANG menyembunyikan kegagalan test dengan `.skip()`, mock palsu untuk hasil produksi, atau melonggarkan assertion keamanan.

## When NOT to use
- Jangan gunakan untuk membuat test suite baru ketika tidak ada kegagalan (gunakan `/test-generation`).
- Jangan gunakan untuk refactoring umum tanpa test yang gagal (gunakan `/refactoring`).

## Best Practices
- Bedakan dengan tegas antara bug nyata di kode produksi, perubahan kontrak yang sah pada test usang, atau masalah determinisme/lingkungan (port, waktu, state bocor antar test).
- Perbaiki akar penyebabnya secara minimal lalu verifikasi ulang suite yang gagal serta suite terkait lainnya.

## Anti-Patterns
- Menghapus, men-skip (`test.skip`), atau melonggarkan assertion keamanan/fungsional untuk membungkam kegagalan test.
- Menebak penyebab kegagalan tanpa membaca seluruh pesan diff assertion dan stack trace.

## Performance Considerations
- Isolasi dan jalankan ulang hanya file/kasus test yang gagal selama investigasi untuk mempercepat umpan balik sebelum verifikasi penuh.

## Checklist
- [ ] Klasifikasi penyebab (bug kode vs test usang vs flakiness lingkungan) terverifikasi dengan bukti.
- [ ] Perbaikan menyasar akar masalah tanpa memalsukan atau melemahkan assertion.
- [ ] Test yang tadinya gagal kini lulus konsisten bersama seluruh suite terkait.

## Examples
- "/test-failure-analysis Cari tahu kenapa assertion migrasi di postgres.test.ts gagal lalu perbaiki"
