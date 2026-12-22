---
title: "Electronic Evidence and Forensics Desk"
domain: "practice-desk"
content_type: "practice-desk"
source_url: "https://www.indiacode.nic.in/"
reviewed_on: "2026-12-22"
tags:
  - "indian-law"
  - "practice-desk"
  - "electronic-evidence"
  - "forensics"
  - "bsa"
aliases:
  - "Electronic Evidence Desk"
  - "BSA 63 Checklist"
  - "Digital Forensics Checklist"
---

# Electronic Evidence and Forensics Desk

> [!important] First check: BSA or legacy IEA section 65B?
> **BSA commenced 1 July 2024.** Section 170 BSA preserves the **Indian Evidence Act, 1872 (IEA)** for proceedings pending immediately before commencement. Do **not** assume a BSA Part A/Part B certificate applies to a pre-1 July 2024 pending trial — verify applicability first via [[Commencement and Transitional Law]] and [[Criminal Transition and Schedules/Repeal, Savings and Retrospectivity]].

## 1. Core BSA electronic-evidence architecture

| Provision | Role in electronic evidence | Key practice point |
| --- | --- | --- |
| **[[Section 57 BSA]]** | Primary evidence (including Explanations for electronic/digital records!) | Covers **original electronic/digital record** stored simultaneously/sequentially in multiple files, video recordings stored and transmitted/broadcast, and automated copies/proper-custody storage — check exact Explanations 4–7 before classifying a record as secondary! |
| **[[Section 61 BSA]]** | Legal recognition of electronic/digital records | An electronic/digital record cannot be denied admissibility, enforceability, or effect **merely** because it is in electronic form — subject to the other provisions of BSA (relevance, proof, authenticity) |
| **[[Section 62 BSA]]** | Special provisions bridge | Cross-reference rule: contents of electronic records may be proved in accordance with [[Section 63 BSA]] |
| **[[Section 63 BSA]]** | Admissibility of electronic records *(replacing IEA s. 65B)* | Prescribes statutory conditions for computer outputs (subsections (2)–(3)) and mandatory **certificate requirements** (subsection (4)) submitted **with the record** at each instance of submission for admission, signed by **responsible person AND expert** as set out in the **Schedule** |
| **[[BSA Schedule]]** | Statutory **Part A + Part B Certificate** | **Part A** (Party / person in lawful control) + **Part B** (Expert) — includes **device identifiers, hash value, hash algorithm field, enclosed hash report, date, time in IST, place, and signature** |

## 2. BSA Schedule certificate checklist (Part A and Part B)

- [ ] **Part A — Party / Responsible Person:**
  - Full identity and address of declarant
  - Source/device category and identifiers (e.g., make, model, serial number, IMEI, MAC/IP, account/handle, server path — **never invent unknown identifiers!**)
  - Factual statements on lawful control, regular activity, proper operation of the computer/communication device, and ownership/management/maintenance
  - **Hash value and algorithm** actually computed
  - **Enclosed hash report** + name, signature, date, **time in IST**, and place
- [ ] **Part B — Expert:**
  - Full identity, designation, and address of the expert
  - Source/device category and identifiers matching the record examined
  - **Hash value and algorithm** computed by the expert
  - **Enclosed hash report** + signature, designation, date, **time in IST**, and place
- [ ] **Listed hash algorithm fields in the BSA Schedule:** **`SHA1`, `SHA256`, `MD5`, or another legally acceptable standard**. *(Note: the Schedule does **not** make SHA-256 the exclusive algorithm, though SHA-256 is strongly preferred forensically because MD5/SHA-1 have collision weaknesses — state the exact algorithm actually generated and enclose the raw hash report!)*
- [ ] **Separate admissibility from weight:** A valid certificate does **not** prove *authorship*, *truth of contents*, *lack of prior tampering before hashing*, or *lawful seizure* — preserve all cross-examination points on pre-hash manipulation, clock skew, metadata, and device attribution!

## 3. Search, seizure, and crime-scene forensics under BNSS

| Provision | Mandatory / procedural rule | Practical verification checklist |
| --- | --- | --- |
| **[[Section 105 BNSS]]** | **Audio-video recording of search & seizure** (Chapter VII and [[Section 185 BNSS]]), including seizure-list preparation and witness signatures | Preferable via mobile phone / AV electronic means; **forward recording without delay** to DM, SDM, or JMFC! Demand proof of forwarding date/time and intact original recording + hash |
| **[[Section 185 BNSS]]** | Police officer search without warrant | Verify **written grounds of belief recorded in case diary** prior to search, object specifically described, copy sent to Magistrate within **48 hours** (check exact subsection timeline!), and AV recording under [[Section 105 BNSS]] |
| **[[Section 176 BNSS]](3)** | **Forensic expert crime-scene visit + videography** for offences punishable with **7 years or more** | **CRITICAL:** Tied to a **State-notified commencement date within 5 years** from 1 July 2024! Check [[State and UT Laws/Total Overview]] and State Gazette notifications before arguing mandatory breach on a given FIR date! |

## 4. Chain-of-custody audit checklist (seizure to courtroom)

1. **Seizure / collection:** Written *panchnama*/seizure memo listing make, model, colour, serial/IMEI, SIMs, memory cards, power state (**ON/OFF**), Faraday bag / airplane-mode isolation, lock status, and **AV recording** ([[Section 105 BNSS]]).
2. **Sealing & signatures:** Tamper-evident seals with signatures of IO, independent *panch* witnesses, and accused/occupant (seal impression specimen preserved on separate sheet).
3. **Malkhana / property-room log:** Continuous **date/time/officer-name entries** for every deposit, withdrawal, transit, and re-deposit — flag **any unexplained gap or broken seal**.
4. **Forensic acquisition (FSL / CFSL):** Bit-stream forensic image taken using write-blocker (not live browsing of original phone/hard drive!), hash recorded at **acquisition**, **export**, and **production** stages — compare values character-for-character.
5. **Court production & marking:** Verify **Part A + Part B certificate** accompanies the output, check exhibit vs "mark" objection raised **at the time of tendering** (do not wait until final arguments!), and request mirrored forensic image/copy under BNSS disclosure rules where accused needs independent testing.

## 5. Transitional note — IEA section 65B cases

- Key Supreme Court precedents such as ***Anvar P.V. v. P.K. Basheer*** (`(2014) 10 SCC 473`) and ***Arjun Panditrao Khotkar v. Kailash Kushanrao Gorantyal*** (`(2020) 7 SCC 1`) interpreted **IEA section 65B** (single-signatory certificate, stage of production, oral evidence bar for secondary electronic records).
- **They did NOT interpret BSA section 63(4) or the Schedule's dual Part A/Part B + hash-report mandate.** When arguing a post-1 July 2024 BSA case, use IEA s. 65B precedents only with an explicit textual comparison alongside [[BSA Schedule]].

## Related notes

- [[Courts and Practice Desks/Arrest, Notice and First Production Desk]]
- [[Courts and Practice Desks/Criminal Court Rules and Practice Guides]]
- [[Section 57 BSA]] · [[Section 61 BSA]] · [[Section 62 BSA]] · [[Section 63 BSA]] · [[BSA Schedule]]
- [[Section 105 BNSS]] · [[Section 176 BNSS]] · [[Section 185 BNSS]]
- [[Criminal Transition and Schedules/Repeal, Savings and Retrospectivity]]
