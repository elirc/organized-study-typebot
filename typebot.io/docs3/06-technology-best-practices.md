# Technology Best Practices and Real Code Examples

## Overview

This document teaches the main technologies in this repo through real code examples. Covered technologies: Bun/Nx, Next.js, React, TypeScript with Zod, ORPC with TanStack Query, NextAuth, Prisma, Zustand, Effect, Playwright, and Docker Compose.

## Technology 1: Bun and Nx

### Where It Is Used

Root workspace scripts and package orchestration live in `package.json`; app-specific Nx targets live inside app `package.json` files [package.json](../package.json:1) [apps/builder/package.json](../apps/builder/package.json:7) [apps/viewer/package.json](../apps/viewer/package.json:7).

### Important Files

- `package.json` for root scripts, workspaces, Node/Bun versions [package.json](../package.json:1).
- `apps/builder/package.json` for builder typecheck/test targets [apps/builder/package.json](../apps/builder/package.json:19).
- `apps/viewer/package.json` for viewer dev/test targets [apps/viewer/package.json](../apps/viewer/package.json:7).
- `packages/prisma/package.json` for database generation/migration scripts [packages/prisma/package.json](../packages/prisma/package.json:21).

### Best-Practice Example 1

The root dev command runs builder, viewer, and workflows through Nx instead of hand-starting each service [package.json](../package.json:21).

```json
// package.json lines 21-24
"postinstall": "cd packages/env && bun run compile && nx db:generate prisma", // generated code after install
"dev": "nx run-many --configuration=development -t dev,watch-deps -p builder,viewer,workflows" // coordinated dev services
```

### Why This Pattern Matters

Nx gives one command surface for a multi-app workspace. Generated Prisma/env artifacts happen after install, and app dev targets can depend on shared package builds [apps/viewer/package.json](../apps/viewer/package.json:9).

### What Junior Developers Might Miss

A junior might run raw `tsc` or start only one app. This repo expects Nx targets and workspace-aware dependency builds [apps/builder/package.json](../apps/builder/package.json:19).

### What Mid-Level/Senior Engineers Should Notice

The scripts reveal architecture: builder, viewer, and workflows are the main runtime surfaces; Prisma generation is part of install; database scripts are isolated to `packages/prisma` [packages/prisma/package.json](../packages/prisma/package.json:21).

### How to Reuse This Pattern

For a new app/package, add an Nx target in that package's `package.json`, make it depend on upstream typecheck/build targets when needed, and call it through `bunx nx`.

### Anti-Patterns to Avoid

- Running plain `tsc` outside Nx for repo-wide checks.
- Adding root scripts that bypass package ownership.
- Forgetting generated Prisma/env steps after schema changes.

### Interview Talking Points

- "The repo uses Bun workspaces and Nx targets to coordinate multiple Next apps and a workflow service."
- "Prisma generation is part of postinstall, which keeps generated client code aligned with schema."
- "App-level Nx targets keep builder/viewer scripts close to the app they run."

### Practice Tasks

- Run `bunx nx typecheck builder` and trace which package target owns it.
- Add a harmless script to a package `package.json` and run it through Nx.
- Read `packages/prisma/package.json` and explain each database script.

## Technology 2: Next.js

### Where It Is Used

The builder and viewer are Next.js apps. Builder uses Pages Router for many pages plus App Router API routes; viewer uses a Pages Router catch-all page and App Router API routes [apps/builder/src/pages/_app.tsx](../apps/builder/src/pages/_app.tsx:28) [apps/viewer/src/pages/[[...publicId]].tsx](../apps/viewer/src/pages/[[...publicId]].tsx:28) [apps/viewer/src/app/api/[[...rest]]/route.ts](../apps/viewer/src/app/api/[[...rest]]/route.ts:78).

### Important Files

- `apps/builder/src/pages/_app.tsx`.
- `apps/builder/src/pages/typebots/[typebotId]/edit.tsx`.
- `apps/builder/src/app/api/[[...rest]]/route.ts`.
- `apps/viewer/src/pages/[[...publicId]].tsx`.
- `apps/viewer/src/app/api/[[...rest]]/route.ts`.

### Best-Practice Example 1

The builder edit route is a thin page that delegates to a feature component [apps/builder/src/pages/typebots/[typebotId]/edit.tsx](../apps/builder/src/pages/typebots/[typebotId]/edit.tsx:1).

```tsx
// apps/builder/src/pages/typebots/[typebotId]/edit.tsx lines 1-5
import { EditorPage } from "@/features/editor/components/EditorPage"; // feature owns behavior
export default function Page() {
  return <EditorPage />; // route stays small
}
```

### Why This Pattern Matters

Thin route files reduce framework coupling and make feature code easier to locate, test, and reuse.

### What Junior Developers Might Miss

They might search page files for logic and think the app is empty. The real editor composition is in `EditorPage` [apps/builder/src/features/editor/components/EditorPage.tsx](../apps/builder/src/features/editor/components/EditorPage.tsx:19).

### What Mid-Level/Senior Engineers Should Notice

The viewer SSR page does real domain routing: it distinguishes viewer-host public IDs from custom domains before rendering [apps/viewer/src/pages/[[...publicId]].tsx](../apps/viewer/src/pages/[[...publicId]].tsx:60).

### How to Reuse This Pattern

Create route files that delegate quickly to feature modules. Put data ownership, component composition, and business rules in feature folders or packages.

### Anti-Patterns to Avoid

- Putting large editor logic directly in `pages/*`.
- Duplicating public ID and custom-domain lookup logic in multiple pages.
- Adding new API endpoints outside the ORPC route adapter pattern.

### Interview Talking Points

- "The project uses Next.js both for page rendering and API route adapters."
- "Page files often delegate to feature modules, which keeps routing separate from product behavior."
- "The viewer page uses SSR to resolve public bot identity before mounting the chat embed."

### Practice Tasks

- Trace `/typebots/[typebotId]/edit` from page file to graph rendering.
- Trace viewer root `/` vs public bot path behavior.
- Add a tiny page that delegates to a feature component.

## Technology 3: React

### Where It Is Used

React powers builder editor UI and viewer shell components [apps/builder/src/features/editor/components/EditorPage.tsx](../apps/builder/src/features/editor/components/EditorPage.tsx:19) [apps/builder/src/features/graph/components/Graph.tsx](../apps/builder/src/features/graph/components/Graph.tsx:44) [apps/viewer/src/components/TypebotPageV3.tsx](../apps/viewer/src/components/TypebotPageV3.tsx:21).

### Important Files

- `apps/builder/src/pages/_app.tsx`.
- `apps/builder/src/features/editor/components/EditorPage.tsx`.
- `apps/builder/src/features/graph/components/Graph.tsx`.
- `apps/builder/src/features/editor/components/BlockCard.tsx`.

### Best-Practice Example 1

`EditorPage` composes providers and tool surfaces without owning every behavior [apps/builder/src/features/editor/components/EditorPage.tsx](../apps/builder/src/features/editor/components/EditorPage.tsx:30).

```tsx
// lines 48-65
{typebot ? (
  <GraphDndProvider> // drag/drop context
    <GraphProvider isReadOnly={currentUserMode === "read" || currentUserMode === "guest"}> // graph policy
      <Graph typebot={typebot} editorContainerRef={editorContainerRef} /> // canvas
      <RightPanel /> // preview or variables
    </GraphProvider>
    {currentUserMode === "write" && <BlocksSideBar />} // permissions drive UI
  </GraphDndProvider>
) : <LoaderCircleIcon className="animate-spin" />}
```

### Why This Pattern Matters

The component reads as product composition: loaded bot -> graph/editor tools; not loaded -> spinner.

### What Junior Developers Might Miss

`EditorPage` is not "just UI"; it enforces permission-driven composition by hiding the block sidebar for non-write users [apps/builder/src/features/editor/components/EditorPage.tsx](../apps/builder/src/features/editor/components/EditorPage.tsx:64).

### What Mid-Level/Senior Engineers Should Notice

The complex `Graph` component uses refs, gesture handling, memoized transforms, debounced global state, and zustand selectors to keep canvas interaction responsive [apps/builder/src/features/graph/components/Graph.tsx](../apps/builder/src/features/graph/components/Graph.tsx:124).

### How to Reuse This Pattern

For a new editor panel, add a context-backed or URL-backed state owner, compose it into `EditorPage` or `RightPanel`, and keep the graph component focused on canvas interactions.

### Anti-Patterns to Avoid

- Fetching typebot data inside child components when `TypebotProvider` already owns it.
- Duplicating permission checks with different logic.
- Storing transient mouse state in durable typebot data.

### Interview Talking Points

- "The builder composes small UI surfaces around a central TypebotProvider."
- "The graph canvas keeps heavy interaction state localized and uses transforms for movement."
- "Permissions affect composition, not just disabled buttons."

### Practice Tasks

- Add a compact read-only badge using `currentUserMode`.
- Trace how `RightPanel` selects preview vs variables.
- Add a tooltip-only toolbar button without changing graph state.

## Technology 4: TypeScript and Zod

### Where It Is Used

Zod schemas define Typebot, chat API messages, route inputs/outputs, and session state parsing [packages/typebot/src/schemas/typebot.ts](../packages/typebot/src/schemas/typebot.ts:32) [packages/chat-api/src/schemas.ts](../packages/chat-api/src/schemas.ts:33) [apps/builder/src/features/typebot/api/router.ts](../apps/builder/src/features/typebot/api/router.ts:70) [packages/chat-session/src/queries/getSession.ts](../packages/chat-session/src/queries/getSession.ts:12).

### Important Files

- `packages/typebot/src/schemas/typebot.ts`.
- `packages/chat-api/src/schemas.ts`.
- `apps/builder/src/features/typebot/api/router.ts`.
- `apps/builder/src/features/typebot/api/handleUpdateTypebot.ts`.

### Best-Practice Example 1

The Typebot schema handles old and current versions with a discriminated union [packages/typebot/src/schemas/typebot.ts](../packages/typebot/src/schemas/typebot.ts:65).

```ts
// lines 65-75
export const typebotV6Schema = typebotV5Schema.extend({
  version: z.enum(typebotV6Versions), // known version values
  groups: z.array(groupV6Schema), // validates graph groups
  events: z.tuple([startEventSchema]).rest(draggableEventSchema), // validates event shape
});
export const typebotSchema = z.preprocess(preprocessTypebot, z.discriminatedUnion("version", [typebotV6Schema, typebotV5Schema]));
```

### Why This Pattern Matters

The database stores many Typebot fields as JSON, so runtime parsing is necessary before the app trusts shape or version [packages/prisma/postgresql/schema.prisma](../packages/prisma/postgresql/schema.prisma:205).

### What Junior Developers Might Miss

TypeScript alone cannot validate Prisma JSON at runtime. Zod is the real guard when data enters the app.

### What Mid-Level/Senior Engineers Should Notice

Schema evolution is explicit. Supporting V5 and V6 lets production data migrate safely over time [packages/typebot/src/schemas/typebot.ts](../packages/typebot/src/schemas/typebot.ts:32).

### How to Reuse This Pattern

When adding a field that crosses API/database boundaries, add it to the relevant Zod schema, infer the TypeScript type from the schema, and parse before writing or returning.

### Anti-Patterns to Avoid

- Adding fields to Prisma but not schemas.
- Using `as` to force unknown JSON into a domain type.
- Returning unparsed database JSON from handlers.

### Interview Talking Points

- "The project uses Zod as runtime validation and TypeScript inference source."
- "Versioned schemas allow old Typebot data to be safely read and migrated."
- "ORPC routes validate both request and response shapes."

### Practice Tasks

- Add an optional field to a schema and trace where parsing fails until handlers are updated.
- Explain `messageSchema` preprocessing for string messages [packages/chat-api/src/schemas.ts](../packages/chat-api/src/schemas.ts:61).
- Find one cast and propose a schema-based narrowing.

## Technology 5: ORPC and TanStack Query

### Where It Is Used

Builder and viewer API adapters use ORPC `OpenAPIHandler`; builder frontend uses ORPC client utilities with TanStack Query [apps/builder/src/app/api/[[...rest]]/route.ts](../apps/builder/src/app/api/[[...rest]]/route.ts:25) [apps/viewer/src/app/api/[[...rest]]/route.ts](../apps/viewer/src/app/api/[[...rest]]/route.ts:23) [apps/builder/src/lib/queryClient.ts](../apps/builder/src/lib/queryClient.ts:69).

### Important Files

- `apps/builder/src/app/api/router.ts`.
- `apps/builder/src/app/api/[[...rest]]/route.ts`.
- `apps/builder/src/lib/queryClient.ts`.
- `packages/config/src/orpc/builder/middlewares.ts`.

### Best-Practice Example 1

The client is typed from the server router and wrapped with TanStack Query helpers [apps/builder/src/lib/queryClient.ts](../apps/builder/src/lib/queryClient.ts:69).

```ts
// lines 69-79
const link = new RPCLink({ url: () => typeof window === "undefined" ? `${env.NEXTAUTH_URL}/api/orpc` : `${window.location.origin}/api/orpc` }); // request target
export const orpcClient: RouterClient<AppRouter> = createORPCClient(link); // server router type
export const orpc: RouterUtils<RouterClient<AppRouter>> = createTanstackQueryUtils(orpcClient); // React Query API
```

### Why This Pattern Matters

It prevents URL/string drift between client and server and lets React Query handle cache, loading, and mutation state.

### What Junior Developers Might Miss

`orpc.typebot.getTypebot.queryOptions` is not magic; it is generated from the router type [apps/builder/src/features/editor/providers/TypebotProvider.tsx](../apps/builder/src/features/editor/providers/TypebotProvider.tsx:104).

### What Mid-Level/Senior Engineers Should Notice

Global query/mutation error handling funnels ORPC errors into toasts and skips NOT_FOUND to avoid noisy UI [apps/builder/src/lib/queryClient.ts](../apps/builder/src/lib/queryClient.ts:20).

### How to Reuse This Pattern

Add a procedure to a feature router, include it in `appRouter`, then consume it via `orpc.feature.procedure.queryOptions()` or `.mutationOptions()`.

### Anti-Patterns to Avoid

- Hand-writing fetch calls for APIs already exposed through ORPC.
- Returning output shapes that do not match Zod schemas.
- Using public procedures for write operations.

### Interview Talking Points

- "ORPC gives the project a single source of truth for route contracts."
- "TanStack Query handles client caching while ORPC provides typed query options."
- "Middleware centralizes auth/error behavior."

### Practice Tasks

- Add a health query usage in a small component.
- Trace a mutation from `TypebotProvider` to `handleUpdateTypebot`.
- Add `meta.errorContext` to a query/mutation and observe toast context.

## Technology 6: NextAuth

### Where It Is Used

Builder auth is implemented in `packages/auth`, wrapped by `SessionProvider`, and injected into builder API context [packages/auth/src/lib/nextAuth.ts](../packages/auth/src/lib/nextAuth.ts:25) [apps/builder/src/pages/_app.tsx](../apps/builder/src/pages/_app.tsx:68) [apps/builder/src/app/api/[[...rest]]/route.ts](../apps/builder/src/app/api/[[...rest]]/route.ts:115).

### Important Files

- `packages/auth/src/lib/nextAuth.ts`.
- `packages/auth/src/helpers/createAuthPrismaAdapter.ts`.
- `apps/builder/src/app/api/auth/[...nextauth]/route.ts`.
- `apps/builder/src/features/user/UserProvider.tsx`.

### Best-Practice Example 1

NextAuth is configured with a custom Prisma adapter, provider list, pages, events, and callbacks [packages/auth/src/lib/nextAuth.ts](../packages/auth/src/lib/nextAuth.ts:25).

```ts
// lines 25-36
const nextAuth = NextAuth((req) => ({
  adapter: createAuthPrismaAdapter(prisma), // database-backed auth
  secret: env.ENCRYPTION_SECRET, // shared secret
  providers, // email/OAuth providers
  pages: { signIn: "/signin", newUser: env.NEXT_PUBLIC_ONBOARDING_TYPEBOT_ID ? "/onboarding" : undefined },
  events: { session: async ({ session }) => { /* activity + telemetry cookie merge */ } },
}));
```

### Why This Pattern Matters

Auth behavior is centralized and then consumed consistently by UI and API adapters.

### What Junior Developers Might Miss

`SessionProvider` only makes session data available to React; server routes still call `auth()` or bearer-token authentication in route context [apps/builder/src/app/api/[[...rest]]/route.ts](../apps/builder/src/app/api/[[...rest]]/route.ts:119).

### What Mid-Level/Senior Engineers Should Notice

Sign-in callback rate-limits email verification requests, validates email legitimacy, and blocks sign-up when disabled unless invitations/admin email allow it [packages/auth/src/lib/nextAuth.ts](../packages/auth/src/lib/nextAuth.ts:87).

### How to Reuse This Pattern

For authenticated builder APIs, use authenticated ORPC procedures and rely on route context to supply `user`.

### Anti-Patterns to Avoid

- Checking auth only in the UI and not in route handlers.
- Reading raw session fields without parsing through `clientUserSchema`.
- Adding new auth behavior outside the central package.

### Interview Talking Points

- "NextAuth is configured as a shared auth package, not embedded in one page."
- "The builder API context supports both browser sessions and bearer tokens."
- "Callbacks/events handle telemetry and sign-up policy centrally."

### Practice Tasks

- Trace sign-in from `SessionProvider` to `auth()` in API context.
- Explain the email verification rate limit.
- Find one protected route and confirm it uses authenticated middleware.

## Technology 7: Prisma

### Where It Is Used

Prisma defines the database schema and is imported by handlers, bot-engine, auth, and scripts [packages/prisma/postgresql/schema.prisma](../packages/prisma/postgresql/schema.prisma:44) [packages/prisma/src/index.ts](../packages/prisma/src/index.ts:1).

### Important Files

- `packages/prisma/postgresql/schema.prisma`.
- `packages/prisma/src/index.ts`.
- `apps/builder/src/features/typebot/api/handleUpdateTypebot.ts`.
- `packages/bot-engine/src/saveStateToDatabase.ts`.

### Best-Practice Example 1

The Prisma client is cached globally to avoid creating a new client on every module reload [packages/prisma/src/index.ts](../packages/prisma/src/index.ts:4).

```ts
// packages/prisma/src/index.ts lines 4-12
declare const global: { prisma: PrismaClient };
if (!global.prisma) {
  global.prisma = new PrismaClient({ adapter: createPrismaAdapter(process.env.DATABASE_URL) }); // one shared client
}
export default global.prisma;
```

### Why This Pattern Matters

Next.js dev reloads can instantiate modules repeatedly. A global Prisma client avoids exhausting database connections.

### What Junior Developers Might Miss

The important tables are not all normalized. Typebot design data is JSON-heavy, while runtime artifacts such as results, answers, logs, and sessions have dedicated models [packages/prisma/postgresql/schema.prisma](../packages/prisma/postgresql/schema.prisma:205) [packages/prisma/postgresql/schema.prisma](../packages/prisma/postgresql/schema.prisma:302).

### What Mid-Level/Senior Engineers Should Notice

`saveStateToDatabase` batches session/result writes in a transaction when needed [packages/bot-engine/src/saveStateToDatabase.ts](../packages/bot-engine/src/saveStateToDatabase.ts:46).

### How to Reuse This Pattern

Import `@typebot.io/prisma`, validate data before writing JSON fields, and use transactions for multi-model state changes that must stay consistent.

### Anti-Patterns to Avoid

- Creating a new `PrismaClient` in feature handlers.
- Writing unvalidated JSON to Typebot fields.
- Forgetting indexes for high-volume query paths.

### Interview Talking Points

- "Prisma owns the durable domain model, with JSON fields for flexible bot graph data."
- "The app parses JSON fields with Zod before trusting them."
- "Chat session/result persistence is transactional."

### Practice Tasks

- Draw relationships between `Workspace`, `Typebot`, `PublicTypebot`, and `Result`.
- Trace `saveStateToDatabase` transaction behavior.
- Add a hypothetical field to `Typebot` and list every code boundary affected.

## Technology 8: Zustand

### Where It Is Used

Zustand stores transient graph selection state [apps/builder/src/features/graph/hooks/useSelectionStore.ts](../apps/builder/src/features/graph/hooks/useSelectionStore.ts:5).

### Important Files

- `apps/builder/src/features/graph/hooks/useSelectionStore.ts`.
- `apps/builder/src/features/graph/components/Graph.tsx`.

### Best-Practice Example 1

The selection store is strongly typed and focused on UI state [apps/builder/src/features/graph/hooks/useSelectionStore.ts](../apps/builder/src/features/graph/hooks/useSelectionStore.ts:10).

```ts
// lines 45-59
export const useSelectionStore = createWithEqualityFn<SelectionStore>()(
  subscribeWithSelector((set, get) => ({
    focusedElementsId: [],
    focusElement: (groupId, isShiftKeyPressed) =>
      set((state) => ({
        focusedElementsId: isShiftKeyPressed
          ? state.focusedElementsId.includes(groupId) ? state.focusedElementsId.filter((id) => id !== groupId) : [...state.focusedElementsId, groupId]
          : [groupId],
      })),
```

### Why This Pattern Matters

Canvas selection changes frequently and should not force durable typebot state updates.

### What Junior Developers Might Miss

This store is not the source of truth for the bot. It mirrors coordinates and selection so the UI feels responsive [apps/builder/src/features/editor/providers/TypebotProvider.tsx](../apps/builder/src/features/editor/providers/TypebotProvider.tsx:178).

### What Mid-Level/Senior Engineers Should Notice

The store shares clipboard state via `BroadcastChannel` when available [apps/builder/src/features/graph/hooks/useSelectionStore.ts](../apps/builder/src/features/graph/hooks/useSelectionStore.ts:123).

### How to Reuse This Pattern

Use Zustand for high-frequency UI state that should not be persisted directly. Keep the state shape narrow and typed.

### Anti-Patterns to Avoid

- Storing server-owned data in this graph UI store.
- Updating full typebot objects for pointer/selection changes.
- Adding broad selectors that re-render the whole graph unnecessarily.

### Interview Talking Points

- "The project uses Zustand for transient graph UI state."
- "Durable bot data stays in TypebotProvider, while selection/clipboard lives in a lightweight store."
- "Selectors and shallow comparison help control re-renders."

### Practice Tasks

- Add a new transient graph flag to the store.
- Trace how `focusedElementsId` is consumed by `Graph`.
- Explain why clipboard sharing is safe only for transient graph elements.

## Technology 9: Effect

### Where It Is Used

The workflows app uses Effect layers, runtime, RPC, HTTP router, and workflow engine composition [apps/workflows/src/index.ts](../apps/workflows/src/index.ts:1).

### Important Files

- `apps/workflows/src/index.ts`.
- `packages/typebot/src/services/TypebotService.ts`.
- `packages/prisma/src/layer.ts`.

### Best-Practice Example 1

The workflows server composes layers for workflow engine, services, Prisma, S3, email, Redis, config, and telemetry [apps/workflows/src/index.ts](../apps/workflows/src/index.ts:176).

```ts
// apps/workflows/src/index.ts lines 176-199
const Main = HttpRouter.serve(Routes).pipe(
  Layer.provide(WorkflowLayer), // durable workflows
  Layer.provide(ResultsServiceLayer), // domain service
  Layer.provide(TypebotServiceLayer),
  Layer.provide(PrismaLayer), // database service
  Layer.provide(S3UploadClientLayer),
  Layer.provide(NodemailerClientLayer),
  Layer.provide(RedisClientLayer),
  Layer.provide(createTelemetryLayer("workflows")),
);
```

### Why This Pattern Matters

Effect layers make dependencies explicit and testable. The server is assembled from services rather than importing globals everywhere.

### What Junior Developers Might Miss

Effect code reads differently from Promise-based code. `Layer.provide` is dependency injection, not a function call that immediately runs business logic.

### What Mid-Level/Senior Engineers Should Notice

The RPC route is protected by an Effect HTTP middleware that compares redacted secrets [apps/workflows/src/index.ts](../apps/workflows/src/index.ts:75). Read lines 81-89 closely: `Redacted.make(...)` always returns an object, so the `!rpcSecret` branch can never fire. A missing header is rejected only because the equivalence check then compares `undefined` to the expected secret. And `Redacted.makeEquivalence(Equivalence.String)` is ordinary string equality, not a constant-time compare. `Redacted` protects secrets from *logging*, not from timing.

### How to Reuse This Pattern

When adding workflow behavior, define a service/workflow layer, add it to `WorkflowLayer` or RPC layer, and provide dependencies explicitly.

### Anti-Patterns to Avoid

- Importing side-effectful clients directly into workflow handlers when a layer exists.
- Ignoring redacted secrets in auth checks.
- Mixing Promise-style ad hoc error handling with Effect's error channel.

### Interview Talking Points

- "The workflow server uses Effect layers for dependency injection and runtime assembly."
- "RPC handlers are exposed through Effect's HTTP/RPC stack."
- "Auth middleware uses redacted secret comparison. `Redacted` keeps the secret out of logs; it does not make the comparison constant-time (`apps/workflows/src/index.ts:81-89`)."

### Practice Tasks

- Trace `HealthRoute` from route declaration to `Layer.launch`.
- Add a dummy service layer and provide it to `Main`.
- Explain how `PrismaLayer` is constructed from the shared Prisma client.

## Technology 10: Playwright

### Where It Is Used

Viewer has Playwright API/e2e tests for chat behavior [apps/viewer/src/test/chat.spec.ts](../apps/viewer/src/test/chat.spec.ts:1), and the viewer package exposes a `test:e2e` target [apps/viewer/package.json](../apps/viewer/package.json:36).

### Important Files

- `apps/viewer/src/test/chat.spec.ts`.
- `apps/viewer/playwright.config.ts`.
- `packages/playwright/src/databaseActions.ts`.

### Best-Practice Example 1

The chat test seeds typebots, calls public and preview chat endpoints, and verifies response plus database side effect [apps/viewer/src/test/chat.spec.ts](../apps/viewer/src/test/chat.spec.ts:89).

```ts
// apps/viewer/src/test/chat.spec.ts lines 99-117 (condensed)
const { sessionId, messages, input, resultId } = await (await request.post(`/api/v1/typebots/${publicId}/startChat`, { data: { isOnlyRegistering: false } })).json(); // real API call
expect(resultId).toBeDefined(); // live chat creates result
const result = await prisma.result.findUnique({ where: { id: resultId } }); // database verification
expect(result).toBeDefined(); // caveat: findUnique returns null on a miss, and null is "defined", so this line cannot fail
```

### Why This Pattern Matters

It verifies the behavior a real API client depends on, not just an isolated function.

### What Junior Developers Might Miss

The test uses API request fixtures and database fixtures; it is not a browser-click-only test [apps/viewer/src/test/chat.spec.ts](../apps/viewer/src/test/chat.spec.ts:35).

### What Mid-Level/Senior Engineers Should Notice

The test covers both preview and live chat, which differ in auth and result creation [apps/viewer/src/test/chat.spec.ts](../apps/viewer/src/test/chat.spec.ts:35) [apps/viewer/src/test/chat.spec.ts](../apps/viewer/src/test/chat.spec.ts:89).

### How to Reuse This Pattern

Seed a fixture, call the real route through `request`, assert response shape, then assert key persistence in Prisma.

### Anti-Patterns to Avoid

- Testing only a handler when the route/auth/schema boundary is risky.
- Asserting too much fragile text when structural behavior is the purpose.
- Reusing global setup incorrectly across multiple Vitest/Nx targets.

### Interview Talking Points

- "The project uses Playwright for API-level runtime verification, not just browser UI tests."
- "Tests seed real Typebot fixtures and assert database side effects."
- "Preview and published chat paths are tested separately."

### Practice Tasks

- Add a test for expired session behavior.
- Add a test that string messages are preprocessed into text messages.
- Trace a fixture import helper from test to Prisma write.

## Technology 11: Docker Compose

### Where It Is Used

Local development infrastructure is defined in `docker-compose.dev.yml` [docker-compose.dev.yml](../docker-compose.dev.yml:1).

### Important Files

- `docker-compose.dev.yml`.
- `.env.dev.example`.
- `package.json`.

### Best-Practice Example 1

The dev compose file provides Postgres, MinIO, a bucket initializer, Redis, and Grafana/OTel services [docker-compose.dev.yml](../docker-compose.dev.yml:1).

```yaml
# docker-compose.dev.yml lines 1-12
services:
  typebot-db:
    image: postgres:16
    ports:
      - "5432:5432"
    environment:
      POSTGRES_DB: "typebot"
      POSTGRES_PASSWORD: "typebot"
```

### Why This Pattern Matters

The app depends on more than Next.js. Local infra makes database, object storage, Redis, and telemetry reproducible.

### What Junior Developers Might Miss

`.env.dev.example` must match these service ports and credentials. Note: that file is **not in this study snapshot** (the import's root `.gitignore` drops `.env*` files except `.env.example`, line 41). Read it in the upstream repo, where the local-install guide also tells you to copy it (`apps/docs/contribute/guides/local-installation.mdx:27`).

### What Mid-Level/Senior Engineers Should Notice

The bucket initializer service encodes a real app requirement: file storage needs a public `typebot/public` policy before file features work [docker-compose.dev.yml](../docker-compose.dev.yml:23).

### How to Reuse This Pattern

When adding local infrastructure, add service config, env example variables, and docs/scripts that make it discoverable.

### Anti-Patterns to Avoid

- Adding runtime dependencies that are not represented in dev compose or env examples.
- Hardcoding local credentials outside env.
- Forgetting startup ordering for services that initialize storage.

### Interview Talking Points

- "The project uses Docker Compose to mirror core local infrastructure."
- "MinIO emulates S3 for file features."
- "Redis is available locally for cache/session/workflow-style features."

### Practice Tasks

- Start only Postgres and verify Prisma can connect.
- Inspect MinIO bucket setup and explain why public policy is needed.
- Add a commented env variable to `.env.dev.example` for a hypothetical new service.

## Cross-Cutting Engineering Lessons

- Separation of concerns: pages route, feature modules compose UI, packages own reusable domain logic, and handlers own persistence.
- Type safety: schemas define runtime contracts and inferred TypeScript types.
- Validation boundaries: parse JSON from Prisma and input from APIs before trusting it.
- Data fetching patterns: ORPC route contracts flow into TanStack Query utilities.
- State management: durable editor state lives in `TypebotProvider`; transient graph state lives in Zustand.
- Error handling: ORPC middleware captures unexpected errors and global query/mutation caches surface toasts.
- Testing strategy: Playwright API tests cover runtime chat behavior and persistence side effects.
- Maintainability: thin route files and domain packages make code search predictable.
- Scalability: published `PublicTypebot` copies decouple visitor runtime from draft editing.
- Production readiness: auth middleware, origin checks, log filtering, conflict detection, and Dockerized local dependencies protect real workflows.

## 30-Day Technology Practice Plan

Days 1-3: Read `package.json`, app package files, and setup env/compose files. Write your own setup checklist.

Days 4-6: Trace Next.js builder and viewer routes from page files to feature components.

Days 7-9: Annotate `TypebotProvider`, focusing on query, local state, autosave, conflict handling, and context value.

Days 10-12: Trace ORPC route declarations for get/update/publish typebot and write a route-contract map.

Days 13-15: Study Zod schemas for Typebot and chat messages. Add a fake optional field locally and list all compile/runtime failures before reverting.

Days 16-18: Trace Prisma models and write a data model diagram for Workspace -> Typebot -> PublicTypebot -> Result -> ChatSession.

Days 19-21: Study `Graph` and `useSelectionStore`; add a temporary debug indicator for selected element count, then remove it.

Days 22-24: Trace public chat start and continue from viewer route to bot-engine to database.

Days 25-27: Read the Playwright chat test and write a new test plan for one missing edge case.

Days 28-30: Read workflows Effect server. Explain how layers assemble dependencies, then write a one-page architecture summary from memory and verify each claim with file links.

