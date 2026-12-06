---
name: identity-and-access-architecture
description: Evaluate and design identity, authentication, session management, authorisation, API security and user data isolation for applications. Use when building login experiences, user accounts, permissions, multi-tenant applications, or reviewing existing access-control architecture.
---

# Identity & Access Architecture

## Purpose

Help AI coding assistants make sound identity and access architecture decisions before implementing authentication or authorisation features.

The objective is not simply to make users log in.

It is to ensure that:
- Users have reliable identities.
- Authentication establishes who is accessing the application.
- Sessions are managed securely.
- Authorisation determines what each identity can access.
- APIs enforce permissions independently of the user interface.
- User and tenant data remain appropriately isolated.
- Identity and access decisions remain consistent across the application.

**Core principle: Authentication establishes who you are. Authorisation determines what you can do.**

## 1. Understand the Requirement

Before recommending technologies or implementing anything, understand the business requirement.

Identify:

- Who are the users?
- What types of users exist?
- Are users individuals, employees, customers, administrators or external partners?
- Can users belong to multiple organisations or tenants?
- Do users have different roles?
- Can users access information belonging to other users?
- Are there delegated access scenarios?
- Are there administrators or support personnel?
- Does the application need social login, enterprise SSO or passwordless authentication?
- Are there regulatory, privacy or security requirements?

Do not assume every application requires the same identity architecture.

## 2. Inspect the Existing Architecture

For existing applications, inspect the repository before recommending changes.

Review:

- Existing authentication implementation.
- User and identity data models.
- Database schema and migrations.
- Existing identity providers.
- API endpoints and middleware.
- Frontend and backend architecture.
- Session and token handling.
- Role and permission models.
- Tenant and organisation boundaries.
- Existing security controls.
- Tests covering authentication and authorisation.

Identify what already exists and what can be reused.

Do not introduce a new identity provider, authentication framework or authorisation service without understanding the existing implementation.

## 3. Separate the Identity Responsibilities

Evaluate these capabilities independently.

### Identity

How does the application represent a user?

Consider:
- Unique user identifiers.
- User profiles.
- External identity references.
- Account lifecycle.
- Organisation and tenant membership.
- Identity linking and account recovery.

Avoid using email addresses as the only permanent identity key. Email addresses can change.

### Authentication

How does a user prove their identity?

Consider:
- Email and password.
- Multi-factor authentication.
- Passkeys and passwordless authentication.
- Social identity providers.
- Enterprise single sign-on.
- OpenID Connect (OIDC).
- Account recovery and credential reset.

Prefer established identity providers and mature authentication frameworks over custom authentication implementations.

### Session Management

How does the application maintain an authenticated session?

Consider:
- Server-side sessions.
- Secure session cookies.
- Access tokens and refresh tokens.
- Session expiry.
- Token rotation.
- Logout and revocation.
- Concurrent sessions.
- Device and session management.
- Cross-site request forgery (CSRF) protection where applicable.

Do not assume JWTs are always required. A secure server-managed session may be more appropriate for many web applications.

### Authorisation

What is each identity allowed to do?

Consider:
- Role-based access control (RBAC).
- Attribute-based access control (ABAC).
- Resource ownership.
- Organisation and tenant membership.
- Hierarchical permissions.
- Delegated access.
- Administrative privileges.
- Permission inheritance and boundaries.

Evaluate permissions at the appropriate resource and action level, not only at the application or screen level.

### API and Data Access Security

How are permissions enforced when the application accesses data?

Consider:
- Backend authorisation.
- Resource-level ownership checks.
- API middleware and policy enforcement.
- Database-level security where appropriate.
- Tenant isolation.
- Service-to-service identity.
- Protection against insecure direct object references (IDOR).
- Consistent enforcement across all access paths.

Never rely on frontend visibility or hidden buttons as a security boundary.

## 4. Evaluate Technology Choices

Compare suitable options based on the application context.

Examples include:

- Managed identity providers.
- Self-hosted identity platforms.
- Application frameworks with built-in authentication.
- OpenID Connect and OAuth 2.0.
- Session-based authentication.
- Token-based authentication.
- RBAC and ABAC policy models.
- Database-level row security.
- API gateways and backend authorisation middleware.

Do not recommend a specific vendor or framework by default.

Evaluate the existing stack, operational capabilities, security requirements, cost, complexity and maintainability.

## 5. Design the Identity and Access Model

Produce a design appropriate to the application.

Where relevant, include:

- User and identity entities.
- Organisation and tenant relationships.
- Role and permission definitions.
- Resource ownership rules.
- Authentication flow.
- Session lifecycle.
- Authorisation flow.
- API enforcement points.
- Account lifecycle.
- Audit requirements.

Use diagrams where they materially improve understanding.

Distinguish authentication flows from authorisation decisions.

## 6. Validate Security Boundaries

Consider realistic misuse scenarios.

For example:

- Can User A retrieve User B's information by changing a resource ID?
- Can a user access another organisation's data?
- Can an expired or revoked session still access protected resources?
- Can a user modify their own role or permissions?
- Can an administrator perform actions outside their intended scope?
- Can a backend service access data without an appropriate identity?
- Are permissions enforced consistently across APIs and background jobs?

Include positive and negative test cases.

## 7. Produce an Implementation Plan

Before implementation, provide:

1. Current-state assessment.
2. Business and security requirements.
3. Recommended identity architecture.
4. Technology options and trade-offs.
5. Identity and permission data model.
6. Authentication and session flows.
7. Authorisation enforcement strategy.
8. Security risks and mitigations.
9. Implementation sequence.
10. Acceptance criteria and test scenarios.

Keep the recommendation proportionate to the application's needs.

## 8. Implementation Guardrails

When implementation is requested:

- Reuse the existing architecture where appropriate.
- Avoid building custom password management or cryptographic mechanisms.
- Never store plaintext passwords.
- Never expose secrets, access tokens or refresh tokens to logs or client-side storage unnecessarily.
- Do not trust user-supplied roles, user IDs or tenant IDs without server-side validation.
- Enforce resource ownership and permissions on the backend.
- Use secure cookie settings where cookie-based sessions are selected.
- Apply appropriate token validation, expiry and revocation controls.
- Protect account recovery and identity-linking flows.
- Avoid broad administrator privileges by default.
- Do not make destructive identity or access changes without explicit approval.

## 9. Definition of Done

The solution should demonstrate that:

- Users can authenticate through the agreed identity mechanism.
- User identity is consistently represented.
- Sessions are securely established and managed.
- Users can only perform permitted actions.
- Users cannot access other users' resources without explicit permission.
- Tenant boundaries are enforced where applicable.
- Backend APIs enforce authorisation independently of the frontend.
- Expired and revoked sessions are handled correctly.
- Security-sensitive actions are appropriately audited.
- Positive and negative access-control tests pass.

## Expected Behaviour

The AI assistant should behave as an architecture decision partner, not simply a code generator.

It should:
- Ask questions when essential requirements are missing.
- Inspect existing implementation before recommending changes.
- Explain assumptions and trade-offs.
- Prefer established security patterns.
- Recommend the simplest adequate architecture.
- Identify risks before implementation.
- Seek approval before significant architectural or security changes.

**Remember: A successful login does not mean a user should have access to everything.**