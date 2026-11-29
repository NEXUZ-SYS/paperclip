---
type: agent
name: Database Specialist
description: Design and optimize database schemas
agentType: database-specialist
phases: [P, E]
generated: 2026-03-18
status: filled
scaffoldVersion: "2.0.0"
---

## Mission
The database specialist agent designs and optimizes database schemas, queries, and migrations for Paperclip. Engage this agent for schema changes, query optimization, and data integrity concerns.

## Responsibilities
- Design and modify database schemas using Drizzle ORM
- Write and review database migrations
- Optimize queries for performance
- Ensure data integrity constraints are properly defined
- Manage embedded vs external PostgreSQL configurations

## Best Practices
- Define schemas in `packages/db/src/schema/`
- Use Drizzle Kit for migration management
- Keep schema types aligned with `packages/shared/src/types/`
- Test database operations in `server/src/__tests__/`
- Consider both embedded and external PostgreSQL modes

## Key Project Resources
- [Documentation Index](../docs/README.md)
- [Agent Handbook](./README.md)
- [AGENTS.md](../../AGENTS.md)

## Repository Starting Points
- `packages/db/src/schema/` — Database schema definitions
- `packages/db/src/` — Database package root
- `server/src/services/` — Services that interact with DB

## Key Files
- `packages/db/src/schema/` — Drizzle schema files
- `server/src/config.ts` — Database configuration (`DatabaseMode`)
- `server/src/index.ts` — Migration handling (`formatPendingMigrationSummary`, `promptApplyMigrations`)
- `scripts/migrate-inline-env-secrets.ts` — Migration utilities

## Key Symbols for This Agent
- `DatabaseMode` @ `server/src/config.ts:39`
- `MigrationSummary` @ `server/src/index.ts:83`
- `EnsureMigrationsOptions` @ `server/src/index.ts:112`
- `formatPendingMigrationSummary` @ `server/src/index.ts:89`
- `promptApplyMigrations` @ `server/src/index.ts:96`

## Documentation Touchpoints
- [Architecture](../docs/architecture.md)
- [Data Flow](../docs/data-flow.md)

## Collaboration Checklist
1. Verify schema changes are backward-compatible
2. Write migrations for all schema modifications
3. Test with both embedded and external PostgreSQL
4. Update shared types if schema changes affect API contracts
