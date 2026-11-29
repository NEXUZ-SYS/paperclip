---
type: doc
name: glossary
description: Project terminology, type definitions, domain entities, and business rules
category: glossary
generated: 2026-03-18
status: filled
scaffoldVersion: "2.0.0"
---

## Glossary & Domain Concepts

Paperclip's domain centers on AI-assisted project management. The following terms are used throughout the codebase and documentation.

## Core Terms

- **Agent**: An AI coding agent (Claude, Cursor, Codex, etc.) that can be assigned to work on issues. Defined in `packages/shared/src/types/agent.ts`
- **Adapter**: A module that bridges Paperclip with a specific AI provider. Each adapter implements `AdapterRuntime` from `packages/adapter-utils/src/types.ts`
- **Issue**: A unit of work within a project, similar to GitHub issues. Can be assigned to human users or AI agents
- **Project**: A collection of issues, owned by a company
- **Goal**: A high-level objective that groups related issues
- **Approval**: A review/approval workflow for agent-produced work
- **Workspace**: A git worktree created for an agent to work in isolation
- **Work Product**: The output of an agent's work on an issue (code changes, PRs)
- **Plugin**: An extension that adds functionality via the Plugin SDK, running in a sandboxed environment
- **Company**: The organizational unit that owns projects, agents, and team members
- **Run**: A single execution session of an agent working on an issue
- **Transcript**: The log/output stream of an agent run
- **Heartbeat**: Periodic status check for active agent runs
- **Adapter Runtime**: The interface contract for AI agent adapters (`AdapterRuntime`)
- **Execution Context**: The environment and parameters provided to an adapter for a run (`AdapterExecutionContext`)

## Type Definitions

- `Agent` @ `packages/shared/src/types/agent.ts:12`
- `AgentConfigRevision` @ `packages/shared/src/types/agent.ts:44`
- `ActivityEvent` @ `packages/shared/src/types/activity.ts:1`
- `AgentEnvConfig` @ `packages/shared/src/types/secrets.ts:23`
- `AdapterRuntime` @ `packages/adapter-utils/src/types.ts:13`
- `AdapterExecutionContext` @ `packages/adapter-utils/src/types.ts:115`
- `AdapterExecutionResult` @ `packages/adapter-utils/src/types.ts:64`

> See [`codebase-map.json`](./codebase-map.json) for the full type index (390+ types).

## Enumerations

- `AgentAdapterType` @ `packages/shared/src/constants.ts:35` — Supported adapter types
- `AgentIconName` @ `packages/shared/src/constants.ts:109` — Available agent icons
- `AdapterBillingType` @ `packages/adapter-utils/src/types.ts:33` — Billing models
- `AdapterEnvironmentCheckLevel` @ `packages/adapter-utils/src/types.ts:131` — Environment check severity
- `AdapterEnvironmentTestStatus` @ `packages/adapter-utils/src/types.ts:141` — Test result status

## Acronyms & Abbreviations

- **SPA**: Single Page Application (the React UI)
- **ORM**: Object-Relational Mapping (Drizzle)
- **JWT**: JSON Web Token (agent authentication)
- **SDK**: Software Development Kit (Plugin SDK)
- **RPC**: Remote Procedure Call (plugin communication protocol)

## Related Resources

- [Project Overview](./project-overview.md)
