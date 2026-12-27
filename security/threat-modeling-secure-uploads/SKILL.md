---
name: threat-modeling-secure-uploads
description: "STRIDE threat modeling, secure file/archive upload handling (magic-byte MIME checks, ZIP Slip & decompression bomb limits), and secret vault hygiene. Use when working with threat model, stride, file upload, zip slip."
category: security
version: 1.0.0
tags: [threat-modeling, stride, file-upload, zip-slip, secrets]
frameworks: [nodejs, typescript]
tools: [list_files, read_file, search_files, write_file, edit_file, run_tests, query_code_index, lsp_navigate, git_action, run_lint, spawn_subagent]
permissions: [READ, WRITE, EXECUTE]
triggers: ["threat model", "stride", "file upload", "zip slip", "zip bomb", "secret vault", "encryption"]
dependencies: []
conflicts: []
execution_mode: sequential
verification: ["Upload byte limits, extension allowlists, and safe filenames enforced.", "ZIP imports block traversal, symlinks, nested archives, and decompression bombs.", "Secrets encrypted with AES-256-GCM and scrubbed from logs."]
examples: ["Threat-model and harden skill ZIP importer against ZIP Slip and bombs", "Audit AES-GCM secret vault key handling and log scrubbing"]
provenance_origin: carmen-builtin
source_repos: ["agentskills/agentskills"]
license: MIT
researched_at: 2026-11-28
---

## Purpose
Systematically enumerate attack surfaces with STRIDE and harden file uploads, archive extraction, and encrypted secret storage against abuse.

## When to use
Use when adding file/ZIP import/export features, designing secret vaults, or conducting pre-release threat reviews.

## Required context
Inspect upload routes, ZIP extraction utilities, encryption helpers, and storage paths.

## Workflow
1. Map assets, trust boundaries, entrypoints, and STRIDE threats (Spoofing, Tampering, Repudiation, Info Disclosure, DoS, Elevation of Privilege).
2. For uploads: enforce max byte size, strict extension + magic-byte content validation, randomized storage filenames, and non-executable storage.
3. For ZIP/tar imports: reject absolute paths, `..` traversal (ZIP Slip), symlinks, nested archives, excessive file count, and high compression ratio (ZIP bombs).
4. For secrets: encrypt at rest with authenticated encryption (`AES-256-GCM`) with unique IVs, fail closed when master key is missing, and scrub secrets from logs/errors.
5. Verify every threat mitigation with negative test cases.

## Tool mapping
- `list_files`: Locate ZIP import/export handlers, file upload routes, and encryption vault modules.
- `read_file`: Audit ZIP Slip checks, symlink rejection, compression-bomb caps, and AES-GCM key rotation.
- `search_files`: Find archive extractors, raw body parsers, and secret encryption/decryption call sites.
- `write_file`: Add adversarial ZIP bomb/symlink/traversal tests and vault key-rotation tests.
- `edit_file`: Enforce strict pre-auth body limits, post-auth upload caps, and safe archive extraction.
- `run_tests`: Run adversarial upload, vault encryption, and API integration tests.

- `query_code_index`: Trace untrusted input sources across auth, upload, query, and SSRF sinks.
- `lsp_navigate`: Follow middleware enforcement and role checks across all route files.
- `git_action`: Check diffs and history boundaries to ensure no secret files are staged.
- `run_lint`: Run static checks and security lint rules after hardening.
- `spawn_subagent`: Run isolated adversarial review checks in a separate context.

## Best Practices
- Serve user-uploaded files with `Content-Disposition: attachment` and `X-Content-Type-Options: nosniff` (or on a separate sandboxed origin).
- Never include uploaded filenames unsanitized in shell commands or HTTP `Content-Disposition` headers.
- Rotate encryption keys with versioned ciphertext prefixes.

## Anti-Patterns
- Trusting client-supplied `Content-Type` header alone for upload validation.
- Extracting ZIP archives directly to disk with `unzip` before inspecting every entry header.
- Logging decrypted API keys or full environment dumps on error.

## Security Considerations
Enforce hard caps on both compressed upload size AND cumulative uncompressed bytes during archive parsing.

## Performance Considerations
Stream large uploads with byte-counter aborts so oversized payloads terminate early before exhausting RAM.

## Testing Strategy
Test ZIP Slip (`../../etc/passwd`), oversized archive, nested `.zip`, and invalid MIME payloads.

## Verification
- Upload byte limits, extension allowlists, and safe filenames enforced.
- ZIP imports block traversal, symlinks, nested archives, and decompression bombs.
- Secrets encrypted with AES-256-GCM and scrubbed from logs.

- Run concrete verification: `npm run test:security`.

## Checklist
- [ ] Upload byte limits, extension allowlists, and safe filenames enforced.
- [ ] ZIP imports block traversal, symlinks, nested archives, and decompression bombs.
- [ ] Secrets encrypted with AES-256-GCM and scrubbed from logs.

## Failure handling
- When hardening breaks a legitimate flow, inspect the exact rejected header, token claim, or policy rule — narrow the exception safely instead of disabling the security control.

## Safety constraints
- Preserve sandbox isolation, strict SSRF/CSRF/XSS/SQLi defenses, constant-time secret comparison, fail-closed auth defaults, and redacted logging across every fix.

## Examples
- Threat-model and harden skill ZIP importer against ZIP Slip and bombs
- Audit AES-GCM secret vault key handling and log scrubbing

```ts
if (entryName.startsWith('/') || entryName.includes('\\') || entryName.split('/').includes('..')) {
  throw new Error('Blocked unsafe archive entry path');
}
```

## When NOT to use
- Do not use for general non-security feature scaffolding.
- Do not use solely for SQL query indexing (use `/sql-optimization`).
