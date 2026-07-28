# HTTP Protocol

## Why it matters
Every REST API, every browser page load, every fetch call runs on HTTP. Knowing it well — not just
"Express handles this for me" — is what separates writing routes from actually understanding the
protocol they run on.

## Core concepts

### Request/response structure
A request has: a method, a path, headers, and (optionally) a body. A response has: a status code,
headers, and (optionally) a body. Nothing more mysterious than that.

### Methods and their real meaning
- `GET` — read, no side effects. Safe to cache, retry, and prefetch. Should never mutate state.
- `POST` — create, or a general "do something" action that doesn't fit the other verbs.
- `PUT` — replace an entire resource. Idempotent (doing it twice has the same effect as once).
- `PATCH` — partial update to a resource.
- `DELETE` — remove a resource. Idempotent.

### Status code families
- `1xx` — informational (rare to touch directly).
- `2xx` — success (`200` OK, `201` Created, `204` No Content).
- `3xx` — redirect (`301` permanent, `302` temporary).
- `4xx` — client error: you (the caller) did something wrong.
  - `400` Bad Request — malformed input.
  - `401` Unauthorized — actually means *unauthenticated*: "I don't know who you are."
  - `403` Forbidden — "I know who you are, and you're not allowed." (The 401 vs 403 distinction is a
    very common interview trip-up.)
  - `404` Not Found.
  - `409` Conflict — e.g., trying to create a resource that already exists (a duplicate email).
  - `429` Too Many Requests — rate limited.
- `5xx` — server error: we (the server) did something wrong (`500` generic, `503` service unavailable).

### Headers worth knowing cold
- `Content-Type` — tells the receiver how to parse the body (`application/json`, `multipart/form-data`
  for file uploads).
- `Authorization` — carries credentials, typically `Bearer <token>` for JWT-based auth.
- `Cache-Control` — governs caching behavior (`no-store`, `max-age=3600`, etc.).
- `Set-Cookie` / `Cookie` — how cookies are set by the server and sent back by the client.

### Statelessness
Each HTTP request is independent — the server retains no memory of previous requests by default. This
single fact is *why* sessions, cookies, and tokens exist at all: something has to carry identity across
otherwise-disconnected requests. It's also why REST APIs are described as "stateless" — the server
shouldn't rely on in-memory state tied to a specific request sequence.

### Keep-Alive and connection reuse
By default, modern HTTP (1.1+) reuses a TCP connection across multiple requests instead of opening a
new one each time — avoiding the handshake cost (topic 01) on every single request.

### HTTP/1.1 vs HTTP/2 (know it exists)
HTTP/2 introduced multiplexing (multiple requests over one connection simultaneously, instead of
head-of-line blocking) and header compression. You don't need deep protocol knowledge, but recognize
the term if it comes up.

## Common interview questions
- What's the difference between `401` and `403`? (Very commonly asked.)
- Why should `GET` requests never have side effects?
- What makes a method "idempotent," and which HTTP methods are idempotent?
- Explain HTTP statelessness and why it matters for API design.

## Further reading
- MDN HTTP documentation (the single best free reference for this topic).
