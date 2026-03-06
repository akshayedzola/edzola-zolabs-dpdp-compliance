# DPDP Compliance Stack — Build Layer
### An EdZola × Pacta Collaboration

> **Policy & Consent Engine** — Auto-generate DPDP Act 2023-compliant documents for development-sector organisations in minutes.

![Version](https://img.shields.io/badge/version-0.1--prototype-blue) ![Status](https://img.shields.io/badge/status-prototype-orange) ![License](https://img.shields.io/badge/license-MIT-green)

---

## What is this?

India's [Digital Personal Data Protection Act, 2023](https://www.meity.gov.in/data-protection-framework) makes every organisation that collects personal data legally accountable — including nonprofits, social enterprises, and development-sector organisations.

The **Build Layer** is Layer 2 of the DPDP Compliance Stack. It auto-generates four legally-structured documents tailored to your organisation's programmes and data practices:

| Document | Description |
|---|---|
| **Privacy Notice** | DPDP-compliant notice for beneficiaries, donors, and volunteers |
| **Consent Form** | Structured consent capture with special category data support |
| **Data Processing Agreement (DPA)** | Agreement with third-party processors (vendors, govt. agencies, NGOs) |
| **Retention Schedule** | Category-wise retention periods and secure disposal procedures |

---

## Features

- **5-step guided wizard** — organisation profile → data categories → data flows → configuration → preview
- **Bilingual output** — English + Hindi (with 6 more language options)
- **Special category data handling** — health, biometric, disability data flagged for explicit consent
- **Compliance progress tracker** — visual dashboard showing 0–100% document completion
- **Zero dependencies** — single HTML file, runs anywhere with Python 3
- **Download as .txt** — copy or download generated documents instantly

---

## Running Locally

```bash
git clone https://github.com/akshayedzola/edzola-dpdp-compliance-stack.git
cd edzola-dpdp-compliance-stack
python3 -m http.server 3456
# Open http://localhost:3456
```

---

## The Four-Layer Stack (Full Product Vision)

| Layer | Component | Status |
|---|---|---|
| 1. Assess | DPDP Readiness Audit | Planned — Q3 2026 |
| **2. Build** | **Policy & Consent Engine** | **✅ Prototype (this repo)** |
| 3. Embed | Compliance-by-Design APIs | Planned |
| 4. Monitor | Compliance Dashboard | Planned |

---

## Built With

- Vanilla JS + Tailwind CSS (CDN)
- No build step required

---

## About

- **EdZola** — Domain expertise across livelihoods, scholarships, skilling, health, and education programmes in India
- **Pacta** — Legal-tech engine for compliance automation

*Version 0.1 — Discovery / Scoping — March 2026*
