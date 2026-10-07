# User Stories

## Story 1: Rename the Variables Drawer Tooltip
**Difficulty:** Easy
**Estimated Time:** 1 hour
**Skills You'll Practice:** React component reading, small UI copy change, tooltip tracing
**The Story:** As a builder user, I want the variables drawer tooltip to use clearer wording so that I know it opens bot variables.
**Acceptance Criteria:**
- [ ] The graph toolbar still shows the code icon button.
- [ ] The tooltip text for the variables drawer is updated consistently with the aria label.
- [ ] Clicking the button still sets `rightPanel` to `variables`.
**Files You'll Likely Touch:** `apps/builder/src/features/graph/components/Graph.tsx` because the variables drawer button and tooltip are rendered there [apps/builder/src/features/graph/components/Graph.tsx](../../apps/builder/src/features/graph/components/Graph.tsx:430).
**High-Level Implementation Plan:**
1. Modify the `Tooltip.TriggerButton` aria label around `setRightPanel("variables")` in `Graph.tsx`.
2. Modify the adjacent `Tooltip.Popup` text in the same block.
3. Verify the button still calls `setRightPanel("variables")`.
**Tips:**
- Keep the icon; this toolbar uses icon buttons with tooltips [apps/builder/src/features/graph/components/Graph.tsx](../../apps/builder/src/features/graph/components/Graph.tsx:430).
- Do not change `useRightPanel`; it already restricts valid panel names [apps/builder/src/hooks/useRightPanel.ts](../../apps/builder/src/hooks/useRightPanel.ts:3).
- This is UI copy only, not state behavior.
**What Could Go Wrong:**
- Changing the string `"variables"` would break the panel switch.
- Removing the aria label would reduce accessibility.
**Stretch Goal:** Add a similar copy polish to the zoom tooltip labels.
**Connects To:** Story 2 because it also modifies a small existing UI surface.

## Story 2: Add a Dashboard Link to Viewer Error Pages
**Difficulty:** Easy
**Estimated Time:** 1.5 hours
**Skills You'll Practice:** Page fallback UI, prop reading, conditional rendering
**The Story:** As a visitor who reaches a missing bot, I want a clear way back to the Typebot dashboard so that I can recover if I own the bot.
**Acceptance Criteria:**
- [ ] Missing viewer bot page still renders an error or not-found state.
- [ ] A dashboard link appears only when a dashboard URL is available.
- [ ] Existing root page behavior remains unchanged.
**Files You'll Likely Touch:** `apps/viewer/src/pages/[[...publicId]].tsx` because it chooses `RootPage`, `ErrorPage`, `NotFoundPage`, or `TypebotPageV3` [apps/viewer/src/pages/[[...publicId]].tsx](../../apps/viewer/src/pages/[[...publicId]].tsx:266); possibly `apps/viewer/src/components/NotFoundPage.tsx` for UI.
**High-Level Implementation Plan:**
1. Inspect how `dashboardUrl` is already passed for the viewer root path.
2. Add a prop or conditional link to the viewer not-found/error component.
3. Keep the existing `RootPage` branch unchanged.
**Tips:**
- The viewer App component already receives `dashboardUrl` [apps/viewer/src/pages/[[...publicId]].tsx](../../apps/viewer/src/pages/[[...publicId]].tsx:266), but read where it comes from: `getServerSideProps` sets it **only** on the early return for the bare viewer root (`pathname === "/"`, lines 51-57), and `App` then short-circuits to `RootPage` (line 279). On the error path (`errorCode`, lines 280-291) and the `NotFoundPage` path (line 292) it is always `undefined`. Also note that a missing or suspended bot never reaches `App` at all, because it returns `notFound: true` (lines 67-75). So "only when a dashboard URL is available" means you must first decide where the error-path URL comes from (for example the same `NEXTAUTH_URL` expression at line 56).
**Check:** before coding, write down which of the four render branches (`RootPage`, `ErrorPage`, `NotFoundPage`, Next.js 404) your link can appear on, and the line that proves each.
- Do not touch public ID lookup logic for this story.
- Keep UI simple; this is a recovery affordance.
**What Could Go Wrong:**
- Showing dashboard links on embedded/public contexts where it feels like a product leak.
- Breaking the `notFound: true` branch that returns Next.js 404 [apps/viewer/src/pages/[[...publicId]].tsx](../../apps/viewer/src/pages/[[...publicId]].tsx:67).
**Stretch Goal:** Add a small test around the component rendering if a local viewer component test pattern exists.
**Connects To:** Story 3 because both require understanding page branch rendering.

## Story 3: Display the Current Typebot Name in the Editor Loading State
**Difficulty:** Easy
**Estimated Time:** 2 hours
**Skills You'll Practice:** Conditional rendering, provider data, loading UX
**The Story:** As a builder user, I want the editor loading state to include the bot name when available so that I know which bot is loading.
**Acceptance Criteria:**
- [ ] The editor still shows a spinner when `typebot` is not ready.
- [ ] If partial name data is available through existing state, it is displayed without causing null errors.
- [ ] The graph still renders exactly as before once `typebot` exists.
**Files You'll Likely Touch:** `apps/builder/src/features/editor/components/EditorPage.tsx` because it renders the loading fallback and SEO title [apps/builder/src/features/editor/components/EditorPage.tsx](../../apps/builder/src/features/editor/components/EditorPage.tsx:30).
**High-Level Implementation Plan:**
1. Inspect whether `useTypebot()` exposes any name before `typebot` exists.
2. If not, keep the story scoped to improved generic loading text near the spinner.
3. Update only the fallback branch at lines 66-69.
**Tips:**
- The current fallback is a centered `LoaderCircleIcon` [apps/builder/src/features/editor/components/EditorPage.tsx](../../apps/builder/src/features/editor/components/EditorPage.tsx:66).
- Avoid changing the `typebot ? ... : ...` branch structure.
- Do not fetch data directly inside `EditorPage`; `TypebotProvider` owns fetching.
**What Could Go Wrong:**
- Duplicating fetch logic in the component.
- Rendering text that overlaps the full-height graph container.
**Stretch Goal:** Add a reusable loading component if another editor page uses the same pattern.
**Connects To:** Story 4 because you will next read existing data for a UI feature.

## Story 4: Show Read-Only Mode in the Editor Header Area
**Difficulty:** Medium-Easy
**Estimated Time:** 3 hours
**Skills You'll Practice:** Existing data usage, conditional UI, permissions
**The Story:** As a collaborator, I want the editor to clearly indicate read-only mode so that I do not expect drag/drop changes to save.
**Acceptance Criteria:**
- [ ] When `currentUserMode` is `read` or `guest`, a read-only indicator appears.
- [ ] When `currentUserMode` is `write`, no read-only indicator appears.
- [ ] Blocks sidebar remains hidden for non-write users.
**Files You'll Likely Touch:** `apps/builder/src/features/editor/components/EditorPage.tsx` because it reads `currentUserMode` and hides `BlocksSideBar` [apps/builder/src/features/editor/components/EditorPage.tsx](../../apps/builder/src/features/editor/components/EditorPage.tsx:19); `apps/builder/src/features/editor/components/TypebotHeader.tsx` if the indicator belongs in the header.
**High-Level Implementation Plan:**
1. Inspect `TypebotHeader` to find a natural location.
2. Pass or read `currentUserMode` through existing context.
3. Render a small indicator only when mode is not `write`.
4. Verify `BlocksSideBar` condition remains `currentUserMode === "write"`.
**Tips:**
- `GraphProvider` already receives an `isReadOnly` boolean from this same condition [apps/builder/src/features/editor/components/EditorPage.tsx](../../apps/builder/src/features/editor/components/EditorPage.tsx:50).
- Avoid introducing a second permission source.
- Keep the indicator compact; the editor is a work surface.
**What Could Go Wrong:**
- Showing read-only for loading state before mode is known.
- Passing redundant props when `useTypebot` already exposes mode.
**Stretch Goal:** Add a tooltip explaining why editing is disabled.
**Connects To:** Story 5 because you will use existing runtime state to improve UX.

## Story 5: Add a Progress Hint to the Public Chat Page Shell
**Difficulty:** Medium-Easy
**Estimated Time:** 3 hours
**Skills You'll Practice:** Viewer page reading, runtime props, safe fallback UI
**The Story:** As a visitor, I want the chat page shell to avoid visual flash before the bot loads so that the experience feels smoother.
**Acceptance Criteria:**
- [ ] The viewer still renders `Standard` with the same `typebot`, `font`, and `apiHost` props.
- [ ] The initial background fallback still respects color/none/image behavior.
- [ ] No public ID lookup behavior changes.
**Files You'll Likely Touch:** `apps/viewer/src/components/TypebotPageV3.tsx` because it controls the outer shell around `Standard` [apps/viewer/src/components/TypebotPageV3.tsx](../../apps/viewer/src/components/TypebotPageV3.tsx:51).
**High-Level Implementation Plan:**
1. Inspect the background fallback style.
2. Add a minimal loading affordance that does not cover the embed after init.
3. Keep `clearQueryParamsIfNecessary` unchanged.
**Tips:**
- `onInit` is already used by `Standard` [apps/viewer/src/components/TypebotPageV3.tsx](../../apps/viewer/src/components/TypebotPageV3.tsx:70).
- Use React state only if you need to hide the hint after init.
- Do not modify SSR Prisma lookup for this UI-only story.
**What Could Go Wrong:**
- A loading overlay could block chat input.
- Background handling could regress SSR flash prevention.
**Stretch Goal:** Respect reduced motion if you add any transition.
**Connects To:** Story 6 because next you add state/API behavior.

## Story 6: Add a Manual Save Status Refresh
**Difficulty:** Medium
**Estimated Time:** 5 hours
**Skills You'll Practice:** React Query mutation state, provider actions, UI wiring
**The Story:** As a builder user, I want to manually refresh the saved typebot from the server so that I can recover after a suspected stale editor state.
**Acceptance Criteria:**
- [ ] A refresh control is available in the editor header or board menu.
- [ ] Clicking it refetches the current typebot through existing query logic.
- [ ] Unsaved local changes are not silently discarded without user confirmation.
- [ ] Existing autosave behavior still works.
**Files You'll Likely Touch:** `apps/builder/src/features/editor/providers/TypebotProvider.tsx` because it has `refetchTypebot`, local state, and save state [apps/builder/src/features/editor/providers/TypebotProvider.tsx](../../apps/builder/src/features/editor/providers/TypebotProvider.tsx:104); `apps/builder/src/features/editor/components/BoardMenuButton.tsx` or `TypebotHeader.tsx` for UI.
**High-Level Implementation Plan:**
1. Add a context action that safely calls `refetchTypebot`.
2. Before refetching, compare local and remote using existing equality helper if available.
3. Add a UI control that calls the action.
4. Verify autosave and beforeunload behavior still make sense.
**Tips:**
- `refetchTypebot` already exists in `TypebotProvider` [apps/builder/src/features/editor/providers/TypebotProvider.tsx](../../apps/builder/src/features/editor/providers/TypebotProvider.tsx:104).
- Existing conflict UX uses toasts; consider matching that style [apps/builder/src/features/editor/providers/TypebotProvider.tsx](../../apps/builder/src/features/editor/providers/TypebotProvider.tsx:127).
- Do not bypass `setLocalTypebot`.
**What Could Go Wrong:**
- Discarding unsaved edits.
- Creating refetch loops.
- Adding an action to context without updating consumers safely.
**Stretch Goal:** Show last saved timestamp from `updatedAt`.
**Connects To:** Story 7 because you will add another small stateful editor feature.

## Story 7: Remember the Last Opened Right Panel Per Typebot
**Difficulty:** Medium
**Estimated Time:** 6 hours
**Skills You'll Practice:** URL state, local persistence, hook design
**The Story:** As a builder user, I want the editor to remember whether I last used preview or variables for a bot so that returning to the bot restores my workflow.
**Acceptance Criteria:**
- [ ] `rightPanel` URL query state still takes precedence when present.
- [ ] If no query state is present, the last panel for that typebot can be restored.
- [ ] `null`, `preview`, and `variables` are handled safely.
- [ ] Behavior is scoped per typebot ID.
**Files You'll Likely Touch:** `apps/builder/src/hooks/useRightPanel.ts` because it defines panel query state [apps/builder/src/hooks/useRightPanel.ts](../../apps/builder/src/hooks/useRightPanel.ts:1); `apps/builder/src/features/editor/components/EditorPage.tsx` because it reads the panel [apps/builder/src/features/editor/components/EditorPage.tsx](../../apps/builder/src/features/editor/components/EditorPage.tsx:77).
**High-Level Implementation Plan:**
1. Extend `useRightPanel` or create a wrapper hook that knows the typebot ID.
2. Store the last non-null panel in local storage with a typebot-scoped key.
3. Restore only when the URL does not already specify a panel.
4. Keep allowed values tied to `rightPanels`.
**Tips:**
- `parseAsStringLiteral(rightPanels)` is the source of valid values [apps/builder/src/hooks/useRightPanel.ts](../../apps/builder/src/hooks/useRightPanel.ts:3).
- Avoid reading local storage during SSR.
- Keep this feature outside durable `Typebot` data.
**What Could Go Wrong:**
- Hydration mismatch if local storage is read too early.
- Restoring a panel for the wrong typebot.
**Stretch Goal:** Add a setting to disable restore behavior.
**Connects To:** Story 8 because you will next add full-stack persistence rather than browser-only state.

## Story 8: Add an Internal Note Field to Typebots
**Difficulty:** Hard
**Estimated Time:** 10 hours
**Skills You'll Practice:** Prisma schema, Zod schemas, ORPC update path, editor UI
**The Story:** As a workspace member, I want to add an internal note to a typebot so that collaborators understand its purpose without affecting public visitors.
**Acceptance Criteria:**
- [ ] `internalNote` is persisted on draft `Typebot`.
- [ ] `internalNote` is not copied to `PublicTypebot` or exposed on public viewer pages.
- [ ] Editor UI allows write users to view/edit the note.
- [ ] Read/guest users can view the note only if existing permission rules allow reading the typebot.
- [ ] Updating the note uses existing conflict/autosave behavior.
**Files You'll Likely Touch:** `packages/prisma/postgresql/schema.prisma` for `Typebot` model [packages/prisma/postgresql/schema.prisma](../../packages/prisma/postgresql/schema.prisma:205); `packages/typebot/src/schemas/typebot.ts` for type schema [packages/typebot/src/schemas/typebot.ts](../../packages/typebot/src/schemas/typebot.ts:32); `apps/builder/src/features/typebot/api/handleUpdateTypebot.ts` for update pick/data [apps/builder/src/features/typebot/api/handleUpdateTypebot.ts](../../apps/builder/src/features/typebot/api/handleUpdateTypebot.ts:23); `apps/builder/src/features/editor/providers/TypebotProvider.tsx` for update payload [apps/builder/src/features/editor/providers/TypebotProvider.tsx](../../apps/builder/src/features/editor/providers/TypebotProvider.tsx:44); editor UI component you choose.
**High-Level Implementation Plan:**
1. Add nullable `internalNote` to Prisma `Typebot`.
2. Add it to typebot schema parsing.
3. Add it to update schema pick and Prisma update data.
4. Add it to `UpdateTypebotPayload`.
5. Build a small editor UI surface that calls `updateTypebot({ updates: { internalNote }, save: true })`.
6. Confirm publish handler does not write it to `PublicTypebot`.
**Tips:**
- Keep it off `PublicTypebot`; publish currently copies only runtime fields [apps/builder/src/features/typebot/api/handlePublishTypebot.ts](../../apps/builder/src/features/typebot/api/handlePublishTypebot.ts:171).
- Follow existing null/undefined update behavior carefully.
- Run `bunx nx sync` or Prisma generation if project references/schema require it.
**What Could Go Wrong:**
- Accidentally exposing internal notes publicly.
- Breaking typebot parsing for old rows.
- Autosave conflict if `updatedAt` is mishandled.
**Stretch Goal:** Add markdown preview for the internal note.
**Connects To:** Story 9 because it prepares you for changing runtime-visible data.

## Story 9: Add a Public "Last Published" Metadata Display
**Difficulty:** Hard
**Estimated Time:** 12 hours
**Skills You'll Practice:** publish flow, viewer SSR, public metadata, database fields
**The Story:** As a visitor, I want to see when a bot was last published so that I know the conversation is current.
**Acceptance Criteria:**
- [ ] Publish flow records a reliable published timestamp.
- [ ] Viewer page receives the timestamp through its published typebot lookup.
- [ ] Public UI displays the timestamp in a non-intrusive way.
- [ ] Draft editor updates do not change the public timestamp until publish.
**Files You'll Likely Touch:** `packages/prisma/postgresql/schema.prisma` for `PublicTypebot.updatedAt` or new field [packages/prisma/postgresql/schema.prisma](../../packages/prisma/postgresql/schema.prisma:266); `apps/builder/src/features/typebot/api/handlePublishTypebot.ts` for update/create timestamp [apps/builder/src/features/typebot/api/handlePublishTypebot.ts](../../apps/builder/src/features/typebot/api/handlePublishTypebot.ts:171); `apps/viewer/src/pages/[[...publicId]].tsx` for selecting and passing metadata [apps/viewer/src/pages/[[...publicId]].tsx](../../apps/viewer/src/pages/[[...publicId]].tsx:113); `apps/viewer/src/components/TypebotPageV3.tsx` for display [apps/viewer/src/components/TypebotPageV3.tsx](../../apps/viewer/src/components/TypebotPageV3.tsx:51).
**High-Level Implementation Plan:**
1. Decide whether `PublicTypebot.updatedAt` already satisfies the product meaning.
2. If yes, select it in viewer lookup and pass it through `ClientPublishedTypebot`.
3. If no, add an explicit field and set it in publish create/update branches.
4. Render a small timestamp outside the chat input path.
5. Verify draft edits do not alter the public timestamp.
**Tips:**
- Publish update already sets `updatedAt: new Date()` for existing public typebots [apps/builder/src/features/typebot/api/handlePublishTypebot.ts](../../apps/builder/src/features/typebot/api/handlePublishTypebot.ts:171).
- Viewer currently selects only runtime display fields [apps/viewer/src/pages/[[...publicId]].tsx](../../apps/viewer/src/pages/[[...publicId]].tsx:116).
- Be careful with time zones and formatting.
**What Could Go Wrong:**
- Showing draft `Typebot.updatedAt` instead of publish timestamp.
- Making the timestamp too visually prominent on a public chat page.
- Forgetting custom-domain lookup path.
**Stretch Goal:** Hide the timestamp behind a theme/settings option.
**Connects To:** Story 10 because it introduces architectural choice and public runtime behavior.

## Story 10: Add a Cached Public Typebot Resolver
**Difficulty:** Expert
**Estimated Time:** 20+ hours
**Skills You'll Practice:** caching, invalidation, viewer SSR, publish invalidation, architecture design
**The Story:** As a platform operator, I want public typebot page resolution to be cacheable so that high-traffic bots reduce database load without serving stale published data.
**Acceptance Criteria:**
- [ ] Public ID and custom-domain lookups can use a cache.
- [ ] Publishing invalidates or refreshes the cached public typebot.
- [ ] Suspended/archived/closed state is not served incorrectly.
- [ ] Cache behavior is observable in development logs or tests.
- [ ] Failure falls back safely to database lookup.
**Files You'll Likely Touch:** `apps/viewer/src/pages/[[...publicId]].tsx` because it does public ID/custom-domain Prisma lookup [apps/viewer/src/pages/[[...publicId]].tsx](../../apps/viewer/src/pages/[[...publicId]].tsx:113); `apps/builder/src/features/typebot/api/handlePublishTypebot.ts` because publish changes runtime data [apps/builder/src/features/typebot/api/handlePublishTypebot.ts](../../apps/builder/src/features/typebot/api/handlePublishTypebot.ts:171); `packages/lib/src/redis` or related Redis client if using existing Redis layer; `docker-compose.dev.yml` because local Redis is available [docker-compose.dev.yml](../../docker-compose.dev.yml:36).
**High-Level Implementation Plan:**
1. Find existing Redis/cache helpers in `packages/lib`.
2. Extract viewer public typebot lookup into a small reusable resolver function.
3. Add cache read/write around public ID and custom-domain resolver output.
4. Invalidate cache after publish update/create.
5. Add tests or dev logging to prove cache hit/miss behavior.
6. Document fallback behavior when cache is unavailable.
**Tips:**
- Do not cache draft `Typebot` data for public visitors.
- Include suspension/archive/closed flags in the cached shape or revalidate them.
- Cache keys should distinguish public ID and custom domain.
- Keep the resolver typed with the existing `ClientPublishedTypebot` shape [apps/viewer/src/pages/[[...publicId]].tsx](../../apps/viewer/src/pages/[[...publicId]].tsx:254).
**What Could Go Wrong:**
- Serving stale bots after publish.
- Serving a suspended workspace bot from cache.
- Cache key collision between custom domain and public ID.
**Stretch Goal:** Add cache metrics to telemetry.
**Connects To:** This is the capstone story because it touches performance, correctness, runtime architecture, and publish invalidation.

