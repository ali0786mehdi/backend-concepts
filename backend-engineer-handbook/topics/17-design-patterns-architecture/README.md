# Design Patterns & Architecture

## Why it matters
Patterns are reusable, named solutions to recurring problems — knowing them gives you a shared
vocabulary with other engineers ("just use a singleton here") instead of re-explaining the same idea
from scratch every time, and helps you recognize when your own code has organically arrived at one.

## Core concepts

### MVC (Model-View-Controller)
A separation of concerns: **Model** (data and business logic), **View** (presentation — less relevant
for a pure API backend, but conceptually your JSON response shape), **Controller** (handles incoming
requests, coordinates between model and response). Your own controller/route/model folder structure is
a direct, practical application of this pattern, even without a literal "view" layer.

### Middleware pattern
A chain of functions, each handling one concern (authentication, logging, error handling, validation),
composed together — each middleware either passes control to the next one or short-circuits the chain
(e.g., an auth middleware rejecting an unauthenticated request before it ever reaches the route
handler). This is Express's core architecture, and a genuinely reusable pattern beyond just Express.

### Singleton
Ensures a class has only one instance, shared across the application — exactly the reasoning behind a
Prisma client singleton: creating a new database client per request would exhaust connections quickly,
so one shared instance (reused across every request) is the correct pattern.

### Dependency Injection (DI)
Providing a component's dependencies from the outside, rather than having it construct them internally
— makes testing much easier (you can inject a fake/mock dependency in a test) and reduces tight
coupling between components. Even without a formal DI framework, passing a database client as a
function parameter instead of importing and instantiating it inside every function is DI in practice.

### Repository pattern
Abstracting data access behind an interface, so the rest of the application doesn't need to know
whether data comes from PostgreSQL, MongoDB, or an external API — makes it possible to swap or mock the
underlying data source without touching business logic. An ORM like Prisma is itself already a partial
implementation of this idea.

### Factory pattern
A function/method responsible for creating objects, encapsulating the creation logic rather than
having callers construct objects directly — useful when object creation is non-trivial or needs to vary
based on input.

### Observer pattern (directly relevant to what you've built)
Objects ("observers") subscribe to events from another object ("subject") and are notified when
something happens. This is conceptually exactly what Socket.io's event system and Redis Pub/Sub both
are — publishers emit, subscribers react, without the publisher needing to know who's listening.

### Layered / N-tier architecture
Organizing a system into distinct layers (presentation/API layer, business logic layer, data access
layer), each only communicating with adjacent layers — your routes → controllers → (implicit service
logic) → Prisma/Mongoose is a working example of this, even without formally named "service" files.

### Monolith vs microservices (know the tradeoff, not required to have built either at entry level)
- **Monolith** — one deployable application containing all functionality. Simpler to develop, test, and
  deploy early on; can become harder to scale specific pieces independently as it grows.
- **Microservices** — functionality split into independently deployable services, each often owning its
  own data. More operational complexity (networking between services, distributed transactions) in
  exchange for independent scaling and deployment. Most projects — including yours so far — correctly
  start as a monolith; microservices are a scaling response to a specific, demonstrated need, not a
  default starting architecture.

## Common interview questions
- What problem does the middleware pattern solve, and where have you used it?
- Why use a singleton for a database client instead of creating a new instance per request?
- What's dependency injection, and why does it make testing easier?
- When would you choose microservices over a monolith — and when would you specifically avoid them?

## Further reading
- "Design Patterns" (the "Gang of Four" book) — the classic, if dense, original reference.
- "Clean Architecture" by Robert C. Martin — more applicable to modern web backend structure
  specifically than the GoF patterns book.
