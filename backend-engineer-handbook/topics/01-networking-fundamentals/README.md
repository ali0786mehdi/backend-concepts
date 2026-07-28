# Networking Fundamentals

## Why it matters
Everything a backend engineer builds sits on top of this layer. You rarely touch it directly because
Express/Node handle it for you — which is exactly why it's invisible until an interviewer asks about it
directly, or something breaks in a way that only makes sense with this model in mind.

## Core concepts

### Client-server model
A client (browser, mobile app, another service) sends a request; a server processes it and returns a
response. The connection is not assumed to persist — each HTTP request is independent unless you
explicitly build something (WebSockets, long-polling) on top to keep a connection open.

### IP addresses and ports
An **IP address** identifies a machine on a network. A **port** identifies which process on that
machine should receive the traffic — this is exactly what `PORT=5000` in an Express app configures.
A machine can run many services simultaneously, each bound to a different port.

### DNS (Domain Name System)
Translates a human-readable domain (`api.nexora.dev`) into an IP address. This resolution happens
*before* any HTTP request is sent — DNS lookup, then TCP connection, then the actual HTTP exchange.
DNS also supports records beyond simple name→IP: `CNAME` (alias to another domain), `MX` (mail
routing), `TXT` (arbitrary text, often used for domain verification).

### TCP vs UDP
- **TCP**: connection-oriented, guarantees delivery and ordering, retransmits lost packets. HTTP and
  WebSockets both run on TCP. Higher overhead due to the handshake and delivery guarantees.
- **UDP**: connectionless, no delivery guarantee, lower overhead. Used where losing a packet is
  preferable to the delay of retransmission — video calls, live streaming, some multiplayer games.

### The TCP three-way handshake (know this exists, don't need to implement it)
`SYN` → `SYN-ACK` → `ACK` — this is what happens before any TCP-based connection (including every
HTTP request) can carry data. It's why establishing a *new* connection has latency that a reused
(keep-alive) connection avoids.

### HTTPS / TLS
HTTP wrapped in TLS encryption. The TLS handshake negotiates encryption keys before any HTTP data is
exchanged. HTTPS protects data **in transit** only — it says nothing about how data is protected once
it reaches your database (that's hashing/encryption at rest, a separate concern).

### Load balancers and reverse proxies (preview — full detail in topic 10)
A reverse proxy sits in front of your application server(s), forwarding client requests to one of
possibly many backend instances. Nginx is a common example. This is the piece that makes horizontal
scaling (multiple server instances) actually reachable through one address.

## Common interview questions
- What happens, step by step, from typing a URL into a browser to seeing a page load?
- What's the difference between TCP and UDP, and when would you choose one over the other?
- What does DNS resolution actually do, and where does it happen in the request lifecycle?
- Why does HTTPS matter even for an API with no sensitive data?

## Further reading
- MDN: "How does the Internet work?"
- `Cloudflare Learning Center` — DNS and TCP/IP sections are approachable and free.
