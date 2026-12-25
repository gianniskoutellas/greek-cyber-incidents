# Case 02 — GSIS cyber incident
## Vulnerability management and public-sector resilience

### Executive summary
In early December 2026, Greek media reported a serious cyber incident affecting systems of the General Secretariat for Information Systems and Digital Governance (GSIS). Public reporting described an investigation into possible data compromise and cited a Java-related vulnerability as a suspected entry route.

The National Cybersecurity Authority had issued an official advisory on **18 November 2026** identifying **CVE-2026-114938 (Java4Shell)** in Java/OpenJDK environments. The advisory establishes that a relevant Java vulnerability and a public warning existed before the GSIS incident. It does **not** establish that GSIS operated an affected deployment or that this vulnerability was exploited during the incident.

### Evidence-led chronology
- **18 November 2026 — OFFICIALLY REPORTED:** The National Cybersecurity Authority warned about CVE-2026-114938, also known as Java4Shell. It described a vulnerability involving the Java Virtual Machine's Base64 decoding mechanism, rated it CVSS 8.1 and urged organisations to identify affected Java systems and apply vendor security updates. The Authority noted that exposure depends on the Java version and implementation, processor capabilities and application behaviour.
- **2–4 December 2026 — INDEPENDENTLY REPORTED:** Kathimerini reported that the attack had occurred within the preceding two days and that an official monitoring the case considered it serious. Investigators were examining whether data had been compromised.
- **4 December 2026 — INDEPENDENTLY REPORTED / OFFICIALLY ATTRIBUTED:** Kathimerini reported a statement from the Ministry of Digital Governance confirming suspicious activity affecting information systems under its responsibility. A separate report said an official source believed attackers may have exploited a Java vulnerability and that possible data theft remained under investigation.
- **4 December 2026 — UNCONFIRMED:** Kathimerini reported tentative indications that tools previously used by North Korean hackers may have been involved. The report itself cautioned that this was only a tentative indication; it is not an established attribution.
- **7 December 2026 — INDEPENDENTLY REPORTED:** Kathimerini reported that the National Cybersecurity Authority rejected claims that its public website was a backdoor into GSIS systems. It described the site as informational and isolated from the affected infrastructure.

### What remains unknown
- Whether GSIS used an affected Java/OpenJDK product and version.
- Whether the specific component was exposed under the conditions described in the advisory.
- Whether CVE-2026-114938 was exploited in the GSIS incident.
- Whether a relevant vendor fix was available, applied or covered by compensating measures in the affected environment.
- Initial access vector, attacker persistence and full scope of access.
- Whether data was exfiltrated and whether personal data was affected.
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
The case supports a substantive vulnerability-management assessment because an official Java vulnerability warning preceded the incident and media reporting attributed a possible Java exploitation route to an official source. However, public information does not establish that an unpatched Java4Shell vulnerability caused the incident. Nor does the available material establish a data-exfiltration finding, a personal-data breach or a legal infringement. The defensible analytical task is to test the reported hypothesis against asset, vulnerability, patch and forensic evidence.

### Sources
See [bibliography](../../references/bibliography.md), particularly the National Cybersecurity Authority's 18 November advisory and Kathimerini reporting dated 4, 5 and 7 December 2026.

### Supporting assessments
- [Vulnerability-management assessment](vulnerability-management.md)
- [NIS2 / Law 5160/2024 applicability assessment](nis2-assessment.md)
