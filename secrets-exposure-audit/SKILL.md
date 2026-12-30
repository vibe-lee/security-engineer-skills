---
name: secrets-exposure-audit
description: Detect hardcoded credentials, API keys, private keys, and tokens in code, configs, CI pipelines, or logs, and guide safe rotation and secret-manager migration. Use when asked to audit for leaked secrets, triage a secret-scanner alert, or plan credential rotation.
---

# Secrets exposure audit

Find exposed credentials safely, contain the blast radius, rotate them cleanly, and move secrets into managed storage without re-exposing values.

## Inputs

Use redacted code snippets, config files, CI/CD YAML, log samples, or secret-scanner alert metadata (rule name, file path, commit hash, line number). Ask only for critical missing items (whether the credential is live/production, repo visibility, and secret owner); mark unknowns as `TBD` instead of guessing.

## Workflow

1. Identify potential secrets across source code, `.env` files, IaC/Helm/Dockerfiles, CI workflows, build artifacts, client bundles, and logs.
2. Classify each finding without echoing the raw value: record secret type, file/path, exposure scope (local, private repo, public repo, client-side, logs), and confidence (`Confirmed`, `Likely`, `Placeholder/Test`).
3. Determine blast radius and priority (`Critical`, `High`, `Medium`, `Low`) based on environment (prod vs dev), privileges, repo/log visibility, and age of exposure.
4. Provide a safe containment and rotation sequence: issue replacement secret, update consumers, revoke/disable the exposed credential, and verify old credential failure.
5. Note history/cache cleanup steps (git history rewrite only after rotation, CI cache purge, log retention/suppression, downstream forks notice) without treating rewrite alone as remediation.
6. Recommend migration to a secret manager (e.g., AWS Secrets Manager, Vault, GCP Secret Manager, Azure Key Vault, or CI OIDC short-lived credentials) and preventive guardrails (pre-commit hooks, CI secret scanning, push protection).
7. Flag open verification steps: access-log review for anomalous use during the exposure window and confirmation that rotation completed.

## Decision checks

- Confirm rotation happens **before** or alongside history cleanup; rewriting git history alone never invalidates an exposed secret.
- Distinguish real-looking/production credentials from obvious dummy fixtures, while still checking if test keys access shared staging environments.
- Never paste raw secret values into tickets, PR comments, commit messages, or remediation reports.

## Safety rule

Never log, print, repeat, or store raw secrets, API keys, passwords, tokens, or private keys—always redact values (e.g., `[REDACTED]`). Do not invent certifications, compliance claims, or confirm a leak was unused without log evidence. Do not test, replay, or use discovered credentials to access systems or bypass access controls.

## Output and connections

Return a redacted Markdown audit report with finding table (type, location, scope, priority, status), step-by-step rotation checklist, secret-manager migration guidance, and preventive controls. No external service is required. Optional scanners (Gitleaks, TruffleHog, GitHub Secret Scanning) can supply alert metadata. In plain chat, work from redacted snippets, file listings, or alert exports.
