# Testing Notes and TDD Guide

This folder explains how testing currently works in this Typebot repo, where the coverage is strongest, where it could improve, and how to practice test-driven development without fighting the existing architecture.

Read `01-testing-notes-and-tdd.md` as a practical guide. It is written for a product owner or junior engineer who wants to understand what tests exist, what they prove, and how to add better tests while learning the system.

Key testing surfaces in this repo:

- Root Vitest configuration discovers package-level Vitest configs and uses shared global setup [../vitest.config.ts](../vitest.config.ts:1), but only three packages have such a config. Most unit tests (11 of 14 `*.test.ts`, including the SSRF suites) run on `bun test` via each package's own `test` script [../packages/lib/package.json](../packages/lib/package.json:15).
- Viewer runtime behavior is tested with Playwright, including a database setup project and authenticated browser state [../apps/viewer/playwright.config.ts](../apps/viewer/playwright.config.ts:1).
- Public chat runtime has broad API/flow coverage in `apps/viewer/src/test` [../apps/viewer/src/test/chat.spec.ts](../apps/viewer/src/test/chat.spec.ts:35).
- Security-sensitive SSRF logic has deep unit tests in `packages/lib/src/ssrf` [../packages/lib/src/ssrf/validateHttpReqUrl.test.ts](../packages/lib/src/ssrf/validateHttpReqUrl.test.ts:1).

