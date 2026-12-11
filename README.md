# Crm

A small customer-relationship API: contacts and payroll records, built with ASP.NET Core (.NET 10), EF Core and PostgreSQL.

## Run it
1. Install the .NET 10 SDK and PostgreSQL.
2. Create a database called `crm` and set the connection string (never commit it; the app stops at startup if it is missing). Or set the `ConnectionStrings__DefaultConnection` environment variable:
   `dotnet user-secrets set "ConnectionStrings:DefaultConnection" "Host=localhost;Database=crm;Username=postgres;Password=..." --project Crm`
3. Apply migrations: `dotnet ef database update --project Crm`
4. Start: `dotnet run --project Crm`

## Endpoints
| Route | Methods |
|-------|---------|
| `/` | GET (health text) |
| `/contact`, `/contact/{id}` | GET, POST, PUT, DELETE |
| `/payroll`, `/payroll/{id}` | GET, POST, PUT, DELETE |

See [ROADMAP.md](ROADMAP.md) for what is planned.
