# Examples — AI Agent Integration & Business Capabilities

This document demonstrates how to apply the skill to real application scenarios.

The examples are illustrative. Technology choices depend on the existing application, available services, and operating environment.

---

# Example 1 — AI Travel Assistant: Checking and Changing a Flight Booking

## 1. Business request

A product owner asks:

> I want an AI travel assistant. Customers should be able to ask about their booking, explore alternative flights, and ask the AI to change their booking.

At first glance, this sounds like a chatbot connected to a flight API.

But the actual requirement involves multiple business capabilities, different levels of access, and potentially consequential operations.

## 2. Understand the user journey

A customer asks:

> Can you check my booking and find an earlier flight tomorrow? If there's a suitable option, help me change it.

The agent needs to:

1. Identify the customer and authenticate them.
2. Retrieve their booking.
3. Check the booking's eligibility for changes.
4. Search available flights.
5. Present suitable alternatives.
6. Obtain explicit confirmation.
7. Submit the change request.
8. Verify the booking was updated.
9. Communicate the result.

The AI should not independently decide that it is allowed to change the booking just because the customer asked it to find alternatives.

## 3. Classify the capabilities

| Capability | Type | Business system |
|---|---|---|
| Retrieve booking | Read | Booking system |
| Check change eligibility | Read | Booking system |
| Search flights | Read | Inventory / availability |
| Retrieve fare difference | Read | Pricing / offer service |
| Request booking change | Write | Order / booking service |
| Verify booking | Read | Booking system |
| Send notification | Execute | Notification service |

This makes the integration requirement explicit.

## 4. Identify the authoritative systems

The AI application should not maintain its own copy of booking business rules or decide which flight inventory is available.

| Information or operation | Source of truth |
|---|---|
| Passenger booking | Booking / order management system |
| Flight availability | Inventory system |
| Fare and price difference | Pricing / offer service |
| Change eligibility | Booking business service |
| Booking modification | Booking / order management system |
| Notification delivery | Notification service |

The AI orchestrates the interaction. The underlying systems remain authoritative.

## 5. Recommended logical architecture

```mermaid
flowchart TD
    A[Customer] --> B[Travel Assistant UI]
    B --> C[AI Agent / Orchestrator]

    C --> D[Approved Tool Registry]

    D --> E[Booking Tools]
    D --> F[Flight Search Tools]
    D --> G[Notification Tools]

    E --> H[Booking Service]
    F --> I[Inventory and Pricing Services]
    G --> J[Notification Service]

    H --> K[Booking System]
    I --> L[Flight Inventory]
    I --> M[Pricing System]

    C --> N[Policy and Approval Controls]
    N --> E

    C --> O[Audit and Observability]
```

### Component responsibilities

**Travel Assistant UI**
- Captures the user's request.
- Displays flight alternatives.
- Presents the proposed booking change.
- Captures explicit confirmation.

**AI agent**
- Understands user intent.
- Determines which approved tools are required.
- Coordinates the interaction.
- Explains results in natural language.

**Tool registry**
- Exposes approved capabilities and schemas.
- Restricts the agent to known operations.

**Policy and approval controls**
- Enforce user identity and permissions.
- Check whether the user can access the booking.
- Require confirmation for consequential actions.
- Prevent execution outside approved policies.

**Business services**
- Validate eligibility and business rules.
- Execute booking changes.
- Return authoritative outcomes.

**Audit and observability**
- Capture tool invocation and execution status.
- Link the agent interaction to downstream operations.
- Support troubleshooting and investigation.

## 6. Define the tools

### Tool A — `getBooking`

Purpose: retrieve a booking belonging to the authenticated customer.

Input:

```json
{
  "bookingReference": "ABC123"
}
```

The backend derives the authenticated customer identity from the verified session or token. It must not trust a customer ID supplied by the model.

Output:

```json
{
  "bookingReference": "ABC123",
  "status": "CONFIRMED",
  "flight": "RX123",
  "departureDate": "2027-01-15",
  "changeAllowed": true
}
```

The example response is illustrative, not a live booking.

### Tool B — `searchAlternativeFlights`

Purpose: search for alternative flights.

Input:

```json
{
  "bookingReference": "ABC123",
  "travelDate": "2027-01-15",
  "preferredTime": "morning"
}
```

Output:

```json
{
  "alternatives": [
    {
      "flightNumber": "RX125",
      "departureTime": "08:30",
      "arrivalTime": "10:00",
      "fareDifference": 75,
      "currency": "USD"
    }
  ]
}
```

The search must respect booking eligibility, inventory availability, pricing rules, and the customer's permissions.

### Tool C — `requestBookingChange`

Purpose: submit an explicitly confirmed booking change.

Input:

```json
{
  "bookingReference": "ABC123",
  "selectedFlight": "RX125",
  "confirmationId": "CONF-789",
  "idempotencyKey": "change-ABC123-789"
}
```

The confirmation ID should be generated and validated by the application, not invented by the model.

Output:

```json
{
  "operationId": "OP-456",
  "status": "CONFIRMED",
  "bookingReference": "ABC123",
  "updatedFlight": "RX125"
}
```

The response is illustrative. A real implementation must use the booking service's actual contract and status definitions.

## 7. Define the execution flow

```mermaid
sequenceDiagram
    participant U as Customer
    participant A as AI Agent
    participant P as Policy Controls
    participant B as Booking Service
    participant F as Flight Search
    participant O as Order System

    U->>A: Find an earlier flight
    A->>P: Request permission to access booking
    P->>B: Validate customer access
    B-->>P: Booking and eligibility
    P-->>A: Approved booking context

    A->>F: Search alternatives
    F-->>A: Available flights and prices

    A->>U: Present alternatives and price difference
    U->>A: Confirm selected flight

    A->>P: Request change execution
    P->>P: Validate confirmation and permissions
    P->>B: Submit booking change
    B->>O: Execute change
    O-->>B: Transaction result
    B-->>P: Operation status
    P-->>A: Verified outcome
    A-->>U: Explain final result
```

## 8. Security and approval decisions

| Scenario | Expected control |
|---|---|
| Customer accesses own booking | Authenticated identity and ownership check |
| Customer accesses another booking | Reject unless valid delegated authority exists |
| Agent searches alternatives | Read permission and business eligibility |
| Agent presents a fare difference | Retrieve from authoritative pricing service |
| Agent changes booking | Explicit customer confirmation |
| API call times out | Check operation status before retry |
| Booking service rejects change | Communicate the actual rejection |
| Agent attempts an unapproved tool | Block execution |

Important distinction:

The model may recommend a flight, but it must not be the authority that approves the booking change.

## 9. Failure scenarios

**Scenario A — Flight search unavailable**

The agent should explain that current alternatives cannot be retrieved. It should not invent available flights.

**Scenario B — Customer has no change entitlement**

The booking service returns a business rejection. The agent explains the restriction without attempting to bypass it.

**Scenario C — Booking change request times out**

The application checks the operation status using the operation or idempotency reference. It must not submit a second change blindly.

**Scenario D — Customer changes their mind**

The agent does not execute the operation until the required confirmation is received. If confirmation has expired, it obtains a fresh confirmation.

**Scenario E — Inventory changes after search**

The booking service validates availability again during execution. A previously displayed option is not a guarantee that it remains available.

## 10. Acceptance criteria

- [ ] Customer identity is verified.
- [ ] Customers can only access authorised bookings.
- [ ] The agent can retrieve booking details through approved tools.
- [ ] The agent can search current flight availability.
- [ ] Fare differences come from the authoritative pricing service.
- [ ] The agent cannot modify a booking without required confirmation.
- [ ] Business rules are enforced by the booking service.
- [ ] Duplicate operations are prevented or safely detected.
- [ ] Uncertain execution outcomes can be reconciled.
- [ ] Tool invocations and outcomes are traceable.
- [ ] Errors are communicated accurately.
- [ ] No credentials or sensitive tokens are exposed to the model.

## 11. Architectural lessons

1. A chatbot is not automatically a business integration architecture.
2. The agent should access business capabilities, not internal databases.
3. Read and write operations need different controls.
4. The model does not own business rules or authorisation.
5. A tool call is not proof of successful execution.
6. Business systems remain authoritative.
7. Confirmation, idempotency, and reconciliation matter for consequential actions.

**The key design decision is not which AI model to use. It is how the AI is allowed to interact with the business.**

---

# Example 2 — AI Assistant Checking the Latest Exchange Rate

## Business request

> I want the AI agent to check the latest exchange rate before making a recommendation.

## Architecture decision

This is primarily a live data retrieval requirement, not a RAG requirement.

The agent should call an approved exchange-rate provider through a backend integration.

### Interaction

1. User asks for a currency comparison.
2. Agent identifies the source and target currencies.
3. Backend calls the exchange-rate provider.
4. Backend validates the response and captures its timestamp.
5. Agent receives the rate and explains its limitations.
6. If the user asks to execute a conversion, that becomes a separate financial operation with additional controls.

### Example tool contract

`getExchangeRate`

Input:

```json
{
  "fromCurrency": "USD",
  "toCurrency": "EUR"
}
```

Output:

```json
{
  "fromCurrency": "USD",
  "toCurrency": "EUR",
  "rate": 0.92,
  "asOf": "2026-12-20T10:00:00Z",
  "provider": "Example Exchange Provider"
}
```

Illustrative data only.

### Important architectural decisions

- Do not hardcode an exchange rate in the agent prompt.
- Use a trusted external provider.
- Validate currency codes and provider responses.
- Include the timestamp and source in the result.
- Define acceptable data age.
- Handle provider unavailability.
- Do not present indicative rates as guaranteed transaction rates.
- Keep actual currency conversion separate from rate retrieval.

**Lesson:** retrieving a current rate and executing a currency conversion are two different capabilities.

---

# Example 3 — AI Support Assistant Creating a Ticket

## Business request

> Let customers describe a problem and let the AI create a support ticket.

### Required capabilities

| Capability | Type |
|---|---|
| Search help articles | Knowledge retrieval |
| Retrieve customer profile | Read |
| Check existing tickets | Read |
| Create support ticket | Write |
| Retrieve ticket status | Read |
| Send confirmation | Execute |

### Key design decisions

- RAG may answer questions from help articles.
- Customer APIs retrieve account-specific information.
- Ticket APIs create and retrieve support records.
- The backend validates customer identity and ticket ownership.
- Duplicate ticket creation should be considered.
- The agent should not claim a ticket exists until the support system confirms creation.

### Example workflow

```text
Customer describes an issue
        |
        v
AI searches relevant help content
        |
        v
Can the issue be resolved?
        |
     No |
        v
Collect required ticket information
        |
        v
Check for an existing ticket
        |
        v
Obtain confirmation if required
        |
        v
Create ticket through support API
        |
        v
Verify ticket reference
        |
        v
Communicate confirmed outcome
```

**Lesson:** one AI interaction can combine RAG, live APIs, and write operations. They solve different parts of the same business journey.

---

# Example 4 — AI Assistant for Enterprise Operations

## Business request

> I want an AI assistant that can investigate integration failures and help operations teams resolve them.

Potential capabilities:
- Search integration documentation.
- Retrieve API health.
- Query Kafka consumer lag.
- Retrieve failed message metadata.
- Search incident records.
- Create a ServiceNow incident.
- Request an approved replay operation.

### Architectural considerations

- Documentation retrieval is a RAG use case.
- Live monitoring is an API/tool retrieval use case.
- Incident creation is a write operation.
- Message replay is a consequential operational action.
- Production changes require explicit operational controls and approval.
- The agent should not have unrestricted access to Kafka, MQ, or production infrastructure.

**Lesson:** agent capability design must reflect the operational risk of the underlying business and technology systems.