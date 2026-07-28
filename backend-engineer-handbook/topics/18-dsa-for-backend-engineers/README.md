# DSA for Backend Engineers

## Why it matters
This isn't a duplicate of a general DSA interview-prep roadmap — it's specifically about the data
structures and complexity reasoning that show up *inside real backend code*, not just on a whiteboard.
(See the separate, dedicated pattern-based DSA roadmap for full interview-prep depth.)

## Core concepts

### Big-O, applied to real backend decisions
Complexity analysis isn't just an interview exercise — it's the actual reasoning behind real choices
you've made: choosing a hash-based lookup (`O(1)` average) for a Redis presence check instead of
scanning a list (`O(n)`); adding a database index specifically because a query pattern justified paying
its write-cost for a faster read.

### Hash maps — the most-used structure in backend code, by far
Used constantly and often invisibly: a `Map` for tracking WebSocket connections by user ID, an object
used as a lookup table, a database index conceptually functioning like one under the hood. Average
`O(1)` lookup/insert/delete is *why* they're reached for by default over scanning arrays.

### Arrays/Lists vs Linked Lists — a practical, not just theoretical, distinction
Arrays offer `O(1)` index access but `O(n)` insertion/deletion in the middle; linked lists offer
`O(1)` insertion/deletion given a reference to the node, but `O(n)` access by index. In practice,
backend code reaches for arrays/lists (`Array`, `List<T>`) far more often — but understanding *why* a
queue implementation might prefer a linked-list-based structure, or why a message queue's underlying
data structure matters for performance at scale, comes directly from this tradeoff.

### Queues — directly relevant to background jobs (topic 11)
FIFO (first-in-first-out) structure — exactly the underlying model of a job queue: jobs are processed
in the order they were added (or by priority, a variant).

### Trees — where they show up in real backend systems
- **B-trees** — the actual underlying structure behind most database indexes (topic 04) — this is the
  direct, practical link between "I learned trees for DSA" and "this is why my index makes queries
  fast."
- **Tries** — used for autocomplete/prefix-matching features (e.g., a username or channel-name
  autocomplete endpoint).

### Graphs — where they show up in real backend systems
- Modeling relationships (a social graph, a dependency graph for task/course scheduling — literally the
  same shape as topological sort, covered in a pattern-based DSA roadmap, applied to a real
  `Course Schedule`-style feature).
- A distributed system's service dependencies can itself be modeled and reasoned about as a graph.

### Sets — deduplication and membership checks
`O(1)` average membership checking — used constantly for things like "has this user already been
notified," "is this ID in the allowed list," without needing to scan a list on every check.

### Complexity of common operations you already use without necessarily naming them
- Database query with an index: roughly `O(log n)`.
- Database query without an index (full table scan): `O(n)`.
- Redis hash operations (`HINCRBY`, `HGET`, `HDEL`): `O(1)`.
- Sorting (used internally by many database `ORDER BY` operations): typically `O(n log n)`.

## Common interview questions
- Why is a hash map the default choice for a lookup-heavy operation, and what's its worst-case
  complexity (and when does that worst case actually happen)?
- What data structure underlies a typical database index, and why does that make range queries fast?
- Explain the complexity tradeoff between an array and a linked list for insertion vs random access.
- Where in a system you've built have you used a queue, a set, or a graph-like structure — even if you
  didn't consciously name it that way at the time?

## Further reading
- The dedicated pattern-based DSA roadmap (separate document) for full interview-level depth.
- "Designing Data-Intensive Applications" (again) — particularly strong on how B-trees and LSM-trees
  underpin real database engines.
