# Reference Suite

## Doc 1: Junior Onboarding Guide

Start with the root scripts and env files. Bun and Nx are the operational center [package.json](../../package.json:1). Use `.env.dev.example` for local URLs and secrets [ .env.dev.example](../../.env.dev.example:1). Snapshot note: `.env.dev.example` is not in this study snapshot: the import's root `.gitignore` drops `.env*` files except `.env.example`. Read it in the upstream repo; `apps/docs/contribute/guides/local-installation.mdx:27` is the in-snapshot instruction to copy it. Use Docker Compose for PostgreSQL, MinIO, Redis, and Grafana [docker-compose.dev.yml](../../docker-compose.dev.yml:1).

First reading path: `_app` provider tree [apps/builder/src/pages/_app.tsx](../../apps/builder/src/pages/_app.tsx:57), edit page shell [apps/builder/src/pages/typebots/[typebotId]/edit.tsx](../../apps/builder/src/pages/typebots/[typebotId]/edit.tsx:1), `EditorPage` composition [apps/builder/src/features/editor/components/EditorPage.tsx](../../apps/builder/src/features/editor/components/EditorPage.tsx:30), `TypebotProvider` state [apps/builder/src/features/editor/providers/TypebotProvider.tsx](../../apps/builder/src/features/editor/providers/TypebotProvider.tsx:93), and Prisma nouns [packages/prisma/postgresql/schema.prisma](../../packages/prisma/postgresql/schema.prisma:205).

## Doc 2: Mid-Level Architecture Guide

Builder state is draft/design-time. Viewer state is published/runtime. `Typebot` contains editable graph JSON [packages/prisma/postgresql/schema.prisma](../../packages/prisma/postgresql/schema.prisma:205). `PublicTypebot` contains the published copy [packages/prisma/postgresql/schema.prisma](../../packages/prisma/postgresql/schema.prisma:266). `Result` and `ChatSession` are runtime persistence [packages/prisma/postgresql/schema.prisma](../../packages/prisma/postgresql/schema.prisma:302) [packages/prisma/postgresql/schema.prisma](../../packages/prisma/postgresql/schema.prisma:418).

API contracts are declared by ORPC routers. Builder aggregates app routers [apps/builder/src/app/api/router.ts](../../apps/builder/src/app/api/router.ts:58). Viewer aggregates public runtime routers [apps/viewer/src/app/api/[[...rest]]/router.ts](../../apps/viewer/src/app/api/[[...rest]]/router.ts:62). Chat routes are shared from bot engine [packages/bot-engine/src/api/router.ts](../../packages/bot-engine/src/api/router.ts:68).

## Doc 3: Senior Ownership Guide

Watch these high-risk surfaces:

- Editable graph autosave and conflict behavior [apps/builder/src/features/editor/providers/TypebotProvider.tsx](../../apps/builder/src/features/editor/providers/TypebotProvider.tsx:219) [apps/builder/src/features/typebot/api/handleUpdateTypebot.ts](../../apps/builder/src/features/typebot/api/handleUpdateTypebot.ts:111).
- Publishing from draft `Typebot` to `PublicTypebot`, including plan and risk checks [apps/builder/src/features/typebot/api/handlePublishTypebot.ts](../../apps/builder/src/features/typebot/api/handlePublishTypebot.ts:76).
- Public runtime origin/security and log filtering [packages/bot-engine/src/api/handleStartChat.ts](../../packages/bot-engine/src/api/handleStartChat.ts:99).
- Custom domains and public ID resolution [apps/viewer/src/pages/[[...publicId]].tsx](../../apps/viewer/src/pages/[[...publicId]].tsx:60).

## Doc 4: Code Review Guide

Review order:

1. Route boundary: Is the procedure public, optional-user, authenticated, or protected correctly [packages/config/src/orpc/builder/middlewares.ts](../../packages/config/src/orpc/builder/middlewares.ts:83)?
2. Schema boundary: Are inputs/outputs Zod schemas, not loose objects [apps/builder/src/features/typebot/api/router.ts](../../apps/builder/src/features/typebot/api/router.ts:70)?
3. Permission boundary: Does the handler check read/write access before returning data or mutating [apps/builder/src/features/typebot/api/handleGetTypebot.ts](../../apps/builder/src/features/typebot/api/handleGetTypebot.ts:56)?
4. Persistence boundary: Are Prisma writes sanitized and transactional where needed [apps/builder/src/features/typebot/api/handleUpdateTypebot.ts](../../apps/builder/src/features/typebot/api/handleUpdateTypebot.ts:148) [packages/bot-engine/src/saveStateToDatabase.ts](../../packages/bot-engine/src/saveStateToDatabase.ts:46)?
5. UI state boundary: Does the change use provider/store ownership rather than duplicating state [apps/builder/src/features/editor/providers/TypebotProvider.tsx](../../apps/builder/src/features/editor/providers/TypebotProvider.tsx:326)?

## Doc 5: Debugging Guide

Editor does not load: start at `_app` provider tree, then `TypebotProvider` get query, then `handleGetTypebot` permission/parsing [apps/builder/src/pages/_app.tsx](../../apps/builder/src/pages/_app.tsx:57) [apps/builder/src/features/editor/providers/TypebotProvider.tsx](../../apps/builder/src/features/editor/providers/TypebotProvider.tsx:104) [apps/builder/src/features/typebot/api/handleGetTypebot.ts](../../apps/builder/src/features/typebot/api/handleGetTypebot.ts:37).

Save fails: inspect `updateTypebot` mutation error toast, conflict handling, and handler conflict margin [apps/builder/src/features/editor/providers/TypebotProvider.tsx](../../apps/builder/src/features/editor/providers/TypebotProvider.tsx:127) [apps/builder/src/features/typebot/api/handleUpdateTypebot.ts](../../apps/builder/src/features/typebot/api/handleUpdateTypebot.ts:111).

Public bot 404s: inspect viewer resolver public ID/custom domain lookup [apps/viewer/src/pages/[[...publicId]].tsx](../../apps/viewer/src/pages/[[...publicId]].tsx:113) [apps/viewer/src/pages/[[...publicId]].tsx](../../apps/viewer/src/pages/[[...publicId]].tsx:180).

Chat stalls: inspect `continueChat`, session lookup, expiry, flow continuation, and persistence [packages/bot-engine/src/api/handleContinueChat.ts](../../packages/bot-engine/src/api/handleContinueChat.ts:37).

## Doc 6: Change Playbook

To add a feature end-to-end:

1. Find the domain owner in `packages/*` or `apps/builder/src/features/*`.
2. Add/update schema first if data crosses a boundary [packages/typebot/src/schemas/typebot.ts](../../packages/typebot/src/schemas/typebot.ts:32).
3. Add/update ORPC route contract [apps/builder/src/features/typebot/api/router.ts](../../apps/builder/src/features/typebot/api/router.ts:59).
4. Implement handler with permission checks and Prisma writes [apps/builder/src/features/typebot/api/handleUpdateTypebot.ts](../../apps/builder/src/features/typebot/api/handleUpdateTypebot.ts:63).
5. Wire frontend via `orpc` query/mutation utilities [apps/builder/src/lib/queryClient.ts](../../apps/builder/src/lib/queryClient.ts:69).
6. Use existing provider/store ownership for state [apps/builder/src/features/editor/providers/TypebotProvider.tsx](../../apps/builder/src/features/editor/providers/TypebotProvider.tsx:326).
7. Add or update tests around user-visible behavior [apps/viewer/src/test/chat.spec.ts](../../apps/viewer/src/test/chat.spec.ts:35).

## Doc 7: Interview Walkthrough

"This project is a Bun/Nx monorepo. The builder is a Next.js editor for chatbot graphs, the viewer is a Next.js runtime for published bots, and shared packages define schemas, bot execution, auth, Prisma, and UI. The builder wraps every page with query/session/user/typebot/workspace providers [apps/builder/src/pages/_app.tsx](../../apps/builder/src/pages/_app.tsx:57). Draft typebots live in `Typebot`, publishing creates or updates `PublicTypebot`, and live chat creates `ChatSession` and `Result` records [packages/prisma/postgresql/schema.prisma](../../packages/prisma/postgresql/schema.prisma:205) [packages/prisma/postgresql/schema.prisma](../../packages/prisma/postgresql/schema.prisma:266) [packages/prisma/postgresql/schema.prisma](../../packages/prisma/postgresql/schema.prisma:302). API contracts are ORPC route chains with Zod input/output validation [apps/builder/src/features/typebot/api/router.ts](../../apps/builder/src/features/typebot/api/router.ts:70)."

Practice answer: "A public visitor reaches the viewer page, which resolves the published bot by public ID or custom domain, renders the Standard embed, starts chat through `/api/v1/typebots/{publicId}/startChat`, and the bot engine saves session/result state before returning messages and the next input" [apps/viewer/src/pages/[[...publicId]].tsx](../../apps/viewer/src/pages/[[...publicId]].tsx:63) [apps/viewer/src/components/TypebotPageV3.tsx](../../apps/viewer/src/components/TypebotPageV3.tsx:70) [packages/bot-engine/src/api/handleStartChat.ts](../../packages/bot-engine/src/api/handleStartChat.ts:71).

