# Reading Map

## Mental Model

Typebot is a visual chatbot factory: the builder app lets a workspace user assemble a graph of events, groups, blocks, variables, settings, and theme; publishing copies the editable `Typebot` into a runtime-friendly `PublicTypebot`; the viewer app loads a published bot by public ID or custom domain; the bot engine starts or continues sessions, walks the graph, stores chat state/results/logs, and returns the next messages/input to the UI. The main code evidence is the builder provider tree [apps/builder/src/pages/_app.tsx](../../apps/builder/src/pages/_app.tsx:57), the publish copy into `PublicTypebot` [apps/builder/src/features/typebot/api/handlePublishTypebot.ts](../../apps/builder/src/features/typebot/api/handlePublishTypebot.ts:171), the viewer server-side resolver [apps/viewer/src/pages/[[...publicId]].tsx](../../apps/viewer/src/pages/[[...publicId]].tsx:28), the chat API routes [packages/bot-engine/src/api/router.ts](../../packages/bot-engine/src/api/router.ts:68), and the Prisma models [packages/prisma/postgresql/schema.prisma](../../packages/prisma/postgresql/schema.prisma:205).

## Top 10 Files To Read In Order

1. `package.json`  
Why now: establishes Bun, Nx, workspace scripts, postinstall, and dev command. Understand workspace scripts before reading app internals [package.json](../../package.json:1) [package.json](../../package.json:29). Explain after reading: how to install, generate Prisma, and run builder/viewer/workflows.

2. `apps/builder/src/pages/_app.tsx`  
Why now: shows the builder's global runtime shell. Understand provider order before tracing UI state [apps/builder/src/pages/_app.tsx](../../apps/builder/src/pages/_app.tsx:57). Explain after reading: why React Query, NextAuth, user, typebot, and workspace providers wrap every page.

3. `apps/builder/src/features/editor/components/EditorPage.tsx`  
Why now: shows how the editor screen composes header, graph, sidebars, preview, and variable drawer [apps/builder/src/features/editor/components/EditorPage.tsx](../../apps/builder/src/features/editor/components/EditorPage.tsx:30). Explain after reading: what renders only after `typebot` is loaded.

4. `apps/builder/src/features/editor/providers/TypebotProvider.tsx`  
Why now: this is the core editor state owner. Understand fetching, autosave, undo, conflict, and action composition [apps/builder/src/features/editor/providers/TypebotProvider.tsx](../../apps/builder/src/features/editor/providers/TypebotProvider.tsx:104). Explain after reading: how an edit becomes a saved typebot.

5. `apps/builder/src/features/graph/components/Graph.tsx`  
Why now: the visual builder is a graph canvas, not a form. Understand drag, selection, zoom, right panel, and graph element rendering [apps/builder/src/features/graph/components/Graph.tsx](../../apps/builder/src/features/graph/components/Graph.tsx:44). Explain after reading: how dropping a block creates a group.

6. `apps/builder/src/app/api/router.ts`  
Why now: shows the builder API map: typebot, results, workspace, billing, auth, chat preview, and integrations [apps/builder/src/app/api/router.ts](../../apps/builder/src/app/api/router.ts:58). Explain after reading: where a new backend feature should be registered.

7. `apps/builder/src/features/typebot/api/router.ts`  
Why now: shows the typed Typebot CRUD/publish contract in ORPC [apps/builder/src/features/typebot/api/router.ts](../../apps/builder/src/features/typebot/api/router.ts:59). Explain after reading: how input schemas, output schemas, route metadata, and handlers fit together.

8. `apps/viewer/src/pages/[[...publicId]].tsx`  
Why now: shows how a published bot becomes a public webpage [apps/viewer/src/pages/[[...publicId]].tsx](../../apps/viewer/src/pages/[[...publicId]].tsx:28). Explain after reading: the difference between viewer URL and custom-domain lookup.

9. `packages/bot-engine/src/api/handleStartChat.ts` and `handleContinueChat.ts`  
Why now: these are the runtime entry points for chat behavior [packages/bot-engine/src/api/handleStartChat.ts](../../packages/bot-engine/src/api/handleStartChat.ts:56) [packages/bot-engine/src/api/handleContinueChat.ts](../../packages/bot-engine/src/api/handleContinueChat.ts:30). Explain after reading: how a session begins and how a user reply advances it.

10. `packages/prisma/postgresql/schema.prisma`  
Why now: makes the durable domain visible: users, workspaces, typebots, public typebots, results, answers, logs, and chat sessions [packages/prisma/postgresql/schema.prisma](../../packages/prisma/postgresql/schema.prisma:44) [packages/prisma/postgresql/schema.prisma](../../packages/prisma/postgresql/schema.prisma:302). Explain after reading: which tables are editable design-time state and which are runtime state.

## Three Most Important Data Flows

1. Builder edit save: `_app` provides `TypebotProvider`; `TypebotProvider` fetches `getTypebot`, keeps `localTypebot`, autosaves through `updateTypebot`, and the handler validates access/conflicts/sanitization before Prisma update [apps/builder/src/pages/_app.tsx](../../apps/builder/src/pages/_app.tsx:57) [apps/builder/src/features/editor/providers/TypebotProvider.tsx](../../apps/builder/src/features/editor/providers/TypebotProvider.tsx:219) [apps/builder/src/features/typebot/api/handleUpdateTypebot.ts](../../apps/builder/src/features/typebot/api/handleUpdateTypebot.ts:63).

2. Publish flow: builder calls `publishTypebot`; the handler checks write permission, plan constraints, risk/trademark checks, then creates or updates `PublicTypebot` rows from parsed typebot JSON [apps/builder/src/features/typebot/api/router.ts](../../apps/builder/src/features/typebot/api/router.ts:138) [apps/builder/src/features/typebot/api/handlePublishTypebot.ts](../../apps/builder/src/features/typebot/api/handlePublishTypebot.ts:76) [apps/builder/src/features/typebot/api/handlePublishTypebot.ts](../../apps/builder/src/features/typebot/api/handlePublishTypebot.ts:171).

3. Public chat execution: viewer page resolves `PublicTypebot`, `TypebotPageV3` mounts `Standard`, public chat routes call `handleStartChat`/`handleContinueChat`, and `saveStateToDatabase` persists session/result changes [apps/viewer/src/pages/[[...publicId]].tsx](../../apps/viewer/src/pages/[[...publicId]].tsx:63) [apps/viewer/src/components/TypebotPageV3.tsx](../../apps/viewer/src/components/TypebotPageV3.tsx:70) [packages/bot-engine/src/api/router.ts](../../packages/bot-engine/src/api/router.ts:68) [packages/bot-engine/src/saveStateToDatabase.ts](../../packages/bot-engine/src/saveStateToDatabase.ts:26).

## Pre-Reading Checklist

1. Can I explain the difference between `Typebot` and `PublicTypebot` using schema lines [packages/prisma/postgresql/schema.prisma](../../packages/prisma/postgresql/schema.prisma:205) [packages/prisma/postgresql/schema.prisma](../../packages/prisma/postgresql/schema.prisma:266)?
2. Can I name the provider that owns editable typebot state [apps/builder/src/features/editor/providers/TypebotProvider.tsx](../../apps/builder/src/features/editor/providers/TypebotProvider.tsx:65)?
3. Can I identify where builder API routes are collected [apps/builder/src/app/api/router.ts](../../apps/builder/src/app/api/router.ts:58)?
4. Can I identify where viewer API routes are collected [apps/viewer/src/app/api/[[...rest]]/router.ts](../../apps/viewer/src/app/api/[[...rest]]/router.ts:62)?
5. Can I explain where auth enters builder API context [apps/builder/src/app/api/[[...rest]]/route.ts](../../apps/builder/src/app/api/[[...rest]]/route.ts:115)?
6. Can I explain where bearer auth enters viewer API context [apps/viewer/src/app/api/[[...rest]]/route.ts](../../apps/viewer/src/app/api/[[...rest]]/route.ts:93)?
7. Can I locate the chat start route [packages/bot-engine/src/api/router.ts](../../packages/bot-engine/src/api/router.ts:69)?
8. Can I locate the chat session table [packages/prisma/postgresql/schema.prisma](../../packages/prisma/postgresql/schema.prisma:418)?
9. Can I find the e2e test that is meant to prove public chat creates a result [apps/viewer/src/test/chat.spec.ts](../../apps/viewer/src/test/chat.spec.ts:89), and explain why its persistence assertion at line 115 (`expect(result).toBeDefined()` on a `findUnique` that returns `null` on a miss) cannot fail?
10. Can I name the local setup files [package.json](../../package.json:29) [.env.dev.example](../../.env.dev.example:1) (absent from this snapshot, see the junior guide's setup note) [docker-compose.dev.yml](../../docker-compose.dev.yml:1)?

## Red Flags Checklist

- A new UI feature bypasses `TypebotProvider` for editable typebot state [apps/builder/src/features/editor/providers/TypebotProvider.tsx](../../apps/builder/src/features/editor/providers/TypebotProvider.tsx:326).
- A backend handler writes `Typebot` JSON without Zod parsing or sanitization, unlike `handleUpdateTypebot` [apps/builder/src/features/typebot/api/handleUpdateTypebot.ts](../../apps/builder/src/features/typebot/api/handleUpdateTypebot.ts:148).
- A public runtime route returns raw logs without filtering like `handleStartChat` does [packages/bot-engine/src/api/handleStartChat.ts](../../packages/bot-engine/src/api/handleStartChat.ts:148).
- A protected route does not use authenticated/protected procedure middleware [packages/config/src/orpc/builder/middlewares.ts](../../packages/config/src/orpc/builder/middlewares.ts:47) [packages/config/src/orpc/viewer/middlewares.ts](../../packages/config/src/orpc/viewer/middlewares.ts:47).
- A database change forgets both PostgreSQL and test behavior around Prisma generation [packages/prisma/package.json](../../packages/prisma/package.json:21).
- A viewer change assumes only public IDs and ignores custom domains [apps/viewer/src/pages/[[...publicId]].tsx](../../apps/viewer/src/pages/[[...publicId]].tsx:60).
- A chat change forgets session expiry handling [packages/bot-engine/src/api/handleContinueChat.ts](../../packages/bot-engine/src/api/handleContinueChat.ts:50).
- A state change breaks undo/redo coordination with graph coordinates [apps/builder/src/features/editor/providers/TypebotProvider.tsx](../../apps/builder/src/features/editor/providers/TypebotProvider.tsx:165).
- A route handler throws generic errors instead of ORPC codes used by clients [apps/builder/src/features/typebot/api/handleUpdateTypebot.ts](../../apps/builder/src/features/typebot/api/handleUpdateTypebot.ts:103).

