<p align="center">
  <img src="docs/banner.svg" alt="Security Checklist (Defensive) banner" width="100%" />
</p>

<h1 align="center">security-checklist-defensive</h1>

<p align="center">
  <strong>EN</strong> OWASP-inspired defensive security checklist (no attack tools)<br/>
  <strong>PT</strong> Checklist de segurança defensiva inspirado em OWASP (sem ferramentas de ataque)
</p>

<p align="center">
  <a href="https://github.com/manansbdb/security-checklist-defensive/blob/main/LICENSE"><img src="https://img.shields.io/badge/license-MIT-22c55e?style=for-the-badge" alt="MIT" /></a>
  <img src="https://img.shields.io/badge/lang-EN%20%7C%20PT-3b82f6?style=for-the-badge" alt="EN PT" />
  <img src="https://img.shields.io/badge/security-dc2626?style=for-the-badge" alt="security" />
  <a href="#support--apoio"><img src="https://img.shields.io/badge/donate-BTC-f59e0b?style=for-the-badge" alt="Donate BTC" /></a>
</p>

---

## What it does / Para que serve

| English | Português |
|---------|-----------|
| A **defensive** security checklist (OWASP-inspired) plus secure-headers notes — no attack tooling. | Um checklist de segurança **defensiva** (inspirado em OWASP) e notas de secure headers — sem tooling de ataque. |
| Use during design reviews and before production launches. | Usa em design reviews e antes de lançar para produção. |

```mermaid
flowchart LR
  A["🛡 Threat review"] --> B["📋 CHECKLIST.md"]
  B --> C["🔐 secure-headers.md"]
  C --> D["✅ Hardened defaults"]
  style A fill:#dc2626,stroke:#991b1b,color:#fff
  style B fill:#f59e0b,stroke:#b45309,color:#fff
  style C fill:#2563eb,stroke:#1d4ed8,color:#fff
  style D fill:#22c55e,stroke:#15803d,color:#fff
```

---

## Install / Instalação

### 1) Clone / Clona

```bash
git clone https://github.com/manansbdb/security-checklist-defensive.git
cd security-checklist-defensive
```

### 2) Apply / Aplica

```bash
mkdir -p /path/to/your-project/docs/security
cp CHECKLIST.md /path/to/your-project/docs/security/
cp examples/secure-headers.md /path/to/your-project/docs/security/
```

### Requirements / Requisitos

- `git`
- No runtime dependencies
- Defensive use only

---

## Quick start / Início rápido

```bash
git clone https://github.com/manansbdb/security-checklist-defensive.git
# review CHECKLIST.md + examples/secure-headers.md before launch
```

---

## Contents / Conteúdos

| Path | Purpose / Função |
|------|------------------|
| `CHECKLIST.md` | Defensive security checklist |
| `examples/secure-headers.md` | HTTP security headers notes |
| `SUPPORT.md` | Donations / Doações |

---

## Project layout / Estrutura

```text
security-checklist-defensive/
├── docs/banner.svg
├── CHECKLIST.md
├── examples/secure-headers.md
├── SUPPORT.md
└── README.md
```

---

## Support / Apoio

Bitcoin donations welcome / Doações em Bitcoin bem-vindas:

```
bc1q0qfnlnxyum9u45stzxe0a7jnhtj4j0usfkqdjw
```

See [SUPPORT.md](./SUPPORT.md).

---

## License / Licença

[MIT](./LICENSE) © 2026 manansbdb
