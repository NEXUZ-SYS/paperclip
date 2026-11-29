---
type: doc
name: testing-strategy
description: Test frameworks, patterns, coverage requirements, and quality gates
category: testing
generated: 2026-03-18
status: filled
scaffoldVersion: "2.0.0"
---

## Testing Strategy

Paperclip maintains code quality through a combination of unit tests, integration tests, and end-to-end tests. The test infrastructure uses Vitest across all packages with dedicated E2E test suites.

## Test Types

- **Unit**: Vitest, files colocated with source as `*.test.ts` or in `__tests__/` directories
  - Server tests: `server/src/__tests__/`
  - CLI tests: `cli/src/__tests__/`
  - Shared package tests: `packages/shared/src/**/*.test.ts`
- **Integration**: Service-level tests that exercise database interactions and cross-service calls
- **E2E**: Full stack tests in `tests/e2e/` covering user flows through the API

## Running Tests

- All tests: `pnpm test`
- Watch mode: `pnpm test -- --watch`
- Coverage: `pnpm test -- --coverage`
- Single package: `cd server && pnpm test`
- E2E tests: `cd tests/e2e && pnpm test`

## Quality Gates

- TypeScript strict mode must pass across all packages
- Shared validators (`packages/shared/src/validators/`) enforce API contract validation
- Linting and formatting checks run as part of CI
- New features should include corresponding test coverage
- Plugin SDK changes require compatibility testing with example plugins

## Related Resources

- [Development Workflow](./development-workflow.md)
