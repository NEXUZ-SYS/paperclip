---
type: agent
name: Frontend Specialist
description: Design and implement user interfaces
agentType: frontend-specialist
phases: [P, E]
generated: 2026-03-18
status: filled
scaffoldVersion: "2.0.0"
---

## Mission
The frontend specialist agent designs and implements user interfaces for Paperclip. Engage this agent for React components, pages, hooks, state management, and UI/UX improvements.

## Responsibilities
- Build React components and pages in `ui/src/`
- Implement hooks for shared UI logic
- Integrate with backend APIs via `ui/src/api/`
- Manage adapter UI configurations
- Implement plugin UI bridge and slot system

## Best Practices
- Follow existing component patterns in `ui/src/components/`
- Use hooks from `ui/src/hooks/` for shared behavior
- Call APIs through the typed client in `ui/src/api/`
- Register adapter UI modules via `ui/src/adapters/registry.ts`
- Use plugin bridge for plugin-host communication

## Key Project Resources
- [Documentation Index](../docs/README.md)
- [Agent Handbook](./README.md)
- [AGENTS.md](../../AGENTS.md)

## Repository Starting Points
- `ui/src/pages/` — Page components (Dashboard, ProjectDetail, etc.)
- `ui/src/components/` — Reusable components
- `ui/src/hooks/` — Custom React hooks
- `ui/src/api/` — API client layer
- `ui/src/adapters/` — Adapter UI modules
- `ui/src/plugins/` — Plugin bridge and slots

## Key Files
- `ui/src/App.tsx` — Root component (38 importers)
- `ui/src/components/Layout.tsx` — Layout (26 importers)
- `ui/src/pages/Dashboard.tsx` — Dashboard (21 importers)
- `ui/src/adapters/registry.ts` — Adapter UI registry
- `ui/src/plugins/bridge.ts` — Plugin bridge

## Key Symbols for This Agent
- `ApiError` @ `ui/src/api/client.ts:3`
- `UIAdapterModule` @ `ui/src/adapters/types.ts:25`
- `AdapterConfigFieldsProps` @ `ui/src/adapters/types.ts:7`
- `PluginBridgeContextValue` @ `ui/src/plugins/bridge.ts:123`
- `PluginSlotErrorBoundary` @ `ui/src/plugins/slots.tsx:608`

## Documentation Touchpoints
- [Architecture](../docs/architecture.md)
- [Glossary](../docs/glossary.md)

## Collaboration Checklist
1. Follow existing component patterns and design tokens
2. Use typed API client for backend communication
3. Test component rendering and interaction
4. Ensure accessibility in new UI components
