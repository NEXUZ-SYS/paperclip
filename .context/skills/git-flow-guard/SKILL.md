---
type: skill
name: Git Flow Guard
description: Enforce git flow branching strategy with branch protection. Checks if on protected branch before edits and prompts to create work branch.
skillSlug: git-flow-guard
phases: [P]
mode: true
priority: high
autoActivate: true
---

# Git Flow Guard

⛔ **REGRA BLOQUEANTE**: Esta verificação DEVE ser executada ANTES de qualquer edição de arquivo.

## Branches Protegidas

| Branch | Status | Ação Necessária |
|--------|--------|-----------------|
| `main` | 🔴 Protegida | Criar branch de trabalho |
| `master` | 🔴 Protegida | Criar branch de trabalho |
| `develop` | 🔴 Protegida | Criar branch de trabalho |
| `feature/*` | 🟢 Trabalho | Pode editar |
| `fix/*` | 🟢 Trabalho | Pode editar |
| `hotfix/*` | 🟢 Trabalho | Pode editar |
| `release/*` | 🟢 Trabalho | Pode editar |

## Quando Usar

Esta skill deve ser **automaticamente ativada** antes de:
- Usar Edit, Write ou qualquer ferramenta que modifique arquivos
- Iniciar qualquer workflow PREVC
- Criar ou executar um plano

## Instruções

### 1. Verificar Branch Atual

```bash
git rev-parse --abbrev-ref HEAD 2>/dev/null || echo "not-a-git-repo"
```

### 2. Se em Branch Protegida

⛔ **BLOQUEIO**: Você **NÃO PODE** fazer nenhuma edição de arquivo. Use `AskUserQuestion`:

```json
{
  "questions": [{
    "question": "Você está em uma branch protegida. Precisamos criar uma branch de trabalho. Qual tipo de alteração?",
    "header": "Branch",
    "multiSelect": false,
    "options": [
      { "label": "Feature (Recomendado)", "description": "Nova funcionalidade. Cria: feature/<nome>" },
      { "label": "Bugfix", "description": "Correção de bug. Cria: fix/<nome>" },
      { "label": "Hotfix", "description": "Correção urgente. Cria: hotfix/<nome>" },
      { "label": "Release", "description": "Nova versão. Cria: release/<versão>" }
    ]
  }]
}
```

### 3. Criar Branch de Trabalho

Após o usuário escolher o tipo e fornecer nome:

```bash
git checkout -b <tipo>/<nome>
```

Exemplos:
```bash
git checkout -b feature/login-page
git checkout -b fix/auth-bug
git checkout -b hotfix/security-patch
git checkout -b release/v1.0.0
```

### 4. Confirmar Sucesso

Informar ao usuário:
- Nome da branch criada
- Que agora pode editar arquivos

## Exceções

Não aplicar esta skill quando:
- Operações de **leitura apenas** (Read, Glob, Grep, pesquisa)
- Usuário **explicitamente** solicitar bypass
- Branch atual já é de trabalho (`feature/*`, `fix/*`, `hotfix/*`, `release/*`)

## Integração com Workflow

Esta skill é executada **antes** da fase P (Planning) do PREVC:

```
[Git Flow Guard] → P → R → E → V → C
```

## Referências

- [Development Workflow](.context/docs/development-workflow.md)
