# compliance-gap-check

Map current controls against SOC 2, ISO 27001, GDPR, or HIPAA control themes to identify evidence and remediation gaps.

## Use it

- "Run a SOC 2 readiness gap check against our current access-control, logging, and change-management practices."
- "Map these engineering controls to HIPAA and ISO 27001 themes and list what audit evidence we're missing."

## Inputs and access

Target framework(s), in-scope systems, current control descriptions, and available evidence lists help; no external service is required. Optional GRC tools (Vanta, Drata, Jira, Confluence) can manage evidence collection. In chat, paste policy summaries or control lists.

## What to provide

Framework name, audit scope, current practices, known gaps, and any existing artifacts (access reviews, IR playbooks, pen-test reports).

## What you get

A Markdown gap-assessment table with status labels, missing evidence checklists, prioritized remediation tasks, and open questions for Legal/Compliance/auditors.

## How to judge the result

Unverified controls are labeled `Unknown / Needs evidence`, policies are separated from operating effectiveness, and no formal compliance claim is invented.

Read [SKILL.md](SKILL.md) for the complete workflow and decision checks.

## Install

Use the [repository installation guide](../README.md#install-a-skill). Keep this whole folder together; [SKILL.md](SKILL.md) is its entrypoint.

See [examples.md](examples.md) for prompt checks.
