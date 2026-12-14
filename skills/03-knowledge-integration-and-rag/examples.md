# Worked Example: Company Policy AI Assistant

This example demonstrates how an AI coding assistant should apply the Knowledge Integration & RAG skill to a real application requirement.

## 1. The user's prompt

I want to build an AI assistant for our company.

Employees should be able to ask questions such as:

- What is our annual leave policy?
- How many days of parental leave are available?
- What is the process for requesting business travel?
- Can I claim expenses for working from home?

The assistant should read our internal PDF and Word documents and answer questions based on company policies.

It should provide references to the documents it uses.

Some documents are only accessible to HR and management, so employees should not be able to retrieve restricted information.

I want to use AI to build this feature. Recommend the architecture and implementation approach.

## 2. How the AI should analyse the requirement

Before writing code, the assistant should identify the architectural requirements.

| Requirement | Architectural implication |
|---|---|
| Questions across multiple documents | Document retrieval |
| Natural-language questions | Semantic or hybrid search |
| PDF and Word files | Document extraction and processing |
| References to source documents | Citation and source tracking |
| Restricted HR documents | Permission-aware retrieval |
| Updated policies | Index synchronisation |
| Answers based on company policies | Grounded generation |
| Unknown answers | Explicit uncertainty handling |

## 3. Architecture decision

**Recommended approach: Retrieval-Augmented Generation (RAG).**

Why?

The application needs to retrieve relevant sections from a collection of internal documents before generating an answer.

The documents are too extensive to include in every model request, and the collection may change over time.

A RAG architecture is appropriate, provided that the existing platform does not already offer sufficient document retrieval capabilities.

### Proposed logical architecture

```text
                 EMPLOYEE
                    |
                    v
              Web Application
                    |
                    v
             Authentication
                    |
                    v
             AI Assistant API
                    |
                    v
           Retrieval Orchestrator
                    |
           +--------+--------+
           |                 |
           v                 v
     Access Control     Search / Retrieval
                             |
                             v
                      Knowledge Index
                             |
                             v
                      Relevant Sections
                             |
                             v
                       AI Model
                             |
                             v
                  Answer + Citations
```

A separate ingestion flow maintains the knowledge index:

```text
Company Document Repository
            |
            v
      Document Connector
            |
            v
     Content Extraction
            |
            v
     Metadata Processing
            |
            v
      Content Chunking
            |
            v
      Search / Indexing
            |
            v
       Knowledge Index
```

These are logical capabilities. They do not necessarily require separate deployed services.

## 4. Technology selection

The AI should inspect the existing application before selecting specific technologies.

An example decision could look like this:

| Capability | Candidate technology | Reason |
|---|---|---|
| Original documents | Existing document storage | Preserve source documents |
| Document extraction | Appropriate PDF/DOCX parser | Extract searchable content |
| Search | Existing search platform or PostgreSQL capabilities | Avoid unnecessary infrastructure |
| Semantic retrieval | pgvector or existing vector search | Support conceptual matching |
| AI model | Existing approved model provider | Generate grounded answers |
| Backend | Existing application API | Centralise permissions |
| Authentication | Existing identity provider | Reuse established identity |
| Monitoring | Existing observability platform | Trace retrieval and generation |

These are candidates, not mandatory selections.

For example, if the existing database already supports the required search and vector capabilities, introducing another database may not be justified.

## 5. Example data model

The application needs to retain document identity, metadata and access information.

An illustrative model:

**KnowledgeDocument**

| Field | Purpose |
|---|---|
| id | Unique document identifier |
| title | Document title |
| source_id | Original source reference |
| version | Document version |
| status | Draft, approved, superseded |
| classification | Public, internal, confidential, restricted |
| owner | Responsible department |
| effective_date | Policy effective date |
| updated_at | Last modification |
| ingestion_status | Processing status |

**KnowledgeChunk**

| Field | Purpose |
|---|---|
| id | Unique chunk identifier |
| document_id | Parent document |
| content | Extracted text |
| section | Document section |
| page_number | Original page reference |
| metadata | Retrieval attributes |
| embedding | Semantic representation, if used |

The actual schema should reflect the existing application's data model and search platform.

## 6. Example user interaction

Employee asks:

"How many days of annual leave am I entitled to?"

The application should:

1. Authenticate the employee.
2. Establish the employee's permitted knowledge scope.
3. Search approved policy documents.
4. Retrieve the relevant annual leave section.
5. Check that the document is current and accessible.
6. Provide the retrieved content to the model.
7. Generate an answer grounded in the retrieved section.
8. Return the document reference.

### Illustrative response

"According to the company's Annual Leave Policy, the annual leave entitlement is specified in the policy section applicable to your employee category.

You can review the relevant section here:

Source: Annual Leave Policy  
Section: Annual Leave Entitlement  
Version: 2026"

The actual entitlement must come from the retrieved document. The AI must not invent a number or assume all employee categories have the same entitlement.

## 7. Security example

Consider two users:

- Employee A: Standard employee.
- Employee B: HR manager.

A restricted HR document contains information about internal compensation policies.

When Employee A asks about compensation:

- The retrieval layer must not return restricted content.
- The model must never receive that content as context.
- The application must not rely on the model to hide information after retrieval.

When Employee B asks the same question:

- The application checks the HR manager's permissions.
- If authorised, relevant content can be retrieved.
- The answer includes appropriate source references.

This must be enforced by the backend, not by hiding documents in the user interface.

## 8. Example acceptance criteria

| ID | Acceptance criterion |
|---|---|
| AC-01 | Employees can ask questions about approved company policies. |
| AC-02 | Answers are grounded in retrieved policy content. |
| AC-03 | Answers include valid document references. |
| AC-04 | Restricted documents are not retrieved for unauthorised users. |
| AC-05 | Updated policies are reflected within the agreed freshness target. |
| AC-06 | Superseded policies are not presented as current guidance. |
| AC-07 | The assistant acknowledges when sufficient evidence is unavailable. |
| AC-08 | Retrieval and access decisions can be audited. |

## 9. What the AI should implement

A proposed implementation sequence:

**Phase 1 — Foundation**
- Inspect the existing application and infrastructure.
- Identify document sources and permissions.
- Agree the logical architecture.
- Define the document and metadata model.

**Phase 2 — Knowledge ingestion**
- Implement document discovery and ingestion.
- Extract content from supported formats.
- Preserve document and section references.
- Implement indexing and update handling.

**Phase 3 — Retrieval and AI**
- Implement permission-aware retrieval.
- Integrate the approved AI model.
- Generate answers grounded in retrieved content.
- Return source citations.

**Phase 4 — Validation**
- Test representative questions.
- Test restricted document access.
- Test outdated and conflicting documents.
- Test missing information.
- Evaluate answer grounding and retrieval quality.

**Phase 5 — Operational readiness**
- Add ingestion monitoring.
- Add retrieval and generation observability.
- Define retention and deletion.
- Document operational ownership.

## 10. Architectural lessons

This example demonstrates why building an AI assistant is more than connecting a frontend to an LLM.

The application needs an architecture for:

- Finding information.
- Understanding its source and authority.
- Processing and maintaining knowledge.
- Enforcing access permissions.
- Retrieving relevant context.
- Grounding generated answers.
- Validating quality.
- Operating the solution over time.

The AI model generates the answer. The surrounding architecture determines what information it can use, whether it is allowed to access it, and how trustworthy the resulting answer can be.