# Modernization Plan: Mandatory Security Remediation

**Project**: Photo Album

## Technical Framework

- **Language**: Java 8
- **Framework**: Spring Boot 2.7.18; Spring Framework 5.3.31
- **Build Tool**: Maven
- **Database**: Oracle (H2 for tests)
- **Key Dependencies**: Spring Data JPA, Spring Security, Thymeleaf,
  Oracle JDBC, Commons IO

## Overview

This plan addresses the mandatory security findings reported for Photo Album.
It prioritizes verified dependency vulnerabilities and the reported unsafe
upload finding while preserving the existing photo upload, gallery, and
database behavior.

- Verify assessment advisories against the resolved dependency versions, then
  remediate applicable mandatory CVEs.
- Validate and address the reported file-upload security weakness without
  changing the supported image workflow.
- Build and run the existing tests and rerun security checks before accepting
  remediation.

The supplied assessment contains Java-upgrade findings but no Cloud Readiness
results. The assessment configuration requested Cloud Readiness, but the
generated report has no findings or coverage status for that domain. This is
an evidence gap, not evidence that the application has no cloud-readiness
issues; no cloud remediation can be scoped until a complete result is provided.
No Azure target, infrastructure provisioning, or deployment was requested.

## Migration Impact Summary

| App | Source | Target | Auth | Work |
|-----|--------|--------|------|------|
| Photo Album | Java/Spring, Oracle | Not selected | Unchanged | Security only |

## Assessment Scope and Findings

The source assessment is
`.github/modernize/assessment/reports/report-20261215101422/report.md` and
`report.json`. Its security table reports 64 mandatory items: CWE-434 and 63
CVEs. The CVE identifiers are enumerated in task `001-security`. The report
states that AI-generated security findings may be inaccurate or incomplete;
each advisory and code finding must therefore be verified before remediation
or closure.

The assessment also reports mandatory Java and Spring end-of-support findings.
They belong to the Java-upgrade domain, not the requested security or
Cloud Readiness scope, and are not separate tasks in this plan. If security
remediation requires a runtime or framework upgrade beyond a compatible
patched dependency update, pause and seek approval for that additional scope.

## Security Compliance

**Task**: `001-security` — validate and remediate the mandatory security
findings in the assessment, including CWE-434 in
`PhotoServiceImpl` and `PhotoFileController` and the 63 listed dependency
CVEs. Confirm the affected dependency versions, apply appropriate patched
versions, and verify that upload and photo-serving behavior remains safe and
compatible.

**Requirements**:

- Confirm each reported CVE against the resolved Maven dependency and its
  applicable advisory; record findings that do not apply with supporting
  evidence instead of silently suppressing them.
- For any valid CVE requiring a major-version update, record the affected
  dependency, current and proposed versions, and breaking-change risk.
- Verify the CWE-434 finding against the upload and photo-serving paths. Where
  substantiated, address unsafe file acceptance or delivery while retaining
  the documented image types and size behavior.
- Rerun the dependency security assessment and confirm no verified mandatory
  finding remains unresolved.
- Build the project and run its unit tests; preserve current external behavior.

**Risks and rollback**: Dependency updates may affect framework compatibility,
Oracle persistence, image upload behavior, or existing HTTP contracts. If
acceptance checks fail, revert the affected remediation changes to the last
known-good application state, retain the findings as open, and document any
required owner decision. No cloud resources are changed by this plan.

**Success criteria**: The project builds, unit tests pass, behavior for the
existing photo workflows is preserved, and all applicable mandatory security
findings are fixed or have evidence-backed non-applicability records.

**Skills**:

- Skill Name: validate-cves-and-fix
  - Skill Location: builtin
