# BuildOps

BuildOps is a finance management application. The goal is to help users track their money, visualise financial metrics, and make better financial decisions.

**Status:** only the account foundation is built (sign-up, sign-in, session handling). No finance features exist yet. We are building them gradually, following the roadmap below.

## Roadmap

Proposed order. Each item is a candidate for its own design and plan before it is built. Scope and order can change. The full list of candidate features (about 170, grouped into 20 areas) is in [docs/FEATURES.md](docs/FEATURES.md).

| # | Feature | What it gives the user | Status |
|---|---------|------------------------|--------|
| 1 | Accounts and sign-in | Secure login and session handling | Done |
| 2 | Money accounts | Track bank, cash, and card balances | Not started |
| 3 | Transactions | Record income and expenses, with categories and dates | Not started |
| 4 | Budgets | Set a monthly limit per category and see progress | Not started |
| 5 | Dashboard and visualisations | Spending by category, monthly trend, net worth | Not started |
| 6 | Financial metrics | Savings rate, net worth, monthly surplus or deficit | Not started |
| 7 | Decision support | "Can I afford this?" check and alerts when a budget is at risk | Not started |
| 8 | Goals | Savings targets with progress | Not started |
| 9 | Recurring items | Bills, subscriptions, and salary that repeat automatically | Not started |
| 10 | Reports and export | Monthly summaries, CSV export | Not started |

Open decisions before the roadmap is firm: who the primary users are (individuals, households, or small businesses), and whether accounts can be shared between users.

- **Backend:** ASP.NET Core (.NET 10) Web API with EF Core and PostgreSQL, in `backend/BuildOps.API/`
- **Frontend:** React 19 + TypeScript + Vite, in `frontend/`
- **CI/CD:** GitHub Actions deploys the `dev` branch to a self-hosted runner (`.github/workflows/deploy.yml`)

For the full picture (architecture, auth design, data model, deployment, and known gaps), read **[docs/ARCHITECTURE.md](docs/ARCHITECTURE.md)**.

## Prerequisites

- .NET 10 SDK
- Node.js 22 (CI uses 22)
- PostgreSQL

## Quick start

### 1. Backend

```powershell
cd backend/BuildOps.API
dotnet restore
dotnet ef database update      # needs: dotnet tool install --global dotnet-ef
dotnet run                     # https://localhost:7179 and http://localhost:5082
```

`appsettings.json` contains placeholder values. Supply real settings through environment variables or `dotnet user-secrets`, not by editing the file:

| Setting | Environment variable |
|---------|----------------------|
| Database connection | `ConnectionStrings__DefaultConnection` |
| JWT signing secret | `Jwt__Secret` |
| JWT issuer / audience | `Jwt__Issuer` / `Jwt__Audience` |
| Access token lifetime (minutes) | `Jwt__AccessTokenExpirationMinutes` |
| Refresh token lifetime (days) | `Jwt__RefreshTokenExpirationDays` |

Trust the local HTTPS dev certificate once with `dotnet dev-certs https --trust`. API docs are at http://localhost:5082/scalar/v1 in Development.

### 2. Frontend

```powershell
cd frontend
npm ci
npm run dev                    # http://127.0.0.1:5173
```

Vite forwards `/api/*` to `https://localhost:7179`, so the API must be running.

## Scripts

| Location | Command | Purpose |
|----------|---------|---------|
| `frontend/` | `npm run dev` | Start the Vite dev server |
| `frontend/` | `npm run build` | Type-check and build to `dist/` |
| `frontend/` | `npm run lint` | Run ESLint |
| `backend/BuildOps.API/` | `dotnet run` | Start the API |
| `backend/BuildOps.API/` | `dotnet publish -c Release -o <dir>` | Publish the API |

## Contributing

- Branch from `dev` and name feature branches `feature/<short-name>`.
- Use the pull request template in `.github/pull_request_template.md`.
- Never commit real connection strings, JWT secrets, or passwords.
- See [docs/ARCHITECTURE.md §10](docs/ARCHITECTURE.md) for code conventions.

## Known issues

The most important items are listed in [docs/ARCHITECTURE.md §9](docs/ARCHITECTURE.md). The highest priority is that refresh tokens are not checked for revocation or expiry, and logout calls an endpoint that does not exist.
