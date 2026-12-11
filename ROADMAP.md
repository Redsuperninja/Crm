# Roadmap

One item = one branch = one small PR. Items are scheduled one per day.

| # | Branch | What |
|---|--------|------|
| 1 done | `docs/project-setup` | CONTRIBUTING, README, this roadmap |
| 2 done | `fix/config-secrets` | Take the DB password out of `appsettings.Development.json` (user-secrets / env var); fix `.gitignore` |
| 3 | `fix/repositories` | Real `Update`/`Delete` (404 when missing), async methods, proper status codes |
| 4 | `feat/validation-dtos` | Request DTOs with validation (email format, required names, salary >= 0) |
| 5 | `feat/tests` | xUnit test project: repositories (in-memory/SQLite) and controllers |
| 6 | `feat/companies-deals-notes` | Company, Deal and Note entities linked to Contact, with migration |
| 7 | `feat/ci-docker` | GitHub Actions build+test, Dockerfile and compose with Postgres |
| 8 | `feat/auth` | Login and per-route authorisation; Payroll restricted |

## Known issues found on review
- A dev DB password is committed in `Crm/appsettings.Development.json` (item 2; rotate it, it stays in git history).
- `Update` saves the body without checking `id` matches or exists; `Delete` of a missing row throws.
- Controllers return `void`/null, so clients get 200 for everything.
- No auth, so Payroll (salaries) is open to anyone who can reach the API.
- No tests, README or CI.
