# incident-response-playbook

Build or execute a security IR playbook covering triage, containment, evidence preservation, comms, and post-incident review.

## Use it

- "Draft a security incident response playbook for a compromised cloud IAM access key."
- "Walk our on-call team through triage, containment, evidence preservation, and comms for a suspected data exposure."

## Inputs and access

Incident scenario or alert details, affected systems, on-call roles, and known escalation channels help; no external service is required. Optional alerting, ticketing, or SIEM tools (PagerDuty, Slack, Jira) can coordinate live work. In chat, paste alert summaries or tabletop prompts.

## What to provide

Alert or scenario type, affected assets/environments, known timeline, key roles (IC, legal, comms), and whether the incident is active or a tabletop exercise.

## What you get

A structured Markdown playbook or live response guide with severity tiers, phased checklists, evidence-preservation steps, stakeholder comms templates, and a blameless PIR outline.

## How to judge the result

Evidence preservation precedes destructive steps, facts are separated from hypotheses, and legal/notification decisions are routed to counsel.

Read [SKILL.md](SKILL.md) for the complete workflow and decision checks.

## Install

Use the [repository installation guide](../README.md#install-a-skill). Keep this whole folder together; [SKILL.md](SKILL.md) is its entrypoint.

See [examples.md](examples.md) for prompt checks.
