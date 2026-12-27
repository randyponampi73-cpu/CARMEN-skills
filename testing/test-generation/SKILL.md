---
name: test-generation
description: "Menulis unit test dan integration test nyata berbasis Node test runner atau framework uji proyek tanpa mock palsu untuk logika inti. Gunakan saat mengerjakan tugas terkait buat test, tulis test, tambah pengujian, generate tests."
category: testing
version: 1.0.0
tags: [testing, unit-test, integration-test, assertions, node-test]
tools: [list_files, read_file, search_files, write_file, edit_file, run_tests, validate_project, browser_action, verify_browser, background_process, lsp_diagnostics, apply_patch, run_lint]
permissions: [READ, WRITE, EXECUTE]
triggers: [buat test, tulis test, tambah pengujian, generate tests]
dependencies: []
conflicts: []
execution_mode: sequential
verification: [run_tests, validate_project]
license: MIT
provenance_origin: carmen-builtin
compatibility: "Browser E2E tests require Playwright + Chromium installed in the environment."
---

## Purpose
Menghasilkan test suite yang menguji skenario sukses, batas validasi (edge cases), serta jalur kegagalan nyata atas modul aplikasi sehingga regresi cepat terdeteksi.

## When to use
Gunakan saat pengguna meminta penambahan pengujian otomatis untuk fungsi bisnis, parser, validasi, endpoint API, atau skrip utilitas.

## Required context
- File implementasi target, `package.json` (untuk mengecek skrip `test` yang ada), dan konvensi modul ESM/CommonJS/TS proyek.

## Workflow
1. Inspeksi `package.json` dan file target memakai `read_file` agar test sesuai runtime proyek (`node:test`, `vitest`, atau `tsx --test`).
2. Identifikasi skenario utama: jalur normal, input kosong/tidak valid, batas numerik, serta kondisi error.
3. Tulis file uji (`*.test.mjs` atau `*.test.ts`) lewat `write_file` dan pastikan skrip `"test"` di `package.json` terpasang benar.
4. Jalankan `run_tests` dan perbaiki jika ada kegagalan nyata tanpa melemahkan assertion.

## Tool mapping
- `read_file`: Memahami signature fungsi dan kontrak data aktual.
- `write_file` / `edit_file`: Menulis berkas uji dan mengaktifkan skrip `"test"`.
- `run_tests`: Menjalankan eksekusi test langsung di sandbox.
- `validate_project`: Memastikan struktur proyek tetap valid.

- `browser_action`: Drive real Headless Chromium interactions, screenshots, console, and network assertions.
- `verify_browser`: Run automated browser verification against live routes.
- `background_process`: Boot app servers in background while running integration/E2E suites, then stop cleanly.
- `lsp_diagnostics`: Ensure test suites and mocks strictly match production types.
- `apply_patch`: Repair or expand test assertions minimally without weakening coverage.
- `run_lint`: Ensure test code passes lint rules.

## Verification
- Seluruh kasus uji yang baru dibuat tereksekusi melalui `run_tests` dan lulus 100%.

## Failure handling
- Jika `run_tests` gagal karena modul test runner belum terpasang, sesuaikan memakai `node --test` bawaan Node atau instal dependensi uji dengan persetujuan proyek.

## Safety constraints
- Dilarang menulis test kosong, `assert(true)`, atau melewati assertion kegagalan nyata.

## When NOT to use
- Jangan gunakan untuk eksekusi pasif suite yang sudah ada tanpa menambah kasus uji (gunakan `/test-execution`).
- Jangan gunakan untuk perbaikan tampilan visual murni tanpa kebutuhan tes otomatis (gunakan `/frontend-design`).

## Best Practices
- Tulis pengujian deterministik berbasis runner proyek (`node:test` / `tsx --test`) yang mencakup happy path, edge case, input invalid, error recovery, serta skenario keamanan/isolasi.
- Gunakan database/direktori sementara terisolasi (`os.tmpdir()`) dan bersihkan seluruh resource pada `test.after`.

## Anti-Patterns
- Menulis test yang hanya menguji mock buatan sendiri tanpa mengeksekusi logika produksi yang sebenarnya.
- Bergantung pada jaringan eksternal, jam dinding tak stabil, atau urutan eksekusi antar-test yang saling mencemari state.

## Performance Considerations
- Hindari delay waktu nyata yang panjang di unit test; gunakan server mock lokal di loopback atau timer singkat yang deterministik agar suite berjalan cepat.

## Checklist
- [ ] Kasus uji mencakup jalur sukses, kasus batas, dan penanganan error nyata.
- [ ] Test bersifat deterministik, terisolasi, dan membersihkan state sementara.
- [ ] Seluruh test baru dijalankan dan lulus bersama `npm run typecheck` dan `npm run lint`.

## Examples
- "/test-generation Buat unit test komprehensif untuk modul kalkulasi diskon di lib/pricing.mjs"
