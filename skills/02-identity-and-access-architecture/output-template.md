# Identity & Access Architecture Assessment

## 1. Executive Summary

**Requirement:**

[Summarise the business requirement.]

**Recommended approach:**

[Describe the proposed identity and access architecture.]

**Key decisions:**

- Identity management:
- Authentication:
- Session management:
- Authorisation:
- Data isolation:
- API security:

## 2. Current-State Assessment

| Area | Existing implementation | Assessment |
|---|---|---|
| Identity | | |
| Authentication | | |
| Session management | | |
| Authorisation | | |
| API enforcement | | |
| Data isolation | | |
| Identity lifecycle | | |

## 3. Architecture Decisions

For each decision, document:

**Decision:**

**Options considered:**

**Recommendation:**

**Rationale:**

**Trade-offs:**

**Assumptions:**

## 4. Identity and Access Model

Describe the relevant entities and relationships.

Examples:
- User
- External identity
- Organisation
- Membership
- Role
- Permission
- Resource
- Session

Include a diagram where useful.

## 5. Authentication and Session Flow

Describe:
- Login.
- Identity verification.
- Session establishment.
- Access renewal.
- Logout.
- Session revocation.

## 6. Authorisation Model

| Actor | Resource | Action | Conditions |
|---|---|---|---|
| Customer | Own order | View | Must own the order |
| Customer | Other order | View | Denied |
| Administrator | Orders | Manage | Explicit administrative permission |

Adapt the table to the actual requirements.

## 7. Security Risks

| Risk | Impact | Mitigation |
|---|---|---|
| Broken access control | Unauthorised data access | Backend policy enforcement |
| IDOR | Access to another user's resources | Resource ownership checks |
| Session compromise | Account misuse | Secure session handling |
| Privilege escalation | Unauthorised elevated access | Server-side permission validation |
| Tenant leakage | Cross-organisation data exposure | Tenant isolation controls |

## 8. Implementation Plan

| Phase | Scope | Acceptance criteria |
|---|---|---|
| 1 | Identity foundation | Users have stable identities |
| 2 | Authentication | Agreed login flows work |
| 3 | Session management | Secure session lifecycle |
| 4 | Authorisation | Permissions enforced |
| 5 | API and data security | Access boundaries validated |
| 6 | Security testing | Positive and negative tests pass |

## 9. Validation Scenarios

List the security and functional tests required to demonstrate that the design works.

## 10. Open Questions and Assumptions

Document unresolved decisions, assumptions and dependencies.

## 11. Final Recommendation

Summarise the simplest architecture that adequately meets the business and security requirements.