---
name: mcp-identity-and-auth
description: Design and review MCP OAuth client registration, authentication, delegated identity, workload identity, token audience and downstream authorisation.
---

# Mcp Identity And Auth


## Use when
The task mentions OAuth, CIMD, DCR, pre-registration, PKCE, client credentials, workload identity, token exchange, delegated access, service accounts or permission propagation.

## Workflow
1. Identify every actor: human subject, AI application/client, agent runtime, MCP server, downstream MCP server and API.
2. Draw each trust boundary and token hop.
3. Separate client registration, client authentication, grant type, token properties and resource authorisation.
4. Determine whether access is human-delegated, autonomous workload, or a controlled combination.
5. Select registration approach:
   - pre-registration for known enterprise clients;
   - CIMD where supported and the independent-client / multi-AS model benefits;
   - DCR where supported and justified, including compatibility requirements.
6. Select grant and client authentication based on actor type and provider support. Use authorisation code + PKCE for interactive delegated user access; use an approved workload/M2M identity for autonomous workload access.
7. Define token issuer, audience, expiry, scopes/claims and validation at each resource server.
8. For downstream delegation, design explicit token exchange or another approved constrained delegation mechanism. Preserve subject and actor context.
9. Define PEP/PDP and object/tenant/action-level checks.
10. Define revocation, rotation, consent, audit and negative tests.

## Critical distinctions
- CIMD identifies/registers a client; it does not replace OAuth.
- DCR is registration, not an authorisation grant.
- Client authentication is not end-user authentication.
- An access token is not a universal pass.
- Scopes are not complete business authorisation.
- A server-to-server call does not imply authority transfer.

## Mandatory guardrails
- Reject blind token passthrough.
- Reject unrestricted shared service accounts as the default.
- Require audience validation.
- Require each downstream resource to enforce its own policy.
- Preserve subject/actor/delegation lineage where relevant.
- Do not assume every identity provider supports CIMD or token exchange.
- Do not invent provider behaviour; flag it for verification.

## Output
Provide an identity flow diagram, decision table, token/claim requirements, enforcement points, lifecycle controls, risks and test cases.

## Related material
`docs/security/identity-and-authorisation.md`, `docs/security/threat-model.md`, `references/specification-baseline.md`.

