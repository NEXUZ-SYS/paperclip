---
type: doc
name: development-workflow
description: Day-to-day engineering processes, branching, and contribution guidelines
category: workflow
generated: 2026-03-18
status: filled
scaffoldVersion: "2.0.0"
---

## Development Workflow

Paperclip uses a pnpm monorepo workflow. Development is done locally with hot-reload for both the UI (Vite) and server. The codebase follows TypeScript strict mode across all packages.

## Branching & Releases

- **Trunk-based development**: Work happens on feature branches off `master`
- **Pull requests**: All changes go through PR review before merging to `master`
- **Branch naming**: Feature branches follow `feature/description` or issue-based naming
- **Releases**: Tagged from `master` after passing CI checks

## Local Development

- Install: `pnpm install`
- Run all: `pnpm dev`
- Build: `pnpm build`
- Server only: `cd server && pnpm dev`
- UI only: `cd ui && pnpm dev`
- CLI: `cd cli && pnpm dev`
- Database migrations: managed via Drizzle Kit

## Code Review Expectations

- All PRs require at least one review before merge
- TypeScript strict mode must pass — no `any` escape hatches without justification
- Shared types and validators in `packages/shared/` must be used for API contracts
- New adapters must implement the full `AdapterRuntime` interface
- Plugin changes must include SDK compatibility verification
- See AGENTS.md for AI agent collaboration guidelines

## Related Resources

- [Testing Strategy](./testing-strategy.md)
- [Tooling](./tooling.md)
