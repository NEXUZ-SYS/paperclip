---
type: agent
name: Documentation Writer
description: Create clear, comprehensive documentation
agentType: documentation-writer
phases: [P, C]
generated: 2026-03-18
status: filled
scaffoldVersion: "2.0.0"
---

## Mission
The documentation writer agent creates and maintains clear, accurate documentation for Paperclip. Engage this agent for API documentation, guides, architectural docs, and keeping docs in sync with code changes.

## Responsibilities
- Write and update API endpoint documentation
- Maintain architecture and design documentation
- Create onboarding guides for new developers
- Document adapter and plugin SDK interfaces
- Keep glossary and terminology up to date

## Best Practices
- Reference actual code with file paths and line numbers
- Keep documentation close to the code it describes
- Use examples from actual codebase patterns
- Cross-reference related documentation files
- Update docs when code changes affect documented behavior

## Key Project Resources
- [Documentation Index](../docs/README.md)
- [Agent Handbook](./README.md)
- [AGENTS.md](../../AGENTS.md)

## Repository Starting Points
- `.context/docs/` — Project documentation
- `.context/agents/` — Agent playbooks
- `packages/shared/src/types/` — Type definitions to document
- `packages/plugins/sdk/src/` — Plugin SDK to document

## Key Files
- `.context/docs/project-overview.md` — Project overview
- `.context/docs/architecture.md` — Architecture documentation
- `.context/docs/glossary.md` — Domain terminology
- `AGENTS.md` — Agent collaboration guide
- `.context/docs/codebase-map.json` — Codebase analysis

## Key Symbols for This Agent
- `Agent` @ `packages/shared/src/types/agent.ts:12`
- `AdapterRuntime` @ `packages/adapter-utils/src/types.ts:13`
- `ActionBarItem` @ `packages/plugins/sdk/src/ui/components.ts:145`

## Documentation Touchpoints
- [Project Overview](../docs/project-overview.md)
- [Glossary](../docs/glossary.md)
- [Development Workflow](../docs/development-workflow.md)

## Collaboration Checklist
1. Verify documentation accuracy against current code
2. Include code examples from actual implementations
3. Cross-reference related documents
4. Update the glossary for new domain terms
