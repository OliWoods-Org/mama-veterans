<p align="center">
  <h1 align="center">mama-veterans</h1>
  <h3 align="center"><em>8 AI agents for veteran support — benefits, healthcare, housing, employment.</em></h3>
</p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-AGPL-3.0-blue.svg" alt="License"></a>
  <img src="https://img.shields.io/badge/cost-Free_Forever-green" alt="Free">
  <img src="https://img.shields.io/badge/status-Active-brightgreen" alt="Active">
  <a href="https://mama.oliwoods.ai"><img src="https://img.shields.io/badge/Built_with-MAMA-8b5cf6" alt="Built with MAMA"></a>
  <a href="https://mama.oliwoods.ai/foundation"><img src="https://img.shields.io/badge/OliWoods-Foundation-10b981" alt="OliWoods Foundation"></a>
</p>

---

> *"The average veteran waits 104 days for their first VA mental health appointment. 17 veterans die by suicide every single day."*
> — **VA National Veteran Suicide Prevention Report, 2023** | $21.4 billion in VA benefits goes unclaimed annually because veterans don't know what they qualify for.

---

## Why This Exists

Veterans have earned benefits, healthcare, housing protections, and employment resources. The failure is entirely on the system side — fragmented agencies, complex claims processes, and months-long wait times.

- **$21.4 billion** in VA disability benefits goes unclaimed annually — POGO 2022
- **37,000 veterans** are homeless on any given night — HUD AHAR 2023
- **17 veterans** die by suicide every day; 57% had no recent VA contact — VA NVSP Report 2023
- The average VA disability claim takes **161 days** to process — VA Annual Benefits Report 2023
- **1 in 3 veterans** report difficulty understanding what benefits they qualify for — Pew Research 2023

**We built this because the people who served this country shouldn't have to fight another war to access what they earned.**

---

## System Architecture

```mermaid
flowchart TD
    A([Veteran or Family Member]) --> B{MAMA Intake Agent\nService branch · Era · Discharge status}

    B --> C[Benefits Eligibility Agent\nDisability · GI Bill · Pension · Caregiver]
    B --> D[Claims Navigator\nC&P exam prep · Appeals · Nexus letters]
    B --> E[Healthcare Agent\nVA enrollment · Community Care · MISSION Act]
    B --> F[Housing Agent\nHUD-VASH · SSVF · GPD programs]
    B --> G[Employment Agent\nVOW Act · TAP · Vocational Rehab · Hiring Red Tape]
    B --> H[Crisis & Mental Health\n988 Veterans Line · Peer support · PTSD resources]
    B --> I[Legal Aid Agent\nMST claims · Upgrade to DD-214 · VSO matching]
    B --> J[Family Support Agent\nDependency claims · Survivor benefits · Caregiver stipends]

    C & D & E & F & G & H & I & J --> K[(Supabase\nCase Records)]
    K --> L[SMS / WhatsApp Follow-ups]
    K --> M[Case Manager Dashboard]
    K --> N[Outcome & Impact Analytics]

    style A fill:#1d4ed8,color:#fff
    style B fill:#1e3a8a,color:#fff
    style K fill:#172554,color:#fff
```

---

## Features

| Agent | Mission | Key Resources |
|---|---|---|
| **Benefits Eligibility** | Screens for all 30+ VA benefit programs by service record | VA.gov, eBenefits, PACT Act |
| **Claims Navigator** | Guides through C&P exams, nexus letters, and appeals process | BVA, CAVC, VSO directory |
| **Healthcare Agent** | Enrolls in VA healthcare and finds Community Care options | MISSION Act, VA eligibility tiers |
| **Housing Agent** | Connects to HUD-VASH vouchers, SSVF grants, GPD transitional housing | HUD, VA Homeless Programs |
| **Employment Agent** | Navigates TAP, Vocational Rehab (Ch. 31), and civilian translation | DOL VETS, O*NET military crosswalk |
| **Crisis & Mental Health** | 24/7 peer connection, PTSD screening, 988 warm transfer | 988 Veterans Press 1, Give An Hour |
| **Legal Aid Agent** | DD-214 upgrades, MST claims, VSO matching, discharge appeals | NVLSP, Swords to Plowshares |
| **Family Support** | Dependency claims, DIC survivor benefits, Program of Comprehensive Assistance | VA Caregiver Support Program |

### Platform Capabilities
- **Offline-First** — works in rural areas and VA waiting rooms without reliable connectivity
- **15+ Languages** — critical for immigrant veterans and military families
- **Crisis Escalation** — automatic warm transfer to 988 Veterans Crisis Line for flagged conversations
- **Privacy-First** — no data sold; compliant with VA data handling guidelines

---

## Quick Start

```bash
git clone https://github.com/OliWoods-Org/mama-veterans.git
cd mama-veterans
npm install
npm run dev
```

## Tech Stack

- **Runtime:** Node.js + TypeScript
- **Validation:** Zod schemas
- **Database:** Supabase (PostgreSQL)
- **AI:** Claude API / local LLM (offline mode)
- **Alerts:** Twilio (SMS/WhatsApp), Resend (email)
- **Crisis:** 988 API integration, VA Crisis Line warm transfer

---

## Research & Citations

- U.S. Department of Veterans Affairs. (2023). *National Veteran Suicide Prevention Annual Report*.
- Project On Government Oversight (POGO). (2022). *Unclaimed VA Benefits*.
- HUD. (2023). *Annual Homeless Assessment Report — Veteran Homelessness*.
- U.S. Department of Veterans Affairs. (2023). *Annual Benefits Report, FY2023*.
- Pew Research Center. (2023). *The American Veteran Experience and the Post-9/11 Generation*.

---

## Contributing

We welcome contributions. This is open source because we believe in community-driven solutions.

1. Fork the repo
2. Create a feature branch (`git checkout -b feat/your-feature`)
3. Commit your changes
4. Push and open a PR

## License

AGPL-3.0 — Free to use, modify, and distribute.

---

<p align="center">
  <strong>Built by the <a href="https://oliwoods.ai">OliWoods Foundation</a></strong><br>
  <em>Free forever. Open source. Because service to country shouldn't end at discharge.</em>
</p>
