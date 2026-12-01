# Database Architecture Assessment

## 1. Executive recommendation

**Recommendation:**  
**Why:**  
**What should change:**  
**What should remain as-is:**  
**Confidence:** High / Medium / Low  
**Key assumptions:**

## 2. Requirement and behaviour

- User/business expectation:
- Data to be stored:
- Who owns and accesses it:
- Durability and retention:
- Read/write patterns:
- Consistency and transaction needs:
- Scale and performance expectations:
- Security/privacy constraints:

## 3. Existing architecture findings

List only verified findings from repository/configuration inspection.

- Current database(s):
- Data access technology:
- Existing storage/cache/search:
- Identity and tenant model:
- Relevant entities and migrations:
- Existing conventions worth reusing:

If not inspected, state: "Repository/infrastructure not available; this is a reference recommendation."

## 4. Data classification

| Data category | Durability | Access pattern | Ownership | Proposed store |
|---|---|---|---|---|

## 5. Options and trade-offs

| Option | Why it fits | Limitations / costs | Decision |
|---|---|---|---|

Explain why the recommended option is preferable to the main alternatives.

## 6. Recommended design

- Data model:
- Ownership and tenant boundaries:
- Read/write paths:
- Indexes and constraints:
- Retention and deletion:
- Backup and recovery:
- API/service boundaries:

## 7. Security and privacy

- Authentication assumptions:
- Server-side authorisation:
- Tenant isolation:
- Sensitive data minimisation:
- Encryption and secrets:
- Logging and audit:
- Retention/deletion:

## 8. Implementation plan

| Step | Change | Dependencies | Validation |
|---|---|---|---|

## 9. Acceptance criteria

- [ ] Data persists for the required lifecycle.
- [ ] Correct user/tenant can access it.
- [ ] Cross-user/tenant access is prevented.
- [ ] Updates and deletion behave correctly.
- [ ] Failure and retry behaviour is understood.
- [ ] Performance is appropriate for expected usage.
- [ ] Migration and rollback are addressed.
- [ ] Backup and restore expectations are addressed.

## 10. Risks and open questions

List material risks, unknowns, assumptions, and the evidence needed to resolve them.

## 11. Approval boundary

State what can be implemented safely after approval. Identify destructive, production, infrastructure, or security-sensitive actions that require separate explicit approval.
