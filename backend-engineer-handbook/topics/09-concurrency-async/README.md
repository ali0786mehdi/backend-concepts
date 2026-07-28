# Concurrency & Async

## Why it matters
Backend systems handle many requests "at once." Understanding *how* — especially in a Node.js context
— is the difference between writing code that scales and code that silently stalls under load.

## Core concepts

### Node.js is single-threaded (mostly) and non-blocking
Node runs your JavaScript on a single thread, but I/O operations (database queries, file reads, network
calls) are handed off to the underlying system (via `libuv`'s thread pool or OS-level async APIs) and
don't block that thread while waiting. This is *why* `async/await` matters — not just as syntax, but as
the mechanism that lets Node do other work while a slow database query is in flight, instead of
freezing every other request until it completes.

### The event loop
The mechanism that picks up completed operations (I/O results, timers, etc.) and resumes the JavaScript
waiting on them. Roughly: the loop cycles through phases (timers, pending callbacks, I/O polling, etc.),
executing callbacks that are ready, then checking again. You don't need to recite every phase from
memory — the practical understanding that matters: "Node doesn't wait idly; it processes whatever's
ready and comes back to your code when its awaited operation completes."

### Blocking the event loop — the real-world failure mode
A CPU-heavy synchronous operation (a large synchronous loop, `JSON.parse` on a huge payload, synchronous
crypto operations) *does* block the single thread, stalling every other request being handled by that
process — even ones with no relation to the heavy operation. This is the practical cost of
misunderstanding the model: async I/O doesn't block, but synchronous CPU-bound work still does.

### Callbacks → Promises → async/await
Three eras of the same underlying mechanism:
- **Callbacks** — a function passed in to be called on completion; prone to "callback hell" with nested
  async operations.
- **Promises** — represent a value that will exist in the future (`.then()`/`.catch()`); composable,
  avoids deep nesting.
- **async/await** — syntax sugar over promises, letting asynchronous code read like synchronous code
  while still being non-blocking underneath.

### Race conditions
When the correctness of a result depends on the unpredictable timing/ordering of concurrent operations.
Example: two requests both read a counter's current value, both increment it locally, both write back
— one increment is silently lost because neither saw the other's update. Relevant directly to something
like Redis presence counting — this is exactly why atomic operations (`HINCRBY`, not a
read-then-write pair) matter under concurrency.

### Atomic operations
An operation that completes as a single, indivisible step from the perspective of other concurrent
operations — no other operation can interleave in the middle of it. Redis's `INCR`/`HINCRBY` are atomic;
"read the value, add one, write it back" as three separate steps in your own code is not.

### Threads vs processes (the general CS concept, beyond Node specifically)
- A **process** has its own memory space; processes don't share memory directly.
- A **thread** exists within a process and shares that process's memory with other threads in it.
Node.js applications are typically one process, mostly one thread for JS execution (worker threads
exist for genuinely CPU-bound work, but are the exception, not the default pattern).

### Horizontal scaling as a response to single-thread limits
Since one Node process is largely single-threaded for JS execution, scaling *beyond* one CPU core's
capacity means running multiple processes/instances — which is exactly why statelessness (topic 10)
and shared external state (Redis) become necessary once you scale past one instance.

## Common interview questions
- Explain how Node.js handles concurrency despite being single-threaded.
- What does it mean to "block the event loop," and what's a real example that would cause it?
- What's a race condition? Give an example relevant to a system you've built.
- Why are atomic operations important under concurrency?
- What's the difference between a process and a thread?

## Further reading
- "The Node.js Event Loop, Timers, and process.nextTick()" — official Node.js documentation guide.
- Node.js official docs: "Don't Block the Event Loop."
