# Tier 3 Senior Missions

### Mission 18: Reverse-Engineer the Architecture Decisions
**Tier:** Senior
**Time Estimate:** 60 minutes
**Goal:** Explain why the system separates builder, viewer, packages, draft typebots, and public typebots.
**The Concept:** Senior engineers infer decisions from code shape: the factory separates design, packaging, and public kiosk runtime.
**Design Intent Before You Read the Code:** Compare draft editing [apps/builder/src/features/editor/providers/TypebotProvider.tsx](../../apps/builder/src/features/editor/providers/TypebotProvider.tsx:93), publishing [apps/builder/src/features/typebot/api/handlePublishTypebot.ts](../../apps/builder/src/features/typebot/api/handlePublishTypebot.ts:171), and viewer runtime [apps/viewer/src/pages/[[...publicId]].tsx](../../apps/viewer/src/pages/[[...publicId]].tsx:63).
**Find It In The Code:**

```ts
// handlePublishTypebot lines 171-192
await prisma.publicTypebot.updateMany({
  data: {
    edges: z.array(edgeSchema).parse(existingTypebot.edges), // parse draft JSON
    groups: parseGroups(existingTypebot.groups, { typebotVersion: existingTypebot.version }), // runtime-ready groups
    settings: settingsSchema.parse(existingTypebot.settings), // validated settings
    theme: themeSchema.parse(existingTypebot.theme), // validated theme
  },
});
```

**The Aha Moment:** Publishing is a contract boundary, not just a visibility flag.
**Socratic Checkpoint:** 1. Why separate draft and public data? 2. Why parse during publish? 3. What risk checks happen before publish? 4. Why is viewer SSR? 5. What would serving draft data break? How to self-grade: strong answers discuss safety, stability, and runtime performance.
**Connects To:** Mission 19 and Mission 22.

### Mission 19: Find the Bugs Before They Happen
**Tier:** Senior
**Time Estimate:** 55 minutes
**Goal:** Predict failure modes before reading tests.
**The Concept:** Senior review is pre-debugging: imagine the user-visible symptom, then find the boundary that could produce it.
**Design Intent Before You Read the Code:** Focus on conflict, auth, origin, expiry, and persistence.
**Find It In The Code:** Inspect conflict [apps/builder/src/features/typebot/api/handleUpdateTypebot.ts](../../apps/builder/src/features/typebot/api/handleUpdateTypebot.ts:111), auth [packages/config/src/orpc/builder/middlewares.ts](../../packages/config/src/orpc/builder/middlewares.ts:47), origin [packages/bot-engine/src/api/handleStartChat.ts](../../packages/bot-engine/src/api/handleStartChat.ts:99), expiry [packages/bot-engine/src/api/handleContinueChat.ts](../../packages/bot-engine/src/api/handleContinueChat.ts:50), and transaction [packages/bot-engine/src/saveStateToDatabase.ts](../../packages/bot-engine/src/saveStateToDatabase.ts:92).

```ts
// handleUpdateTypebot lines 111-120
if (typebot.updatedAt && existingTypebot.updatedAt.getTime() > typebot.updatedAt.getTime() + conflictMarginMs && !overwrite)
  throw new ORPCError("CONFLICT", { message: "Found newer version of the typebot in database" }); // protects collaborator changes
```

**The Aha Moment:** Most bugs live at boundaries between time, identity, validation, and persistence.
**Socratic Checkpoint:** 1. What stale-data bug is prevented? 2. What origin bug is prevented? 3. What session bug is prevented? 4. What transaction bug could still happen? 5. What log leak is prevented? How to self-grade: strong answers pair symptom with code boundary.
**Connects To:** Mission 20 and Mission 23.

### Mission 20: The Bug Injection Challenge
**Tier:** Senior
**Time Estimate:** 60 minutes
**Goal:** Design tests for realistic bugs without changing production code.
**The Concept:** Inject bugs in your head, then write a test that would catch them.
**Design Intent Before You Read the Code:** Use existing chat tests as the style reference.
**Find It In The Code:** Read [apps/viewer/src/test/chat.spec.ts](../../apps/viewer/src/test/chat.spec.ts:35).

```ts
// lines 99-117
const { sessionId, messages, input, resultId } = await (await request.post(`/api/v1/typebots/${publicId}/startChat`, { data: { isOnlyRegistering: false } })).json(); // exercise public route
expect(resultId).toBeDefined(); // proves the response carries a result ID
const result = await prisma.result.findUnique({ where: { id: resultId } }); // null when no row exists
expect(result).toBeDefined(); // null is "defined": this line can never fail
```

**The Aha Moment:** A good test proves the user-visible behavior and the persistence side effect, and this one only *looks* like it does. The bug to inject first is already here: delete the result write and the test still passes, because `findUnique` returns `null` and `toBeDefined()` accepts `null` (`apps/viewer/src/test/chat.spec.ts:110-115`). Your first fix is `expect(result).not.toBeNull()`.
**Check:** for each of your five bug tests, name the one-line production change that would make it fail. If you can't name one, the test has the same flaw as line 115.
**Socratic Checkpoint:** 1. Which bug would a missing `resultId` indicate? 2. How would you test expired session? 3. How would you test public origin rejection? 4. How would you test invalid email loop? 5. How would you avoid brittle message text? How to self-grade: strong answers include API request, assertion, and persistence check.
**Connects To:** Mission 23.

### Mission 21: Performance X-Ray
**Tier:** Senior
**Time Estimate:** 50 minutes
**Goal:** Identify hot paths and cheap wins.
**The Concept:** Performance review asks which factory stations run on every drag, every save, or every chat message.
**Design Intent Before You Read the Code:** Look at graph movement, equality checks, and database transactions.
**Find It In The Code:** Inspect graph transforms [apps/builder/src/features/graph/components/Graph.tsx](../../apps/builder/src/features/graph/components/Graph.tsx:128), save equality [apps/builder/src/features/editor/providers/TypebotProvider.tsx](../../apps/builder/src/features/editor/providers/TypebotProvider.tsx:226), undo equality [apps/builder/src/features/editor/hooks/useUndo.ts](../../apps/builder/src/features/editor/hooks/useUndo.ts:86), and session transaction [packages/bot-engine/src/saveStateToDatabase.ts](../../packages/bot-engine/src/saveStateToDatabase.ts:46).

```tsx
// Graph lines 128-145
const [debouncedGraphPosition] = useDebounce(graphPosition, 200); // reduce global updates
const transform = useMemo(() => `translate(${...}) scale(${graphPosition.scale})`, [graphPosition]); // GPU-friendly movement
useEffect(() => { setGlobalGraphPosition({ x, y, scale }); }, [debouncedGraphPosition]); // publish less often
```

**The Aha Moment:** The graph already uses transform/debounce patterns; the risky future cost is large-object equality and graph-size growth.
**Socratic Checkpoint:** 1. What runs during dragging? 2. What runs during autosave? 3. What scales with graph size? 4. What database work is batched? 5. What metric would you collect first? How to self-grade: strong answers distinguish render, CPU, and DB cost.
**Connects To:** Mission 24.

### Mission 22: The Security Audit
**Tier:** Senior
**Time Estimate:** 60 minutes
**Goal:** Audit auth, origin, data exposure, and publish safety.
**The Concept:** Security asks who can enter, what they can touch, and what leaks back out.
**Design Intent Before You Read the Code:** Follow one protected builder route and one public runtime route.
**Find It In The Code:** Read middleware [packages/config/src/orpc/builder/middlewares.ts](../../packages/config/src/orpc/builder/middlewares.ts:47), update route [apps/builder/src/features/typebot/api/router.ts](../../apps/builder/src/features/typebot/api/router.ts:86), publish guard [apps/builder/src/features/typebot/api/handlePublishTypebot.ts](../../apps/builder/src/features/typebot/api/handlePublishTypebot.ts:76), origin/log filtering [packages/bot-engine/src/api/handleStartChat.ts](../../packages/bot-engine/src/api/handleStartChat.ts:99).

```ts
// handleStartChat lines 148-149
logs: logs?.filter(filterPotentiallySensitiveLogs), // live public API does not return raw sensitive logs
clientSideActions, // only intended client actions are returned
```

**The Aha Moment:** Public runtime endpoints need different scrutiny than authenticated builder endpoints.
**Socratic Checkpoint:** 1. Which procedures require auth? 2. Where is write permission checked? 3. Where is public origin checked? 4. Where are logs filtered? 5. What should a new public endpoint never return? How to self-grade: strong answers include actor, route, data, and leak risk.
**Connects To:** Mission 23.

### Mission 23: Write the Test That Doesn't Exist
**Tier:** Senior
**Time Estimate:** 70 minutes
**Goal:** Design a missing test around a risky behavior.
**The Concept:** Missing tests are unguarded conveyor belts. Add a sensor where breakage would hurt most.
**Design Intent Before You Read the Code:** Target stale update conflict because it protects user work.
**Find It In The Code:** Read [apps/builder/src/features/typebot/api/handleUpdateTypebot.ts](../../apps/builder/src/features/typebot/api/handleUpdateTypebot.ts:111), builder test target [apps/builder/package.json](../../apps/builder/package.json:33), and existing API test style [apps/viewer/src/test/chat.spec.ts](../../apps/viewer/src/test/chat.spec.ts:35).

```ts
// desired test shape, grounded in handleUpdateTypebot lines 111-120
await expect(handleUpdateTypebot({ input: { typebotId, typebot: { updatedAt: staleDate }, overwrite: false }, context: { user } }))
  .rejects.toMatchObject({ code: "CONFLICT" }); // stale draft cannot overwrite newer DB state
```

**The Aha Moment:** The best missing test protects a human's work from being silently overwritten.
**Socratic Checkpoint:** 1. What data fixture do you need? 2. How will you make DB `updatedAt` newer? 3. What should happen with `overwrite: false`? 4. What should happen with `overwrite: true`? 5. Which Nx command should run it? How to self-grade: strong answers specify fixture, action, assertion, and command.
**Connects To:** Mission 24.

### Mission 24: The Git History Tells a Story
**Tier:** Senior
**Time Estimate:** 45 minutes
**Goal:** Learn to infer system evolution from plausible commits and code landmarks.
**The Concept:** History is sediment: APIs, migrations, and compatibility code reveal previous product decisions.
**Design Intent Before You Read the Code:** Look for compatibility and evolution markers.
**Find It In The Code:** Inspect old/new typebot versions [packages/typebot/src/schemas/typebot.ts](../../packages/typebot/src/schemas/typebot.ts:32), legacy chat endpoints [packages/bot-engine/src/api/router.ts](../../packages/bot-engine/src/api/router.ts:124), session retrocompatibility [packages/chat-session/src/queries/getSession.ts](../../packages/chat-session/src/queries/getSession.ts:12), and workflow server layering [apps/workflows/src/index.ts](../../apps/workflows/src/index.ts:50).

```ts
// packages/chat-session/src/queries/getSession.ts lines 12-19
const parsedState = z.preprocess((val) => {
  if (val && typeof val === "object" && Object.keys(val).length === 0) return null; // old sessions
  return val;
}, sessionStateSchema.nullable()).parse(session.state); // current parser
```

**The Aha Moment:** Compatibility code is a historical document; it tells you what production once stored.
**Socratic Checkpoint:** 1. What old shape is handled? 2. Which endpoints are deprecated? 3. Why support Typebot V5 and V6? 4. What does workflows add architecturally? 5. What commit message would explain this code? How to self-grade: strong answers infer product evolution from concrete code.
**Connects To:** Mission 25 in `04-reference-artifacts.md`.

