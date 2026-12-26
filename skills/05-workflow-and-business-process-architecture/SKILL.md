# Workflow & Business Process Architecture

## Purpose

Help AI coding assistants analyse business processes and design reliable workflow architectures before implementing features that involve multiple steps, people, responsibilities, decisions, approvals, or business rules.

A request such as:

> "I want the system to approve a request only after my manager reviews it."

should not be treated as a simple UI requirement or a conditional statement.

It represents a business process that may require:

- Process definition and lifecycle management
- Workflow orchestration
- Business rules and decision logic
- Roles, responsibilities and delegation
- State transitions and validation
- Human tasks and approvals
- Notifications and deadlines
- Exception handling and recovery
- Audit history and accountability
- Integration with other systems

The goal is to help developers and AI assistants translate organisational behaviour into a proportionate, maintainable and reliable software design.

## Core Instruction

Before implementing a workflow-related feature, understand the business process it represents.

Do not immediately generate screens, database tables, status fields, or conditional logic.

First determine:

1. What business outcome is the process intended to achieve?
2. What triggers the process?
3. Who participates in it?
4. What responsibilities and decision rights do participants have?
5. What stages does the process pass through?
6. What conditions determine the next step?
7. What actions are permitted at each stage?
8. What happens when a decision is rejected, delayed, changed, or unavailable?
9. What records must be maintained?
10. What architectural approach is proportionate to the process complexity?

## 1. Inspect the Existing Application

Before proposing changes, inspect the current application and identify:

- Existing request, transaction, or case entities
- Current status and lifecycle models
- Existing authentication and authorisation
- User, employee, manager, department and organisation relationships
- Role and permission definitions
- Existing approval or review logic
- Notification services
- Background job and scheduling infrastructure
- Audit and activity history
- Existing workflow, case management or enterprise process platforms
- API and integration patterns
- Database transactions and consistency requirements

Identify what can be reused and what is missing.

Do not introduce a workflow engine, queue, service, or new data store merely because the feature involves multiple steps.

## 2. Discover the Business Process

Establish the process boundaries.

Document:

- Process name and business purpose
- Trigger and initiating actor
- Required input and business data
- Expected outcome
- Participants and responsibilities
- Process stages
- Decisions and branching conditions
- Completion conditions
- Rejection and cancellation behaviour
- Exception and escalation paths
- Business ownership

Distinguish between the happy path and alternative paths.

Ask for clarification only where missing information materially affects the design. Otherwise, state assumptions explicitly and identify them for review.

## 3. Model Process States and Transitions

Define the process lifecycle explicitly.

A workflow state represents the current business condition of a process instance.

A transition represents a permitted movement from one state to another.

For every transition, define:

- Current state
- Trigger or event
- Actor or responsible system
- Preconditions
- Business rules
- Required action
- Resulting state
- Side effects
- Failure behaviour

Do not allow arbitrary status updates that bypass the process rules.

Separate business states from technical execution states where necessary.

For example:

Business states:
- Draft
- Submitted
- Pending Manager Approval
- Pending Finance Review
- Approved
- Rejected
- Paid
- Cancelled

Technical execution states, if needed:
- Notification Pending
- Integration Pending
- Retry Scheduled
- Processing Failed

Avoid exposing technical processing states as business decisions unless users need them.

## 4. Model Roles, Responsibilities and Decision Rights

Identify who can perform each action and under which conditions.

Consider:

- Process initiator
- Request owner
- Assigned reviewer
- Manager or supervisor
- Delegated approver
- Finance or compliance reviewer
- Process administrator
- System actor

Do not assume that a user-selected manager is automatically authorised.

Determine how responsibility is established:

- Organisation hierarchy
- Manager relationship
- Role assignment
- Department or business unit
- Resource ownership
- Delegation rules
- Explicit workflow assignment

Consider changes to organisational relationships during an active workflow.

Define whether the assigned approver is fixed at submission or recalculated when the process reaches the approval stage.

Prevent self-approval, unauthorised decisions, and conflicts of interest where relevant.

Enforce permissions on the backend and workflow execution layer, not only in the UI.

## 5. Separate Workflow Orchestration from Business Rules

Workflow orchestration determines:

- What happens next
- Which activities must occur
- Which participants are involved
- Whether activities run sequentially or in parallel
- When the process waits
- How it resumes
- How failures and exceptions are handled

Business rules determine:

- Whether a request is eligible
- Whether approval is required
- Which approval level applies
- Which limits or conditions must be satisfied
- Whether an action is permitted
- Whether additional review is required

Keep business rules separate from process sequencing where doing so improves maintainability.

Avoid embedding complex approval policies directly into UI components or scattered application code.

For simple, stable workflows, a clear application-level state machine may be sufficient.

For complex, configurable, long-running or cross-system workflows, consider a dedicated workflow or process orchestration capability.

## 6. Evaluate the Workflow Architecture

Evaluate suitable approaches based on actual requirements.

Potential patterns include:

- Application-managed state machine
- Database-backed workflow
- Background jobs and event-driven orchestration
- Dedicated workflow engine
- Business process management platform
- Case management
- Existing enterprise workflow service
- Hybrid orchestration across application and enterprise systems

Compare options using:

- Process complexity
- Number of stages and branches
- Human interaction and waiting time
- Duration of process instances
- Frequency of process changes
- Business ownership and configurability
- Recovery and compensation requirements
- Concurrency and volume
- Audit and compliance requirements
- Integration requirements
- Operational capability
- Cost and technology complexity

Recommend the simplest approach that adequately satisfies the requirements.

## 7. Design for Human Tasks and Long-Running Processes

Human approvals may take minutes, days or weeks.

The process must not depend on keeping a web request, application session, or database transaction open while waiting for a person.

Consider:

- Durable process state
- Persistent task assignments
- Notifications and reminders
- Due dates and escalation
- Delegation and reassignment
- Resume behaviour after application restart
- Process versioning
- Changes to request data during review
- Withdrawal and cancellation
- Duplicate submissions and decisions

Use asynchronous orchestration when the process duration or external interactions make it appropriate.

## 8. Handle Exceptions and Recovery

Define behaviour for:

- Rejection
- Request withdrawal
- Approver unavailable
- Delegation
- Timeout
- Escalation
- Invalid or changed data
- Duplicate submission
- Duplicate approval action
- Notification failure
- External system failure
- Partial completion
- Retry
- Cancellation after downstream execution
- Uncertain integration outcome

Do not blindly retry operations that may create duplicate business effects.

Use idempotency, durable execution records, reconciliation, and compensating actions where appropriate.

Distinguish between retrying technical execution and repeating a business decision.

## 9. Preserve Auditability and Accountability

For meaningful business decisions, maintain an appropriate record of:

- Process instance
- Request and relevant version
- Previous and resulting state
- Action performed
- Actor identity
- Assigned responsibility
- Decision and reason
- Timestamp
- Rule or policy version, where relevant
- Changes to process assignments
- Relevant integration outcomes

Audit history should not be casually overwritten or deleted.

Define retention, privacy and access requirements.

An activity feed is not automatically an adequate audit trail.

## 10. Design Notifications and Integrations Carefully

Notifications communicate process events but should not themselves define the authoritative process state.

Consider:

- In-app notifications
- Email or messaging
- Reminders
- Escalation alerts
- Event-driven integration
- External approval systems
- ERP, HR, finance or case management integration

A notification failure should not silently corrupt the workflow.

Where downstream actions are involved, distinguish between approval and actual execution.

For example, an approved reimbursement is not necessarily a paid reimbursement.

## 11. Protect Workflow Integrity

Consider threats and failure modes such as:

- Self-approval
- Privilege escalation
- Approver manipulation
- Stale organisation hierarchy
- Request tampering after approval
- Duplicate execution
- Concurrent decisions
- Forged status updates
- Unauthorised cancellation
- Missing audit records
- Sensitive information exposed in notifications

Ensure the backend validates state, actor permissions, business rules and request integrity on every consequential action.

Do not rely on frontend controls for process enforcement.

## 12. Produce a Practical Architecture Recommendation

The final recommendation should include:

1. Business process summary
2. Requirements and assumptions
3. Current architecture assessment
4. Process model
5. State and transition model
6. Roles and responsibility model
7. Business rules and decision points
8. Proposed architecture and rationale
9. Data model and persistence requirements
10. Integration and notification design
11. Exception handling and recovery
12. Security and audit controls
13. Implementation plan
14. Acceptance criteria
15. Risks and open decisions

Explain why the chosen approach is appropriate and what alternatives were considered.

## 13. Implementation Boundaries

Before implementation:

- Confirm the process with the business owner.
- Confirm roles and decision rights.
- Confirm rejection, cancellation and escalation behaviour.
- Confirm which actions are reversible.
- Confirm audit and retention expectations.
- Identify high-impact or irreversible operations.
- Define testable process outcomes.

Do not silently invent business policies.

Do not modify production approval rules, bypass controls, or execute consequential business actions without appropriate authorisation.

## Guiding Principle

**A workflow is not just a sequence of screens or status values. It is an executable representation of a business process, its responsibilities, decisions, rules and outcomes.**

Design the process first. Then choose how the software should orchestrate it.