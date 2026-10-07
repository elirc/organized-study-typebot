# Mission 25: Write the Docs That Don't Exist

These workflow references are for active work in this repo.

## Doc 1: Junior Onboarding Checklist

- Install with Bun and let postinstall generate env/Prisma artifacts [package.json](../../package.json:29).
- Copy `.env.dev.example` and verify builder/viewer/database URLs [ .env.dev.example](../../.env.dev.example:1). Snapshot note: `.env.dev.example` is not in this study snapshot: the import's root `.gitignore` drops `.env*` files except `.env.example`. Read it in the upstream repo; `apps/docs/contribute/guides/local-installation.mdx:27` is the in-snapshot instruction to copy it.
- Start Docker services for PostgreSQL, MinIO, Redis, and Grafana [docker-compose.dev.yml](../../docker-compose.dev.yml:1).
- Run the app through Nx scripts, not raw `tsc` [package.json](../../package.json:29).
- First PR checklist: identify owner folder, add/update schema if crossing a boundary, wire ORPC route if backend, use existing provider/store state, add focused test.

## Doc 2: Architecture Guide for New Engineers

Navigate by user path:

- Builder edit path: `_app` -> `EditorPage` -> `TypebotProvider` -> `Graph` [apps/builder/src/pages/_app.tsx](../../apps/builder/src/pages/_app.tsx:57) [apps/builder/src/features/editor/components/EditorPage.tsx](../../apps/builder/src/features/editor/components/EditorPage.tsx:30).
- Builder API path: route adapter -> router -> feature router -> handler -> Prisma [apps/builder/src/app/api/[[...rest]]/route.ts](../../apps/builder/src/app/api/[[...rest]]/route.ts:101) [apps/builder/src/app/api/router.ts](../../apps/builder/src/app/api/router.ts:58).
- Viewer runtime path: SSR resolver -> `TypebotPageV3` -> chat route -> bot engine -> session/result persistence [apps/viewer/src/pages/[[...publicId]].tsx](../../apps/viewer/src/pages/[[...publicId]].tsx:28) [packages/bot-engine/src/saveStateToDatabase.ts](../../packages/bot-engine/src/saveStateToDatabase.ts:26).

## Doc 3: Code Review Checklist

- Is the route public/protected correctly [packages/config/src/orpc/viewer/middlewares.ts](../../packages/config/src/orpc/viewer/middlewares.ts:83)?
- Is input/output validated with Zod [apps/builder/src/features/typebot/api/router.ts](../../apps/builder/src/features/typebot/api/router.ts:70)?
- Are read/write permissions checked before Prisma mutation [apps/builder/src/features/typebot/api/handleUpdateTypebot.ts](../../apps/builder/src/features/typebot/api/handleUpdateTypebot.ts:103)?
- Does UI state live in the established provider/store [apps/builder/src/features/editor/providers/TypebotProvider.tsx](../../apps/builder/src/features/editor/providers/TypebotProvider.tsx:326)?
- Does public runtime avoid sensitive log exposure [packages/bot-engine/src/api/handleStartChat.ts](../../packages/bot-engine/src/api/handleStartChat.ts:148)?

## Doc 4: Debugging Playbook

Editor data bug: start with `TypebotProvider` query/mutation [apps/builder/src/features/editor/providers/TypebotProvider.tsx](../../apps/builder/src/features/editor/providers/TypebotProvider.tsx:104), then `handleGetTypebot` or `handleUpdateTypebot` [apps/builder/src/features/typebot/api/handleGetTypebot.ts](../../apps/builder/src/features/typebot/api/handleGetTypebot.ts:37).

Public chat bug: start with `apps/viewer/src/pages/[[...publicId]].tsx`, then chat route, then `handleStartChat` or `handleContinueChat`, then `saveStateToDatabase` [apps/viewer/src/pages/[[...publicId]].tsx](../../apps/viewer/src/pages/[[...publicId]].tsx:63) [packages/bot-engine/src/api/handleStartChat.ts](../../packages/bot-engine/src/api/handleStartChat.ts:71).

Auth bug: inspect adapter route context and middleware [apps/builder/src/app/api/[[...rest]]/route.ts](../../apps/builder/src/app/api/[[...rest]]/route.ts:115) [packages/config/src/orpc/builder/middlewares.ts](../../packages/config/src/orpc/builder/middlewares.ts:47).

## Doc 5: Change Playbook

Branch -> inspect owner -> update schema -> update handler -> update router -> update client -> test -> review. Use `bunx nx typecheck` for typechecking and `bunx nx test <project-name>` for focused tests per repo guidelines.

Concrete path: for typebot changes, start in `packages/typebot/src/schemas/typebot.ts`, then `apps/builder/src/features/typebot/api/router.ts`, then handler, then `TypebotProvider` or UI component [packages/typebot/src/schemas/typebot.ts](../../packages/typebot/src/schemas/typebot.ts:32).

## Doc 6: Senior Ownership Notes

Monitor:

- Autosave conflict correctness [apps/builder/src/features/typebot/api/handleUpdateTypebot.ts](../../apps/builder/src/features/typebot/api/handleUpdateTypebot.ts:111).
- Graph performance and large-object comparisons [apps/builder/src/features/graph/components/Graph.tsx](../../apps/builder/src/features/graph/components/Graph.tsx:128).
- Public chat origin/log exposure [packages/bot-engine/src/api/handleStartChat.ts](../../packages/bot-engine/src/api/handleStartChat.ts:99).
- Compatibility code for old sessions and typebot versions [packages/chat-session/src/queries/getSession.ts](../../packages/chat-session/src/queries/getSession.ts:12).

## Doc 7: Interview Walkthrough

"I worked on a Typebot-style monorepo where the builder app owns visual chatbot editing, the viewer app serves published bots, and shared packages own schemas, runtime engine, auth, Prisma, and UI. Draft bots are stored as `Typebot`; publishing validates and copies the runtime shape into `PublicTypebot`; public chat creates `ChatSession` and `Result` records. The code uses ORPC and Zod for typed API contracts, TanStack Query for client server-state, NextAuth for builder sessions, Prisma for persistence, Zustand for transient graph state, and Effect for workflow server composition" [apps/builder/src/app/api/router.ts](../../apps/builder/src/app/api/router.ts:58) [packages/prisma/postgresql/schema.prisma](../../packages/prisma/postgresql/schema.prisma:205) [apps/workflows/src/index.ts](../../apps/workflows/src/index.ts:50).

