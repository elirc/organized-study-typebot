# Architectural Cartographer

This suite is a top-down map of the Typebot codebase. It is designed for a product owner learning to read, explain, debug, and eventually change this system without feeling lost inside the monorepo.

Read it in this order:

1. `00-reading-map.md` for the fastest mental model.
2. `01-junior-engineer.md` to learn setup, folder layout, entry points, components, routes, and domain language.
3. `02-mid-level-engineer.md` to trace architecture, state, API contracts, and a complete chat execution path.
4. `03-senior-engineer.md` to practice critique, performance, security, testing, and ownership judgment.
5. `04-reference-suite.md` when you are actively reviewing, debugging, or planning a change.

Every architecture claim is grounded in line ranges from the repo. For example, the builder app wraps pages with `QueryClientProvider`, `SessionProvider`, `UserProvider`, `TypebotProvider`, and `WorkspaceProvider` in [apps/builder/src/pages/_app.tsx](../../apps/builder/src/pages/_app.tsx:57), and the viewer routes public chat API requests through an ORPC `OpenAPIHandler` in [apps/viewer/src/app/api/[[...rest]]/route.ts](../../apps/viewer/src/app/api/[[...rest]]/route.ts:23).

Use checkpoints like code review rehearsals. Answer first from memory, then open the cited files and self-grade against the rubric. A strong answer names the owning file, the data shape, the boundary being crossed, and one thing that could fail.

