# Email

## Managers are resolved by Employee API id, not by name

The Employee API returns `managerId` and `hrManagerId`, matching the manager's name itself and leaving the id
empty when the name is ambiguous. LeoHR works with ids only: `ManagerId` / `HrManagerId` flow
`EmployeeJson` -> `ApiEmployee` -> `EmployeeRef`. Names are kept only for display, filters and the promotion's
`HrManager` snapshot; the old name lookups are gone, so don't reintroduce name matching or a LeoHR-side
"exactly one match" check.

`EmailService` resolves the HR manager, project manager and their managers with
`IEmployeeLookup.GetByIdAsync`, which returns **active people only**:

- no id, or a manager who has left -> that role is dropped with a warning
  (`Email {TemplateId} for employee {EmployeeId} is sent without {Role}`);
- if no To recipient is left, the send fails with `BusinessRuleError` (400).

Why ids: with name matching, a renamed manager or a namesake meant emails went out without them.
Known gap, accepted: the Employee API matches on the HR spreadsheet's name, so a renamed manager whose old name
is still in the spreadsheet still gets an empty id.
