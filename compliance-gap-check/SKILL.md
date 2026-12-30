---
name: compliance-gap-check
description: Map current security and operational controls against SOC 2, ISO 27001, GDPR, or HIPAA control themes to identify evidence gaps, partial implementations, and prioritized remediation tasks. Use when asked for a compliance readiness review, gap assessment, or audit evidence checklist.
---

# Compliance gap check

Create an honest, evidence-grounded readiness map against common security and privacy frameworks before an audit begins.

## Inputs

Use the target framework(s) (SOC 2 Trust Services Criteria, ISO 27001 Annex A themes, GDPR articles/principles, HIPAA safeguards), scope (systems, teams, regions), current policies/controls, and available evidence artifacts. Ask only for critical missing items (target framework, audit scope, or whether evidence exists); mark unverified controls as `Unknown / Needs evidence` instead of assuming implementation.

## Workflow

1. Confirm framework(s), in-scope systems, environments, and organizational boundaries (excluding nothing silently).
2. Group requirements into practical control themes (e.g., access control, change management, vulnerability management, encryption, logging/monitoring, incident response, vendor risk, backup/resilience, privacy/data governance).
3. Map each current control and artifact against the theme using explicit status labels: `Implemented (evidenced)`, `Partial`, `Missing`, `Unknown / Needs evidence`, or `Not applicable (justify)`.
4. Separate **policy existence** (written rule) from **operating effectiveness** (consistent logs, tickets, reviews, configs proving it runs).
5. Identify specific audit evidence needed (access-review records, CI approval history, patch SLAs, IR tabletop notes, encryption configs, DPAs/BAAs) without inventing dates or artifacts.
6. Prioritize remediation gaps by risk, audit impact, and effort (`High`, `Medium`, `Low`), assigning suggested owners and realistic sequencing (quick wins vs multi-sprint work).
7. Summarize assumptions, out-of-scope items, and questions requiring Compliance, Legal, or external-auditor confirmation.

## Decision checks

- Confirm no control is marked `Implemented (evidenced)` unless supporting evidence is explicitly provided or described.
- Distinguish internal readiness assessment from formal audit attestation or legal certification.
- Flag high-impact control themes (MFA, least privilege, logging, backups, vendor contracts) that block audit readiness first.

## Safety rule

Do not invent certifications, claim an organization "is SOC 2/ISO/HIPAA/GDPR compliant," or fabricate audit evidence, dates, or pass statuses. Do not log or echo raw secrets, credentials, or personal data in evidence summaries—redact them. Provide defensive control-remediation guidance only; do not suggest circumventing audits, backdating evidence, or bypassing access controls.

## Output and connections

Return a Markdown gap-assessment report with scope statement, control-theme mapping table (theme, current state, status, evidence needed, gap, priority), prioritized remediation roadmap, and open questions for Legal/Compliance/auditor review. No external service is required. Optional GRC platforms (Vanta, Drata, Tugboat, Jira, Confluence) can track evidence and tasks. In plain chat, work from pasted policy summaries, control matrices, or questionnaires.
