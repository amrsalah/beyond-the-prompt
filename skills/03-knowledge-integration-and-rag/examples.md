# Knowledge Integration & RAG — Examples

These examples demonstrate how to apply the skill to realistic application requirements.

They are decision-making examples, not fixed reference architectures. Technology choices must be validated against the actual application and environment.

---

## Example 1 — Internal Company Policy Assistant

### Business request

"Build an AI assistant that allows employees to ask questions about company policies, HR procedures and internal guidelines."

### Understand the requirement

The application needs to:

- Answer questions using internal documents.
- Find relevant sections across multiple documents.
- Provide references to the source material.
- Respect employee access permissions.
- Reflect updated or superseded policies.
- Avoid inventing answers when a policy does not cover a question.

### Architecture assessment

| Question | Assessment |
|---|---|
| Information type | Unstructured documents |
| Source of truth | Approved document repository |
| Freshness | Depends on policy update frequency |
| Query style | Natural-language questions |
| Access control | Employee and potentially document-level permissions |
| Evidence | Source title and section reference required |
| Transactional actions | Not required for the initial use case |

### Recommended pattern

**RAG with permission-aware retrieval.**

A possible logical flow:

1. Approved documents are discovered from the source repository.
2. Documents are extracted and processed.
3. Content is divided into meaningful sections.
4. Metadata and access-control attributes are captured.
5. Content is indexed for keyword and/or semantic retrieval.
6. An employee asks a question.
7. The application validates identity and access.
8. Relevant permitted content is retrieved.
9. The model generates an answer using that content.
10. The response includes references to the supporting documents.

### Important design decisions

- The document repository remains the source of truth.
- Policy versions and effective dates must be retained.
- Superseded policies must not be presented as current guidance without qualification.
- Permissions must be enforced before retrieved content is provided to the model.
- The application must distinguish an approved policy from an informal document.
- If evidence is insufficient, the assistant should say so.

### What not to do

- Give every employee access to every indexed document.
- Index documents without preserving source references.
- Assume that the newest uploaded file is always the approved version.
- Let the model invent policy interpretations without evidence.
- Build a separate vector database if existing search capabilities are sufficient.

### Acceptance criteria

- An authorised employee can retrieve relevant approved policy content.
- An unauthorised employee cannot retrieve restricted content.
- Answers provide valid source references.
- Superseded content is handled according to policy.
- Questions without supporting evidence do not receive fabricated answers.
- Document updates and deletions are reflected within the agreed freshness target.

---

## Example 2 — Customer Support Assistant

### Business request

"Build an AI customer support assistant that can answer questions about our products and help customers with their orders."

### Understand the requirement

The application needs to answer two different kinds of questions:

1. Knowledge questions about products, terms, conditions and support guidance.
2. Operational questions about an individual customer's account and order.

It may also need to perform actions such as initiating a return or creating a support case.

### Architecture assessment

| Information | Type | Candidate source |
|---|---|---|
| Product manuals | Unstructured knowledge | Approved product documents |
| Return policy | Unstructured or structured reference | Policy repository |
| Product specifications | Structured reference data | Product catalogue API |
| Customer profile | Personal business data | Customer API |
| Order status | Live operational data | Order management API |
| Return request | Business transaction | Return service API |

### Recommended pattern

**Hybrid architecture: RAG + business APIs + authorised actions.**

Example interaction:

Customer: "Can I return my order, and has it been delivered?"

The application should:

1. Retrieve the applicable return policy using RAG or an appropriate policy service.
2. Retrieve the customer's order through an authorised order API.
3. Confirm the order's current status.
4. Apply the relevant policy and business rules.
5. Explain the outcome with appropriate source references.
6. If a return is requested, invoke the authorised return process.
7. Confirm the result using the transaction service response.

### Important design decisions

- Customer identity must be verified.
- The order API must enforce customer ownership.
- The model must not infer that a customer owns an order simply because they provide an order number.
- Return eligibility must be validated by the appropriate business rules.
- The model must not claim a return has been processed unless the transaction service confirms it.
- Customer-specific information must not be placed in a shared retrieval context.

### What not to do

- Index every customer's order and use RAG to answer order-status questions.
- Use an old indexed copy of order status as the authoritative answer.
- Allow the model to determine transaction eligibility without backend validation.
- Treat a generated confirmation as proof that a transaction succeeded.

### Acceptance criteria

- Policy questions use approved policy information.
- Order questions use current authorised order data.
- Customers cannot access another customer's information.
- Return actions are validated by the business service.
- The assistant accurately distinguishes recommendations from completed transactions.

---

## Example 3 — Product Knowledge Assistant

### Business request

"Build an assistant that helps users find products based on what they need, even if they do not know the exact product name."

### Understand the requirement

A user may ask:

"I need a lightweight laptop for travel with a long battery life."

The application needs to understand the intent and find suitable products.

### Architecture assessment

| Information | Type | Candidate approach |
|---|---|---|
| Product descriptions | Structured or semi-structured | Product catalogue |
| Product specifications | Structured | Product API or database |
| Product manuals | Unstructured | Search or RAG |
| Current price | Frequently changing | Live product or pricing API |
| Stock availability | Live operational | Inventory API |
| Similarity to user request | Semantic | Embeddings or semantic search |

### Recommended pattern

**Structured filtering + semantic retrieval + live APIs, where justified.**

A possible flow:

1. Interpret the user's requirements.
2. Extract relevant product attributes.
3. Apply structured filters to the product catalogue.
4. Use semantic retrieval if descriptions or user language require it.
5. Retrieve current prices and availability from authoritative services.
6. Present matching products with grounded explanations.

### Important design decisions

- Use structured fields for measurable constraints such as weight, size and price.
- Use semantic search for less structured concepts such as intended use or descriptive preferences.
- Do not rely on embeddings alone for numeric requirements.
- Retrieve current availability and pricing from the appropriate source.
- Explain why a product matched the user's stated needs.

### What not to do

- Put all product attributes into document chunks and expect RAG to perform precise filtering.
- Use a stale index as the source of current prices.
- Claim a product meets a numeric requirement without checking the actual specification.

### Acceptance criteria

- Numeric filters return products that meet the specified constraints.
- Semantic retrieval finds relevant products when wording differs.
- Current price and availability come from authoritative services.
- Explanations can be traced to product information.

---

## Example 4 — AI Assistant for Live Business Operations

### Business request

"Build an AI assistant that can answer questions about bookings, flights and operational status."

### Understand the requirement

The assistant may need to answer:

- "What is the status of this booking?"
- "Has this flight been delayed?"
- "What are the latest operational updates?"
- "Explain the disruption policy."
- "What options are available to this passenger?"

These questions do not all have the same information requirements.

### Architecture assessment

| Information | Type | Candidate approach |
|---|---|---|
| Booking record | Structured and personal | Booking API |
| Flight status | Live operational | Operational API |
| Disruption policy | Knowledge content | RAG or policy service |
| Passenger options | Business rules | Authoritative business service |
| Historical disruption reports | Historical content | Search or RAG |

### Recommended pattern

**Business APIs for current operations, RAG for supporting knowledge, and business services for decisions and actions.**

The assistant should not use an indexed document as the authoritative source for live flight or booking status.

### Important design decisions

- Define freshness requirements for operational information.
- Use the correct system of record for each operational fact.
- Apply passenger identity and booking ownership controls.
- Distinguish a published policy from an operational decision.
- Handle API unavailability without inventing a status.
- Ensure any booking change or passenger action is performed through an authorised service.

### What not to do

- Build a single vector index and expect it to represent the current operational state.
- Treat model-generated interpretations as authoritative operational decisions.
- Allow retrieved documents to authorise a booking change.

---

## Example 5 — A Small Application with a Few Documents

### Business request

"I have a small application with five short reference documents. I want users to ask questions about them."

### Understand the requirement

The application has a limited and relatively stable collection of content.

The first question should be whether a dedicated RAG pipeline is justified.

### Possible options

| Option | When it may be suitable |
|---|---|
| Include selected content in the model context | Small, stable content that fits within the available context |
| Simple document search | Exact or basic search is sufficient |
| Existing database search | Content is already stored in a suitable database |
| Lightweight retrieval | Content needs to be selected dynamically |
| Full RAG pipeline | Content volume, query complexity or growth justifies it |

### Recommended approach

Start with the simplest approach that meets the quality requirements.

A lightweight document retrieval implementation may be sufficient. A separate vector database, asynchronous ingestion service and complex orchestration layer may add unnecessary cost and operational effort.

### What to validate

- Does the content fit within the model context?
- Are documents updated frequently?
- Are users asking questions across multiple documents?
- Is semantic retrieval materially better than basic search?
- Are permissions or tenant isolation required?
- Is there a credible growth or scale requirement?

### Core lesson

A technology pattern should solve a real problem. Do not build an enterprise RAG platform for a use case that needs a simple document search.

---

## Example 6 — Multi-Tenant Knowledge Assistant

### Business request

"Build a SaaS application where each customer can upload their own documents and ask questions about them."

### Understand the requirement

The application must:

- Support multiple customer organisations.
- Store and retrieve customer-specific content.
- Ensure one customer cannot access another customer's information.
- Handle document ownership, updates and deletion.
- Support user-level permissions within each organisation.
- Scale ingestion and retrieval as usage grows.

### Architecture assessment

| Concern | Required consideration |
|---|---|
| Tenant identity | Trusted tenant context from authenticated application identity |
| Document ownership | Tenant and user ownership |
| Storage | Tenant-aware storage and access strategy |
| Retrieval | Permission-aware and tenant-scoped retrieval |
| Indexing | Tenant metadata and isolation controls |
| Deletion | Tenant-specific document and derived-index deletion |
| Observability | Avoid leaking content across tenant logs or diagnostics |
| Administration | Controlled access for customer administrators and support staff |

### Recommended pattern

A tenant-aware document ingestion and retrieval architecture.

The exact isolation model depends on risk, scale, regulatory obligations and platform capabilities.

Possible strategies include:

- Shared infrastructure with strongly enforced tenant filters.
- Separate indexes or collections per tenant.
- Separate storage or infrastructure for higher isolation requirements.

These approaches have different cost, complexity and isolation characteristics. Do not assume that a tenant metadata filter alone is sufficient for every SaaS environment.

### Important design decisions

- Derive tenant identity from trusted authentication context, not a user-supplied request parameter alone.
- Enforce tenant scope in the backend.
- Validate access at retrieval time.
- Protect against cross-tenant cache leakage.
- Apply tenant scope to ingestion, indexing, deletion and administration.
- Test negative access scenarios, not only successful queries.
- Ensure support access is explicitly governed and auditable.

### Acceptance criteria

- Tenant A cannot retrieve Tenant B's documents.
- Tenant users cannot access documents outside their permissions.
- Tenant deletion removes or appropriately invalidates all associated content and indexes.
- Cache and logging behaviour does not expose cross-tenant information.
- Isolation tests run as part of the delivery pipeline.

---

## Example 7 — Reviewing an Existing RAG Implementation

### Business request

"Our AI assistant sometimes gives incorrect answers even though the relevant information exists in our documents. Improve the RAG implementation."

### Do not immediately change the model or increase the chunk size.

First identify where the failure occurs.

### Diagnostic framework

| Failure point | Possible issue | What to inspect |
|---|---|---|
| Source | Relevant document missing | Source coverage and ingestion status |
| Extraction | Content not extracted correctly | Parsing, OCR and table extraction |
| Chunking | Context split incorrectly | Chunk boundaries and retained headings |
| Metadata | Important context lost | Source, version, date and classification |
| Embeddings | Semantic representation unsuitable | Embedding model and content language |
| Retrieval | Relevant content not returned | Search queries and retrieved candidates |
| Ranking | Good content ranked too low | Ranking and reranking |
| Filtering | Relevant content excluded | Metadata and permission filters |
| Context assembly | Evidence omitted or truncated | Token budget and context selection |
| Generation | Model misinterprets evidence | Prompt, model behaviour and grounding |
| Citation | Wrong source displayed | Citation mapping and source references |
| Freshness | Old information retrieved | Update and invalidation lifecycle |

### Recommended approach

1. Collect representative failed questions.
2. Capture the retrieved documents and relevant metadata.
3. Identify whether the correct source was available.
4. Determine whether the failure occurred during extraction, retrieval, filtering, context assembly or generation.
5. Correct the relevant stage.
6. Re-run the evaluation dataset.
7. Compare quality, latency and cost.
8. Document the change and its trade-offs.

### What not to do

- Increase the number of retrieved chunks without diagnosis.
- Change embedding models without a comparison dataset.
- Increase context size without checking relevance.
- Assume a more capable model will fix missing or incorrect evidence.
- Optimise a few demonstration questions while ignoring broader evaluation results.

### Core lesson

A RAG answer is the result of a pipeline. Diagnose the stage that failed before changing the technology.

---

## Example 8 — A User Asks the AI to Take Action Based on a Document

### Business request

"Read the supplier contract and approve the payment if the conditions are met."

### Understand the requirement

This is not simply a document retrieval problem. It combines:

- Document understanding.
- Structured business information.
- Policy or contractual interpretation.
- Financial controls.
- An approval workflow.
- A consequential business action.

### Recommended pattern

**Document retrieval and analysis + authoritative business data + controlled workflow.**

The AI may help extract relevant contract clauses and identify conditions for review. It must not independently bypass the organisation's approval and payment controls.

### Important design decisions

- Establish which contract version is authoritative.
- Retrieve relevant clauses with traceable references.
- Retrieve payment and supplier information from authoritative systems.
- Validate conditions through approved business rules.
- Apply the organisation's approval policy.
- Require authorised human approval where required.
- Execute payment only through the approved payment workflow.
- Audit the evidence, decision, approver and resulting transaction.

### Core lesson

Retrieving information and recommending an action are different from having authority to execute that action.

**RAG provides context. It does not provide business authority.**