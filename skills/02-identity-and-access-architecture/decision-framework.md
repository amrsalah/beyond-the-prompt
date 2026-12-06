# Identity & Access Architecture — Decision Framework

## 1. Start with the Application Context

Before choosing an authentication or authorisation solution, classify the application.

| Dimension | Questions |
|---|---|
| Application type | Web, mobile, API, SaaS, internal enterprise? |
| User population | Consumers, employees, partners, administrators? |
| Identity ownership | Does the application manage identities or delegate to an identity provider? |
| Organisations | Single organisation or multi-tenant? |
| Access model | Individual ownership, shared access, roles or complex permissions? |
| Security requirements | MFA, SSO, audit, regulatory obligations? |
| Architecture | Monolith, modular monolith, microservices, serverless? |
| Existing capabilities | Existing identity provider, authentication framework or API gateway? |

Do not make technology decisions until these dimensions are understood.

## 2. Identity Architecture Decisions

### Decision A: Where should identities be managed?

| Option | Appropriate when | Considerations |
|---|---|---|
| Application-managed identity | Simple applications with limited identity requirements | The application owns credential security and lifecycle |
| Managed identity provider | Applications need mature authentication without operating identity infrastructure | Vendor dependency, pricing and configuration |
| Self-hosted identity provider | Greater operational control or specific deployment requirements | Hosting, upgrades, availability and security responsibility |
| Enterprise identity federation | Corporate SSO and central identity management are required | Federation configuration and external dependencies |

**Guidance:** Prefer an established identity provider or framework over implementing authentication and credential management from scratch.

### Decision B: How should users be identified?

Consider:

- A stable internal user identifier.
- External identity provider and subject identifiers.
- Email and phone number as contact attributes.
- Account linking rules.
- Organisation membership.
- Account lifecycle and deactivation.

An email address is not a reliable permanent primary key.

For federated identities, identify users using the validated issuer and subject combination rather than trusting an email claim alone.

## 3. Authentication Decisions

### Decision C: How should users authenticate?

| Option | Appropriate when | Trade-offs |
|---|---|---|
| Email and password | Traditional account-based applications | Credential management and recovery responsibilities |
| Social login | Consumer applications prioritising convenience | External provider dependency |
| Enterprise SSO | Workforce and B2B applications | Federation and identity lifecycle complexity |
| Passkeys | Passwordless authentication is desirable | Device compatibility and recovery planning |
| MFA | Additional assurance is required | User experience and recovery considerations |
| OIDC | Standardised federated authentication | Requires correct provider and client configuration |

Use OpenID Connect for authentication and identity claims.

OAuth 2.0 is primarily an authorisation framework for delegated access. It should not be treated as a standalone authentication protocol.

### Decision D: Should authentication be custom-built?

Default recommendation: no.

Use established identity platforms and frameworks unless there is a clear reason to own the capability.

If custom implementation is proposed, explicitly assess:
- Password hashing and credential storage.
- MFA.
- Recovery flows.
- Credential stuffing and brute-force protection.
- Account enumeration.
- Session security.
- Security maintenance and operational ownership.

## 4. Session Management Decisions

### Decision E: How should authenticated sessions be maintained?

| Option | Appropriate when | Trade-offs |
|---|---|---|
| Server-side sessions | Traditional web applications and BFF architectures | Requires session storage and lifecycle management |
| Secure session cookies | Browser-based applications | Cookie security and CSRF protection |
| Access and refresh tokens | API-driven and distributed architectures | Token lifecycle, storage and revocation complexity |
| Short-lived access tokens | Systems requiring limited exposure windows | Refresh and renewal design |

JWT is a token format, not an authentication architecture.

Do not select JWT simply because the application has APIs.

Evaluate:
- Token audience and issuer validation.
- Expiry.
- Refresh token rotation.
- Revocation.
- Secure storage.
- Logout behaviour.
- Cross-origin and CSRF risks.

For browser applications, consider a Backend-for-Frontend (BFF) where it simplifies secure session and token handling.

## 5. Authorisation Decisions

### Decision F: What permission model is appropriate?

| Model | Description | Suitable scenarios |
|---|---|---|
| RBAC | Permissions are associated with roles | Admin, manager, customer, employee |
| ABAC | Access is determined by attributes and policies | Department, region, classification, ownership |
| Resource ownership | Users can access resources they own | Personal profiles, documents, orders |
| Relationship-based access | Permissions depend on relationships between identities and resources | Family, team, shared workspace |
| Hybrid | Combines roles, attributes and relationships | Complex SaaS and enterprise applications |

Do not assume RBAC alone is sufficient.

For example, two users may both have the role `customer`, but each should only access their own orders.

A role answers what a user can generally do. Resource-level authorisation determines whether they can perform that action on a particular resource.

### Decision G: Where should authorisation be enforced?

Evaluate every access path:

- Frontend.
- Backend APIs.
- Database queries.
- Background jobs.
- Event consumers.
- Internal services.
- Administrative interfaces.

The backend must enforce the security decision.

The frontend may hide unavailable functionality to improve user experience, but it is never the authoritative security boundary.

## 6. Multi-Tenant Architecture Decisions

### Decision H: How should organisation data be isolated?

| Option | Description | Considerations |
|---|---|---|
| Shared database and shared tables | Tenant identifier on records | Requires strict tenant filtering and testing |
| Shared database with row-level security | Database policies enforce tenant boundaries | Strong additional control, but requires careful policy design |
| Separate schema per tenant | Tenant-specific database schemas | Greater isolation, more operational complexity |
| Separate database per tenant | Dedicated database for each tenant | Stronger isolation, higher operational overhead |

Evaluate:
- Tenant identification and validation.
- Data ownership.
- Cross-tenant access prevention.
- Administrative access.
- Background processing.
- Database policy enforcement.
- Backup and recovery.
- Tenant onboarding and offboarding.

Never trust a tenant ID supplied by the client without validating the user's membership and access.

## 7. API and Service Identity Decisions

### Decision I: How do services establish identity?

For distributed systems, distinguish:

- Human user identity.
- Application or workload identity.
- Delegated user identity.
- Service-to-service permissions.

A service account should not automatically receive the permissions of the human user or another service.

Evaluate:
- Workload identity.
- OAuth 2.0 client credentials where appropriate.
- Delegated access and token exchange where supported.
- Audience restrictions.
- Least privilege.
- Service identity lifecycle.
- Audit attribution.

Where a service acts on behalf of a user, preserve the appropriate user context and enforce delegated permissions.

## 8. Account and Identity Lifecycle

The architecture should address more than successful login.

Evaluate:
- Registration and onboarding.
- Email or phone verification.
- Password reset and account recovery.
- MFA enrolment and recovery.
- Account linking and unlinking.
- User deactivation.
- Organisation membership changes.
- Role changes.
- Session termination.
- Data retention and deletion.
- Audit history.

Changes to identity or permissions should take effect consistently across relevant services and sessions.

## 9. Security Validation Framework

Validate the architecture against realistic scenarios.

| Scenario | Expected behaviour |
|---|---|
| User accesses another user's record | Denied unless explicitly authorised |
| User changes a resource ID in an API request | Ownership and permission checks still apply |
| User changes a tenant ID | Cross-tenant access denied |
| User modifies their role in the browser | No privilege escalation |
| Session expires | Protected operations are rejected |
| Session is revoked | Further protected access is rejected according to revocation design |
| User is removed from an organisation | Access is withdrawn consistently |
| Background job accesses restricted data | Appropriate service identity and permissions required |
| Administrator accesses sensitive records | Explicitly authorised and auditable |

Consider common security risks including broken access control, IDOR, privilege escalation, account takeover, session misuse and insecure recovery flows.

## 10. Recommended Decision Sequence

Follow this order:

1. Understand the user population and application context.
2. Determine identity ownership and federation requirements.
3. Select the authentication approach.
4. Design the user and identity model.
5. Select the session strategy.
6. Define authorisation policies.
7. Determine tenant and resource isolation.
8. Define API and service identity enforcement.
9. Address identity lifecycle and audit.
10. Validate with security scenarios and tests.

## 11. Recommendation Principles

Always prefer:

- Established authentication frameworks over custom credential implementations.
- Stable identity identifiers over mutable contact details.
- OIDC for federated authentication.
- Least privilege over broad default permissions.
- Backend enforcement over frontend-only checks.
- Explicit tenant and resource boundaries.
- Simple permission models that meet actual requirements.
- Consistent identity and access enforcement across all services.

Avoid:

- Assuming authentication equals authorisation.
- Treating JWT as a complete security solution.
- Storing sensitive tokens unnecessarily in browser-accessible storage.
- Trusting client-supplied user or tenant identifiers.
- Relying on hidden UI elements for security.
- Creating unnecessary identity microservices.
- Introducing complex permission engines without a real need.

## Final Decision Test

Before recommending an architecture, the AI assistant should be able to answer:

1. Who is the user?
2. How is their identity established?
3. How does the application maintain their authenticated session?
4. What are they allowed to do?
5. Which specific resources can they access?
6. Where are these permissions enforced?
7. How are users and permissions isolated across organisations?
8. How are access changes and revoked sessions handled?
9. How can the architecture demonstrate that unauthorised access is prevented?

If these questions cannot be answered, the identity and access architecture is not yet sufficiently defined.