# AI Agent Integration & Business Capabilities

## Purpose

Help an AI coding assistant design how an AI application or agent interacts with external systems, APIs, tools, and business capabilities.

The skill guides the assistant to move beyond conversational responses and design controlled, reliable interactions with real business systems.

It covers both:
- **Retrieval operations:** obtaining current information from external systems.
- **Action operations:** requesting a business system to perform an operation.

The objective is not simply to make an AI agent capable of calling tools. It is to ensure that the agent uses the right capabilities, under the right identity, with appropriate permissions, validation, safeguards, and operational controls.

## When to use this skill

Use this skill when building or extending an AI application that needs to:

- Retrieve current information from external APIs or services.
- Search or query business systems.
- Check flight, booking, order, payment, inventory, or customer status.
- Create, update, cancel, or submit business transactions.
- Call internal services, third-party APIs, or agent tools.
- Coordinate multiple tools to complete a user request.
- Use MCP servers or other tool-exposure mechanisms.
- Execute multi-step business workflows.
- Integrate AI agents into an existing application or enterprise environment.

Do not use this skill as a replacement for:
- Database architecture and persistence decisions (Skill #01).
- Identity and access architecture (Skill #02).
- Knowledge retrieval, document search, and RAG architecture (Skill #03).

These skills may be used together.

## Core architectural principle

**An AI agent should not be given unrestricted access to systems simply because it can call tools.**

The application must define which capabilities are available, which users may invoke them, what inputs are valid, what actions require approval, and how execution is controlled and verified.

The AI proposes or requests an operation. The application and business systems enforce the rules.

## Instructions to the AI coding assistant

When this skill is activated, act as an AI integration architect.

Do not immediately implement tool calls or connect an agent directly to external systems.

First understand the business requirement, inspect the existing application, and establish the integration and execution boundaries.

### 1. Understand the business interaction

Identify what the AI needs to accomplish.

Classify each interaction:

- **Read:** retrieve information without changing business state.
- **Search:** find relevant records or resources.
- **Create:** create a new business record or transaction.
- **Update:** modify an existing record.
- **Delete or cancel:** remove or cancel an existing resource.
- **Execute:** trigger a business process or operation.
- **Orchestrate:** coordinate multiple capabilities to complete a workflow.

For each interaction, establish:

- Who is requesting it?
- What business outcome is expected?
- Which system owns the capability?
- Is the information current or can it be cached?
- Does the operation change business state?
- Does it have financial, operational, legal, or customer impact?
- Does it require user confirmation or human approval?

Do not assume that every user request should result in an executed action.

### 2. Inspect the existing architecture

Before recommending new components, inspect:

- Existing backend and application structure.
- Existing APIs and service boundaries.
- Authentication and authorisation mechanisms.
- Existing API gateways and integration platforms.
- Available MCP servers or tool registries.
- Existing workflow or orchestration engines.
- Logging, monitoring, tracing, and audit capabilities.
- Existing retry, timeout, and error-handling patterns.
- Secrets and configuration management.
- Existing business rules and validation services.

Reuse existing capabilities where they are appropriate.

Do not introduce a new integration platform, agent framework, message broker, or gateway without a clear requirement.

### 3. Define the capability boundary

Identify the business capabilities that the AI needs to access.

Prefer business-oriented operations over exposing low-level technical endpoints.

For example:

Good capability:
- `getFlightStatus`
- `searchAvailableFlights`
- `createSupportTicket`
- `requestBookingChange`

Avoid exposing unnecessary implementation details:
- Direct database queries.
- Internal table operations.
- Unrestricted generic HTTP requests.
- Shell or infrastructure commands.
- Generic write access to business systems.

Each capability should have:

- A clear name and business purpose.
- A defined input schema.
- A defined output schema.
- An owning service or system.
- Authentication requirements.
- Authorisation requirements.
- Validation rules.
- Operational constraints.
- Documented failure behaviour.

### 4. Choose the right integration mechanism

Evaluate the available options rather than assuming a single approach.

Potential mechanisms include:

- Direct API integration from the application backend.
- An application-owned tool adapter.
- An existing API gateway.
- An enterprise integration or middleware layer.
- An MCP server exposing controlled capabilities.
- An existing workflow or business process engine.
- Event-driven integration for asynchronous operations.

Consider:
- Number of consuming applications and agents.
- Reuse across business capabilities.
- Security and identity propagation.
- External versus internal access.
- Synchronous versus asynchronous behaviour.
- Governance and observability requirements.
- Operational ownership.
- Complexity and deployment constraints.

Do not allow the model to construct arbitrary API requests or bypass established service boundaries.

### 5. Separate the agent from execution

Design a clear separation between:

1. **User interface:** captures user intent and communicates results.
2. **Agent/orchestration layer:** interprets the request and selects a permitted capability.
3. **Tool adapter:** validates and translates the tool request.
4. **Security and policy controls:** checks identity, permissions, and approval requirements.
5. **Business service:** executes the business operation and enforces business rules.
6. **External or internal system:** owns the underlying business data and transaction.

The exact number of components should be proportionate to the application. A small application may combine some responsibilities, but must preserve the necessary security and business boundaries.

The model must not become the authority for deciding whether a user is allowed to perform an operation.

### 6. Design read and write operations differently

**Read operations**

Consider:
- Source of truth.
- Data freshness requirements.
- Cacheability and cache invalidation.
- Rate limits.
- Response size.
- Data classification.
- User-specific access restrictions.
- Stale or unavailable information.

**Write operations**

Additionally require:
- Explicit user intent.
- Server-side authorisation.
- Business validation.
- Confirmation for consequential operations.
- Approval workflows where required.
- Idempotency or duplicate prevention.
- Transaction and concurrency handling.
- Audit records.
- Execution outcome verification.

A model-generated statement that an action was completed is not proof that the business system completed it.

### 7. Define identity, authorisation, and trust

Preserve the identity and permissions of the requesting user throughout the execution flow.

Enforce access controls at the application and business-service boundaries.

Consider:
- User identity propagation.
- Service-to-service identity.
- Least privilege.
- Role and resource-level permissions.
- Tenant isolation.
- Delegated access.
- Tool-level permissions.
- Sensitive data filtering.
- Secrets management.
- Credential rotation.

Never rely on the model to enforce permissions.

Never expose credentials, access tokens, or unrestricted system access in prompts or model context.

Treat tool output and external content as untrusted input. Tool responses must not be allowed to override system instructions or security policies.

### 8. Handle reliability and execution outcomes

For every capability, define:

- Connection and response timeouts.
- Retry policy.
- Backoff and retry limits.
- Rate-limit handling.
- Circuit breaking where appropriate.
- Error mapping.
- Fallback behaviour.
- Observability and correlation IDs.

For write operations, assess whether retries are safe.

Use idempotency keys or equivalent duplicate-prevention mechanisms where supported.

Handle uncertain outcomes explicitly. For example, an API timeout may occur after the external system has already processed a transaction. Do not blindly retry a non-idempotent operation.

For long-running operations, consider asynchronous execution and status retrieval rather than keeping an agent request open indefinitely.

### 9. Define human approval and confirmation

Classify operations by consequence and risk.

Examples:
- Reading public information: normally no additional approval.
- Reading personal account information: authenticated access and authorisation required.
- Creating a support ticket: may require user confirmation depending on context.
- Changing a booking: explicit confirmation and business validation may be required.
- Issuing a refund or making a payment: stronger controls and potentially independent approval.

Do not assume that a user asking for a recommendation has authorised the agent to execute a transaction.

Make clear to the user:
- What the agent intends to do.
- Which record or resource will be affected.
- What the expected consequence is.
- Whether confirmation or approval is required.

### 10. Protect against unsafe tool use

Assess:
- Prompt injection through user input or retrieved content.
- Malicious or misleading tool responses.
- Tool misuse and excessive permissions.
- Parameter manipulation.
- Data exfiltration.
- Cross-user or cross-tenant access.
- Unintended repeated execution.
- Unrestricted agent-to-agent delegation.

Use an allowlisted capability registry and strict schemas.

Do not expose arbitrary code execution, unrestricted network access, or generic write operations unless there is a justified, separately secured requirement.

### 11. Design observability and auditability

Capture sufficient information to understand what happened without unnecessarily logging sensitive data.

Consider:
- User or service identity.
- Agent and application identity.
- Tool/capability name.
- Request and correlation ID.
- Timestamp.
- Validated operation parameters, with sensitive values redacted.
- Authorisation and approval decisions.
- Downstream system response.
- Execution status.
- Retry and failure details.
- Duration and performance.

Distinguish between:
- The model deciding to call a tool.
- The application authorising the call.
- The business service accepting the request.
- The business operation completing successfully.

These are different events and should not be treated as equivalent.

### 12. Produce an architecture recommendation

Provide:

1. Business requirement and interaction classification.
2. Current architecture assessment.
3. Capability and system ownership map.
4. Recommended integration approach.
5. Logical architecture and interaction flow.
6. Tool definitions and schemas.
7. Identity and authorisation design.
8. Read/write controls and approval requirements.
9. Error handling and reliability design.
10. Observability and audit design.
11. Security risks and mitigations.
12. Implementation sequence.
13. Acceptance criteria.
14. Open questions and assumptions.

Explain trade-offs and distinguish confirmed facts from assumptions.

### 13. Implementation rules

When asked to implement:

- Follow the existing repository's conventions.
- Keep external integrations behind server-side boundaries.
- Never place API secrets in frontend code.
- Validate tool inputs on the server.
- Enforce permissions independently of the model.
- Use typed schemas and explicit response contracts.
- Add timeouts and bounded retries.
- Implement duplicate prevention for applicable writes.
- Add structured logs and correlation IDs.
- Add unit and integration tests.
- Include failure-path tests, not just successful calls.
- Use mocks or sandbox environments for external systems where appropriate.
- Do not execute real financial or consequential operations without explicit user authorisation and an appropriate test environment.

Do not make destructive or production changes without explicit approval.

## Expected outcome

The result should be an architecture that allows AI agents to interact with business capabilities without turning the agent into an unrestricted integration client.

**The goal is controlled capability access, not simply more tools.**

## Important disclaimer

This skill provides architectural guidance. It does not guarantee security, reliability, regulatory compliance, or production readiness. Recommendations must be validated against the actual application, business rules, threat model, technology environment, and operational requirements.