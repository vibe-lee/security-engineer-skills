---
name: incident-response-playbook
description: Build or execute a security incident response playbook covering triage, severity, containment, evidence preservation, eradication, recovery, stakeholder communications, and post-incident review. Use when asked to draft an IR runbook, coordinate a live security incident, or run a tabletop exercise.
---

# Incident response playbook

Provide a calm, repeatable, evidence-preserving response workflow from initial alert through recovery and lessons learned.

## Inputs

Use the incident type or scenario (phishing, compromised credential, ransomware, data exposure, cloud misconfig, DDoS), affected systems, alert details, on-call roles, notification channels, and known regulatory/customer SLAs. Ask only for critical missing items (active blast radius, incident commander, or legal/privacy contacts); mark unknowns as `TBD` instead of inventing facts or timelines.

## Workflow

1. **Triage and severity:** Verify the alert, define initial scope, assign incident commander and scribe, and set severity (`SEV1`–`SEV4`) based on confidentiality, integrity, availability, and data exposure impact.
2. **Evidence preservation:** Snapshot volatile artifacts, preserve relevant logs, audit trails, and timestamps **before** destructive remediation or wiping affected hosts.
3. **Containment:** Apply reversible, blast-radius-limiting actions first (isolate affected hosts/subnets, revoke suspect sessions/tokens, disable compromised accounts, block malicious indicators, rotate impacted keys).
4. **Eradication and recovery:** Confirm root cause, patch or remove the entry mechanism, rebuild from trusted baselines, restore verified backups, and monitor closely for recurrence.
5. **Communications and escalation:** Draft factual, audience-appropriate updates (internal engineering, leadership, legal/privacy, affected customers, regulators if required by counsel) avoiding speculation.
6. **Decision log and timeline:** Record UTC timestamps, actions taken, owners, hypotheses confirmed/ruled out, and open questions.
7. **Post-incident review:** Outline a blameless PIR covering root cause, detection gaps, response friction, and prioritized preventive actions with owners and due dates.

## Decision checks

- Confirm evidence preservation steps happen before account deletion, instance termination, or log-altering actions whenever safe to do so.
- Separate confirmed facts from hypotheses in every status update.
- Route legal, breach-notification, and regulatory decisions to Legal/Privacy leadership—never declare "no notification required" unilaterally.

## Safety rule

Do not invent incident facts, timelines, root causes, certifications, or legal/compliance conclusions (including breach-notification determinations). Do not log, print, or share raw secrets, session tokens, or unnecessary PII in status updates—redact them. Keep actions strictly defensive; do not prescribe offensive retaliation, hack-back, or bypassing access controls.

## Output and connections

Return a structured Markdown IR playbook or live incident response guide with severity matrix, roles/RACI, phased checklist (triage, preserve, contain, eradicate/recover), comms templates, timeline log template, and PIR outline. No external service is required. Optional tools (PagerDuty, Slack, Jira, SIEM, status pages) can coordinate live response. In plain chat, work from pasted alerts, incident notes, or tabletop scenarios.
