---
name: auth-design-review
description: Review authentication and authorization designs covering OAuth 2.0/OIDC, SSO/SAML, session management, RBAC/ABAC, MFA, and token lifecycle. Use when asked to review login flows, identity architecture, access-control models, or token/session security designs.
---

# Auth design review

Evaluate identity, login, session, and access-control architectures to prevent account takeover, token misuse, and privilege escalation.

## Inputs

Use the auth architecture summary, sequence flow, OAuth/OIDC/SAML configuration, session/cookie settings, token format and lifetimes, MFA policy, and RBAC/ABAC model. Ask only for critical missing items (grant type, token storage location, or tenant boundary model); mark unknowns as `TBD` instead of assuming safe defaults.

## Workflow

1. Map the identity lifecycle: registration, login, federation/SSO, MFA enrollment/recovery, step-up auth, logout, and account deactivation.
2. Verify authentication protocol choices (e.g., OAuth 2.0 Authorization Code + PKCE, exact redirect URI matching, `state` and `nonce` checks, signature/issuer/audience validation for JWT/OIDC tokens).
3. Review session and token lifecycle: storage (HttpOnly/Secure/SameSite cookies vs browser storage), TTLs, refresh-token rotation, revocation, key rotation, and cross-tab/cross-device logout behavior.
4. Evaluate authorization architecture: RBAC/ABAC/ReBAC model, tenant isolation, server-side enforcement points, default-deny rules, and admin/impersonation guardrails.
5. Check account-recovery and abuse controls: password reset tokens, email/phone change verification, MFA reset friction, brute-force/credential-stuffing protections, and audit logging.
6. Rank design gaps by severity (`Critical`, `High`, `Medium`, `Low`) with concrete hardening recommendations and verification tests.
7. List open questions where identity provider settings, gateway policies, or deployment topology remain unverified.

## Decision checks

- Confirm authorization is enforced server-side with tenant scoping, never solely via UI hiding or unverified token claims.
- Verify sensitive actions (password/MFA/email changes, privilege grants, API key creation) require recent authentication or step-up MFA.
- Check revocation behavior: confirm what happens immediately when a user is terminated, suspended, or loses a role.

## Safety rule

Do not invent certifications, compliance claims, or assume IdP security features are enabled without evidence. Do not log or echo raw tokens, client secrets, private signing keys, or session cookies—redact them and recommend rotation. Keep recommendations strictly defensive; do not produce bypass techniques or account-takeover instructions.

## Output and connections

Return a structured Markdown auth design review with flow summary, protocol and token lifecycle checklist, authorization model review, prioritized findings with fixes, and open questions. No external service is required. Optional IdP or gateway docs (Okta, Auth0, Entra ID, Kong, AWS Cognito) can be reviewed from exported metadata. In plain chat, work from pasted specs, JSON/YAML configs, or flow descriptions.
