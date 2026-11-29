---
type: agent
name: Refactoring Specialist
description: Identify code smells and improvement opportunities
agentType: refactoring-specialist
phases: [E]
generated: 2026-03-18
status: filled
scaffoldVersion: "2.0.0"
---

## Mission
The refactoring specialist agent identifies code smells and improves code structure through incremental, safe changes. Engage this agent for code cleanup, pattern consolidation, and technical debt reduction.

## Responsibilities
- Identify and eliminate code duplication across packages
- Consolidate shared patterns into `packages/shared/` or `packages/adapter-utils/`
- Improve type safety and reduce `any` usage
- Simplify complex service methods
- Extract reusable hooks and utilities

## Best Practices
- Make incremental changes — one refactoring per PR
- Ensure test coverage exists before refactoring
- Preserve existing API contracts in `packages/shared/`
- Use TypeScript's type system to catch regressions
- Keep adapter implementations consistent

## Key Project Resources
- [Documentation Index](../docs/README.md)
- [Agent Handbook](./README.md)
- [AGENTS.md](../../AGENTS.md)

## Repository Starting Points
- `server/src/services/` — Service layer (consolidation opportunities)
- `packages/shared/src/` — Shared code to extract into
- `packages/adapter-utils/src/` — Adapter utilities
- `ui/src/components/` — Component refactoring

## Key Files
- `packages/shared/src/types/` — Shared type definitions
- `packages/shared/src/validators/` — Validation schemas
- `packages/adapter-utils/src/types.ts` — Adapter interfaces

## Key Symbols for This Agent
- `AdapterRuntime` @ `packages/adapter-utils/src/types.ts:13`
- `Agent` @ `packages/shared/src/types/agent.ts:12`
- `ActivityEvent` @ `packages/shared/src/types/activity.ts:1`

## Documentation Touchpoints
- [Architecture](../docs/architecture.md)
- [Development Workflow](../docs/development-workflow.md)

## Collaboration Checklist
1. Verify test coverage before refactoring
2. Make incremental, focused changes
3. Preserve API contracts and public interfaces
4. Run full test suite after refactoring
