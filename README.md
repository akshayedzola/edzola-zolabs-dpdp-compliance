# DPDP Compliance Stack — Edzola × ZoLabs

> **Digital Personal Data Protection Act 2023 (India)** — an open compliance toolkit for NGOs, social enterprises, and development organisations operating with personal data.

Built by **Edzola** in partnership with **ZoLabs**.

![Version](https://img.shields.io/badge/version-0.2--prototype-blue) ![Status](https://img.shields.io/badge/status-prototype-orange) ![License](https://img.shields.io/badge/license-MIT-green)

---

## What this is

Most NGOs are sitting on significant personal data risk — beneficiary health records, caste data, children's information — spread across Google Sheets, WhatsApp groups, paper forms, and informal tools. They have no idea what they hold, where it lives, or what the DPDP Act 2023 requires of them.

This stack helps organisations **discover, classify, and act on** their personal data obligations — starting with a conversational AI interview that feels like a staff discussion, not a compliance audit.

---

## Modules

| Module | Status | Description |
|--------|--------|-------------|
| 🔍 **Data Discovery Engine** | ✅ Live | Stakeholder interview → auto-classification → risk scoring |
| 📄 **Policy & Consent Engine** | 🔨 In progress | Generate Privacy Notice, Consent Forms, DPA register |
| 🤖 **ZoLabs AI Layer** | 🔜 Coming soon | Voice interviews, multilingual support, smart extraction |

---

## Module 1 — Data Discovery Engine

The discovery engine maps an organisation's personal data landscape through structured stakeholder interviews. A 15-minute conversation with each department head produces a classified, risk-scored data inventory — ready for a DPO or legal team to act on.

### How it works

```
Stakeholder Interview (~15 min)
        │
        ▼
  5-Phase Conversation
  Phase 1: Context Setting  →  role, team size
  Phase 2: Systems Discovery  →  tools, shadow IT, third parties
  Phase 3: Data Type Extraction  →  personal types, sensitive types, children's data
  Phase 4: Purpose & Retention  →  why collected, how long kept, who can access
  Phase 5: Risk Indicators  →  past incidents, consent practices
        │
        ▼
  Auto-Classification Engine
  Keyword NLP → P0 / P1 / P2 / P3 per DPDP Act 2023 Schedule
        │
        ▼
  Risk Scoring  (0–100)
  Sensitivity (35pts) + Volume (20pts) + Transfer (20pts)
  + Retention Risk (15pts) + Access Controls (10pts)
        │
        ▼
  Data Inventory
  Filterable, sortable — high-risk records flagged for immediate action
```

---

### Screenshots

#### 1. Dashboard — live compliance overview

![Dashboard](discovery-engine/docs/screenshots/01-dashboard.png)

Stats at a glance: systems discovered, data records, high-risk records (score ≥ 70), sessions completed. Risk distribution and sensitivity breakdown update in real time as interviews are completed. Records involving minors are automatically flagged with **Section 9** obligations.

---

#### 2. Stakeholder Interview — intro

![Interview Intro](discovery-engine/docs/screenshots/02-interview-intro.png)

Each interview takes ~15 minutes. The flow is non-punitive — framed as a knowledge-sharing conversation, not an audit. Covers 5 phases across 13 structured questions. The assistant explains auto-classification and risk scoring upfront so stakeholders understand how their responses are used.

---

#### 3. Interview in progress — Phase 2: Systems Discovery

![Interview Chat](discovery-engine/docs/screenshots/03-interview-chat.png)

The AI assistant guides the stakeholder through a natural conversation. Responses are parsed in real time — extracting system names, data types, retention practices, and risk indicators — without the stakeholder needing to know DPDP terminology. The phase progress bar shows where the conversation is in the 5-phase flow.

---

#### 4. Data Inventory — auto-classified records

![Data Inventory](discovery-engine/docs/screenshots/04-data-inventory.png)

Every data type extracted from interviews is classified and risk-scored. Filter by sensitivity class (P1/P2/P3/P0) or risk level (High/Medium/Low). Sort by any column. Records are colour-coded — red for P1 sensitive data, amber for P2 personal data.

**Classification reference:**

| Class | Label | Examples |
|-------|-------|----------|
| **P1** | Sensitive Personal Data | Health, financial, caste, religion, biometric, children's data |
| **P2** | Personal Data | Name, address, phone, email, location, ID numbers |
| **P3** | Pseudonymous | Data re-identifiable with additional info |
| **P0** | Non-Personal | Aggregated, anonymised, operational data |

---

#### 5. Record detail — expanded view

![Data Inventory Detail](discovery-engine/docs/screenshots/05-data-inventory-detail.png)

Click any record to see full detail: transfer type (internal / third-party / cross-border), access controls (none / partial / robust), source role, discovery date, and full stated purpose. Records involving minors are flagged with **S.9** — Section 9 Children's Data provisions under DPDP.

---

#### 6. Interview Sessions — history and coverage

![Sessions](discovery-engine/docs/screenshots/06-sessions.png)

All completed interviews are tracked with stakeholder role, department, records extracted, systems discovered, and session duration. **Coverage Analysis** shows how many departments have been interviewed — helping compliance leads know where gaps remain.

---

## 🔜 ZoLabs Integration (Planned)

ZoLabs is the AI infrastructure layer that will power the next generation of this toolkit. Planned integrations:

### Voice Interviews
Instead of typing, stakeholders speak naturally. ZoLabs transcribes and extracts structured data — making the tool accessible to field staff and programme teams who aren't comfortable with text interfaces.

```
Field staff speaks  →  ZoLabs Voice API  →  Transcript
                                                 │
                                                 ▼
                                       Edzola NLP extraction
                                                 │
                                                 ▼
                                       Data Inventory auto-update
```

### Multilingual Support
DPDP compliance work happens in Hindi, Tamil, Bengali, Kannada — not just English. ZoLabs will power real-time multilingual interview support so organisations can conduct interviews in the language their staff actually speaks.

### Smart Gap Detection
After initial discovery, ZoLabs will proactively identify coverage gaps — departments not yet interviewed, data types mentioned in passing but not formally captured, and inconsistencies between what different stakeholders describe.

### Automated Evidence Collection
ZoLabs will integrate with Gmail, Google Drive, WhatsApp Business, and Notion to auto-scan for undiscovered personal data — reducing reliance on stakeholder recall alone.

---

## Running locally

```bash
# Clone the repo
git clone https://github.com/akshayedzola/edzola-zolabs-dpdp-compliance.git
cd edzola-zolabs-dpdp-compliance

# Serve locally (Python 3)
python3 -m http.server 3456

# Open the Discovery Engine
open http://localhost:3456/discovery-engine/index.html
```

No build step. No npm install. No dependencies. Single HTML file with React + Tailwind via CDN.

---

## Roadmap

- [x] Stakeholder interview — text-based, 5 phases, 13 questions
- [x] Auto-classification engine — P0 to P3 per DPDP Act Schedule
- [x] Risk scoring — 0 to 100, 5 weighted factors
- [x] Data inventory — filter, sort, expand, export-ready
- [x] Sessions history + coverage analysis dashboard
- [ ] Privacy Notice auto-generator
- [ ] Consent Form builder
- [ ] Data Processing Agreement register
- [ ] Retention Schedule with disposal workflow
- [ ] ZoLabs voice interview integration
- [ ] Multilingual support — Hindi, Tamil, Bengali
- [ ] PDF / Excel export
- [ ] DPO action tracker with deadline alerts

---

## Stack

- React 18 (CDN — no build step)
- Tailwind CSS (CDN)
- Babel Standalone (in-browser JSX)
- LocalStorage for persistence
- Zero backend — runs entirely in the browser

---

## About

- **Edzola** — domain expertise across livelihoods, scholarships, skilling, health, and education programmes in India
- **ZoLabs** — AI infrastructure for voice, language, and intelligent data extraction

---

## Licence

MIT — free to use, adapt, and deploy for compliance work.

---

*Version 0.2 — March 2026*
