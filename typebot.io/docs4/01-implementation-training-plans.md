# Detailed Implementation Training Plans for 20 User Stories

## How To Use This File

Each section is a structured implementation journal for one user story. The plan is intentionally more detailed than a normal ticket because the learning goal is as important as the feature.

For every story, write down:

- What user problem is being solved.
- Which file owns the state, UI, API, or persistence involved.
- Which existing pattern you are copying.
- Which behavior must not change.
- How you will verify the change.

The system map to keep in your head:

- Builder UI starts at `apps/builder/src/pages/_app.tsx`, which wraps pages with query, session, user, typebot, and workspace providers.
- The editor route delegates to `apps/builder/src/features/editor/components/EditorPage.tsx`.
- Draft bot state lives in `apps/builder/src/features/editor/providers/TypebotProvider.tsx`.
- Graph interaction lives in `apps/builder/src/features/graph/components/Graph.tsx` and `apps/builder/src/features/graph/hooks/useSelectionStore.ts`.
- Builder APIs are registered through `apps/builder/src/app/api/router.ts` and adapted by `apps/builder/src/app/api/[[...rest]]/route.ts`.
- Runtime chat APIs live in `packages/bot-engine/src/api`.
- Draft data lives in Prisma `Typebot`; published runtime data lives in Prisma `PublicTypebot`.
- Public visitor rendering starts in `apps/viewer/src/pages/[[...publicId]].tsx` and `apps/viewer/src/components/TypebotPageV3.tsx`.

## Story 1: Clarify the Variables Drawer Control

### Implementation Journal Goal

This is a small UI-copy task designed to teach you how graph toolbar actions connect to right-panel state. You are not adding a new feature. You are making an existing control easier to understand.

### Files To Open First

- `apps/builder/src/features/graph/components/Graph.tsx`
- `apps/builder/src/hooks/useRightPanel.ts`
- `apps/builder/src/features/editor/components/EditorPage.tsx`

### System Connection

`Graph.tsx` renders the toolbar button. That button calls `setRightPanel("variables")`. `useRightPanel.ts` defines which values are legal. `EditorPage.tsx` reads the current panel and renders either `PreviewDrawer`, `VariablesDrawer`, or nothing.

The important lesson: do not treat the button text as isolated. Even a label change should preserve the state string that drives the panel.

### Implementation Phases

#### Phase 1: Trace The Existing Behavior

1. Open `Graph.tsx`.
2. Find the toolbar section near the zoom buttons and `BoardMenuButton`.
3. Locate the button whose `aria-label` says `Open variables drawer`.
4. Confirm that the click handler calls `setRightPanel("variables")`.
5. Open `useRightPanel.ts` and confirm `"variables"` is one of the allowed values.
6. Open `EditorPage.tsx` and confirm `case "variables"` renders `VariablesDrawer`.

Checkpoint: You should be able to say, "Clicking this graph toolbar button writes `variables` into URL-backed right-panel state, and `EditorPage` turns that value into `VariablesDrawer`."

#### Phase 2: Make The Smallest Safe UI Change

1. In `Graph.tsx`, update the `aria-label` to clearer wording such as `Open bot variables`.
2. Update the tooltip popup text to the same or similar wording.
3. Do not change:
   - The icon.
   - The click handler.
   - The `variables` state string.
   - The `useRightPanel` hook.

#### Phase 3: Verify

1. Run the builder.
2. Open a typebot editor.
3. Hover the button and confirm the new tooltip appears.
4. Click the button and confirm the variables drawer opens.
5. Confirm the URL query state still uses the expected panel behavior.

### What A Mid-Level Engineer Notices

They notice that accessibility text and tooltip text should align. They also notice that changing product copy should not affect state contracts.

### What A Senior Engineer Would Watch

A senior reviewer checks that no state string was renamed. Renaming `"variables"` would break `useRightPanel` and `EditorPage` unless all connected files changed together.

## Story 2: Add a Read-Only Indicator to the Editor

### Implementation Journal Goal

This story teaches permission-driven UI. The system already knows whether the user can write. Your job is to surface that state clearly without inventing a second permission system.

### Files To Open First

- `apps/builder/src/features/editor/components/EditorPage.tsx`
- `apps/builder/src/features/editor/providers/TypebotProvider.tsx`
- `apps/builder/src/features/editor/components/TypebotHeader.tsx`

### System Connection

`TypebotProvider` exposes `currentUserMode`. `EditorPage` uses it to decide whether the graph is read-only and whether the block sidebar appears. The new indicator should reuse that same state.

### Implementation Phases

#### Phase 1: Understand The Existing Permission Flow

1. Open `TypebotProvider.tsx`.
2. Find the context type and locate `currentUserMode`.
3. Find the provider value and confirm `currentUserMode` is passed from `typebotData`.
4. Open `EditorPage.tsx`.
5. Find where `currentUserMode` is read from `useTypebot`.
6. Find the `GraphProvider` prop that sets `isReadOnly`.
7. Find the `BlocksSideBar` condition that renders only for `currentUserMode === "write"`.

Checkpoint: You should be able to explain that `read` and `guest` users can view the graph but cannot use write-only editing tools.

#### Phase 2: Pick The UI Placement

1. Open `TypebotHeader.tsx`.
2. Identify the header area that already contains status-like controls.
3. Decide whether the indicator should:
   - Read `currentUserMode` directly through `useTypebot`, or
   - Receive a prop from `EditorPage`.
4. Prefer reading from `useTypebot` if the header already uses editor context or can do so cleanly.

#### Phase 3: Render The Indicator

1. Add a small badge or text indicator when `currentUserMode` is `"read"` or `"guest"`.
2. Use concise copy: `Read-only`.
3. Do not show the badge for `"write"`.
4. Do not disable or enable any controls in this story; the existing permission behavior remains the enforcement.

#### Phase 4: Verify

1. Test or simulate write mode: no badge.
2. Test or simulate read mode: badge visible.
3. Test or simulate guest mode: badge visible.
4. Confirm `BlocksSideBar` behavior is unchanged.

### What A Mid-Level Engineer Notices

They avoid duplicating permission logic. They reuse `currentUserMode`, which already comes from the backend access calculation.

### What A Senior Engineer Would Watch

A senior reviewer checks that this is an indicator, not a new authorization layer. Backend write protection still lives in API handlers and route middleware.

## Story 3: Improve the Editor Loading State

### Implementation Journal Goal

This story improves perceived reliability without touching fetching. It teaches that loading UI belongs near the component that decides whether data is ready, while fetching still belongs in the provider.

### Files To Open First

- `apps/builder/src/features/editor/components/EditorPage.tsx`
- `apps/builder/src/features/editor/providers/TypebotProvider.tsx`

### System Connection

`TypebotProvider` fetches the typebot. `EditorPage` receives `typebot` through `useTypebot`. When `typebot` is missing, `EditorPage` renders the loading fallback.

### Implementation Phases

#### Phase 1: Trace Loading Ownership

1. Open `TypebotProvider.tsx`.
2. Find the `useQuery` for `orpc.typebot.getTypebot`.
3. Notice that `EditorPage` does not fetch directly.
4. Open `EditorPage.tsx`.
5. Find the conditional render: if `typebot` exists, render graph; otherwise render spinner.

Checkpoint: You should be able to say, "The provider owns loading data; the page owns the loading presentation."

#### Phase 2: Improve The Fallback UI

1. In the fallback branch, keep `LoaderCircleIcon`.
2. Wrap it in a small vertical layout.
3. Add one concise line of text such as `Loading editor...`.
4. Keep styling consistent with the current centered layout.
5. Do not add a new fetch or router dependency.

#### Phase 3: Verify

1. Run builder.
2. Open an editor route.
3. Slow the network or temporarily inspect the loading state.
4. Confirm the spinner and message appear.
5. Confirm the graph still renders after data loads.

### What A Mid-Level Engineer Notices

They understand that loading states are part of product quality, but they do not move data ownership to solve a presentation problem.

### What A Senior Engineer Would Watch

A senior reviewer checks that the loading message does not imply a specific failure or save state. It should be neutral and accurate.

## Story 4: Add a Safer Manual Refresh Action for the Current Typebot

### Implementation Journal Goal

This story teaches local-vs-remote state safety. A manual refresh sounds simple, but it can destroy unsaved work if implemented carelessly.

### Files To Open First

- `apps/builder/src/features/editor/providers/TypebotProvider.tsx`
- `apps/builder/src/features/publish/helpers/areTypebotsEqual.ts`
- `apps/builder/src/features/editor/components/TypebotHeader.tsx`
- `apps/builder/src/features/editor/components/BoardMenuButton.tsx`

### System Connection

`TypebotProvider` holds both the latest server typebot and the local editable typebot. It already has `refetchTypebot`, `setLocalTypebot`, autosave, dirty-state comparison, and conflict handling. A refresh action must work through this provider.

### Implementation Phases

#### Phase 1: Trace The Current Save And Refetch Flow

1. Open `TypebotProvider.tsx`.
2. Find the `useQuery` that returns `refetchTypebot`.
3. Find the `useMutation` for `updateTypebot`.
4. Find `saveTypebot`.
5. Find the effect that updates `localTypebot` when fetched `typebot` is newer.
6. Find where `areTypebotsEqual` is used for beforeunload protection.

Checkpoint: You should be able to explain when `localTypebot` changes and when the server is asked for fresh data.

#### Phase 2: Design The Provider Action

Add a new context action conceptually named `refreshTypebotFromServer`.

It should:

1. Return early if no `typebotId` or no current `typebot`.
2. Check whether `localTypebot` differs from `typebot`.
3. If there are unsaved local changes, show a confirmation prompt or dialog before continuing.
4. If confirmed or clean, call `refetchTypebot`.
5. Let the existing effect decide whether local state should be replaced by fetched data.

Do not:

- Directly fetch from inside a header component.
- Directly mutate `localTypebot` in the UI component.
- Bypass existing conflict/autosave logic.

#### Phase 3: Expose The Action

1. Add the function to the context type.
2. Add the function to the provider value.
3. Confirm `useTypebot()` consumers can access it.
4. Keep naming clear and product-neutral.

#### Phase 4: Add The UI Trigger

1. Choose `TypebotHeader` or `BoardMenuButton`.
2. Prefer a menu item if the header is crowded.
3. Add a button/menu action labeled `Refresh from server`.
4. Disable or no-op while saving if that avoids confusing state.

#### Phase 5: Verify

1. Open a bot and make no changes.
2. Click refresh; confirm no warning and state remains stable.
3. Make a local change and immediately refresh.
4. Confirm warning appears.
5. Cancel and verify the local edit remains.
6. Confirm and verify remote state replaces local edit only after explicit confirmation.

### What A Mid-Level Engineer Notices

They recognize that "refetch" is not automatically safe. User work has value and must be protected.

### What A Senior Engineer Would Watch

A senior reviewer checks for race conditions between autosave and manual refresh. They also check whether pending mutations should disable refresh.

## Story 5: Add a "Last Saved" Timestamp to the Editor Header

### Implementation Journal Goal

This story teaches trust-building UI from existing state. You do not need a new API because the loaded typebot already has `updatedAt`.

### Files To Open First

- `apps/builder/src/features/editor/providers/TypebotProvider.tsx`
- `apps/builder/src/features/editor/components/TypebotHeader.tsx`
- `apps/builder/src/features/editor/components/EditorPage.tsx`

### System Connection

`TypebotProvider` exposes `typebot` and `isSavingLoading`. The successful save path calls `setUpdateDate(typebot.updatedAt)`, so the local typebot can reflect the server save timestamp.

### Implementation Phases

#### Phase 1: Trace Timestamp Source

1. Open `TypebotProvider.tsx`.
2. Find `setUpdateDate`.
3. Find where the update mutation returns `{ typebot }`.
4. Find where the context value exposes `typebot` and `isSavingLoading`.

Checkpoint: You should know that `typebot.updatedAt` is the timestamp to display, and `isSavingLoading` is the save-in-progress flag.

#### Phase 2: Add Display In Header

1. Open `TypebotHeader.tsx`.
2. Find an area appropriate for low-priority status text.
3. Read `typebot` and `isSavingLoading` from `useTypebot`.
4. If `isSavingLoading`, display `Saving...`.
5. Else if `typebot?.updatedAt` exists, display `Last saved` plus formatted time.
6. Keep the timestamp compact.

#### Phase 3: Formatting Decision

Use whichever date formatting pattern already exists in the repo if one is nearby. If no local helper is obvious:

1. Use a simple built-in format first.
2. Avoid adding a new date library.
3. Keep the string understandable.

#### Phase 4: Verify

1. Open editor.
2. Confirm timestamp appears.
3. Make a change.
4. Confirm `Saving...` appears during mutation if visible.
5. Confirm timestamp updates after save.

### What A Mid-Level Engineer Notices

They avoid a new backend endpoint because the provider already exposes enough state.

### What A Senior Engineer Would Watch

A senior reviewer checks whether displayed time is server save time, not browser local edit time. The label must match the data source.

## Story 6: Add an Internal Note to Draft Typebots

### Implementation Journal Goal

This is a full-stack training feature. It teaches database schema changes, runtime validation, API update contracts, provider payloads, UI editing, and public/private data boundaries.

### Files To Open First

- `packages/prisma/postgresql/schema.prisma`
- `packages/typebot/src/schemas/typebot.ts`
- `apps/builder/src/features/typebot/api/handleUpdateTypebot.ts`
- `apps/builder/src/features/typebot/api/handleGetTypebot.ts`
- `apps/builder/src/features/editor/providers/TypebotProvider.tsx`
- `apps/builder/src/features/typebot/api/handlePublishTypebot.ts`

### System Connection

Draft typebot data lives in Prisma `Typebot`, is parsed through `typebotSchema`, fetched by `handleGetTypebot`, edited locally in `TypebotProvider`, and saved through `handleUpdateTypebot`. Public visitors should only see `PublicTypebot`, which is created/updated during publish.

### Implementation Phases

#### Phase 1: Add Persistence To Draft Only

1. Open `schema.prisma`.
2. Find `model Typebot`.
3. Add a nullable string field conceptually named `internalNote`.
4. Open `model PublicTypebot`.
5. Confirm you are not adding this field there.

Why: internal notes are collaboration metadata. They should not be copied to the public runtime bot.

#### Phase 2: Add Runtime Schema Support

1. Open `packages/typebot/src/schemas/typebot.ts`.
2. Find `typebotV5Schema`.
3. Add `internalNote` as nullable string.
4. Since `typebotV6Schema` extends V5, confirm V6 now includes it.
5. Think about old database rows: nullable is important because existing bots will not have this field.

#### Phase 3: Update Get Flow

1. Open `handleGetTypebot.ts`.
2. Confirm the Prisma query returns full typebot data.
3. Confirm `typebotSchema.parse(existingTypebot)` will now parse `internalNote`.
4. If any migration update block writes individual fields after migration, include `internalNote` there if needed.

#### Phase 4: Update Save Flow

1. Open `handleUpdateTypebot.ts`.
2. Find `typebotUpdateSchemaPick`.
3. Add `internalNote: true`.
4. Find the Prisma `data` object.
5. Add `internalNote: typebot.internalNote`.
6. Be careful with `null` vs `undefined`:
   - `undefined` usually means "do not update".
   - `null` means "clear the field".

#### Phase 5: Update Editor Provider Types

1. Open `TypebotProvider.tsx`.
2. Find `UpdateTypebotPayload`.
3. Add `internalNote` to the `Pick` list.
4. Confirm `updateTypebot({ updates })` can now accept note updates.

#### Phase 6: Build The UI

1. Choose a UI location:
   - Header menu if note is small metadata.
   - Settings dialog if note is a detail field.
2. Use `useTypebot()` to read current note and update function.
3. Render a textarea or input.
4. On save, call `updateTypebot({ updates: { internalNote }, save: true })`.
5. For read-only users, render note as read-only or hide editing controls.

#### Phase 7: Protect Public Runtime

1. Open `handlePublishTypebot.ts`.
2. Inspect both update and create branches for `PublicTypebot`.
3. Confirm no `internalNote` is written.
4. Open viewer public lookup.
5. Confirm viewer selects fields from `PublicTypebot` and does not request internal note.

#### Phase 8: Generate And Verify

1. Run Nx/Prisma generation as required by project workflow.
2. Run typecheck for affected packages.
3. Open builder.
4. Save a note.
5. Reload editor and confirm note persists.
6. Publish bot and confirm public viewer does not show note.

### What A Mid-Level Engineer Notices

They understand every boundary the field crosses: database, schema, API input, provider type, UI, and public publish boundary.

### What A Senior Engineer Would Watch

A senior reviewer checks that private collaboration metadata does not leak into `PublicTypebot` or viewer responses.

## Story 7: Show Publish Warnings More Clearly

### Implementation Journal Goal

This story teaches the difference between successful response with warnings and failed response with errors.

### Files To Open First

- `apps/builder/src/features/typebot/api/handlePublishTypebot.ts`
- `apps/builder/src/features/typebot/api/router.ts`
- `apps/builder/src/features/publish/components/PublishButton.tsx`

### System Connection

`handlePublishTypebot` can return `{ message: "success", warnings }`. The router declares that output. The frontend publish button should inspect the successful response and display warnings without treating the publish as failed.

### Implementation Phases

#### Phase 1: Understand Backend Warning Shape

1. Open `handlePublishTypebot.ts`.
2. Find `warningSchema`.
3. Find where warnings are pushed for trademark detection.
4. Find the final return object.

Checkpoint: Warnings mean publish may still succeed. They are not thrown errors.

#### Phase 2: Confirm Router Output

1. Open `typebot/api/router.ts`.
2. Find `publishTypebot`.
3. Confirm output includes `warnings: z.array(warningSchema).optional()`.

#### Phase 3: Trace Frontend Publish Mutation

1. Open `PublishButton.tsx`.
2. Find the mutation that calls publish.
3. Find success handling.
4. Identify existing toast/dialog conventions.

#### Phase 4: Add Warning UI

1. In success handling, inspect returned `warnings`.
2. If warnings exist:
   - Show a warning toast or inline alert.
   - Include the warning type and trademark name.
   - Keep success state intact.
3. If no warnings:
   - Preserve existing success behavior.
4. Do not catch backend `FORBIDDEN` risk errors as warnings.

#### Phase 5: Verify

1. Mock or simulate response with warnings.
2. Confirm warning appears.
3. Confirm normal publish still shows normal success.
4. Confirm error publish still shows error path.

### What A Mid-Level Engineer Notices

They distinguish transport success, domain warning, and domain failure.

### What A Senior Engineer Would Watch

A senior reviewer checks that warnings do not mask blocking compliance or fraud-prevention errors.

## Story 8: Add a Public "Last Published" Display

### Implementation Journal Goal

This story teaches public runtime data flow and product semantics. "Last saved" and "last published" are not the same thing.

### Files To Open First

- `packages/prisma/postgresql/schema.prisma`
- `apps/builder/src/features/typebot/api/handlePublishTypebot.ts`
- `apps/viewer/src/pages/[[...publicId]].tsx`
- `apps/viewer/src/components/TypebotPageV3.tsx`

### System Connection

Draft changes update `Typebot.updatedAt`. Publishing updates or creates `PublicTypebot`, whose `updatedAt` represents the public runtime copy. The viewer should display public runtime timestamp, not draft timestamp.

### Implementation Phases

#### Phase 1: Confirm The Data Source

1. Open `schema.prisma`.
2. Find `model PublicTypebot`.
3. Confirm it has `updatedAt`.
4. Open `handlePublishTypebot.ts`.
5. Confirm the update branch sets `updatedAt: new Date()`.
6. Confirm create branch creates a new public row with default created/updated values.

#### Phase 2: Extend Viewer Lookup

1. Open `apps/viewer/src/pages/[[...publicId]].tsx`.
2. Find `getTypebotFromPublicId`.
3. Add `updatedAt` to the Prisma select.
4. Find `getTypebotFromCustomDomain`.
5. Add `updatedAt` to that select too.
6. Add a field such as `lastPublishedAt` to the returned `publishedTypebot` object in both paths.

#### Phase 3: Extend Viewer Props

1. Find `ClientPublishedTypebot`.
2. Add the timestamp field.
3. Find the `App` component props.
4. Pass the timestamp into `TypebotPageV3`.
5. Open `TypebotPageV3.tsx`.
6. Add the prop to `TypebotV3PageProps`.

#### Phase 4: Render Carefully

1. Place timestamp outside the `Standard` chat component.
2. Keep it visually subtle.
3. Format it clearly.
4. Do not block chat interaction.
5. Do not show raw technical timestamps if product wants friendly copy.

#### Phase 5: Verify

1. Publish a bot.
2. Open viewer page.
3. Confirm timestamp appears.
4. Edit draft without publishing.
5. Confirm public timestamp does not change.
6. Republish.
7. Confirm timestamp updates.

### What A Mid-Level Engineer Notices

They select the same field in both public ID and custom-domain lookup paths.

### What A Senior Engineer Would Watch

A senior reviewer checks that the displayed timestamp comes from `PublicTypebot`, not `Typebot`, so public semantics are correct.

## Story 9: Add a Better Public Bot Not Found Experience

### Implementation Journal Goal

This story teaches safe public error UX. Public pages should be clear without leaking private information.

### Files To Open First

- `apps/viewer/src/pages/[[...publicId]].tsx`
- `apps/viewer/src/components/ErrorPage.tsx`
- `apps/viewer/src/components/NotFoundPage.tsx`
- `apps/viewer/src/components/RootPage.tsx`

### System Connection

The viewer page decides which state to render: root page, Next 404, error page, not-found page, or `TypebotPageV3`. This story changes messaging, not lookup rules.

### Implementation Phases

#### Phase 1: Trace Viewer Branches

1. Open the viewer catch-all page.
2. Find `getServerSideProps`.
3. Identify:
   - Root viewer URL branch.
   - Public ID lookup branch.
   - Custom-domain lookup branch.
   - Missing/suspended `notFound` branch.
   - Error prop branch.
4. Find the `App` component at the bottom.
5. Identify which component renders for `errorCode`, missing `publishedTypebot`, and `dashboardUrl`.

#### Phase 2: Decide The Product Scope

Before editing, answer:

1. Should this affect Next's `notFound: true` branch?
2. Should this affect rendered `ErrorPage`?
3. Should it affect rendered `NotFoundPage`?
4. Should suspended and missing bots look the same publicly?

For safety, prefer generic public copy.

#### Phase 3: Update Component Copy

1. Open the viewer not-found component.
2. Add clearer text such as "This bot is unavailable or no longer published."
3. Avoid saying:
   - Workspace suspended.
   - Bot archived.
   - Bot exists but is private.
4. If adding a link, use generic Typebot homepage/dashboard copy only where already appropriate.

#### Phase 4: Verify

1. Visit nonexistent public ID.
2. Simulate outdated error.
3. Simulate missing published typebot prop.
4. Confirm no private status leaks.

### What A Mid-Level Engineer Notices

They understand that "better UX" sometimes means less detail when public privacy matters.

### What A Senior Engineer Would Watch

A senior reviewer checks that status messages do not reveal whether a bot exists, is suspended, or belongs to a particular workspace.

## Story 10: Add a Workspace Plan Hint to File Upload Block Cards

### Implementation Journal Goal

This story teaches how frontend hints should align with backend enforcement. You are not enforcing a rule in UI; you are explaining an existing backend rule.

### Files To Open First

- `apps/builder/src/features/editor/components/BlockCard.tsx`
- `apps/builder/src/features/typebot/api/handlePublishTypebot.ts`
- `apps/builder/src/features/workspace/WorkspaceProvider.tsx`

### System Connection

`BlockCard` already knows workspace plan through `useWorkspace`. The backend publish handler rejects file upload blocks on free plan. The UI hint should prepare users for that rule.

### Implementation Phases

#### Phase 1: Trace The UI Hint

1. Open `BlockCard.tsx`.
2. Find the `InputBlockType.FILE` case.
3. Confirm it uses `isFreePlan(workspace)`.
4. Confirm it renders a lock badge.

#### Phase 2: Trace The Backend Rule

1. Open `handlePublishTypebot.ts`.
2. Find `hasFileUploadBlocks`.
3. Find the free-plan check.
4. Read the thrown message.

Checkpoint: You should be able to state the actual rule: free-plan workspaces cannot publish bots containing file upload blocks.

#### Phase 3: Improve The Tooltip Or Badge

1. Add a tooltip around the lock badge or improve existing block tooltip.
2. Use copy that matches the backend rule.
3. Keep it short.
4. Do not prevent drag/drop unless product explicitly asks.
5. Do not remove backend enforcement.

#### Phase 4: Verify

1. View block sidebar as a free-plan workspace.
2. Confirm hint appears.
3. View as paid workspace if possible.
4. Confirm hint does not appear incorrectly.
5. Confirm publish still blocks free-plan file upload bots.

### What A Mid-Level Engineer Notices

They connect user education in UI to actual server behavior.

### What A Senior Engineer Would Watch

A senior reviewer checks that the frontend does not become the only enforcement path.

## Story 11: Add a Session Expired User Message for Public Chat API Consumers

### Implementation Journal Goal

This story teaches API error clarity and compatibility. The code already detects expiration; your job is to make behavior easier for API consumers to handle and test.

### Files To Open First

- `packages/bot-engine/src/api/handleContinueChat.ts`
- `packages/bot-engine/src/api/router.ts`
- `apps/viewer/src/test/chat.spec.ts`
- `packages/chat-session/src/queries/getSession.ts`

### System Connection

Continue chat looks up a session, checks origin, checks expiry, runs bot flow, and saves state. Expiry happens before flow continuation.

### Implementation Phases

#### Phase 1: Trace Continue Chat

1. Open `handleContinueChat.ts`.
2. Find `getSession(sessionId)`.
3. Find the missing session NOT_FOUND error.
4. Find `isSessionExpired`.
5. Find the expired-session NOT_FOUND error.
6. Find where normal flow continues through `continueBotFlow`.

#### Phase 2: Decide Error Contract

Choose the smallest compatible improvement:

1. Improve message only, or
2. Add structured error data while keeping the same ORPC code.

Do not change `NOT_FOUND` unless product/API compatibility explicitly allows it.

#### Phase 3: Add Test Coverage

1. Open `apps/viewer/src/test/chat.spec.ts`.
2. Study the request style.
3. Create or seed a chat session with expired `updatedAt` plus `expiryTimeout`.
4. Call `/api/v1/sessions/{sessionId}/continueChat`.
5. Assert the response indicates expiration clearly.

#### Phase 4: Verify Normal Behavior

1. Run normal start/continue chat path.
2. Confirm non-expired sessions still work.
3. Confirm missing sessions still return missing-session behavior.

**Check:** today both cases throw `NOT_FOUND` from the same handler: missing session at `packages/bot-engine/src/api/handleContinueChat.ts:39-43` ("Session not found."), expired session at `:50-58`. Expiry is computed as `session.updatedAt + state.expiryTimeout < Date.now()`, so a session with no `expiryTimeout` never expires. Your tests must cover three sessions: expired, missing, and `expiryTimeout` undefined (still continues). They must tell expired from missing by something other than the HTTP status. Note also that the origin check (`:44-47`) runs *before* the expiry check, so an expired session called from a disallowed origin gets the origin error, not "expired". Seed the test's origin accordingly.

### What A Mid-Level Engineer Notices

They preserve API compatibility while improving consumer clarity.

### What A Senior Engineer Would Watch

A senior reviewer checks that error-code semantics remain stable for integrations.

## Story 12: Add a Preview Chat "Unsaved Draft" Warning

### Implementation Journal Goal

This story teaches dirty-state detection and timing. Preview should help users understand whether they are testing saved or unsaved changes.

### Files To Open First

- `apps/builder/src/features/editor/providers/TypebotProvider.tsx`
- `apps/builder/src/features/preview/components/PreviewDrawer.tsx`
- `apps/builder/src/features/editor/components/EditorPage.tsx`
- `apps/builder/src/features/publish/helpers/areTypebotsEqual.ts`

### System Connection

`TypebotProvider` has both server and local typebot state. `PreviewDrawer` appears when `rightPanel` is `preview`. If local state differs from server state, preview may not reflect what the user expects, depending on preview implementation.

### Implementation Phases

#### Phase 1: Understand Dirty State

1. Open `TypebotProvider.tsx`.
2. Find where `typebot` and `localTypebot` are compared.
3. Find `areTypebotsEqual`.
4. Find the beforeunload effect.
5. Decide whether the same logic can produce `hasUnsavedChanges`.

#### Phase 2: Expose Dirty State

1. Add `hasUnsavedChanges` to the context type.
2. Compute it from `localTypebot`, `typebot`, and `isReadOnly`.
3. Add it to provider value.
4. Keep computation memoized if it is expensive.

#### Phase 3: Add Preview Warning

1. Open `PreviewDrawer.tsx`.
2. Read `hasUnsavedChanges`, `save`, and `isSavingLoading` from `useTypebot`.
3. Add a compact warning at the top when unsaved changes exist.
4. Optionally add a `Save now` action for write users.
5. Disable save action while saving.

#### Phase 4: Verify

1. Open editor.
2. Open preview with no changes: no warning.
3. Make a local change and open preview quickly: warning appears.
4. Save or wait for autosave: warning disappears.
5. Read-only users should not see a misleading save action.

### What A Mid-Level Engineer Notices

They avoid duplicating comparison logic in the drawer by exposing a provider-level derived state.

### What A Senior Engineer Would Watch

A senior reviewer checks performance of deep equality on large bots and whether warning wording matches actual preview behavior.

## Story 13: Add a "Copy Public API Start URL" Action

### Implementation Journal Goal

This story teaches developer-experience improvements using existing endpoint construction. You are not creating a new API; you are making the existing API easier to use.

### Files To Open First

- `apps/builder/src/features/publish/components/deploy/dialogs/ApiDeployDialog.tsx`
- `packages/bot-engine/src/api/router.ts`
- `packages/bot-engine/src/api/handleStartChat.ts`

### System Connection

The API deploy dialog already displays start and continue chat URLs. The runtime route expects `/api/v1/typebots/{publicId}/startChat`.

### Implementation Phases

#### Phase 1: Trace Existing URL Display

1. Open `ApiDeployDialog.tsx`.
2. Find the displayed start-chat URL.
3. Find how base URL is computed.
4. Find where `publicId` comes from.

#### Phase 2: Find Copy Pattern

1. Search the repo for clipboard/copy helpers or copy buttons.
2. If there is an existing component, reuse it.
3. If not, use browser clipboard API in a small local handler.
4. Follow existing toast conventions if showing copied feedback.

#### Phase 3: Add Copy Action

1. Build the same URL already displayed.
2. Add a button beside the code/url block.
3. On click, copy URL.
4. Show success or error feedback.
5. If `publicId` is missing, disable the copy action and explain why.

#### Phase 4: Verify

1. Open deploy dialog for a published bot.
2. Click copy.
3. Paste into a text editor.
4. Confirm the URL includes the correct public ID.
5. Test missing public ID state.

### What A Mid-Level Engineer Notices

They reuse displayed URL logic instead of recomputing endpoint strings in multiple places.

### What A Senior Engineer Would Watch

A senior reviewer checks that the copied URL uses the same origin rules as the displayed instructions.

## Story 14: Add a Typebot Result Count Summary to the Results Page

### Implementation Journal Goal

This story teaches reading existing data before adding APIs. A mid-level engineer should first ask, "Is the count already available?"

### Files To Open First

- `apps/builder/src/features/results/components/ResultsPage.tsx`
- `apps/builder/src/features/results/ResultsProvider.tsx`
- `apps/builder/src/features/results/api/router.ts`
- `apps/builder/src/features/results/api/handleGetResults.ts`

### System Connection

The results page already queries stats and result data. The summary should use existing results/stat queries if they contain the needed counts.

### Implementation Phases

#### Phase 1: Inventory Existing Data

1. Open `ResultsPage.tsx`.
2. Find the stats query.
3. Note what fields are returned.
4. Open `ResultsProvider.tsx`.
5. Find result-list query and pagination/infinite query.
6. Note whether total counts exist.

#### Phase 2: Choose Data Source

Decision tree:

1. If stats query already includes started/completed counts, use it.
2. If results provider includes total result count, use it.
3. If neither exists, extend the API output rather than creating a separate endpoint.

#### Phase 3: Add UI Summary

1. Choose a location near the results page header or filter controls.
2. Add a compact summary row.
3. Include loading state.
4. Include empty state.
5. Ensure time filters are respected if using filtered stats.

#### Phase 4: API Extension If Needed

1. Open results API router.
2. Find relevant handler.
3. Add fields to output schema.
4. Add Prisma aggregation/count in handler.
5. Update client usage.

#### Phase 5: Verify

1. Test no results.
2. Test one started result.
3. Test completed result.
4. Test filter changes.

### What A Mid-Level Engineer Notices

They avoid endpoint sprawl by extending the existing query only if necessary.

### What A Senior Engineer Would Watch

A senior reviewer checks that counts are not computed by loading every result row into the browser.

## Story 15: Add a Safer Public ID Availability Message

### Implementation Journal Goal

This story teaches validation at two layers: immediate UI feedback and authoritative backend enforcement.

### Files To Open First

- `apps/builder/src/features/typebot/api/handleUpdateTypebot.ts`
- `apps/builder/src/features/typebot/api/router.ts`
- UI component that edits public ID

### System Connection

The backend validates public ID format, length in production, and availability. The UI should explain these constraints before or during save.

### Implementation Phases

#### Phase 1: Trace Backend Constraints

1. Open `handleUpdateTypebot.ts`.
2. Find the `publicId` validation block.
3. Note:
   - Minimum length condition in cloud production.
   - Availability check.
   - Valid format helper.
4. Open router and find `isPublicIdAvailable`.

#### Phase 2: Locate UI

1. Search for `publicId` in builder features.
2. Find the input where users edit it.
3. Identify current validation messages.
4. Identify when the app calls save/update.

#### Phase 3: Add Client-Side Guidance

1. Add a helper or inline check matching backend format rules.
2. Show clear copy for invalid characters.
3. If current environment requires minimum length, explain that.
4. Use existing availability endpoint if already part of the UI flow.
5. Do not remove backend validation.

#### Phase 4: Verify

1. Try invalid characters.
2. Try unavailable public ID.
3. Try valid available public ID.
4. Confirm backend errors still display if server rejects.

### What A Mid-Level Engineer Notices

They keep backend as the source of truth and use UI validation to reduce user frustration.

### What A Senior Engineer Would Watch

A senior reviewer checks that client and server validation cannot drift silently. Shared helper extraction may be worth considering if rules expand.

## Story 16: Add a "Reset Graph Zoom" Button

### Implementation Journal Goal

This story teaches local canvas state. Resetting viewport should not change bot graph data.

### Files To Open First

- `apps/builder/src/features/graph/components/Graph.tsx`
- `apps/builder/src/features/graph/constants.ts`

### System Connection

`Graph.tsx` owns viewport state: x, y, and scale. Node positions live in bot/group/event data. Reset zoom should change only viewport state.

### Implementation Phases

#### Phase 1: Trace Viewport State

1. Open `Graph.tsx`.
2. Find `graphPosition` state.
3. Find `graphPositionDefaultValue`.
4. Find `zoomIn` and `zoomOut`.
5. Find toolbar rendering for zoom buttons.

Checkpoint: You should be able to explain the difference between viewport position and group coordinates.

#### Phase 2: Add Reset Handler

1. Create a local function conceptually named `resetGraphPosition`.
2. Use `graphPositionDefaultValue` with the same start event coordinate used by initial state.
3. Call `setGraphPosition` with the default.
4. Do not call `updateElementCoordinates`.
5. Do not call typebot update actions.

#### Phase 3: Add Toolbar Button

1. Add a tooltip button near zoom in/out.
2. Use an existing icon if available.
3. Label it `Reset view` or `Reset zoom`.
4. It should be available in read-only mode because it is local view state.

#### Phase 4: Verify

1. Pan the graph.
2. Zoom in or out.
3. Click reset.
4. Confirm viewport resets.
5. Confirm node positions are not saved or changed.

### What A Mid-Level Engineer Notices

They protect the difference between editing the bot and navigating the editor.

### What A Senior Engineer Would Watch

A senior reviewer checks that reset does not dirty the typebot or trigger autosave.

## Story 17: Add API Health Status to Builder Settings

### Implementation Journal Goal

This story teaches consuming an existing ORPC query. It is a safe API-read feature because health has no input and no side effects.

### Files To Open First

- `apps/builder/src/app/api/router.ts`
- `apps/builder/src/lib/queryClient.ts`
- Builder settings component chosen for display

### System Connection

The builder app router exposes `healthz`. The frontend ORPC client can call it using generated query options from the router type.

### Implementation Phases

#### Phase 1: Trace Health Route

1. Open `apps/builder/src/app/api/router.ts`.
2. Find `healthz`.
3. Note output: `status` and `timestamp`.
4. Open `queryClient.ts`.
5. Confirm `orpc` is exported from `createTanstackQueryUtils`.

#### Phase 2: Choose UI Location

1. Find settings or diagnostics UI.
2. Prefer a location that already shows system/account information.
3. Avoid putting health status in the editor canvas.

#### Phase 3: Add Query

1. Import `useQuery`.
2. Import `orpc`.
3. Call `useQuery(orpc.healthz.queryOptions())`.
4. Render loading, success, and error.
5. Avoid aggressive polling unless requested.

#### Phase 4: Verify

1. Run builder.
2. Open settings.
3. Confirm health status appears.
4. Simulate failure if feasible.

### What A Mid-Level Engineer Notices

They use existing typed API utilities rather than writing a raw fetch.

### What A Senior Engineer Would Watch

A senior reviewer checks that health polling does not add unnecessary server load.

## Story 18: Add Cache-Ready Public Typebot Resolver Extraction

### Implementation Journal Goal

This story is a behavior-preserving refactor. It prepares the viewer lookup logic for caching without adding caching yet.

### Files To Open First

- `apps/viewer/src/pages/[[...publicId]].tsx`
- `apps/viewer/src/helpers`
- `apps/viewer/src/lib`
- `apps/viewer/src/components/TypebotPageV3.tsx`

### System Connection

The viewer page currently owns request parsing and typebot lookup. Caching will be easier if lookup is extracted into a helper that can later be wrapped with cache read/write.

### Implementation Phases

#### Phase 1: Identify What To Extract

In `[[...publicId]].tsx`, identify:

1. `GetTypebotResponse`.
2. `ClientPublishedTypebot`.
3. `getTypebotFromPublicId`.
4. `getTypebotFromCustomDomain`.
5. Shared parsing of `theme` and `settings`.

Keep request-specific logic in the page:

- `getHost`.
- Protocol detection.
- `isMatchingViewerUrl`.
- Root URL branch.

#### Phase 2: Create Helper Module

1. Choose `apps/viewer/src/helpers/getPublishedTypebotForViewer.ts` or similar.
2. Move lookup functions there.
3. Export response types if the page needs them.
4. Keep imports clean and relative to viewer conventions.

#### Phase 3: Update Page

1. Import the helper functions.
2. Replace local function calls.
3. Remove moved code.
4. Keep returned props identical.

#### Phase 4: Verify Behavior Preservation

1. Typecheck.
2. Open viewer root path.
3. Open public ID path.
4. Test custom-domain path if feasible.
5. Confirm rendered props are unchanged.

### What A Mid-Level Engineer Notices

They do not mix behavior change and refactor. This story's success is easier future caching, not visible UI changes.

### What A Senior Engineer Would Watch

A senior reviewer checks that SSR behavior remains identical and helper extraction does not accidentally import browser-only code.

## Story 19: Add Public Typebot Lookup Cache

### Implementation Journal Goal

This story teaches caching as a correctness problem, not just a performance optimization.

### Files To Open First

- Extracted resolver from Story 18, or `apps/viewer/src/pages/[[...publicId]].tsx`
- `apps/builder/src/features/typebot/api/handlePublishTypebot.ts`
- `apps/builder/src/features/typebot/api/handleUnpublishTypebot.ts`
- Redis helpers under `packages/lib/src`
- `docker-compose.dev.yml`

### System Connection

Viewer lookup reads public typebot data. Publish/unpublish changes the public runtime copy. Cache must be invalidated when public runtime data changes.

### Implementation Phases

#### Phase 1: Discover Existing Redis Patterns

1. Search for Redis client helpers.
2. Identify whether the app uses `ioredis`, an Effect Redis layer, or a simple wrapper.
3. Reuse existing helper if available.
4. Do not create a new Redis client pattern unless no project pattern exists.

#### Phase 2: Design Cache Keys

Use separate keys for different lookup types:

- `viewer:public-id:<publicId>`
- `viewer:custom-domain:<customDomain>`

Do not use only typebot ID because lookup starts from public ID or domain.

#### Phase 3: Wrap Resolver

For each lookup:

1. Build cache key.
2. Try cache read.
3. If hit, parse cached JSON into expected response shape.
4. If miss, call Prisma resolver.
5. Cache successful response with TTL.
6. On cache error, log in development and fall back to Prisma.

#### Phase 4: Invalidate On Publish

1. Open `handlePublishTypebot.ts`.
2. After successful public typebot update/create, invalidate keys for:
   - Existing public ID.
   - Existing custom domain if present.
3. Be careful if public ID/custom domain changed.
4. Open unpublish handler and invalidate there too.

#### Phase 5: Verify

1. Start Redis using Docker Compose.
2. Load public bot once: expect miss.
3. Load again: expect hit.
4. Publish changes: expect invalidation.
5. Stop Redis: viewer should still work from Prisma.

### What A Mid-Level Engineer Notices

They understand cache fallback and invalidation are the feature, not optional polish.

### What A Senior Engineer Would Watch

A senior reviewer checks stale suspended/archived/closed state. Public cache must not keep serving a bot that should become unavailable.

## Story 20: Add a Guided "First API Test" Developer Experience

### Implementation Journal Goal

This capstone story teaches product judgment around developer experience and runtime side effects. A "test API" button can create real results if it calls the live public endpoint.

### Files To Open First

- `apps/builder/src/features/publish/components/deploy/dialogs/ApiDeployDialog.tsx`
- `packages/bot-engine/src/api/router.ts`
- `packages/bot-engine/src/api/handleStartChat.ts`
- `apps/viewer/src/test/chat.spec.ts`

### System Connection

The API deploy dialog teaches users how to call `startChat` and `continueChat`. The bot-engine route handles public runtime requests. Public live `startChat` can create a `Result`, which the existing test confirms.

### Implementation Phases

#### Phase 1: Decide Product Semantics

Before coding, answer this product question:

Should the test action call:

1. The live public API, matching what developers will use, but creating a result; or
2. The authenticated preview API, avoiding public result creation but not exactly matching public integration behavior?

Write the decision at the top of your implementation notes.

#### Phase 2: Trace Existing API Instructions

1. Open `ApiDeployDialog.tsx`.
2. Find start-chat URL display.
3. Find continue-chat URL display.
4. Find where `publicId` comes from.
5. Find any code blocks or copy helpers.

#### Phase 3: Build UI State

The dialog will need local state:

1. `isTesting`.
2. `testResponse`.
3. `testError`.

Keep this local to the dialog unless multiple components need it.

#### Phase 4: Call The Chosen Endpoint

If using live public API:

1. Build URL from the displayed start-chat endpoint.
2. POST body with:
   - `isOnlyRegistering: false`
   - `isStreamEnabled: false`
   - `textBubbleContentFormat: "richText"`
3. Read response JSON.
4. Store summary in local state.

If using preview API:

1. Use authenticated preview start route.
2. Explain in UI that this tests preview behavior.

#### Phase 5: Render Response Summary

Show:

1. `sessionId`.
2. `resultId` if live route returns it.
3. First message preview.
4. Current input type.
5. Error message if request fails.

If live route is used, include a small note that running the test may create a result.

#### Phase 6: Verify

1. Publish a bot.
2. Open API deploy dialog.
3. Click test action.
4. Confirm response appears.
5. Confirm result creation behavior matches product decision.
6. Test missing `publicId` state.
7. Test network/API error state.

### What A Mid-Level Engineer Notices

They identify and communicate side effects before building a convenience feature.

### What A Senior Engineer Would Watch

A senior reviewer checks that the feature does not quietly pollute analytics/results or mislead developers about live-vs-preview API behavior.

## Final Training Reflection

After completing these 20 stories, the junior engineer should be able to:

1. Trace UI state from component to provider to URL state.
2. Distinguish local UI state from persisted domain state.
3. Add UI around existing data without creating unnecessary APIs.
4. Add a persisted field across Prisma, Zod, ORPC, provider types, and UI.
5. Protect public/private boundaries between `Typebot` and `PublicTypebot`.
6. Understand chat runtime side effects such as sessions and results.
7. Review API error behavior with compatibility in mind.
8. Refactor toward architecture goals without changing behavior.
9. Design cache behavior with invalidation and fallback.
10. Explain the system clearly under product and engineering review pressure.

