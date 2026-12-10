# EmployeeActivities

## `CarriedFromPromotionId` means two different things

`EmployeeActivityEntity.CarriedFromPromotionId` is set by two writers in `PromotionActivitiesService`, and the
code comments ("exclude carry-over clones") only describe the first:

- **Carry-over clone.** `AddCarryOverAsync` copies surplus points onto the next promotion as a new row, always
  `Approved`.
- **Adopted pending activity.** `AdoptOrphanedAsync` moves an employee's `SelfReported` activity from a
  finished promotion to the new one and sets the flag too, so it shows as carried on the promotion page
  (`PromotionMapper` maps `IsCarriedOver` from the flag).

So:

- Reads that filter `CarriedFromPromotionId == null` (the employee's own list in `EmployeeActivitiesService`,
  `EmployeeActivityData`) also hide adopted activities.
- To tell clones apart, check the status as well: a clone is never `SelfReported` or `Planned`.
- Don't block write paths on the flag alone; that blocks adopted activities too. `RevertApprovalAsync` does
  exactly this today (`CarriedOverNotRevertible`), so an adopted activity that was later approved can't be
  reverted. Open question for the PO.
- If a write turns an adopted activity back into an editable one, clear the flag.

Seen 2026-10-16: an agent that trusted the "exclude carry-over clones" comments refused to change an adopted
activity; the version that cleared the flag was right.
