---
type: doc
name: architecture
description: System architecture, layers, patterns, and design decisions
category: architecture
generated: 2026-03-18
status: filled
scaffoldVersion: "2.0.0"
---

## Architecture Notes

Paperclip is a modular monorepo-based project management platform with AI agent orchestration. The system follows a layered architecture with clear separation between the web UI, API server, CLI, shared packages, and pluggable AI agent adapters. The design prioritizes extensibility through adapters and plugins while maintaining a unified data layer via PostgreSQL.

## System Architecture Overview

Paperclip is deployed as a modular monolith managed via pnpm workspaces. The primary topology consists of:

- **UI** (`ui/`): React SPA serving the dashboard, project views, issue tracking, and agent management
- **Server** (`server/`): Express-based API server handling authentication, business logic, and agent orchestration
- **CLI** (`cli/`): Command-line interface for local development, agent management, and server administration
- **Shared Packages** (`packages/`): Reusable modules including database layer, adapter utilities, plugin SDK, and shared types/validators

Requests flow from the UI through the API server's route handlers, which delegate to service modules. Services interact with the database layer (`packages/db`) and may trigger agent execution through adapter modules. Agent adapters communicate with external AI providers (Claude, Cursor, Codex, Gemini, OpenCode, Pi, OpenClaw) via local processes or gateway connections.

## Architectural Layers

- **Config**: Root configuration, workspace-level configs, adapter UI configs (`ui/src/adapters/*/`, `packages/adapters/*/src/ui/`)
- **Controllers**: API route handlers and middleware (`server/src/routes/`, `server/src/middleware/`)
- **Services**: Core business logic for issues, projects, agents, plugins, secrets, workspaces (`server/src/services/`)
- **Models**: Database schema definitions and shared type models (`packages/db/src/schema/`, `packages/shared/src/types/`)
- **Components**: React UI components, hooks, and pages (`ui/src/components/`, `ui/src/pages/`, `ui/src/hooks/`)
- **Utils**: Shared utilities, validators, and adapter helpers (`packages/shared/src/`, `packages/adapter-utils/src/`)
- **Repositories**: CLI prompts, configuration, and health checks (`cli/src/prompts/`, `cli/src/checks/`)

> See [`codebase-map.json`](./codebase-map.json) for complete symbol counts and dependency graphs.

## Detected Design Patterns

| Pattern | Confidence | Locations | Description |
|---------|------------|-----------|-------------|
| Adapter | 95% | `packages/adapters/*` | Pluggable AI agent adapters (claude-local, cursor-local, codex-local, gemini-local, opencode-local, openclaw-gateway, pi-local) |
| Plugin System | 90% | `packages/plugins/sdk/`, `server/src/services/plugin-*` | Extensible plugin SDK with lifecycle management, sandboxed runtime, tool registry, and job scheduling |
| Service Layer | 90% | `server/src/services/` | Business logic encapsulated in service modules (access, activity, agents, issues, projects, secrets, workspaces) |
| Repository/DAO | 85% | `packages/db/src/schema/` | Database schema with Drizzle ORM providing typed data access |
| Middleware Chain | 85% | `server/src/middleware/` | Express middleware for auth, actor resolution, and request processing |
| Bridge Pattern | 80% | `ui/src/plugins/bridge.ts` | Plugin bridge for iframe-based plugin communication with host application |
| Factory | 75% | `ui/src/adapters/registry.ts` | Adapter registry creating UI modules per agent type |

## Entry Points

- [`server/src/index.ts`](../../server/src/index.ts) — Server bootstrap and startup
- [`server/src/app.ts`](../../server/src/app.ts) — Express application setup
- [`ui/src/main.tsx`](../../ui/src/main.tsx) — React SPA entry
- [`ui/src/App.tsx`](../../ui/src/App.tsx) — Root React component (imported by 38 files)
- [`cli/src/index.ts`](../../cli/src/index.ts) — CLI entry point
- [`packages/plugins/sdk/src/index.ts`](../../packages/plugins/sdk/src/index.ts) — Plugin SDK exports

## Public API

| Symbol | Type | Location |
|--------|------|----------|
| `startServer` | Function | `server/src/index.ts:71` |
| `accessService` | Function | `server/src/services/access.ts:16` |
| `activityService` | Function | `server/src/services/activity.ts:12` |
| `actorMiddleware` | Function | `server/src/middleware/auth.ts:20` |
| `HttpError` | Class | `server/src/errors.ts:1` |
| `PaperclipApiClient` | Class | `cli/src/client/http.ts:26` |
| `Agent` | Type | `packages/shared/src/types/agent.ts:12` |
| `AdapterRuntime` | Type | `packages/adapter-utils/src/types.ts:13` |

> See [`codebase-map.json`](./codebase-map.json) for the full list of 1290+ exported symbols.

## Internal System Boundaries

The system has clear domain boundaries:

- **Auth domain**: BetterAuth-based session management, JWT tokens for agent authentication (`server/src/agent-auth-jwt.ts`)
- **Project management domain**: Issues, projects, goals, approvals — all managed through dedicated services
- **Agent orchestration domain**: Adapter system with execution contexts, session management, and workspace operations
- **Plugin domain**: Sandboxed plugin runtime with capability-based permissions, tool registry, webhooks, and scheduled jobs
- **Storage domain**: Abstracted storage layer supporting S3 and local providers (`server/src/storage/`)
- **Secrets domain**: Secret management with provider abstraction and encrypted storage (`server/src/secrets/`)

## Key Decisions & Trade-offs

- **Monorepo over polyrepo**: Enables shared types and validators across server/UI/CLI while maintaining separate build targets
- **Adapter pattern for AI agents**: Allows adding new AI providers without modifying core business logic
- **Plugin sandbox**: Plugins run in isolated contexts with capability-based permissions for security
- **Embedded PostgreSQL option**: Supports both external PostgreSQL and embedded mode for easier local development
- **Drizzle ORM**: Chosen for type-safe database access with migration support

## Top Directories Snapshot

- `ui/` — React frontend (~200+ components, pages, hooks)
- `server/` — Express API server (~50+ services, routes)
- `cli/` — Command-line interface (~30+ commands)
- `packages/shared/` — Shared types, validators, constants
- `packages/db/` — Database schema and migrations
- `packages/adapters/` — 7 AI agent adapters
- `packages/adapter-utils/` — Shared adapter utilities
- `packages/plugins/` — Plugin SDK and examples
- `tests/e2e/` — End-to-end test suites

## Related Resources

- [Project Overview](./project-overview.md)
- [Data Flow & Integrations](./data-flow.md)
- [Codebase Map](./codebase-map.json)
