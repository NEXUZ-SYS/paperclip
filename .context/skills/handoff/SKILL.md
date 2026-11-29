---
type: skill
name: handoff
description: Save and recover context between sessions. Detects pause intent and creates handoff.yaml for session continuity.
skillSlug: handoff
phases: [P, E]
mode: true
priority: high
autoActivate: true
---

# Handoff - Salvar e Retomar Contexto

**Skill para salvar e recuperar contexto entre sessões de trabalho.**

## Comandos

| Comando | Descrição |
|---------|-----------|
| `/handoff` | Verificar e mostrar contexto de handoff |
| `/handoff clear` | Limpar handoff (trabalho concluído) |
| `/handoff status` | Status resumido |

## Gatilhos de Detecção

### Gatilhos de Pausa
Quando o usuário disser algo como:
- "parar por hoje", "continuar amanhã", "salvar trabalho", "pause"
- "vou parar", "até amanhã", "save progress"

**Ação**: Perguntar se quer salvar contexto para retomar depois.

### Gatilhos de Retomada
Quando o usuário disser algo como:
- "continuar de onde parei", "o que eu estava fazendo"
- "retomar", "continue", "where did I stop"

**Ação**: Verificar handoff.yaml e apresentar contexto.

## Fluxo de CRIAÇÃO (Salvar Contexto)

Quando detectar intenção de pausa:

1. **Perguntar ao usuário**:
   ```json
   {
     "questions": [{
       "question": "Quer salvar contexto para retomar depois?",
       "header": "Handoff",
       "multiSelect": false,
       "options": [
         { "label": "Sim, salvar contexto (Recomendado)", "description": "Cria handoff.yaml com estado atual" },
         { "label": "Não, apenas parar", "description": "Encerrar sem salvar contexto" }
       ]
     }]
   }
   ```

2. **Se sim, criar `.context/workflow/handoff.yaml`**:
   ```yaml
   # AI Handoff Context
   handoff:
     created_at: "<timestamp>"
     branch: "<branch-atual>"
     working_dir: "<diretório-atual>"
     session_type: "<tipo>"

   context:
     current_task: "<descrição do trabalho atual>"
     progress: "<porcentagem e status>"
     completed_today:
       - "<item completado 1>"
       - "<item completado 2>"
     next_steps:
       - "<próximo passo 1>"
       - "<próximo passo 2>"

   decisions:
     <decisão-chave>: "<valor>"

   files_modified:
     - <arquivo1>
     - <arquivo2>

   notes: |
     <notas adicionais>
   ```

3. **Informar**: "Use `/handoff` para retomar na próxima sessão"

## Fluxo de LEITURA (Retomar Contexto)

Ao iniciar uma nova sessão:

1. **Verificar se existe handoff.yaml**:
   ```bash
   HANDOFF_FILE=".context/workflow/handoff.yaml"
   if [ -f "$HANDOFF_FILE" ]; then
       cat "$HANDOFF_FILE"
   fi
   ```

2. **Se existir, apresentar contexto e perguntar**:
   ```json
   {
     "questions": [{
       "question": "Encontrei contexto de sessão anterior. O que deseja fazer?",
       "header": "Handoff",
       "multiSelect": false,
       "options": [
         { "label": "Continuar trabalho (Recomendado)", "description": "Ver detalhes e continuar de onde parou" },
         { "label": "Ignorar handoff", "description": "Começar do zero sem contexto anterior" },
         { "label": "Limpar handoff", "description": "Remover arquivo (trabalho concluído)" }
       ]
     }]
   }
   ```

3. **Ações baseadas na escolha**:
   - **Continuar**: Mostrar detalhes completos, sugerir próximos passos
   - **Ignorar**: Prosseguir normalmente, manter arquivo
   - **Limpar**: Remover handoff.yaml

## Integração com Workflow PREVC

O handoff trabalha em conjunto com o sistema de workflow:
1. **Handoff** fornece contexto de ONDE parou
2. **Workflow** fornece contexto de QUAL FASE está

Ao retomar, verificar ambos:
```bash
cat .context/workflow/handoff.yaml 2>/dev/null
cat .context/workflow/status.yaml 2>/dev/null
```

## Ativação Automática

Esta skill é ativada automaticamente quando:
1. Nova sessão em um projeto com handoff.yaml existente
2. Usuário expressa intenção de pausa
3. Usuário pede para retomar trabalho anterior

## Referências

- Workflow PREVC: `.context/workflow/status.yaml`
- Plans: `.context/plans/`
