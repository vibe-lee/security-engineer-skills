---
name: threat-modeling
description: Run STRIDE and data-flow threat modeling on an architecture or feature design to identify assets, trust boundaries, threats, and prioritized mitigations. Use when asked to threat model a system, review security architecture before build, or find design-level attack paths.
---

# Threat modeling

Identify design-level security risks early by mapping data flows, trust boundaries, and STRIDE threats to concrete mitigations.

## Inputs

Use an architecture description, component list, data-flow diagram (or text/Mermaid description), sensitive assets, user roles, external integrations, and deployment environment. Ask only for critical missing items (core assets, external entry points, or trust boundaries); mark unknowns as `TBD` instead of inventing components or controls.

## Workflow

1. Define scope: list the system goal, in-scope components, out-of-scope dependencies, and key security assumptions.
2. Inventory assets and data classification (credentials, PII, financial data, signing keys, tenant data, availability-critical services).
3. Map the data flow: list actors, processes, data stores, data flows, protocols, and every **trust boundary** crossed.
4. Enumerate threats per boundary and component using **STRIDE**: Spoofing, Tampering, Repudiation, Information disclosure, Denial of service, and Elevation of privilege.
5. Score each threat with likelihood, impact, and overall severity (`Critical`, `High`, `Medium`, `Low`), citing the specific data flow or component affected.
6. Recommend concrete mitigations (preventive, detective, and recovery controls), mapping each to an owner or layer and noting residual risk.
7. List open design questions, unverified assumptions, and verification tests needed before launch.

## Decision checks

- Confirm every external entry point, service-to-service hop, and data store crosses or sits inside an explicit trust boundary.
- Ensure mitigations address the root threat rather than relying on security through obscurity or unverified client-side checks.
- Separate existing confirmed controls from proposed controls so reviewers do not assume planned mitigations are already built.

## Safety rule

Do not invent certifications, compliance claims, or unverified security controls. Do not log or echo raw secrets, tokens, or private keys encountered in architecture notes—redact them and advise rotation if exposed. Focus strictly on defensive threat analysis; do not write offensive exploit payloads or instructions to bypass access controls.

## Output and connections

Return a structured Markdown threat model containing scope, asset inventory, text/Mermaid data-flow summary, trust boundaries, prioritized STRIDE threat table, mitigations with residual risk, and open questions. No external service is required. Optional diagram or ticketing tools (Mermaid, Confluence, Notion, Jira) can store or track findings after user review. In plain chat, work from pasted design docs, specs, or bullet notes.
