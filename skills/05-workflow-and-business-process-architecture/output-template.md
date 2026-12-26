# Workflow & Business Process Architecture — Design Output Template

Use this template when analysing a workflow requirement and producing an architecture recommendation.

The AI assistant should complete relevant sections, identify missing information, state assumptions, and avoid inventing business policies.

# 1. Executive Summary

## Business Objective

Describe the business outcome the process is intended to achieve.

## Proposed Approach

Summarise the recommended workflow architecture.

## Key Decisions

List the most important decisions and their rationale.

## Recommendation

Explain why the proposed approach is proportionate to the requirements.

# 2. Requirements

## Business Requirements

| ID | Requirement | Priority | Notes |
|---|---|---|---|
| BR-01 | | | |

## Functional Requirements

| ID | Requirement | Priority | Notes |
|---|---|---|---|
| FR-01 | | | |

## Non-Functional Requirements

Consider:

- Reliability
- Availability
- Performance
- Security
- Auditability
- Recoverability
- Scalability
- Maintainability
- Process configurability
- Data retention

| Requirement | Target or Expectation | Rationale |
|---|---|---|
| | | |

# 3. Current Architecture Assessment

## Existing Capabilities

Identify relevant application components, services, infrastructure and platforms.

## Existing Workflow or Approval Logic

Describe what already exists.

## Reusable Components

Identify capabilities that can be reused.

## Gaps

Describe the missing capabilities.

## Constraints

Identify architectural, technical, operational or organisational constraints.

# 4. Business Process Definition

## Process Name

## Business Owner

## Trigger

## Initiating Actor

## Inputs

## Expected Outcome

## Completion Conditions

## Rejection Behaviour

## Cancellation Behaviour

## Exception Behaviour

## Process Boundaries

Define where the process starts and ends, including which systems or teams own activities outside the boundary.

# 5. Actors and Responsibilities

| Actor or Role | Responsibility | Permitted Actions | Assignment Method |
|---|---|---|---|
| | | | |

## Decision Rights

Document who is authorised to make each business decision.

## Delegation

Describe whether delegation is permitted and how authority is validated.

## Separation of Duties

Identify conflicts of interest or prohibited combinations of responsibilities.

## Organisational Changes

Explain how manager, department, role or assignment changes affect active process instances.

# 6. Process Lifecycle

## State Definitions

| State | Business Meaning | Entry Condition | Exit Condition | Terminal? |
|---|---|---|---|---|
| | | | | |

## Process Diagram

```text
[Initial State]
       |
       v
[Process Stage]
       |
       v
[Decision]
       |
       +---- [Alternative Path]
       |
       v
[Next Stage]
       |
       v
[Final State]
```

Replace this illustrative diagram with the actual process model.

# 7. Transition Model

| Current State | Action or Trigger | Actor | Preconditions | Next State | Side Effects |
|---|---|---|---|---|---|
| | | | | | |

## Transition Validation

Describe how the system prevents:

- Invalid transitions
- Unauthorised actions
- Duplicate decisions
- Concurrent conflicting decisions
- Changes that invalidate previous approvals

# 8. Business Rules

| Rule ID | Rule | Evaluation Point | Outcome | Owner |
|---|---|---|---|---|
| | | | | |

Identify which rules are:

- Fixed application rules
- Configurable business policies
- External system decisions
- Human decisions
- Automated validation

Document unresolved policies as open decisions.

# 9. Workflow Architecture

## Selected Pattern

Choose the proposed approach:

- Application-managed state machine
- Database-backed workflow
- Background job orchestration
- Event-driven orchestration
- Workflow engine
- BPM platform
- Case management
- Hybrid architecture

## Rationale

Explain why the approach is appropriate.

## Alternatives Considered

| Option | Benefits | Limitations | Decision |
|---|---|---|---|
| | | | |

## Logical Architecture

```text
User / Initiating System
          |
          v
Application / Process API
          |
          v
Workflow Orchestration
          |
          +---- Business Rules
          |
          +---- Human Tasks
          |
          +---- Notifications
          |
          +---- External Integrations
          |
          v
Authoritative Business Data
```

Adapt the diagram to the proposed architecture.

# 10. Data Model

## Business Entities

| Entity | Purpose | Authoritative System |
|---|---|---|
| | | |

## Workflow Entities

| Entity | Purpose | Lifecycle |
|---|---|---|
| Process Instance | | |
| Workflow Task | | |
| Decision Record | | |
| Process History | | |

## Data Integrity

Describe:

- Request versioning
- Approval snapshots
- Concurrency controls
- Idempotency
- State persistence
- Data retention
- Audit integrity

# 11. Human Tasks and Notifications

## Task Assignment

Describe how tasks are assigned and reassigned.

## Notifications

| Event | Recipient | Channel | Retry or Recovery |
|---|---|---|---|
| | | | |

## Reminders and Escalation

Describe deadlines, reminders, escalation rules and ownership.

## Delegation

Describe the validation and audit requirements for delegated actions.

# 12. Integration and Execution

## External Systems

| System | Purpose | Interaction Pattern | Failure Handling |
|---|---|---|---|
| | | | |

## Execution Boundaries

Distinguish:

- Business approval
- Authorised execution
- Downstream acceptance
- Confirmed completion

## Reliability

Describe:

- Timeouts
- Retries
- Idempotency
- Reconciliation
- Compensation
- Manual recovery

# 13. Security and Audit

## Security Controls

| Control | Description | Enforcement Point |
|---|---|---|
| Authentication | | |
| Authorisation | | |
| Approval authority | | |
| Self-approval prevention | | |
| Request integrity | | |
| Delegation validation | | |

## Audit Requirements

| Event | Information Recorded | Access | Retention |
|---|---|---|---|
| | | | |

## Risks

Identify potential misuse, process bypass, unauthorised decisions and sensitive data exposure.

# 14. Process Versioning and Change

Describe:

- Process ownership
- Rule ownership
- Configuration governance
- Process definition versioning
- Behaviour of active process instances after a change
- Migration strategy
- Historical decision interpretation

# 15. Observability and Operations

Identify operational measures such as:

- Active process instances
- Pending approvals
- Overdue tasks
- Average process completion time
- Rejection rates
- Escalation frequency
- Failed transitions
- Integration failures
- Retry counts
- Payment or execution exceptions
- Processes requiring manual recovery

Define operational ownership and support procedures.

# 16. Implementation Plan

| Phase | Scope | Dependencies | Deliverables |
|---|---|---|---|
| 1 | Process definition and validation | Business owner | Approved process model |
| 2 | Core lifecycle and persistence | Architecture and data design | Workflow foundation |
| 3 | Actors, tasks and approvals | Identity and organisational data | Human task capability |
| 4 | Integration and recovery | External services | Execution and reconciliation |
| 5 | Audit, monitoring and testing | Operational readiness | Production readiness |

Adapt phases to the size of the implementation.

# 17. Acceptance Criteria

Write testable criteria covering:

- Successful process execution
- Valid state transitions
- Invalid transition rejection
- Actor authorisation
- Approval policy
- Self-approval prevention
- Rejection and resubmission
- Delegation and escalation
- Request modification
- Concurrent decisions
- Duplicate actions
- Integration failures
- Process recovery
- Audit history
- Notifications
- Process version changes

# 18. Risks and Open Decisions

| Item | Type | Impact | Proposed Resolution | Owner |
|---|---|---|---|---|
| | Risk / Assumption / Open Decision | | | |

# 19. Final Architecture Decision

## Decision

## Rationale

## Alternatives Rejected

## Consequences

## Outstanding Actions

## Review Required From

- Business process owner
- Solution architect
- Security
- Data owner
- Integration owner
- Operations
- Compliance or finance, where relevant

---

**Architecture principle: Design the process, responsibilities, decisions and recovery paths before implementing the workflow.**