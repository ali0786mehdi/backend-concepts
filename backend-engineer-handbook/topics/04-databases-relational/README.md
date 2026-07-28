# Relational Databases (SQL)

## Why it matters
Relational databases are the default choice for structured, relationship-heavy data (users, orders,
memberships) and are the most commonly tested database topic in interviews, regardless of what you
used in your own projects.

## Core concepts

### ACID
The four guarantees a transaction should provide:
- **Atomicity** — a transaction either fully completes or fully rolls back; no half-finished state.
  (Example: creating a channel and its owner-membership record together — if the membership insert
  fails, the channel creation should roll back too, rather than leaving an orphaned channel.)
- **Consistency** — a transaction moves the database from one valid state to another; constraints and
  foreign keys are never left violated.
- **Isolation** — concurrent transactions don't see each other's uncommitted changes. Isolation
  *levels* (Read Uncommitted, Read Committed, Repeatable Read, Serializable) trade off strictness
  against performance — know the names exist even if you don't need to pick between them daily.
- **Durability** — once a transaction commits, the data survives a crash (written to disk, not just
  held in memory).

### Normalization
Structuring tables to minimize redundant data. A normalized schema stores a piece of information in
exactly one place — e.g., channel membership as its own table (`user_id`, `channel_id`, `role`) rather
than a list of user IDs crammed into a column on the `channels` table. Know the *practical* skill
(you can design a normalized schema) — the formal 1NF/2NF/3NF definitions are less important to recite
from memory than being able to demonstrate the skill.

### When to deliberately denormalize
Sometimes duplicating data is the right call for read performance (e.g., storing a `username` directly
on a `messages` row to avoid a join on every read, accepting the cost of updating it if the username
changes). Know this is a deliberate tradeoff, not a mistake — but be ready to justify it if asked.

### Indexes
A data structure (commonly a B-tree) that lets the database find rows without scanning the entire
table. A `UNIQUE` constraint typically creates an index implicitly. Indexes speed up reads but slow
down writes (every insert/update has to also update the index) and use additional storage — so you
don't index every column, only ones you actually query/filter/sort by frequently.

### Joins
- `INNER JOIN` — only rows with a match in both tables.
- `LEFT JOIN` — all rows from the left table, matched or not (unmatched columns from the right table
  come back `NULL`).
- `RIGHT JOIN` / `FULL OUTER JOIN` — less common in practice, but know they exist.

### Transactions in practice
```sql
BEGIN;
UPDATE accounts SET balance = balance - 100 WHERE id = 1;
UPDATE accounts SET balance = balance + 100 WHERE id = 2;
COMMIT;
```
If anything fails between `BEGIN` and `COMMIT`, a `ROLLBACK` undoes everything since `BEGIN` — this is
atomicity in practice, and it's exactly what an ORM's `$transaction()` helper wraps for you.

### N+1 query problem
A common performance bug: fetching a list of N items, then running a separate query *per item* to get
related data (N+1 total queries) instead of one query with a join, or a single batched query. ORMs make
this easy to accidentally introduce — worth knowing the term and the fix (eager loading / `include`).

### Primary keys and foreign keys
A primary key uniquely identifies a row. A foreign key references another table's primary key,
enforcing referential integrity — the database itself rejects an insert that would reference a
non-existent row, rather than relying on application code to catch it.

## Common interview questions
- Explain ACID, with an example of what breaks if one property is violated.
- What's the difference between `INNER JOIN` and `LEFT JOIN`?
- When would you denormalize a schema on purpose?
- What is the N+1 query problem, and how do you avoid it?
- How do indexes work, and what's the tradeoff of adding one?

## Further reading
- "Use The Index, Luke" (free online) — the best deep-dive on indexing specifically.
- PostgreSQL's official documentation — dense, but authoritative.
