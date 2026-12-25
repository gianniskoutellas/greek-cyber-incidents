# Case 02 — GSIS cyber incident
## Vulnerability management and public-sector resilience

### Executive summary
In early December 2026, Greek media reported a serious cyber incident affecting systems of the General Secretariat for Information Systems and Digital Governance (GSIS). Public reporting described an investigation into possible data compromise and cited a Java-related vulnerability as a suspected entry route. The precise affected product, vulnerability identifier, exploitation path and patch state have not been publicly established in the sources reviewed here.

### Evidence-led chronology
- **18 November 2026 — OFFICIALLY REPORTED SECOND-HAND:** A 5 December Kathimerini report said the National Cybersecurity Authority had issued a warning concerning a Java vulnerability on this date. The warning itself and its technical identifiers should be added to the source file when directly located; the media reference does not establish that the GSIS system was vulnerable or unpatched.
- **2–4 December 2026 — INDEPENDENTLY REPORTED:** Kathimerini reported that the attack had occurred within the preceding two days and that an official monitoring the case considered it serious. Investigators were examining whether data had been compromised.
- **4 December 2026 — INDEPENDENTLY REPORTED / OFFICIALLY ATTRIBUTED:** Kathimerini reported a statement from the Ministry of Digital Governance confirming suspicious activity affecting information systems under its responsibility. A separate report said an official source believed attackers may have exploited a Java vulnerability and that possible data theft remained under investigation.
- **4 December 2026 — UNCONFIRMED:** Kathimerini reported tentative indications that tools previously used by North Korean hackers may have been involved. The report itself cautioned that this was only a tentative indication; it is not an established attribution.
- **7 December 2026 — INDEPENDENTLY REPORTED:** Kathimerini reported that the National Cybersecurity Authority rejected claims that its public website was a backdoor into GSIS systems. It described the site as informational and isolated from the affected infrastructure.

### What remains unknown
- The affected Java product and version.
- Whether a specific CVE was involved.
- Whether the vulnerable component was internet-facing or otherwise reachable.
- Whether a vendor fix was available before the incident.
- Whether the relevant fix had been applied or compensating controls were in place.
- Initial access vector, attacker persistence and full scope of access.
- Whether data was exfiltrated and whether personal data was affected.
- The identity and classification of the responsible legal entity and affected systems for NIS2 purposes.

### Governance assessment questions
1. Was there a complete and current inventory of software assets and dependencies?
2. Were vulnerability advisories assessed against deployed versions and exposure?
3. Were patches tested, prioritised and deployed within risk-based timeframes?
4. Were compensating controls used where immediate patching was not possible?
5. Were logging, detection and incident-response processes adequate?
6. Were incident-reporting and escalation duties assessed by the competent entity?

### Regulatory applicability
Law 5160/2024 and NIS2 may be relevant depending on the responsible legal entity, the public-administration scope provisions and any applicable exclusion. GDPR may be relevant if personal data was compromised or otherwise processed in a manner engaging the Regulation. A cyber incident alone does not establish a breach of either regime.

### Preliminary GRC conclusion
The incident is a useful case for examining vulnerability and patch governance, but public information does not establish that an unpatched Java vulnerability caused the incident. Nor does the available material establish a data exfiltration finding, a personal-data breach or a legal infringement. The defensible analytical task is to identify the evidence needed to test the reported hypothesis.

### Sources
See [bibliography](../../references/bibliography.md), particularly Kathimerini reporting dated 4, 5 and 7 December 2026.

### Supporting assessments

- [Vulnerability-management assessment](vulnerability-management.md)
- [NIS2 / Law 5160/2024 applicability assessment](nis2-assessment.md)
