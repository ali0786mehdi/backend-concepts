# Git & Version Control

## Why it matters
Every professional engineering team collaborates through Git. Clean commit hygiene and comfort with
branching/merging aren't optional extras — they're a daily-use skill evaluated from your very first PR.

## Core concepts

### The core mental model
Git tracks *snapshots* of your project over time, not just diffs. A commit is a snapshot plus a
pointer to its parent commit(s) — this is why history forms a graph, and why concepts like branching
and merging make sense once you stop thinking of it as "a list of changes."

### Branching strategies
- **Feature branching** — one branch per feature/fix, merged into `main` when done. The default,
  simplest approach for most projects, including solo ones.
- **Git Flow** — a heavier model with dedicated `develop`, `release`, and `hotfix` branches alongside
  feature branches — more structure than most small teams need, but the term comes up often enough to
  recognize.
- **Trunk-based development** — very short-lived branches (or committing directly to `main` behind
  feature flags), favored by teams that deploy continuously and want to avoid long-lived branches
  drifting far from `main`.

### Commit hygiene
- Small, focused commits — one logical change per commit, not "fixed everything from today."
- Clear commit messages — you've already adopted Conventional Commits (`feat:`, `fix:`, `chore:`, etc.)
  across your own projects, which is genuinely good practice, not just a formatting preference —
  consistent prefixes make history scannable and can even drive automated changelog generation.

### Merge vs rebase
- **Merge** — combines two branches' histories with a new merge commit; preserves exactly what
  happened, including the branching structure, but can leave a messier history with many merge commits.
- **Rebase** — replays your branch's commits on top of the latest `main`, producing a linear history as
  if you'd branched off the newest code from the start. Cleaner history, but rewrites commit hashes —
  never rebase a branch that others have already pulled and built on top of.

### Resolving conflicts
A conflict happens when Git can't automatically reconcile changes to the same lines in a file across
two branches. Git marks the conflicting sections directly in the file
(`<<<<<<<` / `=======` / `>>>>>>>`); resolving means manually choosing/combining the correct final
content, then completing the merge/rebase.

### `.gitignore`
Prevents specific files/patterns from ever being tracked — critical for secrets (`.env`), build
artifacts (`node_modules/`, `dist/`), and anything environment-specific that shouldn't be shared across
machines or committed to a public repo.

### Pull requests / code review
The mechanism by which changes are proposed, discussed, and reviewed before merging into the main
branch — the actual point isn't just "getting permission to merge," it's a second set of eyes catching
issues before they reach production, and a natural knowledge-sharing point across a team.

### Useful commands beyond the basics
- `git stash` — temporarily shelve uncommitted changes without committing them, to switch context.
- `git cherry-pick` — apply a specific commit from one branch onto another, without merging the whole
  branch.
- `git bisect` — binary-search through commit history to find exactly which commit introduced a bug.

## Common interview questions
- What's the difference between merge and rebase, and when would you use each?
- How do you resolve a merge conflict?
- What's the purpose of a pull request beyond just merging code?
- What would you do if you accidentally committed a secret to a public repository?

## Further reading
- "Pro Git" (free, official book) — the definitive reference, especially the chapters on branching.
- GitHub's own documentation on pull request workflows.
