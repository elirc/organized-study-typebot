# Senior Engineer Guide

## Architecture Critique

Scores are 1 low to 5 high.

- Scalability: 4. The monorepo splits builder, viewer, workflows, and domain packages cleanly [package.json](../../package.json:1), and chat runtime is isolated in `packages/bot-engine` [packages/bot-engine/src/api/router.ts](../../packages/bot-engine/src/api/router.ts:68). Risk: many Typebot fields are JSON columns, which shifts validation and indexing pressure into application code [packages/prisma/postgresql/schema.prisma](../../packages/prisma/postgresql/schema.prisma:205).
- TypeScript discipline: 4. Zod schemas and ORPC contracts are strong [apps/builder/src/features/typebot/api/router.ts](../../apps/builder/src/features/typebot/api/router.ts:70). Risk: there are explicit casts/escape hatches, including `//@ts-expect-error` in `TypebotProvider` context creation and `as TypebotInSessionV5` in session conversion [apps/builder/src/features/editor/providers/TypebotProvider.tsx](../../apps/builder/src/features/editor/providers/TypebotProvider.tsx:90) [packages/bot-engine/src/startSession.ts](../../packages/bot-engine/src/startSession.ts:539).
- Separation of concerns: 4. Pages are thin and feature folders own behavior [apps/builder/src/pages/typebots/[typebotId]/edit.tsx](../../apps/builder/src/pages/typebots/[typebotId]/edit.tsx:1). Risk: `TypebotProvider` owns fetching, undo, autosave, conflict toasts, and action composition, making it a high-impact component [apps/builder/src/features/editor/providers/TypebotProvider.tsx](../../apps/builder/src/features/editor/providers/TypebotProvider.tsx:93).
- Testability: 3. Public chat has strong Playwright API tests [apps/viewer/src/test/chat.spec.ts](../../apps/viewer/src/test/chat.spec.ts:35). Risk: complex editor state and graph gestures are harder to verify from the inspected files [apps/builder/src/features/graph/components/Graph.tsx](../../apps/builder/src/features/graph/components/Graph.tsx:209).
- Maintainability: 4. Route contracts sit near handlers and shared packages are domain-driven [apps/builder/src/features/typebot/api/router.ts](../../apps/builder/src/features/typebot/api/router.ts:59). Risk: many shared package boundaries require good code-search discipline.
- Security posture: 4. Auth middleware exists for builder/viewer protected procedures [packages/config/src/orpc/builder/middlewares.ts](../../packages/config/src/orpc/builder/middlewares.ts:47) [packages/config/src/orpc/viewer/middlewares.ts](../../packages/config/src/orpc/viewer/middlewares.ts:47), public chat checks origin [packages/bot-engine/src/api/handleStartChat.ts](../../packages/bot-engine/src/api/handleStartChat.ts:99), and sensitive logs are filtered [packages/bot-engine/src/api/handleContinueChat.ts](../../packages/bot-engine/src/api/handleContinueChat.ts:119). Risk: custom-domain and public runtime surfaces deserve continual SSRF/origin review.
- Performance: 3. Graph uses transforms and debounced graph-position propagation [apps/builder/src/features/graph/components/Graph.tsx](../../apps/builder/src/features/graph/components/Graph.tsx:128). Risk: deep JSON equality in autosave/undo can become costly for large bots [apps/builder/src/features/editor/providers/TypebotProvider.tsx](../../apps/builder/src/features/editor/providers/TypebotProvider.tsx:226) [apps/builder/src/features/editor/hooks/useUndo.ts](../../apps/builder/src/features/editor/hooks/useUndo.ts:86).

## Performance Audit

Finding 1: `TypebotProvider.saveTypebot` deep-compares by `JSON.stringify` both current and candidate typebot before every save [apps/builder/src/features/editor/providers/TypebotProvider.tsx](../../apps/builder/src/features/editor/providers/TypebotProvider.tsx:226). This is safe but can be expensive for large graphs.

Corrected pattern sketch:

```ts
// Keep the same behavior, but compare a normalized save fingerprint that updates
// only when graph/settings/theme fields change. The existing code already omits
// updatedAt; this makes the intent explicit and cheaper to memoize.
const currentSaveFingerprint = stableHash(omit(typebot, "updatedAt"));
const nextSaveFingerprint = stableHash(omit(typebotToSave, "updatedAt"));
if (currentSaveFingerprint === nextSaveFingerprint) return;
```

Finding 2: `useUndo.set` also deep-compares full serialized objects [apps/builder/src/features/editor/hooks/useUndo.ts](../../apps/builder/src/features/editor/hooks/useUndo.ts:86). This is reasonable for correctness; monitor it if graph sizes grow.

Finding 3: `Graph` uses CSS transforms, `will-change-transform`, debounced position syncing, and wheel prevention for smoother canvas behavior [apps/builder/src/features/graph/components/Graph.tsx](../../apps/builder/src/features/graph/components/Graph.tsx:128) [apps/builder/src/features/graph/components/Graph.tsx](../../apps/builder/src/features/graph/components/Graph.tsx:385). Keep future graph changes on transforms rather than layout properties.

## Security Audit

Finding 1: Builder API auth context accepts either NextAuth session or bearer token [apps/builder/src/app/api/[[...rest]]/route.ts](../../apps/builder/src/app/api/[[...rest]]/route.ts:115). Route authors must use authenticated procedures for write operations. The typebot update route does so [apps/builder/src/features/typebot/api/router.ts](../../apps/builder/src/features/typebot/api/router.ts:86).

Correct pattern:

```ts
// apps/builder/src/features/typebot/api/router.ts lines 86-95
const updateTypebot = authenticatedProcedure // protected boundary
  .route({ method: "PATCH", path: "/v1/typebots/{typebotId}" })
  .input(updateTypebotInputSchema) // validate request
  .output(z.object({ typebot: typebotV6Schema })) // validate response
  .handler(handleUpdateTypebot);
```

Finding 2: Runtime chat uses origin checks after starting state [packages/bot-engine/src/api/handleStartChat.ts](../../packages/bot-engine/src/api/handleStartChat.ts:99) and before continuing state [packages/bot-engine/src/api/handleContinueChat.ts](../../packages/bot-engine/src/api/handleContinueChat.ts:45). Read the order in `handleStartChat` closely: `await startSession(...)` runs at lines 84-97 (inside `withSessionStore`, opened at :72) and `assertOriginIsAllowed` only at 99-102, because `allowedOrigins` comes from the *new* session state. So the bot has already been loaded and run up to its first input before a disallowed origin is rejected. Any server-side blocks before that first input have already executed. Nothing is persisted yet (`saveStateToDatabase` comes after, :104 onward), but the work and its external side effects have happened. Continue is stricter: the origin check (:44-47) runs before the expiry check and before the flow resumes. A senior follow-up: can the allowed origins be read from the published typebot's settings *before* `startSession`? Write that as a test first (disallowed origin + a typebot whose first block is a server-side HTTP request; assert the request is never made).

Finding 3: Public chat filters potentially sensitive logs in live mode [packages/bot-engine/src/api/handleStartChat.ts](../../packages/bot-engine/src/api/handleStartChat.ts:148) [packages/bot-engine/src/api/handleContinueChat.ts](../../packages/bot-engine/src/api/handleContinueChat.ts:119). A new endpoint returning logs should use the same filter.

## TypeScript Discipline Review

Strengths: ORPC route chains keep route metadata, input validation, output validation, and handler wiring together [apps/builder/src/features/typebot/api/router.ts](../../apps/builder/src/features/typebot/api/router.ts:70). Shared schemas infer TypeScript types from Zod, reducing duplication [packages/chat-api/src/schemas.ts](../../packages/chat-api/src/schemas.ts:65).

Risks: explicit casting in `TypebotProvider` and `startSession` marks places where the compiler cannot prove what the app knows at runtime [apps/builder/src/features/editor/providers/TypebotProvider.tsx](../../apps/builder/src/features/editor/providers/TypebotProvider.tsx:158) [packages/bot-engine/src/startSession.ts](../../packages/bot-engine/src/startSession.ts:539). Senior ownership means reducing these over time with narrower helpers, better discriminated unions, or typed context defaults.

## Custom Abstractions Inventory

- ORPC middleware: public, optional-user, authenticated/protected procedures [packages/config/src/orpc/builder/middlewares.ts](../../packages/config/src/orpc/builder/middlewares.ts:83).
- Query client wrapper: ORPC client plus TanStack Query utilities and global toast error behavior [apps/builder/src/lib/queryClient.ts](../../apps/builder/src/lib/queryClient.ts:38).
- Undo hook: generic history over objects with `updatedAt` [apps/builder/src/features/editor/hooks/useUndo.ts](../../apps/builder/src/features/editor/hooks/useUndo.ts:33).
- Selection store: Zustand store for graph-focused UI state [apps/builder/src/features/graph/hooks/useSelectionStore.ts](../../apps/builder/src/features/graph/hooks/useSelectionStore.ts:45).
- Runtime session store: `withSessionStore` wraps start/continue chat execution [packages/bot-engine/src/api/handleStartChat.ts](../../packages/bot-engine/src/api/handleStartChat.ts:71).
- Effect workflow layers: workflow server composes layers for workflows, Prisma, S3, email, Redis, telemetry, and HTTP server [apps/workflows/src/index.ts](../../apps/workflows/src/index.ts:176).

## Testing Assessment

The inspected strongest test is `apps/viewer/src/test/chat.spec.ts`, which imports typebot fixtures, starts preview/live chats, asserts messages/inputs, and checks that a `resultId` is returned [apps/viewer/src/test/chat.spec.ts](../../apps/viewer/src/test/chat.spec.ts:35) [apps/viewer/src/test/chat.spec.ts](../../apps/viewer/src/test/chat.spec.ts:89). It does **not** actually confirm the row exists. Line 115 is `expect(result).toBeDefined()`, and `prisma.result.findUnique` returns `null` on a miss; `null` is defined, so the assertion always passes. `not.toBeNull()` would make it real. The risky under-tested area from inspection is editor autosave conflict behavior because it combines React Query mutation, local undo state, `updatedAt` conflict windows, and UI toasts [apps/builder/src/features/editor/providers/TypebotProvider.tsx](../../apps/builder/src/features/editor/providers/TypebotProvider.tsx:127) [apps/builder/src/features/typebot/api/handleUpdateTypebot.ts](../../apps/builder/src/features/typebot/api/handleUpdateTypebot.ts:111).

Complete runnable test proposal:

```ts
// Suggested location: apps/builder/src/features/typebot/api/handleUpdateTypebot.test.ts
// Goal: when DB updatedAt is newer than client updatedAt + conflictMarginMs,
// handleUpdateTypebot should throw ORPCError("CONFLICT") unless overwrite is true.
// This directly protects the behavior implemented at
// apps/builder/src/features/typebot/api/handleUpdateTypebot.ts lines 111-120.
```

This file does not currently exist, so adding it means following the builder's Nx `test` target, which runs `bun test` in `apps/builder` [apps/builder/package.json](../../apps/builder/package.json:33). Match the existing builder unit test (`apps/builder/src/features/blocks/integrations/httpRequest/helpers/computeDeepKeysMappingSuggestionList.test.ts`, `import ... from "bun:test"`) and use `.test.ts`: `.spec.ts` is the Playwright convention in `apps/viewer/src/test`. The handler reads Prisma directly, so either mock `@typebot.io/prisma` or decide explicitly that this belongs in a DB-backed suite. Also cover the case where the client omits `updatedAt`: the guard at line 113 starts with `typebot.updatedAt &&`, so conflict detection is skipped entirely.

## Bug Injection Exercise

Do not modify production code. Reproduce by tests or local actions.

1. Symptom: editor says save succeeded but a collaborator's newer changes disappear. Test scenario: simulate `handleUpdateTypebot` with stale `updatedAt` and `overwrite: true`; verify conflict protection is bypassed only intentionally [apps/builder/src/features/typebot/api/handleUpdateTypebot.ts](../../apps/builder/src/features/typebot/api/handleUpdateTypebot.ts:111).
2. Symptom: public bot works on typebot.io URL but fails on custom domain. Test scenario: SSR request with non-viewer host should use `getTypebotFromCustomDomain` [apps/viewer/src/pages/[[...publicId]].tsx](../../apps/viewer/src/pages/[[...publicId]].tsx:60).
3. Symptom: chat resumes after expiry. Test scenario: set `session.updatedAt + expiryTimeout < Date.now()` and expect NOT_FOUND [packages/bot-engine/src/api/handleContinueChat.ts](../../packages/bot-engine/src/api/handleContinueChat.ts:50).
4. Symptom: file upload block publishes on free plan. Test scenario: typebot with file input and free workspace should throw BAD_REQUEST [apps/builder/src/features/typebot/api/handlePublishTypebot.ts](../../apps/builder/src/features/typebot/api/handlePublishTypebot.ts:82).
5. Symptom: live API exposes sensitive execution logs. Test scenario: public start/continue should filter logs with `filterPotentiallySensitiveLogs` [packages/bot-engine/src/api/handleStartChat.ts](../../packages/bot-engine/src/api/handleStartChat.ts:148).

## Git History Learning Exercise

The commit subjects below are **illustrative, not real**. This study snapshot has no upstream history (it is a single import commit), so they could not be looked up. Treat each as "if a commit like this existed, what would it tell you?", then confirm against the real `baptisteArno/typebot.io` history before quoting any of them.

1. `feat(builder): add autosave conflict detection for typebot updates` implies the team had or anticipated multi-editor overwrite risk; inspect update conflict lines [apps/builder/src/features/typebot/api/handleUpdateTypebot.ts](../../apps/builder/src/features/typebot/api/handleUpdateTypebot.ts:111).
2. `refactor(viewer): move chat API to ORPC router` implies a route-contract consolidation; inspect viewer adapter/router [apps/viewer/src/app/api/[[...rest]]/route.ts](../../apps/viewer/src/app/api/[[...rest]]/route.ts:23).
3. `perf(graph): debounce graph position propagation` implies canvas movement previously caused too many updates; inspect debounced graph position [apps/builder/src/features/graph/components/Graph.tsx](../../apps/builder/src/features/graph/components/Graph.tsx:128).
4. `security(chat): filter sensitive logs from public responses` implies runtime logs can contain secrets; inspect log filtering [packages/bot-engine/src/api/handleContinueChat.ts](../../packages/bot-engine/src/api/handleContinueChat.ts:119).
5. `chore(prisma): add public typebot activity index` implies public typebot activity is queried or cleaned; inspect `lastActivityAt` index [packages/prisma/postgresql/schema.prisma](../../packages/prisma/postgresql/schema.prisma:266).

## If I Owned This Codebase

- Extract smaller hooks from `TypebotProvider`: medium effort, high impact. Split fetching, save/conflict, undo, publish-status calculation, and action composition [apps/builder/src/features/editor/providers/TypebotProvider.tsx](../../apps/builder/src/features/editor/providers/TypebotProvider.tsx:93).
- Add focused tests for typebot update conflicts and publish plan guards: low-medium effort, high impact [apps/builder/src/features/typebot/api/handleUpdateTypebot.ts](../../apps/builder/src/features/typebot/api/handleUpdateTypebot.ts:111) [apps/builder/src/features/typebot/api/handlePublishTypebot.ts](../../apps/builder/src/features/typebot/api/handlePublishTypebot.ts:82).
- Create a local seed script or documented fixture import path for product-owner learning: low effort, medium impact. Current root scripts do not expose one [package.json](../../package.json:29).
- Reduce explicit casts around typebot state/session conversion: medium effort, medium impact [apps/builder/src/features/editor/providers/TypebotProvider.tsx](../../apps/builder/src/features/editor/providers/TypebotProvider.tsx:158) [packages/bot-engine/src/startSession.ts](../../packages/bot-engine/src/startSession.ts:539).
- Add performance measurement around graph autosave/equality for very large typebots: medium effort, medium impact [apps/builder/src/features/editor/hooks/useUndo.ts](../../apps/builder/src/features/editor/hooks/useUndo.ts:86).

