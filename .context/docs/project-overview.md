---
type: doc
name: project-overview
description: High-level overview of the project, its purpose, and key components
category: overview
generated: 2026-03-18
status: filled
scaffoldVersion: "2.0.0"
---

## Project Overview

Paperclip is an AI-powered project management platform that orchestrates multiple AI coding agents to work on software engineering tasks. It provides a web dashboard for managing projects, issues, and goals, while allowing AI agents (Claude, Cursor, Codex, Gemini, and others) to autonomously work on assigned issues within managed git workspaces.

> **Detailed Analysis**: For complete symbol counts, architecture layers, and dependency graphs, see [`codebase-map.json`](./codebase-map.json).

## Quick Facts

- Root: `/home/walterfrey/Documentos/code/paperclip`
- Languages: TypeScript (630 .ts files, 156 .tsx files)
- Package manager: pnpm (workspaces)
- Database: PostgreSQL (Drizzle ORM)
- Test framework: Vitest
- Full analysis: [`codebase-map.json`](./codebase-map.json)

## Entry Points

- [`server/src/index.ts`](../../server/src/index.ts) — Server bootstrap (`startServer`)
- [`ui/src/main.tsx`](../../ui/src/main.tsx) — React SPA entry
- [`ui/src/App.tsx`](../../ui/src/App.tsx) — Root React component
- [`cli/src/index.ts`](../../cli/src/index.ts) — CLI entry point
- [`packages/plugins/sdk/src/index.ts`](../../packages/plugins/sdk/src/index.ts) — Plugin SDK

## Key Exports

Over 1,290 exported symbols across the codebase. See [`codebase-map.json`](./codebase-map.json) for the complete list. Notable exports include `startServer`, `accessService`, `activityService`, `HttpError`, `PaperclipApiClient`, `Agent`, `AdapterRuntime`, and the full Plugin SDK API.

## File Structure & Code Organization

- `ui/` — React frontend: components, pages, hooks, adapters, plugins bridge
- `server/` — Express API server: routes, services, middleware, storage, secrets
- `cli/` — Command-line tool: commands, client, prompts, health checks
- `packages/shared/` — Shared types, validators, constants across all workspaces
- `packages/db/` — Database schema (Drizzle), migrations, seed data
- `packages/adapters/` — AI agent adapters (claude-local, cursor-local, codex-local, gemini-local, opencode-local, openclaw-gateway, pi-local)
- `packages/adapter-utils/` — Shared adapter runtime, session management, types
- `packages/plugins/` — Plugin SDK and example plugins
- `tests/e2e/` — End-to-end test suites
- `scripts/` — Migration and utility scripts

## Technology Stack Summary

Paperclip is built entirely in TypeScript, running on Node.js. The frontend uses React with Vite as the build tool. The backend is an Express server with Drizzle ORM for PostgreSQL access. Authentication is handled by BetterAuth. The monorepo is managed with pnpm workspaces, and testing uses Vitest. Docker support is available for containerized deployment.

## Core Framework Stack

- **Backend**: Express.js with TypeScript, Drizzle ORM, BetterAuth
- **Frontend**: React 18+, Vite, TanStack Router/Query
- **Data**: PostgreSQL with Drizzle migrations, S3-compatible object storage
- **Agent Runtime**: Custom adapter system with session management and workspace isolation

## Getting Started Checklist

1. Install dependencies with `pnpm install`
2. Configure environment variables (copy `.env.example` to `.env`)
3. Start the development server with `pnpm dev`
4. Access the UI at the configured port
5. Review [Development Workflow](./development-workflow.md) for day-to-day tasks
6. See [Architecture](./architecture.md) for system design details

## Related Resources

- [Architecture](./architecture.md)
- [Development Workflow](./development-workflow.md)
- [Tooling](./tooling.md)
- [Codebase Map](./codebase-map.json)
