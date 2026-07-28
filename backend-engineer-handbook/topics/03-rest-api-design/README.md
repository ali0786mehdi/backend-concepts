# REST API Design

## Why it matters
Most entry-level backend work is building REST APIs. Knowing the conventions well is what separates an
API that "works" from one another engineer can pick up and use correctly without asking you questions.

## Core concepts

### Resources, not actions, in URLs
`/channels/:id/messages` is correct REST — it names a resource. `/getChannelMessages` is not — it
names an action, which is what the HTTP method is already for. Nouns in the URL, verbs in the method.

### Idempotency
An idempotent operation produces the same result no matter how many times it's repeated.
- `GET`, `PUT`, `DELETE` — idempotent.
- `POST` — typically not (two identical POSTs usually create two separate resources).
This matters directly for retry logic: a client can safely retry a failed `PUT` without side-effect
risk, but blindly retrying a failed `POST` might double-create something.

### Pagination
Two common strategies:
- **Offset-based** (`?page=2&limit=20`) — simple to implement, but can skip or duplicate items if data
  changes between page requests (an insert before your query shifts every subsequent page by one).
- **Cursor-based** (`?after=<last_seen_id>`) — pass the last-seen item's identifier instead of a page
  number. More consistent under concurrent writes; standard practice once you're operating at real
  scale.

### Versioning
`/api/v1/...` lets you change a response shape or behavior without breaking every existing client
overnight. When you need to make a breaking change, you introduce `/api/v2/...` and give clients time
to migrate rather than breaking them without warning.

### Filtering, sorting, searching
Convention: query parameters for optional refinement — `?status=active&sort=-createdAt&search=foo`.
Keep the base resource URL clean; refinements are query params, not new endpoints.

### Status codes as part of API design (see topic 02 for the full list)
A well-designed API uses status codes meaningfully — a validation failure is `400`, not `500`; a
missing resource is `404`, not a `200` with an empty body and an error message buried in the JSON.

### Request/response body conventions
- Use consistent envelope shapes across the API (e.g., always `{ success, data, error }` or similar) —
  arbitrary per-endpoint response shapes make an API painful to consume.
- Don't leak internal details in error responses (stack traces, database error messages) — return a
  clean, safe error message and log the details server-side instead.

### HATEOAS (know the term, rarely required at entry level)
The idea that API responses include links to related actions/resources, so a client can navigate the
API without hardcoding URL structure. Almost no real-world API fully implements this, but the term
comes up in "what do you know about REST maturity" style interview questions.

## Common interview questions
- What makes an API "RESTful"? What's a common REST design mistake?
- Explain the difference between offset-based and cursor-based pagination, and when you'd choose each.
- Why version an API instead of just changing the existing endpoints?
- How would you design the endpoints for a resource with nested sub-resources (e.g., a blog's posts
  and each post's comments)?

## Further reading
- "REST API Design Rulebook" (O'Reilly) — short and practical.
- Stripe's API documentation — widely regarded as a best-practice reference implementation.
