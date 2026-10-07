# Testing Notes, Improvement Ideas, and TDD in This Project

## Overview

Typebot has a healthy mix of low-level package tests and higher-level viewer runtime tests. The strongest testing areas are public chat execution, SSRF protection, runtime bot behavior, and a handful of package-level utilities. The areas that look most worth improving are builder editor state, autosave/conflict behavior, publish warnings, UI permissions, and full-stack draft-to-public boundaries.

This document is not a generic testing lecture. It connects testing strategy to this repo's actual structure: Bun/Nx, two unit-test runners (`bun test` for most packages, Vitest for three), Playwright viewer tests, Prisma-backed fixtures, ORPC handlers, and the builder/editor/provider architecture.

## Current Testing Shape

### Root Package Test Setup

The root `vitest.config.ts` discovers package-level Vitest configs under `packages/**/vitest.config.{ts,mts}` and applies a shared global setup [../vitest.config.ts](../vitest.config.ts:1).

```ts
// vitest.config.ts
export default defineConfig({
  root: fileURLToPath(new URL(".", import.meta.url)),
  test: {
    projects: ["packages/**/vitest.config.{ts,mts}"], // package-level test configs
    globalSetup: ["./packages/config/src/tests/globalSetup.ts"], // shared setup
  },
});
```

What this means, and what it does **not** cover:

- Only three packages actually have a `vitest.config.*` for this glob to find: `packages/spaces`, `packages/services/feature-flags` (both `@effect/vitest`) and `packages/whatsapp` (plain `vitest`). Their Nx `test` targets use `@nx/vitest:test` (e.g. `packages/spaces/package.json:28-29`).
- The **majority** of unit tests run on Bun's built-in runner, not Vitest. 11 of the 14 `*.test.ts` files import from `"bun:test"`, including both SSRF suites in `packages/lib/src/ssrf/`, `safeKy.test.ts`, `computeResultTranscript.test.ts`, the rich-text converters and `suppressedEmails.test.ts`. Their packages declare `"test": "bun test"` (`packages/lib/package.json:15`, `packages/bot-engine/package.json:15`, `packages/rich-text/package.json:20`, `packages/emails/package.json:7`, `packages/results/package.json:7`). The root Vitest config never sees them.
- Practical rule: **copy the runner of the package you are in.** A new test in `packages/lib` imports from `bun:test`; a new test in `packages/spaces` uses `@effect/vitest`. Mixing them in one package is the "inventing a new runner" mistake.

**Check:** before writing a test, open the target package's `package.json` and name its `test` script or Nx executor out loud. If you can't, you are not ready to write the test.

### Viewer Playwright Setup

The viewer uses Playwright with a setup project that runs database setup before Chromium tests [../apps/viewer/playwright.config.ts](../apps/viewer/playwright.config.ts:1).

```ts
// apps/viewer/playwright.config.ts
projects: [
  {
    name: "setup db",
    testMatch: /global\.setup\.ts/,
  },
  {
    name: "chromium",
    use: {
      ...devices["Desktop Chrome"],
      storageState: resolve(__dirname, "src/test/.auth/user.json"),
    },
    dependencies: ["setup db"], // DB setup runs first
  },
],
```

The global setup delegates to a shared Playwright setup helper [../apps/viewer/src/test/global.setup.ts](../apps/viewer/src/test/global.setup.ts:1).

This is important because many viewer tests are not pure UI tests. They rely on seeded typebots, database state, and authenticated user state.

### Test Inventory

The repo has viewer specs for many runtime behaviors:

- Chat execution: `apps/viewer/src/test/chat.spec.ts`.
- SSRF behavior: `apps/viewer/src/test/ssrf.spec.ts`.
- Variables, settings, results, file upload, payment, redirects, transcript, HTTP request, cards, AI, analytics, and more under `apps/viewer/src/test`.

It also has package tests for important utilities and domain behavior:

- SSRF URL/header validation: `packages/lib/src/ssrf/validateHttpReqUrl.test.ts`.
- Safe HTTP client behavior: `packages/lib/src/safeKy.test.ts`.
- Transcript computation: `packages/bot-engine/src/computeResultTranscript.test.ts`.
- Rich text conversions.
- Feature flag and spaces ORPC APIs.
- Email suppression helpers.

## What The Existing Tests Do Well

### 1. Security-Sensitive Unit Coverage

The SSRF validation tests are a strong example of defensive testing. They cover cloud metadata endpoints, private IP ranges, loopback addresses, IPv6 cases, protocol validation, DNS resolution, valid URLs, and allowlist semantics [../packages/lib/src/ssrf/validateHttpReqUrl.test.ts](../packages/lib/src/ssrf/validateHttpReqUrl.test.ts:1).

Why this is good:

- The test names describe concrete attack cases.
- DNS lookup is injected with a fake `lookupHost`, making tests deterministic.
- The tests cover both "should block" and "should allow" behavior.
- Edge cases are explicit instead of implied.

Junior lesson: good tests do not only test happy paths. Security tests should read like a checklist of known bypass attempts.

Mid-level lesson: dependency injection, like passing `lookupHost`, makes risky code testable without real network calls.

Senior lesson: allowlists are tested not just for what they allow, but for what they must never override, such as link-local metadata IPs.

### 2. Runtime Flow Coverage

The chat API test exercises preview and published bot execution. It imports typebot fixtures, starts chats through real API endpoints, continues sessions, asserts returned messages/input, and *intends* to verify that live chat creates a persisted result [../apps/viewer/src/test/chat.spec.ts](../apps/viewer/src/test/chat.spec.ts:35). Read that last assertion carefully (caveat below); it is weaker than it looks.

This is valuable because public chat is the product's runtime core. A unit test of one function would not prove that routing, schemas, session creation, result persistence, and response shape work together.

**Caveat: a vacuous assertion.** The persistence check is `const result = await prisma.result.findUnique({ where: { id: resultId } }); expect(result).toBeDefined();` (`apps/viewer/src/test/chat.spec.ts:110-115`). `findUnique` returns `null` when no row exists, and `null` *is* defined, so this line passes whether or not the result was persisted. The test still proves `resultId` came back in the response (`:109`), but not that the row exists. Fix: `expect(result).not.toBeNull()` (or assert a field such as `result?.typebotId`). This is a good first PR and a good interview story about reading assertions, not just test names.

### 3. Regression Tests Around Specific Bugs

`computeResultTranscript.test.ts` is a good example of a narrow regression test. It builds a typebot where a chosen item has a display condition based on an unset session variable, then asserts transcript computation does not throw and returns the expected transcript [../packages/bot-engine/src/computeResultTranscript.test.ts](../packages/bot-engine/src/computeResultTranscript.test.ts:1).

This is the right shape for a bug fix:

- Build the smallest data shape that reproduces the bug.
- Call the specific function.
- Assert the exact safe output.

## Where Testing Could Improve

### 1. Builder Editor State Needs More Coverage

The builder editor has complex state in `TypebotProvider`: remote fetch, local editable state, undo/redo, autosave, route-change save, conflict handling, publish-state calculation, and read-only behavior. These are high-value behaviors, but the inspected tests are much stronger around viewer runtime than builder editor state.

Suggested tests:

- `TypebotProvider` should not overwrite unsaved local changes during refresh without confirmation.
- Save conflict from `handleUpdateTypebot` should surface as a conflict state/toast.
- Read-only users should not mutate local typebot state.
- Autosave should skip when local and server typebots are equal.

Best first test: handler-level conflict test for `handleUpdateTypebot`, because it is easier than rendering the full editor and protects user work.

### 2. Publish Flow Should Have Focused Tests

Publishing is an important boundary: draft `Typebot` becomes public `PublicTypebot`. The publish handler also checks file upload plan restrictions, risk level, trademark warnings, and telemetry events.

Suggested tests:

- Free-plan workspace with file upload block cannot publish.
- Publish warning is returned when trademark warning is detected.
- Existing `PublicTypebot` is updated rather than duplicated.
- Internal/draft-only fields are not copied to `PublicTypebot` if future private fields are added.

This is a great area for TDD because publish behavior is business-critical and easy to accidentally regress.

### 3. ORPC Contract Tests Could Be More Systematic

Some packages have ORPC API tests, but builder feature routers could benefit from consistent contract tests around:

- Input validation.
- Auth requirement.
- Output shape.
- Error codes.

For example, `getTypebot`, `updateTypebot`, `publishTypebot`, and `getPublishedTypebot` are central routes and deserve tests at the handler or route level.

### 4. UI Permission Tests Are Thin

The editor hides `BlocksSideBar` unless `currentUserMode === "write"` and passes read-only mode into `GraphProvider`. This is product-critical for collaboration.

Suggested tests:

- Write mode shows edit tools.
- Read mode hides edit tools and shows read-only indicator if added.
- Guest mode does not expose write actions.

These can be component tests if the project adds a React component testing setup, or Playwright tests if the collaboration fixture flow is available.

### 5. Cache And Public Runtime Changes Need Contract Tests

If public typebot caching is implemented later, tests should prove:

- Cache miss loads from Prisma.
- Cache hit returns the same shape.
- Publish invalidates cache.
- Unpublish invalidates cache.
- Cache failure falls back to Prisma.
- Suspended/archived bot is not served stale.

Caching without tests is risky because bugs may only appear under stale state or partial infrastructure failure.

## Test-Driven Development In This Repo

TDD does not mean writing every test before every line of code. In this project, it means using tests to lock down the boundary you are about to change before you change it.

The practical TDD loop here:

1. Pick the risk.
2. Pick the cheapest test level that catches that risk.
3. Write the failing test.
4. Implement the smallest change.
5. Run the focused test.
6. Run typecheck or a broader related suite.
7. Refactor only after green.

## Choosing The Right Test Level

### Use A Unit Test When

Use package-level tests for pure or mostly pure logic:

- URL validation.
- Rich text conversion.
- Transcript computation.
- Message parsing.
- Variable transformation.
- Small helpers with explicit inputs and outputs.

Example model: `validateHttpReqUrl.test.ts` injects fake DNS lookup and asserts exact allow/block behavior [../packages/lib/src/ssrf/validateHttpReqUrl.test.ts](../packages/lib/src/ssrf/validateHttpReqUrl.test.ts:1).

### Use A Handler Test When

Use handler tests for backend business rules:

- Typebot update conflict detection.
- Publish restrictions.
- Permission checks.
- Schema parsing around database JSON.
- Result/session persistence decisions.

This is often the best level for builder APIs because it avoids full browser setup but still tests product rules.

### Use A Playwright API Test When

Use Playwright `request` tests when you need the actual HTTP route, ORPC adapter, schema, and database behavior together:

- Start chat.
- Continue chat.
- File upload runtime behavior.
- SSRF behavior through actual blocks.
- Result creation.

Example model: the public chat test starts a live chat and verifies `resultId` exists, then looks it up in Prisma [../apps/viewer/src/test/chat.spec.ts](../apps/viewer/src/test/chat.spec.ts:89). See the `toBeDefined()`-on-`null` caveat above: copy the shape, tighten the assertion.

### Use A Browser Playwright Test When

Use browser tests when the user-visible UI matters:

- Public chat rendering.
- Input fields and buttons.
- Upload flows.
- Redirects.
- Query parameter hiding.
- End-user conversation behavior.

These are more expensive, so use them for flows where DOM behavior matters.

## TDD Walkthrough 1: Typebot Update Conflict

Feature or bug risk: a stale editor could overwrite a newer typebot from another session.

Why test first: this protects user work.

Where to test: handler-level test around `handleUpdateTypebot`.

Test plan:

1. Create a typebot row with `updatedAt` set to now.
2. Call `handleUpdateTypebot` with `typebot.updatedAt` older than the database value by more than the conflict margin. The margin is `conflictMarginMs = 5 * 1000` (`apps/builder/src/features/typebot/api/handleUpdateTypebot.ts:111`); the comparison is `existing.updatedAt > client.updatedAt + 5s` (`:112-117`).
3. Use `overwrite: false`.
4. Expect `ORPCError("CONFLICT")` with message "Found newer version of the typebot in database" (`:118-120`).
5. Repeat with `overwrite: true`.
6. Expect update to proceed.
7. **Boundary cases a senior adds:** client `updatedAt` exactly 5s behind (no conflict, because the check is strict `>`), and client `updatedAt` **omitted**. `updatedAt` is part of a `.partial()` pick (`:23-43`, `:51-54`) and the guard starts with `typebot.updatedAt &&` (`:113`), so a client that leaves it out skips conflict detection entirely. Decide whether that is intended (API clients) or a gap, and write the test that documents the decision.

**Check:** you end with at least four cases (stale → CONFLICT; stale + overwrite → updated; within margin → updated; missing `updatedAt` → updated and documented), each asserting the DB row afterwards, not just the thrown or returned value.

Related contract smell to note in the same PR: `riskLevel` is in `typebotUpdateSchemaPick` (`:39`), so the input schema *accepts* it, but the `prisma.typebot.update` `data` block (`:154-199`) never writes it. That is safe (users can't lower their own fraud score), but the API silently drops a field it advertises. A test asserting `riskLevel` is unchanged after an update locks the safe behavior in.

Why this level is right:

- You do not need browser rendering.
- You do need Prisma/database state.
- You do need the actual handler logic.

What implementation should change:

- Ideally nothing if the behavior already exists.
- The test documents and protects it.

## TDD Walkthrough 2: Publish Rejects File Upload On Free Plan

Feature or bug risk: frontend shows a plan hint, but backend accidentally allows publish.

Where to test: handler-level test around `handlePublishTypebot`.

Test plan:

1. Create a free workspace.
2. Create a typebot with a file input block.
3. Call `handlePublishTypebot`.
4. Expect `ORPCError("BAD_REQUEST")` with "File upload blocks can't be published on the free plan" (`apps/builder/src/features/typebot/api/handlePublishTypebot.ts:82-91`).
5. Assert no public typebot is created or updated.

Order matters for the fixture: the access check (`:76-80`, `NOT_FOUND`) runs first, then the file-upload plan check, then the risk check (`:93-104`, `FORBIDDEN` when `riskLevel > 80` on an unverified workspace). A fixture that accidentally trips an earlier guard will "pass" for the wrong reason.

**Check:** your test fails if you delete lines 88-91 of the handler, and still passes if you delete the risk-check block. That proves it is pinned to the rule it names.

Why this matters:

- UI badges are helpful, but backend is enforcement.
- Plan rules are business-critical.

## TDD Walkthrough 3: Public Chat Result Creation

Feature or bug risk: live public chat starts but does not create a result.

Existing model: `apps/viewer/src/test/chat.spec.ts` already covers this by calling `/api/v1/typebots/{publicId}/startChat`, expecting `resultId`, and verifying Prisma can find the result [../apps/viewer/src/test/chat.spec.ts](../apps/viewer/src/test/chat.spec.ts:99).

If extending this:

1. Start chat.
2. Continue chat with answers.
3. Assert result has updated answers/logs/completion status.
4. Keep assertions focused on behavior, not every exact message unless needed.

## TDD Walkthrough 4: Public Typebot Cache

Feature or bug risk: public viewer serves stale cached bots after publish.

Write tests before implementation:

1. Seed a published bot.
2. Load it through resolver.
3. Confirm cache write.
4. Change published bot through publish path.
5. Confirm cache invalidation.
6. Load again and assert new data appears.
7. Simulate Redis failure and assert Prisma fallback still works.

Important: caching tests should verify invalidation, not just happy-path cache hits.

## Practical Test Naming Conventions

Good test names in this repo should read like behavior:

- `blocks requests to AWS metadata service`
- `creates a result when public chat starts`
- `throws conflict when updating with stale updatedAt`
- `does not copy internal notes to public typebot`
- `falls back to Prisma when public typebot cache is unavailable`

Avoid vague names:

- `works`
- `handles data`
- `test update`
- `renders correctly`

## What To Assert

Prefer assertions that prove behavior:

- Error code, not just "throws".
- Database row exists or does not exist.
- Public response includes expected field.
- Sensitive field is absent.
- UI control is visible or hidden based on permission.

Avoid asserting implementation details unless they are the contract:

- Do not assert every internal helper call.
- Do not overfit to exact DOM structure if text/behavior is what matters.
- Do not snapshot broad UI unless the project already has a strong snapshot pattern.

## Suggested Test Improvements By Area

### Builder Editor

Add tests for:

- Read-only rendering.
- Autosave dirty-state behavior.
- Manual refresh safety if implemented.
- Preview unsaved warning if implemented.

Recommended starting point:

- Handler tests for save/update rules.
- Component tests only after a clear React testing pattern is introduced.

### Typebot API

Add tests for:

- `getTypebot` returns correct `currentUserMode`.
- `updateTypebot` rejects stale updates.
- `updateTypebot` sanitizes unsupported plan features.
- `publishTypebot` writes correct `PublicTypebot` shape.

### Viewer Runtime

Already strong, but add tests for:

- Session expiry.
- Public custom-domain lookup if infrastructure can simulate it.
- Public "last published" display if implemented.
- Cache fallback if implemented.

### Workflows

The workflows app uses Effect layers. Tests could improve around:

- RPC auth middleware.
- Workflow failure reporting.
- Export result workflow side effects.
- Layer composition with test services.

## How A Junior Should Add A Test

1. Identify the behavior in one sentence.
2. Identify the smallest boundary that proves it.
3. Find an existing test file with a similar pattern.
4. Copy structure, not code blindly.
5. Build the smallest fixture.
6. Write the failing assertion first.
7. Run only the relevant test target.
8. Make the production change.
9. Re-run the focused test.
10. Run typecheck or broader tests if the change crosses package boundaries.

## How A Mid-Level Engineer Should Think

A mid-level engineer should test the contract, not the implementation. In this repo, the contracts are usually:

- Zod schema input/output.
- ORPC route behavior.
- Prisma persistence side effect.
- UI permission state.
- Public runtime response.
- Security boundary.

For example, when testing chat start, the contract is not "function X called function Y." The contract is "public start returns a session, messages, input, and a persisted result."

## How A Senior Engineer Should Think

A senior engineer asks:

- Which behavior would be expensive or embarrassing to break?
- Which test would catch that break with the least maintenance cost?
- Is this a unit, handler, API, or browser concern?
- Is the fixture realistic enough to catch production bugs?
- Does the test fail for the right reason?
- Will this test still be readable in six months?

Senior-level testing in this project means protecting:

- User-created bot drafts.
- Publish/runtime boundary.
- Public chat execution.
- Auth and permission boundaries.
- Security protections.
- Billing/plan enforcement.
- Cache invalidation.

## TDD Anti-Patterns To Avoid In This Project

- Testing implementation details of provider internals instead of user-visible state.
- Using Playwright browser tests for pure helper logic.
- Writing raw database setup in every test when shared helpers exist.
- Adding slow full-stack tests for every tiny UI copy change.
- Depending on exact timing for autosave without controlling debounce.
- Skipping tests for security-sensitive code because it feels hard.
- Testing only success paths for public runtime APIs.

## A Practical Testing Roadmap

### Phase 1: Protect High-Risk Existing Behavior

Add focused tests for:

- `handleUpdateTypebot` stale update conflict.
- `handlePublishTypebot` file upload free-plan restriction.
- Session expiry in `handleContinueChat`: expiry is `session.updatedAt + state.expiryTimeout < Date.now()` and surfaces as `ORPCError("NOT_FOUND", "Session expired. You need to start a new session.")` (`packages/bot-engine/src/api/handleContinueChat.ts:50-58`). That is the same error code as a missing session (`:39-43`), so assert on the message, and control the clock rather than sleeping.
- Tighten `chat.spec.ts:115` from `toBeDefined()` to `not.toBeNull()` (see the caveat above).

### Phase 2: Protect New Training Stories

For the planned user stories, add tests around:

- Internal note does not publish publicly.
- Last published timestamp uses `PublicTypebot.updatedAt`.
- Read-only indicator follows `currentUserMode`.
- Public typebot resolver extraction preserves behavior.

### Phase 3: Add Architecture-Level Regression Tests

Add tests around:

- Public typebot cache invalidation.
- Publish/update shape consistency.
- Auth-protected ORPC routes.
- Workflow RPC auth.

## Final Takeaway

This project already has useful tests in the right places for several critical systems, especially viewer runtime and SSRF protection. The biggest testing opportunity is to bring the same discipline to builder editor state and publish boundaries.

The best TDD habit for this codebase is simple: before changing a boundary, write a test that proves the boundary's promise. If the boundary is a schema, test parsing. If it is an API route, test request/response and error codes. If it is persistence, test the database side effect. If it is UI permission, test what the user can see or do.

