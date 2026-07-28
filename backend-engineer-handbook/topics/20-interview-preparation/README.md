# Interview Preparation

## Why it matters
Everything else in this handbook is raw material. This topic is about how that material actually gets
evaluated — what interviewers are really listening for, and the common ways strong candidates still
lose points unnecessarily.

## Core concepts

### The typical entry-level backend interview loop
1. **OA (Online Assessment)** — usually 2–3 DSA problems, timed. Tests raw problem-solving under time
   pressure, not backend knowledge specifically.
2. **Technical phone screen** — one or two DSA/coding problems, live, with a real interviewer watching
   your reasoning process, not just the final answer.
3. **Technical/system design round(s)** — at entry level, "system design" is usually lightweight:
   design a simple API, reason about a database schema, discuss how you'd scale something modestly —
   not a full distributed-systems design from scratch.
4. **Behavioral round** — "tell me about a time..." questions, evaluating communication and how you
   handle real situations (conflict, failure, ambiguity), not technical depth.

### What interviewers are actually scoring, beyond "did you get the right answer"
- **Communication of reasoning** — narrating your thought process while solving a problem, out loud,
  even when stuck. Silence for five minutes followed by a correct answer scores worse than clear
  reasoning that arrives at the same answer with a hint along the way.
- **Handling being wrong** — how you react to a bug or a wrong assumption once it's pointed out. Calm,
  methodical debugging reads far better than panic or defensiveness.
- **Asking clarifying questions** — jumping straight into code without confirming constraints/edge
  cases (e.g., "can the array be empty? are there duplicates?") is one of the most common,
  entirely avoidable point losses.
- **Complexity awareness** — stating the time/space complexity of your solution unprompted, at the end.

### A lightweight system design framework for entry-level rounds
1. **Clarify requirements** — what does the system actually need to do? What's explicitly out of scope?
2. **Estimate scale** — rough numbers (how many users, how much data, how much traffic) — doesn't need
   to be precise, just grounds the rest of the discussion in reality.
3. **Sketch the API** — what are the core endpoints/operations?
4. **Sketch the data model** — what are the core entities, and how do they relate? (This is where your
   actual Nexora schema — Postgres for relational data, MongoDB for messages — is a genuinely strong,
   real example to reference.)
5. **Identify the interesting tradeoff** — every design has one: consistency vs availability, read
   speed vs write speed, simplicity vs scalability. Naming it explicitly is a strong signal.
6. **Discuss how it would scale** — what breaks first under load, and how would you address it?

### Behavioral round — preparing stories, not scripts
Prepare 4–5 real stories from your own project work that can each flex to answer multiple common
prompts (a technical challenge, a mistake you made and fixed, learning something fast under a
deadline, working through ambiguity). Good source material you already have:
- Building AuthForge's JWT rotation and refresh-token revocation design.
- The Railway → Render migration when Railway's free tier expired mid-project.
- Resolving version-specific breaking changes across Mongoose 8.x / Zod v4 / TypeScript 5.x on the
  Mirza Footwear backend.
- Contributing a security fix (replacing an insecure token generator, adding proper auth) to an
  open-source project.

Structure each with **situation → action → result**, and rehearse them **out loud**, not just
mentally — the gap between "I remember this story" and "I can tell this story smoothly under mild
pressure" is bigger than it feels until you actually try it.

### A pre-interview checklist
- [ ] Comfortable explaining every technology in your resume's tech stack, not just naming it.
- [ ] Can walk through the architecture of your own best project from memory, including *why* each
      major decision was made (not just what was built).
- [ ] Have 4–5 behavioral stories ready, each rehearsed out loud at least once.
- [ ] Comfortable with the pattern-recognition table from the DSA roadmap — can name a pattern from a
      problem's phrasing within ~2 minutes.
- [ ] Know the difference between authentication/authorization, SQL/NoSQL tradeoffs, and can explain
      horizontal scaling with a concrete example (all covered in this handbook).
- [ ] Have done at least one full mock interview under real time pressure recently, not just solved
      problems alone at your own pace.

### After the interview — regardless of outcome
Write down what came up that you weren't fully fluent on, immediately, while it's fresh — this
handbook (and the topic files here) is exactly the place to fold that gap back in, so the same weak
spot doesn't resurface in the next interview.

## Common interview questions about your own work (expect these directly)
- "Walk me through a project you're proud of." (Have this ready cold, without needing to think.)
- "What was the hardest bug you've had to debug?"
- "Why did you choose [technology X] over [alternative Y]?" — for every major choice in your stack.
- "What would you do differently if you rebuilt this project today?"

## Further reading
- "Cracking the Coding Interview" — still a solid general reference, despite its age.
- Every other topic file in this handbook — this one is the synthesis, not a replacement for the rest.
