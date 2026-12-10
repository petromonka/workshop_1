---
paths:
  - "LeoHR.Server/**"
  - "LeoHR.Server.IntegrationTests/**"
---

# LeoHR backend — Architecture Rules

Backend follows **Vertical Slice Architecture (VSA)** with plain controllers and **one service per feature**. No MediatR, no FluentValidation (use `DataAnnotations`), no CQRS, no per-use-case handler classes, no repository pattern.

See `LeoHR.Server/README.md` for the full guide and rationale.

## Folder layout

```
LeoHR.Server/
  Features/<FeatureName>/        ← one folder per business feature
    <FeatureName>Controller.cs    ← thin controller, one action per use case
    I<FeatureName>Service.cs      ← service interface
    <FeatureName>Service.cs       ← service impl, many methods
    Dto/                          ← feature-specific DTOs
  Shared/                         ← everything cross-feature: shared services (DbContexts, auth, email, toggles) AND passive types (DTOs, enums, constants)
  Models/Entities/                ← EF Core entities (shared across slices)
  Program.cs
```

## Rules

1. **One feature = one folder** under `Features/`: controller, `I<Feature>Service`, `<Feature>Service`, `Dto/`. A new use case is a new method on that service, not a new class.
2. **Thin controllers:** one action = one service call, no business logic. Validate DTOs with `DataAnnotations`.
3. **Slices never reference each other** — not directly, and not through a `Shared/` interface resolved to another slice's main service.
   - Read another slice's tables straight from `LeoHrDbContext` (`.AsNoTracking()` unless attached to an entity you save).
   - Write only your own entities. A write to another slice goes through a `Shared/` interface on a dedicated `<Purpose>Service` in the owning slice (e.g. `IPromotionActivities` → `PromotionActivitiesService`); wrap both saves in a transaction when they must land together.
   - Fix a violation in the MR that meets it.
4. **`Shared/`** holds cross-cutting infra (DbContexts, email, auth, Employee API) and types used by 2+ slices. Entities live in `Models/Entities/`.
5. **Register in `Program.cs`** as `AddScoped<IXxx, XxxService>()`. Never forward a `Shared/` interface with `GetRequiredService<…Service>()`.
6. **Results, not exceptions:** services return `Result`/`Result<T>`; controllers call `.ToActionResult()`.
   - Status codes come from `ResultExtensions.DetermineStatusCode`. Every duplicate-resource failure is a
     `DuplicateResourceError` → 409 (`errorCode: DUPLICATE_RESOURCE`) on every endpoint; any other broken
     business rule is `BusinessRuleError` → 400. Rules that only look like duplicates (`OverallActiveSubmittedOnce`,
     `AlreadyCompletedInLevel`) stay 400. Don't add a separate conflict/in-use error class for 409.
7. **Audited entities inherit `BaseAuditableEntity`**; never set its fields by hand.
8. **Comments:** one line for a non-obvious *why*. Never describe UI behaviour.
9. **HR-editable seed data** goes in raw SQL in a migration's `Up()`, not `HasData` (a later seed change overwrites HR's edits). `HasData` is only for read-only lists.
10. **API dates are UTC `DateTime`:** every date in a response is a `DateTime` in UTC (ISO 8601 with `Z`); the client converts it to local time for display. Don't return `DateOnly`.
    - **"Today" in server filters comes from the browser.** When the server filters or counts relative to today
      (Overdue, Due today), the client sends its local date as `today=yyyy-MM-dd`; the server falls back to
      `DateOnly.FromDateTime(DateTime.UtcNow)` only when it's missing (e.g. `OnboardingTaskFilterModel.Today`).
      The row pills are computed from the browser's date, so server UTC would disagree with them between about
      00:00 and 03:00 Kyiv time.
11. **List endpoints are paged:** take a filter model derived from `BaseFilterModel` (`PageNumber`, `PageSize`) `[FromQuery]` and return `PagedResult<T>` (`Shared/Models/Filter/`). Never return a bare `List<T>`.
