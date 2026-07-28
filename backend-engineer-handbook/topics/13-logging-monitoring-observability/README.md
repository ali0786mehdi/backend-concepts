# Logging, Monitoring & Observability

## Why it matters
"It works on my machine, and I have no idea what happened in production" is the failure mode this
whole topic exists to prevent. A system you can't observe is a system you can only guess about when
something goes wrong.

## Core concepts

### Structured logging
Logging as structured data (JSON) rather than free-text strings — `{ "level": "error", "userId":
"123", "event": "login_failed", "reason": "invalid_password" }` instead of
`"Login failed for user 123: invalid password"`. Structured logs can be filtered, searched, and
aggregated by field later; free-text logs mostly can't, once volume grows past what a human can
manually read.

### Log levels
A standard hierarchy — `debug` (verbose, dev-only detail), `info` (normal operational events),
`warn` (something unexpected but not broken), `error` (something failed). Setting an appropriate level
per environment (verbose in development, `info`+ in production) keeps log volume manageable.

### The three pillars of observability
- **Logs** — discrete events, with detail about what happened at a specific point in time.
- **Metrics** — numbers tracked over time (request rate, error rate, response latency, queue depth) —
  good for spotting trends and setting alerts, less useful for understanding *why* something happened.
- **Traces** — following one request's full path through a system, including every service/database
  call it touched and how long each took — essential once a system has multiple services involved in
  handling a single request.

### Why `console.log` everywhere doesn't scale
It's unstructured, hard to filter at volume, has no log-level distinction, and isn't automatically
aggregated anywhere durable — fine for a solo student project, a real liability once multiple server
instances are running and you need to find one specific failure among millions of log lines.

### Alerting
Setting thresholds on metrics (error rate above X%, latency above Y ms) that trigger a notification —
the point being to find out about a problem before a user reports it, not after.

### Health checks (you've already built this)
An endpoint (`/api/health`) that reports whether a service and its dependencies (database, cache) are
actually reachable and functioning — used by load balancers/orchestration systems to decide whether to
route traffic to an instance, and by monitoring systems to detect an outage.

## Common interview questions
- Why is structured logging preferable to plain `console.log` statements at scale?
- What are the three pillars of observability, and what does each one tell you that the others don't?
- What's the purpose of a health check endpoint, beyond "so I know it's running"?
- How would you debug a production issue you can't reproduce locally?

## Further reading
- "Observability Engineering" (O'Reilly) — a strong, modern treatment of this whole topic.
- Datadog / Grafana documentation — even without using either tool yet, their concept guides are
  approachable introductions to metrics/tracing in practice.
