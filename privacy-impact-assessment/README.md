# privacy-impact-assessment

Assess data collection, lawful basis, minimization, retention, cross-border transfers, and user-rights impact (DPIA-style).

## Use it

- "Run a DPIA-style privacy impact assessment for our new AI call-transcription feature."
- "Review this analytics schema for data minimization, retention gaps, and cross-border transfer risks."

## Inputs and access

A feature PRD, data schema, data-flow notes, vendor list, and target jurisdictions help; no external service is required. Optional GRC/privacy tools (OneTrust, Confluence, Notion) can archive the finished review. In chat, paste product specs or schemas.

## What to provide

Purpose of processing, data fields and subjects, storage regions, retention periods, third-party processors, and user-rights workflows.

## What you get

A structured Markdown DPIA-style report covering data inventory, minimization, retention, transfers, user-rights readiness, prioritized privacy risks, mitigations, and Legal/DPO sign-off items.

## How to judge the result

Every data field maps to a purpose, legal questions are flagged for Legal/DPO rather than assumed compliant, and sensitive fields are redacted or minimized.

Read [SKILL.md](SKILL.md) for the complete workflow and decision checks.

## Install

Use the [repository installation guide](../README.md#install-a-skill). Keep this whole folder together; [SKILL.md](SKILL.md) is its entrypoint.

See [examples.md](examples.md) for prompt checks.
