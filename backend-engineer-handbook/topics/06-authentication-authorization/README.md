# Authentication & Authorization

## Why it matters
Nearly every real backend system needs to answer two questions: "who are you" and "what are you allowed
to do." Getting this wrong is one of the most common sources of real-world security incidents.

## Core concepts

### Authentication vs authorization — say these precisely
- **Authentication** — proving who you are (login).
- **Authorization** — determining what you're allowed to do once you're known (permissions/roles).
Conflating these two terms in an interview is a common tell of shallow understanding — keep them
separate even when describing a single flow.

### Sessions vs tokens
- **Session-based**: server generates a session ID on login, stores session data server-side (in
  memory, a database, or Redis), and gives the client just the ID (typically via a cookie). Every
  request requires a server-side lookup to resolve the session.
- **Token-based (JWT)**: the server issues a signed token containing the user's identity/claims
  directly. The server can verify the token's signature without any database lookup — the token *is*
  the proof, not a reference to server-side state.

### JWT structure
A JWT has three parts, separated by dots: `header.payload.signature`. The header and payload are
base64-encoded JSON (readable, **not encrypted** — never put secrets in a JWT payload). The signature
is what makes it trustworthy: it's generated using a secret key, and any tampering with the header or
payload invalidates the signature on verification.

### Access tokens vs refresh tokens
A common, deliberate pattern: short-lived access tokens (minutes) limit the damage window if one leaks,
paired with a longer-lived refresh token (days) used only to obtain new access tokens. The refresh
token is more sensitive (longer-lived) so it's typically stored more carefully — e.g., as an httpOnly
cookie, with its hash stored server-side so it can be revoked (unlike a pure stateless JWT, which can't
be individually invalidated before its natural expiry).

### Password hashing
Passwords must never be stored in plain text. Use a **slow, purpose-built** hashing algorithm (bcrypt,
scrypt, or Argon2) — not a fast general-purpose hash like SHA-256, which is designed for speed and is
therefore *bad* for passwords (fast hashing makes brute-forcing cheap). bcrypt automatically handles
salting (adding random data per password before hashing) so identical passwords don't produce
identical hashes, which defeats rainbow-table attacks.

### RBAC (Role-Based Access Control)
Users are assigned roles (e.g., `OWNER`, `MEMBER`, `ADMIN`), and permissions are checked against the
role rather than the individual user. Simpler to reason about and maintain than per-user permission
lists as a system grows.

### OAuth (the "Sign in with Google" flow)
Your app never sees the user's Google password. Instead: the user is redirected to Google, authorizes
your app for specific scopes (e.g., "read your email address"), and Google redirects back with an
authorization code, which your server exchanges for an access token. The core idea: delegated access
without ever handling the user's actual credentials for the third-party service.

### CSRF and cookies (see topic 08 for full detail)
If you store a refresh token as a cookie, it's sent automatically by the browser on every request to
that domain — which is convenient but requires explicit CSRF protection (`SameSite` cookie attribute at
minimum) since a malicious site could otherwise trigger unwanted authenticated requests.

## Common interview questions
- Explain the difference between authentication and authorization, precisely.
- Why use both an access token and a refresh token instead of just one long-lived token?
- Why is bcrypt preferred over SHA-256 for password hashing?
- Walk through what happens, step by step, when a user logs in and then makes an authenticated request.
- What's stored in a JWT, and why shouldn't you put sensitive data directly in the payload?

## Further reading
- jwt.io — the debugger there is genuinely useful for understanding JWT structure hands-on.
- OWASP Authentication Cheat Sheet.
