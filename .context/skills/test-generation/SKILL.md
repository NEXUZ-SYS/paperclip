---
type: skill
name: Test Generation
description: Generate comprehensive test cases for code
skillSlug: test-generation
phases: [E, V]
generated: 2026-03-18
status: filled
scaffoldVersion: "2.0.0"
---

# Test Generation - Paperclip

Gerar testes abrangentes para o projeto Paperclip usando o framework de testes do monorepo.

## Frameworks

| Tipo | Framework | Localização |
|------|-----------|-------------|
| Unit | Vitest | Colocado com o código (`*.test.ts`) |
| Integration | Vitest | `apps/server/src/**/*.test.ts` |
| E2E | Playwright | `apps/ui/e2e/` |

## Padrões por Workspace

### Server (`apps/server/`)
```typescript
import { describe, it, expect, beforeEach } from "vitest";

describe("ServiceName", () => {
  // Setup: usar database real para integration tests
  // Mockar apenas dependências externas (APIs, email, etc.)

  it("should <comportamento esperado>", async () => {
    // Arrange → Act → Assert
  });
});
```

### Database (`packages/db/`)
```typescript
// Testar queries complexas contra PostgreSQL real
// Usar transações para isolamento entre testes
// Verificar migrations com dados de exemplo
```

### UI (`apps/ui/`)
```typescript
import { render, screen } from "@testing-library/react";
import userEvent from "@testing-library/user-event";

// Testar componentes com interações de usuário
// Mockar API calls com MSW ou stubs
// Verificar estados de loading, erro e sucesso
```

### Plugin SDK (`packages/plugin-sdk/`)
```typescript
// Testar API pública do SDK
// Verificar que capabilities são respeitadas
// Testar sandbox isolation
```

## Instruções

1. Identificar o tipo de código (route, service, component, query)
2. Escolher framework apropriado (Vitest ou Playwright)
3. Gerar casos de teste cobrindo:
   - Happy path
   - Edge cases (null, empty, limites)
   - Error handling
   - Autenticação/autorização (quando aplicável)
4. Colocar arquivo de teste junto ao código fonte
5. Executar: `pnpm --filter <workspace> test`

## Convenções

- Nomes descritivos: `should return 404 when issue not found`
- Um `describe` por módulo/componente
- Evitar snapshots para lógica de negócio
- Database: usar real PostgreSQL, não mocks
- Cleanup: garantir que testes não deixam estado sujo
