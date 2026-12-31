# 2026 Higher-Ed GRC Case Study: Instructure Canvas Breach and UTSA Perimeter Containment

Author: Jacob Borton
Location: San Antonio, TX
Frameworks: NIST CSF 2.0, FERPA, TX-RAMP, 1 TAC Ch. 202, Texas HB 150 (Texas Cyber Command), UTS 165, HECVAT

This repository is an independent Governance, Risk, and Compliance (GRC) case study examining two separate cybersecurity events that disrupted higher education in 2026: the ShinyHunters breach of Instructure Canvas (April through September 2026) and the campus network containment event at the University of Texas at San Antonio (August 2026).

## Scope and Separation of Incidents

Both events interrupted UTSA's academic calendar within four months of each other, but public disclosures show they were separate incidents. The Canvas breach started inside Instructure's own SaaS environment in late April 2026 through vulnerabilities in its unverified Free-for-Teacher tier. UTSA was affected in May alongside thousands of other schools that use Canvas. UTSA's August shutdown was a separate network-edge containment event with no confirmed data exfiltration.

UTSA publicly reported detecting attempted unauthorized activity over the weekend of August 15-16, 2026, and has not released a public post-mortem or dwell-time telemetry. All dates and findings in this repository rely strictly on published disclosures, official university notices, court filings, and corroborated threat intelligence.

## Side-by-Side Summary

| Area | Instructure Canvas Breach (May 2026) | UTSA Network-Edge Event (August 2026) |
| :--- | :--- | :--- |
| Incident Type | Third-party SaaS supply-chain breach | First-party perimeter containment and outage |
| Entry Vector | Two XSS flaws (Free-for-Teacher support ticket and Canvas discussions) plus support/OAuth token abuse | Attempted unauthorized activity detected at the campus network edge (technical vector and dwell time not publicly released) |
| Confidentiality | High impact. Confirmed exposure of names, school emails, student IDs, enrollments, and Canvas inbox messages. Passwords and financial data were not exposed. | None confirmed. UTSA reported that controls stopped the activity before it reached core systems and found no evidence of data access or theft. |
| Integrity | Moderate impact. Ransom notes injected into custom CSS login themes across 300 to 330 portals. Separate Canvas Data 2 outage from May 1 to May 3. | Low / none confirmed for attacker tampering. Operational rollback caused permanent loss of Facilities Work Request Portal tickets submitted Aug 14-19 and reset of Aug 14-15 course waitlists. |
| Availability | High impact. Global LMS shutdown during spring finals. UTSA moved Friday finals to the following Thursday. | High impact. Fall 2026 classes delayed three instructional days (five calendar days) for roughly 42,000 students. SSO, Outlook, phones, library research, registration, and payment portals taken offline. |

## 2026 Event Timeline

```mermaid
timeline
    title Canvas Breach and UTSA Perimeter Containment (2026)
    April 25 - 30 : ShinyHunters exploits Free-for-Teacher support-ticket XSS to hijack support token; detected Apr 29; Apr 30 access disrupts API-key tools
    May 1 - 3 : Instructure discloses breach and brings in CrowdStrike; Canvas Data 2 offline May 1 to May 3
    May 7 : Second XSS in Canvas discussions plus OAuth token minting; 300-330 login portals defaced via CSS; global outage delays UTSA spring finals
    May 11 - 12 : Instructure announces extortion agreement; House Homeland Security, Senate HELP, and Dept. of Education (FSA) open inquiries
    June 11 : GTIG and Mandiant disclose ShinyHunters Oracle PeopleSoft campaign (68% of 100+ victims in higher ed)
    July 8 - 22 : Security-contact portal cutoffs; July 14 delivery pause over ShareFile threat; phased school exposure files start late July
    August 14 - 17 : UTSA detects edge activity Aug 15-16 (later rollback affects Aug 14-15 waitlists and Aug 14-19 Facilities requests); campus phones offline Aug 17
    August 18 - 25 : SSO, Outlook, library, registration, and payment portals offline Aug 18; 3-day last-name passphrase reset waves; tuition shifted to Aug 24; Fall classes start Aug 24; extended Tech Cafe support through Aug 25
    September 29 : Instructure finishes message-by-message forensic review
    November 23 : Instructure files motions to dismiss in consolidated Utah federal litigation
```

## Repository Structure

| Path | Description | Status |
| :--- | :--- | :--- |
| [report/full-assessment.md](./report/full-assessment.md) | Sections 1 through 3: Executive Summary, Incident Timeline and Attack Chain, CIA Impact Analysis | Published |
| report/full-assessment.md (Sections 4-5) | Threat Attribution, MITRE ATT&CK Mapping, Secondary Risk, and NIST CSF 2.0 Control Analysis | In Progress |
| exhibits/nist-csf-2.0-mapping.md | Standalone NIST CSF 2.0 comparative control matrix | In Progress |
| exhibits/compliance-matrix.md | Regulatory, state law, and litigation analysis (FERPA, TX-RAMP, 1 TAC 202, HB 150, UTS 165) | Planned |
| exhibits/risk-register.md and .csv | Scored risk register and prioritized remediation roadmap | Planned |
| appendix/evidence-classification.md | Source log and executive PDF export | Planned |

## Notes

Written by Jacob Borton, cybersecurity student at the University of Texas at San Antonio (UTSA). This is an independent portfolio project based strictly on public disclosures, court filings, and published threat intelligence. It does not represent UTSA, the UT System, or Instructure.
