# Contributing

ASP.NET Core Web API (.NET 10), EF Core, PostgreSQL. Code is under `Crm/`, tests under `Crm.Tests/`.

## Rules
- Never commit secrets or connection strings with passwords. Use user-secrets or environment variables.
- Payroll data is sensitive: do not log salaries, and keep the endpoints Admin-only.
- One roadmap item per branch (`feat/`, `fix/`, `docs/`, `chore/`), under about 400 changed lines. Changes reach `main` by pull request.
- Update README and ROADMAP in the same branch as the code.

## Commands
- Build: `dotnet build Crm.slnx`
- Test: `dotnet test Crm.slnx`
- Migration: `dotnet ef migrations add <Name> --project Crm`
