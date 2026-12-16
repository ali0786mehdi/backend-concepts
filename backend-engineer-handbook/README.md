# Backend engineering handbook

These are my study notes on 20 backend topics. Some sections are interview practice. For code examples, start with the [AuthForge session tests](https://github.com/ali0786mehdi/Authforge/blob/main/tests/storage.integration.test.js) and [Nexora chat tests](https://github.com/ali0786mehdi/Nexora/blob/main/test/chat.mjs).

## Topics

| # | Topic | Covers |
|---|---|---|
| 01 | [Networking Fundamentals](topics/01-networking-fundamentals/README.md) | Client-server model, TCP/IP, DNS, ports, HTTPS/TLS |
| 02 | [HTTP Protocol](topics/02-http-protocol/README.md) | Methods, status codes, headers, statelessness |
| 03 | [REST API Design](topics/03-rest-api-design/README.md) | Resource modeling, idempotency, pagination, versioning |
| 04 | [Relational Databases](topics/04-databases-relational/README.md) | ACID, normalization, indexing, transactions, joins |
| 05 | [NoSQL Databases](topics/05-databases-nosql/README.md) | Document model, when to use NoSQL vs SQL, CAP theorem |
| 06 | [Authentication & Authorization](topics/06-authentication-authorization/README.md) | Sessions vs tokens, JWT, OAuth, RBAC, password hashing |
| 07 | [Caching](topics/07-caching/README.md) | Cache-aside, invalidation, Redis patterns |
| 08 | [Security](topics/08-security/README.md) | SQL injection, XSS, CSRF, secrets, rate limiting |
| 09 | [Concurrency & Async](topics/09-concurrency-async/README.md) | Event loop, blocking vs non-blocking I/O, race conditions |
| 10 | [System Design & Scalability](topics/10-system-design-scalability/README.md) | Vertical vs horizontal scaling, load balancing, statelessness |
| 11 | [Message Queues & Background Jobs](topics/11-message-queues-background-jobs/README.md) | Why async work exists, queue patterns, BullMQ |
| 12 | [Testing](topics/12-testing/README.md) | Unit vs integration vs e2e, mocking, TDD basics |
| 13 | [Logging, Monitoring & Observability](topics/13-logging-monitoring-observability/README.md) | Structured logging, the three pillars |
| 14 | [CI/CD & Deployment](topics/14-cicd-deployment/README.md) | Pipelines, environments, blue-green/rolling deploys |
| 15 | [Git & Version Control](topics/15-git-version-control/README.md) | Branching strategies, commit hygiene, resolving conflicts |
| 16 | [Docker & Containerization](topics/16-docker-containerization/README.md) | Images vs containers, Dockerfile basics, docker-compose |
| 17 | [Design Patterns & Architecture](topics/17-design-patterns-architecture/README.md) | MVC, middleware pattern, singleton, dependency injection |
| 18 | [DSA for Backend Engineers](topics/18-dsa-for-backend-engineers/README.md) | Complexity analysis, structures actually used in backend code |
| 19 | [OS & Computer Fundamentals](topics/19-os-computer-fundamentals/README.md) | Processes vs threads, memory, file descriptors |
| 20 | [Interview Preparation](topics/20-interview-preparation/README.md) | How system design/behavioral rounds are structured, checklists |

## How to use this

- New to a topic entirely: read top to bottom.
- Reviewing before an interview: jump straight to the "Common interview questions" section of each file.
- Something you already know cold from a project: skim for the vocabulary/framing, skip the basics.
