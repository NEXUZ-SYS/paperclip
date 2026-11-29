---
type: skill
name: Code Review
description: Review code quality, patterns, and best practices
skillSlug: code-review
phases: [R, V]
generated: 2026-03-18
status: filled
scaffoldVersion: "2.0.0"
---

# Code Review - Paperclip

Revisar qualidade de código, padrões e boas práticas específicas do projeto Paperclip.

## Stack e Padrões

### Server (Express + TypeScript)
- Routes em `apps/server/src/routes/` seguindo RESTful patterns
- Services encapsulam lógica de negócio
- Drizzle ORM para todas as queries (packages/db)
- Validação com Zod em boundaries (API input)
- BetterAuth para autenticação/autorização
- Error handling consistente com tipos de erro padronizados

### UI (React + Vite + TypeScript)
- Componentes Radix UI com Tailwind CSS
- Estado com React Query para server state
- Formulários com padrões de validação consistentes
- Lazy loading para rotas/componentes pesados

### Packages Compartilhados
- `@paperclipai/shared` para tipos e utilitários cross-workspace
- `@paperclipai/db` para schema Drizzle e migrations
- `@paperclipai/plugin-sdk` para API pública de plugins

## Pontos de Atenção

### Críticos
- SQL injection via raw queries
- Auth bypass em rotas protegidas
- Secrets em código
- Plugin sandbox escape

### Importantes
- Consistência de tipos entre frontend e backend
- Tratamento de erros em async operations
- Migrations que podem falhar em dados existentes
- Bundle size em imports de dependências

### Sugestões
- Naming conventions (camelCase para JS/TS, snake_case para DB columns)
- Documentação de funções públicas exportadas
- Simplificação de lógica complexa
- Reutilização de componentes/utilitários existentes

## Formato de Output

```markdown
### <severidade> <arquivo>:<linha>
**Problema**: <descrição>
**Sugestão**: <código ou abordagem sugerida>
```

Severidades: 🔴 Crítico | 🟡 Importante | 🔵 Sugestão
