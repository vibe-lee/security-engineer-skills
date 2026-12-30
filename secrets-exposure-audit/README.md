# secrets-exposure-audit

Detect hardcoded credentials, keys, and tokens in code, configs, or logs and guide safe rotation and secret-manager migration.

## Use it

- "Triage these secret-scanner alerts from our CI pipeline and build a rotation plan."
- "Audit this Kubernetes manifest and Dockerfile for hardcoded secrets and suggest a Vault migration."

## Inputs and access

Redacted configs, CI YAML, log samples, or scanner alert metadata help; no external service is required. Optional scanners (Gitleaks, TruffleHog, GitHub Secret Scanning) can feed findings. In chat, paste redacted snippets or alert summaries.

## What to provide

File paths, secret types, repo/log visibility, environment (prod vs staging), and whether values may already be committed or deployed.

## What you get

A redacted Markdown audit report with prioritized findings, a safe rotation and containment sequence, secret-manager migration steps, and preventive scanning guardrails.

## How to judge the result

Zero raw secrets are echoed, rotation precedes history cleanup, and log-review steps are included to assess misuse.

Read [SKILL.md](SKILL.md) for the complete workflow and decision checks.

## Install

Use the [repository installation guide](../README.md#install-a-skill). Keep this whole folder together; [SKILL.md](SKILL.md) is its entrypoint.

See [examples.md](examples.md) for prompt checks.
