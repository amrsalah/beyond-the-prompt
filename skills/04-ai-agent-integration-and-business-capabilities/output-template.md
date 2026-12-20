# AI Agent Integration Architecture — Assessment & Design

Use this template when assessing or designing an AI application's interaction with external systems, APIs, tools, and business capabilities.

---

## 1. Executive Summary

**Business objective:**

[Describe what the AI application or agent needs to achieve.]

**Recommended architecture:**

[Summarise the recommended integration approach.]

**Key decisions:**
- [Decision 1]
- [Decision 2]
- [Decision 3]

**Main risks:**
- [Risk 1]
- [Risk 2]

## 2. Business Requirements

| Requirement | Description | Priority |
|---|---|---|
| [Requirement] | [Description] | [High/Medium/Low] |

### User journeys

[Describe the expected user interactions and business outcomes.]

## 3. Interaction Classification

| Interaction | Read / Write / Execute | Business purpose | Consequence |
|---|---|---|---|
| [Capability] | [Type] | [Purpose] | [Risk] |

Identify which interactions require multiple capabilities or steps.

## 4. Current Architecture Assessment

**Existing application architecture:**

[Describe the frontend, backend, agent framework, and existing integration patterns.]

**Existing capabilities:**

| Component | Existing technology | Reuse opportunity | Gap |
|---|---|---|---|
| [Component] | [Technology] | [Opportunity] | [Gap] |

**Constraints and dependencies:**

[List known technical, organisational, and operational constraints.]

## 5. Business Capability and Ownership Map

| Capability | Owning system | Existing API / service | Owner | Available? |
|---|---|---|---|---|
| [Capability] | [System] | [API] | [Team] | [Yes/No/Unknown] |

Identify authoritative systems and avoid duplicating business logic.

## 6. Integration Approach

**Selected approach:**

[Direct backend integration / Tool adapter / MCP server / Enterprise integration layer / Workflow engine / Hybrid.]

**Why this approach:**

[Explain the decision and alternatives considered.]

| Option | Benefits | Limitations | Decision |
|---|---|---|---|
| [Option] | [Benefits] | [Limitations] | [Selected/Rejected] |

## 7. Logical Architecture

[Insert a component diagram showing the user interface, agent, tool boundary, security controls, business services, external systems, and observability.]

### Component responsibilities

| Component | Responsibility |
|---|---|
| User interface | [Responsibility] |
| Agent / orchestrator | [Responsibility] |
| Tool registry | [Responsibility] |
| Tool adapter | [Responsibility] |
| Security and policy controls | [Responsibility] |
| Business services | [Responsibility] |
| External systems | [Responsibility] |
| Audit and observability | [Responsibility] |

## 8. Tool and Capability Contracts

For each tool, document:

### [Tool name]

**Purpose:**

[Business purpose.]

**Owning system:**

[System or service.]

**Operation type:**

[Read / Search / Create / Update / Delete / Execute.]

**Input schema:**

[Fields, data types, required fields, constraints.]

**Output schema:**

[Fields, data types, status, source, timestamp.]

**Authentication:**

[Required identity and authentication method.]

**Authorisation:**

[Who may invoke this capability and under what conditions.]

**Validation:**

[Business and technical validation.]

**Failure behaviour:**

[Expected errors and handling.]

Repeat for every exposed capability.

## 9. Execution and Orchestration Flow

[Insert a sequence diagram or workflow.]

Describe:
1. User intent.
2. Agent interpretation.
3. Tool selection.
4. Input validation.
5. Authentication and authorisation.
6. Confirmation and approval, where required.
7. Business operation.
8. Result verification.
9. User response.

Identify which state must be maintained outside the model.

## 10. Identity and Security

| Control | Design decision |
|---|---|
| User authentication | [Decision] |
| Identity propagation | [Decision] |
| Tool-level authorisation | [Decision] |
| Resource ownership | [Decision] |
| Service identity | [Decision] |
| Tenant isolation | [Decision] |
| Secrets management | [Decision] |
| Sensitive data handling | [Decision] |
| Prompt injection protection | [Decision] |
| Tool allowlisting | [Decision] |

## 11. Read and Write Controls

| Capability | Read / Write | Confirmation | Approval | Audit |
|---|---|---|---|---|
| [Capability] | [Type] | [Required?] | [Required?] | [Required?] |

Document the rules for consequential actions.

## 12. Data Freshness and Reliability

| Data / capability | Source | Freshness requirement | Cache policy | Fallback |
|---|---|---|---|---|
| [Data] | [Source] | [Requirement] | [Policy] | [Behaviour] |

Document:
- Timeout policies.
- Retry limits and backoff.
- Rate-limit handling.
- Circuit breaking where applicable.
- Idempotency.
- Duplicate prevention.
- Uncertain outcomes.
- Asynchronous processing.
- Reconciliation.

## 13. Observability and Audit

| Event | Required information |
|---|---|
| Tool invocation | Tool name, timestamp, correlation ID |
| Authorisation | Decision and policy reference |
| Approval | Approver and decision |
| Execution | Operation ID and downstream system |
| Completion | Verified result and status |
| Failure | Error category and recovery status |

Define log retention, sensitive-data redaction, monitoring, and alerting.

## 14. Security and Operational Risks

| Risk | Impact | Mitigation | Owner |
|---|---|---|---|
| Excessive tool permissions | [Impact] | [Mitigation] | [Owner] |
| Duplicate execution | [Impact] | [Mitigation] | [Owner] |
| Stale information | [Impact] | [Mitigation] | [Owner] |
| Prompt injection | [Impact] | [Mitigation] | [Owner] |
| Downstream outage | [Impact] | [Mitigation] | [Owner] |

## 15. Implementation Plan

| Phase | Scope | Deliverables | Validation |
|---|---|---|---|
| 1. Foundation | [Scope] | [Deliverables] | [Tests] |
| 2. Read capabilities | [Scope] | [Deliverables] | [Tests] |
| 3. Controlled writes | [Scope] | [Deliverables] | [Tests] |
| 4. Production readiness | [Scope] | [Deliverables] | [Tests] |

## 16. Acceptance Criteria

- [ ] The agent only accesses approved capabilities.
- [ ] All tool inputs are validated.
- [ ] Authentication and authorisation are enforced server-side.
- [ ] Business rules remain in authoritative services.
- [ ] Read and write operations have appropriate controls.
- [ ] Consequential actions require the correct confirmation or approval.
- [ ] Timeouts and retries are handled safely.
- [ ] Duplicate execution is controlled.
- [ ] Operation outcomes are verified.
- [ ] Tool calls and business operations are traceable.
- [ ] Sensitive information and credentials are protected.
- [ ] Failure scenarios have been tested.
- [ ] Operational ownership is defined.

## 17. Assumptions and Open Decisions

| Item | Type | Description | Owner | Status |
|---|---|---|---|---|
| [Item] | [Assumption / Decision / Question] | [Details] | [Owner] | [Open/Closed] |

## 18. Final Architecture Recommendation

Summarise:
- What capabilities the AI needs.
- Which systems own them.
- How the agent accesses them.
- What it is allowed to do.
- How actions are controlled.
- How successful execution is verified.
- How the solution will be operated.

**Architecture principle: The agent may coordinate business capabilities, but the application and business systems remain responsible for identity, permissions, business rules, and execution.**