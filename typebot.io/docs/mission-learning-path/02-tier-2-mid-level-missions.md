# Tier 2 Mid-Level Missions

### Mission 9: State Has a Home and a Reason
**Tier:** Mid-Level
**Time Estimate:** 45 minutes
**Goal:** Separate durable editor state from transient graph state.
**The Concept:** The typebot blueprint belongs in the design office; mouse selection belongs on the workbench.
**Design Intent Before You Read the Code:** `TypebotProvider` owns the editable bot and save lifecycle; `useSelectionStore` owns graph selection, coordinates, clipboard, and drag state.
**Find It In The Code:** Open [apps/builder/src/features/editor/providers/TypebotProvider.tsx](../../apps/builder/src/features/editor/providers/TypebotProvider.tsx:165) and [apps/builder/src/features/graph/hooks/useSelectionStore.ts](../../apps/builder/src/features/graph/hooks/useSelectionStore.ts:10).

```tsx
// TypebotProvider lines 165-176
const [localTypebot, { undo, redo, set: setLocalTypebot }] = useUndo<TypebotV6>(undefined, { isReadOnly }); // durable draft history

// useSelectionStore lines 10-22
type SelectionStore = {
  focusedElementsId: string[]; // current UI selection
  elementsCoordinates: CoordinatesMap | undefined; // canvas positions
  isDraggingGraph: boolean; // transient gesture state
};
```

**The Aha Moment:** State ownership follows persistence: typebot changes save to the server; selection changes do not.
**Socratic Checkpoint:** 1. Which state is persisted? 2. Which state is transient? 3. Why sync coordinates on undo/redo? 4. What would go wrong if selection lived in `TypebotProvider`? 5. What would go wrong if `localTypebot` lived in Zustand? How to self-grade: strong answers name state lifetime and owner.
**Connects To:** Mission 10 and Mission 14.

### Mission 10: The Custom Hook Ecosystem
**Tier:** Mid-Level
**Time Estimate:** 40 minutes
**Goal:** Read hooks as reusable state/side-effect policies.
**The Concept:** Hooks are reusable tools in the builder workshop: one opens drawers from URL state, another saves drafts after inactivity.
**Design Intent Before You Read the Code:** `useRightPanel` stores UI state in the URL; `useAutoSave` debounces and saves on visibility change.
**Find It In The Code:** Read [apps/builder/src/hooks/useRightPanel.ts](../../apps/builder/src/hooks/useRightPanel.ts:1) and [apps/builder/src/hooks/useAutoSave.ts](../../apps/builder/src/hooks/useAutoSave.ts:4).

```ts
// useRightPanel lines 3-9
const rightPanels = ["preview", "variables"] as const; // only allowed panel names
export const useRightPanel = () =>
  useQueryState<(typeof rightPanels)[number]>("rightPanel", parseAsStringLiteral(rightPanels)); // URL-backed state

// useAutoSave lines 17-31
const [debouncedItem] = useDebounce(item, debounceTimeout); // avoid saving every keystroke
useEffect(() => { handler(); }, [debouncedItem]); // save when debounced data changes
```

**The Aha Moment:** Hooks encode policy, not just convenience.
**Socratic Checkpoint:** 1. Why use a string literal list? 2. Why store right panel in query string? 3. Why debounce autosave? 4. What does visibilitychange protect? 5. What dependency risk exists? How to self-grade: strong answers identify policy and failure mode.
**Connects To:** Mission 11 and Mission 21.

### Mission 11: Side Effects Are Promises to the System
**Tier:** Mid-Level
**Time Estimate:** 45 minutes
**Goal:** Trace autosave, route-change save, and beforeunload protection.
**The Concept:** A side effect is a promise: "when this happens, I will notify or protect the rest of the system."
**Design Intent Before You Read the Code:** `TypebotProvider` saves on debounce, route change, and warns before refreshing with unsaved changes.
**Find It In The Code:** Open [apps/builder/src/features/editor/providers/TypebotProvider.tsx](../../apps/builder/src/features/editor/providers/TypebotProvider.tsx:261).

```tsx
// lines 261-278
useAutoSave({ handler: saveTypebot, item: localTypebot, debounceTimeout: autoSaveTimeout }, [saveTypebot, localTypebot]); // timed save

useEffect(() => {
  const handleSaveTypebot = () => { saveTypebot(); }; // route-leave save
  Router.events.on("routeChangeStart", handleSaveTypebot);
  return () => Router.events.off("routeChangeStart", handleSaveTypebot); // cleanup promise
}, [saveTypebot]);
```

**The Aha Moment:** Editor reliability is not one save button; it is a network of side effects.
**Socratic Checkpoint:** 1. What three save/protection moments exist? 2. Where is cleanup handled? 3. Why does beforeunload depend on equality? 4. What can happen if dependencies are wrong? 5. What user data is at risk? How to self-grade: strong answers cite lines 261-298.
**Connects To:** Mission 15 and Mission 23.

### Mission 12: The Full API Contract
**Tier:** Mid-Level
**Time Estimate:** 50 minutes
**Goal:** Map route metadata, input, output, handler, and client usage.
**The Concept:** An API contract is a shipping label: route, payload, return shape, and handler destination.
**Design Intent Before You Read the Code:** ORPC route declarations make APIs discoverable and typed.
**Find It In The Code:** Read [apps/builder/src/features/typebot/api/router.ts](../../apps/builder/src/features/typebot/api/router.ts:70), [apps/builder/src/lib/queryClient.ts](../../apps/builder/src/lib/queryClient.ts:69), and [apps/builder/src/features/editor/providers/TypebotProvider.tsx](../../apps/builder/src/features/editor/providers/TypebotProvider.tsx:104).

```ts
// queryClient lines 69-79
const link = new RPCLink({ url: () => typeof window === "undefined" ? `${env.NEXTAUTH_URL}/api/orpc` : `${window.location.origin}/api/orpc` }); // route endpoint
export const orpcClient: RouterClient<AppRouter> = createORPCClient(link); // server router type crosses to client
export const orpc = createTanstackQueryUtils(orpcClient); // query/mutation helpers
```

**The Aha Moment:** The frontend does not hand-write fetch URLs for core builder data; it consumes typed router utilities.
**Socratic Checkpoint:** 1. Where is server router type imported? 2. What does `queryOptions` come from? 3. Which file declares output shape? 4. Which file handles errors globally? 5. Why is this safer than ad hoc `fetch`? How to self-grade: strong answers name client and server contract files.
**Connects To:** Mission 13 and Mission 14.

### Mission 13: The Middleware Chain
**Tier:** Mid-Level
**Time Estimate:** 45 minutes
**Goal:** Understand public, optional-user, authenticated, and protected procedures.
**The Concept:** Middleware is the gate system in the chatbot factory: visitors can enter some doors, employees need badges for others.
**Design Intent Before You Read the Code:** Builder and viewer define similar middleware stacks with different auth messages and webhook exceptions.
**Find It In The Code:** Open [packages/config/src/orpc/builder/middlewares.ts](../../packages/config/src/orpc/builder/middlewares.ts:47) and [packages/config/src/orpc/viewer/middlewares.ts](../../packages/config/src/orpc/viewer/middlewares.ts:47).

```ts
// builder middlewares lines 47-66
const requireAuth = oo.spec(
  os.middleware(async ({ next, context }) => {
    const user = await context.authenticate(); // adapter-provided auth
    if (user) return next({ context: { ...context, user } }); // enrich context
    throw new ORPCError("UNAUTHORIZED", { message: "You must be logged in to access this resource" });
  }),
  { security: [{ bearerAuth: [] }] }, // OpenAPI security metadata
);
```

**The Aha Moment:** Auth is not repeated inside every route; routes choose the correct procedure.
**Socratic Checkpoint:** 1. What does `requireAuth` add to context? 2. What does optional user do? 3. Which route should write operations use? 4. Why add OpenAPI security metadata? 5. Why are webhook paths special? How to self-grade: strong answers connect middleware to route declarations.
**Connects To:** Mission 22.

### Mission 14: End-to-End Feature Trace
**Tier:** Mid-Level
**Time Estimate:** 70 minutes
**Goal:** Trace public chat from page request to database save and response.
**The Concept:** A published bot is like a public kiosk: viewer finds the kiosk, Standard starts the session, bot-engine asks the next question, Prisma records the interaction.
**Design Intent Before You Read the Code:** Follow the public path, not preview.
**Find It In The Code:** Read [apps/viewer/src/pages/[[...publicId]].tsx](../../apps/viewer/src/pages/[[...publicId]].tsx:63), [apps/viewer/src/components/TypebotPageV3.tsx](../../apps/viewer/src/components/TypebotPageV3.tsx:70), [packages/bot-engine/src/api/router.ts](../../packages/bot-engine/src/api/router.ts:68), [packages/bot-engine/src/api/handleStartChat.ts](../../packages/bot-engine/src/api/handleStartChat.ts:71), and [packages/bot-engine/src/saveStateToDatabase.ts](../../packages/bot-engine/src/saveStateToDatabase.ts:26).

```ts
// handleStartChat lines 99-127
assertOriginIsAllowed(origin, { allowedOrigins: newSessionState.allowedOrigins, iframeReferrerOrigin }); // security boundary
const session = await saveStateToDatabase({
  session: { state: newSessionState }, // runtime state
  sessionId: { type: "new", id: sessionId }, // new chat session
  input, logs, clientSideActions, visitedEdges, setVariableHistory, // execution artifacts
});
```

**The Aha Moment:** The response to the UI is produced only after runtime state has been generated and saved.
**Socratic Checkpoint:** 1. Where is published bot loaded? 2. What component starts the embed? 3. Which route starts chat? 4. Where is origin checked? 5. Where is Result upserted? How to self-grade: strong answers draw the full chain with file names.
**Connects To:** Mission 19 and Mission 23.

### Mission 15: Read the Diff Like an Engineer
**Tier:** Mid-Level
**Time Estimate:** 45 minutes
**Goal:** Practice review order for a realistic change.
**The Concept:** A diff is a proposed rerouting of the factory line; review it from input to output, not from top to bottom.
**Design Intent Before You Read the Code:** Use "add `riskLevel` display in editor header" as a hypothetical.
**Find It In The Code:** Inspect `riskLevel` schema/model [packages/prisma/postgresql/schema.prisma](../../packages/prisma/postgresql/schema.prisma:205), provider payload [apps/builder/src/features/editor/providers/TypebotProvider.tsx](../../apps/builder/src/features/editor/providers/TypebotProvider.tsx:44), and suspicious banner usage [apps/builder/src/features/editor/components/EditorPage.tsx](../../apps/builder/src/features/editor/components/EditorPage.tsx:28).

```tsx
// EditorPage lines 28-39
const isSuspicious = typebot?.riskLevel === 100 && !workspace?.isVerified; // domain condition
{isSuspicious && <SuspectedTypebotBanner typebotId={typebot.id} />} // UI consequence
```

**The Aha Moment:** Good diff review follows data ownership before UI appearance.
**Socratic Checkpoint:** 1. Is the field in Prisma? 2. Is it in schema? 3. Is it fetched? 4. Is it safe to show? 5. Is there test coverage? How to self-grade: strong answers order the review by boundary.
**Connects To:** Mission 18 and Mission 22.

### Mission 16: Composition Over Inheritance
**Tier:** Mid-Level
**Time Estimate:** 35 minutes
**Goal:** See how UI behavior is composed from small components/providers.
**The Concept:** Blocks are not subclasses; they are cards assembled from labels, icons, layouts, and special cases.
**Design Intent Before You Read the Code:** `BlockCard` delegates forged blocks and composes layout/icon/label for core blocks.
**Find It In The Code:** Read [apps/builder/src/features/editor/components/BlockCard.tsx](../../apps/builder/src/features/editor/components/BlockCard.tsx:33).

```tsx
// lines 33-47
if (isForgedBlockType(props.type)) {
  return <ForgedBlockCard type={props.type} onMouseDown={props.onMouseDown} />; // extension point
}
case BubbleBlockType.EMBED:
  return <BlockCardLayout {...props} tooltip={t("blocks.bubbles.embed.blockCard.tooltip")}>
    <BlockIcon type={props.type} /> // reusable visual
    <BlockLabel type={props.type} /> // reusable text
  </BlockCardLayout>;
```

**The Aha Moment:** New block UI should extend composition points rather than create parallel card systems.
**Socratic Checkpoint:** 1. What handles forged blocks? 2. What do core blocks share? 3. Where is plan badge added? 4. Why is this easier to change? 5. What anti-pattern would duplicate layout? How to self-grade: strong answers name extension and shared pieces.
**Connects To:** Mission 18.

### Mission 17: TypeScript's Hidden Work
**Tier:** Mid-Level
**Time Estimate:** 50 minutes
**Goal:** Notice where inference protects the project quietly.
**The Concept:** TypeScript is the factory checklist that prevents the wrong part from fitting into the wrong slot.
**Design Intent Before You Read the Code:** Look for inferred types from schemas and router types, not explicit annotations everywhere.
**Find It In The Code:** Read [packages/chat-api/src/schemas.ts](../../packages/chat-api/src/schemas.ts:61), [apps/builder/src/lib/queryClient.ts](../../apps/builder/src/lib/queryClient.ts:76), and [apps/builder/src/features/editor/providers/TypebotProvider.tsx](../../apps/builder/src/features/editor/providers/TypebotProvider.tsx:61).

```ts
// packages/chat-api/src/schemas.ts lines 61-65
export const messageSchema = z.preprocess(
  (val) => (typeof val === "string" ? { type: "text", text: val } : val), // compatibility input
  z.discriminatedUnion("type", [...inputMessageSchemas, commandMessageSchema]), // safe branches
);
export type Message = z.infer<typeof messageSchema>; // inferred once
```

**The Aha Moment:** The best types here often come from one runtime schema, not a manually duplicated interface.
**Socratic Checkpoint:** 1. What does `z.infer` prevent? 2. Where does router typing reach the client? 3. What does `SetTypebot` allow? 4. Where are casts still present? 5. How would you reduce one cast? How to self-grade: strong answers mention inference and remaining escape hatches.
**Connects To:** Mission 23.

