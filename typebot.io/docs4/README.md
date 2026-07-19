# User Story Implementation Training Plans

This folder is a build companion for the 20 user stories in `docs3/07-product-owner-user-stories.md`.

It does not implement production code. Instead, it explains exactly how a junior engineer should approach implementation, which files to open, what each file owns, where new code would belong, how the system is connected, what to verify, and what a mid-level or senior engineer would watch for during review.

Use it like a structured implementation journal:

1. Read the story goal.
2. Trace the files in the order listed.
3. Write a short note in your own words about what each file owns.
4. Follow the implementation phases.
5. Stop after each checkpoint and explain what changed and why.
6. Verify the behavior before moving to the next story.

The plans intentionally avoid giving final code. The goal is to make the path obvious while still requiring you to do the engineering work.

Recommended order:

1. Start with `01-implementation-training-plans.md`.
2. Complete stories 1-5 to learn UI and state-reading patterns.
3. Complete stories 6-12 to learn persistence, API contracts, publish/runtime boundaries, and safety.
4. Complete stories 13-20 to practice developer experience, architecture refactors, caching, and deeper product judgment.

