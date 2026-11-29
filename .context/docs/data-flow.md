---
type: doc
name: data-flow
description: How data moves through the system and external integrations
category: data-flow
generated: 2026-03-18
status: filled
scaffoldVersion: "2.0.0"
---

## Data Flow & Integrations

Data in Paperclip flows through a layered pipeline: user interactions in the React UI trigger API calls to the Express server, which delegates to service modules. Services read/write to PostgreSQL via Drizzle ORM and may dispatch agent execution through adapter modules. Agent adapters communicate with external AI providers and report results back through the service layer, updating issues and workspaces.

## Module Dependencies

- **ui/** → `packages/shared` (types, validators, constants), `ui/src/api/` (API client layer)
- **server/** → `packages/db` (database), `packages/shared` (types), `server/src/services/` (business logic)
- **cli/** → `packages/shared` (types), `cli/src/client/` (HTTP client to server API)
- **packages/adapters/** → `packages/adapter-utils` (shared adapter runtime, session, types)
- **packages/plugins/sdk/** → standalone SDK for plugin authors
- **packages/db/** → `packages/shared` (types for schema definitions)

## Service Layer

- `accessService` @ `server/src/services/access.ts` — Invitations, team membership, board claims
- `activityService` @ `server/src/services/activity.ts` — Activity feed and event tracking
- `secretsService` @ `server/src/services/secrets.ts` — Secret management with provider abstraction
- `plugin-lifecycle` @ `server/src/services/plugin-lifecycle.ts` — Plugin activation, deactivation, health
- `plugin-runtime-sandbox` @ `server/src/services/plugin-runtime-sandbox.ts` — Sandboxed plugin execution
- `plugin-tool-registry` @ `server/src/services/plugin-tool-registry.ts` — Plugin tool registration
- `plugin-job-scheduler` @ `server/src/services/plugin-job-scheduler.ts` — Scheduled job execution for plugins
- `workspace-operations` @ `server/src/services/workspace-operations.ts` — Git workspace management
- `work-products` @ `server/src/services/work-products.ts` — Issue work product tracking
- `storageService` @ `server/src/storage/` — Abstracted file storage (S3 / local)

## High-level Flow

```mermaid
graph TD
    UI[React UI] -->|REST API| Server[Express Server]
    CLI[CLI Tool] -->|REST API| Server
    Server -->|Drizzle ORM| DB[(PostgreSQL)]
    Server -->|Adapter System| Adapters[AI Agent Adapters]
    Adapters -->|Local Process| Claude[Claude Local]
    Adapters -->|Local Process| Cursor[Cursor Local]
    Adapters -->|Local Process| Codex[Codex Local]
    Adapters -->|Local Process| Gemini[Gemini Local]
    Adapters -->|Gateway| OpenClaw[OpenClaw Gateway]
    Adapters -->|Local Process| OpenCode[OpenCode Local]
    Adapters -->|Local Process| Pi[Pi Local]
    Server -->|Plugin Bridge| Plugins[Plugin System]
    Plugins -->|Sandbox| PluginRuntime[Plugin Runtime]
    Server -->|Provider| Storage[Storage S3/Local]
    Server -->|Provider| Secrets[Secret Store]
```

The primary pipeline:
1. User creates/updates an issue in the UI
2. UI calls server API routes (`server/src/routes/`)
3. Route handlers validate input via shared validators (`packages/shared/src/validators/`)
4. Services process business logic and persist to DB
5. If agent work is needed, the workspace operation system prepares a git worktree
6. An adapter is selected and invoked with execution context
7. The adapter manages AI agent session, streaming transcript back
8. On completion, work products are recorded and the issue is updated

## Internal Movement

Modules collaborate primarily through direct function calls within the server process. Key internal communication patterns:

- **Service-to-service**: Services import and call each other directly (e.g., issue service calls workspace operations)
- **Event-based activity**: Activity events are recorded through `activityService` for audit trails
- **Plugin communication**: Plugins use a JSON-RPC protocol over the bridge for host-plugin interaction
- **Adapter session management**: Adapters use `AdapterSessionCodec` for session serialization and `AdapterSessionManagement` for compaction
- **Heartbeats**: Active agent runs are tracked via heartbeat polling (`ui/src/api/heartbeats.ts`)

## External Integrations

- **AI Providers**: Claude, Cursor, Codex, Gemini, OpenCode, Pi — connected via local process adapters; OpenClaw via gateway
- **PostgreSQL**: Primary data store, supports both external and embedded modes
- **S3-compatible Storage**: File/artifact storage via configurable provider (`server/src/storage/s3-provider.ts`)
- **BetterAuth**: Authentication provider for session management
- **Git**: Workspace operations use git worktrees for agent code changes

## Related Resources

- [Architecture](./architecture.md)
