# System Design & Scalability Basics

## Why it matters
Even entry-level interviews increasingly include a lightweight system design component — and the
vocabulary here is what lets you have that conversation fluently instead of reasoning from scratch
under pressure.

## Core concepts

### Vertical vs horizontal scaling
- **Vertical scaling** — a bigger machine (more RAM/CPU). Simple, but has a hard ceiling, and a single
  point of failure (one machine dying takes everything down).
- **Horizontal scaling** — more machines, working together. No hard ceiling in the same way, and
  provides redundancy (one instance dying doesn't take the whole system down) — but requires the
  application to actually support running multiple instances correctly.

### Statelessness as a prerequisite for horizontal scaling
If a server holds state in its own memory (an in-memory session store, an in-memory counter), that
state is invisible to every *other* instance — a request landing on a different instance won't see it.
This is a real, practical failure mode (not a theoretical one): moving state into a shared external
store (Redis, a database) is what makes horizontal scaling actually correct rather than just "the app
runs on multiple machines but behaves inconsistently."

### Load balancers
Sit in front of multiple server instances, distributing incoming requests across them.
- **Round-robin** — cycle through instances in order.
- **Least connections** — send the next request to whichever instance currently has the fewest active
  connections.
- **Sticky sessions** — route a given client consistently to the same instance, needed when a
  connection has to persist with one specific instance (relevant to WebSocket-based systems).

### Caching layers (see topic 07 for depth)
Caching reduces load on your database/backend by serving repeated reads from a faster layer — one of
the most effective and commonly used scalability techniques.

### Database scaling patterns
- **Read replicas** — copies of the database that serve read traffic, while a single primary handles
  writes; helps when reads vastly outnumber writes.
- **Sharding** — splitting data across multiple database instances by some key (e.g., user ID range),
  so no single database instance holds the entire dataset. Adds significant complexity — a last resort,
  not a first move.
- **Connection pooling** — reusing a fixed set of database connections across requests instead of
  opening a new one per request (this is what a Prisma client singleton is doing under the hood).

### CDNs (Content Delivery Networks)
Distribute static content (images, JS bundles, etc.) across geographically distributed servers, so a
user's request is served from a location physically close to them rather than round-tripping to your
origin server every time.

### Message queues as a scalability tool (see topic 11 for full depth)
Decoupling slow or bursty work from the request/response cycle — the request returns immediately, and
a worker processes the actual work asynchronously, independent of request load.

### The "single point of failure" mindset
For any component in a system, ask: "if this one thing goes down, does everything stop working?" A
single database with no replica, a single server instance with no redundancy, a single load balancer
with no failover — these are the questions system design interviews are actually probing for.

## Common interview questions
- What's the difference between vertical and horizontal scaling, and when would you choose each?
- Why does horizontal scaling require statelessness? Give a concrete example of what breaks otherwise.
- What's a read replica, and what problem does it solve?
- How would you design a system to handle a sudden 10x spike in traffic?
- What's a single point of failure, and how would you identify one in a system you've built?

## Further reading
- "Designing Data-Intensive Applications" by Martin Kleppmann.
- "System Design Interview" by Alex Xu — Volume 1 is the standard entry-level-to-mid prep resource.
