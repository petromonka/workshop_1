---
paths:
  - ".gitlab-ci.yml"
---

# GitLab CI

The `integration-test` job runs `LeoHR.Server.IntegrationTests` on MRs, `develop` and `master`. It gates the
Production deploy; the Test deploy on `develop` doesn't wait for it, so the MR is the gate there.

- Runners can't run Docker in a job (no dind, no socket mount: both need a runner admin change and hand jobs
  the host), so Postgres is a `postgres:16` job service passed via `LEOHR_TEST_CONNECTION_STRING`.
- `-p:ShouldRunNpmInstall=false`: the SDK image has no Node, and the client `.esproj` would run `npm install`.
- No `retry:` on purpose, so a flaky test isn't hidden.
