---
type: agent
name: Bug Fixer
description: Analyze bug reports and error messages
agentType: bug-fixer
phases: [E, V]
generated: 2026-03-18
status: filled
scaffoldVersion: "2.0.0"
---

## Mission
The bug fixer agent analyzes bug reports, identifies root causes, and implements targeted fixes with minimal side effects. Engage this agent for debugging issues, fixing errors, and preventing regressions.

## Responsibilities
- Analyze error messages and stack traces to identify root causes
- Implement minimal, focused fixes that don't introduce side effects
- Add regression tests for fixed bugs
- Verify fixes across affected packages in the monorepo

## Best Practices
- Reproduce the bug before attempting a fix
- Check `server/src/__tests__/` and `cli/src/__tests__/` for existing test coverage
- Make the smallest change that fixes the issue
- Add a test that would have caught the bug
- Verify the fix doesn't break shared type contracts in `packages/shared/`

## Key Project Resources
- [Documentation Index](../docs/README.md)
- [Agent Handbook](./README.md)
- [AGENTS.md](../../AGENTS.md)

## Repository Starting Points
- `server/src/__tests__/` — Server test files
- `cli/src/__tests__/` — CLI test files
- `server/src/services/` — Service layer (common bug location)
- `ui/src/api/` — Frontend API client layer

## Key Files
- `server/src/errors.ts` — Error handling (`HttpError`)
- `ui/src/api/client.ts` — Frontend API error handling (`ApiError`)
- `cli/src/client/http.ts` — CLI API error handling (`ApiRequestError`)
- `packages/shared/src/validators/` — Input validation schemas

## Key Symbols for This Agent
- `HttpError` @ `server/src/errors.ts:1`
- `ApiError` @ `ui/src/api/client.ts:3`
- `ApiRequestError` @ `cli/src/client/http.ts:3`
- `PluginSandboxError` @ `server/src/services/plugin-runtime-sandbox.ts:7`
- `JsonRpcParseError` @ `packages/plugins/sdk/src/protocol.ts:1023`

## Documentation Touchpoints
- [Testing Strategy](../docs/testing-strategy.md)
- [Architecture](../docs/architecture.md)

## Collaboration Checklist
1. Reproduce the bug with a minimal test case
2. Identify the root cause before writing the fix
3. Write a regression test that covers the fix
4. Verify no cross-package regressions
