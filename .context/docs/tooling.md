---
type: doc
name: tooling
description: Scripts, IDE settings, automation, and developer productivity tips
category: tooling
generated: 2026-03-18
status: filled
scaffoldVersion: "2.0.0"
---

## Tooling & Productivity Guide

Paperclip provides a comprehensive set of development tools and scripts to keep contributors productive across the monorepo.

## Required Tooling

- **Node.js**: LTS version required for all packages
- **pnpm**: Package manager for monorepo workspace management — `npm install -g pnpm`
- **PostgreSQL**: Database server (or use embedded mode for local development)
- **Docker** (optional): For containerized deployment and testing
- **Git**: Required for workspace operations and agent worktree management

## Recommended Automation

- **Drizzle Kit**: Database schema management and migration generation — `pnpm drizzle-kit generate` / `pnpm drizzle-kit push`
- **TypeScript**: Strict mode across all packages — `pnpm tsc --noEmit` for type checking
- **Vitest**: Test runner with watch mode — `pnpm test -- --watch`
- **Vite**: Frontend dev server with HMR — `cd ui && pnpm dev`
- **Scripts**: Migration utilities in `scripts/` (e.g., `migrate-inline-env-secrets.ts`)

## IDE / Editor Setup

- **TypeScript**: Ensure workspace TypeScript version is selected (not bundled)
- **ESLint**: Follow workspace ESLint configuration
- **Path aliases**: Configure IDE to resolve pnpm workspace package imports
- **Recommended extensions**: ESLint, Prettier, TypeScript, Tailwind CSS IntelliSense

## Productivity Tips

- Use `pnpm dev` at the root to start all services concurrently
- The CLI (`cli/`) can be used to manage agents and run health checks locally
- Embedded PostgreSQL mode avoids the need for a separate database server during development
- Plugin development can use the example plugins in `packages/plugins/examples/` as templates

## Related Resources

- [Development Workflow](./development-workflow.md)
