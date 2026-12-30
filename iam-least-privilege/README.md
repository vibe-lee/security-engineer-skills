# iam-least-privilege

Audit cloud and app IAM roles, policies, and service accounts to trim overly broad permissions down to least privilege.

## Use it

- "Trim this AWS IAM policy for our Lambda worker down to least privilege with explicit resource ARNs."
- "Review our Kubernetes RBAC ClusterRoleBindings and flag overly broad service-account permissions."

## Inputs and access

IAM policy JSON/YAML, trust policies, role purposes, and optional access-usage logs help; no external service is required. Optional cloud analyzers (AWS Access Analyzer, GCP Policy Intelligence, Entra ID) can supply observed usage. In chat, paste policy documents or Terraform snippets.

## What to provide

Target cloud/platform, policy documents, workload responsibilities, environment (prod vs dev), and any known batch or on-call usage patterns.

## What you get

A Markdown IAM audit with prioritized risk findings, proposed scoped replacement policies, a safe staged rollout and rollback plan, and open owner checks.

## How to judge the result

Wildcards and trust risks are called out clearly, proposed policies scope both actions and resources, and removals without log evidence are flagged for verification.

Read [SKILL.md](SKILL.md) for the complete workflow and decision checks.

## Install

Use the [repository installation guide](../README.md#install-a-skill). Keep this whole folder together; [SKILL.md](SKILL.md) is its entrypoint.

See [examples.md](examples.md) for prompt checks.
