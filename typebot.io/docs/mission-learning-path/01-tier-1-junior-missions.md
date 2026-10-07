# Tier 1 Junior Missions

### Mission 1: The App's Heartbeat
**Tier:** Junior
**Time Estimate:** 25 minutes
**Goal:** Identify how the builder app wraps every page.
**The Concept:** The app shell is the factory floor: every worker station receives power, identity, translations, theme, data cache, and workspace context before doing specialized work.
**Design Intent Before You Read the Code:** `apps/builder/src/pages/_app.tsx` owns global providers. If provider order is wrong, hooks deeper in the tree fail or render without required context.
**Find It In The Code:** Open [apps/builder/src/pages/_app.tsx](../../apps/builder/src/pages/_app.tsx:57).

```tsx
// lines 57-79
<TolgeeProvider tolgee={ssrTolgee}> // translation context
  <NuqsAdapter> // URL query-state context
    <ThemeProvider attribute="class"> // theme class on DOM
     <TooltipProvider> // tooltip context (line 66)
      <QueryClientProvider client={queryClient}> // server-state cache
        <SessionProvider session={pageProps.session}> // auth session
          <UserProvider> // current user abstraction
            <TypebotProvider typebotId={typebotId}> // current bot draft
              <WorkspaceProvider typebotId={typebotId}> // current workspace
                <Component {...pageProps} /> // page finally runs here
```

**The Aha Moment:** Most builder pages are not standalone; they assume this provider stack exists. Notice too that `TypebotProvider` wraps *every* page, including ones where `router.query.typebotId` is `undefined` (line 55), so the provider has to behave sensibly with no bot. And `ToastProvider` is a sibling of `QueryClientProvider` (lines 80-82), not inside it, which is why toasts survive the page re-rendering.
**Socratic Checkpoint:** 1. Which provider gives ORPC/TanStack Query cache? 2. Which provider gives auth? 3. Why is `typebotId` read from the router? 4. Why are toasts outside the page component? 5. What breaks if `TypebotProvider` is removed? How to self-grade: strong answers cite lines 55-79, name the provider, and describe one hook that would lose context.
**Connects To:** Mission 2 because folder ownership makes more sense after the app shell; Mission 9 because state ownership starts here.

### Mission 2: The Folder Mental Map
**Tier:** Junior
**Time Estimate:** 30 minutes
**Goal:** Separate app folders from shared package folders.
**The Concept:** The repo is a chatbot factory campus: `apps` are buildings where users enter, `packages` are shared machines used by multiple buildings.
**Design Intent Before You Read the Code:** Builder and viewer are Next apps; bot-engine, typebot, chat-api, chat-session, prisma, and UI are shared packages. Cross-package imports are normal in this monorepo.
**Find It In The Code:** Read root scripts [package.json](../../package.json:29), builder deps [apps/builder/package.json](../../apps/builder/package.json:46), viewer deps [apps/viewer/package.json](../../apps/viewer/package.json:49), and Prisma scripts [packages/prisma/package.json](../../packages/prisma/package.json:21).

```json
// package.json lines 21-24
"postinstall": "cd packages/env && bun run compile && nx db:generate prisma", // generated env + Prisma
"dev": "nx run-many --configuration=development -t dev,watch-deps -p builder,viewer,workflows" // three main services
```

**The Aha Moment:** App code is intentionally thin at the edges because shared packages carry reusable domain behavior.
**Socratic Checkpoint:** 1. Which app runs on port 3001? 2. Which package owns Prisma scripts? 3. Which package owns chat execution routes? 4. Why does builder depend on `@typebot.io/bot-engine`? 5. What is the risk of editing shared packages casually? How to self-grade: strong answers name exact package files and explain shared blast radius.
**Connects To:** Mission 3 because shared packages expose TypeScript contracts.

### Mission 3: TypeScript Is a Contract
**Tier:** Junior
**Time Estimate:** 35 minutes
**Goal:** See how Zod schemas become TypeScript contracts.
**The Concept:** A Typebot flow is a package leaving the factory; Zod is the quality-control scanner before it moves to another station.
**Design Intent Before You Read the Code:** Database JSON is flexible, so the app parses it at runtime and infers TypeScript types from those schemas.
**Find It In The Code:** Read [packages/typebot/src/schemas/typebot.ts](../../packages/typebot/src/schemas/typebot.ts:32) and [packages/chat-api/src/schemas.ts](../../packages/chat-api/src/schemas.ts:59).

```ts
// packages/typebot/src/schemas/typebot.ts lines 72-77
export const typebotSchema = z.preprocess(
  preprocessTypebot, // normalize older persisted shapes
  z.discriminatedUnion("version", [typebotV6Schema, typebotV5Schema]), // choose schema by version
);
export type Typebot = TypebotV5 | TypebotV6; // inferred domain type
```

**The Aha Moment:** TypeScript tells developers what should be true; Zod checks whether runtime data actually is true.
**Socratic Checkpoint:** 1. Why discriminate on `version`? 2. Why preprocess? 3. Where is `TypebotV6` inferred? 4. What happens if Prisma JSON is malformed? 5. Why is this better than trusting `any`? How to self-grade: strong answers mention runtime validation and old-schema compatibility.
**Connects To:** Mission 12 because API contracts use the same schema idea.

### Mission 4: Your First React Component
**Tier:** Junior
**Time Estimate:** 20 minutes
**Goal:** Read a small component without getting distracted.
**The Concept:** A small component is a labeled station on the factory floor: it receives props, renders UI, and sends the user somewhere useful.
**Design Intent Before You Read the Code:** `NotFoundPage` should be boring. Boring components are valuable because their behavior is obvious.
**Find It In The Code:** Open [apps/builder/src/components/NotFoundPage.tsx](../../apps/builder/src/components/NotFoundPage.tsx:7).

```tsx
// lines 7-18
export const NotFoundPage = ({ resourceName }: Props) => { // prop names the missing thing
  return (
    <div className="flex justify-center items-center w-full h-screen">
      <p className="text-xl">{resourceName} not found.</p> // user-facing result
      <ButtonLink href="/typebots"> // recovery action
        <ArrowLeft01Icon />
        Dashboard
```

**The Aha Moment:** A good component makes its inputs and escape path obvious.
**Socratic Checkpoint:** 1. What prop controls the text? 2. Where does the button go? 3. What dependency provides the icon? 4. Is there business logic here? 5. Why is that good? How to self-grade: strong answers separate rendering, props, and navigation.
**Connects To:** Mission 6 because props are typed contracts.

### Mission 5: Your First Node.js Route
**Tier:** Junior
**Time Estimate:** 30 minutes
**Goal:** Read a tiny backend route and a real ORPC route.
**The Concept:** Backend routes are service desks: they validate the request, check who is asking, do work, and hand back a typed receipt.
**Design Intent Before You Read the Code:** Start with health, then compare to `getTypebot`.
**Find It In The Code:** Read [apps/builder/src/app/api/router.ts](../../apps/builder/src/app/api/router.ts:32) and [apps/builder/src/features/typebot/api/router.ts](../../apps/builder/src/features/typebot/api/router.ts:70).

```ts
// apps/builder/src/features/typebot/api/router.ts lines 70-84
const getTypebot = publicProcedureWithOptionalUser // optional auth
  .route({ method: "GET", path: "/v1/typebots/{typebotId}" }) // HTTP mapping
  .input(getTypebotInputSchema) // request shape
  .output(z.object({ typebot: typebotSchema, currentUserMode: z.enum(["guest", "read", "write"]) })) // response shape
  .handler(handleGetTypebot); // business logic
```

**The Aha Moment:** ORPC makes the route contract readable before you open the handler.
**Socratic Checkpoint:** 1. Which line defines HTTP method? 2. Which line validates input? 3. Which line validates output? 4. Why optional user? 5. What file has the handler? How to self-grade: strong answers can recite the route chain in order.
**Connects To:** Mission 13 because middleware controls auth and errors.

### Mission 6: Props Are a Typed Contract
**Tier:** Junior
**Time Estimate:** 25 minutes
**Goal:** Understand component props as a local API.
**The Concept:** Props are the work order handed to a station. The component should not guess; it should receive what it needs.
**Design Intent Before You Read the Code:** `BlockCard` receives a block type and mouse handler, then chooses the right card layout.
**Find It In The Code:** Open [apps/builder/src/features/editor/components/BlockCard.tsx](../../apps/builder/src/features/editor/components/BlockCard.tsx:19).

```tsx
// lines 19-29
type Props = {
  type: BlockV6["type"]; // only valid block types from shared schema
  onMouseDown: (e: React.MouseEvent, type: BlockV6["type"]) => void; // typed drag start callback
};

export const BlockCard = (props: Pick<Props, "type" | "onMouseDown">): JSX.Element => {
```

**The Aha Moment:** `BlockV6["type"]` prevents UI cards from inventing invalid block types.
**Socratic Checkpoint:** 1. Why use `BlockV6["type"]`? 2. What event starts drag? 3. Where are forged blocks delegated? 4. Where is plan gating shown? 5. Why does default case exist? How to self-grade: strong answers mention shared schemas and UI branching.
**Connects To:** Mission 16 because this is composition over inheritance.

### Mission 7: Following Data Into the App
**Tier:** Junior
**Time Estimate:** 35 minutes
**Goal:** Trace how editor data enters React.
**The Concept:** A typebot draft is the blueprint entering the builder; the provider checks it in, makes a local working copy, and saves it back later.
**Design Intent Before You Read the Code:** `TypebotProvider` fetches remote data, turns it into local undoable state, and exposes context.
**Find It In The Code:** Read [apps/builder/src/features/editor/providers/TypebotProvider.tsx](../../apps/builder/src/features/editor/providers/TypebotProvider.tsx:104).

```tsx
// lines 104-115
const { data: typebotData, refetch: refetchTypebot, error: typebotError } = useQuery(
  orpc.typebot.getTypebot.queryOptions({
    input: { typebotId: typebotId as string, migrateToLatestVersion: true }, // fetch draft + migrate
    enabled: isDefined(typebotId), // wait until route has id
    retry: 0, // fail clearly
  }),
);
```

**The Aha Moment:** The editor does not start with local state; it starts with a typed server query.
**Socratic Checkpoint:** 1. What enables the query? 2. Why migrate to latest version? 3. What happens on NOT_FOUND? 4. What refetches after save? 5. What becomes `localTypebot`? How to self-grade: strong answers trace remote data to context value lines 326-350.
**Connects To:** Mission 9 because this is where state gets a home.

### Mission 8: Navigation Is the App's Skeleton
**Tier:** Junior
**Time Estimate:** 25 minutes
**Goal:** Understand page-level routing in builder and viewer.
**The Concept:** Routes are hallway signs in the factory. Some signs point to tiny doors; the machinery lives behind them.
**Design Intent Before You Read the Code:** Builder edit route delegates to `EditorPage`; viewer catch-all resolves public ID/custom domain before rendering the runtime.
**Find It In The Code:** Open [apps/builder/src/pages/typebots/[typebotId]/edit.tsx](../../apps/builder/src/pages/typebots/[typebotId]/edit.tsx:1) and [apps/viewer/src/pages/[[...publicId]].tsx](../../apps/viewer/src/pages/[[...publicId]].tsx:28).

```tsx
// apps/builder/src/pages/typebots/[typebotId]/edit.tsx lines 1-5
import { EditorPage } from "@/features/editor/components/EditorPage"; // feature owns page behavior
export default function Page() {
  return <EditorPage />; // route shell
}
```

**The Aha Moment:** A route file often tells you where to read next; it is not always where the behavior lives.
**Socratic Checkpoint:** 1. Which page is a thin shell? 2. Which viewer function runs server-side? 3. How does viewer distinguish root page from bot page? 4. Where is custom domain constructed? 5. What component renders the embed? How to self-grade: strong answers cite both builder and viewer page files.
**Connects To:** Mission 14 because full feature traces cross routes.

