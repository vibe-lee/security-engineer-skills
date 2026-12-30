# threat-modeling

Run STRIDE and data-flow threat modeling on an architecture or feature design to identify assets, trust boundaries, threats, and prioritized mitigations.

## Use it

- "Threat model our new webhook ingestion service using STRIDE before we start building."
- "Review this multi-tenant file upload design for trust boundaries, data flows, and top security risks."

## Inputs and access

An architecture overview, component list, data flows, sensitive assets, and deployment context help; no external service is required. Optional diagram or issue-tracker tools (Mermaid, Jira, Confluence, Notion) can track mitigations after review. In chat, paste design docs or bullet notes.

## What to provide

System purpose, key actors, data stores, external integrations, protocols, data sensitivity, and any existing security controls.

## What you get

A structured Markdown threat model with scope, assets, trust boundaries, a prioritized STRIDE threat table, concrete mitigations, residual risks, and open questions.

## How to judge the result

Every external entry point and trust boundary is covered, proposed controls are distinguished from existing ones, and threats map to specific mitigations.

Read [SKILL.md](SKILL.md) for the complete workflow and decision checks.

## Install

Use the [repository installation guide](../README.md#install-a-skill). Keep this whole folder together; [SKILL.md](SKILL.md) is its entrypoint.

See [examples.md](examples.md) for prompt checks.
