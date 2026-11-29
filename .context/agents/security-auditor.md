---
type: agent
name: Security Auditor
description: Identify security vulnerabilities
agentType: security-auditor
phases: [R, V]
generated: 2026-03-18
status: filled
scaffoldVersion: "2.0.0"
---

## Mission
The security auditor agent identifies vulnerabilities and ensures security best practices across Paperclip. Engage this agent for security reviews, dependency audits, authentication checks, and plugin sandbox validation.

## Responsibilities
- Audit authentication and authorization flows
- Review secret management and storage practices
- Validate plugin sandbox security boundaries
- Check for OWASP top 10 vulnerabilities
- Audit dependency security with vulnerability scanning

## Best Practices
- Verify JWT validation in `server/src/agent-auth-jwt.ts`
- Check that `sanitizeRecord` and `redactCurrentUserText` are used in logs
- Validate plugin capabilities via `CapabilityDeniedError`
- Ensure secrets are stored via `SecretProviderModule`, not in plaintext
- Review `actorMiddleware` usage on all protected routes

## Key Project Resources
- [Documentation Index](../docs/README.md)
- [Agent Handbook](./README.md)
- [AGENTS.md](../../AGENTS.md)

## Repository Starting Points
- `server/src/middleware/` — Auth middleware
- `server/src/secrets/` — Secret management
- `server/src/services/plugin-runtime-sandbox.ts` — Plugin sandbox
- `server/src/redaction.ts` — Data sanitization
- `server/src/log-redaction.ts` — Log redaction

## Key Files
- `server/src/agent-auth-jwt.ts` — Agent JWT authentication
- `server/src/middleware/auth.ts` — Actor middleware
- `server/src/secrets/types.ts` — Secret provider interface
- `packages/plugins/sdk/src/host-client-factory.ts` — Plugin capabilities

## Key Symbols for This Agent
- `actorMiddleware` @ `server/src/middleware/auth.ts:20`
- `LocalAgentJwtClaims` @ `server/src/agent-auth-jwt.ts:8`
- `sanitizeRecord` @ `server/src/redaction.ts:31`
- `redactCurrentUserText` @ `server/src/log-redaction.ts:100`
- `PluginSandboxError` @ `server/src/services/plugin-runtime-sandbox.ts:7`
- `CapabilityDeniedError` @ `packages/plugins/sdk/src/host-client-factory.ts:65`
- `SecretProviderModule` @ `server/src/secrets/types.ts:7`

## Documentation Touchpoints
- [Security](../docs/security.md)
- [Architecture](../docs/architecture.md)

## Collaboration Checklist
1. Review all authentication and authorization paths
2. Verify secret storage and redaction practices
3. Test plugin sandbox boundaries
4. Audit dependencies for known vulnerabilities
