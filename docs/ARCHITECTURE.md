# BuildOps Architecture

> **Written for:** new engineers joining the BuildOps team.
> **Scope:** what the system is, how the pieces fit together, how it is built and deployed, and what is still incomplete.
> **Status:** reflects the `dev` branch as checked out in this repo. Keep this file in sync when you change structure, auth, config, or deployment.

---

## 1. What BuildOps is

BuildOps is a web application with a user-accounts foundation: sign-up, sign-in, and session handling. The current code covers authentication only. Business features (the "ops" in the name) have not been built yet.

| Layer    | Technology                                                  | Location              |
|----------|-------------------------------------------------------------|-----------------------|
| Frontend | React 19, TypeScript, Vite 7, CSS Modules                   | `frontend/`           |
| Backend  | ASP.NET Core on .NET 10 (Web API controllers), EF Core 10   | `backend/BuildOps.API/` |
| Database | PostgreSQL (via `Npgsql`), snake_case column names          | external, configured via connection string |
| CI/CD    | GitHub Actions on a self-hosted Linux runner                | `.github/workflows/deploy.yml` |

---

## 2. Repository layout

```
buildOps/
├── .github/
│   ├── workflows/deploy.yml        # build + deploy on push to dev
│   └── pull_request_template.md    # PR template (description, type, testing, checklist)
├── backend/
│   └── BuildOps.API/
│       ├── Program.cs              # composition root: DI, auth, CORS, pipeline
│       ├── appsettings.json        # config keys, with placeholder values
│       ├── Data/AppDbContext.cs    # EF Core DbContext
│       ├── Features/
│       │   └── Authentication/     # the only feature so far (vertical slice)
│       │       ├── Controller/     # HTTP endpoints
│       │       ├── Handler/        # business logic (interface in Interfaces/Handler)
│       │       ├── Repository/     # data access (interface in Interfaces/Repository)
│       │       ├── Service/        # token generation (JWT, refresh tokens)
│       │       ├── Models/         # EF entities + JWT config
│       │       └── DTOs/           # request/response shapes
│       ├── Migrations/             # EF Core migrations (generated, do not hand-edit)
│       └── Properties/launchSettings.json
├── frontend/
│   ├── vite.config.ts              # dev server (5173) + /api proxy to the API
│   └── src/
│       ├── main.tsx                # mounts <AuthProvider><App/></AuthProvider>
│       ├── App.tsx                 # routes between SignInPage and TestComponent
│       ├── pages/authentication/   # sign-in UI, auth state, auth API calls
│       └── utils/api/              # shared fetch layer + small query cache
├── README.md                       # currently a placeholder
└── LICENSE
```

**Organisation convention:** the backend is organised by feature (`Features/<Name>/`), with each feature split into Controller, Handler, Repository, Service, Models, and DTOs. New features should follow the same shape.

---

## 3. System context

```
 Browser (React SPA)                                 PostgreSQL
 http://localhost:5173 (dev)                          ▲
        │                                              │ EF Core / Npgsql
        │  same origin in dev: /api/* proxied by Vite  │
        ▼                                              │
 Vite dev proxy ──────────────────────────►  ASP.NET Core API
                      https://localhost:7179            │
                                                        ▼
                                               JWT (HS256), refresh cookie
```

- **Development:** the Vite dev server on `127.0.0.1:5173` serves the SPA and forwards `/api/*` to `https://localhost:7179`. The browser sees one origin, so the refresh cookie works without extra CORS setup.
- **Production (deploy):** the built frontend is rsynced to `/var/www/buildOps/frontend/` and the published API to `/var/www/buildOps/backend/BuildOps.API/`. The API is run by the `webapi.service` systemd unit. How the frontend reaches the API in production (reverse proxy or `VITE_API_BASE_URL`) is **not defined in this repo**. Confirm it on the server before relying on it.

---

## 4. Backend

### 4.1 Request pipeline (`Program.cs`)

In order:

1. **Configuration:** reads `ConnectionStrings:DefaultConnection` and the `Jwt` section.
2. **Database:** `AppDbContext` on Npgsql, with retry on failure (3 retries, 5 s max delay), 30 s command timeout, and snake_case naming.
3. **DI registrations:**
   - `IPasswordHasher<User>`: ASP.NET Identity V3 hasher, 100,000 iterations.
   - `ITokenService` → `JWTTokenService`
   - `IAuthHandler` → `AuthHandler`
   - `IAuthRepository` → `AuthRepository`
4. **Auth:** JWT Bearer with issuer, audience, lifetime, and signing key all validated. `ClockSkew = 0`.
5. **CORS:** a single policy, `AllowSpecificOrigins`, allowing `http://localhost:5173` with credentials.
6. **OpenAPI:** `AddOpenApi()`; Scalar UI is mapped **only in Development**.
7. **Pipeline:** HTTPS redirection → CORS → authentication → authorization → `MapControllers().RequireAuthorization()`.

**Default-deny:** every controller requires authentication unless the action is marked `[AllowAnonymous]`. New endpoints are protected automatically. Public endpoints must opt out explicitly.

### 4.2 Endpoints

All routes are under `/api/auth` (`[Route("api/[controller]")]` on `AuthController`).

| Method | Route            | Auth        | Purpose                                              | Success response |
|--------|------------------|-------------|------------------------------------------------------|------------------|
| GET    | `/api/auth/test` | Bearer JWT  | Smoke test that a token is accepted                  | `200` (empty)    |
| POST   | `/api/auth/logIn`| anonymous   | Sign in with `emailId` + `password`                  | `200` body = access token string; sets `refreshToken` cookie |
| POST   | `/api/auth/refresh` | anonymous | Rotate tokens using the `refreshToken` cookie        | `200` body = new access token; new cookie |
| POST   | `/api/auth/signUp`| anonymous   | Create user, profile, credentials; sign in           | `200` body = access token; sets cookie |

Error responses:
- `400`: validation failed (missing `EmailId`/`Password`, etc.). Returned automatically by `[ApiController]`.
- `401`: bad credentials, or refresh cookie missing/invalid.
- `409`: sign-up with an email or phone number that already exists.

> **Note:** the frontend calls `/api/auth/login` (lowercase) and `/api/auth/logout`. ASP.NET route matching is case-insensitive, so `login` works. **There is no `/logout` endpoint on the backend**, so the frontend's logout call currently fails. See §9.

### 4.3 Layers

- **Controller** (`AuthController`): maps HTTP to handler calls, shapes responses, and sets the refresh cookie. No business logic.
- **Handler** (`AuthHandler`): sign-in, sign-up, and refresh logic. Verifies passwords, builds user records, and opens transactions with retry-aware execution strategies.
- **Repository** (`AuthRepository`): every EF Core query and write. Handlers never touch `DbContext` directly.
- **Service** (`JWTTokenService`): creates HS256 access tokens and random 64-byte refresh tokens.

### 4.4 Authentication design

**Access token**
- JWT, HMAC-SHA256, signed with `Jwt:Secret`.
- Claims: `sub` (user id), `email`, `given_name` (first name), `jti`.
- Lifetime: `Jwt:AccessTokenExpirationMinutes` (default 15).
- Returned in the response **body**. The frontend keeps it **in memory only** (`Store.token`), not in `localStorage`.

**Refresh token**
- 64 random bytes, base64-encoded.
- Sent to the client as an **HttpOnly cookie** named `refreshToken`. Path is `/api/auth/refresh`. `SameSite=Lax`. Lifetime is 7 days (`Jwt:RefreshTokenExpirationDays`).
- Stored in the database as **SHA-512 of the token** (`RefreshTokens.token`), never in plain text.
- On every login, signup, or refresh, all of the user's active refresh tokens are revoked and a new one is issued (**rotation**). This means one active session per user: signing in on a second device signs out the first.

**Passwords**
- Hashed with ASP.NET Identity V3 `PasswordHasher` (PBKDF2), 100,000 iterations. Stored in `user_credentials.password_hash`.

**Frontend token flow** (`frontend/src/utils/api/fetcher.ts`)
1. Every request sends `Authorization: Bearer <token>` if a token is in memory, with `credentials: "include"` so the cookie is sent.
2. On `401`, the fetcher calls `/api/auth/refresh` once (requests are deduplicated), then retries the original request.
3. If refresh fails, the fetcher clears the token and calls `onAuthFailure`.
4. On page load, `AuthProvider` calls refresh to restore the session from the cookie.

### 4.5 Data access

- `AppDbContext` sets unique indexes on `users.email_id` and `users.phone_number`.
- Sign-up and token issuance run inside transactions with `CreateExecutionStrategy()` so they can be retried safely.
- Revocation uses `ExecuteUpdateAsync` (a bulk UPDATE in one statement).

---

## 5. Database

Schema is managed with EF Core migrations in `backend/BuildOps.API/Migrations/`.

| Table              | Entity             | Key                       | Notes |
|--------------------|--------------------|---------------------------|-------|
| `users`            | `User`             | `id` (uuid)               | `email_id` unique, `phone_number` unique, `status`, `created_at`, `deleted_at` (soft delete) |
| `user_profiles`    | `UserProfile`      | `user_id` (1:1 with users)| `first_name` (≤50), `middle_name`, `last_name` (≤100), `modified_on` |
| `user_credentials` | `UserCredential`   | `user_id` (1:1 with users)| `password_hash` (≤100), `modified_on` |
| `refresh_tokens`   | `RefreshToken`     | `id` (uuid)               | `user_id` FK, `token` (SHA-512 base64, ≤200), `expires_at`, `revoked_at`, `created_at` |

Migrations:
1. `20260327173721_initalSetup`: creates the tables.
2. `20260330162329_userUniqueConstraint`: adds the unique indexes on email and phone.

**Naming:** tables and columns use snake_case; C# properties use PascalCase.

**Migrations are not run by the deploy pipeline.** Apply them manually (see §7).

---

## 6. Frontend

### 6.1 Structure

- **`main.tsx`** mounts the app: `StrictMode` → `AuthProvider` → `App`.
- **`App.tsx`** shows:
  - "Logging the user in..." while the session is being restored,
  - `TestComponent` when signed in,
  - `SignInPage` otherwise.
- **`pages/authentication/`**
  - `AuthProvider.tsx`: React context with `user`, `isLoggedIn`, `isUserLogging`, `logIn`, `logOut`, `refreshToken`. Restores the session on load.
  - `AuthApis.ts`: `logInUser`, `logOutUser`, `getRefreshToken`.
  - `signInHandler.ts`: form state and sign-in action for the sign-in page.
  - `SignInPage.tsx` + `signInPage.module.css`: the sign-in UI.
  - `authConfig.ts`: base URL (`VITE_API_BASE_URL`, default empty so the Vite proxy is used), endpoints, and failure handler.
  - `Test/TestComponent.tsx`: a temporary page that calls `/api/auth/test`.
- **`utils/api/`**: a small data layer, not a third-party library.
  - `fetcher.ts`: `Fetcher.Get/Post/Put/Patch/Delete`, token attachment, `401` refresh-and-retry, error parsing (`FetchError`).
  - `store.ts`: in-memory query cache with stale time, GC, invalidation, and the access-token holder.
  - `useFetcher.ts` / `useMutation.ts`: React hooks built on the store.
  - `keys.ts`: stable cache-key serialisation.

### 6.2 Build and tooling

- Scripts: `dev` (Vite), `build` (`tsc -b && vite build`), `lint` (ESLint 9), `preview`.
- Lint config is in `eslint.config.js`. Type checking is strict (`tsconfig.app.json`).

---

## 7. Local development

### Prerequisites
- Node.js 22 (CI uses 22; a local Node 24 also works)
- .NET 10 SDK
- PostgreSQL (local or shared dev instance)

### Backend
```powershell
cd backend/BuildOps.API
dotnet restore
dotnet ef database update          # apply migrations (requires the EF tool: dotnet tool install --global dotnet-ef)
dotnet run                         # uses launchSettings.json → https://localhost:7179 and http://localhost:5082
```

The default `appsettings.json` contains **placeholder values** (`DB_CONNECTION_STRING`, `SUPER_SECRET_KEY`, `EXPIRATION_IN_MINS`). The app will not start correctly until real values are supplied. Use environment variables or `dotnet user-secrets` instead of editing the file:

```powershell
$env:ConnectionStrings__DefaultConnection = "Host=localhost;Port=5432;Database=buildops;Username=...;Password=..."
$env:Jwt__Secret = "<at least 32 random characters>"
$env:Jwt__Issuer = "BuildOps.API"
$env:Jwt__Audience = "BuildOps.UI"
$env:Jwt__AccessTokenExpirationMinutes = "15"
$env:Jwt__RefreshTokenExpirationDays = "7"
```

The first time you run the API on a machine, trust the dev HTTPS certificate: `dotnet dev-certs https --trust`.

Useful URLs in Development:
- API docs (Scalar): http://localhost:5082/scalar/v1

### Frontend
```powershell
cd frontend
npm ci
npm run dev                        # http://127.0.0.1:5173
```

Vite proxies `/api` to `https://localhost:7179`, so the API must be running on that port. The proxy uses `secure: false` to accept the dev certificate.

### Checking that it works
1. `POST /api/auth/signUp` with `{ "emailId", "password", "fullName", "phoneNumber" }`, or use the API docs page.
2. Open http://127.0.0.1:5173, sign in, and press **Test Button** to call `/api/auth/test`.

---

## 8. Build and deployment

### Pipeline: `.github/workflows/deploy.yml`

- **Trigger:** push to `dev`. Only `dev` is wired up, even though `main`, `uat`, and `sandbox` exist on the remote.
- **Runner:** self-hosted, labels `[self-hosted, buildOps-dev]`. Environment: `dev`.
- **Concurrency:** one run per branch; a new push cancels the one in progress.
- **Timeout:** 120 minutes.

Steps:
1. Checkout.
2. Print .NET SDK versions.
3. `dotnet restore` and `dotnet publish -c Release -o ./backend-dist`.
4. Set up Node 22; `npm ci` and `npm run build` in `frontend/`.
5. **Deploy:** `rsync --delete` of `backend-dist/` → `/var/www/buildOps/backend/BuildOps.API/` and `frontend/dist/` → `/var/www/buildOps/frontend/`.
6. `sudo systemctl restart webapi.service`, then `systemctl is-active` to verify.

### Things to know about deployment
- **`rsync --delete` on the API folder** removes any file on the server that is not in the publish output. If real secrets are stored in `appsettings.json` on the server, the next deploy would overwrite them with the placeholder file from the repo. Confirm where production config lives before changing this step.
- **No migration step.** A release that changes the schema needs `dotnet ef database update` (or an equivalent SQL script) run manually against the target database.
- **No tests** run in the pipeline.
- The `dev` environment is the only environment defined in the repo.

---

## 9. Known gaps and risks

These are gaps in the current code. Treat them as backlog items. Each one should be confirmed before you act on it.

| # | Area | Issue | Where |
|---|------|-------|-------|
| 1 | Security | **Refresh tokens are not checked for revocation or expiry.** `RefreshToken.IsValid` is defined but never used. `GetRefreshTokenWithUserByHash` looks up by hash only, so a revoked or expired token still works at `/api/auth/refresh`. | `AuthHandler.RefreshToken`, `AuthRepository.GetRefreshTokenWithUserByHash`, `RefreshToken.cs` |
| 2 | Security | **Deleted and inactive users can still sign in.** `DeletedAt` and `Status` are never checked during login or refresh. | `AuthHandler.LogInAsync`, `AuthRepository.GetUserByEmailId` |
| 3 | Security | **The refresh endpoint returns the request cookies in the 401 body** when the cookie is missing (`new { message = Request.Cookies }`). Return a fixed message instead. | `AuthController.RefreshToken` |
| 4 | Security | `Secure = false` on the refresh cookie. Acceptable for local HTTP, but must be `true` in any HTTPS environment. | `AuthController.SetRefreshTokenCookie` |
| 5 | Security | Dependency warning: `Microsoft.OpenApi` 2.0.0 has a known high-severity advisory (NU1903). | `BuildOps.API.csproj` |
| 6 | Functionality | **Logout is broken.** The frontend calls `GET /api/auth/logout`, which does not exist. The backend also never revokes the refresh token on logout. | `AuthApis.logOutUser`, `AuthController` |
| 7 | Functionality | The frontend `logInUser` stores the token but `AuthProvider` sets a **hard-coded** user (`"testUsername"`). The real name and email are not returned to the client. | `AuthProvider.tsx` |
| 8 | Functionality | Sign-up is not wired into the UI ("Sign up" is a `#` link). A `feature/signup-page` branch exists on the remote. | `SignInPage.tsx` |
| 9 | Functionality | Sign-in and sign-up forms show lorem-ipsum marketing copy and a "Forgot password" link that goes nowhere. | `SignInPage.tsx` |
| 10 | Config | CORS origin is hard-coded to `http://localhost:5173`. Production needs its own origin or same-origin hosting. | `Program.cs` |
| 11 | Config | `appsettings.json` has placeholder values and no environment-specific files. | `appsettings.json` |
| 12 | Ops | Migrations are not applied by CI. | `deploy.yml` |
| 13 | Ops | No automated tests. `TestComponent` is a placeholder page. | — |
| 14 | Ops | Only `dev` deploys. | `deploy.yml` |
| 15 | Docs | `README.md` is a placeholder. `BuildOps.API.http` still references a `/weatherforecast/` route from the template. | `README.md`, `BuildOps.API.http` |
| 16 | Behaviour | Logging in on one device revokes the refresh token on every other device (single active session by design; confirm this is intended). | `AuthHandler.GenerateAccessAndRefreshTokenAsync` |

---

## 10. Conventions for contributors

- **Branches:** work from `dev`. Name feature branches `feature/<short-name>`, following the existing `feature/...` branches.
- **Pull requests:** use `.github/pull_request_template.md`. Fill in description, change type, testing, and checklist.
- **Backend:**
  - Add features under `Features/<Name>/` with the Controller / Handler / Repository / Service / Models / DTOs split.
  - Put each handler and repository behind an interface in `Interfaces/`.
  - Controllers must not contain business logic or touch `DbContext`.
  - Endpoints are protected by default. Add `[AllowAnonymous]` only when needed.
  - Do not edit generated migrations by hand. Create a new migration with `dotnet ef migrations add <Name>`.
- **Frontend:**
  - Use `Fetcher` and the hooks in `utils/api` rather than calling `fetch` directly, so auth refresh and error handling apply.
  - Keep the access token in memory. Do not persist it to `localStorage`.
  - Use CSS Modules for page styles.
- **Secrets:** never commit real connection strings, JWT secrets, or passwords. Use environment variables or user secrets.
- **Commit messages:** the existing history uses short imperative summaries with PR numbers, for example `Feature/cache and api interceptor setup (#16)`.

---

## 11. Glossary

| Term | Meaning in this project |
|------|--------------------------|
| Access token | Short-lived JWT (15 min by default) sent as `Authorization: Bearer`. Held in memory on the client. |
| Refresh token | Long-lived random string (7 days by default) in an HttpOnly cookie. Used only at `/api/auth/refresh`. Stored hashed. |
| Rotation | Every refresh issues a new refresh token and revokes the old ones. |
| Default-deny | All endpoints need auth unless marked `[AllowAnonymous]`. |
| Soft delete | `users.deleted_at` is set instead of removing the row. (Not yet enforced; see §9.) |
| Vertical slice | Each feature folder contains everything it needs, from controller to repository. |

---

## 12. Open questions for the team

- Where do production secrets and the production connection string live, and will `rsync --delete` keep them?
- How does the production frontend reach the API: same origin via reverse proxy, or a separate host with `VITE_API_BASE_URL`?
- Should `main`, `uat`, and `sandbox` have deploy workflows?
- Is one-session-per-user (§9 item 16) intended?
- What is the first real business feature, and which feature folder will it use?
