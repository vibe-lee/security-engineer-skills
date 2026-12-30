---
name: privacy-impact-assessment
description: Conduct a DPIA-style privacy impact assessment covering data collection, lawful basis, minimization, retention, sharing, cross-border transfers, security safeguards, and user-rights impact. Use when asked to assess privacy risk for a new feature, vendor, dataset, or AI workflow.
---

# Privacy impact assessment

Identify and mitigate privacy risks before shipping a feature, onboarding a processor, or expanding personal-data collection.

## Inputs

Use a feature or processing description, data categories (identifiers, contact, payment, health, biometrics, behavioral, minors), data subjects, purpose, storage locations, retention schedule, third-party processors/sub-processors, cross-border transfers, and security controls. Ask only for critical missing items (types of personal data, jurisdictions, or third parties); mark unknowns as `TBD` for Privacy/Legal review instead of assuming compliance.

## Workflow

1. Describe the processing activity: purpose, data flow (collect, use, store, share, delete), data subjects, and system owners.
2. Inventory personal and sensitive data categories, checking specifically for special-category data, children's data, or high-risk profiling/automated decisions.
3. Evaluate necessity, proportionality, and **data minimization** (flag fields that are "nice to have" rather than required for the stated purpose).
4. Record **lawful basis** / consent requirements and transparency notices as `Confirmed` (supplied by Legal/Privacy) or `TBD — Legal review required`.
5. Assess **retention and deletion**: backup/log copies, deletion propagation across downstream stores, and anonymization/pseudonymization controls.
6. Review **sharing and cross-border transfers**: vendors/sub-processors, data residency, transfer mechanisms needed (marked for Legal sign-off), and access controls.
7. Evaluate **data-subject rights** readiness (access, export, correction, deletion, objection/opt-out) and identify technical/operational risks with likelihood, severity, and concrete mitigations.

## Decision checks

- Confirm every personal-data field maps to a clear purpose; recommend dropping, hashing, aggregating, or shortening retention for unnecessary fields.
- Separate technical privacy safeguards (encryption, access control, deletion pipelines) from legal determinations (lawful basis, SCCs, regulatory filings).
- Flag high-risk triggers (large-scale sensitive data, minors, automated decision-making, new AI training use) for formal DPO/Legal escalation.

## Safety rule

This skill is not legal advice. Do not invent regulatory certifications, GDPR/CCPA/HIPAA compliance claims, or finalize lawful-basis determinations without Legal/Privacy approval. Do not echo raw personal data, secrets, or sensitive records—use synthetic placeholders or redacted summaries. Keep recommendations strictly defensive and privacy-preserving; do not advise bypassing consent or privacy controls.

## Output and connections

Return a structured Markdown DPIA-style assessment with processing overview, data inventory, minimization and retention table, third-party/transfer notes, user-rights readiness, prioritized privacy risk matrix with mitigations, and open items for Legal/DPO sign-off. No external service is required. Optional privacy/GRC tools (OneTrust, TrustArc, Notion, Confluence) can store assessments. In plain chat, work from pasted PRDs, data schemas, or vendor descriptions.
