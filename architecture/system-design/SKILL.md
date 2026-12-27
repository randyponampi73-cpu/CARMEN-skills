---
name: system-design
description: "Merancang arsitektur sistem end-to-end mencakup komponen, model data, antrean, caching, serta pola degradasi aman (fail-closed). Gunakan saat mengerjakan tugas terkait system design, desain sistem, rancang sistem, blueprint."
category: architecture
version: 1.0.0
tags: [system-design, blueprint, scalability, fault-tolerance, components]
tools: [list_files, read_file, search_files, write_file, update_project_memory, validate_project, glob_files, query_code_index, lsp_navigate, todo_manage, ask_user, spawn_subagent, update_requirement_checklist]
permissions: [READ, WRITE]
triggers: [system design, desain sistem, rancang sistem, blueprint, arsitektur baru]
dependencies: []
conflicts: []
execution_mode: sequential
verification: [validate_project]
license: MIT
provenance_origin: carmen-builtin
---

## Purpose
Menyusun rancangan sistem yang pragmatis dan selaras dengan kemampuan infrastruktur aktual (lokal maupun cloud), menghindari over-engineering serta dependensi fiktif.

## When to use
Gunakan ketika merencanakan aplikasi kompleks baru, memecah layanan besar, atau mendokumentasikan spesifikasi arsitektur sebelum implementasi kode.

## Required context
- Kebutuhan fungsional pengguna, struktur proyek yang ada (`list_files`), serta batasan lingkungan deployment.

## Workflow
1. Inspeksi workspace dan file arsitektur yang sudah ada lewat `list_files` dan `read_file`.
2. Tentukan batas domain, skema data, kontrak API, strategi konkurensi/state, dan mekanisme fallback saat komponen opsional tidak tersedia.
3. Jika diminta menulis spesifikasi (`ARCHITECTURE.md` atau modul kerangka), simpan via `write_file` dan ringkas keputusan inti di `update_project_memory`.
4. Validasi kebersihan proyek lewat `validate_project` bila ada file baru.

## Tool mapping
- `list_files` / `read_file`: Menyelaraskan rancangan baru dengan aset yang sudah tersedia.
- `write_file`: Menulis dokumen desain atau kerangka antarmuka.
- `update_project_memory`: Menyimpan keputusan arsitektur untuk giliran implementasi berikutnya.

- `glob_files`: Map module directories and file counts quickly across large repositories.
- `query_code_index`: Inspect symbol graph, imports, and cross-module dependencies.
- `lsp_navigate`: Follow definitions and references across package boundaries.
- `todo_manage`: Sequence architectural tasks with clear dependencies before editing.
- `ask_user`: Clarify ambiguous trade-offs (persistence, scaling, auth) before committing to a design.
- `spawn_subagent`: Run parallel explorer/reviewer subagents for multi-module assessments.
- `update_requirement_checklist`: Record architectural constraints and verify each has evidence.

## Verification
- Rancangan mencantumkan batasan eksplisit dan tidak bergantung pada layanan eksternal yang tidak tersedia tanpa jalur fallback.

- Jalankan perintah verifikasi nyata: `npm run typecheck && npm run lint && npm run build`.

## Failure handling
- Jika mode Diskusi aktif, sajikan rancangan lengkap dalam teks respons tanpa memodifikasi file workspace.

## Safety constraints
- Jangan mendesain alur yang bergantung pada secret sisi klien atau melewati batas isolasi tenant.

## When NOT to use
- Jangan gunakan untuk memperbaiki bug kecil pada fungsi yang sudah berjalan (gunakan `/bug-fixing`).
- Jangan gunakan untuk menulis tes unit semata tanpa kebutuhan perancangan sistem (gunakan `/test-generation`).

## Best Practices
- Mulai dari kebutuhan fungsional, batas skala, model data inti, kontrak antar-komponen, dan strategi kegagalan/pemulihan.
- Selaraskan desain dengan kemampuan stack dan runtime proyek aktual (mis. PostgreSQL 16+, Express, Vite).

## Anti-Patterns
- Over-engineering dengan microservice, broker pesan, atau infrastruktur tambahan yang tidak dibutuhkan oleh skala dan runtime saat ini.
- Merancang komponen tanpa mendefinisikan batas autentikasi, otorisasi, dan observabilitas.

## Performance Considerations
- Perhitungkan latensi I/O, strategi caching terukur, batasan memori, dan backpressure sejak tahap desain.

## Checklist
- [ ] Diagram/alur komponen, model data, dan batas kepercayaan keamanan terdokumentasi jelas.
- [ ] Trade-off utama dan mode kegagalan (failure modes) tercatat.
- [ ] Desain selaras dengan struktur proyek yang ada tanpa memecah fitur eksisting.

## Examples
- "/system-design Rancang arsitektur sistem antrean job ekspor laporan dengan fallback lokal yang aman"
