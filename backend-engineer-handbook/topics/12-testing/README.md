# Testing

## Why it matters
Untested code that "works" is a claim you can't actually back up beyond "I tried it once manually."
Testing is also one of the fastest ways to make an existing project look meaningfully more
production-grade without adding new features.

## Core concepts

### The testing pyramid
A rough guideline for how many of each test type to write, from most to fewest:
- **Unit tests** (most numerous) — test one function/module in isolation, dependencies mocked out.
  Fast, cheap, catch logic bugs early.
- **Integration tests** (fewer) — test multiple pieces working together (an API endpoint hitting a
  real or test database). Slower, catch issues unit tests structurally can't (a wrong query, a
  middleware ordering bug).
- **End-to-end (E2E) tests** (fewest) — test the full system as a user would experience it (a browser
  driving your actual UI against your actual backend). Slowest and most brittle, reserved for critical
  user flows.

### Unit testing in practice
Test a function's behavior given specific inputs, asserting the output — e.g., testing a password
hashing utility, a JWT signing function, or a pure business-logic function in isolation from any
database or network call.

### Mocking
Replacing a real dependency (a database call, an external API call) with a fake version that returns
controlled, predictable data — so a unit test isn't slowed down by, or dependent on, a real database
being available and in a specific state.

### Integration testing in practice
Spinning up (or connecting to) a real test database, making an actual request to an API endpoint, and
asserting on the real response — catches issues that mocked unit tests can't, at the cost of being
slower and requiring more setup.

### Test-Driven Development (TDD) — know the concept, don't need to practice it religiously
Writing a failing test *before* writing the implementation, then writing just enough code to make it
pass. Useful for clarifying requirements before coding, though many teams use it selectively rather
than for every single line of code.

### Code coverage
A metric (usually a percentage) of how much code is executed by your test suite. Useful as a rough
signal, but **100% coverage doesn't mean bug-free** — a test can execute a line without meaningfully
asserting on its correctness. Don't treat coverage percentage as the actual goal.

### Common Node/TypeScript tooling
- **Jest** or **Vitest** — the standard test runners/frameworks; both support unit and integration
  tests, mocking, and coverage reporting out of the box.
- **Supertest** — commonly paired with Jest/Vitest specifically for testing Express API endpoints
  (making real HTTP-style requests against your app in-process).

### What to actually test first in an existing project
Pure functions with no side effects (hashing, token signing/verification, validation logic) are the
easiest, highest-value place to start — no mocking required, fast to write, immediately useful.

## Common interview questions
- What's the difference between a unit test and an integration test?
- What is mocking, and why would you use it in a unit test?
- Why doesn't 100% code coverage guarantee a bug-free codebase?
- If you had to add tests to an existing untested project, where would you start, and why?

## Further reading
- Jest official documentation — the getting-started guide covers most of what you need.
- "Testing JavaScript" by Kent C. Dodds — a well-regarded, practical deep dive.
