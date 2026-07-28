# NoSQL / Document Databases

## Why it matters
Not every dataset fits neatly into rows and fixed columns. Knowing when NoSQL is the right call — and
being able to justify it — is a stronger signal than being able to use MongoDB's API.

## Core concepts

### The document model
Each record is a self-contained, JSON-like document rather than a row constrained to a fixed schema.
Documents in the same collection can have different shapes, and nested/array data lives directly
inside a document instead of requiring a join.

### When document/NoSQL databases fit well
- Data that doesn't need strict relational integrity between records (a chat message doesn't need a
  foreign-key relationship the way a financial ledger entry does).
- Schema that varies or evolves (some messages have attachments/reactions, some don't).
- Very high write volume where the flexibility and horizontal scalability of a document store outweigh
  relational guarantees.

### When relational (SQL) still wins
- Data with strict relationships that must stay consistent (user accounts, financial records, anything
  where a foreign-key constraint meaningfully protects data integrity).
- Complex multi-table queries — SQL joins are more expressive than most document databases' query
  languages for this.

### A good real split (not hypothetical — this is an actual working pattern)
Users, channels, and memberships (relational, structured, referencing each other) in PostgreSQL;
chat messages (high-volume, append-only, document-shaped, don't need to join against other tables in
most reads) in MongoDB. Same system, two databases, each used for what it's actually good at — this is
a legitimate, common production pattern, not a compromise.

### Other NoSQL categories (know they exist beyond document stores)
- **Key-value stores** (Redis) — simplest model, extremely fast, used for caching/sessions/counters.
- **Wide-column stores** (Cassandra) — optimized for massive write throughput across distributed nodes.
- **Graph databases** (Neo4j) — optimized for traversing relationships (social networks, recommendation
  engines) where the relationships themselves are the primary thing being queried.

### CAP theorem
In a distributed system, you can't simultaneously guarantee all three of:
- **Consistency** — every read gets the most recent write.
- **Availability** — every request gets a response (even if not the latest data).
- **Partition tolerance** — the system keeps working despite network failures between nodes.
In practice, partition tolerance isn't optional in a real distributed system, so the real-world choice
is between consistency and availability during a partition. You don't need to design around this at
entry level, but recognize the term and the rough tradeoff if it comes up.

### MongoDB-specific things worth knowing
- Indexes work similarly to relational databases (and are just as important for query performance).
- Aggregation pipelines are MongoDB's answer to complex queries/joins — a series of stages
  (`$match`, `$group`, `$sort`, etc.) applied in sequence.
- Schema validation *can* be enforced at the database level even though MongoDB doesn't require a fixed
  schema — worth knowing this exists rather than assuming "NoSQL" means "no validation at all."

## Common interview questions
- When would you choose a document database over a relational one, concretely?
- What is the CAP theorem, in your own words?
- What's the tradeoff of a flexible schema (easy to evolve vs. harder to guarantee data integrity)?
- Can two databases coexist in one system? When does that make sense vs. add unnecessary complexity?

## Further reading
- MongoDB's official "NoSQL vs SQL" comparison docs.
- "Designing Data-Intensive Applications" by Martin Kleppmann — the standard reference for this whole
  space, worth reading in full eventually, not just for this one topic.
