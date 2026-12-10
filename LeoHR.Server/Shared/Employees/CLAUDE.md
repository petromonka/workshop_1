# Employees (Employee API)

## The employee list is cached

`EmployeeApiClient.GetAllAsync` returns the whole Employee API list, cached in `IMemoryCache`:

- `employee-api:all`, lifetime `EmployeeApi:CacheExpirationMinutes` (default 60). `EmployeeCacheRefresher`
  refreshes it in the background every half lifetime.
- A stale copy, `employee-api:all:stale`, kept 12 hours. If a fetch fails, the stale copy is served with a
  warning in the log; with no copy at all `GetAllAsync` throws. `GetByIdAsync` reads the same list and returns
  `null` instead of throwing.
- A static semaphore stops concurrent refreshes.

So calling `GetAllAsync` / `GetByIdAsync` several times in one request is cheap. Don't thread an already-fetched
list through services just to save a call.

## `EmployeeLookup` returns active people only

`IEmployeeLookup.GetByIdAsync`, `GetByIdsAsync`, `GetAllActiveAsync` and `SearchIdsByNameAsync` skip leavers.
For history screens that must show leavers' names, use `GetNamesByIdsAsync` or `GetActiveFlagsByIdAsync`.
