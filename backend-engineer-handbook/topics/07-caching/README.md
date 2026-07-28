# Caching

## Why it matters
Caching is often the single highest-leverage performance improvement available — avoiding repeated
expensive work (a DB query, an API call, a computation) by storing the result somewhere faster to read.

## Core concepts

### Why cache
Databases, external APIs, and heavy computations are slow relative to reading from memory. Caching
trades a small amount of staleness risk for a large latency improvement, when the underlying data
doesn't change on every single read.

### Cache-aside (the most common pattern in practice)
1. Check the cache first.
2. On a cache miss, read from the source of truth (the database).
3. Write the result into the cache before returning it.
4. Next read for the same key hits the cache directly.

### Write-through
The cache is updated at the same time as the database, on every write — keeps the cache always fresh,
at the cost of extra latency on writes.

### Cache invalidation — "one of the two hard problems in computer science"
The core question: when underlying data changes, how does the cache find out?
- **TTL (time-to-live)** — simplest approach: just expire cached entries after N seconds. Can serve
  briefly stale data, but requires no coordination logic.
- **Explicit invalidation** — actively delete/update the cache entry when the underlying data changes.
  More accurate, more code to maintain, more ways to get it wrong (a missed invalidation path leaves
  stale data indefinitely).

### What Redis is good for, beyond "a cache"
- **Response/query caching** — the classic use case.
- **Session storage** — fast, shared across multiple server instances.
- **Rate limiting counters** — atomic increment operations (`INCR`) with a TTL.
- **Pub/Sub** — real-time message broadcasting across processes (this is what makes horizontal scaling
  of a WebSocket server actually work — one instance publishes, every instance's subscribed clients
  receive it).
- **Leaderboards / ranked data** — sorted sets (`ZADD`, `ZRANGE`) give O(log n) ranked inserts and reads.
- **Distributed locks** — coordinating access to a shared resource across multiple processes.

### Cache stampede / thundering herd (know the term)
When a popular cached item expires, many simultaneous requests can all miss the cache at once and hit
the database simultaneously, spiking load right when the cache was supposed to be protecting it.
Mitigations: staggered expiry, locking so only one request repopulates the cache while others wait.

### What NOT to cache
Highly personalized or rapidly-changing data isn't always a good caching candidate — caching adds
complexity and a staleness risk, so it should be applied where the read/write ratio and cost actually
justify it, not by default everywhere.

## Common interview questions
- Explain cache-aside vs write-through, with a scenario where you'd pick each.
- What's cache invalidation, and why is it considered hard?
- Beyond caching, what else is Redis commonly used for?
- What's a cache stampede, and how would you prevent one?

## Further reading
- Redis official documentation — the "Redis University" free courses are a strong, structured option.
- "Caching at Scale with Redis" (Redis Labs blog series).
