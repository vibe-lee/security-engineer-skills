---
name: dependency-vuln-triage
description: Triage CVEs, dependency advisories, and SBOM alerts by reachability, exploitability, exposure, and remediation path (upgrade, pin, mitigate, or accept). Use when asked to prioritize Dependabot, Snyk, Trivy, or vulnerability-scanner findings for a project or container image.
---

# Dependency vulnerability triage

Turn noisy vulnerability scanner lists into a prioritized, defensible remediation plan grounded in reachability and real exposure.

## Inputs

Use a vulnerability scan export (Trivy, Snyk, Dependabot, Grype, OSV), SBOM, lockfile diff, CVE IDs, and runtime context (internet-facing vs internal, prod vs dev-only, container vs library). Ask only for critical missing context (whether a package ships to production or how it is invoked); mark unknowns as `TBD` instead of guessing reachability.

## Workflow

1. Deduplicate alerts by package, installed version, CVE/GHSA ID, and affected artifact (app, base image, dev tool).
2. Check severity and threat signals: CVSS, EPSS, KEV (known exploited), public exploit availability, and fixed version availability.
3. Assess **reachability and exposure**: runtime vs build/test-only dependency, whether the vulnerable function/code path is invoked, and whether untrusted input reaches it.
4. Classify each finding into a triage tier (`Fix now`, `Fix next`, `Mitigate / Monitor`, `Accept / Defer`) with clear rationale.
5. Choose the remediation path: direct upgrade, transitive override/pin, base-image rebuild, feature/config mitigation, package replacement, or time-boxed risk acceptance with owner and review date.
6. Flag breaking-change risk for major upgrades and note verification tests (smoke tests, container rescan, lockfile audit).
7. Summarize unresolved items needing code search, vendor advisory confirmation, or formal risk-acceptance sign-off.

## Decision checks

- Do not downgrade a `Critical`/`High` CVE to "not reachable" without evidence from code usage, build graphs, or runtime context.
- Treat KEV-listed or internet-facing unauthenticated vulnerabilities as urgent even if CVSS is not 10.0.
- Separate fixed-available upgrades from no-fix advisories so engineering gets actionable work while security tracks compensating controls.

## Safety rule

Do not invent CVE details, patch versions, EPSS/KEV status, or claim an application is safe/compliant without verifying evidence. Do not log or echo raw registry tokens or private package credentials—redact them. Provide defensive remediation only; do not generate offensive exploit code or proof-of-concept attack payloads to bypass controls.

## Output and connections

Return a Markdown triage report with a prioritized remediation table (package, CVE, exposure, reachability, decision, target action), quick-win upgrades, no-fix compensating controls, and time-boxed acceptance items requiring owner sign-off. No external service is required. Optional scanners (Dependabot, Snyk, Trivy, OSV-Scanner, Jira) can supply alerts or track fixes. In plain chat, work from pasted CSV/JSON/text scan outputs or CVE lists.
