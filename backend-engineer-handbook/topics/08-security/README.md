# Security Fundamentals

## Why it matters
This is one of the most commonly tested topics in backend interviews, and one of the easiest to have a
real gap in even after building genuinely secure authentication — general web vulnerability classes are
a distinct topic from "I implemented JWT correctly."

## Core concepts

### SQL Injection
Malicious input manipulates a raw SQL query — classic example: a login field containing
`' OR '1'='1`, which, concatenated naively into a query string, can bypass authentication entirely.
**Prevention:** parameterized queries / prepared statements, which any modern ORM (Prisma, etc.) does
automatically. Know *why* string-concatenating raw SQL is dangerous even if you personally always use
an ORM — interviewers ask this regardless.

### XSS (Cross-Site Scripting)
Injecting malicious script into a page that other users then view — e.g., a chat message containing
`<script>...</script>` that gets rendered without escaping, executing in every viewer's browser.
**Prevention:** escape/sanitize user-generated content before rendering it as HTML; rely on frameworks
(React escapes by default) that don't inject raw HTML unless explicitly told to
(`dangerouslySetInnerHTML` in React is a deliberate, named exception for exactly this reason).

### CSRF (Cross-Site Request Forgery)
Tricking a logged-in user's browser into making an unwanted request to a site they're authenticated
with, since cookies are attached automatically by the browser. Relevant directly to cookie-based auth
(session cookies or a refresh token stored as a cookie).
**Prevention:** the `SameSite` cookie attribute (`Strict` or `Lax`) is the modern baseline defense;
CSRF tokens (a random value the client must echo back on state-changing requests) are the traditional
additional layer.

### Rate limiting
Limiting how many requests a client can make in a time window, to prevent brute-force login attempts
and general abuse. Common implementation: a Redis counter per client (by IP or user ID), incremented
per request with a TTL, rejecting requests once a threshold is exceeded within the window.

### Input validation
Never trust client input, even if the frontend also validates it — frontend validation is a UX
convenience, not a security boundary, since it's trivial to bypass by calling the API directly.
Server-side validation (e.g., with Zod) is the actual security boundary.

### Secrets management
- Never commit `.env` files or hardcode credentials in source.
- Never log tokens, passwords, or API keys — even accidentally, in an error message that includes a
  full request object.
- Rotate secrets if they leak, rather than assuming a leaked secret is a one-time, contained event.
- At scale, dedicated secret managers (AWS Secrets Manager, HashiCorp Vault) replace plain `.env` files
  — know these exist even if you haven't needed them yet.

### HTTPS / TLS (see topic 01 for depth)
Encrypts data in transit. Doesn't protect data at rest — that's a separate concern (hashing passwords,
encrypting sensitive fields in the database if required).

### Least privilege
A system, user, or service should only have the minimum access it actually needs. Applies at every
layer: a database user for your app shouldn't have superuser privileges; an API token issued to a
third-party integration shouldn't have write access if it only needs to read.

### Dependency vulnerabilities
Third-party packages can carry known vulnerabilities. `npm audit` (or equivalent) and keeping
dependencies reasonably up to date is a basic, ongoing security practice, not a one-time task.

## Common interview questions
- How would you prevent SQL injection, and why does an ORM alone not fully guarantee protection?
- Explain XSS with a concrete example, and how you'd prevent it.
- What is CSRF, and why does `SameSite` help?
- Why validate input on the server even if the frontend already validates it?
- How would you implement rate limiting for a login endpoint?

## Further reading
- OWASP Top 10 — the industry-standard list of the most critical web application security risks,
  updated periodically. Read this in full at least once.
- OWASP Cheat Sheet Series — practical, per-topic prevention guides.
