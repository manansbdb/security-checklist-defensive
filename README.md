<p align="center">
  <img src="docs/banner.svg" alt="Security Checklist banner" width="100%" />
</p>

<h1 align="center">security-checklist-defensive</h1>

<p align="center">
  <strong>EN</strong> OWASP-inspired defensive checklist — no offensive guidance<br/>
  <strong>PT</strong> Checklist defensiva inspirada em OWASP — sem orientação ofensiva
</p>

<p align="center">
  <a href="https://github.com/manansbdb/security-checklist-defensive/blob/main/LICENSE"><img src="https://img.shields.io/badge/license-MIT-22c55e?style=for-the-badge" alt="MIT" /></a>
  <img src="https://img.shields.io/badge/lang-EN%20%7C%20PT-3b82f6?style=for-the-badge" alt="EN PT" />
  <img src="https://img.shields.io/badge/Security-22c55e?style=for-the-badge" alt="Security" />
  <a href="#support--apoio"><img src="https://img.shields.io/badge/donate-BTC-f59e0b?style=for-the-badge" alt="Donate BTC" /></a>
</p>

---

## What it does / Para que serve

| English | Português |
|---------|-----------|
| OWASP-inspired defensive checklist — no offensive guidance. | Checklist defensiva inspirada em OWASP — sem orientação ofensiva. |
| Free templates/checklists you copy into your own docs — no paid services. | Templates/checklists gratuitos para copiares — sem serviços pagos. |

```mermaid
flowchart LR
  A["🛡️ Design"] --> B["🔐 Build"]
  B --> C["🚢 Operate"]
  C --> D["✅ Safer defaults"]
  style A fill:#16a34a,stroke:#166534,color:#fff
  style B fill:#0ea5e9,stroke:#0369a1,color:#fff
  style C fill:#3b82f6,stroke:#1d4ed8,color:#fff
  style D fill:#22c55e,stroke:#15803d,color:#fff
```

---

## Install / Instalação

### 1) Clone / Clona

```bash
git clone https://github.com/manansbdb/security-checklist-defensive.git
cd security-checklist-defensive
```

### 2) Use the checklist / Usa o checklist

```bash
open CHECKLIST.md   # or: code CHECKLIST.md
open examples/secure-headers.md
```

**Scope / Âmbito:** defensive only — no attack tools, exploits, or offensive playbooks.


### Requirements / Requisitos

- `git`
- A markdown viewer / editor

---

## Quick start / Início rápido

```bash
git clone https://github.com/manansbdb/security-checklist-defensive.git
cd security-checklist-defensive
# start with CHECKLIST.md
```

---

## Contents / Conteúdos

| Path | Purpose / Função |
|------|------------------|
| `CHECKLIST.md` | Full defensive checklist / Checklist defensiva completa |
| `examples/secure-headers.md` | Suggested security headers / Headers sugeridos |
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
