# Knowledge Integration & RAG — Architecture Assessment Template

Use this template when assessing a new knowledge integration requirement or reviewing an existing implementation.

Complete relevant sections based on available evidence. Do not invent missing information. Mark unknowns as assumptions or questions requiring validation.

---

# 1. Executive Summary

## Business requirement

[Describe what the application needs to achieve in business terms.]

## Recommended approach

[Summarise the recommended information-access architecture.]

## Why this approach?

[Explain why this approach is appropriate and why simpler or alternative options were not selected.]

## Key architectural decisions

1. [Decision]
2. [Decision]
3. [Decision]

## Key risks

1. [Risk]
2. [Risk]
3. [Risk]

---

# 2. Requirements and Information Needs

| Requirement | Information needed | Information type | Freshness requirement | Evidence required |
|---|---|---|---|---|
| [Requirement] | [Information] | [Structured/unstructured/live] | [Target] | [Yes/no and type] |

## User scenarios

| User scenario | Expected behaviour | Source of information |
|---|---|---|
| [Question or action] | [Expected response] | [Source] |

## Information requirements

- What questions must the application answer?
- What information must it retrieve?
- Does it need to perform actions?
- Does it need live operational data?
- What level of accuracy is expected?
- What should happen when evidence is insufficient?

---

# 3. Current-State Assessment

## Existing capabilities

| Capability | Existing implementation | Reuse possible? | Findings |
|---|---|---|---|
| Document storage | [Details] | [Yes/no/unknown] | [Findings] |
| Database | [Details] | [Yes/no/unknown] | [Findings] |
| Search | [Details] | [Yes/no/unknown] | [Findings] |
| APIs | [Details] | [Yes/no/unknown] | [Findings] |
| Identity | [Details] | [Yes/no/unknown] | [Findings] |
| Authorisation | [Details] | [Yes/no/unknown] | [Findings] |
| AI platform | [Details] | [Yes/no/unknown] | [Findings] |
| Monitoring | [Details] | [Yes/no/unknown] | [Findings] |

## Existing architecture constraints

- [Constraint]
- [Constraint]

## Reuse opportunities

- [Existing capability]
- [Existing capability]

## Gaps

- [Gap]
- [Gap]

---

# 4. Source-of-Truth Assessment

| Information domain | Source system | Owner | Authority | Format | Update frequency | Access restrictions |
|---|---|---|---|---|---|---|
| [Domain] | [System] | [Owner] | [Authoritative/copy] | [Format] | [Frequency] | [Restrictions] |

## Source considerations

- Is this the authoritative source?
- Are there multiple versions?
- How are updates communicated?
- How are deletions handled?
- Is the source accessible through an API, connector or export?
- Are source-system permissions available?

---

# 5. Information Access Architecture

## Selected patterns

| Information requirement | Selected pattern | Reason |
|---|---|---|
| [Requirement] | [RAG/API/search/database/hybrid] | [Reason] |

## Alternatives considered

| Option | Advantages | Disadvantages | Decision |
|---|---|---|---|
| [Option] | [Advantages] | [Disadvantages] | [Selected/rejected/deferred] |

## RAG justification

[Explain whether RAG is needed and what problem it solves.]

If RAG is not required, explain the simpler alternative.

## API integration justification

[Identify the information that must come from live business systems and why.]

---

# 6. Logical Architecture

## Architecture overview

[Insert architecture diagram or describe the logical components and their relationships.]

## Logical components

| Component | Responsibility | Existing or new? | Reason |
|---|---|---|---|
| Source system | [Responsibility] | [Existing/new] | [Reason] |
| Connector | [Responsibility] | [Existing/new] | [Reason] |
| Ingestion pipeline | [Responsibility] | [Existing/new/not required] | [Reason] |
| Document storage | [Responsibility] | [Existing/new] | [Reason] |
| Search/index | [Responsibility] | [Existing/new] | [Reason] |
| Retrieval service | [Responsibility] | [Existing/new] | [Reason] |
| Business API | [Responsibility] | [Existing/new] | [Reason] |
| AI orchestration | [Responsibility] | [Existing/new] | [Reason] |
| Identity and access | [Responsibility] | [Existing/new] | [Reason] |
| Monitoring and audit | [Responsibility] | [Existing/new] | [Reason] |

Do not create a separate component for every logical responsibility unless deployment, ownership, scale or security requirements justify it.

## Request flow

1. [User submits a request.]
2. [Application authenticates the user.]
3. [Application determines the permitted information scope.]
4. [Relevant retrieval and/or API calls occur.]
5. [The application assembles the required context.]
6. [The model generates a response.]
7. [The application validates and presents the response.]
8. [Sources, errors and relevant audit events are recorded.]

## Ingestion flow

Complete this section only if content ingestion is required.

1. [Source discovery.]
2. [Content extraction.]
3. [Validation and metadata enrichment.]
4. [Chunking or other processing.]
5. [Indexing.]
6. [Ingestion status and error handling.]
7. [Update, re-indexing and deletion.]

---

# 7. Retrieval and Content Strategy

## Retrieval approach

[Keyword, semantic, hybrid or other.]

## Content processing

| Decision | Recommendation | Rationale |
|---|---|---|
| File formats | [Formats] | [Rationale] |
| Text extraction | [Approach] | [Rationale] |
| OCR | [Required/not required] | [Rationale] |
| Chunking | [Approach] | [Rationale] |
| Metadata | [Fields] | [Rationale] |
| Embeddings | [Approach or not required] | [Rationale] |
| Ranking | [Approach] | [Rationale] |
| Context assembly | [Approach] | [Rationale] |

## Freshness and synchronisation

| Content type | Update mechanism | Freshness target | Failure handling |
|---|---|---|---|
| [Content] | [Scheduled/event/API] | [Target] | [Handling] |

## Deletion and retention

[Explain how source deletion, index deletion, retention and invalidation will be handled.]

---

# 8. Identity, Security and Governance

| Control | Design decision | Validation required |
|---|---|---|
| User authentication | [Decision] | [Test] |
| Delegated identity | [Decision] | [Test] |
| Role and attribute permissions | [Decision] | [Test] |
| Document-level access | [Decision] | [Test] |
| Tenant isolation | [Decision] | [Test] |
| Source-system access | [Decision] | [Test] |
| Sensitive information | [Decision] | [Test] |
| Prompt injection | [Decision] | [Test] |
| Tool/action permissions | [Decision] | [Test] |
| Audit | [Decision] | [Test] |
| Retention and deletion | [Decision] | [Test] |

## Threat and misuse scenarios

- Can a user retrieve information belonging to another user?
- Can one tenant retrieve another tenant's information?
- Can retrieved content influence the model to ignore application policies?
- Can the model expose sensitive content in its response?
- Can an unauthorised user trigger a business action?
- Can deleted or revoked content remain accessible through indexes or caches?

## Security assumptions

[List assumptions that need review by the appropriate security and data owners.]

---

# 9. Answer Grounding and Behaviour

| Scenario | Expected application behaviour |
|---|---|
| Sufficient evidence | [Answer with appropriate references] |
| Partial evidence | [Answer supported parts and identify gaps] |
| No evidence | [State that sufficient evidence was not found] |
| Conflicting evidence | [Identify conflict and sources] |
| Outdated content | [Disclose date or obtain current information] |
| Restricted content | [Do not disclose] |
| API unavailable | [Explain that current information cannot be confirmed] |
| Action requested | [Use an authorised business workflow] |

## Citation requirements

- Citation format: [Format]
- Source reference: [Document, page, section or record]
- Effective or update date: [Required/not required]
- Validation approach: [Approach]

---

# 10. Technology Assessment

Assess technologies against the actual environment and requirements.

| Capability | Existing option | Candidate alternatives | Selection criteria |
|---|---|---|---|
| Document storage | [Existing] | [Alternatives] | [Criteria] |
| Search | [Existing] | [Alternatives] | [Criteria] |
| Vector retrieval | [Existing] | [Alternatives] | [Criteria] |
| Ingestion | [Existing] | [Alternatives] | [Criteria] |
| Orchestration | [Existing] | [Alternatives] | [Criteria] |
| Model provider | [Existing] | [Alternatives] | [Criteria] |

## Technology recommendation

[Describe the selected technologies, why they fit, and which alternatives were rejected or deferred.]

Include:

- Existing platform alignment.
- Data residency and regulatory constraints.
- Security and access-control capabilities.
- Operational ownership and skills.
- Performance and scalability.
- Cost and licensing.
- Portability and lock-in.
- Integration complexity.

Do not select a technology simply because it is commonly used in RAG tutorials.

---

# 11. Quality and Evaluation Strategy

## Evaluation dataset

Describe the representative questions and expected evidence.

Include:

- Common user questions.
- Exact-match questions.
- Semantic questions.
- Multi-document questions.
- No-answer questions.
- Conflicting-source questions.
- Outdated-content questions.
- Permission-restricted questions.
- Cross-tenant negative tests.
- Live API questions.
- Action-related questions.

## Evaluation criteria

| Dimension | Measure | Target | Test method |
|---|---|---|---|
| Retrieval | Relevant source retrieval | [Target] | [Method] |
| Ranking | Relevant content position | [Target] | [Method] |
| Grounding | Claims supported by evidence | [Target] | [Method] |
| Citation | Source reference accuracy | [Target] | [Method] |
| Freshness | Update visibility | [Target] | [Method] |
| Security | Unauthorised retrieval prevented | [Target] | [Method] |
| Performance | End-to-end response time | [Target] | [Method] |
| Reliability | Dependency failure handling | [Target] | [Method] |
| Cost | Cost per request | [Target] | [Method] |

Targets must be agreed with the relevant business and technical owners. Do not invent success thresholds.

---

# 12. Operational Model

| Area | Operational approach | Owner |
|---|---|---|
| Ingestion monitoring | [Approach] | [Owner] |
| Failed document processing | [Approach] | [Owner] |
| Index freshness | [Approach] | [Owner] |
| Retrieval monitoring | [Approach] | [Owner] |
| Model usage and cost | [Approach] | [Owner] |
| Access audit | [Approach] | [Owner] |
| Data deletion | [Approach] | [Owner] |
| Incident management | [Approach] | [Owner] |
| Backup and recovery | [Approach] | [Owner] |
| Model/index upgrades | [Approach] | [Owner] |

---

# 13. Implementation Roadmap

| Phase | Scope | Deliverables | Exit criteria |
|---|---|---|---|
| 1. Discovery | Requirements and source assessment | Information map and architecture decision | Sources and access needs understood |
| 2. Foundation | Selected integration and retrieval capabilities | Minimum architecture | Core flow operational |
| 3. Pilot | Representative use cases | Working application | Evaluation criteria met |
| 4. Hardening | Security, reliability and performance | Tested controls and operational readiness | Risks accepted or resolved |
| 5. Expansion | Additional sources and use cases | Incremental capabilities | Agreed business outcomes achieved |

Adapt the phases to the size and risk of the actual solution. Do not introduce ceremony for a small application.

---

# 14. Acceptance Criteria

Write measurable criteria covering:

- Information correctness.
- Retrieval relevance.
- Answer grounding.
- Citation accuracy.
- Data freshness.
- Permission enforcement.
- Tenant isolation, where applicable.
- Failure handling.
- Performance.
- Operational monitoring.
- Cost.
- Retention and deletion.

| ID | Acceptance criterion | Validation method | Owner |
|---|---|---|---|
| AC-01 | [Criterion] | [Test] | [Owner] |
| AC-02 | [Criterion] | [Test] | [Owner] |
| AC-03 | [Criterion] | [Test] | [Owner] |

---

# 15. Risks, Assumptions and Open Decisions

## Risks

| Risk | Impact | Mitigation | Owner |
|---|---|---|---|
| [Risk] | [Impact] | [Mitigation] | [Owner] |

## Assumptions

- [Assumption]
- [Assumption]

## Open decisions

| Decision | Options | Decision owner | Required by |
|---|---|---|---|
| [Decision] | [Options] | [Owner] | [Date/milestone] |

## Final recommendation

[Summarise the selected architecture, key trade-offs, implementation priorities and outstanding conditions.]

**Architecture principle:** Give the application access to the information it needs, from the source that owns it, under the permissions that govern it. Use RAG where retrieval adds value—not as a default answer to every AI integration problem.