---
name: mcp-security-reviewer
description: Threat-model MCP solutions and assess identity, authorisation, data exposure, prompt injection, supply chain and runtime risks.
---

# Mcp Security Reviewer


## Use when
The task asks for a security assessment, threat model, secure design or review of MCP tools, servers, agents or gateways.

## Workflow
1. Identify assets, actors, trust boundaries, entry points and data classes.
2. Trace identity and token flow end-to-end.
3. Identify state-changing and sensitive read tools.
4. Test confused deputy, token passthrough, excessive privilege and cross-tenant access scenarios.
5. Assess prompt injection, tool poisoning, spoofing, data exfiltration, SSRF, supply chain and denial of service.
6. Map mitigations to enforcement points and accountable owners.
7. Define negative security tests and residual risk.

## Severity
- Critical: exploitable privilege escalation, sensitive data exposure or unacceptable transaction risk.
- High: material security control gap.
- Medium: meaningful weakness with bounded impact or compensating controls.
- Low: hygiene or improvement.

Do not inflate severity for stylistic preferences. Explain evidence and impact.

## Mandatory checks
- Audience validation and no blind token passthrough.
- Least privilege and explicit delegation.
- Independent downstream authorisation.
- Tenant/object/action checks.
- Safe handling of untrusted content.
- Egress controls and SSRF protection.
- Secret-safe logging and audit.
- Quotas, timeouts and bounded resource consumption.
- Tool/server provenance and lifecycle.

## Output
Threat model, attack paths, findings with severity/evidence, mitigations, owners, residual risks and test plan.
## Related material
`docs/security/threat-model.md`, `docs/security/identity-and-authorisation.md`, `templates/threat-model.md`.

