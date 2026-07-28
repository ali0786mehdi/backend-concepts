# CI/CD & Deployment

## Why it matters
Shipping code safely and repeatedly — not just "it deployed once and worked" — is a core expectation
even at entry level, and the vocabulary here comes up constantly even in non-DevOps-focused interviews.

## Core concepts

### Continuous Integration (CI)
Automatically running tests/builds on every push (or every pull request), catching breakage before it
merges into the main branch. Depends on actually having tests (topic 12) to run — CI without tests is
just an automated build check, still useful, but not the full picture.

### Continuous Deployment / Delivery (CD)
- **Continuous Delivery** — code is automatically prepared for release (built, tested) but a human
  triggers the actual production deploy.
- **Continuous Deployment** — the deploy itself happens automatically once CI passes, no manual step.
Platforms like Vercel do this for you largely automatically — worth knowing what's actually happening
under the hood rather than treating it as magic.

### Environments
Separate deployments — typically **development**, **staging** (a production-like environment for final
testing), and **production** — each with its own configuration (database, secrets, feature flags),
usually via environment variables. This is exactly the pattern behind having separate `.env` files or
environment-specific config per deployment target.

### Deployment strategies (know the names, not necessarily hands-on experience)
- **Rolling deployment** — gradually replace old instances with new ones, a few at a time, so the
  service stays available throughout.
- **Blue-green deployment** — run two full environments ("blue" = current, "green" = new); switch
  traffic over all at once, keeping the old environment ready for instant rollback if something's wrong.
- **Canary deployment** — release a new version to a small percentage of traffic first, monitor for
  issues, then gradually increase the percentage.

### Rollback
The ability to quickly revert to a previous working version if a deployment introduces a problem —
knowing this is possible (and how, for whatever platform you're using) is as important as the deploy
process itself.

### Infrastructure as Code (know the concept)
Defining infrastructure (servers, databases, networking) in version-controlled configuration files
(Terraform, or platform-specific config) rather than manually clicking through a cloud provider's
dashboard — makes infrastructure changes reviewable, repeatable, and reversible, the same way code
changes are.

### Feature flags (know the concept)
Shipping code to production behind a toggle that can be turned on/off without a new deployment —
decouples "deploying code" from "releasing a feature to users," useful for gradual rollouts and
instant kill-switches if something goes wrong.

## Common interview questions
- What's the difference between continuous delivery and continuous deployment?
- Why separate development, staging, and production environments?
- Explain rolling vs blue-green vs canary deployments, and a scenario where you'd prefer each.
- What would you do if a deployment broke production?

## Further reading
- "Continuous Delivery" by Jez Humble and David Farley — the foundational text on this whole topic.
- GitHub Actions documentation — a practical, approachable way to actually build a CI pipeline
  hands-on, even for a personal project.
