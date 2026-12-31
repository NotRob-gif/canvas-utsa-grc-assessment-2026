# Cascading Risk in Higher Education: A Comparative GRC Assessment of the 2026 Instructure Canvas Breach and UTSA's August Network Containment Event

Author: Jacob Borton
Date: December 2026
Version: 1.1 (Sections 1-5)
Scope: Instructure Canvas SaaS Breach (April-September 2026) and UTSA Network-Edge Containment Event (August 2026)
Frameworks: NIST CSF 2.0, MITRE ATT&CK, FERPA, TX-RAMP, 1 TAC Ch. 202, Texas HB 150 (Texas Cyber Command), UTS 165, HECVAT

## Contents

1. [Executive Summary](#1-executive-summary)
2. [Timeline and Attack Chain](#2-timeline-and-attack-chain)
3. [CIA Triad Impact and Exposure Analysis](#3-cia-triad-impact-and-exposure-analysis)
4. [Threat Attribution, MITRE ATT&CK Mapping, and Secondary Risk](#4-threat-attribution-mitre-attck-mapping-and-secondary-risk)
5. [NIST CSF 2.0 Control Gaps and Shared Responsibility](#5-nist-csf-20-control-gaps-and-shared-responsibility)

---

## 1. Executive Summary

Between April and August 2026, two major cybersecurity events disrupted higher education and hit the academic calendar at the University of Texas at San Antonio (UTSA). In late April and May, threat actors using the ShinyHunters extortion brand compromised Instructure's Canvas LMS, which serves roughly 30 million active users across more than 8,000 institutions and about 41% of North American higher education. The intrusion forced a global outage during spring finals and exposed student records and private messages. Four months later, UTSA detected attempted unauthorized activity at its campus network edge right before fall classes began, leading the university to shut down core IT systems and delay the start of the semester by three instructional days (five calendar days) for roughly 42,000 students.

### Scope, Separation of Incidents, and Telemetry Limits

Because both incidents hit UTSA within four months, it helps to separate them clearly from the start. Public forensic disclosures confirm they were unrelated events. The Canvas breach began inside Instructure's multi-tenant cloud environment in late April 2026 via vulnerabilities in its unverified Free-for-Teacher product tier. UTSA was affected in May purely as one of thousands of Canvas customers. UTSA's August shutdown was a separate first-party network containment event with no confirmed data loss.

One evidentiary limit applies throughout this assessment: UTSA has not published a formal post-mortem, technical entry vector, or dwell-time report for the August incident. Official statements establish only that unauthorized activity was detected at the network edge over the weekend of August 15-16, 2026. While operational rollback notices later affected transactions back to Friday, August 14, those notices reflect backup recovery points rather than confirmed proof of earlier attacker access.

UTSA is still a useful institutional case study for looking at both events side by side. The university holds three federal National Center of Academic Excellence (CAE) designations from the NSA and DHS: Cyber Defense (CAE-CD), Cyber Operations (CAE-CO), and Cybersecurity Research (CAE-R). It is also a member of the Defense Intelligence Agency (DIA) Intelligence Community Centers of Academic Excellence (IC-CAE), and it supported the San Antonio launch of Texas Cyber Command under HB 150, which became operational in March 2026. That public profile shapes how leadership weighs operational downtime against the reputational cost of a confirmed breach.

### Main Findings

- Outsourcing the platform does not transfer the risk. Standard third-party audits and cloud certifications did not catch an architectural flaw that let an unverified free-tier account reach privileged multi-tenant support workflows.
- Slow vendor forensics keep schools exposed after systems come back online. Instructure needed two to five months to finish school-level reviews and relied on an extortion deletion deal that analysts warned did not stop follow-on pressure against individual institutions.
- Stopping an intrusion at the perimeter still causes serious operational damage. UTSA prevented confirmed theft of student or employee records in August, but taking SSO, email, campus phones, library systems, registration, and payment portals offline halted normal operations for days and produced permanent operational ticket loss during system rollback.

---

## 2. Timeline and Attack Chain

Putting both incidents on one timeline separates what failed inside the vendor's cloud environment from how UTSA handled its own network event later that summer.

### Canvas Exploitation Flow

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

Instructure and its external forensics firm, CrowdStrike, confirmed that ShinyHunters targeted Canvas directly. This was separate from a 2025 Salesforce breach tied to the same group that had exposed some Instructure corporate records. The 2026 Canvas intrusion played out in two waves:

1. Wave 1 - Free-for-Teacher bypass and support token theft (April 25 to May 2): The attackers created a self-service Free-for-Teacher account, which required no institutional verification. From there, they submitted a support ticket containing malicious script. When an Instructure support agent opened the ticket, a cross-site scripting (XSS) bug ran in the agent's browser session and handed over a privileged support authorization token. That gave the attackers access to multi-tenant school data without needing a staff password. Instructure caught the abnormal support-account activity on April 29, revoked the access, brought in CrowdStrike, and published an initial disclosure on May 1. Protos Labs also tracked a wave of suspicious access on April 30 that broke third-party tools relying on Canvas API keys.
2. Wave 2 - Second XSS, OAuth abuse, and global outage (May 6 to May 12): Instructure declared the incident contained on May 6 without paying the attackers. The next day, May 7, ShinyHunters opened another Free-for-Teacher account, exploited a second unpatched XSS bug in the Canvas discussion feature, and worked around the initial patch by abusing the OAuth flow to mint a fresh privileged token. They used that access to push ransom notes into custom CSS login themes across roughly 300 to 330 school portals, pointing victims to a Tox peer-to-peer chat channel. Instructure took Canvas, Canvas Beta, and Canvas Test offline globally during spring finals week. On May 11, CEO Steve Daly apologized for poor transparency and announced an agreement covering all affected schools. Inside Higher Ed reported the deal involved an undisclosed ransom payment in exchange for data return and attacker-supplied "shred logs" claiming the data was deleted.

### Phase 2: Forensic Delivery Delays and Federal Oversight (May 11 to November 2026)

The fallout dragged on for months after Canvas returned online. Federal oversight started almost immediately: the House Committee on Homeland Security (May 11), the Senate HELP Committee (May 12), and the U.S. Department of Education's Federal Student Aid (FSA) office (May 12) all opened inquiries, and the FBI and CISA were notified.

Meanwhile, schools waited months to learn which specific students and staff were affected. Instructure set portal registration deadlines on July 8 and July 22 for schools to name security contacts; institutions that missed those cutoffs were pushed into later delivery waves. On July 14, Instructure paused delivery of school exposure files entirely to assess a separate security threat involving its third-party file-transfer vendor, ShareFile. Phased deliveries resumed in late July, and Instructure finished its message-by-message review on September 29, five months after initial access. On the legal side, consolidated federal class actions moved forward in the District of Utah (In re Instructure Data Breach Litigation, Case No. 2:26-cv-00374), where Instructure filed motions to dismiss on November 23, 2026.

### Phase 3: UTSA Network-Edge Containment Event (August 15 to August 25, 2026)

More than three months after Canvas's finals outage, and while schools were still waiting for Instructure's completed message review, UTSA ran into its own perimeter incident. Over the weekend of August 15-16, 2026, UTSA detected attempted unauthorized activity at its campus network edge. Rather than let an unknown intrusion spread during fall move-in, the university shut down services in stages. Campus phone systems went offline on August 17. On August 18, UTSA took my.utsa.edu, Microsoft Outlook, library research systems, course registration, and tuition payment portals offline, and the password-reset system quickly backed up.

UTSA pushed the start of Fall 2026 classes back three instructional days (five calendar days), from Wednesday, August 19, to Monday, August 24. The tuition payment deadline moved twice, first to August 21 and then to August 24. System restoration also rolled back pre-weekend operational transactions: students who received waitlist notifications on August 14 or August 15 had to be re-added in their original order, and an official UTSA Facilities Management notice confirmed that all work requests submitted through the Facilities Work Request Portal from Friday, August 14, through noon Wednesday, August 19, were permanently lost and could not be recovered.

To lock down campus accounts, UTSA ran passphrase resets in three-day scheduled waves grouped by last name. Users who had reset their passphrases early had to reset a second time once the updated workflow rolled out, keeping extended in-person Tech Cafe help-desk support open through at least August 25. UTSA stated that its controls stopped the activity at the edge with no evidence of university data access or exfiltration. No attacker was publicly named, no extortion group claimed responsibility, and no UTSA breach notice appeared on the Texas Attorney General portal through October 2026.

### Master Chronology

| Date (2026) | Track | Event |
| :--- | :--- | :--- |
| April 25 | Canvas | ShinyHunters exploits Free-for-Teacher support-ticket XSS to steal a privileged support token and access multi-tenant data. |
| April 29 - 30 | Canvas | Instructure detects abnormal support-account activity (4-day dwell time), revokes access, and hires CrowdStrike. April 30 suspicious access disrupts API-key tools. |
| May 1 - 3 | Canvas | Instructure discloses the breach on May 1. Canvas Data 2 suffers a separate 3-day outage, interrupting institutional reporting feeds. |
| May 6 | Canvas | Instructure announces the initial incident is contained without paying a ransom. |
| May 7 | Canvas / UTSA | Second XSS in Canvas discussions plus OAuth token minting. 300 to 330 portals defaced via CSS with a Tox negotiation note. Canvas pulled offline globally; UTSA moves Friday finals to the following Thursday. |
| May 11 - 12 | Canvas | Instructure CEO apologizes and announces an extortion deal covering all schools. House Homeland Security, Senate HELP, and Dept. of Education (FSA) open inquiries. |
| June 11 | Sector Context | Google Threat Intelligence Group (GTIG) and Mandiant disclose a ShinyHunters Oracle PeopleSoft campaign hitting 100+ organizations (68% higher education). |
| July 8 - 22 | Canvas | Security-contact portal cutoffs (missed deadlines meant later delivery waves). July 14 pause to assess a separate threat involving ShareFile. |
| Late July | Canvas | Instructure starts phased delivery of school-specific exposure rosters. |
| August 14 - 16 | UTSA | Attempted unauthorized activity detected at UTSA's network edge over Aug 15-16. Subsequent recovery rollback affects Aug 14-15 waitlist notifications and Aug 14-19 Facilities work requests. |
| August 17 - 19 | UTSA | Campus phone systems go offline Aug 17. my.utsa.edu, Outlook, library research systems, registration, and payment portals taken offline Aug 18; password-reset portal backs up. Fall classes delayed for roughly 42,000 students; 3-day last-name passphrase reset waves begin. |
| August 21 - 25 | UTSA | Tuition deadline moved from Aug 21 to Aug 24. Fall classes begin Aug 24 (three instructional days / five calendar days late). Early resetters forced to reset a second time; extended Tech Cafe support runs through at least Aug 25. |
| September 29 | Canvas | Instructure completes message-by-message forensic review, five months after initial compromise. |
| November 23 | Canvas | Instructure files motions to dismiss in consolidated federal litigation (D. Utah). |

---

## 3. CIA Triad Impact and Exposure Analysis

Breaking both events down across Confidentiality, Integrity, and Availability shows how two very different failures still end up hitting university operations hard.

### Confidentiality

Instructure confirmed that unauthorized access reached usernames, institutional email addresses, student ID numbers, course names, enrollment records, and Canvas inbox messages. Both Instructure and CrowdStrike reported no evidence that passwords, dates of birth, government IDs, payment records, course content, or assignment submissions were exposed, and found no movement into other Instructure products like Catalog or Parchment.

A note on attacker numbers is necessary here. ShinyHunters claimed on its leak site that it stole 3.65 TB of data covering 275 million records across 8,809 institutions. A group representative later told TechCrunch (noted in Protos Labs' reporting) that the unique email count was closer to 231 million. Instructure has not verified any of those figures. In risk reporting, raw record counts cannot be treated as unique people: one student taking five classes across several semesters generates dozens of enrollment rows.

Even without passwords or financial data, UC Berkeley Law's BCLT and security practitioners flagged the Canvas inbox messages as the most sensitive exposure. Students and instructors routinely send private details through LMS messages, including disability and health accommodations, personal emergencies, and academic conduct issues. That unstructured text complicates statutory breach reviews and hands attackers detailed context for targeted phishing. Poor data retention made the blast radius worse: at least one California school district that only ran a Spring 2024 Canvas pilot found that its old pilot data was still sitting in Instructure's environment and got swept into the 2026 breach.

In UTSA's August event, university officials reported that perimeter controls stopped the intrusion before it reached core systems and found no evidence that university data was accessed or stolen. Local news coverage on August 19 citing a Texas Cyber Command "breach" confirmation does highlight a messaging gap between a blocked network intrusion and a legally reportable data breach, which is covered later in the regulatory compliance section.

### Integrity

During the May 7 re-entry, ShinyHunters showed write access across 300 to 330 customer environments by injecting ransom text into custom CSS login themes (Canvas Admin > Settings > Branding). Core grades and coursework stayed intact, but the defacements shook confidence in the login page and led UTSA to tell students and faculty to clear browser cache and cookies once service came back. On top of that, the May 1 to May 3 Canvas Data 2 outage left a three-day gap for schools relying on automated data feeds for analytics and compliance reporting.

For UTSA's August event, there is no public evidence that attackers altered university databases, websites, or academic records. However, system recovery itself affected operational record completeness: UTSA Facilities Management disclosed that work requests submitted from August 14 through noon August 19 were permanently lost, and August 14-15 course waitlist notifications had to be manually re-queued.

### Availability and Recovery Point Impact

Both incidents show how predictable choke points in the academic calendar amplify operational risk.

Instructure's emergency shutdown on May 7 cut off Canvas, Canvas Beta, and Canvas Test right in the middle of spring finals. At UTSA, administrators had to push Friday final exams back to the following Thursday, compressing grading deadlines at the end of the term.

UTSA's August containment protected data confidentiality, but its operational impact on campus was wider than the Canvas outage. Taking campus phones (August 17) along with my.utsa.edu, Outlook, library research systems, registration, and tuition payment portals (August 18) offline disrupted voice, email, research, enrollment, and billing all at once. Roughly 42,000 students started classes three instructional days (five calendar days) late on August 24, and the tuition deadline shifted twice to August 24. The permanent loss of Facilities Work Request Portal tickets from August 14 through noon August 19 is a concrete Recovery Point Objective (RPO) finding: even when security teams prevent confidential data theft, rolling enterprise applications back to a clean pre-weekend snapshot can still permanently drop several days of routine operational transactions. To its credit, university leadership confirmed early that fall break and the end-of-semester schedule would not change, which kept the disruption from cascading across the entire fall term.

### Reputational Context

Executive decisions during an incident depend heavily on what an institution stands to lose. Right before August 2026, UTSA finished its $131 million San Pedro II building for its new College of AI, Cyber and Computing, sitting alongside its $91.8 million San Pedro I facility in downtown San Antonio. Combined with its three NSA/DHS CAE designations, DIA IC-CAE membership, and role helping launch Texas Cyber Command in San Antonio, UTSA's reputation is tied directly to cybersecurity leadership. Facing an active perimeter anomaly right before move-in week, taking a visible five-day outage was a calculated trade to avoid a confirmed breach and much heavier long-term damage.

### Comparative CIA Summary

| Dimension | Instructure Canvas Breach (May 2026) | UTSA Network-Edge Event (August 2026) |
| :--- | :--- | :--- |
| Confidentiality | High. Confirmed exposure of names, emails, student IDs, enrollments, and Canvas inbox messages. Passwords and financial data unaffected. | None confirmed. Intrusion stopped at perimeter before core systems; no verified exfiltration. |
| Integrity | Moderate. Custom CSS login defacements across 300-330 schools; May 1-3 Canvas Data 2 reporting gap. | Low for attacker tampering. Operational rollback caused permanent loss of Aug 14-19 Facilities work tickets and reset of Aug 14-15 waitlists. |
| Availability | High. Global LMS outage during spring finals; UTSA Friday exams moved to the following Thursday. | High. Fall classes delayed three instructional days (five calendar days) for roughly 42,000 students; SSO, Outlook, phones, library, registration, and payment portals offline; tuition pushed to Aug 24. |
| Main GRC Lesson | Concentration risk in multi-tenant SaaS platforms and slow vendor disclosure timelines. | Even successful perimeter containment carries heavy operational downtime and real RPO rollback costs. |

---

## 4. Threat Attribution, MITRE ATT&CK Mapping, and Secondary Risk

Public disclosures show that the May Canvas breach and UTSA's August network incident were operationally separate. Still, any serious GRC review has to look at the wider 2026 threat environment in higher education. That means separating what is confirmed, what is plausible without over-attributing, and how a major third-party leak creates follow-on risk months later.

### Attribution and Risk Confidence Table

| Question | Assessment | Basis |
| :--- | :--- | :--- |
| Was the ShinyHunters ecosystem behind the April-May 2026 Canvas breach? | Confirmed (High Confidence) | Backed by Instructure disclosures, CrowdStrike forensics, Protos Labs analysis, and ShinyHunters' own extortion claims around Free-for-Teacher XSS and OAuth token theft. |
| Was ShinyHunters directly behind UTSA's August 15-16 network-edge event? | Unconfirmed / Plausible (Low Confidence) | Sector targeting, Oracle PeopleSoft overlap, and calendar timing fit their 2026 pattern, but no public IOCs, after-action telemetry, or leak-site claims exist. |
| Did the May Canvas leak increase UTSA's downstream identity risk by August? | Likely (Moderate-High Confidence) | Exposed emails, student IDs, and private Canvas messages, along with reported direct pressure on some impacted schools after the May 11 deal, weakened campus identity assurance regardless of who launched later probes. |

### MITRE ATT&CK Mapping

Mapping confirmed Canvas steps alongside documented 2026 ShinyHunters SaaS and PeopleSoft techniques and modeled downstream campus risks ties technical adversary behavior directly to defensive controls.

| Scope | Tactic | Technique | Behavior | Status |
| :--- | :--- | :--- | :--- | :--- |
| Canvas Waves 1 & 2 | Initial Access | T1190 - Exploit Public-Facing Application | Created unverified Free-for-Teacher accounts and planted XSS payloads in support tickets (Apr 25) and discussions (May 7). | Confirmed |
| Canvas Waves 1 & 2 | Credential Access | T1528 - Steal Application Access Token | Hijacked a privileged support authorization token (Wave 1) and abused OAuth to mint a fresh privileged token (Wave 2) without staff passwords. | Confirmed |
| Canvas Multi-Tenant Pivot | Initial Access / Lateral Impact | T1199 - Trusted Relationship | Used high-privilege vendor support access to pull institutional data across thousands of customer tenants from one control plane. | Confirmed |
| Canvas Collection | Collection | T1213 - Data from Information Repositories | Accessed multi-tenant enrollment records, user IDs, and Canvas inbox messages. | Confirmed |
| Canvas Wave 2 Impact | Impact | T1491.002 - External Defacement | Injected ransom notes naming a Tox channel into custom CSS login themes across 300-330 schools, forcing a global finals outage. | Confirmed |
| June 2026 PeopleSoft Campaign | Persistence | T1505.003 - Web Shell | Dropped JSP webshells into WebLogic (PSEMHUB.war) across 100+ organizations (68% higher ed), per GTIG/Mandiant. | Confirmed (Sector) |
| June 2026 PeopleSoft Campaign | Command and Control | T1219 - Remote Access Software | Used MeshCentral (meshctrl.js) and lateral scripts ([victim]_fanout.sh) after reading psappsrv.cfg and WebLogic config.xml. | Confirmed (Sector) |
| ShinyHunters SaaS Ecosystem | Initial Access | T1566.004 - Spearphishing Voice (Vishing) | IT help-desk vishing calls pushing targets to lookalike login domains (sso.com, internal.com), per Mandiant/GTIG (Jan 2026). | Confirmed (Brand TTP) |
| ShinyHunters SaaS Ecosystem | Persistence / Defense Evasion | T1556.006 - MFA & T1564.008 - Email Hiding Rules | Enrolling attacker-controlled MFA devices and using tools like ToogleBox Email Recall to delete Okta "Security method enrolled" emails within minutes. | Confirmed (Brand TTP) |
| Downstream Campus Risk | Initial Access | T1566 - Phishing & T1078 - Valid Accounts | Using stolen Canvas emails, IDs, and private message context for targeted phishing, vishing, and campus SSO (myUTSA) account takeover. | Modeled Risk |

### Why Threat Overlap Deserves Attention

Even without attributing UTSA's August incident, the broader 2026 threat intelligence explains why universities had to stay on high alert all summer.

In a January 30, 2026 report (Vishing for Access: Tracking the Expansion of ShinyHunters-Branded SaaS Data Theft), Mandiant and GTIG showed that ShinyHunters is not one tight-knit group. It is a loose extortion ecosystem spanning multiple clusters, including UNC6661, UNC6671, and UNC6240. Across spring 2026, Protos Labs and ZeroFox tracked an active run against education vendors: Infinite Campus in March (via Salesforce), McGraw Hill in April, Instructure Canvas in April and May, and Houghton Mifflin Harcourt in May. That left universities dealing with overlapping third-party exposure at the same time.

Then on June 11, 2026, GTIG and Mandiant disclosed that ShinyHunters had shifted to exploiting an Oracle PeopleSoft flaw across more than 100 organizations, with 68% of victims in higher education and over 300 instances hit. GTIG published concrete artifacts from that campaign: attackers dropped JSP webshells into WebLogic (PSEMHUB.war), checked psappsrv.cfg and WebLogic config.xml to map internal subnets, ran a lateral script ([victim]_fanout.sh) over MeshCentral (meshctrl.js), and left README-IF-YOU-SEE-THIS-YOUVE-BEEN-HACKED.TXT files behind. UTSA runs Oracle PeopleSoft for employee and HR self-service (behind myUTSA logins) alongside Banner for student records. Even with patches applied, running the exact enterprise stack being hunted that summer kept UTSA inside an active target pool.

There is also direct concern about how stolen Canvas data was handled after May 11. During a UC Berkeley Law (BCLT) panel featuring former FBI Cyber Division Assistant Director Bryan Vorndran and privacy attorney Miriam Wugmeister, speakers compared Canvas directly to the 2024 PowerSchool breach, where districts were extorted again after a central ransom payment. Panelists noted evidence that ShinyHunters was already pressuring some of the ~8,800 affected schools directly despite Instructure's non-extortion agreement. Combined with Mandiant's documented vishing playbook (calling targets while posing as IT, sending them to sso.com or internal.com phishing domains, enrolling rogue MFA devices, and wiping Okta enrollment emails with ToogleBox Email Recall), leaked Canvas inbox context gives attackers strong social-engineering material.

UTSA's August response also matches an identity-focused containment posture. Instead of isolating one server, UTSA shut down my.utsa.edu SSO and Outlook and forced campuswide passphrase resets across three-day waves right before fall classes started, mirroring the calendar pressure seen during May finals.

### Why Public Attribution Stops Short

Three limits keep a careful analyst from pinning UTSA's August event on ShinyHunters:

- No public forensic indicators exist. Linking UTSA's August event to a specific actor would require matching artifacts like PSEMHUB.war webshells, meshctrl.js staging servers, or vishing domain logs. UTSA has not released an after-action report or entry vector, so there is no public telemetry to match.
- Silence from an extortion group proves nothing either way. Extortion crews make money by stealing data and shaming victims on leak sites. If ShinyHunters probed UTSA and got blocked with zero stolen data, they would have no reason to post about it. From the outside, though, a blocked probe looks the same whether it came from ShinyHunters, a ransomware affiliate, an initial access broker, or automated scanning.
- Higher education was getting hit from all directions in 2026. Huntress documented heavy credential and exposure targeting across universities all year, and local security practitioners quoted by KSAT during UTSA's outage pointed out that automated scanning and AI-assisted recon have made constant probing of public university infrastructure routine.

### Secondary Notes on Misattribution and Earlier Activity

Two side findings from 2026 reporting are worth documenting separately.

First, vague early vendor disclosures waste local response time. After Instructure's initial May notices, San Antonio-area district Judson ISD initially attributed the Canvas problem to the 2025 Salesforce vulnerability while rotating sync keys and resetting Canvas admin passwords as a precaution. When SaaS vendors hold back root-cause details, school IT teams burn hours chasing the wrong entry point.

Second, independent researcher Dipan Mann (Cloudskope) argued that April 2026 may not have been the start of ShinyHunters' Canvas targeting, pointing to a September 2025 University of Pennsylvania breach whose data surfaced in March 2026 as a possible earlier test run. Instructure has not confirmed that link, so it stays in this report as secondary third-party analysis rather than verified fact.

### Defensive Checks Based on 2026 Intel

These findings translate into three practical hunting checks for university security teams:

- Audit Canvas Admin > Settings > Branding (custom CSS and JS overrides) against a clean pre-April 30, 2026 baseline, and review API-key logs for unusual spikes around April 30 (per Protos Labs).
- Check Oracle PeopleSoft and WebLogic hosts for PSEMHUB.war webshells, unauthorized reads of psappsrv.cfg or config.xml, MeshCentral (meshctrl.js) artifacts, [victim]_fanout.sh traces, and README-IF-YOU-SEE-THIS-YOUVE-BEEN-HACKED.TXT markers (per GTIG/Mandiant).
- Alert on new MFA device enrollments directly from IdP logs inside the SIEM rather than relying on user notification emails, which tools like ToogleBox Email Recall can erase before anyone notices (per Mandiant).

### Cascading Risk Model

From a GRC standpoint, proving who knocked on UTSA's edge in August is not required to justify stronger controls. The May Canvas leak and five-month forensic lag degraded baseline campus identity confidence across higher education.

```mermaid
flowchart TD
    A[May 2026: Canvas Breach - Names, Emails, IDs, Private Messages] --> B[Unverifiable Deletion, Reported Direct Pressure, 2-5 Month Forensic Lag]
    B --> C[Degraded University Identity Perimeter]
    C --> D[Tailored Phishing, Help-Desk Vishing, Rogue MFA Risk]
    E[Summer 2026 Threat Volume - PeopleSoft Campaign and Broad Probing] --> F[Aug 15-16: UTSA Network-Edge Anomaly]
    D -. Higher Risk Sensitivity .-> F
    F --> G[UTSA Containment: SSO, Outlook, Phone Halt and Passphrase Reset Waves]
```

Looking at both events together, UTSA's choice to take a five-day calendar delay and rotate campus passphrases makes sense in a summer where third-party breaches had already weakened confidence in campus identity hygiene.

---

## 5. NIST CSF 2.0 Control Gaps and Shared Responsibility

Mapping both incidents against NIST CSF 2.0 highlights a basic rule of cloud risk management: a university can outsource hosting, but it still owns the risk when systems fail.

### SaaS Shared Responsibility Split (Canvas Lens)

| Control Area | Instructure (Vendor) | UTSA (Institution) | What Broke or Created Friction in 2026 |
| :--- | :--- | :--- | :--- |
| Application Security | Input sanitization, XSS prevention, OAuth scoping, CSP headers | Checking secure-SDLC and pen-test evidence via HECVAT/TX-RAMP; auditing Canvas Branding baselines | Two vendor XSS flaws and OAuth token minting slipped past static compliance audits; CSS overrides hit 300-330 schools. |
| Tenant Isolation and Support | Isolating Free-for-Teacher from paid school tenants; least-privilege support tools | Requiring tenant-isolation and Just-in-Time (JIT) support-access terms in contracts | Unverified free signup reached cross-tenant support tokens with no customer approval step. |
| Identity, MFA, and Network | Protecting vendor admin/support logins and SSO endpoints | Securing myUTSA SSO with FIDO2/passkey MFA, segmenting student BYOD networks, rotating LTI/API keys, pre-registering recovery contacts | Mandiant-documented vishing defeats push/SMS MFA; August reset exposed unverified recovery profiles and double-reset friction. |
| Data Lifecycle | Deleting expired data on schedule; vetting sub-processors (e.g., ShareFile) | Verifying pilot/offboarding deletion; governing sensitive content in LMS messages | Dormant Spring 2024 pilot data stayed in Canvas; July 14 ShareFile threat delayed breach rosters. |
| Incident Notice and Continuity | Timely root-cause updates, IOCs, and affected-user lists within SLA | Naming two individual security contacts in vendor portals; tracking cutoffs; running LMS-independent exam/move-in plans; testing backup RPOs | Five-month message review tail; schools missing July 8 / July 22 cutoffs dropped into later waves; UTSA Aug rollback dropped Aug 14-19 Facilities work tickets. |

### NIST CSF 2.0 Comparison

A subcategory-level breakdown is available in [exhibits/nist-csf-2.0-mapping.md](../exhibits/nist-csf-2.0-mapping.md).

| CSF 2.0 Function | Categories | Instructure Canvas (Vendor) | UTSA August Event (Institution) |
| :--- | :--- | :--- | :--- |
| Govern (GV) | GV.SC, GV.RR, GV.RM | Weak. Failed to isolate free-tier accounts from enterprise support; had no pre-set customer security contact registry; agreed to an extortion deal without school input while direct pressure on schools was later reported. | Mixed. Executive leadership acted quickly to protect data across roughly 42,000 students, but standard SaaS contracts left the university stuck with slow vendor breach-notification timelines across overlapping edtech tools. |
| Identify (ID) | ID.AM, ID.RA | Weak. Underestimated the impact of cross-tenant support tokens and private inbox text across 8,000+ schools; kept old pilot data (Spring 2024 district pilot); ran into a July fourth-party threat via ShareFile. | Solid with structural limits. Prioritized my.utsa.edu SSO, Outlook, and PeopleSoft/Banner access properly, while operating a campus network with tens of thousands of unmanaged student BYOD devices every term. |
| Protect (PR) | PR.AA, PR.PS, PR.DS | Major failure. Two XSS sanitization bugs, weak OAuth token-minting controls, and over-privileged support sessions with no tenant boundary or JIT approval. | Mixed. Executed campuswide passphrase resets quickly, but unverified users without secondary contact info backed up manual recovery. Legacy MFA remains vulnerable to vishing without FIDO2/passkeys. |
| Detect (DE) | DE.CM, DE.AE | Weak. Four-day dwell time (Apr 25-29), April 30 API-key disruptions, and incomplete scoping that missed the discussion XSS before claiming containment on May 6. | Effective. Edge monitoring caught unauthorized activity over the Aug 15-16 weekend before core databases were reached (dwell time not publicly disclosed). |
| Respond (RS) | RS.MA, RS.CO, RS.MI | Weak. Early transparency drew heavy criticism (CEO apologized May 11) and fed regional misattribution (Judson ISD). Message review took five months (Sept 29) alongside strict July 8 / July 22 portal cutoffs. | Mixed with strong RS.CO. Containment stopped confirmed data theft, and observers credited UTSA for daily or twice-daily transparent updates covering phone outages, reset backlogs, and keeping fall break and semester end dates intact. Shutting down phones, SSO, Outlook, library, registration, and payments together showed tight coupling. |
| Recover (RC) | RC.RP, RC.CO | Mixed. Shut down Free-for-Teacher permanently, patched XSS/OAuth paths, narrowed support rights (slowing ticket replies), and added a security-contact field. Abrupt Free-for-Teacher termination sparked educator litigation (Vallera v. Instructure). | Mixed. Services returned and Fall classes started Aug 24 (tuition deadline pushed to Aug 24), but Aug 18 reset backlogs, manual Tech Cafe queues, and double resets stretched support through at least Aug 25. Pre-weekend snapshot rollback also caused permanent loss of Aug 14-19 Facilities work tickets and reset of Aug 14-15 waitlists. |

### Key Control Findings

1. Broken multi-tenant trust boundary (PR.AA / PR.PS): The Canvas breach did not rely on an exotic zero-day. It happened because an unverified public signup tier fed directly into support staff sessions holding cross-tenant production tokens. Patching the first ticket vector without auditing nearby OAuth token flows allowed re-entry within 24 hours.
2. Recovery and fourth-party vendor friction (GV.SC / RC.RP): Vendor governance stumbled even after containment. The July 14 ShareFile threat stalled breach-file delivery, schools that missed July 8 and July 22 security-contact deadlines dropped into later waves (showing why two named individuals beat an unmonitored shared inbox), and cutting off Free-for-Teacher abruptly without clean export windows triggered the Vallera v. Instructure educator lawsuit.
3. Identity-recovery bottlenecks, double resets, and RPO data loss (PR.AA / RC.RP): UTSA's August recovery exposed three concrete operational lessons. First, automated resets required pre-registered secondary contact info, pushing unverified users into manual verification at the Tech Cafe while the reset portal backed up on August 18. Second, shifting to three-day last-name waves meant people who reset early had to reset a second time, keeping extended help-desk support running through at least August 25. Third, restoring applications to pre-weekend clean states permanently dropped operational tickets in the Facilities Work Request Portal from August 14 through noon August 19 and required manual re-queuing of August 14-15 course waitlists. Auditing recovery contact enrollment, pre-testing wave rotation, and narrowing backup RPO windows for operational portals directly improve resilience.
4. Higher-ed BYOD exposure and phishing-resistant MFA (ID.AM / PR.AA): As security analysts noted in KSAT coverage of the UTSA outage, universities deal with tens of thousands of unmanaged student BYOD devices joining the network every semester. Because schools cannot lock down personal laptops like corporate endpoints, and because ShinyHunters clusters actively use help-desk vishing and ToogleBox alert suppression to bypass SMS or push MFA, strict network segmentation and FIDO2/WebAuthn passkeys are essential compensating controls.
5. Strong crisis updates vs. coupled campus services (RS.CO / RS.MI): UTSA's communications stood out positively during the August outage. Daily and sometimes twice-daily updates gave students and staff straight answers on phone outages, password backlogs, and semester calendar stability. The downside was infrastructure coupling: cutting off phones (Aug 17) alongside SSO, Outlook, library research, registration, and billing (Aug 18) showed that without decoupled out-of-band comms and fallback move-in workflows, even a clean perimeter stop still causes multi-day campus downtime.
