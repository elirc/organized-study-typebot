# User Story Build Path

This suite gives you ten real feature tickets to build progressively in this codebase. Treat each story like a product-owner-to-engineer assignment: read the likely files, sketch the implementation, make the change, run the smallest useful verification, then write what you learned.

Difficulty progression:

- Stories 1-3: small UI changes touching one or two files.
- Stories 4-5: UI features that read existing data and fit existing components.
- Stories 6-7: features that add API or state behavior.
- Stories 8-9: full-stack changes touching frontend, backend, and persistence.
- Story 10: open-ended architectural feature.

A story is done when every acceptance criterion is independently verifiable, the change follows existing ownership boundaries, and you can explain the data path from UI to state/API/database or from API back to UI.

How to use AI without having the solution handed to you:

```text
I'm working on Story X. I'm stuck on Y. Here is what I've tried: Z.
Don't give me the solution. Ask me questions that help me figure it out.
Use the Typebot codebase patterns and point me to files or concepts I should inspect.
```

When stuck, ask for hints about ownership, data shape, or failure mode. Avoid asking for a final patch until you have tried tracing the files yourself.

