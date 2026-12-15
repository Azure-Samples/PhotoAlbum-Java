# .NET modernization targets

Apply these targets only to .NET projects. Verify framework and hosting
compatibility from project evidence before recommending a change.

## NET-02: Runtime and hosting decision

- **Runtime upgrade:** Evaluate .NET 10 LTS when an upgrade is in scope.
  Verify SDK availability, OS and CPU architecture, framework workloads, API
  and NuGet compatibility, and the hosting platform's support.
- **.NET Framework:** Compare a supported Windows/.NET Framework replatform
  path with modern .NET migration where feasible. Treat Windows-only APIs,
  unsupported application models, and dependency blockers as explicit findings
  rather than assuming a project-file retarget is enough.
- **Replatform only:** Preserve the existing runtime, architecture, and data
  platform where supported. Identify any compatibility change required by the
  destination, including unsupported runtimes, and stop for owner approval
  before expanding scope.
- **Refactor:** Select changes from assessed compatibility or maintainability
  evidence, preserve external contracts and data, and track refactoring
  separately from runtime and hosting work.

Record the proposed TFM and hosting for each application. Any target under
assessment is a candidate, not approval to edit project files or deploy.
