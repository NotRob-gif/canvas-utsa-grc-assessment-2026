# 2026 Higher-Ed GRC Case Study: Instructure Canvas Breach and UTSA Perimeter Containment

Author: Jacob Borton
Date: December 2026
Version: 1.5
Scope: Instructure Canvas SaaS Breach (April-September 2026) and UTSA Network-Edge Containment Event (August 2026)
Frameworks: NIST CSF 2.0, MITRE ATT&CK, FERPA, TX-RAMP, 1 TAC Ch. 202, Texas HB 150 (Texas Cyber Command), Texas Bus. & Com. Code Ch. 521, UTS 165, HECVAT

## Contents

1. [Executive Summary](#1-executive-summary)
2. [Timeline and Attack Chain](#2-timeline-and-attack-chain)
3. [CIA Triad Impact and Exposure](#3-cia-triad-impact-and-exposure)
4. [Threat Attribution, MITRE ATT&CK, and Secondary Risk](#4-threat-attribution-mitre-attck-and-secondary-risk)
5. [NIST CSF 2.0 Control Gaps and Shared Responsibility](#5-nist-csf-20-control-gaps-and-shared-responsibility)
6. [Regulatory, Policy, and Contractual Compliance](#6-regulatory-policy-and-contractual-compliance)
7. [Risk Register and Remediation Roadmap](#7-risk-register-and-remediation-roadmap)
8. [Methodology, Source Classification, and References](#8-methodology-source-classification-and-references)

---

## 1. Executive Summary

Higher education took two major hits in 2026, and both interrupted the academic calendar at the University of Texas at San Antonio (UTSA). In late April and May, threat actors under the ShinyHunters brand breached Instructure's Canvas LMS. Canvas runs across more than 8,000 schools and roughly 30 million active users, covering about 41% of North American higher education. The breach knocked Canvas offline globally during spring finals and exposed institutional records and private user messages. Four months later, UTSA detected attempted unauthorized activity at its campus network edge right before the fall term. Leadership shut down core campus IT systems and pushed fall classes back three instructional days (five calendar days) for roughly 42,000 students.

### Scope and Telemetry Limits

The [Canvas compromise](https://www.instructure.com/incident_update) disrupted [UTSA’s spring finals](https://news.utsa.edu/2026/05/canvas-global-service-disruption-update/). In August, [UTSA reported a separate network incident](https://news.utsa.edu/2026/08/university-leaders-provide-important-update-on-university-technology-solutions/) and said it found no evidence of university data access or exfiltration. Public reporting does not establish a causal link between the two events.

The university reported detecting attempted unauthorized activity at the network edge over August 15–16. The public notices reviewed here do not establish an initial access method, an attacker, a dwell time or the recovery mechanism behind missing records.

UTSA is still a strong institutional lens for comparing both events. The school holds three NSA/DHS National Center of Academic Excellence designations (CAE-CD, CAE-CO, and CAE-R), belongs to the DIA IC-CAE network, and helped launch Texas Cyber Command in San Antonio under HB 150 in March 2026. When an institution builds its reputation around cybersecurity, leadership has very little appetite for gambling on a quiet data breach.

### Core Findings

- Standard cloud audits did not catch a bad trust boundary. Instructure held cloud compliance certifications, yet an unverified free signup tier still had a path into privileged multi-tenant support workflows.
- Vendor forensic delays leave schools hanging for months. Instructure took two to five months to finish school-level reviews and signed an extortion deletion deal that researchers warned did not stop direct pressure on individual schools.
- Containment carries operational costs. The outage disrupted registration, payments and communications. UTSA also reported [permanent loss of facilities requests](https://www.utsa.edu/rpm/latest-news/2026/08/story/resubmission-needed-for-recent-facilities-work-requests.html).

---

## 2. Timeline and Attack Chain

Putting both incidents on the same timeline keeps vendor-side failures separate from UTSA's August containment actions.

### Canvas Attack Path

```mermaid
flowchart LR
    A[Free-for-Teacher Signup - No School Vetting] --> B[Apr 25: Support Ticket XSS]
    B --> C[Support Auth Token Stolen]
    C --> D[Multi-Tenant Access - Detected Apr 29]
    D --> E[Containment Claimed May 6]
    E --> F[May 7: Discussion Feature XSS]
    F --> G[OAuth Flow Abused for New Token]
    G --> H[300-330 Portals Defaced and Global Finals Outage]
```

### Phase 1: Instructure Canvas Compromise (April 25 to May 12, 2026)

Instructure and CrowdStrike confirmed that ShinyHunters hit the Canvas application directly, separate from a 2025 Salesforce breach by the same group that exposed some Instructure business records. The Canvas intrusion happened in two waves.

In Wave 1 (April 25 to May 2), the attackers signed up for a Free-for-Teacher account without any school verification and submitted a support ticket with malicious script inside. When an Instructure support agent opened the ticket, an XSS bug ran inside the agent's browser session and stole a privileged support authorization token. That gave the attackers multi-tenant access without needing a single staff password. Instructure spotted the abnormal support activity on April 29, revoked the token, brought in CrowdStrike, and put out its first disclosure on May 1. Protos Labs also tracked a wave of suspicious access on April 30 that broke school tools relying on Canvas API keys.

In Wave 2 (May 6 to May 12), Instructure announced on May 6 that the breach was contained and it had not paid a ransom. Twenty-four hours later, on May 7, ShinyHunters registered another Free-for-Teacher account, hit a second unpatched XSS bug inside the Canvas discussion feature, and abused the OAuth flow to mint a fresh privileged token. Using that token, they injected ransom notes into custom CSS login themes across roughly 300 to 330 school portals, pointing victims to a Tox peer-to-peer chat channel. Instructure pulled Canvas, Canvas Beta, and Canvas Test offline worldwide during spring finals week. Instructure’s CEO apologized for communication gaps on May 8. The company [announced an agreement](https://www.instructure.com/incident_update) on May 11. Inside Higher Ed reported that the deal involved an undisclosed payment in exchange for data return and attacker-supplied "shred logs" claiming deletion.

### Phase 2: Forensic Lag, Oversight, and Litigation (May 11 to December 2026)

Bringing Canvas back online did not end the incident for schools. Federal inquiries opened right away: the House Committee on Homeland Security (May 11), the Senate HELP Committee (May 12), and the U.S. Department of Education's Federal Student Aid (FSA) office (May 12), alongside FBI and CISA notifications.

For months afterward, schools still did not know which specific users or messages were exposed. Instructure required schools to register security contacts in its portal by July 8 or July 22; institutions that missed those deadlines got pushed into later delivery waves. On July 12, educators filed Vallera v. Instructure over the abrupt shutdown of Free-for-Teacher. On July 14, Instructure paused delivery of school breach datasets completely to investigate a separate security threat at its file-transfer vendor, ShareFile. Phased deliveries started back up in late July, and Instructure finally wrapped up its message-by-message review on September 29, five months after initial access. In federal court, consolidated class actions moved ahead in Utah (In re Instructure Data Breach Litigation, Case No. 2:26-cv-00374), where Instructure filed motions to dismiss on November 23. Late in the year, on December 21, The Record reported that the U.S. unsealed an indictment against two alleged ShinyHunters members.

### Phase 3: UTSA Network-Edge Containment Event (August 15 to August 25, 2026)

More than three months after Canvas's finals outage, and while schools were still waiting for Instructure's finished message review, UTSA hit a perimeter incident of its own. Over the weekend of August 15-16, 2026, UTSA detected attempted unauthorized activity at its campus network edge. UTSA took services offline in stages as a precaution. Campus phone systems went offline August 17. On August 18, UTSA pulled my.utsa.edu, Microsoft Outlook, library research systems, course registration, and tuition payment portals offline, and the password-reset portal backed up quickly.

[UTSA moved the start of classes](https://news.utsa.edu/2026/08/university-leaders-provide-important-update-on-university-technology-solutions/) from August 19 to August 24, a delay of three instructional days. The university said it would automatically return students who received August 14–15 waitlist notices to their original positions. Separately, [Facilities Management](https://www.utsa.edu/rpm/latest-news/2026/08/story/resubmission-needed-for-recent-facilities-work-requests.html) asked users to resubmit work requests entered from August 14 through noon on August 19 because those records could not be recovered.

UTSA forced campuswide passphrase resets in three-day scheduled waves grouped by last name. People who reset their passphrases early had to reset a second time once the updated workflow rolled out, keeping extended in-person Tech Cafe help-desk support open through at least August 25. UTSA stated that its controls stopped the activity at the edge with no evidence of data access or theft. The public notices reviewed here do not identify an attacker.

### Master Chronology

| Date (2026) | Track | Event |
| :--- | :--- | :--- |
| April 25 | Canvas | ShinyHunters exploits Free-for-Teacher support-ticket XSS to steal a privileged support token and access multi-tenant data. |
| April 29 - 30 | Canvas | Instructure detects abnormal support activity (4-day dwell), revokes access, and hires CrowdStrike. Apr 30 access breaks API-key tools. |
| May 1 - 3 | Canvas | Instructure discloses the breach May 1. Canvas Data 2 goes down May 1-3, interrupting school reporting feeds. |
| May 6 | Canvas | Instructure declares the incident contained without paying a ransom. |
| May 7 | Canvas / UTSA | Second XSS in Canvas discussions plus OAuth token minting. 300-330 login portals defaced via CSS with a Tox note. Canvas pulled offline globally; UTSA moves Friday finals to the following Thursday. |
| May 11 - 14 | Canvas | Instructure announces an agreement on May 11 after its May 8 apology. House Homeland Security (May 11), Senate HELP (May 12), and ED/FSA (May 12) open inquiries. EDUCAUSE (May 11) and Reed Smith (May 14) issue guidance. |
| June 11 | Sector Context | GTIG and Mandiant disclose a ShinyHunters Oracle PeopleSoft campaign hitting 100+ organizations (68% higher education). |
| July 8 - 22 | Canvas | Security-contact portal cutoffs (missed dates meant later delivery waves). Vallera v. Instructure filed July 12. July 14 pause over a ShareFile threat. |
| Late July | Canvas | Instructure begins phased delivery of school-specific exposure lists. |
| August 14 - 16 | UTSA | UTSA detects attempted unauthorized activity August 15–16. Some affected service records date back to August 14. |
| August 17 - 19 | UTSA | Campus phones offline Aug 17. my.utsa.edu, Outlook, library systems, registration, and payment portals offline Aug 18; reset portal backs up. Fall classes delayed for ~42,000 students; 3-day last-name passphrase reset waves begin. News4 San Antonio cites Texas Cyber Command "breach" confirmation Aug 19 while UTSA reports no data exfiltration. |
| August 21 - 25 | UTSA | Tuition deadline pushed from Aug 21 to Aug 24. Fall classes start Aug 24 (3 instructional / 5 calendar days late). Early resetters forced to reset again; extended Tech Cafe support runs through at least Aug 25. |
| September 29 | Canvas | Instructure finishes message-by-message forensic review, five months after initial access. |
| November 23 | Canvas | Instructure files motions to dismiss in consolidated federal litigation (D. Utah). |
| December 21 | Law Enforcement | U.S. unseals indictment against two alleged ShinyHunters members (reported by The Record). |

---

## 3. CIA Triad Impact and Exposure

Looking at both incidents through Confidentiality, Integrity, and Availability shows how a vendor breach and a campus shutdown end up causing very different kinds of damage.

### Confidentiality

Instructure confirmed unauthorized access to usernames, institutional email addresses, student ID numbers, course names, enrollment records, and Canvas inbox messages. Instructure and CrowdStrike reported no evidence that passwords, dates of birth, government IDs, payment records, course content, or assignment submissions were exposed, and no lateral movement into Catalog or Parchment.

Attacker counts need to be treated with skepticism. ShinyHunters claimed on its leak site that it stole 3.65 TB covering 275 million records across 8,809 institutions, and a representative later told TechCrunch (noted by Protos Labs) that unique emails were closer to 231 million. Instructure has not verified those numbers. Raw record counts are also inflated by how LMS databases work: one student enrolled across several terms and classes creates dozens of separate enrollment rows.

Even without passwords or SSNs, UC Berkeley Law's BCLT and security practitioners pointed to Canvas inbox messages as the biggest privacy problem. Students and faculty use LMS messaging for informal conversations that routinely include health issues, disability accommodations, personal emergencies, and academic conduct matters. That unstructured text slows down legal breach reviews and hands attackers detailed context for phishing. Vendor retention hygiene made it worse: at least one California school district that only ran a Spring 2024 Canvas pilot found out its old pilot data was still sitting in Instructure's environment two years later and got swept into the 2026 breach.

In UTSA's August event, the university reported that perimeter controls stopped the intrusion before core systems and found no evidence of accessed or stolen data. Local news on August 19 citing a Texas Cyber Command "breach" confirmation created obvious confusion with UTSA's statements, which comes down to a legal terminology gap covered in Section 6.

### Integrity

During the May 7 re-entry, ShinyHunters wrote ransom notes directly into custom CSS login themes (Canvas Admin > Settings > Branding) across 300 to 330 schools. Grades and assignments were not altered, but defacing login portals shook user trust enough that UTSA told students and faculty to clear browser cache and cookies when Canvas returned. Separately, the May 1-3 Canvas Data 2 outage left a three-day hole in automated analytics and reporting feeds.

UTSA’s [facilities notice](https://www.utsa.edu/rpm/latest-news/2026/08/story/resubmission-needed-for-recent-facilities-work-requests.html) confirms an unrecoverable gap in work requests. The [waitlist update](https://news.utsa.edu/2026/08/university-leaders-provide-important-update-on-university-technology-solutions/) describes automatic reinstatement in the original order. Neither notice establishes deliberate tampering or the use of a specific backup.

### Availability and Recovery Point Impact

Academic calendars give attackers predictable high-pressure windows, especially spring finals and fall move-in.

Instructure's May 7 global shutdown hit Canvas, Canvas Beta, and Canvas Test right in the middle of spring finals. At UTSA, Friday final exams had to move to the following Thursday, squeezing end-of-term grading.

The university reported no evidence of unauthorized data access, yet the outage affected communications, course registration and payments. The lost facilities requests illustrate a separate question for management. How many hours of transactions can a service afford to lose? A recovery point objective (RPO) sets that tolerance. The dates in the notice describe the affected records. They do not establish the university’s target RPO or which recovery steps it took.

### Reputational Stakes

Right before August 2026, UTSA wrapped up its $131 million San Pedro II building for its new College of AI, Cyber and Computing next to its $91.8 million San Pedro I building downtown. Add its three NSA/DHS CAE designations, DIA IC-CAE status, and work supporting the San Antonio launch of Texas Cyber Command, and UTSA's public brand is tied directly to cybersecurity. Seeing an edge anomaly right before move-in week, leadership chose a visible five-day shutdown over risking a confirmed breach that would have done far more lasting damage.

### CIA Summary

| Dimension | Instructure Canvas Breach (May 2026) | UTSA Network-Edge Event (August 2026) |
| :--- | :--- | :--- |
| Confidentiality | High. Names, emails, student IDs, enrollments, and Canvas inbox messages exposed. Passwords and financial records safe. | None confirmed. Activity stopped at the perimeter; no confirmed exfiltration. |
| Integrity | Moderate. Custom CSS login defacements at 300-330 schools; May 1-3 Canvas Data 2 reporting gap. | No confirmed attacker tampering. Facilities requests were lost, and affected students were to be reinstated automatically on waitlists. |
| Availability | High. Global LMS shutdown during spring finals; UTSA moved Friday exams to the following Thursday. | High. Fall classes delayed 3 instructional days (5 calendar days) for ~42,000 students; SSO, Outlook, phones, library, registration, and payments offline; tuition shifted to Aug 24. |
| Core Takeaway | Multi-tenant SaaS concentration risk and slow vendor forensics. | Containment can disrupt services and leave gaps in operational records. |

---

## 4. Threat Attribution, MITRE ATT&CK, and Secondary Risk

Even though the May Canvas breach and UTSA's August event were separate incidents, a GRC review still has to account for the wider 2026 threat picture in higher education. That means being clear about what is proven, refusing to guess on attribution where evidence is missing, and tracking how a major third-party leak raises downstream risk months later.

### Attribution Confidence Table

| Question | Assessment | Basis |
| :--- | :--- | :--- |
| Was the ShinyHunters ecosystem behind the April-May 2026 Canvas breach? | Confirmed (High Confidence) | Confirmed across Instructure disclosures, CrowdStrike forensics, Protos Labs analysis, and ShinyHunters' own extortion claims around Free-for-Teacher XSS and OAuth abuse. |
| Was ShinyHunters behind UTSA's August 15-16 network-edge event? | Unconfirmed / Plausible (Low Confidence) | Education targeting, Oracle PeopleSoft overlap, and calendar timing match their 2026 activity, but zero public IOCs, after-action logs, or leak-site claims exist. |
| Did the May Canvas breach raise UTSA's identity risk by August? | Likely (Moderate-High Confidence) | Exposed emails, student IDs, and private Canvas messages, plus reported direct pressure on impacted schools after May 11, weakened campus identity assurance regardless of who ran later probes. |

### MITRE ATT&CK Mapping

| Scope | Tactic | Technique | Observed or Modeled Activity | Status |
| :--- | :--- | :--- | :--- | :--- |
| Canvas Waves 1 & 2 | Initial Access | T1190 - Exploit Public-Facing Application | Created unverified Free-for-Teacher accounts and planted XSS payloads in support tickets (Apr 25) and discussions (May 7). | Confirmed |
| Canvas Waves 1 & 2 | Credential Access | T1528 - Steal Application Access Token | Hijacked a privileged support token (Wave 1) and abused OAuth to mint a fresh privileged token (Wave 2) without staff passwords. | Confirmed |
| Canvas Multi-Tenant Pivot | Initial Access / Lateral Impact | T1199 - Trusted Relationship | Used broad vendor support access to pull institutional data across thousands of customer tenants. | Confirmed |
| Canvas Collection | Collection | T1213 - Data from Information Repositories | Accessed multi-tenant enrollment records, user IDs, and Canvas inbox messages. | Confirmed |
| Canvas Wave 2 Impact | Impact | T1491.002 - External Defacement | Injected ransom notes naming a Tox channel into custom CSS login themes at 300-330 schools, forcing a global outage. | Confirmed |
| June 2026 PeopleSoft Campaign | Persistence | T1505.003 - Web Shell | Dropped JSP webshells into WebLogic (PSEMHUB.war) across 100+ organizations (68% higher ed), per GTIG/Mandiant. | Confirmed (Sector) |
| June 2026 PeopleSoft Campaign | Command and Control | T1219 - Remote Access Software | Used MeshCentral (meshctrl.js) and lateral scripts ([victim]_fanout.sh) after reading psappsrv.cfg and WebLogic config.xml. | Confirmed (Sector) |
| ShinyHunters SaaS Ecosystem | Initial Access | T1566.004 - Spearphishing Voice (Vishing) | IT help-desk vishing calls sending targets to lookalike login sites (sso.com, internal.com), per Mandiant/GTIG (Jan 2026). | Confirmed (Brand TTP) |
| ShinyHunters SaaS Ecosystem | Persistence / Defense Evasion | T1556.006 - MFA & T1564.008 - Email Hiding Rules | Enrolling attacker-controlled MFA devices and using tools like ToogleBox Email Recall to delete Okta "Security method enrolled" emails within minutes. | Confirmed (Brand TTP) |
| Downstream Campus Risk | Initial Access | T1566 - Phishing & T1078 - Valid Accounts | Using leaked Canvas emails, IDs, and private message text for targeted phishing, vishing, and campus SSO (myUTSA) takeover. | Modeled Risk |

### 2026 Threat Overlap in Higher Education

Without blaming UTSA's August event on ShinyHunters, published threat intel from 2026 explains why university security teams were on edge all summer.

Mandiant and GTIG reported on January 30, 2026 (Vishing for Access: Tracking the Expansion of ShinyHunters-Branded SaaS Data Theft) that ShinyHunters is not one single group. It is a loose extortion ecosystem spanning multiple clusters including UNC6661, UNC6671, and UNC6240. Across spring 2026, Protos Labs and ZeroFox tracked a steady run against education vendors: Infinite Campus in March (via Salesforce), McGraw Hill in April, Instructure Canvas in April and May, and Houghton Mifflin Harcourt in May. Schools were taking overlapping third-party hits at the same time.

Then on June 11, 2026, GTIG and Mandiant disclosed a ShinyHunters Oracle PeopleSoft campaign hitting more than 100 organizations, with 68% of them in higher education and over 300 instances compromised. GTIG published specific artifacts from those intrusions: JSP webshells placed in WebLogic (PSEMHUB.war), reads of psappsrv.cfg and WebLogic config.xml to map internal subnets, lateral scripts ([victim]_fanout.sh) run through MeshCentral (meshctrl.js), and README-IF-YOU-SEE-THIS-YOUVE-BEEN-HACKED.TXT files. UTSA runs Oracle PeopleSoft for employee and HR self-service behind myUTSA credentials alongside Banner for student records. Even with patches installed, running the exact enterprise software being hunted kept UTSA in an active recon pool.

Post-payout risk from Canvas also did not disappear on May 11. At a UC Berkeley Law (BCLT) panel with former FBI Cyber Division Assistant Director Bryan Vorndran and privacy attorney Miriam Wugmeister, speakers compared Canvas to the 2024 PowerSchool breach, where school districts got extorted again after a central ransom payout. Panelists noted evidence that ShinyHunters was already pressuring some of the ~8,800 affected schools directly despite Instructure's non-extortion deal. Pair leaked Canvas inbox context with Mandiant's vishing playbook (impersonating IT over the phone, steering victims to sso.com or internal.com, enrolling rogue MFA devices, and wiping Okta enrollment emails with ToogleBox Email Recall), and attackers have strong material for account takeover.

UTSA's August response fits an identity-heavy containment posture. Instead of quarantining a single host, UTSA cut my.utsa.edu SSO and Outlook and forced campuswide passphrase resets in three-day waves right before fall classes started.

### Limits on Attribution

Three facts stop any disciplined analyst from attributing UTSA's August event to ShinyHunters:

- There are no public IOCs. Tying UTSA's incident to ShinyHunters would require matching artifacts like PSEMHUB.war, meshctrl.js, or vishing domain logs. UTSA has not published an after-action report or entry vector.
- Silence on a leak site proves nothing. Extortion actors only post when they have stolen data to use as leverage. A blocked ShinyHunters probe would stay quiet, but from the outside it looks identical to a blocked ransomware affiliate, an initial access broker, or automated internet scanning.
- Universities were getting scanned constantly in 2026. Huntress tracked heavy credential and perimeter targeting across higher education all year, and local practitioners interviewed by KSAT during UTSA's outage noted that automated scanning and AI-assisted recon keep public university networks under constant pressure.

### Misattribution and Precursor Notes

Two side details from 2026 reporting are worth separating out.

First, vague early vendor disclosures waste local response hours. After Instructure's early May notices, San Antonio-area district Judson ISD initially pointed to the 2025 Salesforce breach while rotating sync keys and resetting Canvas admin passwords. When vendors hold back root-cause facts, school IT teams spend hours locking down the wrong thing.

Second, independent researcher Dipan Mann (Cloudskope) argued that ShinyHunters' Canvas activity may have started earlier, pointing to a September 2025 University of Pennsylvania breach whose data surfaced in March 2026. Instructure has not confirmed that connection, so it sits here strictly as secondary research rather than confirmed fact.

### Practical Hunting Checks

The 2026 reporting points straight to three concrete checks for university security teams:

- Compare Canvas Admin > Settings > Branding (custom CSS and JS overrides) against a pre-April 30, 2026 baseline and check API-key logs around April 30 (Protos Labs).
- Search Oracle PeopleSoft and WebLogic servers for PSEMHUB.war webshells, unexpected reads of psappsrv.cfg or config.xml, MeshCentral (meshctrl.js), [victim]_fanout.sh, and README-IF-YOU-SEE-THIS-YOUVE-BEEN-HACKED.TXT (GTIG/Mandiant).
- Pull IdP MFA-enrollment events straight into SIEM alerts instead of counting on user notification emails, which ToogleBox Email Recall can delete within minutes (Mandiant).

### Secondary Risk Flow

You do not need to prove who hit UTSA's perimeter in August to see the governance risk. The May Canvas leak and five-month forensic lag lowered baseline confidence in campus identity hygiene all summer.

```mermaid
flowchart TD
    A[May 2026: Canvas Breach - Names, Emails, IDs, Private Messages] --> B[Unverifiable Deletion, Reported Direct Pressure, 2-5 Month Forensic Lag]
    B --> C[Degraded University Identity Perimeter]
    C --> D[Tailored Phishing, Help-Desk Vishing, Rogue MFA Risk]
    E[Summer 2026 Threat Volume - PeopleSoft Campaign and Broad Probing] --> F[Aug 15-16: UTSA Network-Edge Anomaly]
    D -. Higher Risk Sensitivity .-> F
    F --> G[UTSA Containment: SSO, Outlook, Phone Halt and Passphrase Reset Waves]
```

---

## 5. NIST CSF 2.0 Control Gaps and Shared Responsibility

The [NIST CSF 2.0 Core](https://nvlpubs.nist.gov/nistpubs/CSWP/NIST.CSWP.29.pdf) distinguishes risk appetite (GV.RM-02) from assigning decision authority (GV.RR-02). It also separates containment (RS.MI-01) from eradication (RS.MI-02). The [control matrix](../exhibits/nist-csf-2.0-mapping.md) maps reported actions to these outcomes. Internal records would be needed to test their effectiveness.

### SaaS Shared Responsibility Split (Canvas)

| Area | Instructure (Vendor) | UTSA (Institution) | 2026 Failure or Friction Point |
| :--- | :--- | :--- | :--- |
| App Security | Input sanitization, XSS fixes, OAuth scoping, CSP headers | Reviewing SDLC/pen-test proof via HECVAT/TX-RAMP; checking Canvas Branding baselines | Two XSS bugs and OAuth token minting slipped past compliance audits; CSS overrides hit 300-330 schools. |
| Tenant Isolation and Support | Separating Free-for-Teacher from paid tenants; least-privilege support tools | Requiring tenant-isolation and JIT support-approval clauses in contracts | Unverified free signup reached cross-tenant support tokens with no customer approval step. |
| Identity, MFA, and Network | Securing vendor admin/support logins and SSO endpoints | Protecting myUTSA SSO with FIDO2/passkey MFA, segmenting student BYOD networks, rotating LTI/API keys, keeping recovery contacts current | Mandiant vishing TTPs beat SMS/push MFA; August reset exposed unverified recovery contacts and double-reset issues. |
| Data Lifecycle | Deleting expired data on schedule; vetting sub-processors (ShareFile) | Auditing pilot/offboarding deletion; governing sensitive content in LMS messages | Dormant Spring 2024 pilot data stayed in Canvas; July 14 ShareFile threat delayed breach rosters. |
| Incident Notice and Continuity | Timely root-cause updates, IOCs, and school rosters within SLA | Naming two individual security contacts in vendor portals; tracking cutoffs; running LMS-independent continuity plans; testing backup RPOs | Five-month message review tail; schools missing July 8 / July 22 cutoffs dropped into later waves; UTSA rollback dropped Aug 14-19 Facilities work tickets. |

### NIST CSF 2.0 Side-by-Side

The full subcategory matrix is in [exhibits/nist-csf-2.0-mapping.md](../exhibits/nist-csf-2.0-mapping.md).

| Function | Categories | Instructure Canvas (Vendor) | UTSA August Event (Institution) |
| :--- | :--- | :--- | :--- |
| Govern (GV) | GV.SC, GV.RR, GV.RM | Weak. No separation between free-tier accounts and enterprise support; no pre-built customer security contact list; signed an extortion deal without school consent while direct pressure on schools was later reported. | Mixed. Leadership acted decisively to protect data across ~42,000 students, but standard SaaS contracts left the school stuck with slow vendor notice timelines across multiple edtech tools. |
| Identify (ID) | ID.AM, ID.RA | Weak. Misjudged blast radius of cross-tenant support tokens and private messages across 8,000+ schools; retained old pilot data (Spring 2024 district); hit a July fourth-party issue via ShareFile. | Solid with real constraints. Prioritized my.utsa.edu SSO, Outlook, and PeopleSoft/Banner properly while running a network with tens of thousands of unmanaged student BYOD devices every term. |
| Protect (PR) | PR.AA, PR.PS, PR.DS | Major failure. Two XSS bugs, weak OAuth token-minting controls, and broad support-agent tokens with no tenant boundary or JIT approval. | Mixed. Rotated campus passphrases quickly, but users without pre-registered secondary contacts backed up manual recovery. Legacy MFA stays vulnerable to vishing without FIDO2/passkeys. |
| Detect (DE) | DE.CM, DE.AE | Weak. Four-day dwell time (Apr 25-29), Apr 30 API-key disruptions, and incomplete scoping missed the discussion XSS before claiming containment May 6. | Effective. Edge monitoring caught unauthorized activity over Aug 15-16 before core databases were reached (dwell time not disclosed). |
| Respond (RS) | RS.MA, RS.CO, RS.MI | Weak. Early transparency drew heavy criticism (CEO apologized May 8) and fed regional misattribution (Judson ISD). Message review ran five months (Sept 29) alongside strict July 8 / July 22 portal cutoffs. | Mixed with strong RS.CO. UTSA reported no evidence of data theft and provided daily or twice-daily status updates covering phone outages, reset backlogs, and keeping fall break and semester end dates intact. Cutting phones, SSO, Outlook, library, registration, and payments all at once showed tight service coupling. |
| Recover (RC) | RC.RP, RC.CO | Mixed. Killed Free-for-Teacher, patched XSS/OAuth paths, tightened support access (slowing ticket replies), and added a security-contact setting. Abrupt Free-for-Teacher shutdown triggered educator litigation (Vallera v. Instructure). | Mixed. Core services returned and Fall classes started Aug 24 (tuition pushed to Aug 24), but Aug 18 reset backlogs, Tech Cafe queues, and double resets stretched support through at least Aug 25. Facilities requests were lost. UTSA announced automatic waitlist reinstatement. |

### Main Control Gaps

1. Broken multi-tenant trust boundary (PR.AA / PR.PS): Canvas did not fall to an exotic zero-day. An unverified public signup page fed straight into support sessions holding cross-tenant production tokens. Patching the ticket bug without checking nearby OAuth flows let attackers right back in 24 hours later.
2. Post-containment vendor friction (GV.SC / RC.RP): Three separate recovery issues popped up on the vendor side. The July 14 ShareFile threat froze breach-file deliveries, schools that missed July 8 and July 22 security-contact deadlines dropped into later waves (which is why two named people beat a shared inbox), and shutting down Free-for-Teacher overnight without export windows triggered Vallera v. Instructure.
3. Passphrase recovery backlogs and RPO data loss (PR.AA / RC.RP): UTSA's August recovery hit three operational bottlenecks. Self-service resets required pre-registered secondary contact info, sending unverified users to manual verification at the Tech Cafe while the reset portal backed up August 18. Moving to three-day last-name waves forced people who reset early to reset a second time, keeping extended support open through at least August 25. Recovery testing should include transaction reconciliation for facilities requests and waitlist records.
4. Campus BYOD surface and phishing-resistant MFA (ID.AM / PR.AA): As local practitioners pointed out in KSAT coverage of the UTSA outage, universities cannot lock down tens of thousands of personal student devices the way companies lock down corporate laptops. With ShinyHunters clusters actively using help-desk vishing and ToogleBox alert wiping to bypass SMS and push MFA, strict BYOD network segmentation and FIDO2/WebAuthn passkeys are necessary compensating controls.
5. Strong status updates vs. coupled infrastructure (RS.CO / RS.MI): UTSA handled public communications well during the outage, putting out daily and sometimes twice-daily updates on phone outages, reset backlogs, and semester calendar stability. On the infrastructure side, shutting down phones (Aug 17) alongside SSO, Outlook, library systems, registration, and billing (Aug 18) showed that without decoupled out-of-band comms and fallback move-in workflows, even a clean stop at the edge costs days of downtime.

---

## 6. Regulatory, Policy, and Contractual Compliance

For a Texas public university, an incident hits several legal and policy layers at once: state cybersecurity mandates, UT System policy, federal education privacy rules, and private SaaS contracts. Those layers did not line up well during either 2026 event.

The full requirement-by-requirement table is in [exhibits/compliance-matrix.md](../exhibits/compliance-matrix.md).

### 6.1 Texas HB 150, Texas Cyber Command, and 1 TAC Ch. 202

Texas overhauled state cybersecurity oversight right before these events. House Bill 150 created Texas Cyber Command as a standalone state agency headquartered in San Antonio, moving incident coordination duties out of the Texas Department of Information Resources (DIR). Texas Cyber Command went operational in March 2026 with launch support from UTSA.

[Texas Cyber Command](https://www.txcc.texas.gov/report-an-incident) directs covered entities to report qualifying cybersecurity incidents within 48 hours of discovery. This operational reporting obligation is separate from the personal information notice requirements in Chapter 521.

The term “breach” in an initial report can cause confusion. [UTSA’s August updates](https://news.utsa.edu/2026/08/university-leaders-provide-important-update-on-university-technology-solutions/) described a response to attempted unauthorized activity and no evidence of data access or exfiltration. A public statement alone does not determine whether personal information notice requirements apply. The lack of a public Attorney General listing also cannot settle that question.

Each institution should log when it discovered an incident, what it knew and when it escalated the matter. The date of a vendor’s public statement alone cannot establish every customer’s reporting deadline or filing history.

### 6.2 TX-RAMP, Texas Chapter 521, and UTS 165

Texas requires public agencies and universities to use TX-RAMP-certified cloud vendors for confidential state data. Instructure had cloud compliance credentials, but TX-RAMP is a point-in-time audit. It did not catch runtime XSS flaws or the architectural gap letting an unverified Free-for-Teacher signup reach privileged multi-tenant support tokens. TX-RAMP clears a vendor for procurement, not runtime safety.

Under [Texas Business & Commerce Code § 521.053(b)](https://tcss.legis.texas.gov/resources/BC/htm/BC.521.htm), a covered organization must notify affected individuals without unreasonable delay when an unauthorized person acquired, or is reasonably believed to have acquired, their sensitive personal information (SPI). The general limit is **60 days after determining that a breach occurred**, subject to the statutory exceptions.

Under [§ 521.053(i)](https://tcss.legis.texas.gov/resources/BC/htm/BC.521.htm), an organization required to give notice must also [report electronically to the Texas Attorney General](https://www.texasattorneygeneral.gov/consumer-protection/data-breach-reporting) if the breach involves **at least 250 Texas residents**. It must do so as soon as practicable and **within 30 days after determining that the breach occurred**. A vendor’s investigation schedule does not extend either deadline.

Instructure [reported completing its review on September 29](https://www.instructure.com/incident_update), with some deliveries still pending. Messages could contain sensitive information even if structured fields were unaffected. Schools should assess available evidence as it arrives, document the basis for each determination and escalate unresolved questions to counsel.

At the system level, UT System Policy UTS 165 governs UTSA's Information Security Officer (ISO) authority, data classification, third-party vendor vetting, escalation to UT System administration, and disaster recovery. UTSA's rapid August decision to pull SSO and core campus portals offline fits UTS 165's mandate to contain threats to confidential systems. The recovery snags (unverified passphrase recovery contacts, double resets, and permanent loss of August 14-19 Facilities work tickets) show where UTS 165 continuity testing needs tighter pre-incident checks.

### 6.3 FERPA and Federal Oversight

FERPA (20 U.S.C. Section 1232g) protects student education records, including student IDs, enrollments, course schedules, and academic messages. Cloud vendors like Instructure process those records under FERPA's "school official" exception, which requires the vendor to stay under the school's direct control for data use and retention. Finding dormant Spring 2024 pilot data from a California school district still sitting inside Canvas in 2026 shows how rarely schools audit vendor deletion after a pilot ends.

FERPA also has no federal breach-notification deadline and no private right of action for students. Schools have to document unauthorized disclosures and follow reasonable security practices, while actual notification clocks come from state statutes like Texas Chapter 521 and vendor contracts. Both EDUCAUSE (in its May 11, 2026 sector brief) and Reed Smith (in its May 14, 2026 legal advisory) warned institutions not to sit back and wait on Instructure; schools still had to log FERPA reviews, track state clocks, and document their own oversight.

Federal oversight picked up fast after Instructure's May 11 ransom announcement. The House Committee on Homeland Security (May 11) and Senate HELP Committee (May 12) opened inquiries into the scope and transparency of the breach. On May 12, the U.S. Department of Education's Federal Student Aid (FSA) office issued an alert and opened an inquiry questioning Instructure's extortion agreement, citing FBI opposition to paying ransoms. Because Title IV schools also answer to FSA on Gramm-Leach-Bliley Act (GLBA) Safeguards expectations, a vendor making a unilateral ransom deal puts schools in an awkward spot with their federal regulator.

### 6.4 Civil Litigation and Criminal Enforcement

The Canvas breach triggered both multi-track civil suits and federal criminal charges in 2026.

Plaintiffs consolidated federal class actions in Utah under In re Instructure Data Breach Litigation (D. Utah, Case No. 2:26-cv-00374), split across three tracks covering students, institutional stakeholders, and platform users. Instructure filed motions to dismiss on November 23, 2026. Even when universities are not the main defendants, discovery in consolidated breach suits regularly pulls customer schools into subpoenas and record-preservation holds.

Separately, educators filed Vallera v. Instructure on July 12, 2026. After Wave 2, Instructure shut down Free-for-Teacher abruptly to kill the unverified signup vector, locking out teachers who had built course materials on the free tier without structured export windows. Emergency fixes made without data-portability off-ramps can create their own breach-of-duty lawsuits.

The [December 21 Justice Department announcement](https://www.justice.gov/opa/pr/two-members-shinyhunters-hacking-group-and-founders-breachforums-indicted) concerned an indictment returned in December 2025. It offers context on alleged ShinyHunters activity but cannot establish responsibility for either 2026 event.

### 6.5 Cyber Insurance, Privilege, and Breach Costs

Statutes and court dockets are only part of the legal exposure. Three practical money-and-privilege details usually decide how expensive an incident gets.

First, cyber insurance notice windows are strict. A vendor breach like Canvas touches third-party dependent business interruption and breach-response sublimits, while UTSA's August shutdown touches first-party incident response, forensics, and precautionary outage coverage. Most policies require notifying the carrier as soon as a security incident or "circumstance" is detected. Waiting until data theft is proven can give an insurer grounds to push back on early forensic or containment costs.

Second, attorney-client privilege has to be set up on Day 1. General Counsel typically retains outside breach counsel immediately and has that firm hire the forensic vendor directly so draft investigation reports stay under privilege and work-product protection. Unprivileged internal emails, chat threads, and raw draft reports can end up in discovery if class actions or regulatory inquiries follow, including internal debates over whether exposed Canvas inbox threads trigger Texas Chapter 521.

Third, vendor breach costs were not shared evenly across the 8,000+ Canvas schools. Instructure's May 11 agreement covered data return and deletion assurances, not uniform financial reimbursement. Large systems with leverage negotiated separate remedies, like the 24-month credit monitoring deal reported for NYC Public Schools. Smaller schools and districts had to absorb their own legal review, notification, call-center, and monitoring expenses unless their master service agreements had clear breach-cost indemnification carved out from liability caps.

### 6.6 Compliance Overview

| Authority / Area | 2026 Trigger | Main Friction Point |
| :--- | :--- | :--- |
| Texas HB 150 / Texas Cyber Command | State coordination authority (operational Mar 2026) | Aug 19 media/agency "breach" wording clashed with UTSA's no-exfiltration statements. |
| Texas incident reporting | Within 48 hours of discovering a qualifying incident | Document discovery and escalation separately from any personal information review. |
| TX-RAMP | Cloud security authorization for Texas public entities | Point-in-time audit missed multi-tenant Free-for-Teacher XSS and OAuth token abuse. |
| § 521.053(b) | Individual notice without unreasonable delay, generally within 60 days of determining a breach occurred, subject to statutory exceptions | Assess actual or reasonably believed acquisition of sensitive personal information. |
| § 521.053(i) | Electronic Texas Attorney General report as soon as practicable and within 30 days of determination if a reportable breach involves at least 250 Texas residents | Track affected residents and request interim vendor updates. |
| UT System Policy UTS 165 | UT System ISO governance, vendor review, and recovery | Backed UTSA's fast August containment, but exposed pre-incident recovery-contact and RPO gaps. |
| FERPA & Dept. of Ed (FSA) | Education record controls; May 12 FSA anti-ransom inquiry | No federal FERPA breach deadline; FSA scrutiny of Instructure's ransom deal cited FBI opposition. |
| Litigation & DOJ Indictment | In re Instructure (Nov 23 MTD), Vallera (July 12), DOJ (Dec 21) | Abrupt Free-for-Teacher shutdown created educator liability; criminal charges do not reduce civil costs. |
| Cyber Insurance & Contracts | Carrier notice triggers, privilege, cost shifting | Uneven credit monitoring (e.g., 24-month NYC Public Schools deal) left smaller schools eating costs. |

---

## 7. Risk Register and Remediation Roadmap

Pulling the technical, operational, and legal findings from Sections 1 through 6 together only helps if they turn into ranked risks with real owners and deadlines. This section scores the ten primary risks exposed by both 2026 events and lays out a phased remediation plan.

The full scored register and a machine-readable CSV file are published in [exhibits/risk-register.md](../exhibits/risk-register.md) and [exhibits/risk-register.csv](../exhibits/risk-register.csv).

### 7.1 Risk Scoring Method

Each risk is scored on a standard 5x5 qualitative scale (Likelihood 1-5 multiplied by Impact 1-5, giving an inherent score from 1 to 25):

- Critical (20 to 25): Immediate executive attention required; high chance of multi-tenant compromise, account takeover, or campuswide outage.
- High (12 to 19): Major operational, legal, or financial exposure requiring funded controls within 90 to 180 days.
- Moderate (6 to 11): Manageable exposure that still needs ongoing monitoring, contract enforcement, or periodic testing.
- Low (1 to 5): Routine hygiene maintained through standard operations.

The residual scores are **conditional targets** for a planning scenario. The public record cannot establish that the proposed controls are in place or effective. Each row asks how often the harmful outcome could occur after treatment and how severe it would be. The [risk register](../exhibits/risk-register.md#residual-risk-assumptions) identifies the assumptions, evidence needed and reasons to revisit each estimate.

For example, RISK-05 concerns successful account takeover. An increase in phishing attempts alone does not establish the likelihood of success. At likelihood 2 and impact 4 the target score is 8 (Moderate). If recovery procedures still allow unverified resets, likelihood 3 at the same impact gives 12 (High). That change crosses the treatment threshold and warrants further testing.

### 7.2 Executive Risk Register Summary

| Risk ID | Risk Summary | Incident Track | Inherent (LxI) | Target residual (LxI) | Control Owner | Target Window |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| RISK-01 | Multi-tenant SaaS trust-boundary failure and over-privileged vendor support access | Canvas | 20 - Critical (4x5) | 8 - Moderate (2x4) | CISO / Procurement | 91-180 Days |
| RISK-02 | Slow vendor forensics, opaque disclosures, and missed portal contact cutoffs | Canvas | 16 - High (4x4) | 6 - Moderate (2x3) | CISO / Legal | 0-30 / 91-180 Days |
| RISK-03 | Unstructured health, disability, and SPI records sitting inside LMS inbox messages | Canvas | 16 - High (4x4) | 6 - Moderate (2x3) | Privacy / Academic Affairs | 31-90 Days |
| RISK-04 | Dormant university data kept by SaaS vendors after pilots or contract end | Canvas | 12 - High (4x3) | 4 - Low (2x2) | Procurement / Vendor Mgmt | 91-180 Days |
| RISK-05 | Post-breach phishing, IT help-desk vishing, rogue MFA enrollment, and alert wiping | Canvas / Secondary | 25 - Critical (5x5) | 8 - Moderate (2x4) | IAM Team / SOC | 0-30 / 91-180 Days |
| RISK-06 | Exploitation of internet-facing higher-ed enterprise apps (PeopleSoft / Banner) | Sector / UTSA | 20 - Critical (4x5) | 8 - Moderate (2x4) | Enterprise Apps / SOC | 0-30 / 31-90 Days |
| RISK-07 | Lateral movement across campus networks from unmanaged student BYOD devices | UTSA | 16 - High (4x4) | 6 - Moderate (2x3) | Network Eng / InfoSec | 91-180 Days |
| RISK-08 | Help-desk queues and double-reset rework during emergency passphrase resets | UTSA | 16 - High (4x4) | 4 - Low (2x2) | IAM Team / Tech Cafe | 31-90 Days |
| RISK-09 | Multi-day campus outage, coupled comms loss, and operational RPO ticket loss | Canvas & UTSA | 15 - High (3x5) | 6 - Moderate (2x3) | Infrastructure & DR / BC | 31-90 / 180+ Days |
| RISK-10 | Uncapped breach costs, privilege loss, abrupt vendor deprecation, and state comms clashes | Canvas & UTSA | 16 - High (4x4) | 6 - Moderate (2x3) | Legal / Risk Mgmt | 0-30 / 91-180 Days |

### 7.3 Prioritized Remediation Roadmap

Trying to fix everything at once usually stalls in committee. Breaking the work into four windows puts fast, low-cost risk reduction first while procurement and architecture changes move through normal university cycles.

#### Phase 1: Immediate Quick Wins (0 to 30 Days)

Start with fixes that need zero new budget and close the most obvious operational holes exposed in 2026:

1. Register two named security contacts in every Tier-1 SaaS vendor portal (Canvas, SIS, ERP, email, and publishers) so critical portal deadlines like Instructure's July 8 and July 22 cutoffs never land in an unmonitored shared inbox (RISK-02).
2. Run baseline threat hunts across Canvas and PeopleSoft. Check Canvas Admin > Settings > Branding against a known-good baseline and audit PeopleSoft/WebLogic servers for PSEMHUB.war webshells, unexpected config file reads, and MeshCentral artifacts (RISK-06).
3. Send Identity Provider (IdP) MFA-enrollment logs straight into SIEM alerts rather than relying on user notification emails, neutralizing mailbox-wiping tools like ToogleBox Email Recall (RISK-05).
4. Lock in the Day-1 legal and comms checklist. Align public-statement templates with Texas Cyber Command so spokespeople separate "security incident" from "statutory data breach," and establish a standing protocol for General Counsel to retain outside breach counsel (preserving attorney-client privilege over forensics) and notify cyber insurers immediately (RISK-10).

#### Phase 2: Operational Hardening (31 to 90 Days)

Use the next two months to fix the recovery bottlenecks and privacy exposure seen during both incidents:

1. Require annual verification of secondary recovery contact info for students, faculty, and staff before semester registration or HR portal milestones so emergency resets do not flood the Tech Cafe help desk (RISK-08).
2. Write and load-test a wave-based passphrase reset playbook grouped cleanly by cohort, ensuring early self-service resetters are not forced to reset a second time under a revised workflow (RISK-08).
3. Set a recovery point objective of 4 to 24 hours for operational portals based on service criticality. Test restores from immutable backups and reconcile recovered requests against a separate transaction log (RISK-09).
4. Stand up an out-of-band crisis notification channel independent of campus Microsoft Outlook and campus VOIP phones, ensuring leadership can keep its strong daily update cadence even during a full core shutdown (RISK-09).
5. Publish clear LMS data-handling guidance telling instructors and students not to send health records, disability documentation, or statutory SPI through Canvas inbox threads, routing sensitive cases to dedicated accommodation or HR portals instead (RISK-03).

#### Phase 3: Architectural and Contractual Reform (91 to 180 Days)

This phase tackles the heavier technical and legal roots of the 2026 events:

1. Deploy phishing-resistant FIDO2/WebAuthn passkey MFA on myUTSA SSO, starting with IT administrators, PeopleSoft/HR users, and faculty before expanding campuswide, paired with strict callback verification for help-desk MFA resets (RISK-05).
2. Audit and tighten NAC/VLAN segmentation separating unmanaged student BYOD subnets from administrative, ERP, and research enclaves (RISK-07).
3. Adopt a standard Tier-1 SaaS Security and Breach Addendum for new buys and renewals covering seven hard terms: multi-tenant isolation between free and enterprise tiers, JIT customer approval for vendor support access, 24-hour preliminary incident notice with IOCs, rolling impact updates and a school-specific dataset within 30 days, signed Certificates of Destruction within 30 days of pilot or contract end, uncapped breach-cost indemnification (covering legal review and 24-month credit monitoring), and mandatory data-export off-ramps during emergency feature shutdowns (RISK-01, RISK-02, RISK-04, RISK-10).

#### Phase 4: Ongoing Governance (180+ Days)

Once the core fixes are live, fold them into normal university governance so they do not decay:

1. Enforce the updated SaaS addendum across all Tier-1 edtech renewals (LMS, SIS, textbook publishers, and student-services vendors) rather than treating Canvas as a one-off case.
2. Run annual tabletop and operational continuity drills covering the two highest-pressure windows in the academic calendar: an LMS-independent spring finals week and an identity-outage fall move-in week (RISK-09).
3. Tie third-party breach triggers directly into UTS 165 annual risk assessments and SOC threat hunting so any major edtech compromise automatically elevates campus IdP monitoring for 12 to 18 months.

### 7.4 Key Risk Indicators (KRIs) and Tracking Metrics

Controls only matter if leadership can verify they are working before the next incident hits:

| Metric | Target | Review Cadence | Linked Risks |
| :--- | :--- | :--- | :--- |
| Tier-1 SaaS portals with two verified named security contacts | 100% | Quarterly | RISK-02 |
| Active students, faculty, and staff with verified secondary recovery contacts | 95%+ | Per semester | RISK-08 |
| Privileged, HR/PeopleSoft, and faculty myUTSA accounts on FIDO2/passkey MFA | 100% (Phase 3); 80%+ campuswide (Year 2) | Monthly | RISK-05 |
| Critical patch turnaround on internet-facing ERP/SIS platforms (PeopleSoft, Banner) | Under 72 hours | Monthly | RISK-06 |
| Verified backup RPO for operational portals (Facilities, registration waitlists) | 24 hours or less (immutable) | Quarterly | RISK-09 |
| Closed SaaS pilots and offboarded vendors with signed Certificates of Destruction | 100% within 30 days | Quarterly | RISK-04 |
| Tier-1 SaaS renewals carrying the updated breach-SLA and indemnification addendum | 100% of renewals | Semi-annually | RISK-01, RISK-02, RISK-10 |

---

## 8. Methodology, Source Classification, and References

Open-source case studies lose credibility fast when verified facts get mixed together with attacker bragging, early news guesses, or unconfirmed rumors. To keep this assessment clean, every fact used in Sections 1 through 7 was sorted into three evidence tiers before it went into the report.

A full source-by-source audit table is in [appendix/evidence-classification.md](../appendix/evidence-classification.md).

### 8.1 Evidence Tiers

- Tier 1 (Primary): Official vendor and university notices, forensic confirmations attributed directly to responding firms, federal and state statutes, regulatory policies, and court filings. These sources form the core timeline, exposure scope, and compliance obligations.
- Tier 2 (Corroborated Secondary): Published threat-intelligence reports from established security firms, law-firm and higher-ed legal advisories, and local or trade journalism citing named officials or verifiable filings. These sources supply sector context, MITRE ATT&CK behaviors, and operational recovery details.
- Tier 3 (Unverified or Excluded): Attacker leak-site claims (such as ShinyHunters' unverified 3.65 TB / 275 million record and 231 million unique email numbers), speculative attribution, and informal word-of-mouth accounts without public corroboration. Attacker numbers are mentioned only to warn against treating them as verified totals; uncorroborated informal accounts were left out of the report.

### 8.2 Analytical Boundaries

Three rules kept the findings bounded to what the public record actually supports:

1. No guessing on UTSA's August entry vector or dwell time. UTSA publicly confirmed detecting attempted unauthorized activity at its network edge over August 15-16, 2026, and has not released a public post-mortem. This report does not attribute the August event to ShinyHunters or any other actor.
2. Distinguish observed loss from its cause. The [lost requests](https://www.utsa.edu/rpm/latest-news/2026/08/story/resubmission-needed-for-recent-facilities-work-requests.html) and [automatic waitlist reinstatement](https://news.utsa.edu/2026/08/university-leaders-provide-important-update-on-university-technology-solutions/) establish operational impact. A rollback is one possible explanation for missing records. These dates do not establish when an intruder gained access.
3. Track the 48-hour operational reporting window from discovery separately from the individual and Attorney General notice requirements in [§ 521.053](https://tcss.legis.texas.gov/resources/BC/htm/BC.521.htm). Record the facts and dates supporting each decision.

### 8.3 References

#### Primary Disclosures, Statutes, Policy, and Filings (Tier 1)

1. Instructure. [Security incident updates and FAQs](https://www.instructure.com/incident_update), including the May 8 apology, May 11 agreement, July delivery notices and September 29 review update.
2. UT San Antonio. [May exam and assignment changes](https://news.utsa.edu/2026/05/canvas-global-service-disruption-update/), [August technology updates and waitlist instructions](https://news.utsa.edu/2026/08/university-leaders-provide-important-update-on-university-technology-solutions/), [student recovery FAQ](https://www.utsa.edu/techsolutions/techcafe/tech-faq-students.html) and [notice on lost facilities requests](https://www.utsa.edu/rpm/latest-news/2026/08/story/resubmission-needed-for-recent-facilities-work-requests.html).
3. Texas Legislature. [House Bill 150 (89th Leg.)](https://capitol.texas.gov/billlookup/BillSummary.aspx?Bill=HB150&LegSess=89R), establishing Texas Cyber Command in San Antonio (operational March 2026).
4. Texas Cyber Command. [Incident reporting instructions and timing](https://www.txcc.texas.gov/report-an-incident). See Texas Government Code § 2054.603 and 1 TAC Chapter 202.
5. State of Texas. [Texas Risk and Authorization Management Program (TX-RAMP)](https://dir.texas.gov/information-security/texas-risk-and-authorization-management-program-tx-ramp) cloud security authorization standards.
6. State of Texas. [Business & Commerce Code § 521.053(b), (d) and (i)](https://tcss.legis.texas.gov/resources/BC/htm/BC.521.htm) and [Attorney General reporting instructions](https://www.texasattorneygeneral.gov/consumer-protection/data-breach-reporting).
7. UT System. [UTS 165 Information Resources Use and Security Policy](https://www.utsystem.edu/sites/policy-library/policies/uts-165-information-resources-use-and-security-policy).
8. U.S. Congress. Family Educational Rights and Privacy Act (FERPA), 20 U.S.C. Section 1232g, and Gramm-Leach-Bliley Act (GLBA) Safeguards Rule requirements for Title IV institutions. See also the [Department of Education’s school official guidance](https://studentprivacy.ed.gov/faq/who-school-official-under-ferpa).
9. Federal Student Aid. [Canvas technology security alert](https://fsapartners.ed.gov/knowledge-center/library/electronic-announcements/2026-05-12/technology-security-alert-ongoing-cybersecurity-incident-involving-canvas-learning-management-system-updated-may-29-2026), May 12, 2026, updated May 29.
10. Congressional inquiries. [House Homeland Security letter](https://homeland.house.gov/wp-content/uploads/2026/05/2026.05.11-Homeland-to-Instructure-Holdings-Inc.pdf), May 11, and [Senate HELP announcement](https://www.help.senate.gov/rep/newsroom/press/chairman-cassidy-tuberville-seek-answers-on-canvas-cybersecurity-incident-calls-for-more-safeguards-to-protect-students), May 12, 2026.
11. U.S. District Court for the District of Utah. [In re Instructure Data Breach Litigation](https://www.govinfo.gov/app/details/USCOURTS-utd-2_26-cv-00374), Case No. 2:26-cv-00374 (consolidated class actions across three tracks; defense motions to dismiss filed November 23, 2026).
12. Vallera v. Instructure (filed July 12, 2026). Educator-track civil action challenging the abrupt shutdown of the Free-for-Teacher tier without structured content-export windows.
13. [NIST Cybersecurity Framework 2.0, Appendix A](https://nvlpubs.nist.gov/nistpubs/CSWP/NIST.CSWP.29.pdf) and [MITRE ATT&CK Enterprise Matrix](https://attack.mitre.org/matrices/).

#### Threat Intelligence, Legal Advisories, and Corroborated Reporting (Tier 2)

14. [Mandiant / Google Threat Intelligence Group (GTIG)](https://cloud.google.com/blog/topics/threat-intelligence/expansion-shinyhunters-saas-data-theft). "Vishing for Access: Tracking the Expansion of ShinyHunters-Branded SaaS Data Theft" (January 30, 2026) covering UNC6661, UNC6671, UNC6240, branded vishing domains, MFA enrollment abuse, and ToogleBox Email Recall.
15. Google Threat Intelligence Group (GTIG) / Mandiant. [Technical disclosure](https://cloud.google.com/blog/topics/threat-intelligence/shinyhunters-targets-education-sector-oracle-exploit) on the ShinyHunters Oracle PeopleSoft campaign affecting 100+ organizations (68% higher education), including PSEMHUB.war, psappsrv.cfg, config.xml, MeshCentral (meshctrl.js), and fanout scripts (June 11, 2026).
16. Protos Labs. "Canvas x ShinyHunters: Full Intelligence Report" (May 2026), covering April 30 API-key disruptions, Tox negotiation details, adjacent edtech breaches (Infinite Campus, McGraw Hill), TechCrunch email count follow-up, and Canvas Branding baseline audits.
17. [ZeroFox](https://www.zerofox.com/intelligence/shinyhunters-campaign-against-the-education-sector/). Threat intelligence assessment on ShinyHunters' Spring 2026 education-sector targeting, including Houghton Mifflin Harcourt (May 2026).
18. Huntress. Higher-education credential and perimeter threat activity reporting (August 2026).
19. [UC Berkeley Law](https://www.law.berkeley.edu/research/bclt/bclt-legal-analysis/instructure-canvas-breach/), Berkeley Center for Law & Technology (BCLT). Legal and cybersecurity panel featuring Bryan Vorndran and Miriam Wugmeister on Canvas inbox sensitivity, the 2024 PowerSchool parallel, and reported post-payout pressure on individual schools (2026).
20. EDUCAUSE. [How higher education is responding to the Canvas LMS incident](https://er.educause.edu/articles/2026/5/how-higher-education-is-responding-to-the-canvas-lms-incident-and-preparing-for-whats-next), May 11, 2026.
21. Reed Smith. [Canvas incident guidance for higher education institutions](https://www.reedsmith.com/articles/canvasinstructure-cyberattack-key-developments-and-action-items-for-higher-education-institutions/), May 14, 2026.
22. Inside Higher Ed. Reporting on Instructure's May 11 extortion agreement, school-level forensic delivery delays, and institutional remediation arrangements (including the 24-month NYC Public Schools credit monitoring deal).
23. KSAT 12, News4 San Antonio, SafeMode IT, Cybernews, and SANS NewsBites. Regional and trade coverage of UTSA's August 15-25 network containment, phone and library outages, waitlist resets, double-reset help-desk friction, campus BYOD exposure, Texas Cyber Command's August 19 statement, Judson ISD's initial Salesforce misattribution, and absence of a public UTSA after-action report.
24. The Record. Reporting on the unsealed U.S. federal indictment of two alleged ShinyHunters members (December 21, 2026). See the [Justice Department announcement](https://www.justice.gov/opa/pr/two-members-shinyhunters-hacking-group-and-founders-breachforums-indicted) for the charging timeline.
25. Dipan Mann (Cloudskope). Independent third-party research noting the September 2025 University of Pennsylvania breach as possible earlier ShinyHunters Canvas activity (tracked strictly as unconfirmed secondary context).
