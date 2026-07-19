# Mission Learning Path Journal

## Mission Design Rationale

The missions are ordered from shell to feature trace. First you learn how the apps start, then how folders map to responsibility, then how TypeScript and schemas protect data, then how React components and backend routes work, then how state, side effects, middleware, and full-stack flow connect.

The training anchors were chosen because they are real leverage points:

- Builder provider shell [apps/builder/src/pages/_app.tsx](../../apps/builder/src/pages/_app.tsx:57).
- Editor composition [apps/builder/src/features/editor/components/EditorPage.tsx](../../apps/builder/src/features/editor/components/EditorPage.tsx:30).
- TypebotProvider state and autosave [apps/builder/src/features/editor/providers/TypebotProvider.tsx](../../apps/builder/src/features/editor/providers/TypebotProvider.tsx:93).
- Graph interaction [apps/builder/src/features/graph/components/Graph.tsx](../../apps/builder/src/features/graph/components/Graph.tsx:44).
- ORPC route maps [apps/builder/src/app/api/router.ts](../../apps/builder/src/app/api/router.ts:58) [apps/viewer/src/app/api/[[...rest]]/router.ts](../../apps/viewer/src/app/api/[[...rest]]/router.ts:62).
- Chat runtime [packages/bot-engine/src/api/handleStartChat.ts](../../packages/bot-engine/src/api/handleStartChat.ts:56) [packages/bot-engine/src/api/handleContinueChat.ts](../../packages/bot-engine/src/api/handleContinueChat.ts:30).
- Prisma durable state [packages/prisma/postgresql/schema.prisma](../../packages/prisma/postgresql/schema.prisma:205).

## Why This Order

Junior missions build recognition: app shell, folder map, TypeScript contracts, component anatomy, route anatomy, props, data entry, and navigation.

Mid-level missions build tracing skill: state ownership, hooks, side effects, API contracts, middleware, feature flow, diff review, composition, and inferred types.

Senior missions build judgment: architecture decisions, bug anticipation, performance/security audits, missing tests, and learning from history.

## What A Senior Does Differently

A senior does not memorize files. They build a search strategy, identify ownership boundaries, verify contracts at each boundary, and ask "what could go wrong under load, auth failure, stale data, invalid input, or old schema versions?" The missions repeatedly point you at those boundaries: auth middleware [packages/config/src/orpc/builder/middlewares.ts](../../packages/config/src/orpc/builder/middlewares.ts:47), stale update conflicts [apps/builder/src/features/typebot/api/handleUpdateTypebot.ts](../../apps/builder/src/features/typebot/api/handleUpdateTypebot.ts:111), and session expiry [packages/bot-engine/src/api/handleContinueChat.ts](../../packages/bot-engine/src/api/handleContinueChat.ts:50).

