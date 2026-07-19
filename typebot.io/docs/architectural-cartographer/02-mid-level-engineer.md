# Mid-Level Engineer Guide

## Architecture Diagram

```text
Browser: Builder UI
  -> apps/builder/src/pages/_app.tsx providers
  -> EditorPage / Graph / BlocksSideBar
  -> TypebotProvider local state + React Query ORPC client
  -> /api/orpc or /api REST bridge
  -> apps/builder/src/app/api/router.ts
  -> feature handler such as handleUpdateTypebot or handlePublishTypebot
  -> Prisma Typebot/PublicTypebot rows

Browser: Public Viewer
  -> apps/viewer/src/pages/[[...publicId]].tsx server-side lookup
  -> TypebotPageV3
  -> @typebot.io/react Standard embed
  -> /api/v1/typebots/{publicId}/startChat
  -> packages/bot-engine handleStartChat
  -> startSession / saveStateToDatabase
  -> Prisma ChatSession / Result / Answer / Log rows
```

The diagram follows the real app shell [apps/builder/src/pages/_app.tsx](../../apps/builder/src/pages/_app.tsx:57), editor composition [apps/builder/src/features/editor/components/EditorPage.tsx](../../apps/builder/src/features/editor/components/EditorPage.tsx:30), builder route registry [apps/builder/src/app/api/router.ts](../../apps/builder/src/app/api/router.ts:58), viewer page resolver [apps/viewer/src/pages/[[...publicId]].tsx](../../apps/viewer/src/pages/[[...publicId]].tsx:28), chat routes [packages/bot-engine/src/api/router.ts](../../packages/bot-engine/src/api/router.ts:68), and database models [packages/prisma/postgresql/schema.prisma](../../packages/prisma/postgresql/schema.prisma:302).

## TypeScript Type System Deep Dive

Typebot uses TypeScript as a design-time helper and Zod as a runtime contract. The important pattern is "database JSON is not trusted until parsed." The `Typebot` Prisma model stores `groups`, `events`, `variables`, `edges`, `theme`, and `settings` as JSON-ish columns [packages/prisma/postgresql/schema.prisma](../../packages/prisma/postgresql/schema.prisma:205). The app then parses those columns through `typebotSchema`, which preprocesses and discriminates on `version` [packages/typebot/src/schemas/typebot.ts](../../packages/typebot/src/schemas/typebot.ts:72).

```ts
// packages/typebot/src/schemas/typebot.ts lines 65-75
export const typebotV6Schema = typebotV5Schema.extend({
  version: z.enum(typebotV6Versions), // narrows version to known V6 strings
  groups: z.array(groupV6Schema), // graph groups are validated, not assumed
  events: z.tuple([startEventSchema]).rest(draggableEventSchema), // one start event, then optional draggable events
});

export const typebotSchema = z.preprocess(
  preprocessTypebot, // compatibility cleanup before validation
  z.discriminatedUnion("version", [typebotV6Schema, typebotV5Schema]),
);
```

The chat API repeats this pattern for messages. A string is accepted for convenience, preprocessed into a text message, then parsed as a discriminated union [packages/chat-api/src/schemas.ts](../../packages/chat-api/src/schemas.ts:59).

## State Management Deep Dive

The main editable state lives in `TypebotProvider`, not in the graph component. `TypebotProvider` fetches remote state, creates a local undoable copy, saves through mutation, and exposes action helpers [apps/builder/src/features/editor/providers/TypebotProvider.tsx](../../apps/builder/src/features/editor/providers/TypebotProvider.tsx:93).

```tsx
// apps/builder/src/features/editor/providers/TypebotProvider.tsx lines 165-190
const [
  localTypebot,
  { redo, undo, flush, canRedo, canUndo, set: setLocalTypebot, setUpdateDate },
] = useUndo<TypebotV6>(undefined, {
  isReadOnly, // read/guest users cannot mutate history
  onUndo: (t) => {
    setElementsCoordinates({ groups: t.groups, events: t.events }); // graph store follows typebot history
  },
  onRedo: (t) => {
    setElementsCoordinates({ groups: t.groups, events: t.events }); // redo also syncs graph coordinates
  },
});
```

The graph has its own narrower Zustand store for selection and coordinates. This keeps transient canvas behavior out of the durable typebot object [apps/builder/src/features/graph/hooks/useSelectionStore.ts](../../apps/builder/src/features/graph/hooks/useSelectionStore.ts:45).

## API Contract Map

- Builder app HTTP adapter: `/api/*` handled by `OpenAPIHandler(appRouter)` with NextAuth or bearer-token context [apps/builder/src/app/api/[[...rest]]/route.ts](../../apps/builder/src/app/api/[[...rest]]/route.ts:25) [apps/builder/src/app/api/[[...rest]]/route.ts](../../apps/builder/src/app/api/[[...rest]]/route.ts:115).
- Builder ORPC router: aggregates typebot, workspace, results, theme, folders, auth, billing, chat preview, and integrations [apps/builder/src/app/api/router.ts](../../apps/builder/src/app/api/router.ts:58).
- Typebot router: declares create/get/update/delete/list/publish/unpublish/import routes with Zod input/output contracts [apps/builder/src/features/typebot/api/router.ts](../../apps/builder/src/features/typebot/api/router.ts:59).
- Viewer app HTTP adapter: `/api/*` handled by `OpenAPIHandler(appRouter)` with CORS and bearer-token context [apps/viewer/src/app/api/[[...rest]]/route.ts](../../apps/viewer/src/app/api/[[...rest]]/route.ts:23).
- Viewer router: exposes public chat, file input, health, automation endpoints, webhook, and WhatsApp runtime routers [apps/viewer/src/app/api/[[...rest]]/router.ts](../../apps/viewer/src/app/api/[[...rest]]/router.ts:62).
- Chat router: exposes live start/continue, preview start, session update, save logs, and deprecated sendMessage endpoints [packages/bot-engine/src/api/router.ts](../../packages/bot-engine/src/api/router.ts:68).

## Component Interaction Map

`_app` provides global contexts; `EditorPage` consumes `useTypebot` and `useWorkspace`; `EditorPage` mounts `GraphDndProvider`, `GraphProvider`, `Graph`, `RightPanel`, and `BlocksSideBar`; `Graph` consumes `useTypebot`, `useUser`, `useGraph`, `useBlockDnd`, `useSelectionStore`, and `useRightPanel` [apps/builder/src/pages/_app.tsx](../../apps/builder/src/pages/_app.tsx:57) [apps/builder/src/features/editor/components/EditorPage.tsx](../../apps/builder/src/features/editor/components/EditorPage.tsx:19) [apps/builder/src/features/graph/components/Graph.tsx](../../apps/builder/src/features/graph/components/Graph.tsx:59).

The right panel is URL-backed state through `nuqs`, so opening preview/variables is shareable in the query string [apps/builder/src/hooks/useRightPanel.ts](../../apps/builder/src/hooks/useRightPanel.ts:1).

## Full-Stack Feature Trace: Public Chat Start

1. A published bot page is requested. The viewer SSR page calculates host/protocol, distinguishes viewer URL vs custom domain, and loads the published typebot from Prisma [apps/viewer/src/pages/[[...publicId]].tsx](../../apps/viewer/src/pages/[[...publicId]].tsx:28) [apps/viewer/src/pages/[[...publicId]].tsx](../../apps/viewer/src/pages/[[...publicId]].tsx:113).
2. The page renders `TypebotPageV3`, which mounts `Standard` with `typebot`, `font`, `apiHost`, and `onInit` query cleanup [apps/viewer/src/components/TypebotPageV3.tsx](../../apps/viewer/src/components/TypebotPageV3.tsx:51).
3. The runtime API route is `/api/v1/typebots/{publicId}/startChat`, declared as a public ORPC route [packages/bot-engine/src/api/router.ts](../../packages/bot-engine/src/api/router.ts:68).
4. `handleStartChat` creates a session ID, wraps execution in `withSessionStore`, calls `startSession`, checks origin, saves session/result state, and returns messages/input/progress [packages/bot-engine/src/api/handleStartChat.ts](../../packages/bot-engine/src/api/handleStartChat.ts:71).
5. `startSession` loads either preview typebot or public typebot, rejects missing/archived/quarantined/closed bots, parses through `startTypebotSchema`, initializes result/session state, and starts the bot flow [packages/bot-engine/src/startSession.ts](../../packages/bot-engine/src/startSession.ts:86) [packages/bot-engine/src/startSession.ts](../../packages/bot-engine/src/startSession.ts:344).
6. `saveStateToDatabase` upserts a new `ChatSession`, then upserts a `Result` when a result ID exists [packages/bot-engine/src/saveStateToDatabase.ts](../../packages/bot-engine/src/saveStateToDatabase.ts:62) [packages/bot-engine/src/saveStateToDatabase.ts](../../packages/bot-engine/src/saveStateToDatabase.ts:77).
7. The test proves this flow: public start returns a result ID, Prisma can find that result, and the response contains expected messages/input [apps/viewer/src/test/chat.spec.ts](../../apps/viewer/src/test/chat.spec.ts:89).

## Diff Reading Exercise

Hypothetical change: "Add a new `archivedReason` field to typebots and expose it in the builder editor."

Read the diff in this order:

1. Database: verify the field exists in Prisma near `Typebot` and migration/generate scripts are accounted for [packages/prisma/postgresql/schema.prisma](../../packages/prisma/postgresql/schema.prisma:205) [packages/prisma/package.json](../../packages/prisma/package.json:21).
2. Schema: verify `typebotV5Schema`/`typebotV6Schema` parse it if it travels through app JSON contracts [packages/typebot/src/schemas/typebot.ts](../../packages/typebot/src/schemas/typebot.ts:32).
3. API: verify get/update route outputs/inputs include it only if the UI needs it [apps/builder/src/features/typebot/api/router.ts](../../apps/builder/src/features/typebot/api/router.ts:70).
4. Handler: verify update authorization/conflict behavior remains intact [apps/builder/src/features/typebot/api/handleUpdateTypebot.ts](../../apps/builder/src/features/typebot/api/handleUpdateTypebot.ts:103).
5. UI: verify `TypebotProvider` local state saves it and does not break equality/autosave [apps/builder/src/features/editor/providers/TypebotProvider.tsx](../../apps/builder/src/features/editor/providers/TypebotProvider.tsx:219).

## Non-Obvious Patterns

- Thin pages, fat feature modules: the edit page is tiny because `EditorPage` and providers carry behavior [apps/builder/src/pages/typebots/[typebotId]/edit.tsx](../../apps/builder/src/pages/typebots/[typebotId]/edit.tsx:1).
- Runtime schemas at boundaries: database JSON and external request inputs are parsed every time they cross trust boundaries [packages/typebot/src/schemas/typebot.ts](../../packages/typebot/src/schemas/typebot.ts:72) [packages/chat-session/src/queries/getSession.ts](../../packages/chat-session/src/queries/getSession.ts:12).
- Published copy model: live runtime uses `PublicTypebot` instead of reading mutable draft `Typebot`, which protects visitors from unsaved draft changes [apps/builder/src/features/typebot/api/handlePublishTypebot.ts](../../apps/builder/src/features/typebot/api/handlePublishTypebot.ts:171).
- Separate builder/viewer API surfaces: builder routes use NextAuth or bearer token; viewer routes focus on CORS and public chat/bearer automation APIs [apps/builder/src/app/api/[[...rest]]/route.ts](../../apps/builder/src/app/api/[[...rest]]/route.ts:115) [apps/viewer/src/app/api/[[...rest]]/route.ts](../../apps/viewer/src/app/api/[[...rest]]/route.ts:23).

## Mid-Level Socratic Checkpoint

Questions:

1. Why does publish copy `Typebot` into `PublicTypebot` instead of serving the draft directly?
2. Which state belongs in `TypebotProvider`, and which belongs in `useSelectionStore`?
3. What are the two auth sources accepted by the builder API adapter?
4. Where does the runtime check allowed origins?
5. Why is `updatedAt` used in `handleUpdateTypebot`?
6. What makes `messageSchema` more flexible than a plain object schema?
7. Which files would you inspect if public chat starts returning no result ID?
8. What is the difference between preview chat and live chat in the router?

How to self-grade:

- Strong answers cite exact files and line ranges.
- Strong answers describe ownership: UI shell, state provider, route contract, handler, database.
- Strong answers identify a failure symptom and the likely boundary where it occurs.
- Strong answers explain at least one tradeoff, such as published-copy safety vs duplication.

