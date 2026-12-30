# dependency-vuln-triage

Triage CVEs and SBOM alerts by reachability, exploitability, exposure, and remediation path (upgrade, pin, mitigate, or accept).

## Use it

- "Prioritize these 25 Trivy container alerts by internet exposure, reachability, and upgrade path."
- "Help us decide which Dependabot CVEs to fix this sprint vs mitigate or defer with rationale."

## Inputs and access

A scan export (Trivy, Snyk, Dependabot, Grype, OSV), SBOM, or CVE list plus basic runtime context helps; no external service is required. Optional ticketing or scanner integrations can track remediation. In chat, paste scan outputs or lockfile snippets.

## What to provide

Affected packages and versions, CVE/GHSA IDs, whether the service is internet-facing, dev vs runtime scope, and any known constraints on upgrading.

## What you get

A prioritized Markdown triage report grouping findings into `Fix now`, `Fix next`, `Mitigate / Monitor`, and `Accept / Defer`, with concrete remediation steps and owner sign-off items.

## How to judge the result

Reachability claims cite evidence (or are marked `TBD`), breaking changes are flagged, and risk acceptances are time-boxed with owners.

Read [SKILL.md](SKILL.md) for the complete workflow and decision checks.

## Install

Use the [repository installation guide](../README.md#install-a-skill). Keep this whole folder together; [SKILL.md](SKILL.md) is its entrypoint.

See [examples.md](examples.md) for prompt checks.
