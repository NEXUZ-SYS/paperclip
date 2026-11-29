---
type: skill
name: Documentation
description: Generate and update technical documentation
skillSlug: documentation
phases: [P, C]
generated: 2026-03-18
status: filled
scaffoldVersion: "2.0.0"
---

# Documentation - Paperclip

Gerar e atualizar documentação técnica do projeto Paperclip.

## Tipos de Documentação

### 1. API Documentation
- Documentar endpoints REST em `apps/server/src/routes/`
- Incluir: método, path, parâmetros, body, response, auth requirements
- Formato: JSDoc nos handlers ou arquivo dedicado

### 2. Database Schema
- Schema Drizzle em `packages/db/src/schema/`
- Documentar relações, índices e constraints
- Migrations em `packages/db/migrations/`

### 3. Plugin SDK
- API pública em `packages/plugin-sdk/`
- Capabilities e permissões disponíveis
- Exemplos de uso para desenvolvedores de plugins

### 4. Architecture Decision Records (ADRs)
- Decisões arquiteturais significativas
- Formato: contexto, decisão, consequências

### 5. Configuração
- Variáveis de ambiente (`.env.example`)
- Docker Compose setup
- Deployment modes (local_trusted, authenticated)

## Instruções

1. Identificar o que precisa ser documentado
2. Verificar documentação existente para evitar duplicação
3. Escrever documentação próxima ao código quando possível
4. Usar exemplos concretos do projeto
5. Manter conciso — documentar o "porquê", não o óbvio

## Formato

```markdown
## <Título>

<Descrição breve>

### Uso
<Como usar com exemplo>

### Configuração
<Opções e variáveis>

### Referências
<Links para código e docs relacionados>
```

## Localização

| Tipo | Onde |
|------|------|
| API | Junto às routes ou `docs/api/` |
| Schema | Junto ao schema Drizzle |
| Setup | `README.md` raiz |
| Arquitetura | `.context/docs/` |
| Plugin dev | `packages/plugin-sdk/README.md` |
