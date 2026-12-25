# Case 02 — GSIS cyber incident
## Vulnerability management and public-sector resilience

### Executive summary
In early December 2026, Greek media reported a serious cyber incident affecting systems of the General Secretariat for Information Systems and Digital Governance (GSIS). Public reporting described an investigation into possible data compromise and cited a Java-related vulnerability as a suspected entry route. The National Cybersecurity Authority subsequently rejected claims that its public website provided a backdoor into GSIS infrastructure.

### What is established by public reporting
- **4 December 2026 — INDEPENDENTLY REPORTED:** Kathimerini reported that authorities classified the incident as serious and were investigating whether data had been compromised.
- The same report attributed to officials the view that attackers may have exploited a Java software vulnerability. The precise affected product, vulnerability identifier, exploitation path and patch status were not disclosed in that report.
- **7 December 2026 — OFFICIALLY REPORTED:** The National Cybersecurity Authority stated that its website was informational, isolated from GSIS systems and not a route into the affected infrastructure. It said claims about that website as a backdoor were unsupported by technical evidence.

### What remains unknown
- The affected Java product and version.
- Whether a specific CVE was involved.
- Whether the vulnerable component was internet-facing or otherwise reachable.
- Whether a vendor fix was available before the incident.
- Whether the relevant fix had been applied, mitigations were in place or the system was exposed.
- Initial access vector, attacker persistence and full scope of access.
- Whether data was exfiltrated and whether personal data was affected.
- The identity of the responsible legal entity for each affected system and its NIS2 classification.

### Governance assessment questions
1. Was there a complete and current inventory of software assets and dependencies?
2. Were vulnerability advisories assessed against deployed versions and exposure?
3. Were patches tested, prioritised and deployed within risk-based timeframes?
4. Were compensating controls used where immediate patching was not possible?
5. Were logs, detection and incident-response processes adequate?
6. Were incident-reporting and escalation duties assessed by the competent entity?

### Regulatory applicability
NIS2 and Greek Law 5160/2024 may be relevant depending on the legal identity, scope and classification of the responsible entity and the system concerned. Applicability must be established before evaluating specific duties. GDPR may be relevant if personal data was compromised or otherwise processed in a manner engaging the Regulation. A cyber incident alone does not establish a breach of either regime.

### Preliminary GRC conclusion
The incident is a useful case for examining vulnerability and patch governance, but public information does not establish that an unpatched Java vulnerability caused the incident. No control failure or legal infringement is concluded in this report. The central analytical task is to identify the evidence needed to test the reported hypothesis.

### Sources
See [bibliography](../../references/bibliography.md), particularly Kathimerini reporting dated 4 and 7 December 2026.