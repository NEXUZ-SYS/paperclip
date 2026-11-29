---
type: skill
name: PR Review
description: Review pull requests against team standards and best practices
skillSlug: pr-review
phases: [R, V]
generated: 2026-03-18
status: filled
scaffoldVersion: "2.0.0"
---

# PR Review - Paperclip

Revisar pull requests contra os padrões do projeto Paperclip, cobrindo qualidade de código, segurança, performance e consistência arquitetural.

## Checklist de Revisão

### 1. Escopo e Clareza
- [ ] PR tem descrição clara do que muda e porquê
- [ ] Mudanças são coesas (um concern por PR)
- [ ] Não inclui mudanças não relacionadas

### 2. Arquitetura
- [ ] Respeita separação de workspaces do monorepo
- [ ] Imports entre packages seguem dependências declaradas
- [ ] Server-side: Express routes → services → Drizzle queries
- [ ] UI: React components seguem padrões existentes (Radix + Tailwind)
- [ ] Plugin SDK: mudanças são backward-compatible

### 3. Database (Drizzle ORM)
- [ ] Migrations são incrementais e reversíveis
- [ ] Schema changes têm migration correspondente
- [ ] Queries usam Drizzle query builder (não raw SQL sem justificativa)
- [ ] Índices adicionados para queries frequentes

### 4. Segurança
- [ ] Autenticação BetterAuth verificada em rotas protegidas
- [ ] Inputs validados com Zod schemas
- [ ] Sem secrets hardcoded ou expostos
- [ ] Plugin runtime: sandboxing respeitado, capabilities verificadas

### 5. Testes
- [ ] Testes adicionados/atualizados para mudanças
- [ ] Vitest para unit tests, Playwright para E2E
- [ ] Mocks apropriados (não mockar database em integration tests)

### 6. Performance
- [ ] Queries N+1 evitadas
- [ ] Bundle size não aumentou significativamente (UI)
- [ ] Sem operações síncronas bloqueantes no server

## Formato de Feedback

```markdown
## Resumo
<visão geral da revisão>

## Aprovação
🟢 Aprovado | 🟡 Aprovado com sugestões | 🔴 Mudanças necessárias

## Comentários
### <arquivo:linha>
<comentário com sugestão de melhoria>
```

## Referências

- Padrões: `.context/docs/architecture.md`
- Segurança: `.context/docs/security.md`
- Testes: `.context/docs/testing-strategy.md`
