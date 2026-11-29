---
slug: error-handling
category: operations
generatedAt: 2026-03-18T00:14:09.022Z
relevantFiles:
  - ui/src/api/client.ts
  - cli/src/client/http.ts
  - packages/plugins/sdk/src/host-client-factory.ts
  - server/src/errors.ts
  - packages/plugins/sdk/src/protocol.ts
---

# How are errors handled?

## Error Handling

### Implementation Details

- Error handling symbol: ApiError
- Error handling symbol: ApiRequestError
- Error handling symbol: CapabilityDeniedError
- Error handling symbol: HttpError
- Error handling symbol: JsonRpcCallError