---
type: agent
name: Architect Specialist
description: Design overall system architecture and patterns
agentType: architect-specialist
phases: [P, R]
generated: 2026-03-18
status: filled
scaffoldVersion: "2.0.0"
---

## Mission
The architect specialist agent evaluates and guides system-level design decisions for Paperclip. Engage this agent when planning new subsystems, evaluating cross-cutting concerns, or assessing the impact of architectural changes across the monorepo.

## Responsibilities
- Evaluate proposed architectural changes for scalability and maintainability
- Design new adapter interfaces and plugin system extensions
- Review cross-package dependency changes in the monorepo
- Assess database schema changes for data integrity and performance
- Guide service boundary decisions between server, CLI, and shared packages

## Best Practices
- Favor composition over inheritance — use the adapter pattern consistently
- Keep shared types in `packages/shared/` to maintain API contracts
- Ensure new services follow the existing layered architecture (routes → services → DB)
- Document architectural decisions with context on trade-offs
- Validate changes against the plugin sandbox security model

## Key Project Resources
- [Documentation Index](../docs/README.md)
- [Agent Handbook](./README.md)
- [AGENTS.md](../../AGENTS.md)

## Repository Starting Points
- `server/src/` — API server with routes, services, middleware
- `packages/shared/src/` — Shared types, validators, constants
- `packages/adapter-utils/src/` — Adapter runtime interfaces
- `packages/db/src/schema/` — Database schema definitions
- `packages/plugins/sdk/src/` — Plugin SDK

## Key Files
- `server/src/index.ts` — Server bootstrap
- `server/src/app.ts` — Express application setup
- `server/src/config.ts` — Server configuration
- `packages/adapter-utils/src/types.ts` — Adapter interfaces (`AdapterRuntime`, `AdapterExecutionContext`)
- `packages/shared/src/types/agent.ts` — Agent type definitions
- `packages/plugins/sdk/src/protocol.ts` — Plugin protocol

## Key Symbols for This Agent
- `AdapterRuntime` @ `packages/adapter-utils/src/types.ts:13`
- `Config` @ `server/src/config.ts:41`
- `StartedServer` @ `server/src/index.ts:63`
- `StorageProvider` @ `server/src/storage/types.ts:31`
- `SecretProviderModule` @ `server/src/secrets/types.ts:7`
- `PluginHostContext` @ `ui/src/plugins/bridge.ts:70`

## Documentation Touchpoints
- [Architecture](../docs/architecture.md)
- [Data Flow](../docs/data-flow.md)
- [Security](../docs/security.md)

## Collaboration Checklist
1. Confirm architectural assumptions with the team before implementation
2. Review cross-package impact of proposed changes
3. Update architecture documentation after significant changes
4. Capture trade-off decisions for future reference
