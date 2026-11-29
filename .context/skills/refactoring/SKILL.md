---
type: skill
name: Refactoring
description: Safe code refactoring with step-by-step approach
skillSlug: refactoring
phases: [E]
generated: 2026-03-18
status: filled
scaffoldVersion: "2.0.0"
---

# Refactoring - Paperclip

Refatoração segura de código com abordagem incremental no monorepo Paperclip.

## Princípios

1. **Testes primeiro**: Garantir cobertura de testes antes de refatorar
2. **Passos pequenos**: Cada commit deve compilar e passar nos testes
3. **Sem mudança de comportamento**: Refatoração pura, separada de features
4. **Respeitar boundaries**: Não misturar mudanças entre workspaces sem necessidade

## Processo

### 1. Análise
- Identificar code smell ou problema estrutural
- Mapear dependências (imports, exports, uso entre workspaces)
- Verificar testes existentes

### 2. Planejamento
- Definir sequência de passos atômicos
- Cada passo: uma transformação, um commit
- Identificar riscos (breaking changes em APIs públicas)

### 3. Execução
- Aplicar transformação
- Verificar compilação: `pnpm build` no workspace afetado
- Rodar testes: `pnpm --filter <workspace> test`
- Commit intermediário

### 4. Verificação
- `pnpm build` em todo o monorepo
- `pnpm test` completo
- Revisar diff final para garantir que comportamento não mudou

## Padrões Comuns no Paperclip

### Extract Service
```
Route handler com lógica → Service dedicado
apps/server/src/routes/foo.ts → apps/server/src/services/foo.ts
```

### Extract Shared Types
```
Tipos duplicados entre server/ui → packages/shared/src/types/
```

### Consolidate Database Queries
```
Queries inline em routes → Funções em packages/db/src/queries/
```

### Extract UI Component
```
JSX complexo inline → Componente reutilizável em apps/ui/src/components/
```

## Ferramentas

```bash
pnpm --filter <workspace> build    # Verificar compilação
pnpm --filter <workspace> test     # Rodar testes
pnpm build                         # Build completo do monorepo
pnpm typecheck                     # Verificação de tipos
```

## Cuidados

- **Plugin SDK**: mudanças são breaking para plugins externos
- **Database schema**: refatorações precisam de migrations
- **Shared types**: mudanças afetam server e UI simultaneamente
- **Imports circulares**: verificar ao mover código entre packages
