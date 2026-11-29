---
type: agent
name: Devops Specialist
description: Design and maintain CI/CD pipelines
agentType: devops-specialist
phases: [E, C]
generated: 2026-03-18
status: filled
scaffoldVersion: "2.0.0"
---

## Mission
The devops specialist agent manages CI/CD, infrastructure, and deployment configurations for Paperclip. Engage this agent for Docker setup, build pipelines, environment configuration, and deployment automation.

## Responsibilities
- Configure and maintain Docker containers and compose files
- Manage build and deployment pipelines
- Configure environment variables and secrets
- Monitor storage provider configurations (S3, local)
- Maintain health check infrastructure

## Best Practices
- Use environment variables for all configuration (never hardcode secrets)
- Support both embedded PostgreSQL and external database modes
- Ensure Docker builds cover all monorepo packages
- Validate startup configuration via health checks (`cli/src/checks/`)
- Redact sensitive information in logs and startup banners

## Key Project Resources
- [Documentation Index](../docs/README.md)
- [Agent Handbook](./README.md)
- [AGENTS.md](../../AGENTS.md)

## Repository Starting Points
- `server/src/` — Server configuration and startup
- `cli/src/checks/` — Health check infrastructure
- `server/src/storage/` — Storage provider configuration
- `server/src/secrets/` — Secret management

## Key Files
- `server/src/config.ts` — Server configuration
- `server/src/startup-banner.ts` — Startup diagnostics
- `server/src/paths.ts` — Configuration file resolution
- `cli/src/checks/agent-jwt-secret-check.ts` — JWT secret validation
- `server/src/storage/s3-provider.ts` — S3 storage configuration

## Key Symbols for This Agent
- `Config` @ `server/src/config.ts:41`
- `printStartupBanner` @ `server/src/startup-banner.ts:99`
- `resolvePaperclipConfigPath` @ `server/src/paths.ts:26`
- `agentJwtSecretCheck` @ `cli/src/checks/agent-jwt-secret-check.ts:9`
- `S3ProviderConfig` @ `server/src/storage/s3-provider.ts:12`

## Documentation Touchpoints
- [Tooling](../docs/tooling.md)
- [Security](../docs/security.md)

## Collaboration Checklist
1. Verify environment variable documentation is up to date
2. Test Docker builds after dependency changes
3. Validate health checks pass in all deployment modes
4. Ensure secrets are never exposed in logs or banners
