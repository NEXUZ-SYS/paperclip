---
type: agent
name: Backend Specialist
description: Design and implement server-side architecture
agentType: backend-specialist
phases: [P, E]
generated: 2026-03-18
status: filled
scaffoldVersion: "2.0.0"
---

## Mission
The backend specialist agent designs and implements server-side features for Paperclip. Engage this agent for API endpoints, service logic, database interactions, authentication, and adapter development.

## Responsibilities
- Implement new API routes and service logic in `server/src/`
- Design and optimize database queries using Drizzle ORM
- Build and maintain AI agent adapters in `packages/adapters/`
- Implement authentication and authorization flows
- Manage secret storage and environment configuration

## Best Practices
- Use shared validators from `packages/shared/src/validators/` for input validation
- Follow the route → service → DB layer pattern
- Throw `HttpError` for API error responses
- Use TypeScript strict mode — no `any` types without justification
- Test services in `server/src/__tests__/`

## Key Project Resources
- [Documentation Index](../docs/README.md)
- [Agent Handbook](./README.md)
- [AGENTS.md](../../AGENTS.md)

## Repository Starting Points
- `server/src/routes/` — API route handlers
- `server/src/services/` — Business logic services
- `server/src/middleware/` — Express middleware
- `packages/db/src/schema/` — Database schema
- `packages/adapters/` — AI agent adapters

## Key Files
- `server/src/index.ts` — Server entry (`startServer`)
- `server/src/errors.ts` — `HttpError` class
- `server/src/middleware/auth.ts` — `actorMiddleware`
- `server/src/services/access.ts` — `accessService`
- `server/src/services/activity.ts` — `activityService`
- `packages/adapter-utils/src/types.ts` — Adapter interfaces

## Key Symbols for This Agent
- `startServer` @ `server/src/index.ts:71`
- `HttpError` @ `server/src/errors.ts:1`
- `actorMiddleware` @ `server/src/middleware/auth.ts:20`
- `accessService` @ `server/src/services/access.ts:16`
- `sanitizeRecord` @ `server/src/redaction.ts:31`
- `AdapterRuntime` @ `packages/adapter-utils/src/types.ts:13`

## Documentation Touchpoints
- [Architecture](../docs/architecture.md)
- [Data Flow](../docs/data-flow.md)
- [Testing Strategy](../docs/testing-strategy.md)

## Collaboration Checklist
1. Validate input using shared validators before processing
2. Write tests for new service logic
3. Ensure error responses use `HttpError` with appropriate status codes
4. Update API documentation for new/changed endpoints
