# Backend Fundamentals — What Every Entry-Level Backend Engineer Should Know

## How to read this document

Each section is marked with where you stand:
- ✅ **You've built this** — you have hands-on proof via AuthForge/Nexora. Read for the *vocabulary* and
  *why*, not the mechanics — interviewers test whether you can explain the reasoning, not just whether
  the code works.
- ⚠️ **Adjacent, not explicit** — you've touched the area but haven't studied the concept directly.
- ❌ **Real gap** — genuinely new material. Prioritize these.

---

## 1. The Client-Server Model & Networking Basics ⚠️

This is the layer *underneath* everything you've built — you've never had to think about it because
Express/Node handle it, but interviewers ask about it precisely because it's invisible when things work.

- **Client-server model:** a client (browser, mobile app, another server) sends a request; a server
  processes it and sends a response. Stateless by default — the server doesn't remember previous
  requests unless you explicitly build that in (this is *why* JWTs exist — see Section 6).
- **IP address & ports:** an IP address identifies a machine on a network; a port identifies *which
  process* on that machine (your Express server listening on `PORT=5000` is exactly this).
- **DNS:** translates a domain name (`nexora.dev`) into an IP address. When someone visits your API's
  domain, DNS resolution happens before any HTTP request is even sent.
- **TCP vs UDP:** TCP guarantees delivery and order (what HTTP and WebSockets both run on) at the cost
  of more overhead; UDP is fire-and-forget, faster, used where losing a packet is fine (video calls,
  some gaming). You don't need deep protocol knowledge, but you should be able to say this in an
  interview without hesitating.
- **HTTPS:** HTTP wrapped in TLS encryption. The handshake negotiates encryption keys before any actual
  data is sent. Know that HTTPS protects data *in transit*, not data at rest in your database — that's
  a separate concern (hashing, encryption at rest).

---

## 2. HTTP In Depth ✅ (you use it daily) / ⚠️ (the theory)

You've written Express routes constantly, but be ready to explain these explicitly:

- **Methods and their meaning:** `GET` (read, no side effects, safe to cache/retry), `POST` (create),
  `PUT` (replace an entire resource), `PATCH` (partial update), `DELETE`. Interviewers care whether you
  know *why* `GET` should never mutate state — it's assumed safe to retry, prefetch, and cache.
- **Status code families:** `2xx` success, `3xx` redirect, `4xx` client error (you did something wrong
  — bad input, no auth), `5xx` server error (we did something wrong). Know the specific common ones:
  `400` bad request, `401` unauthenticated, `403` unauthorized/forbidden (the difference matters — 401
  means "who are you," 403 means "I know who you are, you're not allowed"), `404`, `429` rate limited,
  `500` internal server error.
- **Headers:** `Content-Type` tells the receiver how to parse the body; `Authorization` carries
  credentials (you've done this with `Bearer <token>`); `Cache-Control` governs caching behavior.
- **Statelessness:** each HTTP request is independent — the server holds no memory of prior requests by
  default. This single fact is *why* sessions/cookies/tokens exist at all: something has to carry
  identity across otherwise-disconnected requests.

---

## 3. REST API Design ✅

You've designed REST APIs for both AuthForge and Nexora. What to be able to *articulate*, beyond just
doing it:

- **Resources, not actions, in URLs.** `/channels/:id/messages` (what you built) is correct REST; a URL
  like `/getChannelMessages` is not — the HTTP verb should express the action, the URL should express
  the resource.
- **Idempotency.** `PUT`, `DELETE`, and `GET` should be idempotent (doing it twice = same result as
  once). `POST` typically isn't (two identical POSTs usually create two resources). This matters for
  retry logic — a client can safely retry a failed `PUT` without fear of side effects, but retrying a
  failed `POST` might double-create something.
- **Pagination.** You implemented this in Nexora's message history endpoint (`page`/`limit`). Know the
  two common strategies: **offset-based** (what you built — simple, but can skip/duplicate items if data
  changes between pages) vs **cursor-based** (pass the last-seen item's ID instead of a page number —
  more consistent under concurrent writes, standard at larger scale).
- **Versioning.** You already do this (`/api/v1/...`). Know *why*: it lets you change a response shape
  without breaking every existing client overnight.

---

## 4. Relational Databases (SQL) ✅ mechanics / ❌ theory vocabulary

You've used PostgreSQL + Prisma extensively, but the underlying theory is a common interview gap even
for people who've used SQL daily.

- **ACID** — the four guarantees a transaction should have:
  - **Atomicity:** a transaction either fully completes or fully rolls back — no half-finished state
    (this is exactly why you used `prisma.$transaction()` when creating a channel + its owner
    membership together in Nexora — if the membership insert failed, you don't want an orphaned channel).
  - **Consistency:** a transaction moves the database from one valid state to another (constraints,
    foreign keys, etc. are never violated).
  - **Isolation:** concurrent transactions don't see each other's uncommitted changes.
  - **Durability:** once committed, data survives a crash.
- **Normalization.** Structuring tables to avoid redundant data — your `User` / `Channel` /
  `ChannelMember` schema *is* a normalized design (membership is its own table rather than a list of
  user IDs crammed into a `Channel` column). Know the term "normal form" even if you can't recite all
  of 1NF/2NF/3NF from memory — the *practical* skill (which you've demonstrated) matters more than the
  formal definitions.
- **Indexes.** A B-tree (typically) structure that lets the database find rows without scanning the
  whole table. You added indexes implicitly via `@unique` constraints in Prisma — know that indexes
  speed up reads but slow down writes (every insert has to update the index too), which is why you
  don't index everything.
- **Joins.** Prisma's `include` is doing a join under the hood. Know the basic types conceptually:
  `INNER JOIN` (only matching rows), `LEFT JOIN` (all rows from the left table, matched or not).

---

## 5. NoSQL / Document Databases ✅ mechanics / ⚠️ the "when to use which" framing

You made a genuinely good architectural call in Nexora (Postgres for relational data, MongoDB for
messages) — be ready to explain *why* that's the right split, not just that it works:

- **Document model:** each record is a self-contained JSON-like document, not a row constrained to a
  fixed schema. Good fit when records don't need to reference each other relationally and the shape can
  vary or evolve (a chat message with optional reactions/threads, exactly your use case).
- **When relational wins:** data with strict relationships that need to stay consistent (a user's
  membership across channels, financial records) — this is why *your* users/channels/memberships stayed
  in Postgres, and it's the correct call.
- **CAP theorem (know the name, rough shape):** in a distributed system, you can't simultaneously
  guarantee Consistency, Availability, and Partition tolerance — you pick two. You don't need to design
  around this at entry level, but recognizing the term if it comes up is expected.

---

## 6. Authentication & Authorization ✅ — you've built this deeply, but polish the framing

- **Authentication vs authorization**, precisely: authentication is "who are you" (login), authorization
  is "what are you allowed to do" (RBAC). You've implemented both — say them correctly and separately
  in an interview, conflating them is a common tell of shallow understanding.
- **Sessions vs tokens:** sessions store state server-side (a session ID in a cookie, looked up in a
  store/DB on every request); tokens (JWT) are self-contained and stateless — the server can verify a
  JWT's signature without a database lookup. You chose tokens for AuthForge/Nexora — know the tradeoff:
  tokens don't require server-side lookups (faster, easier to scale horizontally) but are harder to
  revoke instantly (which is exactly why you built the refresh-token-hash-in-DB pattern — it's a
  deliberate hybrid: stateless access tokens, revocable refresh tokens).
- **Password hashing:** you used bcrypt — know *why* it's used over something like SHA-256: bcrypt is
  deliberately slow and includes a salt automatically, making brute-force and rainbow-table attacks
  expensive; a fast general-purpose hash like SHA-256 is the wrong tool for passwords specifically.
- **OAuth (you haven't implemented this — real gap):** the "Sign in with Google" flow. At a basic level:
  your app never sees the user's Google password — Google issues your app a token after the user
  authorizes it, scoped to specific permissions. Worth understanding conceptually even without having
  built it, since it comes up constantly in interviews and real products.

---

## 7. Caching ✅ (via Redis in Nexora) / ⚠️ the general theory

- **Why cache:** avoid repeating expensive work (a DB query, a computation) by storing the result
  somewhere faster to read. You've used Redis for presence counters and pub/sub, which is a different
  use case from *response caching* — know the distinction.
- **Cache invalidation** — famously "one of the two hard problems in computer science." The core
  question: when the underlying data changes, how does the cache find out? Common strategies: **TTL**
  (just expire it after N seconds, simple but can serve stale data briefly), **write-through** (update
  cache and DB together), **cache-aside** (check cache first, on a miss read from DB and populate the
  cache) — cache-aside is the most common pattern in practice.
- **What Redis is actually good at, beyond caching:** rate limiting counters, session storage, pub/sub
  (which you used for Nexora's cross-instance scaling), leaderboards (sorted sets). Knowing Redis is
  more than "a cache" is a good signal in interviews.

---

## 8. Security Fundamentals ❌ — this is your biggest real gap

You've built secure *auth*, but general web security vulnerability classes haven't come up explicitly
in your projects yet. This is commonly tested even in entry-level interviews.

- **SQL injection:** malicious input that manipulates a raw SQL query (e.g., a login field containing
  `' OR '1'='1`). You're protected because Prisma parameterizes queries automatically — but know *why*
  string-concatenating raw SQL is dangerous, since interviewers ask this even of people using an ORM.
- **XSS (Cross-Site Scripting):** injecting malicious script into a page that other users view — e.g., a
  chat message containing `<script>` that isn't escaped before rendering. Directly relevant to Nexora:
  if a frontend ever renders message content without escaping it, that's an XSS hole. Prevention:
  escape/sanitize user content before rendering, and rely on frameworks (React escapes by default) that
  don't inject raw HTML unless explicitly told to.
- **CSRF (Cross-Site Request Forgery):** tricking a logged-in user's browser into making an unwanted
  request to your site (since cookies are sent automatically). Relevant to you directly — your refresh
  token is an httpOnly cookie. Mitigation: `SameSite` cookie attribute (you should confirm this is set;
  ideally `SameSite=Strict` or `Lax`), CSRF tokens for state-changing requests.
- **Secrets management:** never commit `.env` files (you already do this correctly), never log tokens
  or passwords, rotate secrets if they leak. Know that environment variables are the baseline, and
  production systems often go further (secret managers like AWS Secrets Manager / Vault) — you don't
  need the advanced tooling yet, but know it exists.
- **Rate limiting:** you've mentioned this is on your roadmap (Phase 6) — know the concept now:
  limiting how many requests a client can make in a time window, to prevent brute-force and abuse.
  Common implementation: a Redis counter with a TTL, incremented per request, rejected once it exceeds
  a threshold.
- **Input validation:** you already do this with Zod — be ready to explain that validation isn't just
  about good UX (clear error messages), it's a security boundary — never trust client input, always
  validate server-side even if the frontend also validates.

---

## 9. Concurrency & the Event Loop ⚠️ (you rely on it, haven't had to explain it)

Node.js-specific, and directly relevant since it's your primary stack:

- **Single-threaded, non-blocking:** Node runs your JavaScript on one thread, but I/O (database
  queries, file reads, network calls) is handed off to the system and doesn't block that thread. This
  is *why* `async/await` matters — it's not just syntax, it's how Node avoids one slow database query
  freezing every other request.
- **The event loop:** the mechanism that picks up completed I/O operations and resumes the code waiting
  on them. Know the rough phases exist (timers, I/O callbacks, etc.) without needing to recite all of
  them — the important interview-level understanding is "Node doesn't wait around; it processes other
  work while I/O is in flight, then comes back to your callback when it's ready."
- **Where this bit you already, likely without noticing:** if you ever wrote a CPU-heavy synchronous
  loop in an Express handler, it *would* block the event loop and stall every other request — this is
  the practical failure mode of misunderstanding this model.

---

## 10. Scalability Basics ✅ (you did this in Nexora Phase 3) / ⚠️ the vocabulary

- **Vertical vs horizontal scaling:** vertical = a bigger machine (more RAM/CPU); horizontal = more
  machines. You scaled Nexora *horizontally* — multiple server instances behind (implicitly) a load
  balancer, coordinated via Redis. Know why horizontal is generally preferred at scale: there's a hard
  ceiling on how big one machine can get, and horizontal scaling also gives you redundancy (one
  instance dying doesn't take the whole system down).
- **Statelessness as a prerequisite for horizontal scaling:** this is *exactly* why your original
  in-memory presence `Map` broke under multiple instances, and why moving it to Redis fixed it — you
  already learned this the practical way, which is a better foundation than most students have.
- **Load balancers:** distribute incoming requests across multiple server instances. Know the basic
  strategies exist (round-robin, least-connections) without needing deep expertise.
- **Sticky sessions:** a consideration specific to WebSockets — since a client stays connected to one
  specific instance for the life of the connection, some load balancer configurations need to route a
  given client consistently to the same instance. Worth knowing this term given you've built
  Socket.io-based real-time systems.

---

## 11. Background Jobs & Message Queues ❌ — real gap (this is literally your own Nexora Phase 4)

- **Why they exist:** some work shouldn't happen inside the request/response cycle — sending an email,
  processing an image, a nightly cleanup job. Doing it inline makes the user wait for something they
  don't need to wait for, and a crash mid-task has no retry mechanism.
- **The pattern:** a producer pushes a "job" onto a queue; one or more workers pull jobs off the queue
  and process them independently, often with automatic retries on failure.
- **BullMQ (Redis-backed, what your roadmap already names):** jobs and their state live in Redis;
  workers can run in a separate process or even a separate machine from your API server — this is
  itself a form of horizontal scaling, applied to background work instead of request handling.
- This is a good next concept to actually build, not just read about — it slots directly into your
  existing roadmap.

---

## 12. Testing ❌ — real gap, and one interviewers ask about directly

- **Unit tests:** test one function/module in isolation, with dependencies mocked out. Fast, catches
  logic bugs early.
- **Integration tests:** test multiple pieces working together (e.g., an API endpoint hitting a real —
  or test — database). Slower, catches issues unit tests can't (a wrong Prisma query, a middleware
  ordering bug).
- **What to actually learn first:** Jest (or Vitest) for unit tests in a Node/TypeScript project is the
  standard choice and would slot naturally into AuthForge or Nexora — testing something like your JWT
  utility functions or the presence-counter logic would be a strong, genuine addition to either repo.

---

## 13. Logging, Monitoring & Observability ❌ — real gap, lower priority than 8/11/12

- **Structured logging:** logging as structured data (JSON) rather than free-text strings, so logs can
  be filtered/searched/aggregated later. `console.log` everywhere (what most student projects do,
  including likely yours so far) doesn't scale past a few users.
- **The three pillars, by name (don't need depth yet):** logs (discrete events), metrics (numbers over
  time — request rate, error rate, latency), traces (following one request's path through a system).
  Knowing these three terms and roughly what each is for is enough at entry level.

---

## 14. CI/CD & Deployment ⚠️ (you have exposure via Vercel/Railway/Render)

- **Continuous Integration:** automatically running tests/builds on every push, catching breakage before
  it merges — this depends on you actually having tests (Section 12) to run.
- **Continuous Deployment:** automatically deploying after CI passes. Vercel does this for you already
  without you having had to configure much — know that's what's happening under the hood.
- **Environments:** development / staging / production as separate deployments with separate config
  (you've handled this already via `.env` files per environment, e.g., during your Railway → Render
  migration).

---

## Priority order for what to actually study next

Given what's a genuine gap versus what you already know deeply:

1. **Security fundamentals (Section 8)** — highest priority; comes up in nearly every backend interview
   and you currently have zero explicit coverage despite having built secure auth.
2. **Testing (Section 12)** — second priority, and doubles as a way to strengthen AuthForge/Nexora's
   portfolio value at the same time.
3. **Background jobs (Section 11)** — you already have this on your own roadmap as Nexora Phase 4; no
   new decision needed, just execute it.
4. **Networking basics (Section 1) and the event loop (Section 9)** — lower priority to *study*
   specifically, since you can explain both adequately from your existing project experience if asked
   the right way — but worth a quick review pass so the vocabulary is fluent, not just intuited.
