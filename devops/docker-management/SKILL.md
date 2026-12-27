---
name: docker-management
description: "Mengelola Dockerfile, docker-compose.yml, .dockerignore, healthcheck, serta konfigurasi container non-root yang siap produksi. Gunakan saat mengerjakan tugas terkait docker, dockerfile, docker-compose, container."
category: devops
version: 1.0.0
tags: [docker, container, dockerfile, compose, non-root]
tools: [list_files, read_file, write_file, edit_file, inspect_dependencies, validate_project, run_command, inspect_runtime, background_process, glob_files, git_action, check_migrations]
permissions: [READ, WRITE, EXECUTE]
triggers: [docker, dockerfile, docker-compose, container, image, dockerignore]
dependencies: []
conflicts: []
execution_mode: sequential
verification: [validate_project]
license: MIT
provenance_origin: carmen-builtin
compatibility: "Requires Docker/Compose or reverse-proxy CLI when executing live container/proxy checks."
---

## Purpose
Menyiapkan konfigurasi Docker multi-stage yang ringkas, menggunakan user non-root, mengecualikan file sensitif lewat `.dockerignore`, serta menjaga kesesuaian dependensi dan port dengan aplikasi.

## When to use
Gunakan ketika membuat atau memperbarui `Dockerfile`, `docker-compose.yml`, `.dockerignore`, atau menyiapkan kontainerisasi proyek.

## Required context
- `package.json`, `.env.example`, dan konfigurasi Docker eksisting.

## Workflow
1. Periksa `package.json` (`build`, `start`, dependensi runtime) dan file Docker eksisting dengan `read_file` dan `inspect_dependencies`.
2. Pastikan `Dockerfile` menyalin lockfile/manifest secara deterministik, menjalankan build, memakai user non-root, dan mendefinisikan `HEALTHCHECK`.
3. Pastikan `.dockerignore` mengecualikan `.env`, `node_modules`, `data/*.db`, dan artefak sementara.
4. Validasi hasil dengan `validate_project` (dan jalankan verifikasi build bila daemon Docker tersedia; jika tidak ada, laporkan NOT VERIFIED).

## Tool mapping
- `inspect_dependencies`: Memverifikasi kebutuhan paket build vs runtime.
- `write_file` / `edit_file`: Menyusun `Dockerfile`, `docker-compose.yml`, dan `.dockerignore`.
- `validate_project`: Memastikan tidak ada secret ikut tersimpan.

- `inspect_runtime`: Inspect active container/sandbox isolation, ports, and installed binaries.
- `background_process`: Start healthcheck/preview processes and verify graceful shutdown.
- `glob_files`: Find Dockerfiles, compose manifests, CI workflows, and reverse-proxy configs.
- `git_action`: Inspect repository state and commit/diff hygiene before release steps.
- `check_migrations`: Verify database migration safety prior to deployment.

## Verification
- `Dockerfile` tidak memuat secret hardcoded dan selaras dengan skrip di `package.json`.
- Jika `docker` binary tidak terpasang di host, tandai build image live sebagai NOT VERIFIED.

## Failure handling
- Jangan mengklaim image container berhasil dibangun tanpa menjalankan `docker build` yang nyata.

## Safety constraints
- Container wajib berjalan sebagai non-root dan dilarang meng-COPY file `.env` atau kunci privat ke dalam image.

## When NOT to use
- Jangan gunakan untuk pengembangan fitur aplikasi web tanpa kebutuhan containerisasi (gunakan `/fullstack-development`).
- Jangan gunakan untuk manajemen pipeline CI non-Docker semata (gunakan `/ci-cd-automation`).

## Best Practices
- Gunakan multi-stage build untuk memisahkan build toolchain dari image runtime, jalankan proses sebagai user non-root, tambahkan `HEALTHCHECK`, dan rapikan `.dockerignore`.
- Pin tag base image secara jelas dan jangan pernah menyalin file `.env` atau secret lokal ke layer image.

## Anti-Patterns
- Menjalankan container sebagai `root`, menyalin seluruh `node_modules` atau `.git` ke context build, atau menanamkan API key via `ARG`/`ENV` di `Dockerfile`.

## Performance Considerations
- Urutkan instruksi `COPY package*.json` dan instalasi dependensi sebelum menyalin seluruh source code agar Docker layer cache bekerja optimal dan ukuran image akhir tetap ramping.

## Checklist
- [ ] Multi-stage build, non-root user, dan `HEALTHCHECK` terkonfigurasi.
- [ ] `.dockerignore` mengecualikan `.git`, `.env`, `node_modules`, dan file sementara.
- [ ] Tidak ada secret yang masuk ke layer image.

## Examples
- "/docker-management Buat Dockerfile multi-stage Node 22 non-root dan .dockerignore untuk proyek ini"
