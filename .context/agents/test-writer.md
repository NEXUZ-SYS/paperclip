---
type: agent
name: Test Writer
description: Write comprehensive unit and integration tests
agentType: test-writer
phases: [E, V]
generated: 2026-03-18
status: filled
scaffoldVersion: "2.0.0"
---

## Mission
The test writer agent creates comprehensive unit, integration, and end-to-end tests for Paperclip. Engage this agent for writing new test suites, increasing coverage, and validating edge cases across the server, UI, and shared packages.

## Responsibilities
- Write unit tests for services and utility functions
- Create integration tests for API routes and database interactions
- Build E2E test scenarios covering critical user workflows
- Ensure proper test isolation and fixture management
- Validate error handling paths and edge cases

## Best Practices
- Use Vitest as the test runner (`vitest` / `vitest run`)
- Follow the `describe` → `it` → `expect` pattern with descriptive test names
- Use factories or fixtures for test data — avoid hardcoded values
- Mock external dependencies (AI providers, storage) at the adapter boundary
- Keep tests fast: prefer unit tests over integration when possible
- Test both success and failure paths for every service method

## Key Project Resources
- [Documentation Index](../docs/README.md)
- [Agent Handbook](./README.md)
- [AGENTS.md](../../AGENTS.md)

## Repository Starting Points
- `server/src/__tests__/` — Server-side test suites
- `ui/src/__tests__/` — Frontend component tests
- `packages/shared/src/__tests__/` — Shared package tests
- `tests/e2e/` — End-to-end test suites
- `vitest.config.ts` — Vitest configuration

## Key Files
- `server/src/__tests__/services/` — Service layer tests
- `server/src/__tests__/routes/` — Route handler tests
- `tests/e2e/` — E2E test suites
- `vitest.config.ts` — Test runner configuration

## Key Symbols for This Agent
- `startServer` @ `server/src/index.ts:71`
- `HttpError` @ `server/src/errors.ts:1`
- `accessService` @ `server/src/services/access.ts:16`
- `activityService` @ `server/src/services/activity.ts:12`

## Documentation Touchpoints
- [Testing Strategy](../docs/testing-strategy.md)
- [Architecture](../docs/architecture.md)
- [Development Workflow](../docs/development-workflow.md)

## Collaboration Checklist
1. Read the existing test patterns before writing new tests
2. Ensure tests are deterministic and do not depend on execution order
3. Verify test coverage for both happy path and error scenarios
4. Run the full test suite to confirm no regressions
