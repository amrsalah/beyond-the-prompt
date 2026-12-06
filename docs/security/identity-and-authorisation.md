# Identity, OAuth and authorisation architecture

## 1. Do not collapse distinct identity questions

| Layer | Question | Example |
|---|---|---|
| Client registration / identification | Which OAuth client is requesting access? | Pre-registration, CIMD, DCR |
| Client authentication | How does the client prove its identity to the authorisation server? | Client secret, private-key JWT, mTLS, public client + PKCE |
| Grant / authorisation flow | How is access authorised? | Authorisation code + PKCE; client credentials where appropriate |
| Token properties | What resource is the token intended for and what claims does it carry? | Issuer, audience, subject, actor, scopes, expiry |
| Resource authorisation | Is this actor allowed to perform this action on this object now? | RBAC, ABAC, relationship and business policy |

A decision at one layer does not answer the others.

## 2. CIMD, pre-registration and DCR

**CIMD is not an alternative to OAuth.** It is a way to identify/register an OAuth client using a client identifier that refers to a metadata document, subject to the authorisation server's support and validation rules. The OAuth authorisation flow still applies.

| Approach | How it works | Useful when | Trade-offs |
|---|---|---|---|
| Pre-registration | Client is registered in advance with the authorisation server | Known enterprise applications and controlled integrations | Strong governance and predictable configuration; onboarding requires coordination |
| CIMD | Client ID refers to a metadata document hosted at a client-controlled HTTPS location | Ecosystems with independently operated clients and multiple authorisation servers, where supported | Reduces per-AS registration friction; introduces metadata retrieval, trust and availability considerations |
| Dynamic Client Registration (DCR) | Client registers dynamically with an authorisation server | Compatibility or ecosystems that rely on dynamic registration | Registration endpoint and policy need governance; registration does not itself grant resource access |

Choose based on the actual authorisation-server and client support, enterprise trust model, client ownership, onboarding scale and lifecycle requirements. Do not assume universal CIMD support.

## 3. Human-delegated access

```mermaid
sequenceDiagram
    actor User
    participant App as AI Application / MCP Client
    participant AS as Authorisation Server
    participant MCP as MCP Server (Resource Server)
    participant PDP as Policy Decision Point
    participant API as Domain API
    User->>App: Initiates task
    App->>MCP: Request protected resource
    MCP-->>App: Authorisation required + resource metadata
    App->>AS: Discover and initiate OAuth authorisation
    AS->>User: Authenticate and obtain consent / policy approval
    User-->>AS: Authenticates / approves
    AS-->>App: Authorisation code
    App->>AS: Exchange code (PKCE)
    AS-->>App: Access token for MCP resource
    App->>MCP: Tool request + access token
    MCP->>MCP: Validate token, issuer, audience, expiry, claims
    MCP->>PDP: Authorise subject + actor + action + resource
    PDP-->>MCP: Permit / deny / obligations
    MCP->>API: Invoke downstream using explicit delegation model
    API->>API: Independently enforce its access policy
    API-->>MCP: Result
    MCP-->>App: Tool result
```

## 4. Workload / autonomous access

For autonomous workloads, use an approved workload identity or machine-to-machine grant where supported. The credential represents the workload, not an arbitrary human. Define the allowed operations, resource audience, rotation, revocation and audit requirements.

Do not use a broad service identity to make every tool available to every agent. Where a human is the initiating subject, preserve that context and use an explicit delegation or token-exchange pattern if downstream access must remain user-delegated.

## 5. Downstream delegation

```mermaid
flowchart LR
    U[User / Subject] --> A[Agent]
    A --> M1[MCP Server A]
    M1 -->|explicit delegated call| TS[Token Exchange / Delegation Service]
    TS -->|audience + scope constrained token| M2[MCP Server B]
    M2 --> API[Domain API]
    M2 --> PDP[Policy Decision Point]
    PDP --> M2
```

The fact that Server A can reach Server B does not mean Server A can transfer its own authority to B. Each resource server validates its own token and performs its own authorisation. Maintain an auditable subject/actor chain.

## 6. Authorisation model

Effective access should be constrained by the intersection of:
- the authenticated subject's entitlements;
- the agent/workload's permitted capabilities;
- the explicit delegation granted for this interaction;
- the MCP server's exposed tool policy;
- the downstream resource's own policy;
- contextual and business constraints (tenant, object ownership, data classification, purpose, time, approval state).

OAuth scopes are useful coarse-grained permissions, but they are not a complete business authorisation model.

Use a Policy Enforcement Point (PEP) at each meaningful resource boundary and a Policy Decision Point (PDP) where centralised decisions are useful. Enforcement must not depend on the model following instructions.

## 7. Required controls

- Validate token issuer, signature, expiry, audience and required claims.
- Restrict tokens to the intended resource and minimum scope.
- Use short-lived tokens and secure rotation/revocation practices.
- Separate human and workload identities.
- Preserve subject and actor/delegation context.
- Do not log access tokens, refresh tokens, client secrets or private keys.
- Apply object-level and action-level checks downstream.
- Record policy outcomes and the identity context needed for audit without logging unnecessary sensitive payloads.
- Treat consent, approval and high-impact business authorisation as explicit controls outside model reasoning.
