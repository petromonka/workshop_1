---
paths:
  - "**/*.csproj"
---

# Backend package upgrades

**Upgrade EF Core together with .NET.** When the .NET major goes up, move `Npgsql.EntityFrameworkCore.PostgreSQL`,
`EFCore.NamingConventions` and `Microsoft.EntityFrameworkCore.Tools` to the matching major in the same change.

A newer C# than EF Core breaks queries at run time with no build warning: C# 14 binds `array.Contains(x)` to
`MemoryExtensions.Contains(ReadOnlySpan<T>, T)`, which EF Core 9 can't translate (500s on Test, Oct 2026). On
EF Core 10 arrays in `Contains` are fine; don't bring back the array-to-list workaround.
