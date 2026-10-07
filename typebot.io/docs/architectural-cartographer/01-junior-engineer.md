# Junior Engineer Guide

## Setup And Run

This repo uses Bun workspaces (`packageManager: bun@1.3.9`, `package.json:67`), Nx targets, Node `24.x` (`:69`), and a postinstall that compiles env code and generates Prisma artifacts [package.json](../../package.json:1) [package.json](../../package.json:29). The reconstructed local path is below. It was inferred from the scripts and the contributor guide; none of it was run while these docs were written:

```bash
bun install
cp .env.dev.example .env
bun run start-docker-compose-dev
bunx nx db:push prisma
bun run dev
```

Why these commands: `.env.dev.example` points the builder to `http://localhost:3000`, the viewer to `http://localhost:3001`, PostgreSQL to localhost, MinIO to localhost, and PartyKit to localhost [ .env.dev.example](../../.env.dev.example:1). (Snapshot note: `.env.dev.example` is not in this study snapshot: the import's root `.gitignore` drops `.env*` files except `.env.example`. Read it in the upstream repo; `apps/docs/contribute/guides/local-installation.mdx:27` is the in-snapshot instruction to copy it. The URLs above were recorded from the upstream file and could not be re-checked here.) Docker Compose starts PostgreSQL (`typebot-db`), MinIO plus a one-shot `createbuckets` job, Redis, and Grafana [docker-compose.dev.yml](../../docker-compose.dev.yml:1). `start-docker-compose-dev` is `docker compose -f docker-compose.dev.yml up` with **no `-d`** (`package.json:38`), so it holds the terminal: run it in its own terminal (or add `-d` yourself) before `db:push` and `dev`. The root dev script runs Nx dev/watch targets for builder, viewer, and workflows [package.json](../../package.json:29). The Prisma package exposes `db:generate`, `db:push`, migrations, and reset scripts [packages/prisma/package.json](../../packages/prisma/package.json:21).

Seed data: I found test database helpers and imports in Playwright tests, but no single documented "seed local dev data" command in the root scripts [apps/viewer/src/test/chat.spec.ts](../../apps/viewer/src/test/chat.spec.ts:14) [package.json](../../package.json:29). For first learning, create data through the builder UI after login, or adapt test import helpers only in a disposable database.

## Folder Orientation

- `apps/builder`: visual flow editor on port 3000; it contains pages, app API routes, feature modules, hooks, and UI helpers [apps/builder/package.json](../../apps/builder/package.json:1).
- `apps/viewer`: runtime public bot viewer on port 3001; it contains the public page resolver, chat API route adapter, and Playwright runtime tests [apps/viewer/package.json](../../apps/viewer/package.json:7).
- `apps/workflows`: Effect/Bun workflow server with RPC, auth middleware, workflow layers, Prisma layer, S3/email/Redis layers, and `/healthz` [apps/workflows/src/index.ts](../../apps/workflows/src/index.ts:50).
- `packages/bot-engine`: chat execution routes and runtime logic; its router declares start/continue/save log routes [packages/bot-engine/src/api/router.ts](../../packages/bot-engine/src/api/router.ts:68).
- `packages/prisma`: Prisma client wrapper, schema, migrations, and database scripts [packages/prisma/package.json](../../packages/prisma/package.json:21).
- `packages/typebot`, `packages/chat-api`, `packages/chat-session`: shared schemas/types for editable typebot data, API messages, and persisted session state [packages/typebot/src/schemas/typebot.ts](../../packages/typebot/src/schemas/typebot.ts:32) [packages/chat-api/src/schemas.ts](../../packages/chat-api/src/schemas.ts:33).

One level deeper:

- Builder frontend: `features/editor` owns editor composition and editable typebot context [apps/builder/src/features/editor/components/EditorPage.tsx](../../apps/builder/src/features/editor/components/EditorPage.tsx:19); `features/graph` owns canvas interaction and selection state [apps/builder/src/features/graph/components/Graph.tsx](../../apps/builder/src/features/graph/components/Graph.tsx:44); `features/typebot/api` owns Typebot CRUD/publish handlers [apps/builder/src/features/typebot/api/router.ts](../../apps/builder/src/features/typebot/api/router.ts:59).
- Backend/runtime: `apps/builder/src/app/api` adapts builder ORPC to HTTP [apps/builder/src/app/api/[[...rest]]/route.ts](../../apps/builder/src/app/api/[[...rest]]/route.ts:25); `apps/viewer/src/app/api` adapts public runtime ORPC to HTTP with CORS [apps/viewer/src/app/api/[[...rest]]/route.ts](../../apps/viewer/src/app/api/[[...rest]]/route.ts:23); `packages/bot-engine/src/api` owns chat API handlers [packages/bot-engine/src/api/handleStartChat.ts](../../packages/bot-engine/src/api/handleStartChat.ts:56).

## Frontend Entry Point

```tsx
// apps/builder/src/pages/_app.tsx lines 57-79
return (
  <TolgeeProvider tolgee={ssrTolgee}> // app-wide translations
    <NuqsAdapter> // URL query state hooks such as useRightPanel
      <ThemeProvider attribute="class"> // light/dark/system theme
        <TooltipProvider>
          <QueryClientProvider client={queryClient}> // React Query cache
            <SessionProvider session={pageProps.session}> // NextAuth session
              <UserProvider> // current Typebot user
                <TypebotProvider typebotId={typebotId}> // editable bot state
                  <WorkspaceProvider typebotId={typebotId}> // workspace/plan state
                    <Component {...pageProps} /> // the actual page
```

The provider order matters because editor pages call hooks that assume query, session, user, typebot, and workspace context already exist [apps/builder/src/pages/_app.tsx](../../apps/builder/src/pages/_app.tsx:57).

## Backend Entry Points

```ts
// apps/builder/src/app/api/[[...rest]]/route.ts lines 115-129
const { response } = await handler.handle(resolvedRequest, {
  prefix: "/api", // all routes are mounted below /api
  context: createContext({
    authenticate: async () => {
      const user =
        (await auth())?.user || // browser session auth
        (await authenticateWithBearerToken(resolvedRequest)); // API token auth
      if (!user) return null;
      return {
        id: UserId.makeUnsafe(user.id), // domain typed user id
        email: user.email,
        groupTitlesAutoGeneration: user.groupTitlesAutoGeneration,
      };
    },
  }),
});
```

The builder API route is a catch-all HTTP adapter around `appRouter`; it also logs server requests after a response or error [apps/builder/src/app/api/[[...rest]]/route.ts](../../apps/builder/src/app/api/[[...rest]]/route.ts:101). The viewer API route does the same pattern but adds CORS and bearer auth for public/runtime API clients [apps/viewer/src/app/api/[[...rest]]/route.ts](../../apps/viewer/src/app/api/[[...rest]]/route.ts:23).

## TypeScript Orientation

- Zod schemas define runtime-safe TypeScript contracts. `typebotSchema` preprocesses data, then uses a discriminated union on `version` to parse V5/V6 typebots [packages/typebot/src/schemas/typebot.ts](../../packages/typebot/src/schemas/typebot.ts:72).
- API input/output contracts are declared near routes. `getTypebot` declares route metadata, input schema, output object, and handler in one chain [apps/builder/src/features/typebot/api/router.ts](../../apps/builder/src/features/typebot/api/router.ts:70).
- Client code consumes the typed router through `createTanstackQueryUtils`, so `orpc.typebot.getTypebot.queryOptions` is generated from the server router type [apps/builder/src/lib/queryClient.ts](../../apps/builder/src/lib/queryClient.ts:69).

## React Component Anatomies

### Simple Component: NotFoundPage

```tsx
// apps/builder/src/components/NotFoundPage.tsx lines 7-18
export const NotFoundPage = ({ resourceName }: Props) => {
  return (
    <div className="flex justify-center items-center w-full h-screen">
      <div className="flex flex-col items-center gap-6">
        <p className="text-xl">{resourceName} not found.</p> // prop drives text
        <ButtonLink href="/typebots"> // escape hatch back to dashboard
          <ArrowLeft01Icon />
          Dashboard
        </ButtonLink>
```

This is a good first component because props are small, rendering is direct, and the domain is clear: if a typebot lookup fails, the user goes back to the dashboard [apps/builder/src/components/NotFoundPage.tsx](../../apps/builder/src/components/NotFoundPage.tsx:7).

### Medium Component: EditorPage

```tsx
// apps/builder/src/features/editor/components/EditorPage.tsx lines 19-65
export const EditorPage = () => {
  const { typebot, currentUserMode } = useTypebot(); // editable bot context
  const { workspace } = useWorkspace(); // plan/verification context
  const editorContainerRef = useRef<HTMLDivElement>(null);

  return (
    <EditorProvider>
      <TypebotHeader />
      {typebot ? (
        <GraphDndProvider>
          <GraphProvider isReadOnly={currentUserMode === "read" || currentUserMode === "guest"}>
            <Graph typebot={typebot} editorContainerRef={editorContainerRef} />
            <RightPanel />
          </GraphProvider>
          {currentUserMode === "write" && <BlocksSideBar />} // edit-only tools
```

`EditorPage` teaches composition: it does not edit blocks itself; it wires contexts and delegates to graph/sidebar/drawer components [apps/builder/src/features/editor/components/EditorPage.tsx](../../apps/builder/src/features/editor/components/EditorPage.tsx:30).

### Complex Component: Graph

```tsx
// apps/builder/src/features/graph/components/Graph.tsx lines 154-187
const handleMouseUp = (e: MouseEvent) => {
  if (!typebot) return; // no graph without loaded bot
  if (draggedItem) setDraggedItem(undefined);
  if (!draggedBlock && !draggedBlockType && !draggedEventType) return;

  const coordinates = projectMouse({ x: e.clientX, y: e.clientY }, graphPosition); // screen -> graph coordinates
  const id = createId(); // new graph element id
  updateElementCoordinates(id, coordinates); // selection store remembers position

  if (draggedEventType) {
    createEvent({ id, type: draggedEventType, graphCoordinates: coordinates }); // event node path
    setOpenedNodeId(id);
  } else {
    const newBlockId = createGroup({ id, ...coordinates, block: draggedBlock ?? draggedBlockType, indices: { groupIndex: typebot.groups.length, blockIndex: 0 } }); // block group path
```

The graph is like a chatbot floor plan: dropping a block creates a room in the conversation, and edges become doors between rooms. The component coordinates drag state, graph coordinates, created events/groups, and opening settings [apps/builder/src/features/graph/components/Graph.tsx](../../apps/builder/src/features/graph/components/Graph.tsx:154).

## Backend Route Anatomies

### Simple Route: Health

```ts
// apps/builder/src/app/api/router.ts lines 32-35
const healthz = publicProcedure.handler(async () => ({
  status: "ok",
  timestamp: new Date().toISOString(),
}));
```

This route is tiny: no input, no auth, predictable output [apps/builder/src/app/api/router.ts](../../apps/builder/src/app/api/router.ts:32).

### Typebot Get Route

```ts
// apps/builder/src/features/typebot/api/router.ts lines 70-84
const getTypebot = publicProcedureWithOptionalUser
  .route({ method: "GET", path: "/v1/typebots/{typebotId}" }) // HTTP contract
  .input(getTypebotInputSchema) // request validation
  .output(z.object({
    typebot: typebotSchema, // parsed domain object
    currentUserMode: z.enum(["guest", "read", "write"]), // permission result
  }))
  .handler(handleGetTypebot);
```

The handler fetches Prisma data, checks read permission, optionally migrates old typebot shapes, updates migrated data, and returns access mode [apps/builder/src/features/typebot/api/handleGetTypebot.ts](../../apps/builder/src/features/typebot/api/handleGetTypebot.ts:37).

### Chat Start Route

```ts
// packages/bot-engine/src/api/handleStartChat.ts lines 71-97
const sessionId = createId(); // one chat session per runtime conversation
return withSessionStore(sessionId, async (sessionStore) => {
  const { typebot, messages, input, resultId, newSessionState } = await startSession({
    version: 2,
    sessionStore,
    startParams: {
      type: "live", // public published bot
      publicId,
      message,
      prefilledVariables,
      textBubbleContentFormat,
    },
  });
```

This is the runtime doorway: a public ID becomes session state, messages, a current input, optional result ID, and saved database state [packages/bot-engine/src/api/handleStartChat.ts](../../packages/bot-engine/src/api/handleStartChat.ts:71).

## Domain Glossary

- Typebot: editable chatbot design stored in the `Typebot` table with graph JSON for groups, events, variables, edges, theme, and settings [packages/prisma/postgresql/schema.prisma](../../packages/prisma/postgresql/schema.prisma:205).
- PublicTypebot: published runtime copy of a Typebot, linked one-to-one by `typebotId` [packages/prisma/postgresql/schema.prisma](../../packages/prisma/postgresql/schema.prisma:266).
- Workspace: account/team container for members, typebots, domains, credentials, folders, plan, suspension, and spaces [packages/prisma/postgresql/schema.prisma](../../packages/prisma/postgresql/schema.prisma:80).
- Group: a graph node containing blocks; Typebot V6 uses `groupV6Schema` inside the typebot schema [packages/typebot/src/schemas/typebot.ts](../../packages/typebot/src/schemas/typebot.ts:65).
- Event: a start or draggable trigger node; Typebot V6 requires a start event tuple followed by draggable events [packages/typebot/src/schemas/typebot.ts](../../packages/typebot/src/schemas/typebot.ts:65).
- Edge: graph connection between sources and targets, stored in `Typebot.edges` and parsed during publish [packages/prisma/postgresql/schema.prisma](../../packages/prisma/postgresql/schema.prisma:216) [apps/builder/src/features/typebot/api/handlePublishTypebot.ts](../../apps/builder/src/features/typebot/api/handlePublishTypebot.ts:179).
- Result: durable chat outcome with answers, logs, visited edges, variable history, and completion state [packages/prisma/postgresql/schema.prisma](../../packages/prisma/postgresql/schema.prisma:302).
- ChatSession: persisted in-progress runtime state for a conversation [packages/prisma/postgresql/schema.prisma](../../packages/prisma/postgresql/schema.prisma:418).

## Junior Socratic Checkpoint

Questions:

1. Why is the edit page only four lines?
2. What does `TypebotProvider` own that `EditorPage` does not?
3. Where does a public chat request enter the backend?
4. What is the difference between `Typebot` and `PublicTypebot`?
5. Why does the code parse JSON database fields with Zod?
6. What happens when a user answers a chat input?
7. Which local services does Docker Compose provide?

How to self-grade:

- Strong answers cite the route/component/provider file and line range.
- Strong answers distinguish design-time builder state from runtime viewer state.
- Strong answers mention validation boundaries: Zod schemas, auth middleware, and Prisma persistence.
- Strong answers describe the user-visible effect, not just the function name.

