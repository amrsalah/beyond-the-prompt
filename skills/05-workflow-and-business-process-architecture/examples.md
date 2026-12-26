# Workflow & Business Process Architecture — Examples

This document provides practical examples for applying the Workflow & Business Process Architecture skill.

The examples illustrate how to translate business requirements into process models, architecture decisions and implementation guidance.

---

## Example 1 — Employee Expense Reimbursement

### Business Request

"I want employees to submit expense reimbursement requests. Their manager should review them, and Finance should validate approved requests before payment."

### Why This Is More Than a CRUD Feature

A basic implementation might create an expense record with a status field:

- Submitted
- Approved
- Rejected
- Paid

Then expose buttons to update the status.

But this does not adequately define:

- Who can approve
- Whether a manager can approve their own expenses
- Whether Finance is mandatory
- What happens after rejection
- Whether an employee can change an approved request
- How to handle missing receipts
- Whether approval triggers payment
- What happens if the payment service fails
- How to maintain a reliable decision history

The system needs to represent the actual business process.

### Step 1: Define the Process

| Attribute | Definition |
|---|---|
| Process | Expense Reimbursement |
| Trigger | Employee submits a reimbursement request |
| Business outcome | Valid expense reviewed, approved and paid |
| Initiator | Employee |
| First reviewer | Employee's assigned manager |
| Second reviewer | Finance |
| Completion | Payment confirmed |
| Rejection | Request returned or rejected according to policy |
| Audit | Submission, review decisions, changes and payment outcomes |

### Step 2: Define the Lifecycle

```text
Draft
  |
  v
Submitted
  |
  v
Pending Manager Approval
  |
  +---- Reject ----> Rejected
  |                    |
  |                    +---- Resubmit, if permitted
  |
  +---- Approve
           |
           v
    Pending Finance Review
           |
           +---- Reject ----> Rejected
           |
           +---- Approve
                    |
                    v
             Approved for Payment
                    |
                    v
              Payment Pending
                    |
                    +---- Failure ----> Payment Exception
                    |
                    +---- Success ---> Paid
```

This model distinguishes business approval from payment execution.

### Step 3: Define the Actors

| Actor | Responsibility |
|---|---|
| Employee | Create, submit and view own request |
| Manager | Review business justification and approve or reject |
| Finance | Validate policy, documentation and financial eligibility |
| Payment service | Execute payment |
| Workflow system | Assign tasks, validate transitions and coordinate activities |
| Administrator | Manage authorised configuration and resolve operational exceptions |

### Step 4: Define the Rules

- Only the request owner can submit their own draft.
- Required expense details and supporting documents must be present before submission.
- The manager is resolved using an authoritative organisational relationship.
- The request owner cannot approve their own request.
- Only the assigned manager or an authorised delegate can perform the manager review.
- Finance review occurs only after manager approval.
- Finance may reject requests that fail policy or documentation checks.
- Rejection must capture a reason.
- Resubmission follows defined policy and returns the request to the appropriate review stage.
- Approved financial details cannot be changed silently.
- Material changes invalidate previous approvals or require a defined reapproval path.
- Payment execution must be idempotent.
- A payment timeout must not be interpreted as confirmed failure.
- Every consequential decision and transition is recorded.

These are illustrative policies. The business owner must confirm the actual rules.

### Step 5: Define the Transition Model

| Current State | Action | Actor | Validation | Next State |
|---|---|---|---|---|
| Draft | Submit | Employee | Required fields and documents present | Pending Manager Approval |
| Pending Manager Approval | Approve | Assigned manager | Authority valid, request unchanged | Pending Finance Review |
| Pending Manager Approval | Reject | Assigned manager | Rejection reason captured | Rejected |
| Pending Finance Review | Approve | Finance | Policy and documentation validated | Approved for Payment |
| Pending Finance Review | Reject | Finance | Reason captured | Rejected |
| Approved for Payment | Initiate payment | Workflow | Payment not already initiated | Payment Pending |
| Payment Pending | Confirm success | Payment integration | Valid payment confirmation | Paid |
| Payment Pending | Record exception | Workflow | Outcome unresolved or failed | Payment Exception |

### Step 6: Consider the Architecture

**Option A — Application-managed state machine**

Suitable if:

- Expense reimbursement is a small application feature.
- Process stages are stable.
- The number of branches is limited.
- Existing application infrastructure can reliably persist state and execute transitions.

Advantages:
- Simpler deployment
- Lower platform overhead
- Easier initial implementation

Risks:
- Workflow logic may become tightly coupled to application code.
- Complex recovery and process versioning may require additional engineering.

**Option B — Dedicated workflow engine**

Suitable if:

- Expense reimbursement is one of many enterprise workflows.
- Processes are long-running and require durable orchestration.
- Delegation, escalation, retries and recovery are substantial.
- Business-controlled process changes are required.
- Multiple systems participate in the process.

Advantages:
- Explicit process modelling
- Durable orchestration
- Reusable workflow capabilities
- Better support for long-running tasks and recovery

Trade-offs:
- Additional infrastructure and operational ownership
- New development and monitoring patterns
- Potential licensing or platform costs

**Recommendation**

Start with an explicit, durable application-level state machine if the process is simple and stable.

Consider a workflow engine when the organisation needs reusable orchestration across multiple complex business processes.

Do not introduce a workflow engine just to implement two approval steps.

### Step 7: Illustrative Data Model

```text
ExpenseRequest
- id
- requesterId
- amount
- currency
- expenseCategory
- businessPurpose
- submittedAt
- currentState
- requestVersion
- policyVersion

WorkflowInstance
- id
- businessEntityId
- processDefinition
- processVersion
- currentState
- startedAt
- completedAt

WorkflowTask
- id
- workflowInstanceId
- taskType
- assignedUserId
- assignedRole
- status
- dueAt
- completedAt

ApprovalDecision
- id
- workflowInstanceId
- taskId
- actorId
- decision
- reason
- requestVersion
- createdAt

WorkflowHistory
- id
- workflowInstanceId
- previousState
- newState
- action
- actorId
- timestamp
- correlationId

PaymentExecution
- id
- expenseRequestId
- idempotencyKey
- externalReference
- executionStatus
- lastOutcome
- createdAt
- updatedAt
```

This is an illustrative logical model, not a mandatory schema. Some entities may be combined or provided by an existing workflow platform.

### Step 8: Example Process Interaction

1. Employee creates an expense request.
2. Employee submits the request.
3. Backend validates the request and records its submitted version.
4. Workflow resolves the employee's manager.
5. A manager review task is created.
6. Manager receives a notification and opens the request.
7. Backend validates that the manager is authorised and the request is still awaiting their decision.
8. Manager approves or rejects.
9. The decision and transition are recorded.
10. If approved, Finance receives a review task.
11. Finance validates the request and makes a decision.
12. Once approved, the workflow initiates payment.
13. Payment outcome is recorded.
14. The employee receives a final status notification.

### Step 9: Acceptance Criteria

- An employee can submit a valid expense request.
- A request cannot proceed to Finance before manager approval.
- An unauthorised user cannot approve the request by directly calling the API.
- The request owner cannot approve their own expense.
- Rejection requires a reason.
- The request cannot be silently modified after approval.
- Duplicate approval actions do not create duplicate decisions.
- Duplicate payment execution is prevented.
- A payment timeout is handled without blindly initiating another payment.
- The complete decision history can be retrieved by authorised users.
- The process can resume after application restart.
- Each business state has clearly defined permitted actions.

---

## Example 2 — Purchase Request with Approval Thresholds

### Business Request

"I want employees to raise purchase requests. Small purchases should need manager approval, while larger purchases should require additional Finance or department approval."

### Architectural Questions

- Are approval thresholds fixed or configurable?
- Is the threshold based on amount, currency, department or category?
- Can multiple approvers act in parallel?
- Is sequential approval required?
- What happens if the request amount changes?
- Who can amend the approval policy?
- Do active requests follow the old or new policy?

### Architecture Considerations

The process requires both orchestration and a business rules capability.

The workflow coordinates the stages.

The rules determine the required approval path.

Illustrative logic:

```text
Request Submitted
       |
       v
Evaluate Purchase Policy
       |
       +---- Within Manager Limit
       |           |
       |           v
       |    Manager Approval
       |
       +---- Above Manager Limit
                   |
                   v
            Manager Approval
                   |
                   v
            Finance Approval
                   |
                   v
        Department Approval
                   |
                   v
              Approved
```

The actual approval policy should be configured and governed according to business requirements, not assumed by the AI assistant.

### Key Design Decisions

- Store the policy version used when the workflow starts.
- Determine whether approval thresholds can change while a request is in progress.
- Require reapproval if material request attributes change.
- Ensure all required approvals are completed before execution.
- Support parallel approval only when business policy allows it.
- Record the rule outcome and approval decisions.
- Prevent the requester from manipulating the process by changing the amount after approval.

### Architecture Recommendation

For a small application with fixed thresholds, a well-structured rules module and state machine may suffice.

For enterprise procurement with changing policies, multiple business units, audit requirements and configurable approval matrices, consider a governed business rules and workflow platform.

---

## Example 3 — Customer Onboarding

### Business Request

"I want a customer to register, provide documents, pass verification and become an active customer."

### Process Characteristics

- Multiple stages
- External document collection
- Potentially long-running
- Verification and compliance decisions
- Human review for exceptions
- Integration with external systems
- Sensitive customer data
- Rejection and resubmission

### Illustrative Lifecycle

```text
Registration Started
        |
        v
Information Submitted
        |
        v
Document Validation
        |
        +---- Missing Documents ---> Awaiting Customer
        |
        v
Verification
        |
        +---- Manual Review -------> Under Review
        |
        +---- Rejected ------------> Rejected
        |
        v
Approved for Activation
        |
        v
Customer Activation
        |
        v
Active
```

### Architectural Considerations

- Customer data may be stored in an authoritative customer system.
- Workflow state may be maintained separately from customer master data.
- Document storage should be designed for access control, retention and privacy.
- External verification may be asynchronous.
- Human review tasks should be durable.
- The system should distinguish approval from successful customer activation.
- Rejected customers may need a controlled resubmission path.
- External integration outcomes must be reconciled.

### Pattern

A durable workflow engine or case management platform may be appropriate if onboarding spans multiple systems, includes manual review, and requires long-running exception handling.

---

## Example 4 — AI-Assisted Approval Workflow

### Business Request

"I want an AI assistant to review expense requests, check policy compliance and recommend whether they should be approved."

### Architectural Concern

AI can assist a process, but its recommendation should not automatically become an authorised business decision.

### Possible Design

```text
Expense Submitted
       |
       v
Deterministic Validation
       |
       v
AI-Assisted Policy Review
       |
       v
Recommendation + Evidence
       |
       v
Authorised Human Reviewer
       |
       +---- Approve
       |
       +---- Reject
       |
       v
Workflow Continues
```

### Considerations

- AI recommendations are not authoritative approval decisions unless the organisation explicitly defines and governs that authority.
- Rules such as required documents, financial limits and user permissions should be enforced deterministically where possible.
- AI should provide evidence, reasoning summaries and uncertainty indicators.
- Human reviewers should be able to inspect the relevant source information.
- The process should record whether a decision was made by a human, an automated rule, or an AI-assisted mechanism.
- Consequential automated decisions require appropriate governance, validation, monitoring and appeal or review mechanisms.
- AI output must not bypass backend authorisation or process state validation.

### Recommendation

Use AI as a controlled participant in the workflow rather than allowing it unrestricted authority over the process.

---

## Example 5 — Leave Request with Delegation and Escalation

### Business Request

"Employees submit leave requests. Their manager approves them. If the manager is unavailable, the request should be delegated or escalated."

### Questions

- How is manager availability determined?
- Who can delegate approval authority?
- Is delegation time-limited?
- Can the delegate approve all request types?
- What happens when the original manager returns?
- When does escalation occur?
- Is escalation a reassignment or a separate approval stage?
- Can the request be withdrawn while pending?

### Architectural Considerations

The workflow must maintain a durable approval task and an authoritative assignment.

The process should distinguish:

- Original approver
- Current assigned approver
- Delegated approver
- Escalation recipient
- Decision maker

Delegation should not simply change a display name.

The system should validate that the delegate is authorised to perform the action, record the assignment change, and preserve the decision history.

### Recommendation

A state machine may be sufficient for a simple leave process.

A workflow platform may be appropriate when delegation, escalation, absence management and configurable organisational rules are shared across many processes.

---

## General Lessons

Across these examples:

- A status field alone does not define a workflow.
- A sequence of screens does not define a business process.
- A notification does not establish authority.
- An approval is not necessarily execution.
- Business rules and orchestration have different responsibilities.
- Human tasks need durable assignment and lifecycle management.
- Rejection, cancellation and recovery are first-class process paths.
- Process history must preserve accountability.
- The correct architecture depends on complexity, risk, business ownership and change frequency.

**The objective is not to introduce a workflow engine into every application. It is to design a process that remains correct when the happy path is no longer the only path.**