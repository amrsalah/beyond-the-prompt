# Decision Framework — AI Agent Integration & Business Capabilities

This framework helps determine how an AI application should access external information and interact with business systems.

The objective is to select the simplest architecture that meets the functional, security, and operational requirements.

## 1. Start with the interaction

Classify the requested behaviour before choosing technology.

| Interaction | Example | Typical pattern |
|---|---|---|
| Retrieve | Get latest exchange rate | API / live data retrieval |
| Search | Find a customer's bookings | Search API / business API |
| Create | Create a support ticket | Command API |
| Update | Change a booking | Command API |
| Cancel | Cancel an order | Controlled business operation |
| Orchestrate | Change booking and notify customer | Workflow / orchestration |

A request may involve multiple interaction types.

For example, changing a flight booking could require:
1. Retrieve the existing booking.
2. Search available alternatives.
3. Present choices.
4. Obtain confirmation.
5. Submit the change.
6. Verify the updated booking.
7. Notify the customer.

Do not treat this as one unrestricted tool call.

## 2. Decide where the capability belongs

Identify the authoritative system and the owner of each business operation.

| Option | Appropriate when | Considerations |
|---|---|---|
| Existing business API | A suitable API already exists | Reuse its contracts and business rules |
| Application backend | Capability is specific to one application | Keep the boundary server-side |
| Tool adapter | AI-specific translation or policy is needed | Avoid duplicating business logic |
| API gateway | Shared API exposure and governance are needed | Gateway does not replace business authorisation |
| Integration platform | Cross-system orchestration, transformation, or reuse is needed | Avoid unnecessary middleware |
| MCP server | Standardised tool exposure to AI clients is useful | Requires its own security and governance controls |
| Workflow engine | Long-running, multi-step, approval-based processes are required | Keep durable process state outside the model |

**Decision rule:** expose an existing business capability where possible. Do not create a second implementation of the same business rules inside the AI agent.

## 3. Choose how the agent accesses the capability

### Option A — Direct API through the application backend

The application backend invokes an existing API on behalf of the agent.

Suitable for:
- A single application.
- A small number of capabilities.
- Existing backend and security controls.
- Limited integration complexity.

Advantages:
- Simple architecture.
- Clear application ownership.
- No additional tool infrastructure.

Limitations:
- May create duplicated adapters across applications.
- Shared governance may become harder as usage grows.

### Option B — Tool adapter

A dedicated server-side adapter exposes a controlled interface to the agent and translates requests into business API calls.

Suitable for:
- AI-specific schemas.
- Input normalisation.
- Tool-level policy enforcement.
- Combining multiple APIs behind one business capability.

Advantages:
- Separates model-facing contracts from backend API contracts.
- Supports consistent validation and logging.
- Can prevent the model from seeing unnecessary technical details.

Limitations:
- Introduces another component.
- Must not duplicate business rules or become an alternative system of record.

### Option C — MCP server

An MCP server exposes capabilities through the Model Context Protocol.

Suitable for:
- Multiple compatible AI clients.
- Standardised tool discovery and invocation.
- Reusable tool interfaces.
- An existing governed MCP ecosystem.

Advantages:
- Standard protocol for exposing tools and related context.
- Reusable capabilities across supported clients.

Limitations:
- MCP does not automatically provide business authorisation, approval, or governance.
- Tool permissions and server access must be controlled.
- It is not a replacement for the underlying business APIs.

### Option D — Enterprise integration layer

The agent accesses capabilities through an established integration boundary.

Suitable for:
- Cross-system orchestration.
- Shared enterprise services.
- Multiple consuming applications.
- Centralised integration standards and operational ownership.

Advantages:
- Reuse existing integration capabilities.
- Consistent transformation and connectivity.
- Enterprise-level observability and governance.

Limitations:
- Additional latency and operational dependencies.
- Not every simple application interaction requires enterprise middleware.

## 4. Decide between read and write controls

| Control | Read | Write |
|---|---|---|
| Authentication | Required where data is protected | Required |
| Authorisation | Required | Required |
| Input validation | Required | Required |
| Business rules | Required where applicable | Required |
| Explicit confirmation | Context-dependent | Required for consequential actions |
| Approval workflow | Context-dependent | Based on risk and policy |
| Idempotency | Usually not applicable | Assess and implement where needed |
| Audit | Appropriate | Strong execution audit |
| Outcome verification | Confirm data source and freshness | Verify the business operation |

A read operation can still expose sensitive information and therefore must not be considered risk-free.

## 5. Determine the freshness requirement

Not every piece of information needs a live API call.

| Information | Possible approach | Main consideration |
|---|---|---|
| Company policy | RAG / indexed documents | Document version and update cycle |
| User preferences | Application database | Persistence and access |
| Exchange rate | External API | Rate timestamp and provider |
| Flight status | Operational API | Freshness and availability |
| Product catalogue | Database or search index | Update frequency |
| Available inventory | Business API | Near-real-time availability |
| Booking confirmation | Booking system API | Authoritative transaction state |

For each data source, define:
- Required freshness.
- Source of truth.
- Cache policy.
- Timestamp or version metadata.
- Behaviour when the source is unavailable.
- Whether stale data may be shown.
- Whether the agent must refuse to make a recommendation without current information.

## 6. Design the capability contract

Every tool should have an explicit contract.

Example:

### `getFlightStatus`

Purpose: retrieve the current operational status of a flight.

Input:
- `flightNumber`
- `flightDate`

Output:
- `flightNumber`
- `status`
- `scheduledDeparture`
- `estimatedDeparture`
- `lastUpdated`
- `source`

Failure conditions:
- Flight not found.
- Invalid date.
- Provider unavailable.
- User not authorised.
- Data freshness cannot be established.

### `requestBookingChange`

Purpose: submit a booking change request.

Input:
- `bookingReference`
- `selectedFlight`
- `confirmationId`

Output:
- `requestId`
- `status`
- `bookingReference`
- `message`

Controls:
- Validate user ownership or delegated authority.
- Validate the requested flight and booking eligibility.
- Require explicit confirmation.
- Enforce business rules in the booking service.
- Prevent duplicate submissions.
- Verify the final booking state.

The model should not be able to bypass these controls by changing its prompt or generating different parameters.

## 7. Define the execution lifecycle

A typical controlled interaction:

1. User submits a request.
2. Agent interprets the intent.
3. Agent selects an allowed capability.
4. Application validates the proposed tool call.
5. Identity and permissions are checked.
6. Approval or confirmation is obtained where required.
7. The backend executes the operation.
8. The business system returns a result.
9. The application verifies the outcome.
10. The agent explains the result to the user.

For consequential operations, the application should retain a durable execution record. Do not rely on conversation history as the only record of transaction state.

## 8. Define reliability behaviour

| Scenario | Expected behaviour |
|---|---|
| API timeout | Apply bounded timeout and retry policy |
| Rate limit | Respect provider limits and retry guidance |
| Authentication failure | Stop and surface an appropriate error |
| Permission denied | Do not attempt an alternative route to bypass controls |
| Invalid tool input | Reject and request corrected information |
| Downstream business rejection | Explain the actual rejection |
| Uncertain write outcome | Check operation status before retrying |
| Duplicate request | Use idempotency or duplicate detection |
| Long-running operation | Return a tracking reference and retrieve status |
| Stale read result | Disclose its age or refuse where freshness is essential |

### Important: uncertain outcomes

A timeout does not necessarily mean a write operation failed.

If a booking change request times out after reaching the booking system, the agent must not assume that it can safely submit the same operation again.

Use:
- Idempotency keys.
- Operation identifiers.
- Status lookup.
- Reconciliation.
- Explicit pending or unknown states.

## 9. Select the appropriate approval model

Use a risk-based approach.

| Risk | Example | Control |
|---|---|---|
| Low | Retrieve public flight information | Normal tool execution |
| Moderate | Create a support ticket | Authenticated execution and context-dependent confirmation |
| High | Change a booking | Explicit confirmation and business validation |
| High | Issue a refund | Policy-based approval and transaction controls |
| Critical | Execute a sensitive financial operation | Strong authentication, independent approval where required, and auditable execution |

These categories are illustrative. The actual classification must follow the organisation's policies and regulatory obligations.

## 10. Security and trust checklist

- [ ] Only approved tools are exposed.
- [ ] Tool descriptions and schemas are clear and bounded.
- [ ] No unrestricted generic API or database access.
- [ ] Backend authorisation is enforced.
- [ ] User identity and tenant context are preserved.
- [ ] Service credentials are protected.
- [ ] Sensitive data is filtered before reaching the model.
- [ ] Tool responses are treated as untrusted content.
- [ ] Prompt injection cannot override application policy.
- [ ] Write operations have appropriate confirmation and approval.
- [ ] Duplicate execution is controlled.
- [ ] Audit and traceability are available.
- [ ] Secrets and sensitive values are excluded from logs.

## 11. Architecture decision record

For each significant capability, record:

- Business capability.
- Business owner.
- Authoritative system.
- Read or write classification.
- Integration mechanism.
- Tool contract.
- Identity and authorisation model.
- Freshness requirements.
- Confirmation and approval requirements.
- Reliability and retry behaviour.
- Audit requirements.
- Operational owner.
- Key trade-offs and rejected alternatives.

## 12. Final decision test

Before implementation, confirm:

1. Does the agent need information, an action, or both?
2. Is there already an authoritative business capability?
3. Are we reusing existing APIs and integration patterns?
4. Is the agent restricted to the minimum necessary capabilities?
5. Are permissions enforced outside the model?
6. Are read and write operations treated differently?
7. Can we detect whether an operation actually succeeded?
8. Can we recover safely from timeouts and uncertain outcomes?
9. Can we trace who requested and executed the operation?
10. Can the design be operated and supported in production?

**Final principle: Give the agent access to the capabilities it needs, not unrestricted access to the systems behind them.**