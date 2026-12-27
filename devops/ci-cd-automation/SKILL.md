---
name: ci-cd-automation
description: "Merancang workflow CI/CD GitHub Actions untuk typecheck, lint, test, build, dan pengemasan artefak secara aman. Gunakan saat mengerjakan tugas terkait ci pipeline, cd pipeline, github actions, workflow yaml."
category: devops
version: 1.0.0
tags: [ci, cd, github-actions, pipeline, automation, workflow]
tools: [list_files, read_file, write_file, edit_file, inspect_dependencies, validate_project, inspect_runtime, background_process, glob_files, git_action, check_migrations]
permissions: [READ, WRITE]
triggers: [ci pipeline, cd pipeline, github actions, workflow yaml, otomasi build, gitlab ci]
dependencies: []
conflicts: []
execution_mode: sequential
verification: [validate_project]
license: MIT
provenance_origin: carmen-builtin
compatibility: "Requires Docker/Compose or reverse-proxy CLI when executing live container/proxy checks."
---

## Purpose
Menyusun pipeline CI/CD berbasis `.github/workflows/*.yml` dengan pinned action version, izin token minimal (`permissions`), caching bersih, dan tahapan verifikasi lengkap.

## When to use
Gunakan saat menyiapkan otomatisasi pengujian, linting, build Docker/Web, atau build Android APK pada GitHub Actions.

## Required context
- `package.json`, file workflow `.github/workflows/*` jika ada, dan kebutuhan environment pipeline.

## Workflow
1. Baca `package.json` dan file workflow eksisting menggunakan `list_files` dan `read_file`.
2. Susun langkah CI berurutan: checkout, setup runtime, instalasi deterministik, typecheck/lint, test, dan build.
3. Terapkan prinsip least privilege (`permissions: contents: read`), hindari injeksi ekspresi `${{ github.event... }}` mentah ke `run:`, dan pisahkan rahasia lewat `${{ secrets.* }}`.
4. Simpan YAML melalui `write_file` / `edit_file` dan verifikasi struktur proyek dengan `validate_project`.

## Tool mapping
- `inspect_dependencies`: Memverifikasi versi Node dan skrip NPM yang akan dipanggil CI.
- `write_file` / `edit_file`: Menulis file `.github/workflows/*.yml`.
- `validate_project`: Memastikan tidak ada secret plaintext di workflow.

- `inspect_runtime`: Inspect active container/sandbox isolation, ports, and installed binaries.
- `background_process`: Start healthcheck/preview processes and verify graceful shutdown.
- `glob_files`: Find Dockerfiles, compose manifests, CI workflows, and reverse-proxy configs.
- `git_action`: Inspect repository state and commit/diff hygiene before release steps.
- `check_migrations`: Verify database migration safety prior to deployment.

## Verification
- Seluruh skrip (`npm ci`, `npm test`, `npm run build`) di workflow cocok dengan `package.json`.

## Failure handling
- Jika skrip yang dibutuhkan belum ada di `package.json`, tambahkan atau sesuaikan perintah pipeline sebelum menyimpan.

## Safety constraints
- Jangan mencetak nilai `${{ secrets.* }}` ke log stdout maupun mengekspos token di pull request fork.

## When NOT to use
- Jangan gunakan untuk membangun logika aplikasi frontend/backend (gunakan `/fullstack-development`).
- Jangan gunakan untuk debugging runtime lokal yang tidak berkaitan dengan pipeline CI/CD (gunakan `/error-diagnosis`).

## Best Practices
- Terapkan prinsip least-privilege pada `permissions` GitHub Actions, pin versi action secara aman, gunakan caching dependensi deterministik (`npm ci`), dan pisahkan tahap verifikasi (typecheck, lint, test, build).
- Pastikan rahasia selalu dibaca dari secrets manager CI dan tidak pernah dicetak ke log.

## Anti-Patterns
- Menggunakan `permissions: write-all`, menjalankan skrip tak tepercaya dari fork PR dengan akses secrets, atau melewati test/lint agar pipeline cepat hijau.

## Performance Considerations
- Jalankan job independen secara paralel (mis. lint/typecheck paralel dengan test) dan aktifkan cache dependensi serta `concurrency.cancel-in-progress`.

## Checklist
- [ ] Workflow menjalankan typecheck, lint, test, dan build secara deterministik.
- [ ] Izin token minimal dan tidak ada kebocoran secret ke log CI.
- [ ] Sintaks YAML valid dan selaras dengan skrip di `package.json`.

## Examples
- "/ci-cd-automation Buat workflow GitHub Actions untuk menjalankan typecheck, lint, unit test, dan Vite build"
