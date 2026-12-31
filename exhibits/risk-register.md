# Exhibit C: Scored Risk Register and Remediation Roadmap

Case Study: 2026 Instructure Canvas Breach and UTSA Perimeter Containment
Author: Jacob Borton
Machine-Readable Export: [exhibits/risk-register.csv](./risk-register.csv)

This exhibit consolidates the ten primary institutional risks identified across the 2026 Instructure Canvas SaaS compromise and UTSA's August perimeter containment event, scored using a 5x5 qualitative model (Likelihood x Impact).

## Scoring Scale

| Score | Likelihood Definition | Impact Definition | Rating Band |
| :--- | :--- | :--- | :--- |
| 1 | Rare: unlikely under normal threat activity | Negligible: minor localized inconvenience, no data loss | 1-5: Low |
| 2 | Unlikely: possible over a multi-year window | Minor: isolated service degradation or minor admin rework | 6-11: Moderate |
| 3 | Possible: observed occasionally across higher ed | Moderate: localized operational loss or single-department disruption | 12-19: High |
| 4 | Likely: active sector targeting or repeated vendor failures | Major: multi-day disruption, regulated data exposure, or heavy legal cost | 20-25: Critical |
| 5 | Almost Certain: active ongoing campaigns against exposed targets | Severe: campuswide shutdown, multi-tenant breach, or major regulatory action | |

## Master Risk Register

| Risk ID | Domain | Risk Statement | Incident Track | Framework / Legal Mapping | Inherent Risk | Target Controls | Residual Risk | Control Owner | Target SLA |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| RISK-01 | Third-Party Risk | Multi-tenant SaaS trust-boundary failure and over-privileged vendor support access | Canvas Breach | NIST CSF PR.AA, PR.PS, GV.SC; TX-RAMP | 20 - Critical (4x5) | Contractual tenant-isolation attestations separating free/consumer tiers from enterprise environments; Just-in-Time (JIT) customer approval for vendor support access; annual HECVAT and support-portal pen-test review. | 8 - Moderate (2x4) | CISO / Procurement and Vendor Management | 91-180 Days |
| RISK-02 | Incident Response / TPRM | Slow vendor forensics, opaque early disclosures, and missed portal contact cutoffs | Canvas Breach | NIST CSF RS.CO, GV.SC; 1 TAC Ch. 202; Tex. Bus. & Com. Code Ch. 521 | 16 - High (4x4) | 24-hour preliminary incident notice and initial IOC SLA; 30-day school-specific forensic roster SLA; two named security contacts registered in every Tier-1 vendor portal; Day-1 internal compliance decision log. | 6 - Moderate (2x3) | CISO / Office of Legal Affairs | 0-30 Days (contacts); 91-180 Days (SLAs) |
| RISK-03 | Data Privacy / Governance | Unstructured sensitive personal and health data stored inside LMS messaging | Canvas Breach | NIST CSF ID.AM, PR.DS; FERPA; Tex. Bus. & Com. Code Ch. 521 | 16 - High (4x4) | Campus policy and faculty/student guidance prohibiting health, disability, and statutory SPI details in LMS inbox threads; route accommodations through dedicated disability/HR systems; enforce LMS message retention limits. | 6 - Moderate (2x3) | Privacy Officer / Academic Affairs | 31-90 Days |
| RISK-04 | Data Lifecycle / TPRM | Dormant institutional data retained in vendor systems after pilots or offboarding | Canvas Breach | NIST CSF ID.AM-08, GV.SC; FERPA | 12 - High (4x3) | Mandatory 30-day data-destruction clause for all pilots and terminated SaaS contracts backed by signed Certificates of Destruction; annual vendor offboarding reconciliation. | 4 - Low (2x2) | Procurement / IT Vendor Management | 91-180 Days |
| RISK-05 | Identity and Access | Post-breach phishing, IT help-desk vishing, rogue MFA enrollment, and alert wiping | Canvas Breach / Secondary Risk | NIST CSF PR.AA, DE.CM; MITRE T1566.004, T1556.006, T1564.008 | 25 - Critical (5x5) | Roll out phishing-resistant FIDO2/WebAuthn passkey MFA for myUTSA SSO (prioritizing admins, HR/PeopleSoft, and faculty); require out-of-band identity verification for help-desk MFA resets; alert on IdP MFA enrollments directly in SIEM rather than relying on user emails. | 8 - Moderate (2x4) | IAM Team / SOC | 0-30 Days (SIEM alerts); 91-180 Days (FIDO2) |
| RISK-06 | Application / Perimeter Security | Exploitation of internet-facing higher-ed enterprise applications (Oracle PeopleSoft / Banner) | Sector Threat / UTSA Stack | NIST CSF ID.RA, PR.PS, DE.CM; MITRE T1190, T1505.003, T1219 | 20 - Critical (4x5) | Accelerated critical patch SLAs for PeopleSoft/WebLogic and Banner; WAF rules and administrative interface isolation; recurring IOC hunts for PSEMHUB.war webshells, config reads, and MeshCentral artifacts. | 8 - Moderate (2x4) | Enterprise Applications / SOC | 0-30 Days (hunts); 31-90 Days (hardening) |
| RISK-07 | Network Architecture | Lateral movement across campus networks driven by unmanaged student BYOD devices | UTSA Perimeter Event | NIST CSF ID.AM, PR.IR, PR.AA; UTS 165 | 16 - High (4x4) | Strict NAC and VLAN segmentation isolating unmanaged student BYOD wireless/wired subnets from administrative, ERP, and research enclaves; enforce zero-trust access checks for internal management planes. | 6 - Moderate (2x3) | Network Engineering / Information Security | 91-180 Days |
| RISK-08 | Identity Recovery / Operations | Help-desk bottlenecks and double-reset rework during emergency campuswide passphrase resets | UTSA Perimeter Event | NIST CSF PR.AA, RC.RP; UTS 165 | 16 - High (4x4) | Require annual verification of secondary recovery contact info before semester registration or HR portal milestones; pre-stage and load-test wave-based passphrase reset playbooks to avoid portal backlogs and double resets. | 4 - Low (2x2) | IAM Team / IT Service Desk (Tech Cafe) | 31-90 Days |
| RISK-09 | Business Continuity / DR | Multi-day campus outage, coupled communications loss, and operational RPO ticket loss during containment | Canvas Breach and UTSA Event | NIST CSF RS.MI, RC.RP, RC.CO; UTS 165 | 15 - High (3x5) | Tighten immutable backup RPOs (4 to 24 hours) for operational portals such as Facilities Work Requests and registration waitlists; maintain out-of-band crisis comms independent of campus email and VOIP; drill LMS-independent finals and move-in continuity plans. | 6 - Moderate (2x3) | Infrastructure and DR / Business Continuity | 31-90 Days (RPO & comms); 180+ Days (drills) |
| RISK-10 | Legal / Financial Governance | Uncapped institutional breach costs, legal privilege loss, emergency vendor deprecation, and state terminology clashes | Canvas Breach and UTSA Event | NIST CSF GV.OC, GV.RM; Texas HB 150; 1 TAC Ch. 202; Ch. 521 | 16 - High (4x4) | Carve breach notification, legal review, and 24-month credit monitoring out of SaaS liability caps; require export off-ramps during emergency feature shutdowns; adopt Day-1 outside breach counsel (privilege) and cyber-carrier notice protocol; align incident vs. data-breach wording with Texas Cyber Command. | 6 - Moderate (2x3) | Office of Legal Affairs / Risk Management | 0-30 Days (protocol & comms); 91-180 Days (contracts) |

## Remediation Schedule Summary

| Window | Priority Actions | Risks Addressed |
| :--- | :--- | :--- |
| 0 to 30 Days | Register two named security contacts in all Tier-1 SaaS portals; run Canvas Branding baseline and PeopleSoft IOC hunts; route IdP MFA-enrollment logs directly to SIEM; align incident vs. data-breach wording with Texas Cyber Command; finalize Day-1 outside breach counsel and cyber-carrier notice protocol. | RISK-02, RISK-05, RISK-06, RISK-10 |
| 31 to 90 Days | Mandate annual secondary recovery-contact verification before registration/HR milestones; document and load-test wave-based passphrase resets; tighten operational portal backup RPOs (4 to 24 hours); launch out-of-band crisis comms independent of Outlook/VOIP; publish LMS inbox data-handling rules. | RISK-03, RISK-06, RISK-08, RISK-09 |
| 91 to 180 Days | Deploy FIDO2/WebAuthn passkey MFA on myUTSA SSO (admins, PeopleSoft/HR, faculty first); tighten student BYOD-to-admin NAC/VLAN segmentation; publish standard Tier-1 SaaS addendum (tenant isolation, JIT support, 24-hr notice, 30-day forensic roster SLA, Certificates of Destruction, uncapped breach indemnification, data-export off-ramps). | RISK-01, RISK-02, RISK-04, RISK-05, RISK-07, RISK-10 |
| 180+ Days | Apply updated SaaS addendum across all Tier-1 edtech renewals; run annual LMS-independent finals and identity-outage move-in continuity drills; link major edtech breaches to 12-to-18-month elevated IdP monitoring under UTS 165 annual risk assessments. | RISK-01, RISK-04, RISK-05, RISK-09, RISK-10 |

## Key Risk Indicators (KRIs)

| Risk ID | KRI / Verification Metric |
| :--- | :--- |
| RISK-01 | Percentage of Tier-1 SaaS contracts carrying tenant-isolation and JIT support addenda |
| RISK-02 | Percentage of Tier-1 SaaS portals with two verified named security contacts (target: 100%) |
| RISK-03 | Annual completion of LMS data-handling guidance and message retention policy enforcement |
| RISK-04 | Percentage of closed SaaS pilots and terminated contracts with signed Certificates of Destruction |
| RISK-05 | Percentage of privileged and staff myUTSA accounts enrolled in FIDO2/passkey MFA; mean time to triage IdP MFA-enrollment alerts |
| RISK-06 | Mean time to patch critical vulnerabilities on Tier-1 ERP/SIS platforms (target: under 72 hours) |
| RISK-07 | Percentage of campus BYOD subnets verified as segmented from administrative VLANs in quarterly firewall audits |
| RISK-08 | Percentage of active students, faculty, and staff with verified secondary recovery contacts (target: 95%+) |
| RISK-09 | Verified backup RPO hours for Tier-1/Tier-2 operational portals and annual continuity drill pass rate |
| RISK-10 | Percentage of Tier-1 SaaS renewals with uncapped breach-cost indemnification and export off-ramps |
