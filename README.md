# security-engineer-skills

10 skills for application security, architecture review, IAM, vulnerability triage, incident response, privacy, and compliance. Each folder has a self-contained `SKILL.md`, README, examples, and license. The instructions use the open [Agent Skills format](https://agentskills.io/specification); discovery and tool access depend on the app running the model.

## Repository family

| Repository | Focus | Skills |
|---|---|---:|
| [software-developer-skills](https://github.com/vibe-lee/software-developer-skills) | General engineering, security, AI | 15 |
| [frontend-developer-skills](https://github.com/vibe-lee/frontend-developer-skills) | UI, accessibility, SEO | 7 |
| [backend-developer-skills](https://github.com/vibe-lee/backend-developer-skills) | Services, APIs, data | 10 |
| [devops-skills](https://github.com/vibe-lee/devops-skills) | CI, delivery, and cloud infrastructure | 18 |
| [project-manager-skills](https://github.com/vibe-lee/project-manager-skills) | Delivery, planning, governance, launch | 16 |
| [security-engineer-skills](https://github.com/vibe-lee/security-engineer-skills) | AppSec, IAM, IR, privacy, compliance | 10 |

## Skills

### Architecture and code security

| Skill | What it does |
|---|---|
| [threat-modeling](threat-modeling/README.md) | Run STRIDE and data-flow threat modeling to map assets, trust boundaries, threats, and mitigations. |
| [secure-code-review](secure-code-review/README.md) | Audit code changes for injection, broken auth/authz, SSRF, XSS, deserialization, insecure defaults, and data leaks. |
| [auth-design-review](auth-design-review/README.md) | Review authentication and authorization designs covering OAuth/OIDC, SSO, sessions, RBAC/ABAC, MFA, and token lifecycle. |

### Secrets, dependencies, and access

| Skill | What it does |
|---|---|
| [secrets-exposure-audit](secrets-exposure-audit/README.md) | Detect hardcoded credentials, keys, and tokens in code, configs, or logs and guide safe rotation and secret-manager migration. |
| [dependency-vuln-triage](dependency-vuln-triage/README.md) | Triage CVEs and SBOM alerts by reachability, exploitability, exposure, and remediation path. |
| [iam-least-privilege](iam-least-privilege/README.md) | Audit cloud and app IAM roles, policies, and service accounts to trim overly broad permissions down to least privilege. |

### Incident response, privacy, and compliance

| Skill | What it does |
|---|---|
| [incident-response-playbook](incident-response-playbook/README.md) | Build or execute a security IR playbook covering triage, containment, evidence preservation, comms, and post-incident review. |
| [privacy-impact-assessment](privacy-impact-assessment/README.md) | Assess data collection, lawful basis, minimization, retention, cross-border transfers, and user-rights impact (DPIA-style). |
| [compliance-gap-check](compliance-gap-check/README.md) | Map current controls against SOC 2, ISO 27001, GDPR, or HIPAA control themes to identify evidence and remediation gaps. |
| [security-questionnaire-draft](security-questionnaire-draft/README.md) | Draft accurate, evidence-backed answers to customer vendor-security questionnaires without overclaiming controls. |

## Prompt and safety examples

Every skill has an `examples.md` with requests that should and should not activate it. Every skill also includes a concrete safety example and a matching rule in `SKILL.md` prohibiting fabricated compliance or certification claims, echoing raw secrets, offensive exploitation, or bypassing access controls. These examples describe expected behavior; live client activation and output quality require separate testing.

## Naming convention

Skill folders use lowercase words separated by hyphens, and the `name` in `SKILL.md` matches the folder. Treat published names as stable installation paths.

## Optional connections

Code repositories, CI/CD scanners (Semgrep, Trivy, Snyk, Dependabot, Gitleaks), cloud IAM analyzers, SIEM/ticketing systems (Jira, PagerDuty, Slack), and GRC platforms improve accuracy when connected. None are required; every skill works in plain chat using pasted diffs, diagrams, policies, SBOMs, or questionnaires. Never place API keys, tokens, raw credentials, or confidential incident data inside a skill folder.

Each skill README lists its inputs and fallback without a live connection.

## Install a skill

### GitHub CLI

With a [GitHub CLI version that supports `gh skill install`](https://cli.github.com/manual/gh_skill_install), install a specific skill by its path. For example:

```bash
gh skill install vibe-lee/security-engineer-skills threat-modeling/SKILL.md --agent codex --scope user
```

Replace `threat-modeling` with another folder name from the table. Change `codex` to another [supported agent](https://cli.github.com/manual/gh_skill_install) and use `--scope project` to install only in the current project. This installs from GitHub without a marketplace listing. `gh skill` is in preview, so the manual instructions below remain available.

### Manual installation

1. Download or clone this repository.
2. Choose a skill from the table above. Keep its complete folder together, including `SKILL.md` and any supporting files it contains.
3. Copy that folder into a skills directory for your platform. For example, a Codex project install of `threat-modeling` ends at `.agents/skills/threat-modeling/SKILL.md`.
4. Read the skill's README for its own prerequisites and example requests. Never put API keys inside a skill folder.

| Platform | One project | All local projects | Platform guidance |
|---|---|---|---|
| Claude Code | `.claude/skills/` | `~/.claude/skills/` | [Claude Code](https://code.claude.com/docs/en/skills) |
| Codex app and CLI | `.agents/skills/` | `~/.agents/skills/` | [OpenAI](https://developers.openai.com/codex/skills) |
| Cursor | `.cursor/skills/` or `.agents/skills/` | `~/.cursor/skills/` or `~/.agents/skills/` | [Cursor](https://forum.cursor.com/t/cursor-agent-skills-in-agents-skills/161142) |
| Gemini CLI | `.gemini/skills/` or `.agents/skills/` | `~/.gemini/skills/` or `~/.agents/skills/` | [Gemini CLI](https://geminicli.com/docs/cli/skills/) |
| GitHub Copilot | `.github/skills/`, `.claude/skills/`, or `.agents/skills/` | `~/.copilot/skills/` or `~/.agents/skills/` | [GitHub Copilot](https://docs.github.com/en/copilot/concepts/customizations/agent-skills) |
| OpenCode | `.opencode/skills/` or `.agents/skills/` | `~/.config/opencode/skills/` or `~/.agents/skills/` | [OpenCode](https://opencode.ai/docs/skills/) |

The `.agents/skills/` project directory is shared by Codex, Cursor, Gemini CLI, GitHub Copilot, and OpenCode in the cited guidance. Claude Code documents `.claude/skills/`; use a copy or supported link there if you also use it. Install the **skill folder** under the directory shown above, not just its files.

Start a new session after installation and ask for a task matching the skill's description. Gemini CLI can list skills with `/skills list` and refresh with `/skills reload`; Copilot CLI also has `/skills reload`. Claude Code can invoke a skill with `/<skill-name>`. Other clients may use a picker or automatic matching.

## Chat apps

- **ChatGPT:** In the desktop app, open Skills in the sidebar to view available skills. Follow the current [OpenAI Skills guide](https://developers.openai.com/codex/skills) for authoring and distribution; standalone skills and plugin availability depend on the app.
- **Claude chat:** ZIP the skill folder with `SKILL.md` inside it, then use Claude's current Skills or Plugins upload flow. See [Claude's upload guide](https://support.claude.com/en/articles/12512180-use-skills-in-claude) and [packaging guide](https://support.claude.com/en/articles/12512198-how-to-create-custom-skills).
- **Other LLM chats:** Use the app's Agent Skills import flow if available. Otherwise paste `SKILL.md` and any referenced material needed for the task into the conversation. That provides instructions for the current chat without persistent skill discovery. Scripts and connections require the app to provide the relevant tools and access.

## Check an installation or update

Ask one request that should activate the skill and one nearby request that should not. If routing is wrong, improve the `description` in its `SKILL.md`. To update, replace the installed skill folder and refresh or restart the client; re-upload in chat apps when required.

These paths were checked on 2026-12-21. Platform behavior may change; follow the linked vendor guidance if discovery or upload differs.
