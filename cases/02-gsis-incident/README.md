# Case 02 — GSIS cyber incident
## Vulnerability management and public-sector resilience

### Executive summary
In early December 2026, Greek media reported a serious cyber incident affecting systems of the General Secretariat for Information Systems and Digital Governance (GSIS). Public reporting described an investigation into possible data compromise and cited a Java-related vulnerability as a suspected entry route.

The National Cybersecurity Authority had issued an official advisory on **18 November 2026** identifying **CVE-2026-114938 (Java4Shell)** in Java/OpenJDK environments. The advisory establishes that a relevant Java vulnerability and a public warning existed before the GSIS incident. It does **not** establish that GSIS operated an affected deployment or that this vulnerability was exploited during the incident.

### Evidence-led chronology
- **18 November 2026 — OFFICIALLY REPORTED:** The National Cybersecurity Authority warned about CVE-2026-114938, also known as Java4Shell. [9, 10] It described a vulnerability involving the Java Virtual Machine's Base64 decoding mechanism, rated it CVSS 8.1 and urged organisations to identify affected Java systems and apply vendor security updates. The Authority noted that exposure depends on the Java version and implementation, processor capabilities and application behaviour.
- **2–4 December 2026 — INDEPENDENTLY REPORTED:** Kathimerini reported that the attack had occurred within the preceding two days and that an official monitoring the case considered it serious. Investigators were examining whether data had been compromised. [11, 12]
- **4 December 2026 — INDEPENDENTLY REPORTED / OFFICIALLY ATTRIBUTED:** Kathimerini reported a statement from the Ministry of Digital Governance confirming suspicious activity affecting information systems under its responsibility. A separate report said an official source believed attackers may have exploited a Java vulnerability and that possible data theft remained under investigation.
- **4 December 2026 — UNCONFIRMED:** Kathimerini reported tentative indications that tools previously used by North Korean hackers may have been involved. The report itself cautioned that this was only a tentative indication; it is not an established attribution. [12]
- **7 December 2026 — INDEPENDENTLY REPORTED:** Kathimerini reported that the National Cybersecurity Authority rejected claims that its public website was a backdoor into GSIS systems. It described the site as informational and isolated from the affected infrastructure.
- **8 December 2026 — OFFICIALLY REPORTED:** The Digital Governance Minister said services had not been taken offline and that there was no evidence of a data breach at that point, while the investigation continued. [15] Separately, Kathimerini reported that investigators had identified indications that attackers had accessed at least one part of the system and attempted access elsewhere; a source also said the AI-assisted tool ARTEX may have been used. These technical statements are media-reported and attributed to unnamed sources. This report does not independently establish a link to CrowdStrike's VAPOR PANDA reporting.
- **10 December 2026 — OFFICIALLY REPORTED:** In a Ministry press release following a press conference, officials said that no personal-data leak had been identified in the investigation to date and that digital services had continued to operate. The GSIS Secretary General said external intrusion attempts were continuing, although no internal traffic was then being recorded. The press release said the investigation and log analysis were ongoing. [16]

### CVE source note: CVE-2026-114938
The dedicated National Cybersecurity Authority advisory and CERT-EU Advisory 2026-021 describe CVE-2026-114938 as a Java Virtual Machine Base64-decoding memory-corruption vulnerability. The NCA newsletter for 18–20 November 2026 contains a tabular entry for that identifier listing an Oracle Java SE / GraalVM Compiler component heap-based buffer overflow. The newsletter entry appears inconsistent with the dedicated advisory and CERT-EU description. This repository preserves the source attribution and does not resolve the discrepancy. Neither description establishes that GSIS used an affected deployment or that the CVE was exploited in the incident.

### What remains unknown
- Whether GSIS used an affected Java/OpenJDK product and version.
- Whether the specific component was exposed under the conditions described in the advisory.
- Whether CVE-2026-114938 was exploited in the GSIS incident.
- Whether a relevant vendor fix was available, applied or covered by compensating measures in the affected environment.
- Initial access vector, attacker persistence and full scope of access.
- Whether any data was exfiltrated. As of the 10 December official briefing, no personal-data leak had been identified, but the investigation was still ongoing.
- The identity and classification of the responsible legal entity and affected systems for NIS2 purposes.

### Governance assessment questions
1. Was there a complete and current inventory of software assets and dependencies?
2. Were the 18 November Java advisory and vendor notices assessed against deployed versions and exposure?
3. Were patches tested, prioritised and deployed within risk-based timeframes?
4. Were compensating controls used where immediate patching was not possible?
5. Were logging, detection and incident-response processes adequate?
6. Were incident-reporting and escalation duties assessed by the competent entity?

### Regulatory applicability
Law 5160/2024 and NIS2 may be relevant depending on the responsible legal entity, the public-administration scope provisions and any applicable exclusion. GDPR may be relevant if personal data was compromised or otherwise processed in a manner engaging the Regulation. A cyber incident alone does not establish a breach of either regime.

### Preliminary GRC conclusion
The case supports a public-source analysis of a reported Java exploitation hypothesis and the evidence required to assess vulnerability-management governance because an official warning preceded the incident and media reporting attributed a possible Java route to an official source. By 8–10 December, public reporting and an official briefing described system access/continued external attempts while stating that no personal-data leak had been identified to date and services remained operational. These statements do not prove that no other data was accessed or exfiltrated. Public information does not establish that CVE-2026-114938 caused the incident. The defensible analytical task is to test the reported hypothesis against asset, vulnerability, patch and forensic evidence.

### Sources
See [bibliography](../../references/bibliography.md), particularly the National Cybersecurity Authority's 18 November advisory, Kathimerini reporting dated 4–8 December and the Ministry's official press release of 10 December 2026.

### Supporting assessments
- [Vulnerability-management assessment](vulnerability-management.md)
- [NIS2 / Law 5160/2024 applicability assessment](nis2-assessment.md)
