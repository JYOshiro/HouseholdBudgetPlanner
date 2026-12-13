# Household Budget Planner API - Backend

ASP.NET Core Web API backend for managing household finances, expenses, budgets, bills, and savings goals with JWT authentication and Entity Framework Core with PostgreSQL.

## Configuration and secrets

The repository intentionally does not contain database credentials or a JWT signing key. Configure both before starting the API.

From the `backend` directory, set local development values with .NET User Secrets:

```bash
dotnet user-secrets set "ConnectionStrings:DefaultConnection" "Host=localhost;Port=5432;Database=household_budget_dev;Username=YOUR_LOCAL_DB_USER;Password=YOUR_LOCAL_DB_PASSWORD"
dotnet user-secrets set "JwtSettings:Secret" "<random-secret-at-least-32-bytes>"
```

Generate a strong local JWT key with a password manager or a cryptographically secure random generator. User Secrets are local to the development machine and are not committed to Git.

For deployment, provide these keys through the hosting platform's secret/environment-variable store:

- `ConnectionStrings__DefaultConnection`
- `JwtSettings__Secret` (at least 32 bytes)

The application fails at startup if either value is missing or the JWT key is too short. Do not put real values in `appsettings*.json`, source control, logs, or issue reports.

## Prerequisites

- .NET 8.0 SDK
- PostgreSQL 13+ installed and running
- A code editor (Visual Studio, VS Code, etc.)

## Run

```bash
cd backend
dotnet restore
dotnet ef database update
dotnet run
```

Swagger is available at `https://localhost:5001/swagger` when the app is running in Development.
