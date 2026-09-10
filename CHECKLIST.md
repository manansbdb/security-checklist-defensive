# Defensive Security Checklist / Checklist de Segurança Defensiva

> Defensive only — no offensive content. / Apenas defensivo — sem conteúdo ofensivo.

## Access & identity / Acesso e identidade

- [ ] **EN:** MFA for admin and production access
- [ ] **PT:** MFA para acesso admin e produção
- [ ] **EN:** Least-privilege roles; no shared root accounts
- [ ] **PT:** Roles de menor privilégio; sem contas root partilhadas
- [ ] **EN:** Secrets in a vault/secret manager — not in git
- [ ] **PT:** Segredos num vault/gestor — não no git

## Application / Aplicação

- [ ] **EN:** Input validation and output encoding on untrusted data
- [ ] **PT:** Validação de input e encoding de output em dados não confiáveis
- [ ] **EN:** Parameterized queries / safe ORM usage (no string-built SQL)
- [ ] **PT:** Queries parametrizadas / ORM seguro (sem SQL montado por string)
- [ ] **EN:** CSRF protections for cookie-based sessions
- [ ] **PT:** Proteções CSRF para sessões baseadas em cookies
- [ ] **EN:** Dependency updates and vulnerability scanning in CI
- [ ] **PT:** Atualizações de dependências e scanning de vulnerabilidades no CI

## Transport & headers / Transporte e headers

- [ ] **EN:** TLS everywhere; HSTS where appropriate
- [ ] **PT:** TLS em todo o lado; HSTS quando apropriado
- [ ] **EN:** Security headers reviewed (see examples/secure-headers.md)
- [ ] **PT:** Headers de segurança revistos (ver examples/secure-headers.md)

## Data / Dados

- [ ] **EN:** Encryption at rest for sensitive stores
- [ ] **PT:** Encriptação em repouso para stores sensíveis
- [ ] **EN:** Backups tested; access logged
- [ ] **PT:** Backups testados; acessos registados
- [ ] **EN:** PII minimization and retention policy
- [ ] **PT:** Minimização de PII e política de retenção

## Operations / Operações

- [ ] **EN:** Audit logs for authz changes and admin actions
- [ ] **PT:** Logs de auditoria para mudanças de authz e ações admin
- [ ] **EN:** Incident response contacts and runbooks ready
- [ ] **PT:** Contactos e runbooks de resposta a incidentes prontos
