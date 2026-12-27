---
name: bug-fixing
description: "Memperbaiki bug fungsional, syntax, dan kegagalan runtime dengan patch minimal serta verifikasi ulang hingga lulus. Gunakan saat mengerjakan tugas terkait fix bug, perbaiki bug, tidak jalan, rusak."
category: debugging
version: 1.0.0
tags: [fix, bug, patch, repair, debug]
tools: [read_logs, read_file, search_files, edit_file, validate_project, run_tests, build_project, rollback_checkpoint, lsp_diagnostics, lsp_navigate, apply_patch, git_action, run_lint, browser_action]
permissions: [READ, WRITE, EXECUTE]
triggers: [fix bug, perbaiki bug, tidak jalan, rusak, broken feature, repair bug]
dependencies: [error-diagnosis]
conflicts: []
execution_mode: sequential
verification: [validate_project, run_tests]
license: MIT
provenance_origin: carmen-builtin
---

## Purpose
Menyelesaikan bug pada proyek dengan perubahan kode sekecil mungkin yang menyasar akar masalah, lalu membuktikan perbaikan melalui validasi, build, dan pengujian.

## When to use
Gunakan saat ada fitur rusak, error runtime, tombol tidak merespons, atau kegagalan test/build yang perlu diperbaiki segera.

## Required context
- Hasil diagnosis akar masalah, file target, serta status error terakhir.

## Workflow
1. Konfirmasi lokasi pasti bug dengan `read_logs`, `search_files`, dan `read_file`.
2. Terapkan patch terfokus memakai `edit_file` (hindari menulis ulang seluruh file jika tidak diperlukan).
3. Verifikasi perbaikan melalui `validate_project`, `build_project`, dan `run_tests`.
4. Jika muncul error baru selama maksimal 3 siklus perbaikan, evaluasi ulang penyebab atau pulihkan dengan `rollback_checkpoint` sebelum mencoba pendekatan bersih.

## Tool mapping
- `read_file`: Memastikan baris persis sebelum melakukan search-and-replace.
- `edit_file`: Menerapkan patch minimal pada file target.
- `validate_project` / `run_tests` / `build_project`: Membuktikan error benar-benar hilang.
- `rollback_checkpoint`: Pengaman jika patch justru memperburuk kondisi.

- `lsp_diagnostics`: Pull exact compiler/type diagnostics without guessing line numbers.
- `lsp_navigate`: Jump to definitions and call sites to trace root causes accurately.
- `apply_patch`: Apply targeted minimal-diff bug fixes.
- `git_action`: Inspect recent commits, status, and diffs to isolate regressions safely.
- `run_lint`: Verify lint cleanliness after applying fixes.
- `browser_action`: Reproduce and inspect runtime UI errors, console logs, and network failures.

## Verification
- Error awal tidak muncul lagi pada `validate_project` maupun `run_tests` / `build_project`.

- Jalankan perintah verifikasi nyata: `npm run typecheck && npm run lint && npm test`.

## Failure handling
- Hentikan percobaan berulang yang identik bila gagal; baca ulang file terkait atau kembalikan ke checkpoint aman.

## Safety constraints
- Jangan melewati pengujian yang gagal dengan menghapus assertion atau mematikan validasi keamanan.

## When NOT to use
- Jangan gunakan untuk membangun fitur besar baru dari nol (gunakan `/fullstack-development` atau `/code-generation`).
- Jangan gunakan sebelum akar masalah dipahami pada error yang kompleks (gunakan `/error-diagnosis` terlebih dahulu).

## Best Practices
- Reproduksi bug secara konkret, temukan akar masalah (bukan sekadar gejalanya), terapkan patch minimal yang terarah, lalu tambahkan regression test.
- Verifikasi tidak ada efek samping dengan menjalankan typecheck, test terkait, dan build proyek.

## Anti-Patterns
- Membungkus error dengan `try { ... } catch {}` kosong atau menghapus assertion test agar tampak lulus.
- Melakukan refactor besar di luar area bug yang menyulitkan pelacakan regresi.

## Performance Considerations
- Pastikan perbaikan bug tidak memperkenalkan polling berlebihan, memory leak, atau pengulangan I/O pada jalur eksekusi panas.

## Checklist
- [ ] Akar penyebab bug teridentifikasi langsung pada baris kode aktual.
- [ ] Patch bersifat minimal dan tidak merusak perilaku fitur lain.
- [ ] Regression test dan verifikasi proyek lulus seluruhnya.

## Examples
- "/bug-fixing Perbaiki error filter tanggal pada daftar transaksi yang menyebabkan halaman kosong"
