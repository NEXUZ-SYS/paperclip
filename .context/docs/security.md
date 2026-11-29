---
type: doc
name: security
description: Security policies, authentication, secrets management, and compliance requirements
category: security
generated: 2026-03-18
status: filled
scaffoldVersion: "2.0.0"
---

## Security & Compliance Notes

Paperclip implements multiple security layers to protect user data, agent credentials, and plugin execution. Security boundaries are enforced between the host application and plugins, and between the server and AI agent adapters.

## Authentication & Authorization

- **User authentication**: Handled by BetterAuth with session-based tokens. See `server/src/index.ts` for session setup
- **Agent authentication**: JWT-based authentication for local agents (`server/src/agent-auth-jwt.ts`). Agent JWT secrets are verified at startup (`cli/src/checks/agent-jwt-secret-check.ts`)
- **Actor middleware**: Request-level actor resolution via `actorMiddleware` (`server/src/middleware/auth.ts:20`)
- **Access control**: Team membership and invitation management through `accessService` (`server/src/services/access.ts`)
- **Board claims**: Challenge-response system for board ownership (`server/src/board-claim.ts`)

## Secrets & Sensitive Data

- **Secret provider abstraction**: Pluggable secret storage via `SecretProviderModule` (`server/src/secrets/types.ts:7`)
- **Secret versioning**: `StoredSecretVersionMaterial` tracks secret versions (`server/src/secrets/types.ts:3`)
- **Environment config**: Agent environment variables managed through `AgentEnvConfig` with encrypted bindings (`packages/shared/src/types/secrets.ts`)
- **Log redaction**: Automatic redaction of sensitive data in logs (`server/src/log-redaction.ts`, `server/src/redaction.ts`)
- **Connection string redaction**: Database URLs are redacted in startup banners (`server/src/startup-banner.ts`)
- **Sanitization**: Record-level sanitization for event payloads (`sanitizeRecord` @ `server/src/redaction.ts:31`)

## Plugin Security

- **Sandboxed execution**: Plugins run in `PluginSandboxError`-protected environments (`server/src/services/plugin-runtime-sandbox.ts`)
- **Capability-based permissions**: `CapabilityDeniedError` enforces plugin capability boundaries (`packages/plugins/sdk/src/host-client-factory.ts:65`)
- **Bridge isolation**: Plugin UI runs in iframes with controlled bridge communication (`ui/src/plugins/bridge.ts`)

## Related Resources

- [Architecture](./architecture.md)
