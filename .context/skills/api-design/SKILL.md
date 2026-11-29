---
type: skill
name: API Design
description: Design RESTful APIs following best practices
skillSlug: api-design
phases: [P, R]
generated: 2026-03-18
status: filled
scaffoldVersion: "2.0.0"
---

# API Design - Paperclip

Design de APIs RESTful seguindo padrões do projeto Paperclip.

## Convenções do Projeto

### URL Patterns
```
GET    /api/<resource>              # Listar
GET    /api/<resource>/:id          # Obter por ID
POST   /api/<resource>              # Criar
PATCH  /api/<resource>/:id          # Atualizar parcial
DELETE /api/<resource>/:id          # Remover
GET    /api/<resource>/:id/<sub>    # Sub-recursos
```

### Naming
- Recursos no plural: `/api/issues`, `/api/projects`
- kebab-case para multi-word: `/api/work-items`
- Sub-recursos para relações: `/api/issues/:id/comments`

### Request/Response

```typescript
// Request validation com Zod
const createIssueSchema = z.object({
  title: z.string().min(1).max(255),
  description: z.string().optional(),
  projectId: z.string().uuid(),
});

// Response formato consistente
{
  "data": { ... },           // Recurso ou array
  "meta": { "total": 42 }   // Paginação (quando aplicável)
}

// Erros
{
  "error": {
    "code": "NOT_FOUND",
    "message": "Issue not found"
  }
}
```

### Autenticação
- BetterAuth session via cookie
- Rotas protegidas usam middleware de auth
- Verificar permissões por projeto/organização

### Paginação
```
GET /api/issues?page=1&limit=20&sort=createdAt&order=desc
```

## Processo de Design

### 1. Definir Recursos
- Identificar entidades do domínio
- Mapear para schema Drizzle existente
- Definir relações (embed vs. link)

### 2. Definir Endpoints
- CRUD básico por recurso
- Ações especiais como sub-rotas: `POST /api/issues/:id/assign`
- Bulk operations quando necessário

### 3. Definir Schemas (Zod)
- Input validation para cada endpoint
- Response types compartilhados via `packages/shared`
- Schemas de paginação e filtro reutilizáveis

### 4. Documentar
```typescript
/**
 * POST /api/issues
 * Creates a new issue in the specified project.
 * Auth: required (project member)
 * Body: { title, description?, projectId }
 * Response: 201 { data: Issue }
 */
```

## Cuidados

- Nunca expor IDs internos do banco sem necessidade
- Validar todos os inputs na boundary da API
- Rate limiting para endpoints públicos
- Versioning: preferir evolução backward-compatible
- Plugin API: endpoints expostos ao SDK precisam estabilidade extra
