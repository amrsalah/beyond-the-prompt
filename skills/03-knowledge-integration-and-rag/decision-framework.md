# Knowledge Integration & RAG — Decision Framework

## 1. Start with the question the application must answer

Classify the requirement before selecting an architecture.

| Requirement | Example | Initial direction |
|---|---|---|
| Find information in documents | "What does our travel policy say?" | Search or RAG |
| Find information across many documents | "Compare these three policy documents." | RAG |
| Retrieve a known structured record | "Show my latest booking." | Business API or controlled database query |
| Retrieve current operational status | "Has my order shipped?" | Authoritative API |
| Explain a record using a policy | "Does this booking qualify for a refund?" | API + RAG + model reasoning |
| Execute a business transaction | "Cancel my booking." | Authorised business API and workflow |
| Find similar historical cases | "Show cases similar to this one." | Search, semantic retrieval or hybrid search |
| Answer general public questions | "Explain how OAuth works." | Model knowledge, optionally approved external search |

**Decision rule:** If the application needs a current business fact, retrieve it from the authoritative business system. If it needs to find relevant information in a body of content, consider search or RAG.

## 2. Identify the source of truth

For every information requirement, record:

| Question | What to establish |
|---|---|
| Source | Where does the information live? |
| Owner | Who is accountable for its correctness? |
| Authority | Is this the authoritative source or a copy? |
| Format | Structured, semi-structured or unstructured? |
| Freshness | How often does it change? |
| Access | Which identities can access it? |
| Scope | Which users, tenants or organisations can see it? |
| Lifecycle | How is it updated, archived and deleted? |
| Evidence | Must the application provide a source reference? |

Avoid creating a second source of truth just to make information available to an AI model.

If information is copied into an index, define how that copy stays aligned with the authoritative source.

## 3. Select the information access pattern

### Pattern A — Direct database query

Consider when:
- The information is structured.
- The application already owns the data.
- The query is well-defined.
- Existing access controls can be enforced.

Advantages:
- Direct access to structured records.
- No separate retrieval index required.
- Can be efficient for predictable queries.

Trade-offs:
- Requires careful query design and authorisation.
- Direct database access from an AI agent can create security and coupling risks.
- Complex business rules should remain in appropriate application or domain services.

Prefer a controlled backend query or business service over giving an AI model unrestricted database access.

### Pattern B — Business API

Consider when:
- Information belongs to another business system.
- The information changes frequently.
- The source system owns business rules.
- The application needs transactions or operational actions.
- Access must be mediated by an existing service boundary.

Advantages:
- Preserves source-system ownership.
- Supports current information.
- Can expose business capabilities and validation.
- Enables centralised authorisation and audit.

Trade-offs:
- API availability and latency affect the experience.
- Rate limits and dependency failures must be handled.
- API contracts and versioning need management.
- Multiple APIs may require orchestration.

Use APIs for operations such as retrieving bookings, checking inventory, updating orders or processing a transaction.

### Pattern C — Keyword or full-text search

Consider when:
- Users search for known terms, names, codes or phrases.
- Exact matches are important.
- Content already exists in a searchable platform.
- Semantic similarity is not a key requirement.

Advantages:
- Often simpler than a vector-based architecture.
- Good for exact terms and identifiers.
- May reuse existing search infrastructure.

Trade-offs:
- Users may phrase queries differently from the source content.
- Synonyms and conceptual similarity can be difficult.
- Relevance depends on indexing and ranking configuration.

### Pattern D — Semantic or vector retrieval

Consider when:
- Users express questions differently from the wording in source content.
- Conceptual similarity matters.
- Relevant information is spread across unstructured content.
- Exact keyword matching is insufficient.

Advantages:
- Can retrieve conceptually related content.
- Useful for natural-language questions.
- Supports similarity-based discovery.

Trade-offs:
- Similarity does not guarantee factual relevance.
- Embeddings and indexes require lifecycle management.
- Retrieval quality depends on content processing and evaluation.
- Metadata and access filtering remain essential.
- Vector infrastructure adds operational complexity.

### Pattern E — RAG

Consider when:
- The model needs relevant external context to answer.
- Information is distributed across documents or knowledge sources.
- The full source material is too large to include in every model request.
- Answers need to be grounded in retrieved content.

Advantages:
- Provides contextual information without retraining the model.
- Can support large and changing knowledge collections.
- Can provide references to source material.
- Allows knowledge sources to evolve independently of the model.

Trade-offs:
- Retrieval can miss relevant information.
- Incorrect or incomplete context can produce misleading answers.
- Ingestion and indexing introduce operational requirements.
- Permission enforcement is more complex than a simple document search.
- Evaluation is required to measure quality.

RAG is not automatically required for a small, fixed set of short documents. A simpler search-and-context approach may be adequate.

### Pattern F — Hybrid knowledge architecture

Consider when:
- The application needs both document knowledge and current business data.
- Different questions require different sources.
- The answer combines policies, reference information and operational records.

Example:

1. Retrieve the relevant refund policy using RAG.
2. Retrieve the customer's booking through an authorised API.
3. Apply the relevant business rules.
4. Generate an explanation grounded in the retrieved information.
5. If the user requests a refund, route the action through the authorised refund service.

Advantages:
- Uses each source for the information it owns.
- Can combine policy understanding with current business facts.
- Avoids treating a stale index as an operational source of truth.

Trade-offs:
- Requires source selection and orchestration.
- Multiple dependencies affect latency and availability.
- Conflicts between sources need explicit handling.
- Access control and audit must span the complete request.

## 4. Decide whether RAG is actually necessary

Use this checklist:

- [ ] The application needs information beyond the model's built-in knowledge.
- [ ] The relevant information exists in identifiable source systems.
- [ ] The information is suitable for retrieval.
- [ ] The content is sufficiently large, varied or dynamic to justify retrieval.
- [ ] The existing search or application capabilities are insufficient.
- [ ] The team can maintain ingestion, indexing and updates.
- [ ] Access permissions can be enforced.
- [ ] Retrieval quality can be evaluated.
- [ ] The business value justifies the additional complexity.

If most answers are no, consider a simpler approach.

## 5. Select the retrieval approach

| Approach | Best suited to | Main consideration |
|---|---|---|
| Keyword search | Exact terms, identifiers and phrases | Term matching and ranking |
| Semantic search | Conceptual similarity | Embedding quality and relevance |
| Hybrid search | Mixed exact and conceptual queries | Combining and tuning result sets |
| Metadata filtering | Narrowing by source, date, type or category | Metadata quality and filter correctness |
| Reranking | Improving ordering of retrieved candidates | Additional latency and processing cost |

Do not assume that vector search is always better than keyword search.

A query containing a booking reference, policy number or product code may need exact matching. A question about the meaning of a policy may benefit from semantic retrieval.

Hybrid retrieval is a candidate when both query types are important.

## 6. Decide how content should be indexed

Before selecting chunk sizes or embedding models, understand the content.

| Content characteristic | Design consideration |
|---|---|
| Long narrative documents | Preserve sections and logical boundaries |
| Policies and procedures | Preserve headings, clauses and effective dates |
| Tables | Preserve row and column relationships |
| Technical manuals | Retain hierarchy, code blocks and references |
| Frequently updated documents | Define incremental re-indexing |
| Scanned documents | Assess OCR accuracy |
| Large files | Consider processing limits and asynchronous ingestion |
| Multiple versions | Track version, status and effective date |

### Chunking decisions

Evaluate:

- Whether chunks follow natural document boundaries.
- Whether headings and surrounding context are retained.
- Whether chunks are too small to preserve meaning.
- Whether chunks are too large to retrieve precisely.
- Whether overlap is needed.
- Whether a parent-child or hierarchical retrieval strategy is justified.

Do not prescribe one universal chunk size. Test representative documents and queries.

### Metadata decisions

Useful metadata may include:

- Source system.
- Document ID.
- Document title.
- Content type.
- Owner.
- Tenant or organisation.
- Classification.
- Version.
- Publication or effective date.
- Last modified date.
- Section or page.
- Access-control attributes.
- Ingestion status.

Only capture metadata that has a clear retrieval, governance or operational purpose.

## 7. Choose the storage and search capabilities

Assess existing infrastructure first.

| Capability | Possible implementation direction |
|---|---|
| Original documents | Existing document or object storage |
| Extracted content | Existing database or search platform |
| Full-text search | Existing search engine or database search |
| Embeddings | Vector-capable database or search service |
| Metadata | Existing database or search index |
| Ingestion state | Existing job or workflow infrastructure |
| Live business information | Existing business APIs |
| Access decisions | Existing identity and authorisation services |

Examples of technology categories include:

- Relational databases with full-text or vector capabilities.
- Dedicated search engines.
- Managed vector databases.
- Cloud document and AI search services.
- Existing enterprise content management platforms.

Select a specific technology only after assessing existing platform standards, operational skills, deployment constraints, data residency, security, scale and cost.

Do not deploy a dedicated vector database solely because a tutorial uses one.

## 8. Design freshness and synchronisation

Determine how quickly source changes must be reflected in answers.

| Freshness requirement | Possible strategy |
|---|---|
| Rarely changing reference content | Scheduled ingestion |
| Daily or periodic updates | Scheduled incremental processing |
| Frequent document updates | Change detection and incremental indexing |
| Near-real-time changes | Event-driven processing where justified |
| Live operational status | Query the authoritative API |
| Immediate deletion or permission revocation | Explicit invalidation and access re-evaluation |

Important distinctions:

- Index freshness is not the same as source freshness.
- A recently indexed document may still contain outdated information.
- A cached permission decision may become invalid.
- Deleting a source document must trigger the appropriate downstream deletion or invalidation.
- A RAG index should not be treated as authoritative for rapidly changing operational data.

Define and test a measurable freshness target.

## 9. Design identity and access enforcement

Answer these questions:

1. Is the application acting on behalf of an individual user?
2. Does the source system support delegated user access?
3. Are permissions inherited from a source platform?
4. Are permissions document-level, record-level, tenant-level or role-based?
5. How are permissions represented in the retrieval index?
6. How are revoked permissions reflected?
7. Can the application prove which user accessed which source?

Possible approaches:

- User-delegated access to source systems.
- Backend authorisation before retrieval.
- Permission-aware search filters.
- Document-level access-control metadata.
- Source-system permission checks.
- A combination of these approaches.

A retrieval filter is only effective if the identity and permission data used by that filter are trustworthy and current.

Never assume that filtering by a tenant ID alone is sufficient for all access-control requirements.

## 10. Define answer-generation behaviour

Decide what the assistant should do when evidence is available, incomplete or conflicting.

| Retrieval outcome | Expected behaviour |
|---|---|
| Strong relevant evidence | Answer with appropriate sources |
| Partial evidence | Answer only supported parts and identify gaps |
| No relevant evidence | Say that sufficient information was not found |
| Conflicting sources | Identify the conflict and source differences |
| Outdated content | Disclose its date or seek a current source |
| Restricted content | Do not disclose it |
| Live data unavailable | Explain the dependency failure; do not invent a status |
| Action requested | Use an authorised business operation, not generated text alone |

Define citation behaviour. The application must not invent document references, page numbers or source links.

## 11. Evaluate the architecture

Create a representative evaluation dataset before declaring the solution successful.

Include:

- Common questions.
- Questions requiring exact terms.
- Questions requiring conceptual understanding.
- Questions spanning multiple documents.
- Questions with no answer in the knowledge base.
- Questions involving outdated information.
- Questions with conflicting source content.
- Questions from users with different access permissions.
- Questions involving tenant boundaries.
- Questions requiring live API data.
- Questions that request an action.

Evaluate:

| Area | Example measure |
|---|---|
| Retrieval | Relevant source found |
| Retrieval | Relevant content appears in top results |
| Grounding | Answer supported by evidence |
| Citation | Citation points to supporting content |
| Freshness | Updated content appears within target |
| Security | Restricted content is not retrieved or disclosed |
| Reliability | Graceful handling of source failures |
| Performance | End-to-end response time |
| Cost | Retrieval and model cost per request |

Choose metrics appropriate to the use case. No single retrieval or language-model metric proves that the overall application is reliable.

## 12. Architecture decision record

For material decisions, document:

- Decision.
- Business requirement.
- Options considered.
- Selected option.
- Reasons.
- Trade-offs.
- Security implications.
- Operational implications.
- Cost implications.
- Assumptions.
- Consequences.
- Conditions that would trigger reassessment.

This avoids turning a technology choice into an undocumented permanent assumption.

## 13. Final recommendation test

Before presenting a recommendation, confirm:

- [ ] The information requirement is understood.
- [ ] The authoritative source is identified.
- [ ] RAG is justified, not assumed.
- [ ] Live operational information uses an appropriate source.
- [ ] Existing capabilities have been assessed.
- [ ] Identity and access controls are addressed.
- [ ] Content ingestion, updates and deletion are covered.
- [ ] Retrieval and answer quality can be evaluated.
- [ ] Source references and uncertainty are handled.
- [ ] Operational ownership is clear.
- [ ] Complexity is proportionate to the business value.

**The best architecture is not the one with the most sophisticated retrieval stack. It is the simplest architecture that reliably gives the right user the right information, with the right level of evidence and control.**