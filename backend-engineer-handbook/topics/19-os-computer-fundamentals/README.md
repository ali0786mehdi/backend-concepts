# OS & Computer Fundamentals

## Why it matters
Backend engineering ultimately runs on real machines with real, finite resources. A basic mental model
of what's happening below your application code explains *why* certain things are slow, why certain
limits exist, and shows up in interview questions that probe beyond "can you write an API route."

## Core concepts

### Processes vs threads (expanded from topic 09)
A **process** is an independently running program with its own isolated memory space. A **thread**
exists within a process and shares that process's memory with other threads in the same process.
Creating a new process is expensive (own memory space, own resources); creating a thread is cheaper
(shares the process's existing memory) but requires care around shared-state access (see race
conditions, topic 09).

### Memory: stack vs heap
- **Stack** — fast, automatically managed memory for function calls and local variables; fixed size,
  which is why deep/infinite recursion causes a stack overflow.
- **Heap** — larger, more flexible memory for dynamically allocated data (objects, arrays); managed by
  a garbage collector in JavaScript/Node (you don't manually free memory, but understanding that
  unreferenced objects get *eventually* cleaned up — not instantly — matters for reasoning about memory
  usage and leaks).

### Memory leaks (a real, practical failure mode)
Memory that's no longer needed but never gets garbage collected, because something still holds a
reference to it — e.g., an ever-growing array of event listeners that are added but never removed, or
a cache with no eviction policy that grows unbounded. Over time, this degrades and eventually crashes a
long-running server process — directly relevant to any long-lived Node.js service.

### File descriptors
An OS-level handle representing an open resource — a file, a network socket, a database connection.
Every one of these consumes a limited OS resource; a common real production bug is "too many open
files/connections," caused by not properly closing connections/file handles, or (directly relevant to
you) not using connection pooling and instead opening a new database connection per request until the
OS-level limit is hit.

### CPU-bound vs I/O-bound work
- **CPU-bound** — limited by processing power (a heavy computation, image processing, complex
  calculations). Benefits from more/faster CPU cores, and is where Node's single-threaded model
  actually becomes a real constraint (worth offloading to worker threads or a separate service).
- **I/O-bound** — limited by waiting on external operations (database queries, network calls, disk
  reads). This is where Node's non-blocking I/O model genuinely excels — the thread isn't wasted
  waiting, it services other requests in the meantime.

### The filesystem, briefly
Backend applications routinely read config files, write logs, handle file uploads — knowing that file
operations are I/O (and therefore should generally be async, not synchronous, in a Node context) ties
directly back to the concurrency model in topic 09.

### Environment variables, at the OS level
Key-value pairs available to a running process, set by the OS/shell/container runtime — this is the
actual underlying mechanism behind `.env` files and `process.env` in Node; the `.env` file itself isn't
special to the OS, it's just a convention a tool (`dotenv`) reads and injects into `process.env` at
startup.

## Common interview questions
- What's the difference between a process and a thread, and what's the cost of creating each?
- What's a memory leak, and what's a realistic way one could happen in a long-running Node server?
- What does it mean for work to be "CPU-bound" vs "I/O-bound," and why does that distinction matter for
  choosing Node.js as a backend runtime?
- What's a file descriptor, and how does connection pooling relate to it?

## Further reading
- "Operating Systems: Three Easy Pieces" (free online) — approachable despite the depth of the topic.
- Node.js official documentation on the `process` object and memory management.
