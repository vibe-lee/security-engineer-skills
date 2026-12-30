---
name: security-questionnaire-draft
description: Draft accurate, evidence-backed answers to customer vendor-security questionnaires (SIG, CAIQ, custom spreadsheets) without overclaiming controls or fabricating certifications. Use when asked to answer buyer security reviews, RFP security sections, or DDQ spreadsheets.
---

# Security questionnaire draft

Speed up customer security reviews with truthful, concise, evidence-linked answers that protect trust and avoid contractual overpromises.

## Inputs

Use the questionnaire questions (pasted list, CSV/table, or RFP section), approved internal security docs/knowledge base, architecture summary, actual certifications/reports available (with valid dates), and known control gaps or roadmap items. Ask only for critical missing facts (hosting region, encryption status, SSO/MFA availability, or active certifications); mark unknowns as `TBD — verify with Security/Legal` instead of guessing.

## Workflow

1. Parse and number every question, grouping duplicates or tightly related items (architecture, encryption, IAM, vulnerability management, IR, privacy, compliance, sub-processors).
2. Match each answer strictly to supplied, verified facts and cite the exact supporting artifact or owner (e.g., SOC 2 report, pentest summary, IR policy, trust center page).
3. Assign a verification tag to every row: `Ready` (backed by supplied evidence), `Needs verification` (likely true but unconfirmed), or `Gap / Exception` (not currently implemented or planned).
4. Write concise, direct buyer-facing answers: answer `Yes` / `No` / `Partial` / `Not applicable` clearly first, then add 1–2 factual sentences explaining **how** the control works.
5. Where a control is partial or missing, describe any real compensating control accurately and avoid promising unapproved delivery dates.
6. Flag sensitive, legal, liability, or SLA questions (breach notification windows, indemnity, custom audit rights, data residency commitments) for Legal/Security leadership review before sending.
7. Produce an internal reviewer checklist listing every `TBD`, `Gap / Exception`, and attachment needed before external submission.

## Decision checks

- Confirm no answer says "Yes" based on planned roadmap items; mark those `No (planned)` or `Partial` with owner verification.
- Verify certification claims match exact scope, standard, and validity—never extrapolate a cloud provider's certification (e.g., AWS SOC 2) to cover your own product.
- Keep customer-facing prose free of internal-only details (secret names, exact firewall rules, unpatched vuln IDs).

## Safety rule

Never fabricate certifications, pen-test dates, encryption claims, compliance statuses, SLAs, or control maturity to win a deal. Do not paste raw secrets, internal credentials, customer PII, or unredacted vulnerability details into questionnaire responses. Do not advise evading vendor due diligence or bypassing security reviews.

## Output and connections

Return a Markdown table or structured Q&A draft (ID, question, status tag, draft customer-facing answer, internal evidence/owner note) plus a pre-send review checklist of `TBD` items, gaps, and Legal flags. No external service is required. Optional tools (spreadsheets, Notion, Confluence, trust-center platforms, SafeBase/Vanta) can supply approved answers. In plain chat, work from pasted questions and internal security notes.
