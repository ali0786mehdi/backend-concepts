# Docker & Containerization

## Why it matters
"It works on my machine" stops being an acceptable excuse once you can package an application and its
exact runtime environment together — this is the problem containers solve, and it's now a baseline
expectation for backend deployment.

## Core concepts

### Containers vs virtual machines
A VM virtualizes an entire machine, including its own OS kernel — heavier, slower to start.
A container shares the host machine's OS kernel and only packages the application plus its
dependencies — much lighter, starts in seconds rather than minutes, but provides slightly weaker
isolation than a full VM (a tradeoff that's acceptable for the vast majority of real use cases).

### Images vs containers
An **image** is a read-only template — your application code, dependencies, and runtime configuration,
built once. A **container** is a running instance of an image — you can run multiple containers from
the same image simultaneously, each an independent, isolated process.

### The Dockerfile
A text file describing how to build an image, step by step — base image, dependency installation,
copying application code, and the command to run on container start. Example shape (not exhaustive):
```dockerfile
FROM node:18-alpine
WORKDIR /app
COPY package*.json ./
RUN npm ci --omit=dev
COPY . .
CMD ["node", "dist/server.js"]
```
**Layer caching** matters here: Docker caches each instruction's result, and only re-runs steps whose
inputs changed — this is why `COPY package*.json` and `RUN npm ci` typically happen *before* copying
the rest of the source code: dependency installation is cached and skipped unless `package.json`
actually changed, even if application code changes constantly.

### docker-compose
Defines and runs multiple containers together as one system — e.g., your API server, PostgreSQL,
MongoDB, and Redis, each as a service, networked together automatically, started with one command
(`docker-compose up`). This is exactly the tool behind spinning up an entire local dev environment
without manually installing and configuring four separate pieces of software.

### Volumes
Persistent storage that survives a container being stopped/removed — necessary for databases running
in containers, since a container's own filesystem is otherwise ephemeral (destroyed when the container
is removed).

### Environment variables in containers
Configuration (database URLs, secrets, feature flags) is typically injected into a container via
environment variables at runtime, rather than baked into the image itself — this is what keeps one
image usable across development, staging, and production without rebuilding it per environment.

### Multi-stage builds (a real optimization worth knowing)
Using multiple `FROM` stages in one Dockerfile — e.g., one stage to install dependencies and build
TypeScript, a second, much smaller final stage that copies only the compiled output — keeps the final
production image small by not shipping build tools and dev dependencies that were only needed to
produce the build.

## Common interview questions
- What's the difference between a Docker image and a Docker container?
- Why use Docker instead of just documenting setup steps in a README?
- What's the purpose of a `.dockerignore` file?
- How does layer caching in a Dockerfile affect build speed, and how do you write a Dockerfile to take
  advantage of it?
- What's docker-compose used for, and how does it differ from Docker itself?

## Further reading
- Docker's official "Get Started" guide — genuinely good, hands-on.
- "The Docker Book" by James Turnbull — a solid, approachable deeper dive.
