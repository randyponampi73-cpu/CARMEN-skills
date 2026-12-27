---
name: code-review
description: "Meninjau kualitas kode, kebenaran logika, tepi kasus, dan kepatuhan standar arsitektur sebelum perubahan dirilis. Gunakan saat mengerjakan tugas terkait review, tinjau, periksa kode, audit kode."
category: development
version: 1.0.0
tags: [review, quality, maintainability, bugs, typescript]
tools: [list_files, read_file, search_files, workspace_diff, validate_project, run_tests, glob_files, apply_patch, delete_file, install_dependencies, lsp_diagnostics, run_lint, todo_manage, update_requirement_checklist]
permissions: [READ, EXECUTE]
triggers: [review, tinjau, periksa kode, audit kode, code review]
dependencies: []
conflicts: []
execution_mode: parallel-safe
verification: [validate_project]
license: MIT
provenance_origin: carmen-builtin
---

## Purpose
Menyediakan tinjauan kode objektif berbasis pembacaan file aktual dan diff untuk menemukan bug logika, penanganan error yang hilang, regresi API, atau duplikasi kode.

## When to use
Gunakan ketika pengguna meminta peninjauan perubahan, inspeksi kualitas kode modul tertentu, atau pemeriksaan sebelum build/deploy.

## Required context
- Target file atau `workspace_diff` untuk melihat perubahan terbaru.
- Konteks test suite dan error runtime jika tersedia.

## Workflow
1. Periksa ringkasan perubahan dengan `workspace_diff` dan daftar file melalui `list_files`.
2. Baca file target secara menyeluruh dengan `read_file` dan telusuri referensi pemanggil via `search_files`.
3. Evaluasi kebenaran logika, validasi input, penanganan error async, tipe data, dan kepatuhan keamanan.
4. Jalankan `validate_project` dan `run_tests` bila tersedia untuk melengkapi temuan dengan bukti objektif.
5. Laporkan temuan terurut berdasarkan tingkat keparahan lengkap dengan file, baris, dan rekomendasi perbaikan konkret.

## Tool mapping
- `workspace_diff`: Mengidentifikasi file yang ditambah, diubah, atau dihapus.
- `read_file`: Membaca implementasi lengkap sebelum memberi komentar.
- `search_files`: Melacak seluruh pemanggil fungsi dan kontrak terkait.
- `validate_project`: Memverifikasi integritas umum proyek.
- `run_tests`: Memastikan regresi teruji.

- `glob_files`: Survey project structure quickly before designing edits.
- `apply_patch`: Prefer compact targeted patches over rewriting existing files.
- `delete_file`: Remove obsolete scratch or dead files explicitly when safe and requested.
- `install_dependencies`: Install missing packages before building or running tests.
- `lsp_diagnostics`: Validate TypeScript symbols and imports right after edits.
- `run_lint`: Run ESLint/project linter before claiming completion.
- `todo_manage`: Track multi-step implementation progress cleanly.
- `update_requirement_checklist`: Verify every user requirement has concrete evidence.

## Verification
- Setiap temuan menyertakan referensi path file dan nomor baris atau blok kode aktual.
- Status `validate_project` dilaporkan akurat sesuai hasil tool.

## Failure handling
- Jika file target tidak ditemukan, tampilkan daftar file terdekat via `list_files` sebelum menyimpulkan.

## Safety constraints
- Mode tinjauan tidak boleh menghapus atau menimpa kode tanpa persetujuan pengguna.
- Jangan mengeklaim pengujian lulus jika `run_tests` tidak dijalankan.

## When NOT to use
- Jangan gunakan untuk menulis fitur baru dari awal (gunakan `/code-generation` atau `/fullstack-development`).
- Jangan gunakan untuk pengujian browser E2E otomatis (gunakan `/e2e-testing`).

## Best Practices
- Fokus pada kebenaran logika, edge case, keamanan (auth/input/XSS/SQLi/SSRF), manajemen error, konkurensi, dan keterawatan jangka panjang.
- Sajikan setiap temuan dengan tingkat keparahan, path file + nomor baris, dampak konkret, dan saran perbaikan presisi.

## Anti-Patterns
- Terjebak pada komentar gaya penulisan sepele sambil melewatkan bug logika, celah keamanan, atau kebocoran resource.
- Melaporkan temuan yang tidak diverifikasi langsung pada isi kode.

## Performance Considerations
- Periksa pola mahal pada diff: query dalam loop, re-render tidak perlu, alokasi buffer tanpa batas, atau listener yang tidak dibersihkan.

## Checklist
- [ ] Logika inti, edge case, error handling, dan keamanan telah diperiksa langsung pada kode.
- [ ] Seluruh temuan diklasifikasikan berdasarkan tingkat keparahan dengan bukti baris kode.
- [ ] Kompatibilitas backward dan kecukupan test telah dievaluasi.

## Examples
- "/code-review Tinjau seluruh perubahan API di server dan komponen form utama"
