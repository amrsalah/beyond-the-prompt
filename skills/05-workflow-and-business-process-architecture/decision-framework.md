# Workflow & Business Process Architecture — Decision Framework

Use this framework to assess workflow requirements, discover process behaviour, compare implementation approaches, and produce a defensible architecture recommendation.

## 1. Understand the Business Need

Describe the business outcome rather than the requested screen or technical implementation.

| Question | Purpose |
|---|---|
| What business outcome is required? | Establish the objective |
| What triggers the process? | Identify initiation |
| Who initiates it? | Establish responsibility |
| What information is required? | Define inputs |
| What constitutes success? | Define completion |
| What happens when the request is rejected? | Identify alternative paths |
| Does the process involve money, access, compliance or other consequential decisions? | Establish risk and control needs |

Example:

"The employee submits an expense reimbursement request. Their manager reviews the business justification. Finance validates policy compliance and supporting documents. Once approved, the request is sent for payment."

This is a process requirement, not merely an approval button.

## 2. Determine Process Complexity

Classify the workflow to help determine the appropriate implementation pattern.

| Dimension | Simple | Moderate | Complex |
|---|---|---|---|
| Stages | Few fixed stages | Several stages | Many stages and subprocesses |
| Branching | Simple conditions | Multiple decision paths | Dynamic routing and complex policies |
| Participants | One or two fixed roles | Multiple roles | Dynamic assignment and delegation |
| Duration | Short-lived | Hours or days | Weeks, months or longer |
| Process changes | Rare | Occasional | Frequent or business-configurable |
| Exceptions | Limited | Several defined paths | Extensive recovery and compensation |
| Integration | Local application | A few external services | Multiple systems and distributed execution |
| Audit needs | Basic history | Decision traceability | Strong accountability and formal controls |

Do not use this table as a rigid scoring algorithm.

A simple process can still require strong controls if its business impact is high.

## 3. Discover the Process Lifecycle

Identify:

- Initial state
- Intermediate states
- Decision states
- Waiting states
- Successful terminal states
- Rejected terminal states
- Cancelled terminal states
- Exception and recovery states

For every state, define:

- Meaning
- Allowed actors
- Permitted actions
- Required data
- Entry conditions
- Exit conditions
- Next possible states

### Example lifecycle

```text
Draft
  |
  v
Submitted
  |
  v
Pending Manager Approval
  |
  +---- Rejected ----> Rejected
  |
  +---- Approved
           |
           v
    Pending Finance Review
           |
           +---- Rejected ----> Rejected
           |
           +---- Approved
                    |
                    v
             Approved for Payment
                    |
                    v
                 Paid
```

Additional paths may include:

- Draft → Cancelled
- Submitted → Withdrawn
- Pending Approval → Escalated
- Pending Approval → Reassigned
- Rejected → Resubmitted, if policy permits

Avoid creating states that have no meaningful business definition or operational purpose.

## 4. Define Transition Rules

Use a transition matrix.

| Current State | Action | Actor | Condition | Next State |
|---|---|---|---|---|
| Draft | Submit | Request owner | Required fields valid | Submitted |
| Submitted | Assign reviewer | Workflow | Reviewer resolved | Pending Manager Approval |
| Pending Manager Approval | Approve | Assigned manager | Authorised and request unchanged | Pending Finance Review |
| Pending Manager Approval | Reject | Assigned manager | Rejection reason supplied | Rejected |
| Pending Finance Review | Approve | Finance reviewer | Policy checks passed | Approved for Payment |
| Pending Finance Review | Reject | Finance reviewer | Rejection reason supplied | Rejected |
| Approved for Payment | Execute payment | Payment service | Payment accepted | Paid |

For each transition, verify:

- Is the action valid in the current state?
- Is the actor authorised?
- Are required conditions satisfied?
- Is the request data still valid?
- Is the action idempotent?
- Does it trigger side effects?
- Can the action be reversed?
- Is an audit record required?
- What happens if execution fails?

## 5. Define Roles and Responsibility

Identify the process actors and the basis of their authority.

| Actor | Responsibility | Typical Permissions |
|---|---|---|
| Request owner | Initiates and manages own request | Create, submit, view, withdraw where allowed |
| Assigned manager | Reviews business justification | Approve, reject, request changes |
| Finance reviewer | Validates financial policy | Validate, approve, reject |
| Process administrator | Manages workflow configuration | Configure and administer within controls |
| System | Executes workflow transitions | Perform defined automated actions |

Determine:

- How the manager is resolved
- Whether assignment is fixed or dynamic
- What happens if the manager changes
- Whether delegation is allowed
- Whether the delegate has the same authority
- Whether self-approval is prohibited
- Whether separation of duties is required
- Whether administrators can override decisions
- Whether overrides require justification and audit

## 6. Separate Process Logic from Business Rules

| Concern | Workflow Orchestration | Business Rules |
|---|---|---|
| Move request to next stage | Yes | No |
| Wait for manager review | Yes | No |
| Determine approval threshold | No | Yes |
| Determine whether request is eligible | No | Yes |
| Assign the next task | Yes | May supply assignment criteria |
| Determine whether additional approval is required | Coordinates | Decides |
| Handle timeout and escalation | Coordinates | May define thresholds |
| Validate a financial policy | Invokes | Determines policy outcome |

A workflow engine may support both orchestration and rule execution, but keep the concepts logically distinct.

## 7. Select an Implementation Pattern

| Pattern | Appropriate When | Main Considerations |
|---|---|---|
| Application-managed state machine | Small, stable workflows within one application | Simple, but logic can become tightly coupled |
| Database-backed workflow | Process needs durable state and modest complexity | Requires careful transition validation and concurrency handling |
| Background jobs | Scheduled or asynchronous steps | Not sufficient alone for complex human process management |
| Event-driven orchestration | Multiple systems react to process events | Requires correlation, idempotency and observability |
| Dedicated workflow engine | Long-running, branching, human-in-the-loop processes | Additional platform, deployment and operational complexity |
| BPM platform | Business-managed process models, governance and broad process portfolio | Licensing, platform ownership and integration |
| Case management | Work is organised around evolving cases and human decisions | Flexible case state, assignment and history |
| Hybrid architecture | Process spans applications and enterprise platforms | Clear ownership and boundaries are essential |

### Decision guidance

Prefer application-level orchestration when:

- The workflow is small and stable.
- The process is owned by one application.
- There are few branches or exceptions.
- The existing stack already supports durable state.
- Business users do not need to modify process definitions.

Consider a dedicated workflow capability when:

- Processes are long-running.
- There are many stages, branches or parallel activities.
- Business users need controlled process configuration.
- Processes span multiple systems.
- Recovery, compensation and observability are important.
- Many process types share common orchestration needs.

Consider case management when:

- A case evolves through human investigation.
- Activities are not always strictly sequential.
- Evidence, comments, assignment and decisions matter.
- The case may require flexible handling rather than a predetermined sequence.

Do not choose a workflow engine solely because a process has multiple approval steps.

## 8. Evaluate Data and Persistence

Determine whether the application needs separate representations for:

- Business request
- Process instance
- Workflow state
- Assigned task
- Approval decision
- Business rule result
- Process history
- Audit event
- Notification
- Integration execution

Consider:

- Whether the process state is durable
- Whether the request can be edited after submission
- How approved data is protected from changes
- Whether the process needs a snapshot of relevant business data
- How process versions are handled
- How concurrent actions are prevented
- Whether historical decisions remain interpretable after rules change

Avoid duplicating authoritative business data without a clear reason.

## 9. Evaluate Human Tasks

For every human task, define:

- Assigned actor or group
- Assignment resolution
- Available actions
- Required inputs
- Due date
- Reminder policy
- Escalation policy
- Delegation rules
- Reassignment rules
- Completion criteria
- Access permissions

A human task is a durable business responsibility, not simply a notification.

## 10. Evaluate Reliability and Recovery

Identify the process behaviour when:

- The application restarts
- A task is not completed
- A notification fails
- An external system is unavailable
- A payment or other operation times out
- The same event arrives more than once
- Two users act concurrently
- A request changes during review
- A downstream system succeeds but the response is lost

Consider:

- Durable execution
- Idempotency keys
- Retry policies
- Dead-letter handling
- Reconciliation
- Compensation
- Manual recovery
- Process monitoring
- Operational ownership

Never assume a timeout means the downstream operation failed.

## 11. Define Security and Audit Requirements

Assess:

- Authentication
- Actor authorisation
- Resource ownership
- Approval authority
- Separation of duties
- Self-approval prevention
- Delegation validation
- State-transition enforcement
- Request integrity
- Sensitive data exposure
- Audit retention
- Administrator overrides

Define which events require an audit record and who can view them.

## 12. Assess Process Change and Versioning

Ask:

- Who owns the process?
- Who can change its rules?
- Does a change require application deployment?
- Can business users configure the process?
- What happens to active process instances when a new version is released?
- Are new rules applied only to new requests?
- Can an existing process migrate safely?
- How are historical decisions interpreted?

A process that changes frequently may need a different architecture from one that is stable and application-specific.

## 13. Produce the Architecture Decision

The recommendation should include:

- Business process definition
- Process lifecycle
- Transition model
- Actors and decision rights
- Business rules
- Proposed orchestration pattern
- Data and persistence model
- Integration approach
- Security and audit controls
- Exception and recovery design
- Operational ownership
- Implementation plan
- Acceptance criteria
- Risks, assumptions and open decisions

Explain the alternatives considered and why the proposed solution is proportionate.

## Final Validation Checklist

- [ ] The business outcome is clear.
- [ ] The process trigger and completion conditions are defined.
- [ ] All meaningful states and transitions are identified.
- [ ] Roles and decision rights are clear.
- [ ] Backend authorisation is enforced.
- [ ] Self-approval and conflicts of interest are addressed.
- [ ] Rejection, cancellation and resubmission are defined.
- [ ] Delegation and escalation are considered.
- [ ] Long-running tasks are durable.
- [ ] Request integrity is preserved.
- [ ] Duplicate and concurrent actions are handled.
- [ ] Integration failure and recovery are defined.
- [ ] Audit requirements are documented.
- [ ] Process versioning is considered.
- [ ] Architecture complexity is justified.
- [ ] Acceptance criteria are testable.

**Decision principle: Choose an architecture that reliably represents the business process, not merely one that makes the happy path work.**