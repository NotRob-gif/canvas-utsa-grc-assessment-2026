# 2026 Higher-Ed GRC Case Study: Instructure Canvas Breach and UTSA Perimeter Containment

[Full assessment](./report/full-assessment.md) · [Risk register](./exhibits/risk-register.md) · [Evidence log](./appendix/evidence-classification.md) · [Executive brief](./exports/canvas-utsa-grc-executive-brief-2026.pdf)

Frameworks: NIST CSF 2.0, MITRE ATT&CK, FERPA, TX-RAMP, 1 TAC Ch. 202, Texas HB 150 (Texas Cyber Command), Texas Bus. & Com. Code Ch. 521, UTS 165, HECVAT

Two incidents disrupted the academic calendar at UT San Antonio in 2026. This independent case study compares how a university can manage a breach at a vendor and the operational costs of containing an incident on its own network.

## Scope and Separation of Events

The [Canvas breach](https://www.instructure.com/incident_update) disrupted [spring finals](https://news.utsa.edu/2026/05/canvas-global-service-disruption-update/). In August, [UTSA reported attempted unauthorized activity at its network edge](https://news.utsa.edu/2026/08/university-leaders-provide-important-update-on-university-technology-solutions/) and took services offline as a precaution. The university reported no evidence of data access or exfiltration. Public disclosures do not establish a link between these events.

The [risk register](./exhibits/risk-register.md#residual-risk-assumptions) assigns proposed owners and review criteria to ten scenarios. Three have critical inherent scores. All residual scores are conditional estimates that require testing.

## Quick Comparison

| Area | Instructure Canvas Breach (May 2026) | UTSA Network-Edge Event (August 2026) |
| :--- | :--- | :--- |
| Type | Third-party SaaS supply-chain breach | First-party network containment and outage |
| Entry Vector | Two XSS flaws (Free-for-Teacher support tickets and Canvas discussions) plus support and OAuth token abuse | Attempted unauthorized activity at the campus network edge (vector and dwell time not disclosed) |
| Confidentiality | High. Names, school emails, student IDs, enrollments, and Canvas inbox messages exposed. Passwords and financial data were not affected. | None confirmed. UTSA reported controls stopped the activity before core systems with no confirmed data access or theft. |
| Integrity | Moderate. Ransom notes injected into custom CSS login pages at 300-330 schools; separate Canvas Data 2 outage May 1-3. | No confirmed attacker tampering. UTSA reported [lost facilities requests](https://www.utsa.edu/rpm/latest-news/2026/08/story/resubmission-needed-for-recent-facilities-work-requests.html) and automatic waitlist reinstatement. |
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
  August 15 - 17 : UTSA detects attempted unauthorized activity at the network edge over the weekend and takes services offline
  August 18 - 25 : UTSA announces automatic waitlist reinstatement and schedules passphrase resets. Facilities reports lost requests. Classes start August 24.
  September 29 : Instructure finishes message-by-message forensic review
  November 23 - December 21 : Instructure files motions to dismiss in consolidated Utah litigation (Nov 23); U.S. unseals indictment against two alleged ShinyHunters members (Dec 21)
```

## Files in This Repo

| Path | Contents | Status |
| :--- | :--- | :--- |
| [report/full-assessment.md](./report/full-assessment.md) | Complete Case Study (Sections 1-8): Overview, Timeline, CIA Impact, Threat Attribution and MITRE ATT&CK, NIST CSF 2.0, Regulatory/Legal Analysis, Risk Register, and Methodology / References | Published |
| [exhibits/nist-csf-2.0-mapping.md](./exhibits/nist-csf-2.0-mapping.md) | NIST CSF 2.0 subcategory matrix comparing vendor failures and UTSA containment | Published |
| [exhibits/compliance-matrix.md](./exhibits/compliance-matrix.md) | Regulatory, legal, and contract matrix (HB 150, 1 TAC 202, TX-RAMP, Ch. 521, UTS 165, FERPA, FSA, litigation, insurance) | Published |
| [exhibits/risk-register.md](./exhibits/risk-register.md) and [.csv](./exhibits/risk-register.csv) | Ten risk scenarios, scoring assumptions, verification steps and a phased remediation plan | Published |
| [appendix/evidence-classification.md](./appendix/evidence-classification.md) | Evidence classification log separating primary records, corroborated secondary intel, and excluded/unverified claims | Published |
| [LICENSE](./LICENSE) | MIT License | Published |
| [exports/canvas-utsa-grc-executive-brief-2026.pdf](./exports/canvas-utsa-grc-executive-brief-2026.pdf) | Downloadable executive brief PDF for offline review and portfolio sharing | Published |

## AI Disclosure

The author conducted the original research and developed the initial risk ratings. Google Gemini assisted with formatting, tables and diagrams. OpenAI Codex assisted with source checks, corrections to the compliance and NIST mappings, and documentation of the assumptions behind the original scores.

## Disclaimer

This independent portfolio project draws on public disclosures, court filings and published research. It does not represent UTSA, the UT System or Instructure.
