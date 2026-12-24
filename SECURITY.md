# Security Policy

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:09090b,50:06b6d4,100:09090b&height=2" width="100%" alt="divider" />

| Field | Detail |
| :--- | :--- |
| **Organization** | Kredan AI (a trade name of Kredan Intelligence Inc.) |
| **Jurisdiction** | Ontario, Canada |
| **Security Contact** | [contact@kredan.ai](mailto:contact@kredan.ai) |
| **Last Updated** | December 2026 |

Kredan AI takes the security, privacy, and integrity of our open-source repositories, web properties, and client cloud environments seriously. We welcome responsible disclosure from the security research community.

---

## Supported Versions

Because Kredan AI is preparing its first wave of public open-source releases, security updates apply strictly to actively maintained branches:

| Branch / Version | Supported | Notes |
| :--- | :---: | :--- |
| `main` (active) | Yes | Receives security fixes and dependency updates |
| Pre-release / `alpha` tags | Yes | Best-effort remediation during active development |
| Archived / deprecated branches | No | No longer maintained or patched |

---

## Reporting a Vulnerability

If you discover a security vulnerability, misconfiguration, or exposed secret in any Kredan AI repository or public asset (`kredan.ai`), please **do not** open a public GitHub issue, pull request, or discussion.

Report it privately via email:

- **To:** [contact@kredan.ai](mailto:contact@kredan.ai)
- **Subject:** `[SECURITY REPORT] <short summary>`

To help us triage quickly, please include:
1. A clear description of the vulnerability and its potential impact.
2. Step-by-step reproduction instructions or a minimal proof of concept (PoC).
3. The affected repository URL, branch/commit hash, or endpoint.
4. Any suggested remediation or mitigation (optional).

*Note: Please do not include live credentials, private keys, or unredacted personal/client data in your initial email. If a finding requires sharing sensitive artifacts, let us know and we will arrange an encrypted transfer method.*

---

## Response & Remediation Targets

We aim to respond and remediate based on assessed severity (typically aligned with CVSS v3.1):

| Severity | Acknowledgement | Triage & Assessment | Target Remediation |
| :--- | :---: | :---: | :---: |
| **Critical** | Within 1 business day | Within 2 business days | Immediate priority |
| **High** | Within 1–2 business days | Within 5 business days | Next patch release |
| **Medium** | Within 2 business days | Within 7 business days | Planned maintenance |
| **Low** | Within 3 business days | Within 10 business days | Best effort |

*Coordinated public disclosure will be agreed upon once a fix is verified and deployed.*

---

## Scope

### In Scope
- Public repositories under `github.com/KredanAI`
- Public web assets operated under `kredan.ai`

### Out of Scope
- Denial-of-service (DoS / DDoS), load testing, or automated spam against `kredan.ai` or GitHub infrastructure
- Social engineering, phishing, or physical attacks targeting Kredan AI personnel or clients
- Third-party SaaS platforms or vendor infrastructure not operated by Kredan AI
- Theoretical findings or scanner output without a demonstrable security impact

---

## Repository Hygiene Standards

Across all public Kredan AI repositories, we enforce:
- **Zero Secrets & Zero PII:** Automated secret scanning and sanitized test fixtures with no hard-coded credentials, API keys, or client data.
- **Least-Privilege Automation:** GitHub Actions workflows run with scoped, minimal permissions.
- **Enterprise Architecture Alignment:** Production deployments run inside client-owned cloud tenants with zero data retention and human-in-the-loop approval gates.

---

## Related Policies

- [Privacy Policy](https://kredan.ai/privacy.html)
- [Terms of Service](https://kredan.ai/terms.html)
- [Security & Architecture Approach](https://kredan.ai/approach.html#security)

*Thank you for helping keep Kredan AI, our clients, and our open-source community secure.*
