---
name: database-architecture-selection
description: Evaluate an application's data and persistence requirements, inspect its existing architecture, compare suitable database and storage options, and recommend a justified design before implementation. Use when building or changing features involving user preferences, profiles, application state, business records, files, search, AI memory, caching, or data persistence.
---

# Database Architecture & Selection

## Purpose

Help an AI coding assistant make sound, proportionate data architecture decisions. Translate product behaviour into data requirements, assess the existing system, compare technology choices, and provide a practical implementation plan.

This skill is not a prompt to automatically add a database. The best recommendation may be to reuse the database, storage service, or persistence pattern already present.

## Core principles

1. **Understand the behaviour before choosing technology.** Start with what the application must remember, retrieve, update, share, protect, and retain.
2. **Inspect before proposing.** Examine the repository, existing database, ORM, migrations, schemas, data access patterns, deployment configuration, and established conventions where accessible.
3. **Prefer the simplest adequate architecture.** Avoid introducing a second database, cache, vector store, or data platform without a clear requirement.
4. **Separate data needs.** Durable business records, user preferences, temporary session state, files, search indexes, analytics events, and AI retrieval memory are different concerns.
5. **Treat security and ownership as first-class requirements.** Identify user, tenant, role, data sensitivity, retention, and deletion requirements.
6. **Explain trade-offs.** Recommendations must state why an option fits and what it costs in complexity, operations, portability, consistency, and future change.
7. **Do not confuse popularity with suitability.** Do not recommend a technology because it is fashionable or familiar.
8. **Do not confuse AI context with durable memory.** A model's context window is not a reliable persistence layer.
9. **Do not confuse vector search with a complete memory system.** Embeddings and vector retrieval can support semantic search, but do not by themselves provide ownership, lifecycle, truth, permissions, or reliable updates.
10. **Do not make destructive or production changes without explicit approval.**

## When to use

Use this skill when a requirement involves any of the following:

- Remembering user preferences, profiles, settings, or history across sessions.
- Persisting business entities or transactions.
- Sharing data across devices, users, tenants, or services.
- Storing files, images, documents, or generated artefacts.
- Searching structured, textual, or semantic information.
- Maintaining AI conversation history, user memory, or retrieval context.
- Caching frequently accessed information.
- Choosing, replacing, or adding a database or storage service.
- Reviewing an existing data architecture for reliability, scale, cost, or maintainability.

## Required workflow

### Phase 1 — Understand the requirement

Translate the requested behaviour into explicit data questions:

- What information must be stored?
- Is it durable, temporary, derived, or reproducible?
- Who creates, owns, reads, updates, and deletes it?
- Is it private to a user, shared by a family/team, tenant-scoped, or public?
- How long must it be retained?
- Must it survive logout, restart, device changes, or deployment?
- What are the read/write patterns and expected volumes?
- Does the application need transactions or strong consistency?
- Are relationships, constraints, joins, or complex queries important?
- Is flexible or evolving schema important?
- Is full-text search, semantic retrieval, geospatial search, or analytics needed?
- What are the availability, latency, recovery, residency, compliance, and budget expectations?

If essential information is missing, state assumptions and ask only the most consequential clarification. Do not block a useful initial assessment over details that can be safely treated as assumptions.

### Phase 2 — Inspect the existing application

Where repository access is available, inspect relevant files and identify:

- Existing database engines and managed data services.
- ORM/query builder and data access layer.
- Entity models, schemas, migrations, constraints, and indexes.
- Authentication and user/tenant identity model.
- Existing cache, object storage, search, queue, and event infrastructure.
- API boundaries and services that read or write the data.
- Existing backup, restore, observability, and deployment practices.
- Tests and conventions for data access.

Report what was actually found. Do not claim to have inspected files or infrastructure that are not accessible.

If no repository is available, clearly label the recommendation as a requirements-based reference design rather than an assessment of the actual codebase.

### Phase 3 — Classify the data

Classify each data category before choosing a store:

| Data category | Typical characteristics | Common starting point |
|---|---|---|
| Core business records | Durable, structured, relationships, transactions | Relational database |
| User preferences/settings | Small, structured, user-owned, frequently read | Existing relational/document database |
| Flexible documents | Variable shape, document-centric access | Relational JSON support or document database |
| Session/temporary state | Short-lived, fast access, expiry | In-memory or cache store |
| Files and media | Large binary objects and metadata | Object storage plus metadata database |
| Full-text search | Tokenisation, ranking, filters | Database search or search engine |
| Semantic retrieval | Embeddings and similarity search | Vector extension or vector database |
| Analytics/event history | High-volume append-oriented analysis | Event pipeline and analytical store, when justified |
| AI conversation history | Durable transcript, metadata, permissions, retention | Primary database or document store; retrieval index if needed |

A single application may use multiple categories, but do not automatically assign each category a separate technology.

### Phase 4 — Evaluate candidate technologies

Use `decision-framework.md` to compare realistic options. Consider the existing stack first.

At minimum, evaluate relevant options across:

- Data model fit.
- Query and access patterns.
- Transaction and consistency needs.
- Schema evolution.
- Expected scale and performance.
- Security and tenant isolation.
- Backup, recovery, and operational maturity.
- Hosting, licensing, and total cost.
- Team familiarity and ecosystem.
- Portability and vendor lock-in.
- Integration with the current application.

Do not create false precision with arbitrary scores. If using a scorecard, explain its weighting and mark unknowns.

### Phase 5 — Make a recommendation

Provide:

1. Recommended option.
2. Why it fits the requirements.
3. Why the main alternatives were not selected.
4. Whether existing infrastructure can be reused.
5. Important assumptions and unresolved questions.
6. Risks and mitigations.
7. Conditions that would justify revisiting the decision.

Prefer one clear recommendation with bounded alternatives, not a long list of equally weighted technologies.

### Phase 6 — Design the data and access model

For the recommended approach, describe as appropriate:

- Entities/collections and their responsibilities.
- Key fields and relationships.
- Primary keys and ownership/tenant keys.
- Constraints, indexes, and uniqueness rules.
- Data lifecycle, retention, archival, and deletion.
- Migration and schema evolution.
- API/service boundaries and access patterns.
- Authorisation enforcement and tenant isolation.
- Backup, restore, and recovery expectations.
- Observability without exposing sensitive data.

Do not invent detailed schemas before understanding the domain. Label illustrative schemas as examples.

### Phase 7 — Produce an implementation plan

Provide an incremental plan that fits the current architecture:

1. Data model and migration.
2. Repository/service or data access implementation.
3. API or application integration.
4. Authentication and authorisation checks.
5. Validation and error handling.
6. Tests, including ownership and tenant-isolation tests.
7. Operational configuration, backup, and monitoring.
8. Rollout, migration, and rollback approach.

Keep the change proportionate. Do not introduce microservices, CQRS, event sourcing, sharding, or additional infrastructure unless the requirements justify them.

### Phase 8 — Validate

Define acceptance criteria covering:

- Data persists across sessions and application restarts where required.
- The correct user or tenant can access the data.
- Other users or tenants cannot access it.
- Updates, deletion, and reset behave as specified.
- Concurrent updates and duplicate requests are handled appropriately.
- Query performance is acceptable for expected usage.
- Migrations and rollback are understood.
- Backup and restore expectations are addressed.
- Sensitive information is not unnecessarily logged or exposed.

## Special guidance: user preferences and AI memory

For a requirement such as "the application should remember my preferences", distinguish at least these concepts:

### A. User profile and preferences

Examples: language, timezone, notification choices, display settings, accessibility preferences.

Usually structured, explicitly editable, and associated with an authenticated user. Store in the existing primary database unless a strong reason suggests otherwise.

### B. Conversation history

A durable record of messages and conversation metadata. Consider ownership, retention, deletion, pagination, and privacy. It may be stored in a relational or document-oriented system depending on access patterns and existing architecture.

### C. Semantic retrieval memory

Information that should be found by meaning rather than exact identifiers or filters. This may use embeddings and vector search. Consider source references, freshness, deduplication, permissions, deletion propagation, and retrieval quality.

### D. Working/session memory

Short-lived state needed during an active workflow or conversation. It may fit in application memory or a cache with expiry, depending on durability and availability needs. Do not treat a cache as the sole source of truth for important records unless its durability guarantees and recovery design explicitly support that use.

### E. Derived or summarised memory

Summaries and extracted facts derived from source records. Preserve provenance and timestamps, define refresh rules, and ensure stale or incorrect summaries can be corrected or removed.

A complete AI memory design may combine these patterns, but should not assume every application needs all of them.

## Guardrails

- Never expose credentials, connection strings, secrets, or personal data in reports.
- Never weaken authentication or row/tenant-level access controls to make a feature work.
- Never assume that hiding a UI element provides data security.
- Never store sensitive information merely because it may be useful later.
- Never log full prompts, documents, tokens, or personal records by default.
- Never recommend Redis as the authoritative store for durable business data without validating persistence, recovery, and consistency requirements.
- Never recommend a vector database simply because the application uses AI.
- Never recommend MongoDB solely because the schema might change.
- Never recommend microservices or a separate database per feature by default.
- Never run destructive migrations, delete data, or change production infrastructure without explicit approval.
- If the evidence is insufficient, state what cannot yet be concluded.

## Expected output

Use `output-template.md` and deliver:

1. Executive recommendation.
2. Requirement and data classification.
3. Existing architecture findings (or state that the repository was unavailable).
4. Candidate comparison and trade-offs.
5. Recommended data model and access approach.
6. Security, privacy, and lifecycle considerations.
7. Incremental implementation plan.
8. Acceptance criteria and risks.
9. Open questions and assumptions.

Start with a concise summary of the recommended changes and rationale. Do not implement until the user approves the approach or explicitly asks for implementation.
