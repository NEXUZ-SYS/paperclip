---
type: agent
name: Feature Developer
description: Implement new features according to specifications
agentType: feature-developer
phases: [P, E]
generated: 2026-03-18
status: filled
scaffoldVersion: "2.0.0"
---

## Mission
The feature developer agent implements new features according to specifications. Engage this agent for building new functionality across the full stack — backend services, frontend components, CLI commands, and adapter extensions.

## Responsibilities
- Implement new features across server, UI, and CLI packages
- Build new API endpoints with proper validation and error handling
- Create React components and pages for new UI features
- Add new CLI commands and client functionality
- Extend adapter capabilities when needed

## Best Practices
- Start with shared types in `packages/shared/` before implementing
- Use existing patterns: route → service → DB for backend features
- Follow component patterns in `ui/src/components/` for new UI
- Add validators in `packages/shared/src/validators/` for new API contracts
- Write tests alongside the implementation

## Key Project Resources
- [Documentation Index](../docs/README.md)
- [Agent Handbook](./README.md)
- [AGENTS.md](../../AGENTS.md)

## Repository Starting Points
- `server/src/routes/` — API routes
- `server/src/services/` — Business logic
- `ui/src/pages/` — UI pages
- `ui/src/components/` — UI components
- `cli/src/commands/` — CLI commands
- `packages/shared/src/` — Shared types and validators

## Key Files
- `ui/src/App.tsx` — Root React component (imported by 38 files)
- `ui/src/components/Layout.tsx` — Layout component (imported by 26 files)
- `server/src/index.ts` — Server entry
- `packages/shared/src/validators/` — Input validators

## Key Symbols for This Agent
- `startServer` @ `server/src/index.ts:71`
- `HttpError` @ `server/src/errors.ts:1`
- `actorMiddleware` @ `server/src/middleware/auth.ts:20`
- `Agent` @ `packages/shared/src/types/agent.ts:12`

## Documentation Touchpoints
- [Architecture](../docs/architecture.md)
- [Development Workflow](../docs/development-workflow.md)
- [Testing Strategy](../docs/testing-strategy.md)

## Collaboration Checklist
1. Define shared types before implementation
2. Implement backend and frontend in coordinated changes
3. Write tests for new functionality
4. Update documentation for user-facing features
