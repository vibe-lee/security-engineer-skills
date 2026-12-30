---
name: secure-code-review
description: Audit code changes and diffs for security vulnerabilities including injection, broken authentication or authorization, SSRF, XSS, unsafe deserialization, insecure defaults, and sensitive-data leaks. Use when asked for a security code review, PR security audit, or remediation guidance on source code.
---

# Secure code review

Catch exploitable security defects in code changes early by reviewing untrusted input paths, access checks, unsafe sinks, and defaults.

## Inputs

Use a code diff, pull request patch, source snippet, language/framework context, and a brief description of what the endpoint or function does. Ask only for critical missing context (such as caller authentication middleware or trust level of an input); mark unverified assumptions clearly as `TBD` instead of assuming safety.

## Workflow

1. Identify entry points and trust boundaries in the changed code (HTTP params, headers, webhooks, file uploads, queue messages, CLI args, DB rows).
2. Trace untrusted data to sensitive sinks: SQL/NoSQL/LDAP/command queries, template rendering/HTML, outbound HTTP requests (SSRF), file paths, deserializers, and eval/dynamic execution.
3. Check authentication and authorization on every state-changing or data-reading path (missing checks, IDOR/BOLA, mass assignment, privilege escalation).
4. Review cryptography, randomness, session/cookie flags, CORS, CSRF, rate limiting, and fail-open error handling or insecure defaults.
5. Check for sensitive-data exposure in logs, error responses, stack traces, caches, client bundles, and hardcoded values.
6. Rank confirmed findings by severity (`Critical`, `High`, `Medium`, `Low`) with exact file/line references, impact summary, and minimal defensive fix snippets.
7. Separate confirmed issues from context-dependent concerns that require verifying middleware, framework defaults, or deployment config.

## Decision checks

- Confirm whether sanitization matches the output sink (parameterized queries for SQL, context-aware escaping for HTML, strict allowlists for URLs/paths).
- Verify authorization checks bind the authenticated principal to the requested resource/tenant, not just checking "is logged in."
- Avoid false certainty when surrounding middleware or framework configuration is not shown; flag it as needing verification.

## Safety rule

Do not invent security assurances, compliance claims, or claim code is "vulnerability-free." Do not log or echo raw secrets, tokens, or private keys found in diffs—redact them and recommend rotation. Provide defensive remediation only; do not generate offensive exploitation payloads or instructions to bypass access controls.

## Output and connections

Return a concise Markdown security review with an executive summary, prioritized findings (severity, location, risk, defensive fix), context-dependent items to verify, and a recommended ship/hold call. No external service is required. Optional SAST or repository tools (GitHub, GitLab, Semgrep, CodeQL) can supplement coverage after review. In plain chat, work from pasted diffs or code snippets.
