# auth-design-review

Review authentication and authorization designs covering OAuth/OIDC, SSO, sessions, RBAC/ABAC, MFA, and token lifecycle.

## Use it

- "Review our OAuth 2.0 + PKCE login flow, JWT lifetimes, and refresh-token rotation design."
- "Audit our multi-tenant RBAC and admin impersonation model for privilege-escalation gaps."

## Inputs and access

Auth flow descriptions, OAuth/OIDC/SAML settings, session/cookie policies, token TTLs, and role models help; no external service is required. Optional exported IdP metadata (Okta, Auth0, Entra ID, Cognito) can improve precision. In chat, paste specs, configs, or sequence descriptions.

## What to provide

Identity provider, grant types, token storage and expiration, MFA and recovery flows, authorization rules, and tenant boundaries.

## What you get

A structured Markdown design review with a protocol and token checklist, authorization analysis, prioritized findings with hardening fixes, and open questions.

## How to judge the result

Token validation, revocation, MFA recovery, and tenant-scoped server-side authz are explicitly checked, with unknowns marked `TBD`.

Read [SKILL.md](SKILL.md) for the complete workflow and decision checks.

## Install

Use the [repository installation guide](../README.md#install-a-skill). Keep this whole folder together; [SKILL.md](SKILL.md) is its entrypoint.

See [examples.md](examples.md) for prompt checks.
