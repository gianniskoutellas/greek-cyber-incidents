# Case 02 — GSIS cyber incident
## Vulnerability management and public-sector resilience

### Overview
Greek media reported a serious cyber incident affecting systems of the General Secretariat for Information Systems and Digital Governance (GSIS) in early December 2026. The reporting described an investigation into possible data compromise and relayed a suspicion that attackers may have used a Java-related vulnerability.

There is an important distinction between that reported hypothesis and what has been established. On **18 November 2026**, the National Cybersecurity Authority issued an advisory identifying **CVE-2026-114938 (Java4Shell)** in Java/OpenJDK environments. The advisory confirms that a relevant vulnerability had been publicly flagged before the GSIS incident. It does not show that GSIS ran an affected deployment or that the vulnerability was exploited there.

### Evidence-led chronology
- **18 November 2026 — OFFICIALLY REPORTED:** The National Cybersecurity Authority warned about CVE-2026-114938, also known as Java4Shell. [9, 10] It described a vulnerability involving the Java Virtual Machine's Base64 decoding mechanism, rated it CVSS 8.1 and urged organisations to identify affected Java systems and apply vendor security updates. The Authority noted that exposure depends on the Java version and implementation, processor capabilities and application behaviour.
- **2–4 December 2026 — INDEPENDENTLY REPORTED:** Kathimerini reported that the attack had occurred within the preceding two days and that an official monitoring the case considered it serious. Investigators were examining whether data had been compromised. [11, 12]
- **4 December 2026 — INDEPENDENTLY REPORTED:** Kathimerini reported a statement from the Ministry of Digital Governance confirming suspicious activity affecting information systems under its responsibility. A separate report said an official source believed attackers may have exploited a Java vulnerability and that possible data theft remained under investigation. [12]
- **4 December 2026 — UNCONFIRMED:** Kathimerini reported tentative indications that tools previously used by North Korean hackers may have been involved. The report itself cautioned that this was only a tentative indication; it is not an established attribution. [12]
- **7 December 2026 — INDEPENDENTLY REPORTED:** Kathimerini reported that the National Cybersecurity Authority rejected claims that its public website was a backdoor into GSIS systems. It described the site as informational and isolated from the affected infrastructure. [13]
- **8 December 2026 — OFFICIALLY REPORTED:** The Digital Governance Minister said services had not been taken offline and that there was no evidence of a data breach at that point, while the investigation continued. [15] Separately, Kathimerini reported indications that attackers had accessed at least one part of the system and attempted access elsewhere. A source also said the AI-assisted tool ARTEX may have been used. These technical details were attributed to unnamed sources and were not presented as an official forensic report. [14] The report does not establish a link to CrowdStrike's VAPOR PANDA reporting.
- **10 December 2026 — OFFICIALLY REPORTED:** In a Ministry press release following a press conference, officials said that no personal-data leak had been identified to date and that digital services had continued to operate. The GSIS Secretary General said that no internal traffic was then being recorded while external intrusion attempts continued. He reported approximately 20,000 attempts over 10–15 minutes on 9 December from about 1,300 computers. The investigation and analysis of millions of log files were ongoing. [16, 17]
- **14 December 2026 — INDEPENDENTLY REPORTED:** Kathimerini published a reconstruction of the public record. It reported the Secretary General's statement that 20,000 breach attempts from 1,300 computers occurred within a 15-minute period on 9 December and that no further suspicious activity was detected inside the systems on 10 December, while external attempts continued. The article also records differing accounts about data copying: an official account described an attempt to take data but no confirmed indication that personal data had leaked, while another source told Kathimerini there was no evidence suggesting an attempt to copy data. The forensic analysis remained incomplete. These statements are retained as separately attributed accounts rather than reconciled by inference. [18]

### CVE source note: CVE-2026-114938
The technical descriptions associated with CVE-2026-114938 are not consistent across the sources reviewed. The National Cybersecurity Authority's dedicated advisory, CERT-EU Advisory 2026-021 and a dormakaba security advisory describe a memory-corruption issue in the Java Virtual Machine's accelerated Base64 decoder. By contrast, the NCA newsletter table and the Cyber Security Agency of Singapore describe the Java Compiler component and a heap-based buffer overflow. Both sets of sources use the same CVE identifier [9, 10, 39, 40].

The Compiler description is an outlier against the stronger technical evidence. This repository records the discrepancy transparently and adopts the Base64-decoder description as the best-supported account. None of these sources establishes that GSIS used an affected deployment or that CVE-2026-114938 was exploited during the incident. See the [source verification log](../../methodology/source-verification-log.md) for the comparison.

### What the public record does not establish
- Whether GSIS used an affected Java/OpenJDK product and version.
- Whether the specific component was exposed under the conditions described in the advisory.
- Whether CVE-2026-114938 was exploited in the GSIS incident.
- Whether a relevant vendor fix was available, applied or covered by compensating measures in the affected environment.
- The initial access vector, attacker persistence and full scope of access.
- Whether any data was exfiltrated or an attempt to copy data succeeded. The 10 December official briefing said there had been an attempt to take data but no confirmed indication that personal data had leaked. A source cited in Kathimerini's 14 December reconstruction said there was no evidence suggesting an attempt to copy data. The public accounts differ and the forensic analysis remained incomplete. [16, 18]
- The identity and classification of the responsible legal entity and affected systems for NIS2 purposes.

### Governance questions raised by the case
1. Was there a complete and current inventory of software assets and dependencies?
2. Were the 18 November Java advisory and vendor notices assessed against deployed versions and exposure?
3. Were patches tested, prioritised and deployed within risk-based timeframes?
4. Were compensating controls used where immediate patching was not possible?
5. Were logging, detection and incident-response processes adequate?
6. Were incident-reporting and escalation duties assessed by the competent entity against the criteria in Decision 37895 ΕΞ 2026? [47]

These questions identify evidence that would be needed for a control assessment. They are not findings that GSIS lacked any of these controls.

### Regulatory applicability
Law 5160/2024 and NIS2 may be relevant depending on the responsible legal entity, the public-administration scope provisions and any applicable exclusion. GDPR may be relevant if personal data was compromised or otherwise processed in a manner engaging the Regulation. A cyber incident alone does not establish a breach of either regime.

### Assessment
The case offers a useful way to examine vulnerability-management governance because the Authority's Java advisory preceded the incident and media reporting later attributed a possible Java route to an official source. But the public evidence does not connect the advisory's CVE to the GSIS compromise.

The official statements of 8 and 10 December said that services remained operational and that no data breach or personal-data leak had been identified at those respective points. Media reporting separately described access to at least one system segment and possible ARTEX use. These accounts answer different questions and do not amount to a final forensic picture. The central analytical task is therefore to test the reported Java hypothesis against asset inventories, affected versions, patch records and forensic evidence. Decision 37895 ΕΞ 2026 now specifies the significant-incident criteria and reporting process under Law 5160/2024. The public record does not disclose GSIS's formal significance assessment or CSIRT notification record [47].

### Sources
See [bibliography](../../references/bibliography.md), particularly the National Cybersecurity Authority's 18 November advisory, Kathimerini reporting dated 4–8 December and the Ministry's official press release of 10 December 2026.

### Supporting assessments
- [Vulnerability-management assessment](vulnerability-management.md)
- [NIS2 / Law 5160/2024 applicability assessment](nis2-assessment.md)
