---
name: php-laravel-engineering
description: "Build and test PHP 8.x and Laravel applications with FormRequests, Eloquent migrations, queues, and Pest/PHPUnit. Use when developing, debugging, or migrating PHP or Laravel backends."
category: backend
version: 1.0.0
tags: [php, laravel, eloquent, artisan, pest, phpunit]
frameworks: [php, laravel]
tools: [glob_files, read_file, write_file, edit_file, apply_patch, run_command, run_tests, build_project, query_database, check_migrations, inspect_runtime, background_process]
permissions: [READ, WRITE, EXECUTE, DATABASE]
triggers: ["php", "laravel", "artisan", "eloquent", "composer", "phpunit", "pest php"]
dependencies: []
conflicts: []
execution_mode: sequential
verification: ["composer lint/test and php artisan test pass cleanly.", "Migrations run forward and roll back cleanly on isolated DB.", "Zero mass-assignment or raw SQL injection vulnerabilities."]
examples: ["Create a Laravel REST resource with FormRequest validation, policy auth, and Pest tests", "Fix N+1 Eloquent queries in a Laravel reporting endpoint"]
provenance_origin: carmen-builtin
license: MIT
compatibility: "Requires PHP 8.2+, Composer, and Laravel dependencies installed locally or in Docker."
---

## Purpose
Engineer secure, maintainable PHP 8.x and Laravel services with strict validation, safe Eloquent queries, reversible migrations, and automated Pest/PHPUnit coverage.

## When to use
Use when creating, modifying, testing, or debugging PHP or Laravel backend applications, Artisan commands, migrations, or API resources.

## When NOT to use
- Do not use for Node/TypeScript, Python, Go, Rust, Java, or .NET backends.
- Do not use for pure React/Tailwind frontend tasks.

## Required context
- `composer.json`, `routes/api.php`, `app/Models`, `database/migrations`, and `phpunit.xml`.

## Workflow
1. Verify PHP/Composer/Artisan availability with `inspect_runtime`.
2. Define schema migrations (with foreign keys and indexes) and explicit `$fillable` / typed casts on Eloquent models.
3. Validate input via dedicated `FormRequest` classes and authorize access via Laravel `Policy` gates.
4. Eager-load relations (`with(...)`) to eliminate N+1 queries and wrap multi-write actions in `DB::transaction`.
5. Run `php artisan migrate --env=testing` and `php artisan test` (or `vendor/bin/pest`), reporting exact output.

## Tool mapping
- `inspect_runtime`: Check PHP version, extensions, and Composer availability.
- `glob_files` / `read_file`: Survey controllers, models, policies, and migrations.
- `write_file` / `apply_patch`: Create or minimally edit Laravel classes and tests.
- `check_migrations` / `query_database`: Verify migration order and resulting tables.
- `run_command` / `run_tests` / `build_project`: Execute Composer checks and Artisan/PHPUnit tests.
- `background_process`: Run `php artisan serve` for live endpoint smoke testing when needed.

## Best Practices
- Use PHP 8 typed properties/enums, API Resources for response shapes, and queued jobs for slow side effects.
- Keep controllers thin by moving domain operations into focused Action/Service classes.

## Anti-Patterns
- Using `$guarded = []` with raw `$request->all()`.
- Interpolating untrusted input into `DB::raw()` or `whereRaw()`.

## Security Considerations
Enforce CSRF on session routes, Sanctum/token scopes on APIs, policies on every model action, strict MIME/size checks on file uploads, and `APP_DEBUG=false` in production.

## Performance Considerations
Cache config/routes in production, paginate collections, and inspect query counts in tests to prevent N+1 regressions.

## Testing Strategy
Write feature tests covering auth (401/403), validation (422), happy-path CRUD, and migration rollback.

## Verification
- Run `php artisan test` (and `composer validate --strict`).
- Confirm `php artisan migrate:fresh --seed --env=testing` succeeds if DB is configured.

## Checklist
- [ ] FormRequest validation and Policy authorization on every endpoint.
- [ ] Reversible migrations with proper indexes and foreign keys.
- [ ] Pest/PHPUnit suite passes with zero skipped assertions.

## Failure handling
- Inspect `storage/logs/laravel.log` and exact PHPUnit tracebacks; if PHP/Composer is missing in the sandbox, report it honestly without faking test results.

## Safety constraints
- Never commit `.env`, `APP_KEY`, or database credentials; keep test runs on isolated SQLite/PostgreSQL testing configs.

## Examples
- "/php-laravel-engineering Build a Laravel inventory API with Sanctum auth, migrations, and Pest feature tests"
