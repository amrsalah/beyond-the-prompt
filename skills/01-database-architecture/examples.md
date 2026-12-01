# Worked Examples

These examples illustrate how to reason from behaviour to architecture. They are not universal prescriptions.

## Example 1 — Remember my preferences

**Human expectation:** "When I return, the application remembers my language, timezone, and notification preferences."

**Data classification:**
- Durable user-owned settings.
- Structured, relatively small records.
- Read frequently, updated occasionally.
- Must follow the user across sessions and devices.

**Likely approach:** Store preferences in the application's existing primary database, associated with the authenticated user. A relational database is often suitable. Use a separate store only if the existing architecture or workload justifies it.

**Important design details:**
- Validate allowed values.
- Enforce user ownership server-side.
- Decide defaults and reset behaviour.
- Consider tenant scoping if users belong to organisations.
- Do not put sensitive profile details into logs.

**Avoid:** Introducing Redis or a new document database solely for a small preferences feature.

## Example 2 — Remember previous AI conversations

**Human expectation:** "When I return, I can see my previous conversations."

**Data classification:**
- Durable conversation and message history.
- User/tenant-owned.
- Requires pagination, retention, deletion, and access controls.

**Likely approach:** Use the existing relational or document database based on the current application model and query patterns. Store conversation metadata and messages with clear ownership and timestamps.

**Additional considerations:**
- Large conversation histories may need pagination or archival.
- Define retention and user deletion behaviour.
- Avoid exposing one user's conversations to another.
- Consider whether message content contains sensitive data.
- Do not assume the model context window stores history.

## Example 3 — Ask questions about uploaded documents

**Human expectation:** "I upload documents and ask questions in natural language."

**Possible architecture:**
- Object storage for original files.
- Primary database for file metadata, owner, permissions, processing status, and source references.
- Extraction/chunking pipeline.
- Embedding generation.
- Vector search in an existing database extension or dedicated service, if justified.
- Retrieval service that checks permissions before returning content to the model.

**Critical point:** Vector similarity is not authorisation. Enforce access control before retrieved content is passed to the model. Plan for document replacement, deletion, re-indexing, and source traceability.

## Example 4 — Fast dashboard showing recent information

**Human expectation:** "The dashboard should load quickly."

**First investigate:** Query design, indexes, pagination, payload size, database performance, and frontend behaviour.

**Possible approach:** Add caching only for measured hot data where staleness is acceptable. Define expiry or invalidation rules. Keep the primary database as the source of truth for durable records.

**Avoid:** Adding Redis before profiling the actual bottleneck.

## Example 5 — User activity analytics

**Human expectation:** "I want to understand how people use the application over time."

**Possible architecture:** Capture carefully selected events, define event schemas and privacy controls, then decide whether the existing database is sufficient or whether an event pipeline and analytical store are justified by volume and reporting needs.

**Avoid:** Retaining every possible event forever. Define purpose, minimisation, retention, and access policies.

## Example 6 — Flexible profile fields

**Human expectation:** "Different customer types have different profile attributes."

**Possible approaches:**
- Relational tables for stable, important attributes and relationships.
- JSON columns for bounded flexibility where appropriate.
- Document storage where whole-document access and schema variability dominate.

**Decision:** Consider query patterns, validation, reporting, constraints, and future evolution. Flexible schema does not mean schema-free thinking.
