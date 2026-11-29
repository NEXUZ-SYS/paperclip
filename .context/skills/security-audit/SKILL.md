---
type: skill
name: Security Audit
description: Security review checklist for code and infrastructure
skillSlug: security-audit
phases: [R, V]
generated: 2026-03-18
status: filled
scaffoldVersion: "2.0.0"
---

# Security Audit - Paperclip

Checklist de revisão de segurança para código e infraestrutura do projeto Paperclip.

## Áreas de Auditoria

### 1. Autenticação (BetterAuth)
- [ ] Sessions configuradas com expiração adequada
- [ ] Cookies com flags: HttpOnly, Secure, SameSite
- [ ] CSRF protection ativo
- [ ] Password hashing com algoritmo forte (bcrypt/argon2)
- [ ] Rate limiting em login/signup
- [ ] Logout invalida session no servidor

### 2. Autorização
- [ ] Rotas protegidas verificam autenticação
- [ ] Verificação de ownership (usuário só acessa seus recursos)
- [ ] Role-based access control quando aplicável
- [ ] Sem IDOR (Insecure Direct Object Reference)

### 3. Input Validation
- [ ] Todos os inputs validados com Zod na API boundary
- [ ] Sem SQL injection (Drizzle ORM parameteriza queries)
- [ ] Sem XSS (React escapa por padrão, verificar dangerouslySetInnerHTML)
- [ ] File uploads validados (tipo, tamanho, conteúdo)
- [ ] Path traversal prevenido em operações de arquivo

### 4. Plugin Sandboxing
- [ ] Plugin runtime isola execução
- [ ] Capabilities são verificadas antes de cada operação
- [ ] Plugins não acessam filesystem arbitrariamente
- [ ] Network access controlado por capability
- [ ] Sem eval() ou code injection via plugins

### 5. Secrets e Configuração
- [ ] Sem secrets hardcoded no código
- [ ] `.env` no `.gitignore`
- [ ] `BETTER_AUTH_SECRET` configurado em produção
- [ ] Database credentials não expostas
- [ ] API keys rotacionáveis

### 6. Infraestrutura
- [ ] Docker: imagem base atualizada, non-root user
- [ ] PostgreSQL: credenciais não-default em produção
- [ ] HTTPS em produção
- [ ] Headers de segurança (HSTS, CSP, X-Frame-Options)
- [ ] Dependências sem vulnerabilidades conhecidas (`pnpm audit`)

### 7. Data Protection
- [ ] Dados sensíveis não logados
- [ ] PII tratada conforme necessário
- [ ] Database backups encriptados
- [ ] Soft delete quando apropriado (audit trail)

## Comandos de Verificação

```bash
# Verificar dependências com vulnerabilidades
pnpm audit

# Buscar secrets hardcoded
grep -rn "password\|secret\|api_key\|token" --include="*.ts" --exclude-dir=node_modules

# Verificar .gitignore
cat .gitignore | grep -E "\.env|secret|credential"

# Verificar headers de segurança
curl -I http://localhost:3100
```

## Formato de Report

```markdown
## Security Audit Report

### Severidade: 🔴 Crítica | 🟡 Alta | 🟠 Média | 🔵 Baixa

| # | Severidade | Área | Descrição | Recomendação |
|---|-----------|------|-----------|--------------|
| 1 | 🔴 | Auth | <desc> | <fix> |
```

## Referências

- OWASP Top 10: https://owasp.org/www-project-top-ten/
- `.context/docs/security.md` para detalhes do projeto
