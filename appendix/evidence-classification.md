# Appendix: Evidence Classification and Source Audit Log

Case Study: 2026 Instructure Canvas Breach and UTSA Perimeter Containment
Author: Jacob Borton
Last Updated: December 2026

This log documents how every source used in the case study was classified and where evidentiary limits were enforced. Separating primary records from secondary threat intel and unverified claims keeps the risk ratings and legal analysis grounded in verifiable facts.

## Classification Rules

- Tier 1 (Primary): Official disclosures from Instructure or UTSA, statutes, regulatory policies, federal agency alerts, and court filings.
- Tier 2 (Corroborated Secondary): Published threat research from named security teams, law-firm and sector advisories, and local/trade reporting citing named officials or documented artifacts.
- Tier 3 (Unverified / Excluded): Attacker leak-site volume claims, speculative attribution without IOCs, and uncorroborated informal accounts. Never treated as confirmed fact.

## Source Audit Table

| Source / Record | Tier | Date (2026) | Used In | Verification Notes |
| :--- | :--- | :--- | :--- | :--- |
| Instructure security updates and CrowdStrike forensic summaries | Tier 1 | Apr-Sept | Sections 1-6 | Primary basis for Free-for-Teacher XSS waves, OAuth token minting, exposed data types, portal cutoffs (July 8/22), ShareFile pause (July 14), and Sept 29 review completion. |
| UTSA IT incident updates and Fall 2026 calendar notices | Tier 1 | Aug 17-25 | Sections 1-5, 7 | Primary basis for Aug 15-16 detection, phone/SSO/Outlook/library/payment outages, 3-instructional-day (5-calendar-day) delay, tuition shifts, and 3-day last-name passphrase waves. |
| UTSA Facilities Management portal notice | Tier 1 | Aug | Sections 1-3, 5, 7 | Primary confirmation that Facilities Work Request Portal tickets from Aug 14 through noon Aug 19 were permanently lost; treated strictly as an RPO rollback finding. |
| Texas HB 150, 1 TAC Ch. 202, Tex. Gov. Code 2054.603, TX-RAMP, Tex. Bus. & Com. Code Ch. 521, TX AG Breach Portal | Tier 1 | 2025-2026 | Sections 1, 5-7 | Primary statutory basis for Texas Cyber Command (operational Mar 2026), 48-hour reporting, cloud authorization, 60-day SPI notice, and verification of no UTSA AG breach filing through Oct 12. |
| UT System Policy UTS 165 | Tier 1 | Active 2026 | Sections 5-7 | Primary governance standard for UT System ISO authority, vendor vetting, escalation, and continuity testing. |
| FERPA (20 U.S.C. 1232g), ED/FSA May 12 Alert, House Homeland Security & Senate HELP inquiries | Tier 1 | May 11-12 | Sections 2, 6 | Primary federal basis for education-record rules, the FERPA notification gap, and federal scrutiny of Instructure's May 11 extortion agreement. |
| In re Instructure Data Breach Litigation (D. Utah, 2:26-cv-00374) & Vallera v. Instructure | Tier 1 | July 12 & Nov 23 | Sections 2, 5-7 | Primary court dockets for consolidated three-track breach litigation (Nov 23 motions to dismiss) and educator litigation over the abrupt Free-for-Teacher shutdown. |
| NIST CSF 2.0 and MITRE ATT&CK Enterprise Matrix | Tier 1 | Standard | Sections 4-5, 7 | Reference frameworks for control-gap mapping and adversary technique IDs. |
| Mandiant / GTIG: Vishing for Access (Jan 30) & Oracle PeopleSoft campaign (June 11) | Tier 2 | Jan 30 & June 11 | Sections 2, 4-5, 7 | Corroborated threat intel on UNC6661/UNC6671/UNC6240, help-desk vishing, ToogleBox Email Recall, and PeopleSoft IOCs (PSEMHUB.war, psappsrv.cfg, meshctrl.js, fanout script). |
| Protos Labs: Canvas x ShinyHunters Full Intelligence Report | Tier 2 | May | Sections 2-5 | Corroborated intel on Apr 30 API-key disruptions, Tox negotiation channel, Infinite Campus and McGraw Hill breaches, and Canvas Branding baseline checks. |
| ZeroFox education-sector assessment & Huntress higher-ed threat report | Tier 2 | May & Aug | Section 4 | Corroborated context on Spring 2026 targeting (including HMH) and year-round credential/perimeter volume against universities. |
| UC Berkeley Law (BCLT) panel (Bryan Vorndran, Miriam Wugmeister) | Tier 2 | 2026 | Sections 3-5 | Expert legal/cyber analysis of Canvas inbox message sensitivity, the 2024 PowerSchool parallel, and reported post-payout pressure on individual schools. |
| EDUCAUSE brief (May 11) & Reed Smith legal advisory (May 14) | Tier 2 | May 11 & 14 | Section 6 | Sector compliance guidance confirming independent school FERPA and state-law duties during vendor-led breach investigations. |
| Inside Higher Ed, The Record, KSAT 12, News4 San Antonio, SafeMode IT, Cybernews, SANS NewsBites | Tier 2 | May-Dec | Sections 2-6 | Corroborated reporting on Instructure's May 11 deal, NYC Public Schools 24-month monitoring, Judson ISD misattribution, UTSA outage timeline/double resets/BYOD context, Texas Cyber Command's Aug 19 statement, lack of UTSA after-action report, and the Dec 21 DOJ ShinyHunters indictment. |
| Dipan Mann (Cloudskope) UPenn precursor analysis | Tier 2 (Unconfirmed) | 2026 | Section 4 | Third-party hypothesis linking the Sept 2025 UPenn breach to earlier ShinyHunters Canvas testing; flagged explicitly as unconfirmed by Instructure. |
| ShinyHunters leak-site totals (3.65 TB, 275M records, 8,809 schools; 231M emails to TechCrunch) | Tier 3 (Unverified) | May | Section 3 | Attacker claims not verified by Instructure or CrowdStrike; included strictly as a metric-hygiene warning against conflating enrollment rows with unique people. |
| Uncorroborated informal claims regarding earlier UTSA intrusion timing or direct attribution | Tier 3 (Excluded) | Aug-Dec | Excluded | Omitted from the report due to lack of public telemetry, official filings, or independent corroboration. |

## Open Gaps Requiring Primary Telemetry to Close

1. UTSA August initial access vector and dwell time: Until UTSA or Texas Cyber Command releases a public after-action report, any claim about how the August 15-16 activity began or who initiated it remains speculative.
2. Final unique individual count for Canvas: Instructure completed its message-by-message review on September 29, 2026, and delivered school-specific files privately, leaving no single audited public count of unique affected individuals across all institutions.
3. Resolution of consolidated Utah litigation: Motions to dismiss were filed on November 23, 2026, so judicial rulings on standing, duty of care, and vendor liability remained pending at year-end.
