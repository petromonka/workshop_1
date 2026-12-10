# OnboardingFlows

## Flow warnings come from one place

Everything that says "this flow needs attention" uses `FlowWarnings.Build(flow, isCompleted, context)` with the
context from `OnboardingFlowData.LoadWarningContext()`:

- the flows list and flow detail (`warnings` on `OnboardingFlowDto`, via `OnboardingFlowMapper`), which the
  Flows page banner and row icons read on the client;
- the count in Settings -> Flow Responsible Person, through `IOnboardingFlowWarnings.CountFlowsWithWarningsAsync`
  (`Shared/Onboarding/`, implemented by `OnboardingFlowWarningsService`).

Don't count warnings with a separate query. The Settings count once did, skipped one warning kind and showed a
different number from the Flows banner.

If the Employee API directory can't be read, `LoadWarningContext` returns an empty context and flows show
without warnings.
