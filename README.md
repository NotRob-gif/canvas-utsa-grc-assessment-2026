# 2026 Higher-Ed GRC Case Study: Instructure Canvas Breach and UTSA Perimeter Containment

Author: Jacob Borton
Frameworks: NIST CSF 2.0, MITRE ATT&CK, FERPA, TX-RAMP, 1 TAC Ch. 202, Texas HB 150 (Texas Cyber Command), Texas Bus. & Com. Code Ch. 521, UTS 165, HECVAT

This project is an independent GRC case study comparing two cybersecurity incidents that hit higher education in 2026: the ShinyHunters breach of Instructure Canvas (April to September 2026) and the campus network shutdown at the University of Texas at San Antonio (August 2026).

## Scope and Separation of Events

Both incidents disrupted UTSA's academic calendar within four months of each other, which made it easy for people to lump them together. Public disclosures show they were separate events. The Canvas breach started inside Instructure's cloud environment in late April 2026 through bugs in its Free-for-Teacher tier, and UTSA was hit in May along with thousands of other schools. UTSA's August shutdown was a separate network-edge containment event with no confirmed data theft.

UTSA only stated publicly that it detected attempted unauthorized activity over the weekend of August 15-16, 2026. The university has not published a post-mortem, entry vector, or dwell time. Everything in this repo comes from public disclosures, official university notices, court filings, and published threat intelligence.

## Quick Comparison

| Area | Instructure Canvas Breach (May 2026) | UTSA Network-Edge Event (August 2026) |
| :--- | :--- | :--- |
| Type | Third-party SaaS supply-chain breach | First-party network containment and outage |
| Entry Vector | Two XSS flaws (Free-for-Teacher support tickets and Canvas discussions) plus support and OAuth token abuse | Attempted unauthorized activity at the campus network edge (vector and dwell time not disclosed) |
| Confidentiality | High. Names, school emails, student IDs, enrollments, and Canvas inbox messages exposed. Passwords and financial data were not affected. | None confirmed. UTSA reported controls stopped the activity before core systems with no confirmed data access or theft. |
| Integrity | Moderate. Ransom notes injected into custom CSS login pages at 300-330 schools; separate Canvas Data 2 outage May 1-3. | Low for attacker tampering. Rollback caused permanent loss of Facilities Work Request tickets (Aug 14-19) and reset Aug 14-15 waitlists. |
| Availability | High. Global Canvas shutdown during spring finals; UTSA moved Friday finals to the following Thursday. | High. Fall classes delayed 3 instructional days (5 calendar days) for ~42,000 students. SSO, Outlook, phones, library, registration, and payments offline. |

## 2026 Timeline

```mermaid
timeline
  title Canvas Breach and UTSA Perimeter Containment (2026)
  April 25 - 30 : ShinyHunters exploits Free-for-Teacher support-ticket XSS to hijack support token; detected Apr 29; Apr 30 access disrupts API-key tools
  May 1 - 3 : Instructure discloses breach and brings in CrowdStrike; Canvas Data 2 offline May 1 to May 3
  May 7 : Second XSS in Canvas discussions plus OAuth token minting; 300-330 login portals defaced via CSS; global outage delays UTSA spring finals
  May 11 - 12 : Instructure announces extortion deal; House Homeland Security, Senate HELP, and Dept. of Education (FSA) open inquiries
  June 11 : GTIG and Mandiant disclose ShinyHunters Oracle PeopleSoft campaign (68% of 100+ victims in higher ed)
  July 8 - 22 : Security-contact portal cutoffs; Vallera educator suit filed July 12; July 14 delivery pause over ShareFile threat; phased exposure rosters start late July
  August 14 - 17 : UTSA detects edge activity Aug 15-16 (later rollback affects Aug 14-15 waitlists and Aug 14-19 Facilities tickets); campus phones offline Aug 17
  August 18 - 25 : SSO, Outlook, library, registration, and payment portals offline Aug 18; 3-day last-name passphrase reset waves; tuition shifted to Aug 24; Fall classes start Aug 24; extended Tech Cafe support through Aug 25
  September 29 : Instructure finishes message-by-message forensic review
  November 23 - December 21 : Instructure files motions to dismiss in consolidated Utah litigation (Nov 23); U.S. unseals indictment against two alleged ShinyHunters members (Dec 21)
```

## Files in This Repo

| Path | Contents | Status |
| :--- | :--- | :--- |
| [report/full-assessment.md](./report/full-assessment.md) | Complete Case Study (Sections 1-8): Overview, Timeline, CIA Impact, Threat Attribution and MITRE ATT&CK, NIST CSF 2.0, Regulatory/Legal Analysis, Risk Register, and Methodology / References | Published |
| [exhibits/nist-csf-2.0-mapping.md](./exhibits/nist-csf-2.0-mapping.md) | NIST CSF 2.0 subcategory matrix comparing vendor failures and UTSA containment | Published |
| [exhibits/compliance-matrix.md](./exhibits/compliance-matrix.md) | Regulatory, legal, and contract matrix (HB 150, 1 TAC 202, TX-RAMP, Ch. 521, UTS 165, FERPA, FSA, litigation, insurance) | Published |
| [exhibits/risk-register.md](./exhibits/risk-register.md) and [.csv](./exhibits/risk-register.csv) | Scored 5x5 risk register, phased remediation roadmap, and machine-readable CSV | Published |
| [appendix/evidence-classification.md](./appendix/evidence-classification.md) | Evidence classification log separating primary records, corroborated secondary intel, and excluded/unverified claims | Published |
| [LICENSE](./LICENSE) | MIT License | Published |
| [exports/canvas-utsa-grc-executive-brief-2026.pdf](./exports/canvas-utsa-grc-executive-brief-2026.pdf) | Downloadable executive brief PDF for offline review and portfolio sharing | Published |

## AI Disclosure

All research, source verification, framework mapping, and risk evaluations in this project were conducted and written by the author. Google Gemini was used as a formatting and production assistant to structure the findings into GitHub-flavored Markdown, organize tables, and generate the visual charts and timeline diagrams. All analytical conclusions, evidence classifications, and technical claims remain the author's own work.

## Disclaimer

Written by Jacob Borton, cybersecurity student at UTSA. This is an independent portfolio project built from public records, court filings, and published security research. It does not represent UTSA, the UT System, or Instructure.
