# Suggested security headers / Headers de segurança sugeridos

## English

Common defensive response headers (adjust to your app):

| Header | Example value |
|--------|---------------|
| `Strict-Transport-Security` | `max-age=31536000; includeSubDomains` |
| `X-Content-Type-Options` | `nosniff` |
| `Referrer-Policy` | `strict-origin-when-cross-origin` |
| `Content-Security-Policy` | start strict; relax carefully |
| `Permissions-Policy` | disable unused browser features |

## Português

Headers defensivos comuns de resposta (ajusta à tua app):

| Header | Valor de exemplo |
|--------|------------------|
| `Strict-Transport-Security` | `max-age=31536000; includeSubDomains` |
| `X-Content-Type-Options` | `nosniff` |
| `Referrer-Policy` | `strict-origin-when-cross-origin` |
| `Content-Security-Policy` | começa estrito; relaxa com cuidado |
| `Permissions-Policy` | desativa features do browser não usadas |

**EN:** Test CSP in report-only mode before enforcing.

**PT:** Testa CSP em modo report-only antes de aplicar.
