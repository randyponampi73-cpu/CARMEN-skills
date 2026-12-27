---
name: dotnet-csharp-engineering
description: "Build and test .NET 8/9 ASP.NET Core minimal APIs, services, EF Core migrations, and xUnit tests in C#. Use when developing, refactoring, or debugging C# or .NET backend projects."
category: backend
version: 1.0.0
tags: [dotnet, csharp, aspnetcore, efcore, xunit, minimal-api]
frameworks: [dotnet, csharp]
tools: [glob_files, read_file, write_file, edit_file, apply_patch, run_command, run_tests, build_project, inspect_runtime, check_migrations, background_process]
permissions: [READ, WRITE, EXECUTE, DATABASE]
triggers: ["dotnet", ".net", "c#", "csharp", "asp.net", "ef core", "xunit", "minimal api"]
dependencies: []
conflicts: []
execution_mode: sequential
verification: ["dotnet build --no-restore and dotnet test pass cleanly.", "EF Core queries use parameterization and AsNoTracking for reads.", "CancellationToken propagated across async I/O."]
examples: ["Scaffold an ASP.NET Core 8 minimal API with EF Core PostgreSQL and xUnit integration tests", "Fix async deadlock and missing CancellationToken propagation in a .NET service"]
provenance_origin: carmen-builtin
license: MIT
compatibility: "Requires .NET SDK 8+ installed locally or in Docker."
---

## Purpose
Deliver clean, strongly typed, async-safe C#/.NET backend services using ASP.NET Core minimal APIs, dependency injection, EF Core, and xUnit.

## When to use
Use when building, refactoring, migrating, or testing .NET/C# APIs, worker services, or EF Core repositories.

## When NOT to use
- Do not use for Node/TypeScript, Python, Go, Rust, Java, or PHP projects.
- Do not use for browser CSS/Tailwind layout tasks.

## Required context
- `.sln` / `.csproj` files, `Program.cs`, `appsettings.json`, EF Core `DbContext`, and test project references.

## Workflow
1. Check installed SDK version with `inspect_runtime` (`dotnet --version`).
2. Configure DI services, typed options validation, nullable reference types, and global exception handling (`ProblemDetails`).
3. Use record DTOs (never expose EF Core entities directly), `AsNoTracking()` for read queries, and explicit `CancellationToken` propagation.
4. Keep EF Core migrations incremental and reversible; use parameterized LINQ queries exclusively.
5. Build and test with `dotnet build` and `dotnet test`; smoke-test endpoints via `background_process` when appropriate.

## Tool mapping
- `inspect_runtime`: Verify .NET SDK and runtime tooling availability.
- `glob_files` / `read_file`: Inspect solution layout, csproj dependencies, and DbContext.
- `write_file` / `apply_patch`: Create or minimally edit C# endpoints, services, and xUnit tests.
- `check_migrations`: Review EF Core migration history and reversibility.
- `run_command` / `run_tests` / `build_project`: Run restore/build/test gates.
- `background_process`: Boot Kestrel for live health/API checks and stop afterward.

## Best Practices
- Enable `<Nullable>enable</Nullable>` and `<TreatWarningsAsErrors>true</TreatWarningsAsErrors>` where feasible.
- Use `IHttpClientFactory` instead of instantiating `HttpClient` per request.

## Anti-Patterns
- Blocking async calls with `.Result` or `.Wait()`.
- Concatenating user strings into `FromSqlRaw`.

## Security Considerations
Enforce authorization policies on mapped endpoints, validate options and request bodies, use Data Protection/secret stores (never hardcode secrets in `appsettings.json`), and require HTTPS redirection behind trusted reverse proxies.

## Performance Considerations
Use `AsNoTracking()` on read-only endpoints, avoid N+1 lazy loading, and prefer streaming `IAsyncEnumerable` for large exports.

## Testing Strategy
Write xUnit unit tests for domain logic and `WebApplicationFactory` integration tests for auth, validation, and status codes.

## Verification
- Run `dotnet build && dotnet test`.
- Report missing SDK honestly if .NET toolchain is unavailable in the current sandbox.

## Checklist
- [ ] Record DTOs separated from EF Core entities.
- [ ] `CancellationToken` passed through async DB/HTTP calls.
- [ ] `dotnet build` and `dotnet test` pass with zero errors.

## Failure handling
- Read exact MSBuild/CS error codes and EF Core migration exceptions before editing; never suppress nullable/security warnings blindly.

## Safety constraints
- Keep connection strings and signing keys in environment variables/user-secrets, never committed to git.

## Examples
- "/dotnet-csharp-engineering Add a minimal API order endpoint with EF Core migration and xUnit tests"
