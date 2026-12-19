# REFUNDMANAGER (backend)

The ASP.NET Core API behind [RefundManager](https://github.com/siderilla/refund-manager), the Angular app it feeds (˶ᵔ ᵕ ᵔ˶)

Handles employees, categories, outlays and refund requests, with endpoints for budget, calendar and day summaries used by the dashboard's heatmap and charts.

# Made with

- ASP.NET Core 10 (Web API) + Entity Framework Core
- PostgreSQL via Npgsql
- Swagger / OpenAPI for exploring the endpoints

# Run it

You'll need .NET 10 SDK and a local PostgreSQL. Everything below is run from the backend folder.

**1. Create an empty database** (e.g. `refundmanager_demo` in pgAdmin). Use a dedicated one: see the warning in step 3.

**2. Set your local secrets.** They live in User Secrets on your machine, never in the repo, so on a new PC you have to set them again:

```bash
dotnet user-secrets init
dotnet user-secrets set "ConnectionStrings:DefaultConnection" "Host=localhost;Port=5432;Database=refundmanager_demo;Username=...;Password=..."
dotnet user-secrets set "Jwt:Issuer" "RefundManager"
dotnet user-secrets set "Jwt:Audience" "RefundManagerClient"
```

Plus a random JWT signing key. On macOS/Linux:

```bash
dotnet user-secrets set "Jwt:Key" "$(openssl rand -base64 48)"
```

On Windows (PowerShell):

```powershell
$key = [Convert]::ToBase64String([System.Security.Cryptography.RandomNumberGenerator]::GetBytes(48))
dotnet user-secrets set "Jwt:Key" $key
```

Check with `dotnet user-secrets list`.

**3. (Optional) Demo data.** To get the same employees, categories and outlays as the live demo:

```bash
dotnet user-secrets set "SeedDemoData" "true"
```

> ⚠️ On every startup the seeder **deletes all outlays and refunds** in the database and regenerates them. Only enable it on a database used just for the demo, never on one with data you want to keep.

**4. Trust the dev HTTPS certificate** (once per machine) and start the API:

```bash
dotnet dev-certs https --trust
dotnet run --launch-profile https
```

Migrations are applied automatically on startup, no `dotnet ef database update` needed. The API listens on `https://localhost:7258`, Swagger UI at `/swagger`. Then start the [Angular frontend](https://github.com/siderilla/refund-manager) with `pnpm start`.

CORS defaults to `http://localhost:4200` (see `Cors:AllowedOrigins` in `appsettings.json`). When deploying, override it with an environment variable instead of editing the code, e.g. `Cors__AllowedOrigins__0=https://your-deployed-frontend.example.com`.

# Deploy

Ships with a `Dockerfile` (multi-stage: SDK to publish, ASP.NET runtime to run), so any Docker-based host works — the public demo runs on [Render](https://render.com/). The app applies pending EF Core migrations itself on startup, so there's no manual `dotnet ef database update` step on the deploy target. Configure it with environment variables (no `appsettings.json` edits needed):

```bash
ConnectionStrings__DefaultConnection=Host=...;Port=5432;Database=...;Username=...;Password=...
Jwt__Key=...
Jwt__Issuer=RefundManager
Jwt__Audience=RefundManagerClient
Cors__AllowedOrigins__0=https://your-deployed-frontend.example.com
SeedDemoData=true
```

# Try the demo

**Live at [refund-manager-bz28.netlify.app](https://refund-manager-bz28.netlify.app)** — the frontend above, already pointed at this API.

The 4 seed employees all share the same password: **`Demo2026!`**. Log in from the [frontend](https://github.com/siderilla/refund-manager) with any of these name/surname pairs + that password:

- **Mark White** — HR Manager (can approve/reject refund requests)
- Laura Ross — Analyst
- Sarah Collins — Assistant
- Andrew Smith — Operations Manager

On the public deployment, the `SeedDemoData` setting is turned on (`SeedDemoData=true` as an env var). When it's on, the API makes sure the 4 demo employees/categories exist and keep a usable `Demo2026!` password, and **regenerates the demo expenses/refunds on every startup** with dates relative to the current day — so the dashboard's calendar and charts always have something to show in the current month, however long it's been since the last restart. It's off by default (including in `Development`), so a local `dotnet run` never touches your own test data.

# Security scope

Real password hashing (`PasswordHasher<Employee>`, PBKDF2 under the hood) + JWT bearer auth + server-side role checks on the two sensitive actions (refund approval, creating employees). Deliberately **not** implemented, as a scoping choice for a portfolio project rather than an oversight: login rate-limiting/lockout, 2FA, refresh-token rotation, password complexity rules, audit logging. A real production deployment handling real financial data would need those.

# Troubleshooting

**`ArgumentNullException: Value cannot be null. (Parameter 's')` at `Program.cs` (JWT setup), on the first request**
The JWT secrets are missing on this machine. Set `Jwt:Key`, `Jwt:Issuer` and `Jwt:Audience` (step 2).

**`KeyNotFoundException: The given key 'Office Supplies' was not present in the dictionary` in `DemoDataSeeder`**
The seeder ran on a database that already had categories with different names. Point the connection string to an empty database (step 1) and restart.

**`Failed executing DbCommand ... FROM "__EFMigrationsHistory"` on the very first run**
Expected on an empty database: the history table doesn't exist yet and EF creates it right after. Not an error.

**`warning NU1903: Package 'Microsoft.Bcl.Cryptography' ... has a known high severity vulnerability`**
A vulnerable transitive package. Find it with `dotnet list package --vulnerable --include-transitive`, then pin a fixed version, e.g. `dotnet add package Microsoft.Bcl.Cryptography --version 10.0.16`.

Enjoy ⋆｡°✩
