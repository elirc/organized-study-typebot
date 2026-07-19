# Product Owner User Stories for Mid-Level Implementation

These stories are written as product-owner tickets assigned to a mid-level software engineer, with enough implementation detail for a junior developer to follow, trace files, and upskill while doing real work. Each story is grounded in current repository files and uses existing Typebot patterns: Next.js pages, feature components, React context providers, ORPC route contracts, Zod schemas, Prisma persistence, and Playwright/API-style verification.

## Story 1: Clarify the Variables Drawer Control

**Product Owner Story:** As a builder user, I want the graph toolbar button for variables to be clearer so that I understand it opens bot variables, not code execution.

**Why This Matters:** The graph toolbar currently uses a code icon and tooltip for the variables drawer. This is a low-risk UI improvement that teaches the engineer how toolbar buttons, tooltips, and URL-backed panel state work.

**Primary Files to Trace:**

- `apps/builder/src/features/graph/components/Graph.tsx` renders the toolbar, variables button, and tooltip [apps/builder/src/features/graph/components/Graph.tsx](../apps/builder/src/features/graph/components/Graph.tsx:430).
- `apps/builder/src/hooks/useRightPanel.ts` restricts valid right-panel values to `preview` and `variables` [apps/builder/src/hooks/useRightPanel.ts](../apps/builder/src/hooks/useRightPanel.ts:1).
- `apps/builder/src/features/editor/components/EditorPage.tsx` decides which panel renders from `useRightPanel` [apps/builder/src/features/editor/components/EditorPage.tsx](../apps/builder/src/features/editor/components/EditorPage.tsx:77).

**High-Level Implementation Plan:**

1. Keep the existing state path intact.
2. Update only user-facing label/tooltip text.
3. Verify that clicking the icon still opens `VariablesDrawer`.

**Detailed Sub-Tasks:**

1. Open `Graph.tsx` and locate the `Tooltip.TriggerButton` with `aria-label="Open variables drawer"` [apps/builder/src/features/graph/components/Graph.tsx](../apps/builder/src/features/graph/components/Graph.tsx:430).
2. Change the `aria-label` to clearer product copy such as `Open bot variables`.
3. Change the adjacent `Tooltip.Popup` text to match.
4. Do not change `setRightPanel("variables")`; that string is consumed by `useRightPanel` [apps/builder/src/hooks/useRightPanel.ts](../apps/builder/src/hooks/useRightPanel.ts:3).
5. Open `EditorPage.tsx` and confirm that `case "variables"` still renders `VariablesDrawer` [apps/builder/src/features/editor/components/EditorPage.tsx](../apps/builder/src/features/editor/components/EditorPage.tsx:80).

**Acceptance Criteria:**

- The button still opens the variables drawer.
- The tooltip and aria label use clearer wording.
- No route, API, or state code changes are made.

**Verification Plan:**

- Run builder locally.
- Open a typebot editor.
- Hover over the toolbar variable button.
- Click it and confirm `VariablesDrawer` opens.

**Upskill Notes:** This story teaches that small UI changes still require tracing the state consumer. The important lesson is not the text change; it is learning that `rightPanel` state is URL-backed and constrained by a literal list.

## Story 2: Add a Read-Only Indicator to the Editor

**Product Owner Story:** As a collaborator with read-only access, I want the editor to visibly show that I cannot edit so that I do not expect drag-and-drop changes to save.

**Why This Matters:** The app already computes read-only state, but a user may not understand why editing controls are missing. This story teaches permission-driven UI.

**Primary Files to Trace:**

- `apps/builder/src/features/editor/components/EditorPage.tsx` reads `currentUserMode`, configures `GraphProvider`, and hides `BlocksSideBar` for non-write users [apps/builder/src/features/editor/components/EditorPage.tsx](../apps/builder/src/features/editor/components/EditorPage.tsx:19).
- `apps/builder/src/features/editor/providers/TypebotProvider.tsx` exposes `currentUserMode` in context [apps/builder/src/features/editor/providers/TypebotProvider.tsx](../apps/builder/src/features/editor/providers/TypebotProvider.tsx:326).
- `apps/builder/src/features/editor/components/TypebotHeader.tsx` is the likely UI placement for a status indicator.

**High-Level Implementation Plan:**

1. Reuse the existing `currentUserMode`.
2. Place a compact indicator in the editor header.
3. Avoid changing permission logic.

**Detailed Sub-Tasks:**

1. Open `EditorPage.tsx` and understand the current read-only condition: `currentUserMode === "read" || currentUserMode === "guest"` [apps/builder/src/features/editor/components/EditorPage.tsx](../apps/builder/src/features/editor/components/EditorPage.tsx:50).
2. Open `TypebotHeader.tsx` and find a location that does not crowd core controls.
3. Read `useTypebot()` from `TypebotProvider` if the header does not already receive mode as a prop [apps/builder/src/features/editor/providers/TypebotProvider.tsx](../apps/builder/src/features/editor/providers/TypebotProvider.tsx:354).
4. Render a small "Read-only" badge when mode is `read` or `guest`.
5. Do not modify `BlocksSideBar` visibility; it already renders only for write users [apps/builder/src/features/editor/components/EditorPage.tsx](../apps/builder/src/features/editor/components/EditorPage.tsx:64).
6. Keep copy neutral: "Read-only" is enough.

**Acceptance Criteria:**

- Read/guest users see a read-only indicator.
- Write users do not see it.
- Sidebar visibility remains unchanged.

**Verification Plan:**

- Use fixture/user mode or mock context to inspect read, guest, and write states.
- Confirm the graph remains visible in read-only mode.
- Confirm no write controls are introduced for read-only users.

**Upskill Notes:** This story teaches that UI permissions should flow from one source. Do not create a new permission check if the provider already exposes `currentUserMode`.

## Story 3: Improve the Editor Loading State

**Product Owner Story:** As a builder user, I want the editor loading state to feel intentional so that I know the app is opening the bot, not frozen.

**Why This Matters:** The current editor fallback is a centered spinner. This story teaches conditional rendering without touching data fetching.

**Primary Files to Trace:**

- `apps/builder/src/features/editor/components/EditorPage.tsx` renders the editor loading fallback [apps/builder/src/features/editor/components/EditorPage.tsx](../apps/builder/src/features/editor/components/EditorPage.tsx:66).
- `apps/builder/src/features/editor/providers/TypebotProvider.tsx` owns fetching and should not be bypassed [apps/builder/src/features/editor/providers/TypebotProvider.tsx](../apps/builder/src/features/editor/providers/TypebotProvider.tsx:104).

**High-Level Implementation Plan:**

1. Keep data fetching in `TypebotProvider`.
2. Update only the fallback UI when `typebot` is not available.
3. Avoid adding new network calls.

**Detailed Sub-Tasks:**

1. Open `EditorPage.tsx` and locate the `typebot ? ... : ...` branch [apps/builder/src/features/editor/components/EditorPage.tsx](../apps/builder/src/features/editor/components/EditorPage.tsx:48).
2. In the fallback branch, wrap the spinner in a vertical stack with a short loading label.
3. Use existing UI classes and the existing `LoaderCircleIcon`.
4. Do not read `router.query` or call ORPC directly in this component.
5. Verify the `typebot` branch still mounts `GraphDndProvider`, `GraphProvider`, `Graph`, and `BlocksSideBar` exactly as before [apps/builder/src/features/editor/components/EditorPage.tsx](../apps/builder/src/features/editor/components/EditorPage.tsx:48).

**Acceptance Criteria:**

- Loading state includes spinner and clear loading text.
- No additional fetch is introduced.
- Loaded editor behavior is unchanged.

**Verification Plan:**

- Temporarily throttle network or simulate slow typebot query.
- Confirm loading copy appears.
- Confirm the graph renders after data arrives.

**Upskill Notes:** This teaches restraint. A junior may be tempted to fetch bot metadata directly, but ownership belongs in `TypebotProvider`.

## Story 4: Add a Safer Manual Refresh Action for the Current Typebot

**Product Owner Story:** As a builder user, I want to manually refresh my current bot from the server so that I can recover from suspected stale editor state without accidentally losing unsaved work.

**Why This Matters:** This is a mid-level state-management story. It touches provider actions, remote data, local dirty state, and user confirmation.

**Primary Files to Trace:**

- `apps/builder/src/features/editor/providers/TypebotProvider.tsx` already has `refetchTypebot`, local state, save behavior, equality checks, and conflict handling [apps/builder/src/features/editor/providers/TypebotProvider.tsx](../apps/builder/src/features/editor/providers/TypebotProvider.tsx:104).
- `apps/builder/src/features/publish/helpers/areTypebotsEqual.ts` is already used to compare local and remote typebots [apps/builder/src/features/editor/providers/TypebotProvider.tsx](../apps/builder/src/features/editor/providers/TypebotProvider.tsx:24).
- `apps/builder/src/features/editor/components/BoardMenuButton.tsx` or `TypebotHeader.tsx` can host the action.

**High-Level Implementation Plan:**

1. Add a provider action named something like `refreshTypebotFromServer`.
2. Detect unsaved local changes before replacing local state.
3. Trigger the action from a menu/header control.

**Detailed Sub-Tasks:**

1. Open `TypebotProvider.tsx` and find where `refetchTypebot` comes from the `useQuery` result [apps/builder/src/features/editor/providers/TypebotProvider.tsx](../apps/builder/src/features/editor/providers/TypebotProvider.tsx:104).
2. Add a new function inside the provider that:
   - Returns early if no `typebotId`.
   - Checks whether `localTypebot` differs from `typebot`.
   - If dirty, asks the user to confirm before overwriting local state.
   - Calls `refetchTypebot()`.
3. After refetch, rely on the existing effect that updates local state when remote data is newer [apps/builder/src/features/editor/providers/TypebotProvider.tsx](../apps/builder/src/features/editor/providers/TypebotProvider.tsx:192).
4. Add the function to the context type and provider value [apps/builder/src/features/editor/providers/TypebotProvider.tsx](../apps/builder/src/features/editor/providers/TypebotProvider.tsx:65).
5. Add a menu or header button that calls it.
6. Keep autosave behavior unchanged [apps/builder/src/features/editor/providers/TypebotProvider.tsx](../apps/builder/src/features/editor/providers/TypebotProvider.tsx:261).

**Acceptance Criteria:**

- User can manually refresh from server.
- Dirty local changes are not overwritten without confirmation.
- Existing autosave and conflict toasts still work.

**Verification Plan:**

- Edit a bot locally and do not wait for autosave.
- Click refresh and confirm warning appears.
- Cancel and verify local changes remain.
- Confirm and verify remote state replaces local state.

**Upskill Notes:** This story teaches that refetching is not the same as safe state replacement. Mid-level engineers protect user work.

## Story 5: Add a "Last Saved" Timestamp to the Editor Header

**Product Owner Story:** As a builder user, I want to see when my bot was last saved so that I trust autosave behavior.

**Why This Matters:** The provider already tracks `updatedAt` through server responses. This story teaches deriving display state from existing domain data.

**Primary Files to Trace:**

- `apps/builder/src/features/editor/providers/TypebotProvider.tsx` updates the local updated date after successful save [apps/builder/src/features/editor/providers/TypebotProvider.tsx](../apps/builder/src/features/editor/providers/TypebotProvider.tsx:236).
- `apps/builder/src/features/editor/components/TypebotHeader.tsx` is likely UI placement.
- `apps/builder/src/pages/_app.tsx` includes global providers needed by the header [apps/builder/src/pages/_app.tsx](../apps/builder/src/pages/_app.tsx:57).

**High-Level Implementation Plan:**

1. Read `typebot.updatedAt` from `useTypebot`.
2. Format it compactly.
3. Display it only when a typebot exists.

**Detailed Sub-Tasks:**

1. Open `TypebotProvider.tsx` and confirm `typebot: localTypebot` is exposed in context [apps/builder/src/features/editor/providers/TypebotProvider.tsx](../apps/builder/src/features/editor/providers/TypebotProvider.tsx:326).
2. Open `TypebotHeader.tsx` and locate an area for low-priority metadata.
3. Import/use `useTypebot()` if not already available.
4. Format `typebot.updatedAt` as relative or local time.
5. If `isSavingLoading` is true, optionally show "Saving..." using the existing context field [apps/builder/src/features/editor/providers/TypebotProvider.tsx](../apps/builder/src/features/editor/providers/TypebotProvider.tsx:332).
6. Avoid adding new API calls.

**Acceptance Criteria:**

- Header shows last saved time when a typebot is loaded.
- Header shows saving state while update mutation is pending.
- No new backend code is added.

**Verification Plan:**

- Edit a bot and wait for autosave.
- Confirm timestamp updates after save.
- Trigger a save and observe saving status.

**Upskill Notes:** This teaches how to expose user trust signals from existing state rather than introducing new persistence.

## Story 6: Add an Internal Note to Draft Typebots

**Product Owner Story:** As a workspace member, I want to add an internal note to a bot so that collaborators understand its purpose without exposing that note to public visitors.

**Why This Matters:** This is the first full-stack persistence feature. It must touch Prisma, schemas, update contracts, provider payloads, and UI while avoiding public runtime exposure.

**Primary Files to Trace:**

- `packages/prisma/postgresql/schema.prisma` defines `Typebot` and `PublicTypebot` models [packages/prisma/postgresql/schema.prisma](../packages/prisma/postgresql/schema.prisma:205).
- `packages/typebot/src/schemas/typebot.ts` validates `Typebot` data [packages/typebot/src/schemas/typebot.ts](../packages/typebot/src/schemas/typebot.ts:32).
- `apps/builder/src/features/typebot/api/handleUpdateTypebot.ts` controls update fields and Prisma writes [apps/builder/src/features/typebot/api/handleUpdateTypebot.ts](../apps/builder/src/features/typebot/api/handleUpdateTypebot.ts:23).
- `apps/builder/src/features/editor/providers/TypebotProvider.tsx` defines update payload fields [apps/builder/src/features/editor/providers/TypebotProvider.tsx](../apps/builder/src/features/editor/providers/TypebotProvider.tsx:44).
- `apps/builder/src/features/typebot/api/handlePublishTypebot.ts` copies public runtime fields and should not copy internal notes [apps/builder/src/features/typebot/api/handlePublishTypebot.ts](../apps/builder/src/features/typebot/api/handlePublishTypebot.ts:171).

**High-Level Implementation Plan:**

1. Persist `internalNote` only on draft `Typebot`.
2. Add schema support.
3. Add update API support.
4. Add editor UI.
5. Verify it is never published.

**Detailed Sub-Tasks:**

1. Add `internalNote String?` to the `Typebot` model near other top-level metadata in `schema.prisma`.
2. Do not add it to `PublicTypebot`.
3. Add `internalNote: z.string().nullable()` to `typebotV5Schema` so it flows into V6 through extension [packages/typebot/src/schemas/typebot.ts](../packages/typebot/src/schemas/typebot.ts:32).
4. Add `internalNote: true` to `typebotUpdateSchemaPick` [apps/builder/src/features/typebot/api/handleUpdateTypebot.ts](../apps/builder/src/features/typebot/api/handleUpdateTypebot.ts:23).
5. Add `internalNote: typebot.internalNote` to the Prisma update data.
6. Add `internalNote` to `UpdateTypebotPayload` in `TypebotProvider` [apps/builder/src/features/editor/providers/TypebotProvider.tsx](../apps/builder/src/features/editor/providers/TypebotProvider.tsx:44).
7. Build UI in a header/menu/settings location that calls `updateTypebot({ updates: { internalNote }, save: true })`.
8. Inspect `handlePublishTypebot.ts` and confirm no public copy path includes `internalNote`.
9. Run Prisma generation/sync as required by the repo.

**Acceptance Criteria:**

- Note is saved and reloaded in builder.
- Note is absent from public viewer data.
- Read/write permissions follow existing typebot access rules.
- No publish behavior exposes the note.

**Verification Plan:**

- Save a note, reload editor, verify it remains.
- Publish bot, inspect public viewer payload and confirm note is absent.
- Confirm TypeScript catches all schema/update payload changes.

**Upskill Notes:** This story teaches the difference between draft product data and public runtime data, which is one of the most important architectural concepts in this repo.

## Story 7: Show Publish Warnings More Clearly

**Product Owner Story:** As a builder user publishing a bot, I want publish warnings to be clear and actionable so that I understand when trademark or risk checks require attention.

**Why This Matters:** Publish already returns warnings for trademark infringement. This story teaches API output handling and UX around backend warnings.

**Primary Files to Trace:**

- `apps/builder/src/features/typebot/api/handlePublishTypebot.ts` defines `warningSchema` and returns warnings [apps/builder/src/features/typebot/api/handlePublishTypebot.ts](../apps/builder/src/features/typebot/api/handlePublishTypebot.ts:28).
- `apps/builder/src/features/typebot/api/router.ts` exposes warnings in the publish output [apps/builder/src/features/typebot/api/router.ts](../apps/builder/src/features/typebot/api/router.ts:138).
- `apps/builder/src/features/publish/components/PublishButton.tsx` likely handles publish UI and mutation.

**High-Level Implementation Plan:**

1. Trace the publish mutation.
2. Preserve backend warning shape.
3. Improve frontend rendering after publish response.

**Detailed Sub-Tasks:**

1. Open `handlePublishTypebot.ts` and understand warning shape: `type` plus `trademark` [apps/builder/src/features/typebot/api/handlePublishTypebot.ts](../apps/builder/src/features/typebot/api/handlePublishTypebot.ts:28).
2. Open the publish router and confirm output includes optional warnings [apps/builder/src/features/typebot/api/router.ts](../apps/builder/src/features/typebot/api/router.ts:146).
3. Open `PublishButton.tsx` and locate the mutation success handler.
4. If warnings exist, render or toast a clear warning message.
5. Keep success behavior for no-warning publish unchanged.
6. Do not change risk blocking behavior; FORBIDDEN still comes from the handler [apps/builder/src/features/typebot/api/handlePublishTypebot.ts](../apps/builder/src/features/typebot/api/handlePublishTypebot.ts:96).

**Acceptance Criteria:**

- Publishing without warnings behaves as before.
- Publishing with warnings shows actionable UI.
- Blocking risk errors still behave as errors, not warnings.

**Verification Plan:**

- Mock or fixture a publish response with warnings.
- Confirm UI displays the trademark name.
- Confirm no-warning publish still shows success.

**Upskill Notes:** This teaches the difference between backend warnings, backend errors, and frontend success states.

## Story 8: Add a Public "Last Published" Display

**Product Owner Story:** As a visitor, I want to see when a bot was last published so that I understand how current the public experience is.

**Why This Matters:** This story touches publish semantics and public viewer rendering. It teaches how not to confuse draft update time with published update time.

**Primary Files to Trace:**

- `PublicTypebot.updatedAt` exists in Prisma [packages/prisma/postgresql/schema.prisma](../packages/prisma/postgresql/schema.prisma:266).
- Publish updates `PublicTypebot.updatedAt` on republish [apps/builder/src/features/typebot/api/handlePublishTypebot.ts](../apps/builder/src/features/typebot/api/handlePublishTypebot.ts:171).
- Viewer public lookup selects public bot fields [apps/viewer/src/pages/[[...publicId]].tsx](../apps/viewer/src/pages/[[...publicId]].tsx:113).
- `TypebotPageV3` renders the public shell [apps/viewer/src/components/TypebotPageV3.tsx](../apps/viewer/src/components/TypebotPageV3.tsx:51).

**High-Level Implementation Plan:**

1. Use `PublicTypebot.updatedAt` as "last published" unless product decides a separate field is needed.
2. Select it in public ID and custom-domain lookups.
3. Pass it to `TypebotPageV3`.
4. Render it subtly.

**Detailed Sub-Tasks:**

1. Open both viewer lookup functions: `getTypebotFromPublicId` and `getTypebotFromCustomDomain` [apps/viewer/src/pages/[[...publicId]].tsx](../apps/viewer/src/pages/[[...publicId]].tsx:113).
2. Add `updatedAt: true` to each Prisma select.
3. Extend `ClientPublishedTypebot` to include `lastPublishedAt` or `updatedAt` [apps/viewer/src/pages/[[...publicId]].tsx](../apps/viewer/src/pages/[[...publicId]].tsx:254).
4. Add the timestamp to returned `publishedTypebot` objects in both lookup paths.
5. Add a prop to `TypebotV3PageProps` and pass it through [apps/viewer/src/components/TypebotPageV3.tsx](../apps/viewer/src/components/TypebotPageV3.tsx:10).
6. Render a small timestamp outside the main chat input path.
7. Keep `Standard` props unchanged [apps/viewer/src/components/TypebotPageV3.tsx](../apps/viewer/src/components/TypebotPageV3.tsx:70).

**Acceptance Criteria:**

- Public bot page shows last published timestamp.
- Timestamp updates only when publish updates `PublicTypebot`.
- Custom-domain and public-ID paths both work.

**Verification Plan:**

- Publish a bot, open viewer by public ID, confirm timestamp.
- Open same bot through custom domain path if possible.
- Edit draft without publishing and verify timestamp does not change.

**Upskill Notes:** The key lesson is product semantics. `Typebot.updatedAt` means draft changed; `PublicTypebot.updatedAt` means public runtime changed.

## Story 9: Add a Better Public Bot Not Found Experience

**Product Owner Story:** As a visitor who opens a missing or suspended public bot, I want a clear not-found page so that I understand the bot is unavailable.

**Why This Matters:** Viewer routing has several error paths. This story teaches SSR branching and safe user-facing messaging.

**Primary Files to Trace:**

- `apps/viewer/src/pages/[[...publicId]].tsx` returns `notFound` for missing/suspended bot cases [apps/viewer/src/pages/[[...publicId]].tsx](../apps/viewer/src/pages/[[...publicId]].tsx:67).
- `apps/viewer/src/components/ErrorPage.tsx` and `NotFoundPage.tsx` handle visible states.
- `apps/viewer/src/components/RootPage.tsx` handles root viewer page [apps/viewer/src/pages/[[...publicId]].tsx](../apps/viewer/src/pages/[[...publicId]].tsx:52).

**High-Level Implementation Plan:**

1. Preserve SSR status behavior.
2. Improve visible messaging where the app renders an error component.
3. Avoid leaking private workspace/bot details.

**Detailed Sub-Tasks:**

1. Open `getServerSideProps` and list each branch: root page, not found, error props, success props [apps/viewer/src/pages/[[...publicId]].tsx](../apps/viewer/src/pages/[[...publicId]].tsx:42).
2. Decide whether the requested product applies to Next `notFound: true` or only rendered `ErrorPage`/`NotFoundPage`.
3. Update only viewer-facing components, not builder `NotFoundPage`.
4. Keep copy generic: do not say whether the bot exists but is suspended.
5. Verify `dashboardUrl` root behavior is unchanged [apps/viewer/src/pages/[[...publicId]].tsx](../apps/viewer/src/pages/[[...publicId]].tsx:52).

**Acceptance Criteria:**

- Missing public bot UX is clearer.
- Suspended bots do not leak sensitive details.
- Viewer root page remains unchanged.

**Verification Plan:**

- Visit a nonexistent public ID.
- Simulate outdated/missing published typebot response.
- Confirm no workspace-specific details appear.

**Upskill Notes:** Good product copy can be security-sensitive. A not-found page should not accidentally reveal private state.

## Story 10: Add a Workspace Plan Hint to File Upload Block Cards

**Product Owner Story:** As a free-plan builder user, I want file upload blocks to clearly explain plan restrictions so that I understand why publishing may be blocked.

**Why This Matters:** The UI already shows a lock badge for file blocks on free plans, and the backend blocks publishing file upload blocks on free plans. This story connects UI affordance to backend rule.

**Primary Files to Trace:**

- `BlockCard.tsx` renders the file block badge on free plans [apps/builder/src/features/editor/components/BlockCard.tsx](../apps/builder/src/features/editor/components/BlockCard.tsx:49).
- `handlePublishTypebot.ts` blocks file upload blocks on free plan [apps/builder/src/features/typebot/api/handlePublishTypebot.ts](../apps/builder/src/features/typebot/api/handlePublishTypebot.ts:82).
- `WorkspaceProvider` supplies workspace/plan context.

**High-Level Implementation Plan:**

1. Improve tooltip/copy around the existing free-plan lock.
2. Keep backend enforcement unchanged.
3. Make the UI hint match the publish rule.

**Detailed Sub-Tasks:**

1. Open `BlockCard.tsx` and inspect the `InputBlockType.FILE` case [apps/builder/src/features/editor/components/BlockCard.tsx](../apps/builder/src/features/editor/components/BlockCard.tsx:49).
2. Confirm `isFreePlan(workspace)` drives the badge [apps/builder/src/features/editor/components/BlockCard.tsx](../apps/builder/src/features/editor/components/BlockCard.tsx:58).
3. Add or improve tooltip text explaining free-plan publish restriction.
4. Avoid changing `InputBlockType.FILE` behavior or drag handling.
5. Read backend publish guard so your copy matches reality [apps/builder/src/features/typebot/api/handlePublishTypebot.ts](../apps/builder/src/features/typebot/api/handlePublishTypebot.ts:88).

**Acceptance Criteria:**

- Free-plan users see a clearer hint on file upload block.
- Paid-plan users do not see misleading restriction hints.
- Publish guard remains unchanged.

**Verification Plan:**

- Render editor under free workspace and inspect block card.
- Render under paid workspace if possible.
- Attempt publish with file block on free plan and confirm backend still blocks.

**Upskill Notes:** This story teaches that frontend hints are not security. Backend guards remain the source of enforcement.

## Story 11: Add a Session Expired User Message for Public Chat API Consumers

**Product Owner Story:** As an API consumer, I want expired chat sessions to return a clear message so that my integration can start a new session.

**Why This Matters:** The backend already detects expired sessions. This story teaches API error contracts and client-facing clarity.

**Primary Files to Trace:**

- `handleContinueChat.ts` detects session expiry and throws NOT_FOUND with a message [packages/bot-engine/src/api/handleContinueChat.ts](../packages/bot-engine/src/api/handleContinueChat.ts:50).
- `packages/bot-engine/src/api/router.ts` declares continue chat route [packages/bot-engine/src/api/router.ts](../packages/bot-engine/src/api/router.ts:79).
- `apps/viewer/src/test/chat.spec.ts` shows API test style [apps/viewer/src/test/chat.spec.ts](../apps/viewer/src/test/chat.spec.ts:35).

**High-Level Implementation Plan:**

1. Review current error message.
2. Decide whether to improve message only or add structured error data.
3. Add a test for expired-session behavior.

**Detailed Sub-Tasks:**

1. Open `handleContinueChat.ts` and read session lookup, origin check, expiry check, and error [packages/bot-engine/src/api/handleContinueChat.ts](../packages/bot-engine/src/api/handleContinueChat.ts:37).
2. Confirm current error message: "Session expired. You need to start a new session." [packages/bot-engine/src/api/handleContinueChat.ts](../packages/bot-engine/src/api/handleContinueChat.ts:55).
3. If product wants clearer API handling, add structured `data` to `ORPCError` only if existing ORPC patterns support it.
4. Add a Playwright/API test that creates or updates a session with expired state, calls continue, and asserts status/message.
5. Avoid changing `NOT_FOUND` code unless API compatibility is intentionally changed.

**Acceptance Criteria:**

- Expired sessions return clear API message.
- Tests cover expired session path.
- Existing non-expired continue path remains unchanged.

**Verification Plan:**

- Run the focused viewer chat API test.
- Confirm a normal chat still advances.
- Confirm expired session response is deterministic.

**Upskill Notes:** API changes are product contracts. Improve clarity without breaking consumers unless explicitly approved.

## Story 12: Add a Preview Chat "Unsaved Draft" Warning

**Product Owner Story:** As a builder user previewing my bot, I want to know when preview may not include unsaved changes so that I can save before testing.

**Why This Matters:** The editor has autosave and preview. This story teaches dirty-state detection and preview UX.

**Primary Files to Trace:**

- `TypebotProvider` compares local and remote typebot to warn before refresh/unload [apps/builder/src/features/editor/providers/TypebotProvider.tsx](../apps/builder/src/features/editor/providers/TypebotProvider.tsx:289).
- `PreviewDrawer` is rendered from `RightPanel` when `rightPanel` is `preview` [apps/builder/src/features/editor/components/EditorPage.tsx](../apps/builder/src/features/editor/components/EditorPage.tsx:80).
- `useAutoSave` handles debounced saves [apps/builder/src/hooks/useAutoSave.ts](../apps/builder/src/hooks/useAutoSave.ts:4).

**High-Level Implementation Plan:**

1. Expose or compute dirty state from `TypebotProvider`.
2. Show a warning in `PreviewDrawer` when dirty.
3. Offer a save action if appropriate.

**Detailed Sub-Tasks:**

1. Open `TypebotProvider.tsx` and inspect how it compares `localTypebot` and `typebot` with `areTypebotsEqual` [apps/builder/src/features/editor/providers/TypebotProvider.tsx](../apps/builder/src/features/editor/providers/TypebotProvider.tsx:289).
2. Add `hasUnsavedChanges` to context if not already derivable.
3. Open `PreviewDrawer` and find its top-level layout.
4. Render a compact warning if `hasUnsavedChanges` is true.
5. Use `save` from `useTypebot` if adding a "Save now" action [apps/builder/src/features/editor/providers/TypebotProvider.tsx](../apps/builder/src/features/editor/providers/TypebotProvider.tsx:73).
6. Ensure read-only users do not see a misleading "Save now" button.

**Acceptance Criteria:**

- Preview drawer warns when local draft differs from saved server state.
- Warning disappears after successful save.
- Read-only users are handled gracefully.

**Verification Plan:**

- Make a change, immediately open preview, confirm warning.
- Wait for autosave, confirm warning clears.
- Test read-only mode if possible.

**Upskill Notes:** Dirty-state UX is a classic mid-level problem because it requires data comparison, permissions, and timing awareness.

## Story 13: Add a "Copy Public API Start URL" Action

**Product Owner Story:** As a developer using Typebot's API, I want to copy the start-chat endpoint for my published bot so that I can integrate it faster.

**Why This Matters:** API deployment instructions already show endpoint strings. This story teaches using existing public ID data and avoiding hardcoded origins.

**Primary Files to Trace:**

- `ApiDeployDialog.tsx` displays API endpoint instructions [apps/builder/src/features/publish/components/deploy/dialogs/ApiDeployDialog.tsx](../apps/builder/src/features/publish/components/deploy/dialogs/ApiDeployDialog.tsx:47).
- `TypebotProvider` exposes `typebot.publicId` [apps/builder/src/features/editor/providers/TypebotProvider.tsx](../apps/builder/src/features/editor/providers/TypebotProvider.tsx:326).
- `handleStartChat` expects public ID in the route input [packages/bot-engine/src/api/handleStartChat.ts](../packages/bot-engine/src/api/handleStartChat.ts:13).

**High-Level Implementation Plan:**

1. Find existing API deploy UI.
2. Add copy button beside the start URL.
3. Disable or explain when public ID is missing.

**Detailed Sub-Tasks:**

1. Open `ApiDeployDialog.tsx` and locate the displayed `/api/v1/typebots/${publicId}/startChat` URL [apps/builder/src/features/publish/components/deploy/dialogs/ApiDeployDialog.tsx](../apps/builder/src/features/publish/components/deploy/dialogs/ApiDeployDialog.tsx:47).
2. Find any existing copy-to-clipboard component/helper in the repo.
3. Add a copy action next to the URL.
4. Use the same base URL helper already used in the dialog.
5. If `publicId` is missing, render a disabled state or message instructing user to publish/configure public ID.
6. Keep continue-chat URL unchanged.

**Acceptance Criteria:**

- User can copy the start-chat URL.
- Copied URL includes correct public ID.
- Missing public ID is handled without runtime error.

**Verification Plan:**

- Open deploy dialog for published bot.
- Click copy and paste into a text field.
- Verify URL matches displayed endpoint.

**Upskill Notes:** This story teaches reuse: do not rebuild endpoint logic if the dialog already constructs it.

## Story 14: Add a Typebot Result Count Summary to the Results Page

**Product Owner Story:** As a builder user reviewing results, I want a clear count summary so that I can quickly understand how many conversations have started or completed.

**Why This Matters:** Results already have provider/query infrastructure. This story teaches reading existing API data before adding new endpoints.

**Primary Files to Trace:**

- `apps/builder/src/features/results/ResultsProvider.tsx` owns results data fetching.
- `apps/builder/src/features/results/components/ResultsPage.tsx` renders results UI and stats query [apps/builder/src/features/results/components/ResultsPage.tsx](../apps/builder/src/features/results/components/ResultsPage.tsx:31).
- `apps/builder/src/features/results/api/router.ts` exposes results routes [apps/builder/src/features/results/api/router.ts](../apps/builder/src/features/results/api/router.ts:51).

**High-Level Implementation Plan:**

1. Inspect existing stats data.
2. Add summary UI using existing query if possible.
3. Only add API fields if required data is absent.

**Detailed Sub-Tasks:**

1. Open `ResultsPage.tsx` and inspect the stats query shape [apps/builder/src/features/results/components/ResultsPage.tsx](../apps/builder/src/features/results/components/ResultsPage.tsx:42).
2. Open `ResultsProvider.tsx` and identify what result list/count data is already available.
3. If existing data includes total/complete counts, render a summary card or compact header.
4. If data is missing, open results API router and handler to understand where to extend output [apps/builder/src/features/results/api/router.ts](../apps/builder/src/features/results/api/router.ts:51).
5. Keep filters such as `timeFilter` in mind; summary should reflect current filter if using filtered stats.
6. Add loading/empty states.

**Acceptance Criteria:**

- Results page shows started/completed count summary.
- Summary respects existing filters if applicable.
- No duplicate fetch is added if existing data supports it.

**Verification Plan:**

- Open results page with no results.
- Open results page with seeded results.
- Change time filter and observe summary behavior.

**Upskill Notes:** Mid-level engineers first ask, "Does the data already exist?" before creating a new endpoint.

## Story 15: Add a Safer Public ID Availability Message

**Product Owner Story:** As a builder user changing my bot's public ID, I want clearer validation feedback so that I can choose an available URL without trial and error.

**Why This Matters:** The backend validates public ID format and availability. This story teaches validation UX and backend constraints.

**Primary Files to Trace:**

- `handleUpdateTypebot.ts` validates public ID length, availability, and format [apps/builder/src/features/typebot/api/handleUpdateTypebot.ts](../apps/builder/src/features/typebot/api/handleUpdateTypebot.ts:134).
- `apps/builder/src/features/typebot/api/router.ts` exposes `isPublicIdAvailable` [apps/builder/src/features/typebot/api/router.ts](../apps/builder/src/features/typebot/api/router.ts:204).
- Share/settings UI likely edits public ID.

**High-Level Implementation Plan:**

1. Locate the public ID editing UI.
2. Use existing availability endpoint if already wired.
3. Improve validation messages based on backend constraints.

**Detailed Sub-Tasks:**

1. Search for `isPublicIdAvailable` usage in builder features.
2. Open the UI component that edits public ID.
3. Read backend validation: minimum length in cloud prod, availability, valid regex [apps/builder/src/features/typebot/api/handleUpdateTypebot.ts](../apps/builder/src/features/typebot/api/handleUpdateTypebot.ts:134).
4. Add inline validation for obvious format issues before save.
5. Use existing availability route for availability checks if present [apps/builder/src/features/typebot/api/router.ts](../apps/builder/src/features/typebot/api/router.ts:204).
6. Keep backend as final source of truth.

**Acceptance Criteria:**

- Invalid public ID format shows clear message before save.
- Unavailable public ID shows clear message.
- Backend validation remains unchanged.

**Verification Plan:**

- Try uppercase or invalid characters.
- Try a too-short value in cloud-prod-like conditions if possible.
- Try an already-used public ID.

**Upskill Notes:** UI validation improves UX, but backend validation protects data.

## Story 16: Add a "Reset Graph Zoom" Button

**Product Owner Story:** As a builder user navigating a large bot, I want to reset graph zoom so that I can quickly return to a usable canvas view.

**Why This Matters:** The graph already supports zoom in/out. This story teaches interactive component state without touching backend.

**Primary Files to Trace:**

- `Graph.tsx` owns graph position, zoom behavior, and toolbar buttons [apps/builder/src/features/graph/components/Graph.tsx](../apps/builder/src/features/graph/components/Graph.tsx:101).
- `graphPositionDefaultValue` provides default graph position [apps/builder/src/features/graph/components/Graph.tsx](../apps/builder/src/features/graph/components/Graph.tsx:28).

**High-Level Implementation Plan:**

1. Add a reset handler in `Graph`.
2. Add a toolbar icon button.
3. Reset position using existing default calculation.

**Detailed Sub-Tasks:**

1. Open `Graph.tsx` and inspect `graphPosition` initial state [apps/builder/src/features/graph/components/Graph.tsx](../apps/builder/src/features/graph/components/Graph.tsx:101).
2. Add a function `resetGraphPosition` that calls `setGraphPosition(graphPositionDefaultValue(...))`.
3. Use the same start event coordinates used by initial state [apps/builder/src/features/graph/components/Graph.tsx](../apps/builder/src/features/graph/components/Graph.tsx:102).
4. Add a tooltip button near zoom in/out controls [apps/builder/src/features/graph/components/Graph.tsx](../apps/builder/src/features/graph/components/Graph.tsx:443).
5. Choose an existing icon from UI icons if available.
6. Keep min/max scale logic unchanged.

**Acceptance Criteria:**

- Button resets graph position and scale.
- Existing zoom in/out still works.
- Read-only users can still reset view because it does not edit bot data.

**Verification Plan:**

- Pan/zoom graph.
- Click reset.
- Confirm graph returns to default position.

**Upskill Notes:** This teaches local UI state versus persisted graph coordinates. Resetting the viewport is not the same as moving graph nodes.

## Story 17: Add API Health Status to Builder Settings

**Product Owner Story:** As an admin-like builder user, I want to see whether the builder API is healthy so that I can distinguish local setup issues from UI bugs.

**Why This Matters:** The builder already exposes a health route. This story teaches creating a small query-backed UI feature.

**Primary Files to Trace:**

- Builder app router defines `healthz` [apps/builder/src/app/api/router.ts](../apps/builder/src/app/api/router.ts:32).
- `queryClient.ts` exposes ORPC client utilities [apps/builder/src/lib/queryClient.ts](../apps/builder/src/lib/queryClient.ts:69).
- A settings or diagnostics UI location should host the status.

**High-Level Implementation Plan:**

1. Find a settings/diagnostics location.
2. Use ORPC health query.
3. Render status, timestamp, and error state.

**Detailed Sub-Tasks:**

1. Open `apps/builder/src/app/api/router.ts` and confirm `healthz` output includes status and timestamp [apps/builder/src/app/api/router.ts](../apps/builder/src/app/api/router.ts:32).
2. Find a user/settings component where a small status row makes sense.
3. Import `useQuery` and `orpc`.
4. Call `orpc.healthz.queryOptions()`.
5. Render "Healthy" when status is `ok`.
6. Render error state using React Query `error`.
7. Do not poll aggressively unless product requests live status.

**Acceptance Criteria:**

- UI shows builder API health.
- Error state is understandable.
- Query uses existing ORPC client.

**Verification Plan:**

- Run builder and confirm healthy state.
- Stop backend/dev server or mock failure and inspect error state.

**Upskill Notes:** This is a safe first API-consumption story because it uses an existing no-input route.

## Story 18: Add Cache-Ready Public Typebot Resolver Extraction

**Product Owner Story:** As a platform operator, I want public typebot lookup logic isolated so that we can add caching later without duplicating public-ID and custom-domain behavior.

**Why This Matters:** This is an architecture refactor story. It should not change behavior; it prepares the code for caching.

**Primary Files to Trace:**

- `apps/viewer/src/pages/[[...publicId]].tsx` currently contains `getTypebotFromPublicId` and `getTypebotFromCustomDomain` [apps/viewer/src/pages/[[...publicId]].tsx](../apps/viewer/src/pages/[[...publicId]].tsx:113).
- `TypebotPageV3.tsx` consumes the final client shape [apps/viewer/src/components/TypebotPageV3.tsx](../apps/viewer/src/components/TypebotPageV3.tsx:10).

**High-Level Implementation Plan:**

1. Extract lookup functions into a viewer helper module.
2. Preserve the same response shape.
3. Keep page behavior unchanged.
4. Add tests if viewer helper test patterns exist.

**Detailed Sub-Tasks:**

1. Create a helper file under `apps/viewer/src/helpers` or `apps/viewer/src/lib`, matching existing folder conventions [apps/viewer/src/helpers/authenticateUser.ts](../apps/viewer/src/helpers/authenticateUser.ts:1).
2. Move `GetTypebotResponse`, `ClientPublishedTypebot` if appropriate, and lookup functions into the helper.
3. Keep `getServerSideProps` focused on request host/protocol branching [apps/viewer/src/pages/[[...publicId]].tsx](../apps/viewer/src/pages/[[...publicId]].tsx:28).
4. Ensure both lookup paths still parse `theme` and `settings` through schemas [apps/viewer/src/pages/[[...publicId]].tsx](../apps/viewer/src/pages/[[...publicId]].tsx:149).
5. Update imports and verify TypeScript.
6. Do not add caching in this story; extraction only.

**Acceptance Criteria:**

- Public ID path behavior unchanged.
- Custom-domain path behavior unchanged.
- Page file is smaller and easier to read.

**Verification Plan:**

- Open viewer root.
- Open bot by public ID.
- Open custom-domain path if available.
- Run typecheck.

**Upskill Notes:** Refactors need acceptance criteria too. This one is successful only if behavior stays the same and future caching becomes easier.

## Story 19: Add Public Typebot Lookup Cache

**Product Owner Story:** As a platform operator, I want public typebot lookups to use cache so that high-traffic bots reduce database load without serving stale published data.

**Why This Matters:** This is an advanced full-stack infrastructure story. It requires cache keys, invalidation, fallback, and public safety.

**Primary Files to Trace:**

- Extracted resolver from Story 18, or current viewer resolver in `apps/viewer/src/pages/[[...publicId]].tsx` [apps/viewer/src/pages/[[...publicId]].tsx](../apps/viewer/src/pages/[[...publicId]].tsx:113).
- Publish handler updates/creates `PublicTypebot` [apps/builder/src/features/typebot/api/handlePublishTypebot.ts](../apps/builder/src/features/typebot/api/handlePublishTypebot.ts:171).
- Docker Compose provides Redis locally [docker-compose.dev.yml](../docker-compose.dev.yml:36).
- Existing Redis helper/layer should be discovered before adding a new client.

**High-Level Implementation Plan:**

1. Use existing Redis utilities if present.
2. Cache public lookup responses by public ID and custom domain.
3. Invalidate cache on publish/unpublish.
4. Fall back to database on cache failure.

**Detailed Sub-Tasks:**

1. Search `packages/lib/src` for Redis helpers.
2. Define cache key format:
   - `viewer:public-id:<publicId>`
   - `viewer:custom-domain:<domain/path>`
3. Wrap resolver with:
   - Try cache read.
   - Parse cached JSON into the same response shape.
   - On miss, query Prisma.
   - Write success response to cache with TTL.
4. On publish update/create, invalidate keys related to the typebot's public ID and custom domain [apps/builder/src/features/typebot/api/handlePublishTypebot.ts](../apps/builder/src/features/typebot/api/handlePublishTypebot.ts:171).
5. On unpublish, invalidate the same keys.
6. Make cache failures non-fatal; public page should still hit database.
7. Add debug logs in development only.

**Acceptance Criteria:**

- Repeated public lookup can hit cache.
- Publish/unpublish invalidates stale cache.
- Cache failure falls back to Prisma.
- Suspended/archived/closed states are not incorrectly cached forever.

**Verification Plan:**

- Enable local Redis.
- Load public bot twice and confirm second lookup hits cache.
- Publish changes and confirm cache invalidates.
- Stop Redis and confirm viewer still loads from database.

**Upskill Notes:** Caching is not just "store data." Product correctness depends on invalidation and fallback behavior.

## Story 20: Add a Guided "First API Test" Developer Experience

**Product Owner Story:** As a developer using Typebot APIs, I want a guided first API test inside the builder so that I can verify my published bot responds before integrating it elsewhere.

**Why This Matters:** This capstone combines UI, API endpoint knowledge, public ID/publish state, and runtime chat behavior without adding new persistence.

**Primary Files to Trace:**

- `ApiDeployDialog.tsx` already documents start/continue endpoints [apps/builder/src/features/publish/components/deploy/dialogs/ApiDeployDialog.tsx](../apps/builder/src/features/publish/components/deploy/dialogs/ApiDeployDialog.tsx:47).
- `packages/bot-engine/src/api/router.ts` declares public start/continue routes [packages/bot-engine/src/api/router.ts](../packages/bot-engine/src/api/router.ts:68).
- `handleStartChat.ts` defines required start chat input [packages/bot-engine/src/api/handleStartChat.ts](../packages/bot-engine/src/api/handleStartChat.ts:13).
- `apps/viewer/src/test/chat.spec.ts` demonstrates start/continue response expectations [apps/viewer/src/test/chat.spec.ts](../apps/viewer/src/test/chat.spec.ts:99).

**High-Level Implementation Plan:**

1. Add a small "Test API start" action to the API deploy dialog.
2. Call the public start endpoint for the current public ID.
3. Show returned session ID, first messages, and current input type.
4. Avoid saving test results if product requires preview behavior instead of live behavior.

**Detailed Sub-Tasks:**

1. Open `ApiDeployDialog.tsx` and identify where start/continue URL instructions are rendered [apps/builder/src/features/publish/components/deploy/dialogs/ApiDeployDialog.tsx](../apps/builder/src/features/publish/components/deploy/dialogs/ApiDeployDialog.tsx:47).
2. Decide product behavior:
   - If testing published bot as real API consumer, call live `startChat`.
   - If avoiding result creation, use preview start route with auth, but explain that it differs from public API.
3. For live API test:
   - Build request URL from existing base URL and `publicId`.
   - POST data matching `StartChatInput` defaults: `isOnlyRegistering`, `isStreamEnabled`, `textBubbleContentFormat` [packages/bot-engine/src/api/handleStartChat.ts](../packages/bot-engine/src/api/handleStartChat.ts:28).
4. Add local component state for loading, response, and error.
5. Render:
   - `sessionId`
   - `resultId`
   - first message preview
   - current `input.type`
6. Warn that live testing can create a result if using public route; this is visible in tests where public start creates a result [apps/viewer/src/test/chat.spec.ts](../apps/viewer/src/test/chat.spec.ts:110).
7. Do not change bot-engine routes.

**Acceptance Criteria:**

- User can run a first API test from the deploy dialog.
- UI shows response summary.
- Errors are visible and actionable.
- Product behavior around result creation is explicit.

**Verification Plan:**

- Publish a bot.
- Open API deploy dialog.
- Click test action.
- Confirm session ID and messages appear.
- Confirm result creation behavior matches selected product decision.

**Upskill Notes:** This is a strong mid-level feature because it forces you to understand product UX, API contracts, runtime side effects, and user education all at once.

