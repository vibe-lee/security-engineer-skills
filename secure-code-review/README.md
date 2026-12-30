# secure-code-review

Audit code changes and diffs for injection, broken auth/authz, SSRF, XSS, unsafe deserialization, insecure defaults, and sensitive-data leaks.

## Use it

- "Do a security review on this Node.js PR diff for SQL injection, SSRF, and missing auth checks."
- "Audit this Python file upload handler for path traversal, unsafe deserialization, and data leaks."

## Inputs and access

A diff, pull request patch, or source snippet with language/framework context helps; no external service is required. Optional repository or SAST tools (GitHub, GitLab, Semgrep, CodeQL) can add broader scanning. In chat, paste code or diffs directly.

## What to provide

Code changes, framework/runtime version, endpoint sensitivity, and relevant middleware or configuration if available.

## What you get

A prioritized Markdown security review with exact locations, risk explanations, minimal defensive fix examples, unverified assumptions, and a clear review recommendation.

## How to judge the result

Findings trace real untrusted inputs to sinks, include concrete safe fixes, and avoid claiming unseen code is secure.

Read [SKILL.md](SKILL.md) for the complete workflow and decision checks.

## Install

Use the [repository installation guide](../README.md#install-a-skill). Keep this whole folder together; [SKILL.md](SKILL.md) is its entrypoint.

See [examples.md](examples.md) for prompt checks.
