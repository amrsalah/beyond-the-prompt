# MCP threat model

Use this as a baseline, not a substitute for a system-specific threat model.

| Threat | Example | Baseline mitigations |
|---|---|---|
| Confused deputy | A server uses its own broad credentials to satisfy a caller's request | Explicit delegation, audience restriction, subject/actor preservation, downstream authorisation |
| Token passthrough | Token intended for one resource is forwarded to another | Validate audience; use token exchange or a separately issued downstream token |
| Excessive privilege | One agent identity can invoke all tools | Per-agent / per-tool policy, least privilege, tenant and object checks |
| Prompt injection | Untrusted content influences tool selection or arguments | Treat retrieved content as data, constrain tool schemas, confirm sensitive actions, enforce policy outside model |
| Tool poisoning / spoofing | Malicious or altered tool metadata misleads the agent | Trusted registries, provenance, owner approval, contract integrity and change monitoring |
| Data exfiltration | Tool returns more data than task requires | Data minimisation, field filtering, classification-aware policy, output controls |
| SSRF / unsafe outbound calls | Server fetches attacker-controlled URLs | Egress allowlists, URL validation, DNS/IP controls, no unrestricted fetch tools |
| Supply-chain compromise | Dependency or server package is compromised | Dependency scanning, signing/provenance where available, pinned releases, patch process |
| Denial of service | Expensive tools or repeated calls exhaust resources | Quotas, concurrency limits, timeouts, bounded retries, cost budgets |
| Audit gaps | Cannot establish who initiated an action | Correlation IDs, subject/actor context, tool/action audit and policy decisions |

## Security review questions

1. What is the trust boundary between user, AI application, MCP client, MCP server and downstream service?
2. Who authenticates each actor?
3. What resource is each token intended for?
4. Can one server accidentally or deliberately exercise another server's authority?
5. Where are object-level and tenant-level permissions enforced?
6. Which tools can change state, disclose sensitive data or trigger external effects?
7. Which actions require confirmation, dual control or workflow approval?
8. How are untrusted resource contents handled?
9. What is logged, and can the log contain credentials or sensitive data?
10. How are servers, tools, dependencies and metadata onboarded, changed and revoked?
