---
title: "Hierarchy of Indian Courts and Tribunals"
domain: "practice-desk"
content_type: "research-guide"
source_url: "https://doj.gov.in/"
reviewed_on: "2026-12-22"
tags:
  - "indian-law"
  - "practice-desk"
  - "courts"
  - "tribunals"
aliases:
  - "Indian Court Hierarchy"
  - "Courts and Tribunals Hierarchy"
---

# Hierarchy of Indian Courts and Tribunals

> [!info] Integrated judicial system
> India operates a **single integrated judiciary** capped by the Supreme Court of India, with 25 High Courts overseeing subordinate courts and tribunals within their territorial jurisdiction under [[Article 227]], alongside specialised statutory tribunals created under [[Article 323A]] and Article 323B or sector-specific enactments. Note that **Executive Magistrates** belong to the executive branch and exercise limited preventive/order-maintenance powers — not ordinary trial jurisdiction (see [[Article 50]] separation principle).

## Constitutional and ordinary court pyramid

```mermaid
flowchart TD
  SC["Supreme Court of India (Art. 124, 136, 141)"]
  HC["25 High Courts (Art. 226, 227)"]
  DJ["District Judge / Principal District Court (Civil) & Sessions Court (Criminal)"]
  SUB_CIV["Senior Civil Judge / Civil Judge (Junior Division) & Small Causes / Family / Commercial Courts"]
  SUB_CRIM["CJM / ACJM / JMFC (or Metropolitan equivalents historically) & Special Judges"]
  EXEC["Executive Magistrates (DM, ADM, SDM — BNSS preventive & nuisance jurisdiction)"]
  TRIB["Specialised Statutory Tribunals (NCLT, SAT, DRT, CAT, NGT, Consumer, AFT, ITAT, GSTAT, RERA)"]

  SC --> HC
  HC --> DJ
  HC --> TRIB
  DJ --> SUB_CIV
  DJ --> SUB_CRIM
  HC -. "Limited review / supervisory check" .-> EXEC
```

### Criminal court structure under BNSS (note on Metropolitan Magistrates)

Under the **BNSS** (commenced 1 July 2024 — see [[Core Criminal Codes/Total Overview]]), Parliament **removed the separate "Metropolitan Area / Metropolitan Magistrate" nomenclature** that existed in the 1973 CrPC. Check local State/High Court transitional notifications for renamed designations while confirming powers:

| Level | Primary role | Sentencing / supervisory note |
| --- | --- | --- |
| **Court of Session** (Sessions Judge / Additional Sessions Judge) | Sessions trials, criminal appeals from Magistrates, revisions, anticipatory & regular bail ([[Section 482 BNSS]], [[Section 483 BNSS]]) | Death sentence requires High Court confirmation |
| **Chief Judicial Magistrate (CJM) / ACJM** | Supervisory head of Magistracy in the district; heavier Magistrate-triable cases | Check BNSS statutory sentencing ceiling (generally up to 7 years) |
| **Judicial Magistrate of the First Class (JMFC)** | Majority of FIR cognizable trials, remand/production ([[Section 187 BNSS]]), bail ([[Section 480 BNSS]]), [[Section 144 BNSS]] (where no Family Court), NI s. 138 | Check BNSS statutory imprisonment/fine ceiling (community service newly recognised) |
| **Judicial Magistrate of the Second Class (JMSC)** | Petty offences within statutory ceiling | Cannot authorise police custody unless specially empowered by the High Court |
| **Executive Magistrates (DM, ADM, SDM, Tahsildar)** | Security for peace/good behaviour, unlawful assembly, public nuisance, immovable property breach-of-peace proceedings, inquest in specified cases | Administrative/preventive jurisdiction; judicial review lies before Sessions/High Court — distinct from regular criminal trials |
| **Special Courts** | Designated under NDPS, PMLA, POCSO, SC/ST (PoA), UAPA/NIA, Prevention of Corruption, Companies Act | Created by special statutes; check bail/appeal overrides in [[Central Special Acts/Special Statutes Bail and Custody Matrix]] |

### Civil court structure (State-variable designations)

- **District Court / Principal District Judge:** Top civil court in a district; appellate court for lower civil decrees; probate/guardianship/land-acquisition/arbitration (where not commercial) jurisdiction depending on State Civil Courts Acts.
- **Commercial Courts & Commercial Divisions:** Established under the **Commercial Courts Act, 2015** for "commercial disputes" above the specified value (check State/HC pecuniary thresholds and Original Side Commercial Divisions in Bombay, Calcutta, Madras, Delhi, and Himachal Pradesh — see [[Courts and Practice Desks/High Courts of India Directory (25 High Courts)]]).
- **Family Courts:** Family Courts Act, 1984 — exclusive district-level jurisdiction over matrimonial, custody, and maintenance matters where notified.
- **Subordinate Civil Judges:** Senior Civil Judge / Civil Judge (Senior Division) and Junior Civil Judge / Munsiff / Civil Judge (Junior Division) — pecuniary jurisdiction varies strictly by State; verify in [[State and UT Laws/Total Overview]].
- **Lok Adalats & Permanent Lok Adalats:** Statutory ADR forums under the Legal Services Authorities Act, 1987 (and mandatory pre-institution mediation under Commercial Courts Act s. 12A).

## Major statutory tribunals matrix

Always verify whether a tribunal order goes first to an **Appellate Tribunal**, to a **High Court Division Bench** (under [[Article 226]] / statutory appeal), or **directly to the Supreme Court** (under statutory appeal or [[Article 136]]):

| Tribunal / Commission | Governing statute | Core subject matter | Primary appellate route |
| --- | --- | --- | --- |
| **NCLT / NCLAT** | Companies Act, 2013; IBC, 2016 | Company law, mergers, oppression, CIRP/liquidation, CCI/NFRA appeals (NCLAT) | NCLT → NCLAT → Supreme Court (question of law) |
| **SAT** (Securities Appellate Tribunal) | SEBI Act, 1992 | Appeals against SEBI, IRDAI, and PFRDA orders | Supreme Court (question of law) |
| **DRT / DRAT** | RDB Act, 1993; SARFAESI Act, 2002 | Bank/FI debt recovery, SARFAESI challenges, individual/guarantor insolvency (IBC Part III) | DRT → DRAT → High Court ([[Article 226]]/[[Article 227]]) |
| **CAT / State Administrative Tribunals (SAT)** | Administrative Tribunals Act, 1985 ([[Article 323A]]) | Recruitment and service disputes of Union/State civil servants | High Court Division Bench (judicial review under Art. 226/227) |
| **NGT** (National Green Tribunal) | NGT Act, 2010 | Environmental protection, forest/air/water/EIA disputes | Supreme Court (statutory appeal) / High Court writ check where jurisdictional |
| **Consumer Commissions** (District / State / NCDRC) | Consumer Protection Act, 2019 | Deficiency in service, defective goods, unfair trade practices (pecuniary tiers notified by rule) | District → State → NCDRC → Supreme Court (for original NCDRC orders) |
| **AFT** (Armed Forces Tribunal) | Armed Forces Tribunal Act, 2007 | Service matters and court-martial appeals of armed forces personnel | Supreme Court (statutory leave/appeal) / High Court writ check in limited categories |
| **ITAT** (Income Tax Appellate Tribunal) | Income-tax Act, 1961 / **2025** | Direct-tax second appeals on facts and law | High Court (substantial question of law) → Supreme Court |
| **GSTAT** (GST Appellate Tribunal) | CGST Act, 2017 (ss. 109–112) | Indirect-tax second appeals (operational with Principal Bench & State Benches; [gstat.gov.in](https://gstat.gov.in/)) | State Bench → High Court (s. 117); Principal Bench (place of supply) → Supreme Court (s. 118) |
| **RERA / REAT** | Real Estate (Regulation and Development) Act, 2016 | Homebuyer/promoter disputes, project registration, refunds/interest | Authority → Appellate Tribunal (REAT) → High Court (second appeal) |

## Related notes

- [[Courts and Practice Desks/High Courts of India Directory (25 High Courts)]]
- [[Courts and Practice Desks/Supreme Court Practice and Filing Basics]]
- [[Courts and Practice Desks/Criminal Court Rules and Practice Guides]]
- [[Courts and Practice Desks/Writ, Quashing and Compounding Remedies Desk]]
- [[Personal, Labour, Tax and Corporate/Companies Act, 2013 and IBC, 2016]]
- [[Personal, Labour, Tax and Corporate/GST Framework (CGST, SGST, IGST)]]
- [[Personal, Labour, Tax and Corporate/Income-tax Act, 2025 (Overview)]]
