# .NET modernization policies

## NET-01: .NET compatibility evidence

- Enumerate the complete solution or repository scope before assessment.
- Include a `.NET compatibility evidence` table with one row per solution
  project: project, current TFM, proposed TFM, selected SDK, API/package
  compatibility findings, and evidence status. Include app, library, and test
  projects.
- Include runtime/framework, SDK, API, dependency, configuration, database,
  and hosting evidence relevant to the requested target.
- Report findings by domain and severity. Identify each scanner and its
  supported language coverage.
- Distinguish a completed scan with findings, a completed scan with no
  findings, an incomplete or failed scan, and a domain the tool does not
  support. Never describe unsupported or missing coverage as a clean result.
- Do not infer detailed .NET compatibility findings from a cloud-readiness
  report or from a selected target framework alone.

## NET-03: Dependency evidence

- Inspect direct and transitive dependencies with an ecosystem-appropriate
  NuGet advisory audit. Use a tool that supports the project's package format,
  including `packages.config` if present. Preserve package-to-advisory evidence
  and severity. A successful process exit is not proof of a clean audit.
- Treat a nonzero finding count as open debt until the affected packages are
  updated and the same audit is rerun successfully.
- Do not suppress advisories to make a check pass. Any exception requires an
  owner-approved rationale, scope, and review date.
- For .NET, do not claim complete CVE coverage from a Modernize CLI Security
  domain unless the tool explicitly reports that domain completed for .NET.
  Use and report an independent NuGet audit when appropriate.

## NET-04: Behavioral and operational validation

- Preserve behavior and add or run meaningful behavior tests before and after
  a planned code change. Report exact commands and test counts.
- In-memory tests do not establish provider-specific query, migration, or
  transaction behavior. Use an isolated nonproduction instance of the actual
  database provider for those claims; otherwise report the gap.
- Build and run the relevant test suite after each approved code change.
- Validate performance only against an explicitly authorized nonproduction
  target with representative workloads, response-time and error-rate
  thresholds, and resource/cost guardrails.
- Verify health, startup, error handling, and telemetry behavior in a test
  environment when making reliability claims. Never log credentials,
  connection strings, or personal data.

## NET-05: Approval boundaries

- Generate a plan only when requested. Scope each plan to the intended app and
  its explicit strategy; track runtime upgrades, hosting changes, and
  refactors separately.
- Plans must include ordered tasks, dependencies, risks, rollback notes, and
  verifiable success criteria. Review the plan and applicable skill references
  before execution.
- Stop at the requested phase; require explicit owner approval for execution.
- Do not change cloud resources, deploy, publish reports, or push code without
  explicit owner authorization.
