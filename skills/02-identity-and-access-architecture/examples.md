# Identity & Access Architecture — Examples

These examples demonstrate how the skill should guide an AI coding assistant.

## Example 1: Basic User Login

### User request

"I want users to register, log in and see their own profile."

### Architectural considerations

- User identity and account lifecycle.
- Authentication provider.
- Secure session management.
- User-to-profile relationship.
- Resource ownership.
- Backend authorisation.

### Expected recommendation

Use an established authentication framework or identity provider. Maintain a stable internal user ID and associate each profile with its owner.

Every profile retrieval request must verify that the authenticated user is authorised to access the requested profile.

### Important test

User A must not be able to retrieve User B's profile by changing the profile ID in the request.

---

## Example 2: Multi-Tenant SaaS Application

### User request

"I want companies to register and invite employees. Employees should only see information belonging to their company."

### Architectural considerations

- User identity.
- Organisation membership.
- Tenant isolation.
- Invitation and onboarding flows.
- Role-based access.
- Resource-level permissions.
- Tenant-aware background processing.

### Expected recommendation

Model users and organisations separately. Represent membership explicitly and enforce tenant access at backend and data-access boundaries.

Roles such as organisation administrator and employee should be scoped to the relevant organisation.

### Important test

An employee belonging to Company A must not access Company B's information by modifying a tenant identifier or resource ID.

---

## Example 3: Family Application with Shared Access

### User request

"I want parents to manage their children's information. Both parents should be able to access the same child profile."

### Architectural considerations

- Parent identities.
- Child profiles.
- Family membership.
- Parent-child relationships.
- Shared resource permissions.
- Invitation and approval processes.
- Sensitive data access.

### Expected recommendation

Do not assume that every child profile belongs to only one parent account.

Model family membership and explicit relationships between users and child profiles. Define what each relationship permits.

Consider whether some information is private to a parent, shared with another parent, or visible to other authorised family members.

### Important test

A parent must not automatically gain access to every child profile in the system simply because they have a parent role.

---

## Example 4: Enterprise Single Sign-On

### User request

"Our employees should log in using their company accounts."

### Architectural considerations

- Enterprise identity provider.
- OIDC or SAML federation.
- Identity mapping.
- User provisioning and deprovisioning.
- Role assignment.
- Session lifecycle.
- Access revocation.

### Expected recommendation

Integrate with the organisation's established identity provider rather than creating a separate employee password system.

Map federated identities to stable internal user records. Define how organisation membership and permissions are established and withdrawn.

### Important test

When an employee leaves the organisation or loses access, the application's access should be withdrawn according to the agreed identity lifecycle.

---

## Example 5: Administrator and Customer Permissions

### User request

"Customers should manage their orders, while administrators should manage all orders."

### Architectural considerations

- Role-based permissions.
- Resource ownership.
- Administrative privileges.
- API enforcement.
- Auditability.

### Expected recommendation

Use roles to distinguish general capabilities, but enforce resource-level ownership for customer operations.

An administrator's broader access should be explicitly granted, limited to the required scope and audited.

### Important test

A customer cannot access another customer's order, even when they know its order ID.

---

## Example 6: Existing Application Review

### User request

"Review my existing authentication implementation and identify security and architecture improvements."

### Expected behaviour

The AI assistant should:

1. Inspect the current identity provider and authentication implementation.
2. Trace login and session flows.
3. Identify where permissions are checked.
4. Review API resource ownership enforcement.
5. Inspect tenant boundaries, if applicable.
6. Identify exposed secrets and unsafe token handling.
7. Review relevant tests.
8. Report findings by severity.
9. Recommend incremental improvements.

It should not immediately replace the existing authentication implementation.