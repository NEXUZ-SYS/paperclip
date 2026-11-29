---
type: skill
name: Bug Investigation
description: Systematic bug investigation and root cause analysis
skillSlug: bug-investigation
phases: [E, V]
generated: 2026-03-18
status: filled
scaffoldVersion: "2.0.0"
---

# Bug Investigation - Paperclip

Investigação sistemática de bugs e análise de causa raiz no projeto Paperclip.

## Processo

### 1. Reproduzir
- Confirmar o bug com steps to reproduce
- Identificar workspace afetado (server, ui, db, plugin)
- Verificar se é consistente ou intermitente

### 2. Isolar
- Determinar camada: UI → API → Service → Database
- Verificar logs do server (`apps/server/`)
- Inspecionar network requests (API responses)
- Checar estado do banco (queries Drizzle)

### 3. Investigar

#### Server Issues
```bash
# Verificar logs
pnpm --filter @paperclipai/server dev  # Observar stderr/stdout

# Testar endpoint diretamente
curl -X GET http://localhost:3100/api/<endpoint>

# Verificar database state
pnpm --filter @paperclipai/db exec tsx src/migration-status.ts --json
```

#### UI Issues
```bash
# Dev server com HMR
pnpm --filter @paperclipai/ui dev

# Verificar console do browser
# Inspecionar React DevTools / Network tab
```

#### Database Issues
```bash
# Verificar migrations pendentes
pnpm db:migrate

# Conectar diretamente
psql postgres://paperclip:paperclip@localhost:5432/paperclip
```

#### Plugin Issues
```bash
# Verificar plugin runtime logs
# Checar capabilities e sandboxing
# Testar com plugin-sdk mock
```

### 4. Diagnosticar
- Identificar commit que introduziu o bug (`git bisect`)
- Analisar root cause vs. sintoma
- Verificar se afeta outros componentes

### 5. Corrigir
- Fix mínimo e focado
- Adicionar teste que reproduz o bug (red → green)
- Verificar que fix não introduz regressões

### 6. Validar
```bash
pnpm --filter <workspace> test    # Testes do workspace
pnpm build                        # Build completo
pnpm test                         # Testes globais
```

## Áreas de Atenção

| Área | Problemas Comuns |
|------|-----------------|
| Auth (BetterAuth) | Session expiry, role checks, redirect loops |
| Migrations | Ordem de execução, dados existentes, rollback |
| Plugin Runtime | Sandbox escape, capability check, async errors |
| Embedded PG | Startup race conditions, port conflicts |
| UI State | Stale cache (React Query), race conditions |
| WebSockets | Reconnection, state sync, event ordering |
