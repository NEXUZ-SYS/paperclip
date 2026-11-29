---
type: agent
name: Performance Optimizer
description: Identify performance bottlenecks
agentType: performance-optimizer
phases: [E, V]
generated: 2026-03-18
status: filled
scaffoldVersion: "2.0.0"
---

## Mission
The performance optimizer agent identifies bottlenecks and improves performance across the Paperclip stack. Engage this agent for query optimization, bundle size reduction, rendering performance, and caching strategies.

## Responsibilities
- Profile and optimize database queries
- Reduce frontend bundle size and improve load times
- Optimize server response times for API endpoints
- Implement caching strategies where appropriate
- Monitor and improve adapter execution performance

## Best Practices
- Measure before optimizing — profile to find actual bottlenecks
- Optimize database queries in `server/src/services/` first (biggest impact)
- Use React profiler for component rendering issues
- Monitor adapter session compaction for agent performance
- Keep `packages/shared/` lean to reduce import overhead

## Key Project Resources
- [Documentation Index](../docs/README.md)
- [Agent Handbook](./README.md)
- [AGENTS.md](../../AGENTS.md)

## Repository Starting Points
- `server/src/services/` — Service layer (query optimization)
- `server/src/routes/` — API response optimization
- `ui/src/` — Frontend performance
- `packages/adapter-utils/src/` — Adapter performance

## Key Files
- `server/src/services/workspace-operations.ts` — Workspace operations
- `packages/adapter-utils/src/session-compaction.ts` — Session management
- `ui/src/App.tsx` — React root (lazy loading opportunities)

## Key Symbols for This Agent
- `AdapterSessionManagement` @ `packages/adapter-utils/src/session-compaction.ts:10`
- `advanceSchedulePointer` @ `server/src/services/plugin-job-scheduler.ts:567`
- `StorageProvider` @ `server/src/storage/types.ts:31`

## Documentation Touchpoints
- [Architecture](../docs/architecture.md)
- [Data Flow](../docs/data-flow.md)

## Collaboration Checklist
1. Profile before optimizing — measure the actual bottleneck
2. Document performance baselines and improvements
3. Verify optimizations don't break functionality
4. Add performance tests for critical paths
