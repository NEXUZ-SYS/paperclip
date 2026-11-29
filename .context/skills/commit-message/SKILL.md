---
type: skill
name: Commit Message
description: Generate commit messages following conventional commits with scope detection
skillSlug: commit-message
phases: [E, C]
generated: 2026-03-18
status: filled
scaffoldVersion: "2.0.0"
---

# Commit Message - Paperclip

Gerar mensagens de commit seguindo Conventional Commits com detecção automática de escopo baseada nos workspaces do monorepo.

## Formato

```
<type>(<scope>): <descrição curta>

<corpo opcional com contexto>
```

## Tipos

| Tipo | Uso |
|------|-----|
| `feat` | Nova funcionalidade |
| `fix` | Correção de bug |
| `refactor` | Refatoração sem mudança de comportamento |
| `docs` | Documentação |
| `test` | Testes |
| `chore` | Manutenção, dependências, CI |
| `perf` | Melhoria de performance |
| `style` | Formatação (sem mudança de lógica) |

## Detecção de Escopo

Baseado nos workspaces do monorepo pnpm:

| Diretório | Escopo |
|-----------|--------|
| `apps/server/` | `server` |
| `apps/ui/` | `ui` |
| `apps/cli/` | `cli` |
| `packages/db/` | `db` |
| `packages/shared/` | `shared` |
| `packages/plugin-sdk/` | `plugin-sdk` |
| `packages/plugin-runtime/` | `plugin-runtime` |
| `packages/embedded-postgres/` | `embedded-pg` |
| Raiz (`docker-compose.yml`, `scripts/`) | `infra` |
| Múltiplos workspaces | escopo mais relevante ou omitir |

## Instruções

1. Analisar `git diff --staged` para identificar arquivos alterados
2. Mapear arquivos para escopos do monorepo
3. Determinar tipo baseado na natureza da mudança
4. Gerar mensagem focada no "porquê", não no "o quê"
5. Corpo opcional para contexto adicional (breaking changes, motivação)

## Exemplos

```
feat(server): add webhook delivery retry with exponential backoff
fix(db): correct migration ordering for issue_labels table
refactor(ui): extract DataTable into reusable component
chore(infra): upgrade postgres image to 17-alpine
feat(plugin-sdk): expose issue lifecycle hooks
```

## Referências

- Git history: `git log --oneline -20` para ver estilo existente
- Workspace map: `pnpm-workspace.yaml`
