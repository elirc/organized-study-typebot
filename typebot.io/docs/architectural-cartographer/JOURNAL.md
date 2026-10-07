# Architectural Cartographer Journal

## First-Pass Mental Model

Typebot is an Nx/Bun monorepo where the builder app edits chatbot flows, the viewer app runs published bots, shared packages define domain schemas and runtime behavior, Prisma persists users/workspaces/typebots/results/sessions, and ORPC connects frontend queries to typed backend handlers. The root workspace uses Bun `1.3.9`, Node `24.x`, Nx scripts, and a postinstall that compiles env code and generates Prisma client code [package.json](../../package.json:1) [package.json](../../package.json:29).

## Important Discoveries

- The builder and viewer are both Next.js apps. The viewer dev target explicitly runs `next dev -p 3001`, while the builder package depends on Next, React, ORPC, TanStack Query, NextAuth, Zustand, and many Typebot workspace packages [apps/viewer/package.json](../../apps/viewer/package.json:7) [apps/builder/package.json](../../apps/builder/package.json:46).
- The builder is provider-heavy: global app setup composes localization, URL-query state, theme, tooltips, React Query, NextAuth session, user state, typebot state, workspace state, page component, and toast UI [apps/builder/src/pages/_app.tsx](../../apps/builder/src/pages/_app.tsx:57).
- The editor route itself is tiny; `/typebots/[typebotId]/edit` delegates directly to `EditorPage`, so the real behavior lives in feature components/providers rather than the page file [apps/builder/src/pages/typebots/[typebotId]/edit.tsx](../../apps/builder/src/pages/typebots/[typebotId]/edit.tsx:1).
- The `TypebotProvider` is a major state boundary. It fetches the typebot, fetches the published typebot, tracks undo/redo, autosaves, handles conflicts, and exposes editing actions [apps/builder/src/features/editor/providers/TypebotProvider.tsx](../../apps/builder/src/features/editor/providers/TypebotProvider.tsx:93).
- The viewer resolves public IDs and custom domains server-side, then renders `TypebotPageV3`, which mounts `@typebot.io/react`'s `Standard` embed component [apps/viewer/src/pages/[[...publicId]].tsx](../../apps/viewer/src/pages/[[...publicId]].tsx:28) [apps/viewer/src/components/TypebotPageV3.tsx](../../apps/viewer/src/components/TypebotPageV3.tsx:51).
- Chat execution lives mostly in `packages/bot-engine`: public `startChat` and `continueChat` routes are declared in the chat router, then implemented in `handleStartChat` and `handleContinueChat` [packages/bot-engine/src/api/router.ts](../../packages/bot-engine/src/api/router.ts:68) [packages/bot-engine/src/api/handleStartChat.ts](../../packages/bot-engine/src/api/handleStartChat.ts:56) [packages/bot-engine/src/api/handleContinueChat.ts](../../packages/bot-engine/src/api/handleContinueChat.ts:30).
- Persistence is explicit: `saveStateToDatabase` updates/deletes chat sessions and upserts results in a Prisma transaction [packages/bot-engine/src/saveStateToDatabase.ts](../../packages/bot-engine/src/saveStateToDatabase.ts:26).
- The core database nouns are `User`, `Workspace`, `Typebot`, `PublicTypebot`, `Result`, and `ChatSession` [packages/prisma/postgresql/schema.prisma](../../packages/prisma/postgresql/schema.prisma:44) [packages/prisma/postgresql/schema.prisma](../../packages/prisma/postgresql/schema.prisma:80) [packages/prisma/postgresql/schema.prisma](../../packages/prisma/postgresql/schema.prisma:205) [packages/prisma/postgresql/schema.prisma](../../packages/prisma/postgresql/schema.prisma:266) [packages/prisma/postgresql/schema.prisma](../../packages/prisma/postgresql/schema.prisma:302) [packages/prisma/postgresql/schema.prisma](../../packages/prisma/postgresql/schema.prisma:418).

## Why These Teaching Anchors

- `apps/builder/src/pages/_app.tsx` shows the runtime shell of the builder app [apps/builder/src/pages/_app.tsx](../../apps/builder/src/pages/_app.tsx:57).
- `apps/builder/src/features/editor/providers/TypebotProvider.tsx` shows data fetching, local state, undo history, autosave, conflict handling, and action composition in one place [apps/builder/src/features/editor/providers/TypebotProvider.tsx](../../apps/builder/src/features/editor/providers/TypebotProvider.tsx:104).
- `apps/builder/src/features/graph/components/Graph.tsx` shows a complex interactive React component with gestures, refs, local state, global store state, and rendered graph elements [apps/builder/src/features/graph/components/Graph.tsx](../../apps/builder/src/features/graph/components/Graph.tsx:44).
- `apps/builder/src/app/api/router.ts` and `apps/builder/src/app/api/[[...rest]]/route.ts` show the builder API registry and HTTP adapter [apps/builder/src/app/api/router.ts](../../apps/builder/src/app/api/router.ts:58) [apps/builder/src/app/api/[[...rest]]/route.ts](../../apps/builder/src/app/api/[[...rest]]/route.ts:101).
- `packages/bot-engine/src/api/router.ts`, `handleStartChat.ts`, `handleContinueChat.ts`, and `saveStateToDatabase.ts` show the user-facing runtime path from API request to persisted session/result [packages/bot-engine/src/api/router.ts](../../packages/bot-engine/src/api/router.ts:68) [packages/bot-engine/src/api/handleStartChat.ts](../../packages/bot-engine/src/api/handleStartChat.ts:71) [packages/bot-engine/src/saveStateToDatabase.ts](../../packages/bot-engine/src/saveStateToDatabase.ts:46).
- `apps/viewer/src/test/chat.spec.ts` proves the chat path is treated as an end-to-end behavior, not just unit-level logic [apps/viewer/src/test/chat.spec.ts](../../apps/viewer/src/test/chat.spec.ts:35).

## Where Learners Get Confused

Juniors often expect Next.js pages to contain the app logic. In this repo, pages are often thin routing shells, and the important logic is in feature folders and packages, as shown by the edit page delegating to `EditorPage` [apps/builder/src/pages/typebots/[typebotId]/edit.tsx](../../apps/builder/src/pages/typebots/[typebotId]/edit.tsx:1) and `EditorPage` delegating to graph/provider components [apps/builder/src/features/editor/components/EditorPage.tsx](../../apps/builder/src/features/editor/components/EditorPage.tsx:30).

Mid-level engineers should slow down at schema boundaries. The repo repeatedly parses database JSON through Zod, such as `typebotSchema.parse(existingTypebot)` in get/update handlers and `sessionStateSchema.nullable()` in session reads [apps/builder/src/features/typebot/api/handleGetTypebot.ts](../../apps/builder/src/features/typebot/api/handleGetTypebot.ts:64) [packages/chat-session/src/queries/getSession.ts](../../packages/chat-session/src/queries/getSession.ts:12).

Senior engineers should be skeptical around concurrency, unbounded JSON columns, broad provider coupling, and security-sensitive runtime execution. The update handler uses an `updatedAt` conflict margin before writing [apps/builder/src/features/typebot/api/handleUpdateTypebot.ts](../../apps/builder/src/features/typebot/api/handleUpdateTypebot.ts:111), and the public chat start path enforces origin checks after starting a session state [packages/bot-engine/src/api/handleStartChat.ts](../../packages/bot-engine/src/api/handleStartChat.ts:99).

## How To Use Checkpoints

For each checkpoint, write answers in your own words, then open the cited code. A strong answer includes the owning module, the shape of the data being passed, the authorization or validation boundary, and the failure mode a user would experience.

