# Message Queues & Background Jobs

## Why it matters
Not all work belongs inside the request/response cycle. Knowing this pattern is what separates an API
that makes users wait for things they don't need to wait for, from one that responds instantly and
handles slow work correctly in the background.

## Core concepts

### Why background jobs exist
Some operations are slow (sending an email, processing an image, generating a report) or shouldn't
block a user-facing response at all (a nightly cleanup job has no "user" waiting on it). Doing this
work inline in a request handler makes the user wait unnecessarily, and a crash mid-task has no
built-in retry mechanism.

### The producer/queue/worker pattern
1. A **producer** pushes a "job" (a description of work to do, plus any data it needs) onto a queue.
2. The **queue** holds jobs until a worker is ready to process one.
3. One or more **workers** pull jobs off the queue and process them — independently of the original
   request, often in a separate process entirely.

### Why this is a form of horizontal scaling
Workers can run on separate processes, or even separate machines, from the API server itself. Job
processing capacity scales independently of request-handling capacity — you can add more workers
without touching your API servers at all.

### Retries and failure handling
A queue-based system can automatically retry a failed job (with backoff — waiting progressively longer
between attempts) instead of the work silently failing once. Jobs that repeatedly fail typically go to
a "dead letter queue" for manual inspection rather than retrying forever.

### BullMQ (Redis-backed — directly relevant if you're using Node.js + Redis already)
Jobs and their state live in Redis. A producer adds a job to a named queue; a worker (in the same
process or a completely separate one) processes jobs from that queue. Supports delayed jobs, repeating
jobs (cron-like scheduling), priorities, and automatic retries with configurable backoff.

### Common real-world uses
- Sending emails/notifications after a signup, without making the signup request wait on an SMTP call.
- Processing uploaded images/videos (resizing, transcoding).
- Scheduled/cron-style jobs — nightly cleanup, periodic digest emails, expiring stale data.
- Any operation whose failure shouldn't fail the original user-facing request.

### At-least-once vs exactly-once delivery (know the distinction)
Most queue systems guarantee **at-least-once** delivery — a job might be processed more than once
under certain failure/retry scenarios. This means job processing logic should ideally be
**idempotent** (safe to run twice with the same result) rather than assuming exactly-once execution.

## Common interview questions
- Why would you move work out of the request/response cycle into a background job?
- What's the producer/queue/worker pattern, in your own words?
- How does a queue-based system handle a failed job?
- What does it mean for job processing to be idempotent, and why does that matter?

## Further reading
- BullMQ official documentation — practical, example-driven.
- "Enterprise Integration Patterns" (Hohpe & Woolf) — the deeper, more formal reference on messaging
  patterns generally, useful once you want to go beyond the basics.
