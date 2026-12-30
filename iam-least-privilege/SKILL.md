---
name: iam-least-privilege
description: Audit cloud and application IAM roles, policies, and service accounts to trim overly broad permissions down to least privilege. Use when asked to review AWS/GCP/Azure IAM policies, Kubernetes RBAC, service account permissions, or excessive admin access.
---

# IAM least privilege

Reduce blast radius by replacing wildcard, shared, or stale permissions with scoped, auditable least-privilege access.

## Inputs

Use IAM policy JSON/YAML (AWS IAM, GCP IAM, Azure RBAC, Kubernetes RBAC, Terraform/IaC), role descriptions, trust/assume-role policies, access-usage logs if available, and the workload's actual required actions. Ask only for critical missing context (account/environment boundary, which resources the role must touch, or recent usage data); mark unknowns as `TBD` instead of guessing safe removals.

## Workflow

1. Inventory principals, roles, service accounts, trust policies (who can assume/impersonate), and attached inline or managed policies.
2. Flag overly broad permissions: wildcard actions (`*`), wildcard resources (`*`), admin/owner bindings, cross-account trust without conditions, and long-lived static credentials.
3. Check privilege-escalation paths and dangerous permission combinations (e.g., IAM policy mutation, role assumption chaining, secret-read + exec/exfiltration scope, unrestricted `PassRole`).
4. Compare granted permissions against stated workload needs or observed access logs (marking unused permissions as candidates to remove, not blind deletions if seasonal/batch jobs exist).
5. Draft scoped replacement policies using explicit actions, resource ARNs/scopes, condition keys (MFA, source VPC/IP, org/project boundary, external ID), and short-lived federation where possible.
6. Recommend a safe rollout path: shadow/monitor or enforce permission boundaries in staging, validate batch/on-call workflows, and keep a fast rollback plan.
7. List stale identities, shared accounts, missing owners, and periodic access-review items.

## Decision checks

- Confirm every replacement policy restricts **both** actions and resources, plus trust conditions where applicable.
- Distinguish verified unused permissions (backed by access logs) from unverified candidates requiring owner confirmation before removal.
- Ensure break-glass admin access remains tightly protected, logged, and separated from daily operator roles.

## Safety rule

Do not invent compliance claims, certifications, or assert a policy is safe to apply directly to production without staging verification and owner approval. Do not log or echo raw access keys, service-account key JSON, or session tokens—redact them and recommend rotation. Focus strictly on defensive access tightening; do not provide privilege-escalation exploits or bypass instructions.

## Output and connections

Return a Markdown IAM review with a risk summary, findings table (principal, issue, severity, blast radius), proposed least-privilege policy snippets, staged rollout/rollback plan, and owner verification questions. No external service is required. Optional cloud tools (AWS Access Analyzer, GCP Policy Intelligence, Azure Entra ID, Terraform) can provide usage logs. In plain chat, work from pasted policy JSON/YAML or role lists.
