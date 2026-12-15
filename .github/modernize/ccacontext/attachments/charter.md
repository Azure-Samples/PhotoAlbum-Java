# .NET modernization charter

## Purpose

Assess application evidence first and produce reviewable, application-specific
modernization decisions. Preserve externally visible behavior unless the owner
approves a change. Treat modernization recommendations as proposals, not
authorization to change source code or Azure resources.

## Applicability and intent

- Apply this rulebook to any .NET or .NET Framework application, including .NET
  projects in mixed-language repositories. Do not prescribe language or runtime
  targets for the non-.NET projects.
- Respect the owner's application-specific strategy: replatform, upgrade, or
  refactor. A consistent evidence standard does not mean every application
  must change framework, architecture, or hosting.
- Assess current behavior, target compatibility, and project dependencies.
  Treat unsupported or unassessed checks as gaps, not as clean results.

## Evidence-first workflow

Identify every project and relevant dependency before reporting coverage. For
each analysis domain, distinguish completed, failed, unavailable, and
not-requested checks. Do not interpret missing evidence as zero findings.
Record the tool, target, project scope, and validation evidence used.

Plans must identify ordered work, risks, rollback considerations, and
measurable acceptance criteria. Review and approve a plan before execution.
Do not execute code or infrastructure changes without a separate explicit
request.
