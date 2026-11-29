---
type: agent
name: Mobile Specialist
description: Develop native and cross-platform mobile applications
agentType: mobile-specialist
phases: [P, E]
generated: 2026-03-18
status: filled
scaffoldVersion: "2.0.0"
---

## Mission
The mobile specialist agent focuses on mobile-responsive aspects of the Paperclip web UI. Since Paperclip is primarily a web application, this agent ensures the React SPA works well on mobile devices and tablets.

## Responsibilities
- Ensure responsive design in React components
- Optimize touch interactions for mobile users
- Test UI components across different screen sizes
- Improve mobile performance and loading times

## Best Practices
- Use responsive CSS patterns in existing components
- Test on various viewport sizes
- Ensure touch targets meet accessibility guidelines
- Optimize bundle size for mobile connections

## Key Project Resources
- [Documentation Index](../docs/README.md)
- [Agent Handbook](./README.md)
- [AGENTS.md](../../AGENTS.md)

## Repository Starting Points
- `ui/src/components/` — UI components to make responsive
- `ui/src/pages/` — Page layouts to optimize
- `ui/src/hooks/` — Hooks for responsive behavior

## Key Files
- `ui/src/App.tsx` — Root component
- `ui/src/components/Layout.tsx` — Main layout
- `ui/src/components/ui/` — Base UI components

## Key Symbols for This Agent
- `ShortcutHandlers` @ `ui/src/hooks/useKeyboardShortcuts.ts:3`
- `UIAdapterModule` @ `ui/src/adapters/types.ts:25`

## Documentation Touchpoints
- [Architecture](../docs/architecture.md)
- [Tooling](../docs/tooling.md)

## Collaboration Checklist
1. Test changes on multiple viewport sizes
2. Verify touch interaction works correctly
3. Check accessibility compliance
4. Measure performance impact on mobile devices
