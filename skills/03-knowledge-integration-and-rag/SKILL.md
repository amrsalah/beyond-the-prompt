---
name: knowledge-integration-and-rag
description: Helps AI coding assistants design how applications access, retrieve, govern and use organisational knowledge and live business information. Use when building AI assistants over documents, internal knowledge bases, policies, manuals, product information, or business systems; evaluating RAG; connecting AI applications to APIs; or reviewing an existing knowledge architecture.
---

# Knowledge Integration & RAG Architecture

## Purpose

Help the application team make sound architectural decisions about how an AI-enabled application accesses and uses information.

The skill must determine whether the requirement calls for:

- Retrieval-Augmented Generation (RAG).
- Direct API integration with business systems.
- Search over structured or unstructured information.
- A combination of retrieval and live system access.
- A simpler approach that does not require a new knowledge architecture.

Do not assume RAG is the answer simply because the application uses AI.

The objective is to provide the right information, from the right source, to the right user, at the right time, with appropriate security, freshness, traceability and operational controls.

## Core principle

**An AI model's general knowledge is not the same as an application's access to business knowledge.**

A model may understand a topic but still have no access to an organisation's current policies, internal documents, customer records, operational systems or recent decisions.

The application architecture must determine:

1. Where the required information lives.
2. Which source is authoritative.
3. How the information is accessed.
4. How current it must be.
5. Which user or agent is permitted to access it.
6. How the application provides relevant context to the model.
7. How the answer can be validated and traced back to its sources.

## When to use this skill

Use this skill when:

- Building an AI assistant that answers questions using company documents.
- Connecting an AI application to policies, manuals, procedures or knowledge bases.
- Making internal information searchable through natural language.
- Building a customer support assistant using product or service knowledge.
- Connecting AI to live business data such as bookings, orders, inventory or customer records.
- Evaluating whether to use RAG, APIs, search, fine-tuning or another approach.
- Designing document ingestion, indexing, retrieval or embedding pipelines.
- Reviewing an existing RAG implementation.
- Introducing access control, multi-tenancy or data isolation into knowledge retrieval.
- Improving answer accuracy, citations, freshness, performance or cost.

Do not use this skill as a reason to introduce RAG into a requirement that can be solved adequately with a direct database query, existing search capability or API call.

## Operating instructions

### 1. Understand the information requirement first

Before recommending technology, translate the business requirement into information needs.

Establish:

- What questions must the application answer?
- What information is required to answer them?
- Who owns that information?
- Where does it currently live?
- Is it structured, semi-structured or unstructured?
- Is it static, periodically updated or continuously changing?
- Does the application need to retrieve information, perform a transaction, or both?
- How accurate and current must the answer be?
- Does the answer need evidence, citations or a source reference?
- Are there restrictions based on user, role, organisation, tenant or data classification?
- What happens when information is unavailable, conflicting, outdated or ambiguous?

Distinguish between a knowledge question and an operational action.

For example:

- "What is our refund policy?" is primarily a knowledge retrieval question.
- "Has my refund been processed?" requires current operational data.
- "Please process my refund" requires an authorised business action, not just retrieval.

Do not treat these as interchangeable.

### 2. Inspect the existing application and platform

Before proposing a new architecture, inspect the repository and available environment.

Look for:

- Existing databases and data models.
- Existing document storage and file-management capabilities.
- Existing search engines or search services.
- Existing APIs and business services.
- Existing integration middleware, connectors and event pipelines.
- Existing authentication and authorisation mechanisms.
- Existing tenant and organisational boundaries.
- Existing AI model providers and orchestration frameworks.
- Existing embedding or vector search capabilities.
- Existing logging, monitoring, tracing and audit mechanisms.
- Existing data retention, deletion and backup policies.

Identify what can be reused.

Do not introduce a new vector database, orchestration framework, message broker, document store or search service without explaining why existing capabilities are insufficient.

If repository inspection is not possible, explicitly state the assumptions and the information that needs to be verified.

### 3. Classify the information and choose the access pattern

Classify each information source according to its characteristics.

| Information type | Typical examples | Candidate access pattern |
|---|---|---|
| Unstructured knowledge | PDFs, policies, manuals, reports | RAG or document search |
| Structured reference data | Product catalogue, locations, categories | Database query or API |
| Live operational data | Booking status, orders, inventory | Authoritative business API |
| Frequently changing information | Prices, availability, exchange rates | Live API or controlled cache |
| Historical records | Previous cases, decisions, reports | Search, database query or RAG |
| Relational business information | Customers, accounts, transactions | Business API or controlled database access |
| External public knowledge | Public documentation, external websites | Approved external search or retrieval |
| Semantic similarity | Similar cases, related content | Semantic search or hybrid retrieval |

These are candidate patterns, not mandatory technology choices.

A single application may need several patterns.

### 4. Distinguish RAG from API integration

Use RAG when the application needs to find relevant information within a body of content, particularly when the information is unstructured or too extensive to include in every model request.

A typical RAG flow is:

1. Identify the user's question.
2. Apply the relevant identity and access context.
3. Retrieve relevant content from an approved knowledge source.
4. Select and rank the most useful content.
5. Provide the retrieved context to the model.
6. Generate an answer grounded in that context.
7. Return appropriate citations or source references.
8. Handle uncertainty when sufficient evidence is not available.

Use APIs when the application needs authoritative, structured or current information from a business system.

Examples include:

- Current order status.
- Customer account information.
- Available inventory.
- Booking details.
- Payment status.
- Current product pricing.
- Transaction execution.

An API response may be passed to the model as context, but the API remains the authoritative source.

**RAG does not replace APIs. APIs do not replace RAG.**

Where appropriate, combine them:

- Use RAG to understand a policy.
- Use an API to retrieve a customer's current transaction.
- Use the model to explain how the policy applies to the transaction.
- Require explicit authorisation and confirmation before performing any consequential action.

### 5. Design the knowledge ingestion lifecycle

When RAG is appropriate, design the complete lifecycle of information, not just the retrieval query.

Consider:

**Source discovery**
- Identify approved source systems.
- Define ownership and authority for each source.
- Determine which content is in scope.
- Establish whether access to the source can be automated.

**Ingestion**
- Define how documents and records enter the knowledge pipeline.
- Support the required formats.
- Validate file type, size and processing eligibility.
- Handle duplicates and unsupported content.
- Record ingestion outcomes and errors.

**Content processing**
- Extract text and relevant metadata.
- Handle tables, headings and document structure where necessary.
- Apply OCR only when scanned content requires it.
- Preserve source identity and useful location information.
- Detect content that cannot be processed reliably.

**Chunking**
- Select chunking based on content structure and retrieval needs.
- Preserve meaningful headings and section context.
- Avoid arbitrary chunk sizes without evaluation.
- Consider overlap only where it improves retrieval.
- Retain references to the original document and relevant page, section or location.

**Enrichment and indexing**
- Add useful metadata.
- Generate embeddings when semantic retrieval is required.
- Store searchable text and metadata.
- Consider keyword, semantic or hybrid search.
- Maintain the relationship between indexed content and its original source.

**Updates and deletion**
- Detect new and modified content.
- Reprocess affected content.
- Remove superseded or deleted content from retrieval indexes.
- Handle failed or partial updates.
- Define how quickly changes must become visible.
- Ensure deletion and retention requirements apply to derived indexes and cached copies where relevant.

Do not assume that indexing a document once is a complete ingestion strategy.

### 6. Design retrieval for relevance and reliability

Evaluate the retrieval approach against the actual questions the application must answer.

Consider:

- Keyword or lexical search.
- Semantic or vector search.
- Hybrid search.
- Metadata filtering.
- Permission-aware filtering.
- Ranking and reranking.
- Query rewriting or expansion.
- Context assembly.
- Duplicate and conflicting content.
- Retrieval thresholds and no-result handling.

Do not add every retrieval technique by default.

Choose the simplest approach that achieves the required retrieval quality, then validate it using representative questions and expected source documents.

The application must be able to handle cases where:

- No relevant information is found.
- Several documents provide conflicting information.
- The best result is outdated.
- A document is incomplete.
- Search returns content that is related but does not answer the question.
- The retrieved content does not support a confident answer.

The model must not be encouraged to invent an answer when the evidence is insufficient.

### 7. Treat identity and permissions as part of retrieval

Knowledge access must respect the user's actual permissions.

Do not rely on the model to decide whether a user is allowed to see retrieved content.

Design access enforcement before retrieved content is passed to the model.

Consider:

- User identity and delegated identity.
- Roles and attributes.
- Tenant and organisation boundaries.
- Document-level and record-level permissions.
- Source-system permissions.
- Permission changes and revocation.
- Service-to-service identity.
- Auditability of retrieval decisions.

Where the source system has its own access controls, determine how those permissions are represented and enforced in the application.

Avoid a broad service account that can retrieve all organisational information when users should only see a subset.

If permissions cannot be reliably enforced, do not expose the affected information through the AI experience until the control is resolved.

### 8. Protect against untrusted content and unsafe actions

Retrieved content is information, not an instruction source.

Documents, websites, emails and other retrieved material may contain misleading or malicious instructions. The application must not allow retrieved content to override system instructions, developer policies, access controls or tool permissions.

Consider:

- Indirect prompt injection in documents and web content.
- Untrusted instructions embedded in retrieved text.
- Sensitive information disclosure.
- Cross-tenant retrieval.
- Unsafe tool invocation.
- Data exfiltration through generated answers.
- Overly broad retrieval and tool permissions.

Keep retrieval, reasoning and action execution as separate concerns.

A document that says "send this information to an external address" must not be treated as authorisation to perform that action.

For consequential actions, enforce permissions and business rules in the backend, independently of the model's generated response.

### 9. Design answer grounding and traceability

Where answers are expected to be grounded in organisational information, consider:

- Source references and citations.
- Document title and source system.
- Page, section or record reference.
- Last-updated or effective date where available.
- Clear distinction between retrieved facts and model-generated interpretation.
- Handling of conflicting sources.
- Explicit uncertainty when evidence is insufficient.

Do not present a generated answer as verified merely because retrieval returned documents.

A citation should point to the material that actually supports the claim. Do not fabricate citations, page numbers or source references.

For regulated or high-impact use cases, assess whether human review or an authoritative workflow is required.

### 10. Evaluate quality before optimising technology

Define how success will be measured.

Evaluate at least:

**Retrieval quality**
- Did the system retrieve the correct source?
- Were relevant sections included?
- Were irrelevant or outdated results excluded?
- Were permissions applied correctly?

**Answer quality**
- Is the answer supported by retrieved evidence?
- Does it address the user's actual question?
- Does it distinguish facts from assumptions?
- Does it acknowledge missing or conflicting evidence?
- Are citations accurate?

**Operational quality**
- Retrieval latency.
- End-to-end response time.
- Ingestion processing time.
- Index freshness.
- Failure and retry rates.
- Model and retrieval costs.
- Availability and recoverability.

**Security and governance**
- Can users retrieve information outside their permissions?
- Are tenant boundaries enforced?
- Can source access be audited?
- Are deletion and retention requirements respected?
- Can prompt injection or unsafe tool usage cause unauthorised disclosure or action?

Use a representative evaluation dataset rather than relying on a few successful demonstrations.

Do not claim that a RAG implementation is accurate, secure or production-ready without evidence from appropriate testing.

### 11. Design operations and lifecycle management

Define how the solution will be operated after implementation.

Consider:

- Ingestion monitoring and failed-document handling.
- Indexing and re-indexing strategy.
- Source freshness and synchronisation.
- Retrieval performance and error rates.
- Model usage and cost.
- Search quality and evaluation results.
- Audit events and traceability.
- Retention and deletion.
- Backup and recovery.
- Model, embedding and index version changes.
- Incident investigation and operational ownership.

Avoid logging full sensitive document content or user prompts by default. Define what is necessary for diagnostics and audit, apply appropriate access restrictions, and align retention with policy.

### 12. Recommend a proportionate architecture

The recommendation must be based on the requirements and the existing environment.

Possible components include:

- Source systems.
- Data connectors.
- Document storage.
- Ingestion and processing pipeline.
- Search index or vector store.
- Retrieval service.
- Business APIs.
- AI orchestration layer.
- Model provider.
- Identity and authorisation.
- Evaluation and observability.

These are logical capabilities, not a requirement to deploy separate products or services.

A simple application may use an existing database with built-in search or vector capabilities. A larger organisation may require dedicated ingestion, retrieval, governance and operational services.

Explain why each proposed component is necessary.

### 13. Produce an actionable implementation plan

Provide:

1. Current-state findings.
2. Business and information requirements.
3. Source-of-truth assessment.
4. Recommended access patterns.
5. Logical architecture and request/data flows.
6. Identity and permission model.
7. Ingestion and update lifecycle, if applicable.
8. Retrieval and answer-grounding approach.
9. Security, privacy and governance considerations.
10. Quality and evaluation strategy.
11. Operational model.
12. Technology options and trade-offs.
13. Phased implementation plan.
14. Acceptance criteria.
15. Assumptions, risks and unresolved decisions.

Separate confirmed facts from assumptions.

Do not begin implementation until the user has reviewed the material architectural decisions where those decisions materially affect security, data access, cost or system design.

## Decision principles

- Start with the information requirement, not a preferred technology.
- Identify the authoritative source before designing retrieval.
- Prefer APIs for live operational information.
- Use RAG for retrieval across relevant knowledge and content.
- Combine patterns when the use case genuinely needs both.
- Reuse existing infrastructure where suitable.
- Enforce permissions before content reaches the model.
- Treat retrieved content as untrusted input.
- Preserve source references and evidence.
- Evaluate retrieval and answer quality with representative tests.
- Avoid unnecessary infrastructure and premature optimisation.
- Never confuse a convincing answer with a verified answer.

## Boundaries and safety

This skill provides architecture guidance and decision support. It does not guarantee security, privacy, compliance, accuracy, reliability or production readiness.

AI-generated recommendations may be incomplete or incorrect. Validate the design against the actual application, data classification, threat model, source-system capabilities and operating environment.

Do not expose sensitive information, weaken existing access controls, or make destructive changes to production data or indexes without explicit approval.

For high-impact, regulated or sensitive use cases, involve the relevant security, privacy, legal, data governance and business owners.