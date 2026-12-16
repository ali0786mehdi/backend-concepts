# Backend study notes

I keep these notes alongside my Node.js and Python projects. Each question below links to an implementation or a test that helps answer it.

| Question | Where to look | Exercise |
| --- | --- | --- |
| Can two requests renew the same session? | [AuthForge integration tests](https://github.com/ali0786mehdi/Authforge/blob/main/tests/storage.integration.test.js) | Identify the database operation that prevents two replacements. |
| What happens at the edge of a rate limit? | [System Design Lab](https://github.com/ali0786mehdi/system-design-lab/blob/main/test_contracts.py) | Predict the response at 59.5 seconds and at 60 seconds. |
| What happens when a random code is already taken? | [Snip service](https://github.com/ali0786mehdi/Bitly/blob/main/url-shortener/src/services/shortener.service.ts) | Compare the retry policy with the response for a user-selected alias. |
| Can two chat servers deliver the same conversation? | [Nexora tests](https://github.com/ali0786mehdi/Nexora/blob/main/test/chat.mjs) | Trace where a message is stored and how another server learns about it. |

## Topic index

| # | Topic | Covers |
|---|---|---|
| 01 | [Networking Fundamentals](backend-engineer-handbook/topics/01-networking-fundamentals/README.md) | Client-server model, TCP/IP, DNS, ports, HTTPS/TLS |
| 02 | [HTTP Protocol](backend-engineer-handbook/topics/02-http-protocol/README.md) | Methods, status codes, headers, statelessness |
| 03 | [REST API Design](backend-engineer-handbook/topics/03-rest-api-design/README.md) | Resource modeling, idempotency, pagination, versioning |
| 04 | [Relational Databases](backend-engineer-handbook/topics/04-databases-relational/README.md) | ACID, normalization, indexing, transactions, joins |
| 05 | [NoSQL Databases](backend-engineer-handbook/topics/05-databases-nosql/README.md) | Document model, when to use NoSQL vs SQL, CAP theorem |
| 06 | [Authentication & Authorization](backend-engineer-handbook/topics/06-authentication-authorization/README.md) | Sessions vs tokens, JWT, OAuth, RBAC, password hashing |
| 07 | [Caching](backend-engineer-handbook/topics/07-caching/README.md) | Cache-aside, invalidation, Redis patterns |
| 08 | [Security](backend-engineer-handbook/topics/08-security/README.md) | SQL injection, XSS, CSRF, secrets, rate limiting |
| 09 | [Concurrency & Async](backend-engineer-handbook/topics/09-concurrency-async/README.md) | Event loop, blocking vs non-blocking I/O, race conditions |
| 10 | [System Design & Scalability](backend-engineer-handbook/topics/10-system-design-scalability/README.md) | Vertical vs horizontal scaling, load balancing, statelessness |
| 11 | [Message Queues & Background Jobs](backend-engineer-handbook/topics/11-message-queues-background-jobs/README.md) | Why async work exists, queue patterns, BullMQ |
| 12 | [Testing](backend-engineer-handbook/topics/12-testing/README.md) | Unit vs integration vs e2e, mocking, TDD basics |
| 13 | [Logging, Monitoring & Observability](backend-engineer-handbook/topics/13-logging-monitoring-observability/README.md) | Structured logging, the three pillars |
| 14 | [CI/CD & Deployment](backend-engineer-handbook/topics/14-cicd-deployment/README.md) | Pipelines, environments, blue-green/rolling deploys |
| 15 | [Git & Version Control](backend-engineer-handbook/topics/15-git-version-control/README.md) | Branching strategies, commit hygiene, resolving conflicts |
| 16 | [Docker & Containerization](backend-engineer-handbook/topics/16-docker-containerization/README.md) | Images vs containers, Dockerfile basics, docker-compose |
| 17 | [Design Patterns & Architecture](backend-engineer-handbook/topics/17-design-patterns-architecture/README.md) | MVC, middleware pattern, singleton, dependency injection |
| 18 | [DSA for Backend Engineers](backend-engineer-handbook/topics/18-dsa-for-backend-engineers/README.md) | Complexity analysis, structures actually used in backend code |
| 19 | [OS & Computer Fundamentals](backend-engineer-handbook/topics/19-os-computer-fundamentals/README.md) | Processes vs threads, memory, file descriptors |
| 20 | [Interview Preparation](backend-engineer-handbook/topics/20-interview-preparation/README.md) | How system design/behavioral rounds are structured, checklists |

[Full handbook](backend-engineer-handbook/README.md) · [Earlier revision notes](https://github.com/ali0786mehdi/backend-concepts/blob/82dcb266a8a4205044f61964a09b507939458678/README.md)
