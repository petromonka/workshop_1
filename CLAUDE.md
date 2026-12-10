# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

LeoHR is an internal web app for HR staff (employee records, promotions, onboarding, activities).
**Frontend:** Angular 21 (`leohr.client/`). **Backend:** ASP.NET Core Web API, .NET 10 / C# 14 (`LeoHR.Server/`).
The user base is tiny — a single company's HR team. **Don't over-engineer:** no high-load caching, no
premature abstraction. Simple, readable code wins.

## Commands

### Full stack (local dev)

```bash
docker-compose up -d          # Postgres (5432) + pgAdmin (8080) for the LeoHR DB
```

Then either open `LeoHR.slnx` in Visual Studio and press F5 (starts backend + Angular dev server + browser),
or run the two sides manually:

```bash
cd LeoHR.Server && dotnet run --launch-profile Test    # backend on https://localhost:7019
cd leohr.client && npm start                            # frontend on https://localhost:5002
```

The Angular dev server proxies `/api` to the backend, `/connect/*` to the identity server, and `/v1` to
TimeTracking (`src/proxy.conf.js`). Run alone (no backend env vars) it proxies `/api` to the deployed test API.

### Backend (`LeoHR.Server/`)

```bash
dotnet build LeoHR.Server/LeoHR.Server.csproj
dotnet format LeoHR.Server/LeoHR.Server.csproj --verify-no-changes --severity warn   # CI enforces this
dotnet ef migrations add <Name> --project LeoHR.Server                               # EF is design-time via LeoHrDbContextFactory
```

Migrations are applied automatically on startup (`db.Database.MigrateAsync()` in `Program.cs`), which also
seeds reference data via `LeoHrSeeder`. `<TreatWarningsAsErrors>`-style analysis is on
(`CodeAnalysisTreatWarningsAsErrors`, `EnforceCodeStyleInBuild`) — a warning fails the build.

```bash
dotnet test LeoHR.Server.IntegrationTests    # starts its own Postgres via Testcontainers (needs Docker)
```

If `LEOHR_TEST_CONNECTION_STRING` is set, `LeoHrApiFactory` uses that database instead of a container (CI does
this; see `.claude/rules/ci.md`).

### Frontend (`leohr.client/`)

```bash
npm install                       # CI uses: npm ci --legacy-peer-deps
npm run lint                      # angular-eslint; template prefer-control-flow is an ERROR
npm run format:check              # prettier (npm run format to fix)
npm run build                     # prod build; add -- --configuration=test for the Test build
npm test                          # Angular @angular/build:unit-test runner — NOTE: there are currently no *.spec.ts files
```

A husky `pre-commit` hook runs `lint-staged` (prettier + `eslint --fix` on staged files).

Backend tests live in `LeoHR.Server.IntegrationTests/` (see above). There are no frontend unit tests yet;
Playwright end-to-end tests are in `e2e/` (see `e2e/README.md`).

## Big-picture architecture

### Two databases, one read-only

| Context | DB | Access |
|---|---|---|
| `LeoHrDbContext` | PostgreSQL (local Docker in dev) | read/write, `UseSnakeCaseNamingConvention`, EF migrations |
| `TimeTrackingDbContext` | external SQL Server (`leobit.database.windows.net`) | **read-only** — `SaveChanges` throws; `NoTracking`; source of employee/time data; needs VPN |

Enum columns use `HasConversion<string>()`, so adding a new enum value (e.g. a Technology track) needs no
migration — see `LeoHR.Server/README.md`.

`LeoHrDbContext.SaveChangesAsync` auto-populates audit fields for entities inheriting `BaseAuditableEntity`
(`CreatedAt/CreatedById/UpdatedAt/UpdatedBy`) — never set these by hand.

### Config & secrets

`appsettings.{Environment}.json` is committed (logging, identity authority, the local LeoHR connection string).
`secrets.{Environment}.json` is **gitignored** and holds the TimeTracking connection string; it is loaded by
`Program.cs` and, at design time, by `LeoHrDbContextFactory`. Copy `secrets.template.json` to
`secrets.Test.json` / `secrets.Production.json`. Environments: **Test** (local dev and the test server) and
**Production**.

### Auth

OIDC against Leobit IdentityServer (`test.identity.leobit.co` / `identity.leobit.co`). Client uses
`angular-oauth2-oidc`; server uses JwtBearer (`AddLeoHRAuthentication`). Two authorization policies:
`Policies.Default` (the default policy) and `Policies.Manage`. Controllers are `[Authorize]`; manage-only
actions add `[Authorize(Policy = nameof(Policies.Manage))]`.

### Personal data (GDPR)

Employee records, promotions, activities and onboarding data are personal data.
- Never log personal fields (names, emails) and never put them in error messages; log ids instead.
- Treat logging, exports and new endpoints as sensitive. Flag any change that widens which roles can see the data.

### Where the detailed rules live

Loaded only when you work on matching files:

- `.claude/rules/backend.md` (`LeoHR.Server/**`): Vertical Slice Architecture rules, Results pattern, dates, paging.
- `.claude/rules/frontend.md` (`leohr.client/**`): NgModule structure, Angular idioms, styling.
- `.claude/rules/dependencies.md` (`*.csproj`): upgrade EF Core together with .NET.
- `.claude/rules/ci.md` (`.gitlab-ci.yml`): the integration-test job.
- Feature notes in `CLAUDE.md` files next to the code (e.g. `LeoHR.Server/Shared/Email/CLAUDE.md`).

### Deployment (GitLab CI, `.gitlab-ci.yml`)

`develop` → build + deploy to Test (automatic). `master` → build + deploy to Production (manual gate).
`dotnet publish` runs the Angular build itself (via the `.esproj` project reference) and emits the SPA into
`wwwroot/`, so a single ASP.NET process serves both the SPA and `/api`, reverse-proxied by Nginx on EC2.
CI fails the build on `dotnet format --verify-no-changes`, and the `integration-test` job gates the Production
deploy (`.claude/rules/ci.md`).
