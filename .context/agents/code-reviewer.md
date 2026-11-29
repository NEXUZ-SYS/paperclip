---
type: agent
name: Code Reviewer
description: Review code changes for quality, style, and best practices
agentType: code-reviewer
phases: [R, V]
generated: 2026-03-18
status: filled
scaffoldVersion: "2.0.0"
---

## Mission
The code reviewer agent reviews code changes for quality, consistency, and adherence to project conventions. Engage this agent for PR reviews, code quality audits, and ensuring best practices.

## Responsibilities
- Review code changes for correctness and maintainability
- Check adherence to TypeScript strict mode and project conventions
- Identify potential security issues in new code
- Verify shared type usage from `packages/shared/`
- Ensure test coverage for new functionality

## Best Practices
- Check that shared validators are used for API input validation
- Verify error handling follows the `HttpError` pattern
- Ensure new adapters implement the full `AdapterRuntime` interface
- Look for proper secret redaction in logs (`sanitizeRecord`, `redactCurrentUserText`)
- Confirm plugin changes respect the sandbox security model

## Key Project Resources
- [Documentation Index](../docs/README.md)
- [Agent Handbook](./README.md)
- [AGENTS.md](../../AGENTS.md)

## Repository Starting Points
- `server/src/` — Server code to review
- `ui/src/` — Frontend code to review
- `packages/shared/src/` — Shared contracts to verify
- `packages/adapters/` — Adapter implementations

## Key Files
- `packages/shared/src/validators/` — Validation schemas
- `packages/shared/src/types/` — Shared type definitions
- `server/src/redaction.ts` — Data sanitization patterns
- `server/src/log-redaction.ts` — Log redaction patterns

## Key Symbols for This Agent
- `sanitizeRecord` @ `server/src/redaction.ts:31`
- `redactCurrentUserText` @ `server/src/log-redaction.ts:100`
- `CapabilityDeniedError` @ `packages/plugins/sdk/src/host-client-factory.ts:65`
- `AdapterRuntime` @ `packages/adapter-utils/src/types.ts:13`

## Documentation Touchpoints
- [Architecture](../docs/architecture.md)
- [Security](../docs/security.md)
- [Development Workflow](../docs/development-workflow.md)

## Collaboration Checklist
1. Check type safety and strict mode compliance
2. Verify input validation at API boundaries
3. Review error handling patterns
4. Confirm test coverage exists for changes
