---
type: skill
name: Feature Breakdown
description: Break down features into implementable tasks
skillSlug: feature-breakdown
phases: [P]
generated: 2026-03-18
status: filled
scaffoldVersion: "2.0.0"
---

# Feature Breakdown - Paperclip

Decompor features em tarefas implementáveis considerando a arquitetura do monorepo Paperclip.

## Processo

### 1. Entender o Requisito
- O que o usuário/stakeholder quer alcançar
- Critérios de aceitação
- Restrições (performance, segurança, compatibilidade)

### 2. Mapear Impacto nos Workspaces

Para cada feature, identificar mudanças necessárias:

| Camada | Workspace | Exemplos |
|--------|-----------|----------|
| Database | `packages/db` | Novo schema, migration, queries |
| Backend | `apps/server` | Routes, services, validação |
| Frontend | `apps/ui` | Components, pages, state |
| Shared | `packages/shared` | Types, utils compartilhados |
| Plugin | `packages/plugin-sdk` | Hooks, capabilities |
| CLI | `apps/cli` | Comandos, flags |
| Infra | Raiz | Docker, scripts, CI |

### 3. Ordenar Tarefas (Bottom-Up)

Sequência típica:
1. **Schema** → migration Drizzle + tipos
2. **Queries** → funções de acesso a dados
3. **Services** → lógica de negócio
4. **Routes** → endpoints API com validação Zod
5. **UI Components** → componentes reutilizáveis
6. **Pages/Views** → integração com React Query
7. **Tests** → unit + integration + E2E
8. **Docs** → API docs, changelog

### 4. Definir Tarefas

Cada tarefa deve ser:
- **Atômica**: pode ser implementada e testada isoladamente
- **Estimável**: escopo claro e limitado
- **Verificável**: tem critério de "done" objetivo

### Formato de Tarefa

```markdown
### [WORKSPACE] Descrição curta
- **Arquivos**: lista de arquivos afetados
- **Depende de**: tarefas predecessoras
- **Done when**: critério de aceitação
```

## Exemplo

Feature: "Adicionar labels a issues"

```markdown
1. [db] Criar schema issue_labels e migration
2. [db] Adicionar queries CRUD para labels
3. [server] Criar rotas /api/issues/:id/labels
4. [shared] Exportar tipos Label e IssueLabel
5. [ui] Componente LabelBadge
6. [ui] Componente LabelPicker com autocomplete
7. [ui] Integrar labels na IssueDetailPage
8. [test] Testes de integração para API de labels
9. [test] E2E: criar, atribuir e filtrar por label
```

## Cuidados

- Features que tocam plugin-sdk são breaking changes em potencial
- Migrations devem ser additive quando possível
- UI: considerar estados de loading, empty e error
- Auth: verificar se novas rotas precisam de permissões
